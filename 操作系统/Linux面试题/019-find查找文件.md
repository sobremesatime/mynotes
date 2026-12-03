# 019. find 命令怎么用？怎么按名字/大小/时间查找文件？

## 一、回答逻辑（答题思路）

先一句话给结论（find 是 Linux 强大的文件查找命令，格式 `find 路径 条件 动作`，可按名字、类型、大小、时间、权限等条件查找并执行动作）→ 讲基本语法 → 按名字/类型/大小/时间分别举例 → 讲配合 -exec 执行动作 → 点出常见坑（性能、权限）。

## 二、标准回答

**find 基本语法：**

```bash
find 路径 条件 [动作]
find / -name "*.log"        # 从根目录按名字找
```

**按名字/类型：**

```bash
find / -name "app.log"       # 精确名（区分大小写）
find / -iname "*.LOG"        # 忽略大小写
find / -type f -name "*.md"  # 只找普通文件（f=文件 d=目录 l=链接）
```

**按大小：**

```bash
find / -size +100M           # 大于 100M
find / -size -1k             # 小于 1K
find / -size +10M -size -100M  # 10M~100M 之间
```

**按时间：**

```bash
find / -mtime -7             # 7 天内修改过（-mtime 修改时间）
find / -mtime +30            # 30 天前修改过
find / -mmin -60             # 60 分钟内修改过
find / -newer file           # 比 file 新的文件
```

**执行动作：**

```bash
find / -name "*.log" -delete          # 找到就删除
find / -name "*.tmp" -exec rm {} \;   # 对每个结果执行 rm
find / -name "*.log" -exec ls -lh {} \;   # 查看详情
find / -name "*.java" | xargs grep "TODO"  # 配合 xargs 传给其他命令
```

> 一句话总结：find 格式 `find 路径 条件 动作`，按 `-name` 名字、`-type` 类型、`-size` 大小、`-mtime/-mmin` 时间查找，用 `-delete` 或 `-exec`/`xargs` 执行动作。

## 三、扩展知识

### 1）find 与 grep 的分工

- **find 找"文件"**（按文件名/属性），不读文件内容。
- **grep 找"内容"**（读文件里匹配的行）。

组合：`find / -name "*.java" | xargs grep "关键字"` 先定位文件、再搜内容。注意 `grep -r` 也能递归搜内容，某些场景更简单。

### 2）-exec 和 xargs 的区别

- `-exec rm {} \;`：每找到一个文件就执行一次命令，**文件多时慢**（反复起进程）。
- `xargs`：把结果**批量**传给命令，效率高，但要处理含空格/特殊字符的文件名（用 `-print0 | xargs -0`）。

```bash
find / -name "*.tmp" -print0 | xargs -0 rm   # 安全处理含空格文件名
```

### 3）时间参数 -mtime 的含义（容易搞混）

- `-mtime +7`：修改时间在 **7 天前**（严格大于 7 天）。
- `-mtime -7`：修改时间在 **7 天内**（小于 7 天）。
- `-mtime 7`：恰好 7 天前那一天（第 7~8 天之间）。

同理 `-mmin` 按分钟。`-atime` 访问时间、`-ctime` 状态改变时间。

### 4）查找的常见坑

- **权限不够**会报 `Permission denied`，加 `2>/dev/null` 屏蔽（或 sudo）。
- **全盘 `find /` 很慢**，尽量缩小路径范围。
- **删除前先确认**：先 `find ... -print` 或 `-ls` 预览，再 `-delete`。

## 四、面试官追问

### 追问 1：find 和 grep 的区别？什么时候用哪个？

find 按**文件属性（名字/大小/时间/类型）**找文件，不读内容；grep 按**文件内容**找匹配行。找"某个名字的文件"用 find，找"含某关键字的行"用 grep，两者常组合（find 定文件 → grep 搜内容）。

### 追问 2：怎么查找并删除 30 天前的日志文件？

`find /var/log -name "*.log" -mtime +30 -delete`（或 `-exec rm {} \;`）。`-mtime +30` 找 30 天前修改的，`-delete` 删除。生产上一般配合 logrotate 自动清理，不手动删。

### 追问 3：`find -exec` 和 `find | xargs` 哪个好？

文件少时都行；文件多时 `xargs` 更高效（批量执行，减少起进程次数）。但 `xargs` 遇到含空格的文件名会出错，需用 `find -print0 | xargs -0` 安全处理。`-exec {} +` 也能批量，是折中。

### 追问 4：find 全盘查找时报很多 Permission denied 怎么办？

用 `find / -name xxx 2>/dev/null` 把错误输出丢弃，或用 sudo 提权。`2>/dev/null` 是重定向 stderr 到黑洞，屏蔽权限报错（见 011）。

## 五、相关延伸知识点

- **文本三剑客**：find 配合 grep 搜内容（见 012）。
- **文件权限**：按权限查找 `find -perm`、权限报错（见 010）。
- **磁盘空间不足排查**：find 找大文件 `-size`（见 005）。
- **管道与重定向**：`find | xargs`、`2>/dev/null`（见 011）。
- **常用命令**：find（见 001）。
