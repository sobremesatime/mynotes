# 033. 你在项目中使用的 Redis 客户端是什么？

## 一、回答逻辑（答题思路）

先直接报客户端名字 + 语言（Go 后端用 go-redis）→ 讲选它的理由（功能全、连接池、支持哨兵/集群/Pipeline）→ 讲一个具体使用细节（连接池配置、集群重定向）体现"真用过" → 顺手提一句其他语言的常见客户端做对比。

## 二、标准回答

我们项目是 **Go** 后端，Redis 客户端用的是 **go-redis**（现在主流用 **v9**，老项目 v8）。选它的原因：

- **功能最全**：原生支持字符串/哈希/列表/集合/ZSet 等所有数据结构，还内置 **Pipeline、事务、发布订阅、Lua 脚本、哨兵、集群**等高级能力。
- **连接池管理**：内置连接池，避免每次请求都新建 TCP 连接。
- **社区活跃、文档完善**，是 Go 生态事实上的标准客户端。

基础用法示例：

```go
import "github.com/redis/go-redis/v9"

rdb := redis.NewClient(&redis.Options{
    Addr:     "127.0.0.1:6379",
    Password: "",
    DB:       0,
    PoolSize: 100,          // 连接池大小
    MinIdleConns: 10,       // 最小空闲连接
})

ctx := context.Background()
rdb.Set(ctx, "key", "value", 0)
val, _ := rdb.Get(ctx, "key").Result()
```

如果是哨兵/集群部署，分别用 `redis.NewFailoverClient` / `redis.NewClusterClient`，客户端会自动做**主从发现**和**MOVED/ASK 重定向**。

## 三、扩展知识

### 1）连接池是怎么工作的，几个关键参数

连接池维护一批长连接复用，避免频繁 TCP 握手（Redis 是 TCP + 单线程，握手和命令都走网络，复用连接收益明显）。关键参数：

- **PoolSize**：连接池最大连接数（go-redis 默认 `10 * runtime.GOMAXPROCS`）。太小并发会排队，太大浪费内存/连接。
- **MinIdleConns**：最小空闲连接，避免冷启动时临时建连的延迟。
- **MaxIdleConns** / **ConnMaxIdleTime** / **ConnMaxLifetime**：空闲连接上限与回收策略，防止空闲连接被服务端 `timeout` 干掉后客户端还拿着"假活"连接。

### 2）客户端怎么感知集群/哨兵的拓扑变化

- **集群模式**：客户端缓存槽位（slot）映射。命令发到错误节点时，服务端返回 `MOVED`（槽位永久迁移，客户端更新本地映射）或 `ASK`（临时迁移，只对本次请求重定向）。
- **哨兵模式**：客户端订阅哨兵，主节点切换后哨兵通知，客户端重新连到新主节点。

### 3）其他语言的常见客户端

| 语言 | 客户端 | 特点 |
| --- | --- | --- |
| Java | **Jedis** | 轻量、简单，连接不是线程安全，需配合连接池 |
| Java | **Lettuce** | 基于 Netty，异步/响应式，线程安全 |
| Java | **Redisson** | 功能最丰富，分布式锁、布隆过滤器等高级封装 |
| Go | **go-redis** | 功能全、生态好（主流） |
| Go | **redigo** | 老牌、轻量，API 偏底层 |
| Python | **redis-py** | Python 标准选择 |
| Node | **ioredis** / **node-redis** | Node 生态常用 |

## 四、面试官追问

### 追问 1：客户端怎么处理连接断开/超时？

- 连接池里的连接发送命令时发现坏连接，会**自动重连**并重试（配置了重试次数时）。
- 关键是要设置**合理的超时**：`DialTimeout`（建连）、`ReadTimeout`/`WriteTimeout`（读写）。业务侧最好配合 **context 超时**，避免单个请求无限阻塞。

### 追问 2：Pipeline 在客户端是怎么用的？有什么好处？

客户端把多条命令**暂存到本地缓冲区**，一次性发给 Redis，服务端顺序执行后一次性返回，把 N 次网络往返（RTT）压成 1 次。go-redis 里：

```go
pipe := rdb.Pipeline()
pipe.Set(ctx, "a", "1", 0)
pipe.Incr(ctx, "count")
cmds, _ := pipe.Exec(ctx)
```

注意 Pipeline **不保证原子性**，要原子性得用 `TxPipeline`（MULTI/EXEC）或 Lua。

### 追问 3：为什么不用 redigo，或者 Jedis/Lettuce 之间怎么选？

- Go 侧：redigo 轻量但 API 偏底层、高级特性要自己拼；go-redis 类型安全、功能全，团队统一用它。
- Java 侧：Jedis 简单但连接非线程安全、同步阻塞；Lettuce 基于 Netty、线程安全、支持异步响应式；Redisson 则是在客户端封装了大量分布式组件，按需选。

## 五、相关延伸知识点

- **RESP 协议**：Redis 客户端与服务的通信协议（RESP2/RESP3）。
- **连接池原理**：池化复用、空闲回收、健康检查。
- **集群槽位与 MOVED/ASK**：客户端路由机制。
- **Pipeline vs 事务 vs Lua**：批量与原子性方案的区别。
