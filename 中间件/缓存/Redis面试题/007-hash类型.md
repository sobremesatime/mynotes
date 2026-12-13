# 007. Redis 的 hash 是什么？

## 一、回答逻辑（答题思路）

先一句话定义「hash 是 field-value 键值对集合，适合存对象」→ 讲它跟 String 存对象的区别（能单独读写字段）→ 重点讲**底层编码切换**（listpack → hashtable + 渐进式 rehash，这是加分点）→ 收尾给命令示例。

## 二、标准回答

Redis 的 hash 是一个 **field-value（字段-值）键值对集合**，一个 hash key 下面可以存多个 field，每个 field 有自己的 value。它就像一个「小字典」，特别适合存**对象**。

例如一个用户：

```bash
HSET user:1001 name "Tom" age 20 city "Shanghai"
HGET user:1001 name      # 返回 "Tom"
HGETALL user:1001        # 返回全部 field-value
```

它和「用 String 存整个 JSON 对象」的区别在于：**hash 可以单独读写某个字段**（`HGET`/`HSET` 只动一个 field），不用整存整取，更省流量、更灵活。

> 一句话总结：**hash 就是「key → 多组 field-value」的映射，本质是 Redis 里的一个哈希表/压缩列表，专门用来存对象**。

## 三、扩展知识

### 1）hash 的底层编码

<<<<<<< HEAD
![hash 底层编码与切换](Redis面试题.assets/007-hash-structure.svg)
=======
![hash 底层编码与切换](assets/007-hash-structure.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

hash 底层有两种编码，数据小/大时自动切换：

- **listpack（压缩列表）**：元素少、value 短时用。把 field-value **紧凑地连续存储**在一段内存里，省内存、缓存友好，但每次读写要遍历查找，元素多了就慢。
- **hashtable（哈希表）**：元素多时用。真正的哈希表（数组 + 链表/链地址法），`HGET` 按哈希值 O(1) 定位，速度快但内存开销更大。

切换阈值由两个参数控制：

```bash
# redis.conf
hash-max-listpack-entries 512   # field 个数 ≤512 用 listpack
hash-max-listpack-value 64      # 单个 value ≤64 字节用 listpack
```

超过任一阈值，就从 listpack 升级为 hashtable。用 `OBJECT ENCODING key` 可查看当前编码。

### 2）hashtable 的渐进式 rehash（高频考点）

当 hashtable 里的元素越来越多，负载因子（元素数/桶数）过高时，为了保持查询效率，需要**扩容（rehash）**：把哈希表容量翻倍，重新分配桶，把旧表数据搬到新表。

Redis 的 dict 用**两个哈希表（ht[0]、ht[1]）**配合实现**渐进式 rehash**：

1. 触发扩容时，分配一个更大的 `ht[1]`；
2. 之后**每次对该 dict 的操作**（增删查）都顺带把 `ht[0]` 里的一部分桶「搬」到 `ht[1]`；
3. 全部搬完后，`ht[1]` 变成新的 `ht[0]`，回收旧表。

**为什么渐进式？** 如果一次性 rehash，大 hash（几百万字段）会**长时间阻塞主线程**，所有命令都得等。渐进式把搬迁摊到多次操作里，避免卡顿。Redis 默认是**扩容**（负载因子 ≥1 时）、**缩容**（负载因子 <0.1 时，`hash-max-listpack` 缩容或 `htneedsResize` 触发）。

### 3）常用命令

```bash
HSET user:1 name Tom             # 设单个字段
HMSET user:1 age 20 city SH      # 批量设（4.0 起 HSET 已支持多字段）
HGET user:1 name                 # 取单个字段
HMGET user:1 name age            # 批量取
HGETALL user:1                   # 取全部（大 hash 慎用，会阻塞）
HINCRBY user:1 age 1             # 对数字字段原子 +1
HDEL user:1 city                 # 删字段
HLEN user:1                      # 字段个数
HEXISTS user:1 name              # 判断字段是否存在
```

## 四、面试官追问

### 追问 1：hash 和 String 存对象，到底怎么选？

- **Hash**：字段需要**单独读写/更新**、字段较少时更合适（如购物车、用户资料），省流量。
- **String**：整体序列化存储，字段多且整体读写时更省内存（一个大 hashtable 的元数据开销比单条 String 大）。

经验法则：字段少、频繁改单字段 → Hash；字段多、整体读写 → String。

### 追问 2：渐进式 rehash 期间，新增的 key 放哪个表？

放**新表 ht[1]**。rehash 期间 `ht[0]` 只做「搬出」，新写入的数据直接进 `ht[1]`，这样 `ht[0]` 只减不增，rehash 一定能结束。

### 追问 3：rehash 什么时候触发？

dict 判断负载因子：**扩容**在「负载因子 ≥1，且没有正在执行 `bgsave`/`bgrewriteaof`」或「负载因子 ≥5」时触发（避免持久化期间 fork 的 copy-on-write 内存翻倍）；**缩容**在「负载因子 <0.1」时触发。核心就是「用得多就扩，用得少就缩」。

### 追问 4：为什么大 hash 用 HGETALL 会有风险？

HGETALL 要一次性返回所有 field-value，如果 hash 有几十万字段，会**阻塞主线程**（单线程执行命令），导致其他请求排队。大 hash 应改用 `HSCAN` 分批遍历，或避免把 hash 建得过大。

## 五、相关延伸知识点

- **listpack / ziplist**：Redis 紧凑存储结构的演进（7.0 用 listpack 替代 ziplist）。
- **dict 哈希表 + rehash**：Redis 全局的 key-value 也是用 dict 存，渐进式 rehash 是通用机制。
- **数据类型总览**：hash 与其他类型的区别（详见 005）。
- **HSCAN 遍历**：大集合安全遍历的游标方式。
