# 008. Redis 和 Memcached 有哪些区别？

## 一、回答逻辑（答题思路）

先一句话给结论「都是内存缓存，但 Redis 是功能更全的数据结构服务器，Memcached 是专注 KV 的纯缓存」→ 从**数据类型 / 持久化 / 线程模型 / 集群 / 内存管理 / value 大小**几个维度对比 → 最后落到「怎么选型」。

## 二、标准回答

Redis 和 Memcached 都是高性能的内存缓存，核心区别如下：

| 维度 | Redis | Memcached |
|------|-------|-----------|
| 数据类型 | **丰富**：String/List/Hash/Set/ZSet/Stream 等 | 仅 **String（key-value）**，value 是纯二进制 |
| 持久化 | 支持 **RDB / AOF**，可持久化到磁盘 | **不支持**，进程重启数据全丢 |
| 线程模型 | 命令执行**单线程**（6.0 起网络 IO 多线程） | **多线程**，多核利用率高 |
| 集群 | 原生 **Redis Cluster**（分片 + 主从） | 无原生集群，靠客户端一致性哈希/代理 |
| 内存管理 | 有 **内存淘汰策略**（LRU/LFU 等 8 种） | 只支持 **LRU**（新版支持 slab 按块分配） |
| 单 value 上限 | 最大 **512MB** | 默认 **1MB**（可调） |
| 数据结构 | SDS、跳表、listpack 等 | slab 分配器（固定大小 chunk，有内存碎片） |
| 数据备份/事务 | 支持事务、Lua 脚本、pub/sub | 不支持 |

> 一句话总结：**Memcached 是「纯 KV 缓存」，Redis 是「数据结构服务器」——功能、持久化、集群、数据结构全面更强，Memcached 只在纯多线程高吞吐场景有点优势**。

## 三、扩展知识

### 1）核心区别速览

<<<<<<< HEAD
![Redis vs Memcached](Redis面试题.assets/008-redis-vs-memcached.svg)
=======
![Redis vs Memcached](assets/008-redis-vs-memcached.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）几个重点区别展开

**① 数据类型：最本质的区别**

Memcached 只能存 key-value 字符串，存对象要先序列化、取出来再反序列化，改一个字段要整存整取。Redis 有 Hash/List/Set/ZSet 等，能做排行榜、消息队列、分布式锁这些 Memcached 做不了的事。

**② 持久化：决定了能不能当「数据库」用**

Redis 有 RDB（快照）和 AOF（追加日志）两种持久化，宕机能恢复数据，所以能承担一些「不能丢」的数据。Memcached 纯内存、重启即丢，只能做「丢了也没关系」的缓存。

**③ 线程模型：各有取舍**

Redis 命令执行单线程，简单、无锁竞争、天然原子，但单个慢命令会阻塞全局；Memcached 是多线程，能更好利用多核 CPU，但在大数据量下依然受网络瓶颈限制，且要处理锁。

**④ 内存管理：Memcached 的 slab 会碎片化**

Memcached 用 **slab allocator**，按 value 大小分「块」（chunk），同类大小放一起。好处是内存分配快、避免频繁 malloc；坏处是**固定 chunk 大小会浪费内存**（存 100 字节也要占 128 字节的块），且跨块有碎片。Redis 用 jemalloc + 多种紧凑数据结构，内存利用更精细。

### 3）怎么选型

- 只做**纯 KV 缓存**、value 都是简单字符串、追求极限吞吐、能接受重启丢数据 → 可选 Memcached。
- 需要**丰富数据结构、持久化、集群、分布式锁、排行榜、消息队列**等能力 → 选 **Redis**。

> 现状：**绝大多数新项目默认选 Redis**，Memcached 主要在一些老系统或纯缓存场景里还有使用。

## 四、面试官追问

### 追问 1：Memcached 为什么不支持持久化？

Memcached 的设计定位就是**纯缓存**，缓存数据是「可重建」的，丢了就去 DB 再查。加持久化会引入磁盘 IO 开销，违背它「极简、极快」的设计初衷，所以刻意不做。

### 追问 2：都说 Redis 单线程，那多核机器上 Redis 是不是浪费 CPU？

单进程确实只能用一个核（命令执行）。多核机器上可以：**一个机器跑多个 Redis 实例**，或者用 **Redis Cluster** 分片，把不同 key 分到不同实例/不同核上，实现多核并行。

### 追问 3：Memcached 的多线程就比 Redis 快吗？

不一定。两者都是内存操作，吞吐瓶颈通常在**网络 IO**，不是 CPU。所以单线程的 Redis 也能到 10W+ QPS，和 Memcached 在同一量级。Memcached 多线程的优势主要在 CPU 密集型 value 处理（如压缩、大 value）时更明显。

### 追问 4：Redis Cluster 和 Memcached 的一致性哈希有什么区别？

Redis Cluster 是**服务端原生分片**，数据按 **16384 个 hash slot** 分布，支持自动 failover、主从复制；Memcached 没有服务端集群，靠**客户端**用一致性哈希把 key 映射到不同节点，节点挂了数据就丢（除非客户端做备份）。

## 五、相关延伸知识点

- **Redis 为什么快**：内存 + 单线程 + IO 多路复用（详见 003）。
- **Redis 持久化**：RDB 与 AOF 的原理与取舍。
- **内存淘汰策略**：Redis 8 种淘汰策略（LRU/LFU 等）。
- **Redis Cluster**：hash slot 分片、gossip 协议。
