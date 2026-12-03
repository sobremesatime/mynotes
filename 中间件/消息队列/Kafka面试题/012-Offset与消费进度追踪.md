# 012. Kafka 的 Offset 是什么？消费进度是怎么追踪的？

## 一、回答逻辑（答题思路）

先一句话给结论（Offset 是分区内每条消息的唯一递增序号，消费进度就是消费者"消费到哪个 offset"，提交后存进内部的 `__consumer_offsets` 主题）→ 讲清楚 offset 的三种位置（LEO、committed、consumer position）→ 讲进度怎么提交和存储 → 最后点出"提交语义"对丢消息/重复的影响。

## 二、标准回答

**Offset（偏移量）**：分区内每条消息的唯一标识，是一个**从 0 开始单调递增的整数**。消费者用 offset 记录"读到哪了"，Kafka 用 offset 实现消息回放和进度追踪。

**三种关键的 offset 位置（高频考点）：**

- **LEO（Log End Offset）**：分区日志的**最新写入位置**（最后一条消息的下一个位置）。
- **Committed Offset（已提交偏移）**：消费者**提交**给 Kafka 的进度，表示"这些消息我已经消费过了"。
- **Consumer Position（当前位置）**：消费者**实际读到哪里**，它领先或等于 committed offset。

**消费进度的提交与存储：**

- 消费者消费后，把自己每个分区的 offset **提交**到 Kafka。
- Kafka 把消费者组的 offset 存进一个内部主题 **`__consumer_offsets`**（默认 50 个分区），以「groupId + topic + partition」为 key，value 是 offset 值。
- 下次消费（或 Rebalance 后重新分配）时，从 `__consumer_offsets` 读到 committed offset，从这继续消费。

**提交方式：**

- **自动提交**：`enable.auto.commit=true`，按 `auto.commit.interval.ms`（默认 5s）定期提交，简单但可能丢/重复。
- **手动提交**：`enable.auto.commit=false`，业务调 `commitSync()` / `commitAsync()` 显式提交，可控，生产推荐。

> 一句话总结：Offset 是分区内消息的递增序号；消费进度 = committed offset，存在 `__consumer_offsets` 内部主题里，靠提交来推进。

## 三、扩展知识

### 1）Offset 与消费进度图

LEO、committed offset、position 三者的关系，以及进度如何存入 `__consumer_offsets`：

![Offset 与消费进度追踪](Kafka面试题.assets/012-offset-tracking.svg)

### 2）提交语义与丢消息/重复的关系（核心）

- **先消费、后提交（at-least-once）**：处理完再提交。若处理完还没提交就挂了，重启后**重复消费**（offset 回退），但**不丢**。这是默认/推荐语义。
- **先提交、后消费（at-most-once）**：先提交再处理。若提交后处理失败，消息**丢失**。

所以 Kafka 默认是 **at-least-once**，端到端"恰好一次"需要靠业务幂等 + 事务（见 021、024）。

### 3）offset 存在哪、会不会丢

`__consumer_offsets` 是一个**普通内部 Topic**，有副本、走持久化，正常不会丢。但如果用 `auto.offset.reset` 重置、或消费者组过期被清理（`offsets.retention.minutes`）、或手动 seek，offset 会变。另外 Rebalance 时若提交不及时，也会导致重复消费。

### 4）reset 策略

消费者组**第一次**消费或 offset 失效时，用 `auto.offset.reset` 决定起点：`latest`（从最新，只消费新消息）或 `earliest`（从最早，全量回放），默认 latest。

## 四、面试官追问

### 追问 1：LEO、committed offset、position 有什么区别？

- **LEO**：日志写到哪了（生产侧的位置）。
- **committed offset**：消费者**上报**给 Kafka 的进度。
- **position**：消费者**实际**读到哪。

消费 lag（滞后量）= LEO - position，是监控消费是否跟得上的关键指标。

### 追问 2：手动提交时 commitSync 和 commitAsync 怎么选？

`commitSync` 同步提交，阻塞直到成功，可靠但有延迟；`commitAsync` 异步提交，不阻塞、吞吐高，但失败不重试可能丢进度。生产常**组合**：平时异步提交流水，关停/关键节点用同步提交兜底。

### 追问 3：为什么 Kafka 会重复消费？

因为默认是 **at-least-once**：处理完消息但 offset 还没提交就崩溃，恢复后从旧的 committed offset 重新消费，导致重复。解决：业务做**幂等**（唯一键去重），或配合事务实现精确一次（见 021、024）。

### 追问 4：Rebalance 会导致丢消息或重复吗？

会。Rebalance 期间消费者被撤销分区，如果**没及时提交**已消费的 offset，新接手的消费者会从旧位置重新消费 → 重复；如果用了"先提交后处理"则可能丢。所以要在 Rebalance 前（如 `ConsumerRebalanceListener` 的 `onPartitionsRevoked`）提交 offset。

## 五、相关延伸知识点

- **Consumer 订阅与消费模式**：poll 与 offset 提交（见 006）。
- **Consumer Group 与负载均衡**：组内分区与 offset 归属（见 013）。
- **Rebalance 再均衡**：offset 提交与重平衡的交互（见 014）。
- **重复消费与幂等**：at-least-once 带来的重复（见 021）。
- **Exactly Once 语义**：从 at-least-once 到精确一次（见 024）。
