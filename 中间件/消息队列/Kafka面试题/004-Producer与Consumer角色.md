# 004. Kafka 的 Producer 和 Consumer 分别扮演什么角色？

## 一、回答逻辑（答题思路）

先一句话给结论（Producer 负责"往对的分区写消息"，Consumer 负责"按 offset 拉消息"，两者都只跟分区 Leader 交互）→ 分别讲 Producer 的核心职责（分区、序列化、批量、确认）和 Consumer 的核心职责（订阅、拉取、offset、组）→ 最后点出 Kafka 是「拉模型」这个关键差异。

## 二、标准回答

**Producer（生产者）**：向 Kafka 写入消息的客户端。它要做四件事：

**1）分区路由**：决定消息写到哪个分区。有 key 就 `hash(key) % 分区数`，没 key 就轮询/sticky。

**2）序列化**：把业务对象序列化成字节（key 和 value 各自用 serializer，如 String/JSON/Avro）。

**3）批量发送**：消息不是一条条发，而是先攒到内存缓冲（`buffer.memory`，默认 32MB），满足 `batch.size`（默认 16KB）或 `linger.ms`（默认 0ms）就成批发出，提升吞吐。

**4）可靠性确认**：通过 `acks` 和 `retries` 控制发送可靠性——等 Leader/ISR 确认才算成功，失败自动重试（结合幂等避免重复）。

**Consumer（消费者）**：从 Kafka 读取消息的客户端。它的核心职责：

**1）订阅 Topic**：`subscribe` 一个或多个 Topic，或 `assign` 手动指定分区。

**2）拉取消息（Pull 模型）**：消费者**主动拉取**（不是 Broker 推），批量 `poll`，自己控制拉取节奏，能天然做消费限速和反压。

**3）维护 offset**：记录"消费到哪个位置"，消费后提交 offset（自动或手动），下次从这继续。

**4）加入消费组**：多个消费者组成 **Consumer Group**，组内分摊 Topic 的分区，实现负载均衡与横向扩展。

**关键差异：Kafka 是拉模型**，不像 RabbitMQ 是推模型。消费者按 `max.poll.records` 批量拉取，消费完再拉，天然抗堆积、可反压。

> 一句话总结：Producer 管"写"（路由 + 序列化 + 批量 + 确认），Consumer 管"读"（订阅 + 拉取 + offset + 组），读写都只对接分区 Leader。

## 三、扩展知识

### 1）Producer 和 Consumer 都不直接感知 Follower

无论生产还是消费，客户端都只跟**分区的 Leader 副本**打交道。谁当 Leader 由 Controller 决定，客户端通过元数据请求拿到「哪个 Broker 是哪个分区的 Leader」后，把读写请求发到对应 Broker。Follower 只在后台同步，不对外服务。这样保证每个分区只有一条写入路径，顺序不会乱。

### 2）Consumer 的两种订阅方式（易混点）

- **subscribe（订阅）**：只指定 Topic，由 Consumer Group 协调器**自动分配分区**，支持自动再均衡（Rebalance），是主流用法。
- **assign（手动指定）**：手动指定消费哪些分区，**不参与组协调**，也不会 Rebalance，适合需要完全控制分区的场景（但失去自动容灾）。

### 3）为什么 Kafka 选拉模型而不是推模型

拉模型（Pull）的好处：消费者**自己控制消费速度**，处理不过来就少拉/不拉，天然反压；Broker 不用维护每个消费者的推送队列和状态，更简单、吞吐更高。代价是消费者需要**轮询**，可能有一点拉取延迟（靠长轮询 `fetch.max.wait.ms` 缓解）。

## 四、面试官追问

### 追问 1：Producer 是同步发送还是异步发送？

两者都支持，且**默认是异步**。`send()` 返回一个 Future，可以 `get()` 阻塞等结果（同步），也可以传 callback 异步回调。生产上一般用异步 + 回调处理结果，性能最好。

### 追问 2：Consumer 拉取消息时是怎么知道从哪开始的？

靠 offset 提交。新消费者组默认从 `auto.offset.reset` 策略开始：`latest`（从最新开始，只消费新消息）或 `earliest`（从最早开始，全量回放）。之后每次消费完提交 offset，重启就从上次提交的位置继续。

### 追问 3：Producer 和 Consumer 能直接用 TCP 连 Broker 吗？需要其他组件吗？

客户端连的是 Broker 的 **bootstrap.servers**（任意一台或几台 Broker），先通过它拿到集群元数据（各分区的 Leader 在哪），之后直接和对应 Broker 通信。不依赖 ZooKeeper，客户端不再直接连 ZooKeeper（老版本消费者才连 ZK）。

## 五、相关延伸知识点

- **Producer 发送流程与批量发送**：完整写入链路与批量机制（见 005）。
- **Consumer 订阅与消费模式**：Pull 模型与消费方式细节（见 006）。
- **Acks 配置**：Producer 可靠性确认（见 019）。
- **Offset 与消费进度**：消费进度管理（见 012）。
- **Consumer Group 与负载均衡**：消费者组模型（见 013）。
