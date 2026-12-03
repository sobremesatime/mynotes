# 014. Kafka 的 Rebalance（再均衡）是什么？有什么影响？

## 一、回答逻辑（答题思路）

先一句话给结论（Rebalance 是消费者组成员变化时，组协调器重新把分区分配给成员的过程）→ 讲清楚触发场景（成员增删、分区增删、订阅变化、超时）→ 讲清带来的问题（STW 停止消费、重复消费）→ 最后讲如何减少 Rebalance（静态成员、Cooperative 协议、合理超时）。

## 二、标准回答

**Rebalance（再均衡）**：当 Consumer Group 的**成员集合**或**分区集合**发生变化时，组协调器（Group Coordinator）重新计算并分配「哪个消费者消费哪个分区」的过程。

**触发场景：**

- **消费者上线/下线**：新成员加入，或成员崩溃、优雅退出。
- **分区数变化**：Topic 增加了分区。
- **订阅的 Topic 变化**：消费者改用了 `subscribe` 的正则匹配，匹配到新的 Topic。
- **超时未心跳**：消费者处理消息超过 `max.poll.interval.ms`（默认 5 分钟），或心跳超 `session.timeout.ms`（默认 45s），被判定掉线。

**Rebalance 带来的问题（高频考点）：**

**1）Stop-The-World（暂停消费）**：在 **Eager（急切）协议**下，Rebalance 期间**全组所有消费者暂停消费**，直到重新分配完成，造成短暂消费中断。

**2）可能重复消费**：消费者被撤销分区时，如果已消费但没及时提交 offset，新接手的消费者会从旧 offset 重新消费，产生重复。

**如何减少 Rebalance 的影响：**

- **静态成员**：配 `group.instance.id` 固定成员身份，成员短暂重启/失联不会触发 Rebalance。
- **Cooperative（协作）协议**：用 `partition.assignment.strategy=cooperative-sticky`，只调整**变化的分区**，其余分区不暂停，避免全局 STW。
- **合理调超时**：`max.poll.interval.ms` 调大避免"处理慢被误判下线"，`session.timeout.ms` 调合适值避免误判。
- **控制单次拉取量**：`max.poll.records` 调小，缩短单次处理时间。

> 一句话总结：成员/分区变化就触发 Rebalance；Eager 协议会全组暂停消费并可能重复，用静态成员 + Cooperative 协议可大幅缓解。

## 三、扩展知识

### 1）Rebalance 过程图

成员变化 → 协调器重新分配 → 分区易主（可能重复消费）：

![Rebalance 再均衡过程](Kafka面试题.assets/014-rebalance.svg)

### 2）Eager vs Cooperative 协议的区别（关键）

- **Eager（急切，旧版）**：Rebalance 时**先释放所有分区**，再整体重新分配，全组 STW、影响大。
- **Cooperative（协作，新版推荐）**：分多轮逐步调整，只**重新分配发生变化的那些分区**，其余分区继续消费，不全局暂停。配 `cooperative-sticky` 即可启用。

### 3）为什么 Rebalance 会重复消费

Rebalance 撤销分区时，消费者可能已经 poll 了一批消息但还没提交 offset。这些分区转给新消费者后，新消费者从「已提交的旧 offset」开始消费，于是**已消费未提交的那批消息被再次消费**。缓解办法：在 `onPartitionsRevoked` 回调里**先提交 offset**，或业务幂等兜底。

### 4）心跳线程与 poll 分离

Kafka 消费者有一个**独立的心跳线程**，即使主线程卡在 `poll` 处理消息，心跳线程仍会发心跳。但 `max.poll.interval.ms` 检查的是"两次 poll 的间隔"，主线程处理太慢仍会触发 Rebalance（这是两个不同的超时：`session.timeout.ms` 看心跳，`max.poll.interval.ms` 看 poll 间隔）。

## 四、面试官追问

### 追问 1：哪些情况会触发 Rebalance？

消费者上线/下线（含崩溃）、Topic 增加分区、订阅的 Topic 变化、心跳超时（`session.timeout.ms`）、处理超时（`max.poll.interval.ms`）。核心就一句：**成员集合或分区集合变了，就 Rebalance**。

### 追问 2：怎么减少或避免 Rebalance？

- 用**静态成员**（`group.instance.id`）避免成员重启触发。
- 用 **Cooperative 协议**避免全组暂停。
- 调大 `max.poll.interval.ms`、调小 `max.poll.records`，避免处理慢被误判。
- 避免频繁扩容/缩容消费者、避免频繁改订阅。

### 追问 3：Rebalance 期间消息会丢吗？

一般不会丢，主要风险是**重复消费**（已消费未提交的 offset 回退）。丢消息通常发生在「先提交后消费」这种 at-most-once 场景，而不是 Rebalance 本身。

### 追问 4：cooperative-sticky 和普通 sticky 有什么区别？

`sticky` 是**分配结果**的"粘性"（尽量保持原分配），但仍用 Eager 协议、全组暂停；`cooperative-sticky` 是**协议**层面的协作式再均衡，只调整变化分区、不全局暂停。两者不同维度，新版建议直接用 `cooperative-sticky`。

## 五、相关延伸知识点

- **Consumer Group 与负载均衡**：Rebalance 的载体（见 013）。
- **分区分配策略**：Range/RoundRobin/Sticky/Cooperative（见 015）。
- **Offset 与消费进度追踪**：重复消费与 offset 提交（见 012）。
- **重复消费与幂等**：Rebalance 导致的重复如何兜底（见 021）。
- **性能调优**：超时与拉取参数调优（见 033）。
