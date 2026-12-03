# 024. Kafka 的 Exactly-Once（恰好一次）语义是怎么实现的？

## 一、回答逻辑（答题思路）

先一句话给结论（Exactly-Once 分两层：生产端靠「幂等 + 事务」做到，端到端靠「消费-处理-生产 + 把 offset 提交纳入事务」做到）→ 先讲清楚三种投递语义（at-most/at-least/exactly）→ 重点讲 consume-transform-produce 模式如何把 offset 提交和结果输出做成原子 → 最后点出实现成本与局限。

## 二、标准回答

**三种投递语义：**

- **at-most-once（至多一次）**：可能丢，不重复（先提交后处理）。
- **at-least-once（至少一次，Kafka 默认）**：可能重复，不丢。
- **exactly-once（恰好一次）**：既不丢也不重复。

**Kafka 的 Exactly-Once 分两层理解：**

**1）生产端 Exactly-Once（幂等 + 事务）**

- **幂等 Producer** 保证单分区内重试不重复（见 022）。
- **事务 Producer** 保证跨分区的一批写入要么全提交、要么全回滚（见 023）。
- 两者结合 = "生产者写入的 Exactly-Once"。

**2）端到端 Exactly-Once（消费-处理-生产，consume-transform-produce）**

这是 Kafka Streams 用到的核心模式：一个应用**从 Kafka 消费 → 处理 → 把结果再写回 Kafka**。要实现端到端精确一次，关键是让「**消费的 offset 提交**」和「**处理结果的写入**」成为**同一个事务**：

- 在事务内 `send` 结果消息，同时用 `producer.sendOffsetsToTransaction()` 把**消费的 offset 也纳入事务**。
- 提交事务时：结果消息和 offset 一起提交；失败回滚时：结果消息作废、offset 也不前进，下次重来。
- 这样就不会出现"结果写成功了但 offset 没提交导致重复"或"offset 提交了但结果没写成功导致丢"。

> 一句话总结：生产端 Exactly-Once 靠幂等 + 事务；端到端 Exactly-Once 靠「消费-处理-生产」把 offset 提交与结果输出放进同一事务。

## 三、扩展知识

### 1）三种语义与 Exactly-Once 实现图

从 at-least-once 到 exactly-once 的关键：把 offset 提交和结果写入原子化：

![Exactly-Once 语义与实现](Kafka面试题.assets/024-exactly-once.svg)

### 2）为什么单纯幂等做不到端到端 Exactly-Once

幂等只保证"**生产端**写入不重复"，不涉及"**消费端**处理了几次"。端到端的重复来自「消费后处理、处理后再写」这条链路，即使写入是幂等的，如果 offset 提交和结果写入不同步，仍会重复或丢。所以必须用事务把**消费进度和结果输出绑定**。

### 3）Kafka Streams 怎么用它

Kafka Streams 默认就提供 **exactly-once** 处理语义（`processing.guarantee=exactly_once`）：它内部自动用事务，把「源 offset 提交」和「sink 结果写入」放进同一事务，配合 `read_committed` 隔离，实现流处理的精确一次（见 036）。

### 4）实现成本与局限（要能说清楚）

- **成本**：事务引入协调器通信、事务日志、marker 等开销，吞吐下降；需要下游消费配 `read_committed`。
- **局限**：Exactly-Once 只覆盖「Kafka → Kafka」的流处理链路；一旦结果写到了**外部系统（DB、Redis）**，Kafka 事务管不到，仍需靠**外部系统的幂等/事务**配合（比如用唯一键去重、或本地事务）。

## 四、面试官追问

### 追问 1：Kafka 默认是哪种语义？怎么做到的？

默认 **at-least-once（至少一次）**。靠"先处理、后提交 offset"保证不丢，代价是可能重复。要在默认基础上逼近"恰好一次"，生产端用幂等 + 事务，消费端用业务幂等。

### 追问 2：端到端 Exactly-Once 的核心难点是什么？

难点在于「**消费 offset 提交**」和「**处理结果写入**」这两个动作**跨系统、非原子**。解决思路是用 Kafka 事务把二者放进**同一个事务**（`sendOffsetsToTransaction`），让它们同生共死。

### 追问 3：结果写到数据库还能 Exactly-Once 吗？

Kafka 的 Exactly-Once **只覆盖 Kafka 内部**。写到数据库时，Kafka 事务管不到 DB，需要额外手段：要么业务幂等（唯一键去重），要么把"写 DB"和"提交 offset"放到**本地事务**里（如 DB 事务提交成功再提交 offset，或反过来用 outbox 模式）。严格说跨 Kafka 和外部系统没有原生 Exactly-Once。

### 追问 4：Exactly-Once 会影响性能吗？

会。事务 + 幂等带来额外开销，吞吐通常低于 at-least-once。所以不是所有场景都要 Exactly-Once，只有真正需要精确一次的场景（如资金流水、状态同步）才用，普通日志/埋点用 at-least-once 即可。

## 五、相关延伸知识点

- **幂等性 Producer**：生产端精确一次的基础（见 022）。
- **事务机制**：跨分区原子写（见 023）。
- **重复消费与幂等**：消费端幂等兜底（见 021）。
- **消息丢失处理**：三种语义与可靠性（见 020）。
- **Kafka Streams**：内置 exactly-once 处理语义（见 036）。
