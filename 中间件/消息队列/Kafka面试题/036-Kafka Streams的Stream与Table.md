# 036. Kafka Streams 的 Stream 和 Table 有什么区别？

## 一、回答逻辑（答题思路）

先一句话给结论（Stream 是"不可变的追加事件流"，Table 是"可更新的当前状态表"，二者是同一事实的两种视角）→ 讲清楚 Stream 和 Table 的本质区别 → 讲二者的转换关系（Stream ↔ Table 的 Duality 二元性）→ 最后点出它们在 Kafka 里的落地（Topic vs Compacted Topic）。

## 二、标准回答

**Kafka Streams** 是 Kafka 官方提供的**流处理库**，你把它当普通依赖引入应用，就能对 Kafka 的数据做实时转换、聚合、过滤等处理。它的两个核心抽象是 **Stream** 和 **Table**。

**Stream（流）**：

- 一条**不可变的、只追加**的事件序列，每条记录是一个**独立的事实**（发生了什么）。
- 类比：数据库的 **binlog/变更日志**、一份流水账单。
- 比如"用户点击了 X""订单创建了"，每条都是新事件，不断追加。

**Table（表）**：

- 一个**可更新**的状态视图，每个 key 对应一个**当前最新值**（现在的状态是什么）。
- 类比：数据库的**当前快照/表**、账户余额表。
- 比如"用户 U 的当前余额是 100"，新的更新会**覆盖**旧值。

**核心区别（高频考点）：**

| 维度 | Stream | Table |
|------|--------|-------|
| 语义 | 不可变事件流 | 可更新状态表 |
| 记录 | 每条都是新增 | 同 key 覆盖 |
| 类比 | 流水/binlog | 快照/余额表 |
| 落盘 | 普通 Topic | **Compacted Topic**（保留最新值） |

**Stream ↔ Table 的二元性（Duality）：**

二者本质是**同一事实的两种视角**，可以互相转换：

- **Table = Stream 的聚合**：把流按 key 做最新值聚合，就得到表。
- **Stream = Table 的变更**：把表每次更新记录成事件，就得到流。
- 举例：一笔笔转账记录（Stream）→ 聚合出每个账户余额（Table）；余额每次变化（Table 更新）→ 又生成变更事件（Stream）。

> 一句话总结：Stream 是"发生了什么"的追加事件流，Table 是"现在是什么"的可更新状态表，二者可互相转换，本质是同一事实的两种视角。

## 三、扩展知识

### 1）Stream 与 Table 对比图

不可变事件流 vs 可更新状态表，以及二者的二元性：

![Kafka Streams Stream 与 Table](Kafka面试题.assets/036-stream-table.svg)

### 2）KStream 和 KTable 的 API 对应

- **KStream**：对应 Stream，操作有 `map`、`filter`、`join`（窗口连接）等。
- **KTable**：对应 Table，操作有 `groupBy().aggregate()`、`reduce()` 等聚合。
- **GlobalKTable**：全局表，每个实例都有全量副本，用于和流做**非窗口 join**。

### 3）Table 为什么用 Compacted Topic 存储

Table 表示"当前状态"，只关心每个 key 的**最新值**，不关心历史。**Log Compaction**（按 key 去重、保留最新值）正好匹配这个语义（见 010）。所以 KTable 的底层 changelog 通常用 `cleanup.policy=compact`，保证能恢复最新状态。

### 4）Kafka Streams 的核心能力

除了 Stream/Table，Kafka Streams 还提供：**窗口计算**（滑动/滚动/会话窗口）、**流表连接（stream-table join）**、**有状态聚合**、**Exactly-Once 处理语义**（`processing.guarantee=exactly_once`，见 024）。它是"轻量级、可嵌入应用"的流处理，不依赖独立集群（区别于 Flink）。

## 四、面试官追问

### 追问 1：Stream 和 Table 什么时候用哪个？

- 要处理**每个事件**（如过滤、转换、告警）→ 用 **Stream**。
- 要维护**最新状态**（如当前余额、当前计数、去重）→ 用 **Table**。
- 实际流处理中常**混用**：用 Table 存状态，用 Stream 做事件驱动的处理。

### 追问 2：KStream 和 KTable 怎么转换？

- `stream.toTable()`：把流转成表（按 key 取最新值）。
- `table.toStream()`：把表转成流（每次更新变成一条事件）。
- 底层就是"聚合 vs 变更日志"的二元性。

### 追问 3：Kafka Streams 和 Flink 有什么区别？

Kafka Streams 是**嵌入式库**，跑在你的应用里，无需独立集群，轻量、易部署，但功能相对聚焦于 Kafka 生态；Flink 是**独立的流计算引擎**，有独立集群、更强大的窗口/状态/Exactly-Once/生态，适合复杂大规模流计算（见 037）。

### 追问 4：KTable 能保证状态不丢吗？

能。KTable 的状态会写到 **changelog 主题**（通常 compacted），本地状态 + changelog 配合可恢复；配合 Exactly-Once 处理语义，保证状态计算的精确一次。这就是 Kafka Streams 有状态处理可靠性的来源。

## 五、相关延伸知识点

- **日志压缩 Log Compaction**：Table 的底层存储（见 010）。
- **Exactly Once 语义**：Kafka Streams 的精确一次处理（见 024）。
- **Kafka 与 Flink 集成**：独立流引擎 vs 嵌入式库（见 037）。
- **事务机制**：Streams 内部用事务保证一致性（见 023）。
- **Topic 与 Partition**：Stream/Table 都基于 Topic（见 003）。
