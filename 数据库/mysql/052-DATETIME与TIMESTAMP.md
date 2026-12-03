# 052. MySQL 中 DATETIME 和 TIMESTAMP 类型的区别是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（两者都能存日期时间，核心区别在"取值范围、存储大小、时区处理"三点）→ 用对比表逐项讲清 → 重点展开"时区"这个最容易踩坑也最常被追问的点 → 收尾给选型建议。

## 二、标准回答

`DATETIME` 和 `TIMESTAMP` 都能存"日期 + 时间"，主要区别有三点：

| 维度 | DATETIME | TIMESTAMP |
|------|----------|-----------|
| 取值范围 | `1000-01-01 00:00:00` ~ `9999-12-31 23:59:59` | `1970-01-01 00:00:01` UTC ~ `2038-01-19 03:14:07` UTC |
| 存储大小 | 8 字节（MySQL 5.6.4 前）；5.6.4 后约 5 字节（含小数秒为 5 + 额外字节） | 4 字节 |
| 时区处理 | **不受时区影响**，存进去什么读出来就是什么 | **存 UTC，读时按会话时区转换** |
| 自动初始化/更新 | 需手动指定 | 可自动 `CURRENT_TIMESTAMP` 初始化 + 更新 |
| 2038 问题 | 无 | 有（上限是 2038-01-19） |

最关键、最常被追问的是**时区处理**：

- `TIMESTAMP` 内部存的是 **UTC 时间戳（秒数）**，写入时按**会话时区**转成 UTC 存，读取时再按**会话时区**转回本地时间；
- `DATETIME` 存的是**字面值**，不随会话时区变化。

所以：**如果应用或用户可能跨时区，用 TIMESTAMP 更合适**（换时区自动显示本地时间）；**如果要存"历史某时刻的绝对字面时间"、或范围超出 1970~2038，用 DATETIME**。

> 一句话总结：**DATETIME 范围大、不受时区影响；TIMESTAMP 省空间、会自动跟随时区，但受 2038 上限约束。**

## 三、扩展知识

### 1）时区处理是二者最本质的区别

![DATETIME vs TIMESTAMP 的时区处理差异](mysql.assets/052-datetime-timestamp.svg)

### 2）TIMESTAMP 的时区是怎么生效的

写入时按 `time_zone` 系统变量（或会话的 `time_zone`）把本地时间转成 UTC 存，读取时再转回。举例：

```sql
SET time_zone = '+08:00';                          -- 北京时区
INSERT INTO t (ts) VALUES ('2024-01-01 10:00:00'); -- 存入时转成 UTC 2024-01-01 02:00:00

SET time_zone = '+00:00';                          -- 切到 UTC
SELECT ts FROM t;                                  -- 读出 2024-01-01 02:00:00（跟着变了）
```

```sql
-- 查看时区
SELECT @@global.time_zone, @@session.time_zone;
```

### 3）存储大小（MySQL 5.6.4 之后的变化）

5.6.4 之后，两者都支持**小数秒精度**（`DATETIME(3)` 等）：

- DATETIME：不带小数秒约 **5 字节**，每多 1~2 位小数加 1 字节（DATETIME(6) 为 8 字节）；
- TIMESTAMP：不带小数秒 **4 字节**，带小数秒时 4 + 1~3 字节。

（老版本：DATETIME 固定 8 字节、TIMESTAMP 固定 4 字节。）

### 4）TIMESTAMP 的自动初始化 / 更新

TIMESTAMP 有个便利特性，可以自动维护"创建时间 / 更新时间"：

```sql
CREATE TABLE t (
    id INT PRIMARY KEY,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,               -- 插入时自动填当前时间
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP -- 更新时自动刷新
);
```

MySQL 5.6.5 之后 DATETIME 也支持 `DEFAULT CURRENT_TIMESTAMP`，但这个"自动更新时间"的用法最早是 TIMESTAMP 的招牌特性。

### 5）2038 问题

TIMESTAMP 内部是 4 字节有符号秒数，上限是 **2038-01-19 03:14:07 UTC**。超过这个时间戳会溢出报错。存"远期数据"（如合同到期日、会员到期时间）必须用 DATETIME。

## 四、面试官追问

### 追问 1：同一个时间，DATETIME 和 TIMESTAMP 存进去后，切换时区读出来的结果一样吗？

不一样。TIMESTAMP 会跟随会话时区变化（存的是 UTC 秒数，读时转换），DATETIME 不变（存的是字面值）。这是两者最本质的区别。

### 追问 2：什么时候该用 TIMESTAMP，什么时候该用 DATETIME？

- 用 **TIMESTAMP**：需要**自动跟随用户时区**、或需要"自动创建/更新时间"，且时间范围在 1970~2038 内（如日志、操作时间）；
- 用 **DATETIME**：需要**精确的字面时间**不随时区变、或时间**超出 2038**（如生日、历史时间、远期到期日）。
- 现在很多团队为了省心统一用 DATETIME，把时区换算放到应用层处理。

### 追问 3：TIMESTAMP 为什么到 2038 年就出问题？

因为它内部用 4 字节有符号整数存秒数，最大能表示到 2038-01-19 03:14:07 UTC，再往后就溢出。DATETIME 是独立按"年月日时分秒"存储的，范围到 9999 年，没有这个问题。

### 追问 4：DATETIME 也支持自动更新当前时间吗？

支持。MySQL 5.6.5 之后 DATETIME 也支持 `DEFAULT CURRENT_TIMESTAMP` 和 `ON UPDATE CURRENT_TIMESTAMP`，和 TIMESTAMP 用法一致。所以"自动更新时间"不再是选 TIMESTAMP 的唯一理由。

## 五、相关延伸知识点

- **time_zone 系统变量**：控制 TIMESTAMP 转换的会话/全局时区。
- **UTC 存储最佳实践**：很多系统约定所有时间统一存 UTC，展示层再转本地时间。
- **BIGINT 存毫秒时间戳**：另一种存时间的方式，应用层完全掌控时区，但失去了数据库日期函数的直接支持。
- **DATE / TIME / YEAR 类型**：只存日期、只存时间、只存年份的细分类型。
