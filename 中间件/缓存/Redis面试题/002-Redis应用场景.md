# 002. Redis 通常应用于哪些场景？

## 一、回答逻辑（答题思路）

先一句话点明「Redis 是内存型 KV 存储，场景由它的数据结构和特性决定」→ 按「缓存 / 分布式锁 / 计数器 / 排行榜 / 会话存储 / 消息队列」几类分点讲，每类都点出**用了哪个数据结构 + 哪个核心命令**→ 最后收一句「能用但要注意的场景」（引出追问）。

## 二、标准回答

Redis 是一个基于内存的键值数据库，支持丰富的数据结构，因此应用场景很多，最典型的有这六类：

**1）缓存（最常用）**

把热点数据（DB 查询结果、页面片段、接口响应）缓存到 Redis，读请求先打 Redis，命中就直接返回，减轻数据库压力。核心是 `String` 类型：`SET key value EX 60`、`GET key`。

**2）分布式锁**

利用 `SET key value NX EX` 的**原子性**，只有第一个执行的客户端能加锁成功，实现跨进程的互斥。核心命令：`SET lock:xxx uid NX EX 10`，释放时配合 Lua 脚本校验再 `DEL`。

**3）计数器 / 限流**

利用 `INCR`/`INCRBY` 的原子自增做访问计数、点赞数、库存扣减、接口限流（滑动窗口计数）。例如 `INCR page:home:uv`。

**4）排行榜 / TopN**

利用 `ZSet`（有序集合）的**按分数排序**能力，`ZADD`、`ZRANGE`、`ZREVRANK` 轻松实现游戏排行榜、销量榜、热度榜。

**5）会话存储（Session）**

分布式系统里把用户 Session 存进 Redis，各服务实例共享，实现无状态横向扩展。用 `String` 或 `Hash`（一个用户一个 hash）存。

**6）消息队列**

`List` 的 `LPUSH + BRPOP`（阻塞弹出）可实现简单的生产-消费队列；Redis 5.0 的 `Stream` 提供了更完整的消息队列能力（消息 ID、消费组、ACK）。

> 一句话总结：**缓存、分布式锁、计数器、排行榜、会话、消息队列**，本质都是「内存 + 合适的数据结构」。

## 三、扩展知识

### 1）六类场景速览

<<<<<<< HEAD
![Redis 六大应用场景](Redis面试题.assets/002-application-scenarios.svg)
=======
![Redis 六大应用场景](assets/002-application-scenarios.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）每类场景的命令示例

```bash
# 1. 缓存
SET user:1001 '{"name":"Tom"}' EX 60     # 60 秒过期
GET user:1001

# 2. 分布式锁（NX=不存在才成功，EX=自动过期防死锁）
SET lock:order:1001 请求ID NX EX 30

# 3. 计数器 / 限流
INCR article:1001:views                  # 浏览量 +1
INCRBY stock:1001 -1                    # 库存 -1

# 4. 排行榜
ZADD rank 98 "张三" 95 "李四" 88 "王五"
ZREVRANGE rank 0 -1 WITHSCORES          # 从高到低取全部

# 5. 会话
HSET session:uid1001 name Tom age 20
HGETALL session:uid1001

# 6. 消息队列（List 阻塞式）
LPUSH queue:tasks "job1"
BRPOP queue:tasks 0                      # 阻塞等待，超时 0 表示永久
```

### 3）除这六类外，还有三类「高级数据结构」场景

- **BitMap 位图**：签到、在线状态、用户标签。`SETBIT user:login:20260101 1001 1`，统计用 `BITCOUNT`。
- **HyperLogLog**：海量数据的**基数统计**（去重计数），`PFADD` / `PFCOUNT`，有误差（0.81%）但极省内存。
- **GEO**：地理位置（附近的人、外卖范围），`GEOADD` / `GEOSEARCH`（6.2+）。

## 四、面试官追问

### 追问 1：缓存场景下，怎么处理缓存穿透、击穿、雪崩？

- **穿透**：查不存在的 key 导致请求打到 DB。解决：缓存空值（null，短过期）、布隆过滤器拦截。
- **击穿**：某个热点 key 过期瞬间大量请求打到 DB。解决：互斥锁重建缓存、热点 key 逻辑过期/不设过期。
- **雪崩**：大量 key 同一时间过期或 Redis 宕机。解决：过期时间加随机值、多级缓存、Redis 高可用（哨兵/集群）。

### 追问 2：Redis 做分布式锁有什么坑？

直接 `SET NX` + `DEL` 有两个问题：**锁被别人误删**（A 锁过期了 B 拿到锁，A 又去删了 B 的锁）和 **锁没自动续期**（业务还没执行完锁就过期了）。解决：删锁前用 Lua 脚本校验 value（自己加的才删），或用 Redisson 的看门狗（watchdog）自动续期。

### 追问 3：Redis 适合做消息队列吗？和 Kafka 比呢？

能做，但只是「轻量级」。Redis 的 List/Stream 适合小规模、对可靠性要求不高的场景；一旦需要**高吞吐、持久化、消费组管理、顺序保障**，就应选 Kafka/RocketMQ 这类专业 MQ。Redis 的 Stream 虽有消费组和 ACK，但持久化和吞吐仍不如专业 MQ。

## 五、相关延伸知识点

- **缓存三大问题**：穿透、击穿、雪崩（常被单独追问）。
- **Redis 为什么快**：内存 + 单线程 + IO 多路复用 + 高效数据结构，是它胜任缓存的基础。
- **持久化**：Redis 数据在内存，宕机会丢，需 RDB/AOF 兜底。
- **分布式锁的可靠性**：Redisson、RedLock（有争议）。
- **内存淘汰策略**：内存写满时的淘汰，与「过期删除」是两个概念。
