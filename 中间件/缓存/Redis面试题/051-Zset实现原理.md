# 051. Redis Zset 的实现原理是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（ZSet = 跳表 + 哈希表双结构，各司其职）→ 讲为什么需要两个结构（跳表管"有序"，哈希表管"按 member 定位"）→ 讲排序规则（score 升序 + member 字典序）→ 讲小数据编码（listpack）→ 讲各命令复杂度 → 收尾点出跳表 span 算排名的细节引出追问。

## 二、标准回答

ZSet（有序集合，Sorted Set）是"**每个成员带一个 score，按 score 排序**"的集合。它的底层实现分两种情况：

**数据量大时：跳表（zskiplist）+ 哈希表（dict）双结构**

- **跳表**：按 `score` 升序维护成员，负责**排序、范围查询（`ZRANGEBYSCORE`）、排名（`ZRANK`）**，复杂度 O(logN)。
- **哈希表**：`member → score` 的映射，负责 **O(1) 按 member 查 score（`ZSCORE`）**。

两个结构里存的是**同一个 member 的引用**（`sds` 字符串是共享的，不重复占内存），score 在两边各存一份（都是 double，值相同）。

**数据量小时：listpack 紧凑编码**

元素个数和单个 member 都很小的时候（见下方阈值），Redis 用 **listpack**（7.0 前是 ziplist）把 `member` 和 `score` 紧凑地连成一串，省内存。超过阈值才升级为「跳表 + 哈希表」。

**排序规则：** 先按 **score 从小到大**；score 相同时按 **member 的字典序**（二进制安全字节序）排序，保证结果唯一稳定。

> 一句话总结：**ZSet 大用「跳表 + 哈希表」双结构，跳表管有序、哈希表管查找；小用 listpack 省内存**。

## 三、扩展知识

### 1）ZSet 的编码选择与双结构

<<<<<<< HEAD
![ZSet 编码选择与双结构](Redis面试题.assets/051-zset-encoding.svg)
=======
![ZSet 编码选择与双结构](assets/051-zset-encoding.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）为什么要「跳表 + 哈希表」两个结构

单个结构无法同时满足两个核心操作：

- **按 member 查 score**：跳表只能按 score 有序查找，按 member 找要 O(logN) 甚至更慢；哈希表 O(1) 直接拿到。
- **按 score 排序/范围/排名**：哈希表无序，做 `ZRANGE`、`ZRANK` 要把所有元素拿出来排序，O(N)；跳表天然有序，O(logN)。

两者互补：哈希表负责"找到这个人的分数"，跳表负责"分数排序和排名"。源码里 `zset` 结构体就是这么定义的：

```c
typedef struct zset {
    dict *dict;         // member -> score
    zskiplist *zsl;     // 按 score 排序的跳表
} zset;
```

### 3）score 的排序细节

- `score` 是 **double** 类型，可能因浮点精度产生误差（如 0.1+0.2），设计时要留意。
- `score` 不能是 `NaN`（`ZADD` 传 NaN 会报错），因为 NaN 无法比较、会破坏有序结构。
- **同分排序**：score 相同时按 member 字典序升序；跳表节点的比较逻辑是"先比 score，再比 member 字符串"，所以跳表键唯一。

### 4）编码切换阈值

```bash
# redis.conf 里的相关参数
zset-max-listpack-entries 128   # 元素个数 ≤128
zset-max-listpack-value 64      # 单个 member ≤64 字节
```

**同时满足**两个条件才用 listpack，任一超限就升级为「跳表 + 哈希表」。用 `OBJECT ENCODING key` 查看当前编码：

```bash
OBJECT ENCODING myzset
# listpack（小） 或  skiplist（大）
```

listpack 里把 `member` + `score` 交替紧凑排列，省掉指针和对象头；但它插入/删除要**搬移后续元素**（O(N)），所以只适合小集合，数据一大就升级。

### 5）各命令复杂度

| 命令 | 复杂度 | 说明 |
|------|--------|------|
| `ZADD` | O(logN)（多个成员 O(M*logN)） | 跳表插入 + 哈希表写入 |
| `ZSCORE` | O(1) | 直接查哈希表 |
| `ZRANK`/`ZREVRANK` | O(logN) | 跳表查找 + 累加 span |
| `ZRANGE`/`ZRANGEBYSCORE` | O(logN + M) | 定位起点 + 顺序取 M 个 |
| `ZREM` | O(logN) | 跳表删除 + 哈希表删除 |

### 6）span 跨度如何实现 O(logN) 排名（重点）

跳表节点每层记录一个 **`span`**（到该层下一个节点之间跨越了多少底层节点）。`ZRANK` 时从高往低、从左往右查找，**沿途把跳过的层的 span 累加**，就得到成员在升序里的排名。这样不用从头遍历链表数个数，复杂度 O(logN)。

## 四、面试官追问

### 追问 1：ZSet 为什么不用一个数据结构搞定，非要两个？

因为"按 member 找 score"和"按 score 排序"是两类需求：哈希表能做到前者但无序，跳表能做到后者但按 member 找不快。两个结构各管一摊，互相引用同一个 member 字符串（不重复占内存），才同时满足 `ZSCORE` O(1) 和 `ZRANK`/`ZRANGE` O(logN)。

### 追问 2：score 相同时怎么排序？

按 **member 的字典序**（二进制安全的字节序）升序排序。这是跳表节点比较器的次级规则，保证排序唯一。业务要"同分先到先排"，需自己把时间戳编码进 member 或 score。

### 追问 3：ZSet 什么时候用 listpack，什么时候用跳表？

`zset-max-listpack-entries 128` 和 `zset-max-listpack-value 64` **同时满足**时用 listpack（紧凑省内存，但增删要搬移 O(N)）；任一超限升级为「跳表 + 哈希表」。数据量小用 listpack，数据量大用跳表，兼顾内存和效率。

### 追问 4：ZRANK 为什么是 O(logN) 而不是 O(N)？

跳表节点的每层都存了 `span` 跨度，`ZRANK` 查找成员时**沿途累加跳过的 span**，直接把"排在第几名"算出来，不需要从头遍历链表逐个数。所以是 O(logN)。

## 五、相关延伸知识点

- **跳表实现原理**：层高随机、span、backward 指针，见 `006-跳表实现原理`。
- **跳表 vs 红黑树 vs B+树**：Redis 为什么选跳表，见 `052-Zset跳表与红黑树`。
- **排行榜实战**：ZSet 做排行榜的常用命令，见 `029-排行榜`。
- **listpack / ziplist**：小对象紧凑编码，见 `045-ListPack`、`041-Ziplist与Quicklist`。
- **hash 类型**：ZSet 里的 dict 与 Hash 类型共用同一套哈希表实现。
