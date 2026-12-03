# 016. Kafka 的副本机制是怎样的？Leader 和 Follower 如何工作？

## 一、回答逻辑（答题思路）

先一句话给结论（每个分区有多个副本，一个 Leader 对外读写、其余 Follower 被动同步，副本跨 Broker 分布实现容灾）→ 讲清楚 Leader/Follower 的分工和同步方式 → 讲清楚副本分布在多 Broker 的意义 → 最后点出副本数、ISR 与可靠性的关系。

## 二、标准回答

**副本（Replica）**：为了保证数据不丢、服务不中断，Kafka 给每个分区维护**多个副本**。这些副本内容一致，但**只有一个是 Leader，其余是 Follower**。

**Leader 与 Follower 的分工：**

- **Leader**：该分区**唯一对外提供读写**的副本。所有生产者的写入、消费者的读取都只走 Leader。
- **Follower**：**被动**从 Leader 拉取数据，保持和 Leader 同步；不对外服务，随时准备在 Leader 挂了之后被选举为新 Leader。

**副本的分布规则（核心）：**

- 同一分区的多个副本**必须分布在不同的 Broker**上，否则一台 Broker 挂了，这个分区的所有副本一起没，副本就失去意义。
- 所以「3 副本」意味着同一分区在 3 台不同 Broker 上各存一份。

**同步机制：**

Follower 通过**拉取（Fetch）**的方式，持续从 Leader 同步最新消息，并维护自己的 **LEO（Log End Offset）** 和 **HW（High Watermark，高水位）**。只有被 **ISR（同步副本集合）** 认可的 Follower，才有资格在 Leader 挂了时接任（见 017）。

**副本数怎么定：**

由 Topic 的 `replication-factor` 决定，生产一般设 **3**（1 Leader + 2 Follower）。副本越多可靠性越高，但存储和网络开销也越大。

> 一句话总结：一主多从，Leader 对外读写、Follower 被动同步，副本跨 Broker 分布，靠 ISR 保证数据一致和故障可切换。

## 三、扩展知识

### 1）副本机制图

读写只走 Leader，Follower 从 Leader 拉取同步，副本分散在不同 Broker：

![Kafka 副本机制与 Leader/Follower](Kafka面试题.assets/016-replica-leader-follower.svg)

### 2）为什么读写只走 Leader，不走 Follower

这是为了保证**分区内顺序**和**一致性**：只有一个写入入口（Leader），消息顺序就是 Leader 的写入顺序，不会出现多副本并发写导致的分歧。Follower 只做同步，简化了「多副本如何保持一致」这个难题（用 Leader 的单点写入来串行化）。

### 3）HW（高水位）与 LEO 的关系

- **LEO**：副本日志的最新位置（下一条消息位置）。
- **HW**：所有 ISR 副本中 **LEO 的最小值**，表示"所有同步副本都已确认"的位置，消费者只能读到 HW 之前的消息。

Leader 的 HW 由 ISR 里最慢的 Follower 决定，这保证「消费者读到的，一定是多数副本都有的」，Leader 挂了切到新 Leader 也不会丢已读数据。

### 4）Follower 落后怎么办

Follower 拉取速度跟不上 Leader 时，会从 **ISR** 里被踢出（落后超过 `replica.lag.time.max.ms`，默认 30s）。被踢出的 Follower 不能再当 Leader 候选，等它追上来再重新加入 ISR。这样保证故障时只能选"数据足够新"的副本接任（见 017）。

## 四、面试官追问

### 追问 1：Leader 挂了怎么处理？

Controller 从该分区的 **ISR** 副本里选一个新 Leader（通常选数据最新的），更新集群元数据，生产者和消费者重新路由到新 Leader 继续读写。整个过程由副本机制 + Controller 协作完成（见 025、026）。

### 追问 2：副本数越多越好吗？

不是。副本越多可靠性越高，但**存储成本、网络同步开销、写入延迟**都上升（`acks=all` 要等更多副本确认）。生产一般在可靠性和成本间取平衡，**3 副本**是常见默认值。

### 追问 3：Follower 为什么不对外提供读服务？

一是**一致性**：Follower 可能落后于 Leader，读它可能读到旧数据；二是**简化设计**：读写集中到 Leader，避免"多副本都服务读"带来的读一致性问题。不过 Kafka 也提供了 **follower 读**（`replica.fetch`，Kafka 2.4+，主要为了跨机房本地读），默认仍走 Leader。

### 追问 4：如果所有副本都在同一台 Broker 上会怎样？

那台 Broker 一挂，整个分区**所有副本一起丢失**，数据彻底没救。所以 Kafka 强制要求副本分散在不同 Broker（且 `replication-factor ≤ Broker 数`）。部署时也要注意机架感知（`rack`），避免所有副本落在同一机架/机房。

## 五、相关延伸知识点

- **ISR 机制**：同步副本集合与选主资格（见 017）。
- **Acks 配置**：acks 与副本确认的关系（见 019）。
- **高可用与 Broker 故障转移**：副本如何实现容灾（见 025）。
- **优先副本选举**：Leader 分布优化（见 018）。
- **消息丢失处理**：副本与不丢消息的关系（见 020）。
