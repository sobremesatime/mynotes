# Etcd 注册中心

> 本文从「为什么需要注册中心」出发，层层递进讲解 Etcd 的定位、核心概念、一致性原理与实战落地，并用伪 Go 代码演示单体服务如何演进为微服务。

## 一、Etcd 概述

### 1.1 什么是 Etcd

- Etcd 是一个**分布式、高可用的 key-value 存储系统**，由 CoreOS 团队开发，使用 Go 语言编写。
- 与 Redis（偏向高速缓存）不同，Etcd 的核心价值是**强一致性**：它基于 **Raft 一致性算法**，保证多个节点上的数据强一致。
- 通过 **gRPC** 对外提供服务，原生支持**租约（Lease）**、**监听（Watch）**、事务、分布式锁等协调能力。
- 它是 Kubernetes 的底层存储（保存集群所有状态），也是微服务架构中最主流的注册中心之一。

### 1.2 定位：从"缓存"到"协调"

同样是 KV 存储，Etcd 与 Redis 的定位完全不同。对比三款常见中间件：

| 维度 | Redis | Zookeeper | Etcd |
| --- | --- | --- | --- |
| 定位 | 高性能缓存 / 数据结构 | 分布式协调 | 一致键值存储 + 服务发现 |
| 一致性 | 主从异步、最终一致 | ZAB 强一致 | Raft 强一致 |
| 实现语言 | C | Java | Go |
| 对外协议 | RESP | 自有协议 | gRPC（HTTP） |
| 变更通知 | pub/sub | Watch | Watch |

### 1.3 应用场景

- **服务注册与发现**：作为微服务的注册中心，维护服务实例的实时地址。
- **配置中心**：集中管理配置，配合 Watch 实现配置热更新。
- **分布式锁**：利用 Lease + 事务实现跨服务的互斥锁。
- **选主**：利用 Raft / 分布式锁实现主节点选举。
- **分布式协调**：如分布式 ID、任务调度协调等。

## 二、为什么需要注册中心（演进主线）

### 2.1 单体架构时代：模块间直接调用

早期一个服务就是一个进程，业务模块写在同一个进程里，通过**内部函数调用**互相协作，依赖的"地址"由代码结构天然决定，无需"查找"。

```go
// 单体服务：模块间直接函数调用，无需关心地址
type UserService struct{}
type OrderService struct{ user *UserService }

func main() {
    order := &OrderService{user: &UserService{}} // 同一进程内直接注入
    http.ListenAndServe(":8080", order.routes())
}

func (o *OrderService) GetUser(userID int) (*User, error) {
    return o.user.FindByID(userID) // 直接调用，不存在"找服务"的问题
}
```

### 2.2 微服务时代：服务地址不再固定

拆成微服务后，每个服务**独立部署、可水平扩容**，实例的 IP 和端口是**动态变化**的：扩容会新增实例、缩容会下线实例、宕机重启会更换地址。

```go
// 拆成微服务后，OrderService 通过 HTTP 调用 UserService
// 但 UserService 可能部署在 N 台机器上，地址动态变化
func (o *OrderService) GetUser(userID int) (*User, error) {
    // 问题：UserService 的地址写在哪？
    url := "http://192.168.1.10:8080/user/" + strconv.Itoa(userID) // ❌ 硬编码，不可维护
    resp, err := http.Get(url)
    // ...
}
```

### 2.3 核心问题：调用方怎么找到服务？

调用方（Consumer）需要一个机制，能**实时**知道被调用方（Provider）当前有哪些可用实例，这就是「服务发现」要解决的问题。

### 2.4 解决思路：引入"公共电话簿"

引入一个**独立的注册中心**，作为服务地址的"公共电话簿"：

- Provider 启动时把自己的地址**注册**进去；
- Consumer 调用前从注册中心**查询**当前可用实例；
- 实例变化时注册中心**实时通知** Consumer。

![](etcd.assets/01-monolith-to-microservice.svg)

## 三、服务发现的痛点：没有注册中心会怎样

如果把地址硬编码在配置里，会带来三类问题：

1. **扩容/缩容失效**：实例地址变了，配置必须手动改，运维成本高且易出错；
2. **故障无感知**：某个实例宕机，调用方不知道，仍会往"尸体"上发请求，导致调用失败；
3. **地址散乱**：实例地址分散在各调用方配置中，无法统一管理。

![](etcd.assets/02-service-discovery-problem.svg)

## 四、注册中心整体架构

注册中心解决的核心四件事：**注册、发现、健康检查、变更通知**。

- **注册（Register）**：Provider 启动时上报自己的 IP/端口/元数据，并周期性心跳续约。
- **发现（Discover）**：Consumer 查询某个服务的所有健康实例列表。
- **健康检查（Health Check）**：通过租约/心跳保证列表里只有"活着"的实例。
- **变更通知（Watch）**：实例上下线时，实时推送给订阅者。

![](etcd.assets/03-registry-architecture.svg)

## 五、Etcd 核心概念与术语

### 5.1 key / value

Etcd 本质上是一个 KV 存储，key 是字符串路径，value 是字符串（通常存放 JSON 序列化后的元数据）。

```text
/registry/services/order/192.168.1.10:8080
  ->  {"name":"order","ip":"192.168.1.10","port":8080,"status":"UP","weight":100}
```

### 5.2 prefix（前缀目录）

Etcd 的 key 空间是扁平的，通过**前缀**模拟"目录"结构，可以按前缀一次查询一批 key（例如某个服务下的所有实例）。

### 5.3 revision（全局递增版本号）

Etcd 每次修改（增/删/改）都会产生一个**全局单调递增的版本号** revision，用来提供：

- **顺序性保证**：事件按 revision 顺序下发；
- **不丢事件的 Watch**：从某个 revision 开始监听，历史事件也不会漏。

### 5.4 lease（租约）

租约 = 一段带过期时间的"生命契约"。key 绑定 lease 后，如果 lease 到期且没续约，key 会被**自动删除**，用来做健康检查（服务挂掉自动下线）。

- 一个 lease 可被多个 key 共用（如一个服务实例注册多个 key，共用一个 TTL）。

### 5.5 watch（监听）

客户端可以监听某个 key 或前缀，当数据变化时，Etcd 通过 gRPC 流**实时推送事件**，用于配置热更新、服务列表变更通知。

## 六、Etcd 如何保证一致性：Raft

### 6.1 为什么需要一致性

注册中心保存的是"谁在提供服务"这类关键元数据。如果多节点数据不一致，调用方可能拿到过期地址，导致调用失败。所以注册中心必须是**强一致**的。

### 6.2 Raft 核心机制

Raft 把一致性问题拆成三个子问题，通过**多数派（过半）**原则保证安全：

1. **Leader 选举**：集群由唯一的 Leader 处理写请求；
2. **日志复制**：Leader 把日志复制到多数节点后才提交；
3. **安全性**：拥有最新日志的节点才能当选 Leader。

![](etcd.assets/04-raft-cluster.svg)

### 6.3 Leader 选举机制

#### 1）先澄清：是「谁」在选「谁」

- **Leader 是 Etcd 集群内部的 etcd 节点之间选出来的**，候选者只有 etcd 节点（生产上通常 3 个或 5 个）。
- 业务服务（Provider / Consumer）只是**客户端**，全程不参与选举——它们只是往集群里读写 key 的人。
- 三种角色：**Follower**（默认状态）、**Candidate**（竞选状态）、**Leader**（当选状态），角色会动态切换。
- **任期（term）**：一个单调递增的整数，每发起一次选举就 +1，是 Raft 的逻辑时钟；消息都携带 term，节点发现对方 term 更大时会更新自己的 term 并降级为 Follower。

容易混淆的一点：另有「业务选主」（在多个 Provider 实例里选一个主去跑定时任务），那是 **Provider 之间**的事，Etcd 只是提供分布式锁等工具来实现它，跟 Etcd 集群内部谁是 Leader 是两码事。

#### 2）选举的触发与流程

- **心跳间隔**固定（etcd 默认 100ms）：Leader 周期性向所有 Follower 发心跳，证明「我还在」。
- **选举超时**随机（etcd 默认 1000ms 左右）：Follower 在该时间内没收到心跳，就认为 Leader 失联，开始竞选。
- 超时时间**随机化**是为了避免所有节点同时超时、同时竞选，导致选票被瓜分（split vote）。

流程：

1. Follower 心跳超时 → 变成 **Candidate**，`term += 1`；
2. 投自己一票，并**并行**向其他节点发送 `RequestVote`；
3. 拿到**多数票**（N/2+1）→ 成为 Leader；
4. Leader 立即发心跳宣示地位；若选票被瓜分则随机等待后重来。

![](etcd.assets/05-raft-election.svg)

#### 3）投票规则（关键）

节点收到 `RequestVote` 时，必须**同时满足**三条才会投出这一票：

1. 候选人的 term **大于**我的 currentTerm；
2. 我这一个 term 里**还没投过票**（先到先得）；
3. 候选人的日志**不比我旧**（最后一条日志的 term / index 至少一样新）。

第 3 条是关键：它保证「日志最新的节点 + 多数票」才能当选，从而**已提交的数据不会因换届而丢失**。

#### 4）教科书 Raft 的坑：捣乱节点（Disruptive Server）

注意，投票规则里**没有「我有健康的 Leader 就拒绝」这一条**。所以按最原始的 Raft：

- 一个被网络隔离的 Follower 会因心跳超时**不断给自己加 term 并发起竞选**；
- 其他节点看到更高 term，会更新自己的 term 并投票 → 哪怕现任 Leader 好好的，也会被硬生生挤下台；
- 隔离节点反复超时、反复竞选，集群就会**反复换届**。

这正是 Raft 论文明确指出的 **disruptive server（捣乱节点）** 问题。

#### 5）etcd 的解法：Pre-Vote 预投票 + CheckQuorum

etcd 及主流实现都做了两处加固：

- **Pre-Vote（预投票）**：Candidate 超时后**先不给自己加 term**，而是发 `PreVote(term+1)` 试探——「如果换届，你们会投我吗？」。最近收到过 Leader 心跳的节点直接回复**拒绝**。隔离节点永远拿不到预投票多数，于是**不增加 term、也不发起正式选举**，集群不受影响。
- **CheckQuorum**：Leader 只有在**联系不上多数派**时才主动退位；多数派健康时 Leader 稳坐，少数派的折腾无效。

#### 6）一个隔离节点的最终命运

- **隔离期间**：反复尝试预投票、反复失败，集群照常服务；
- **网络恢复后**：收到 Leader 更高 term 的日志复制请求 → 自动降为 Follower，并被日志复制**追平**（补齐落后数据）；
- **若是进程卡死 / 磁盘慢**：表现为长期拉不到票，运维上视为该节点故障，需要修复或替换。

![](etcd.assets/08-isolated-follower-prevote.svg)

#### 7）关键参数（etcd 默认值）

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `--heartbeat-interval` | 100ms | Leader 发心跳的间隔 |
| `--election-timeout` | 1000ms | Follower 判定 Leader 失联的超时（会随机抖动） |
| 多数派 quorum | N/2+1 | 3 节点需 2 票，5 节点需 3 票 |

> 一句话总结：**Leader 是 etcd 节点自己选自己的「内部管家」，不是从业务服务里选的；少数派想掀桌子，多数派根本不理它。**

### 6.4 写入流程（日志复制）

1. 客户端的写请求发给 Leader；
2. Leader 先把日志写到本地，再**并行**复制给各 Follower；
3. **多数节点**确认写入后，Leader 提交该日志并返回客户端成功；
4. 未同步到多数的日志，即便已写入，也可能因新 Leader 产生而被丢弃（保证**已提交**的数据不丢）。

### 6.5 与 Zookeeper 的 ZAB 对比

| | Raft（Etcd） | ZAB（Zookeeper） |
| --- | --- | --- |
| 易懂性 | 强调可理解性，概念清晰 | 相对复杂 |
| 一致性 | 强一致，多数派提交 | 强一致，多数派提交 |
| 客户端 | HTTP/gRPC，生态好 | 自有协议，客户端较重 |

## 七、服务注册与发现全流程

### 7.1 服务注册 + 租约续约（时序）

1. Provider 启动，向 Etcd 写入自己的地址 key，并**绑定一个租约（TTL=10s）**；
2. Provider 启动后台协程，**周期性续约**（如每 3s keepalive 一次）；
3. Provider 正常运行时，key 始终存在；
4. Provider 宕机，不再续约 → TTL 到期 → Etcd **自动删除**该 key，实现"自动下线"。

![](etcd.assets/06-register-lease.svg)

### 7.2 服务发现 + 负载均衡

1. Consumer 通过 `Get(前缀)` 拿到某服务的所有实例列表；
2. 同时 `Watch(前缀)` 订阅变更，实例上下线时实时更新本地列表；
3. 调用时在本地列表上做**负载均衡**（轮询 / 随机 / 加权）。

## 八、深入实战（Go 伪代码）

### 8.1 服务注册（Provider）

```go
import "go.etcd.io/etcd/client/v3"

func Register(cli *clientv3.Client, service, addr string) {
    // 1. 创建 10 秒租约
    lease, _ := cli.Grant(context.Background(), 10)
    leaseID := lease.ID

    // 2. 写入服务地址，并绑定租约
    key := "/registry/services/" + service + "/" + addr
    cli.Put(context.Background(), key, addr, clientv3.WithLease(leaseID))

    // 3. 后台协程周期性续约（心跳）
    keepAliveCh, _ := cli.KeepAlive(context.Background(), leaseID)
    go func() {
        for range keepAliveCh {
            // 续约成功，保持存活
        }
        // 通道关闭 = 租约丢失，此时应重新注册
    }()
}
```

### 8.2 服务发现 + Watch（Consumer）

```go
func Discover(cli *clientv3.Client, service string) {
    prefix := "/registry/services/" + service + "/"

    // 1. 初始拉取全部实例
    resp, _ := cli.Get(context.Background(), prefix, clientv3.WithPrefix())
    var instances []string
    for _, kv := range resp.Kvs {
        instances = append(instances, string(kv.Value))
    }

    // 2. 持续监听变更，实时更新本地列表
    watchCh := cli.Watch(context.Background(), prefix, clientv3.WithPrefix())
    for wresp := range watchCh {
        for _, ev := range wresp.Events {
            switch ev.Type {
            case clientv3.EventTypePut:    // 实例上线
                instances = appendIfAbsent(instances, string(ev.Kv.Value))
            case clientv3.EventTypeDelete: // 实例下线
                instances = remove(instances, string(ev.Kv.Value))
            }
        }
        // 用最新的 instances 做负载均衡调用
    }
}
```

### 8.3 从单体到微服务的完整切换

把 2.1 的单体调用改造成走注册中心，OrderService 不再关心 UserService 的具体地址：

```go
// 切换后：OrderService 只依赖注册中心返回的实例列表
func (o *OrderService) GetUser(userID int) (*User, error) {
    addr := o.registry.PickOne("user-service")   // 本地列表上负载均衡选一个
    url := "http://" + addr + "/user/" + strconv.Itoa(userID)
    resp, err := http.Get(url)
    // ...
}
```

## 九、常见问题与踩坑

- **租约续约失败**：KeepAlive 失败要重试，否则服务会被误判下线。
- **只查一次不监听**：实例列表必须用 Watch 实时更新，不能只 `Get` 一次。
- **调用不健壮的实例**：拿到的地址可能即将过期，客户端要做超时与重试。
- **容量与连接数**：Etcd 适合存元数据量级的数据，不要存大 value。
- **一致性有代价**：写要走 Leader + 多数派，吞吐不如 Redis，**不要当缓存/高频 KV 用**。
- **配置中心场景**：优先用 Watch 推送，而不是频繁轮询。

## 十、总结

1. **为什么出现**：微服务里实例地址动态变化，硬编码 IP 无法维护，需要一个"公共电话簿"来做服务发现。
2. **解决什么问题**：注册、发现、健康检查、变更通知 —— 让调用方实时拿到可用的服务实例列表。
3. **带来什么效果**：服务上下线对调用方透明，实现无感扩缩容，是微服务架构的基础设施。
4. **核心概念**：key/value、prefix、revision、lease、watch。
5. **一致性原理**：Raft 的 Leader 选举 + 日志复制 + 多数派提交，保证注册数据强一致。
6. **选举加固**：Leader 由 etcd 节点之间选举产生（业务服务只是客户端）；etcd 用 **Pre-Vote + CheckQuorum** 防止被隔离的少数派节点搅乱换届（即基础 Raft 的 disruptive server 问题）。
7. **关键设计**：租约（TTL + 续约）实现自动下线，Watch 实现变更实时推送。
8. **选型边界**：Etcd 强在"一致协调"，Redis 强在"高速缓存"，两者定位不同、不要混用。

---

> 注册中心解决的是「**服务在哪里**」的问题。理解它，就理解了微服务架构里最关键的一块地基。