# 006. Kafka Consumer 的订阅与消费模式是怎样的？

## 一、回答逻辑（答题思路）

先一句话给结论（Consumer 用「subscribe 订阅 Topic + 组内分配分区」或「assign 手动指定分区」，按 Pull 拉模型批量消费）→ 讲清两种订阅方式（subscribe vs assign）的区别 → 展开拉模型的消费流程与关键参数 → 最后点出自动提交与手动提交的选择。

## 二、标准回答

**Consumer 的两种订阅方式：**

**1）subscribe（订阅 Topic）**：只指定 Topic，由消费组协调器**自动分配分区**，支持自动 Rebalance，是生产主流用法。

**2）assign（手动指定分区）**：直接指定消费哪些分区（`assign(List<TopicPartition>)`），**不参与组协调、不触发 Rebalance**，适合需要完全掌控分区的场景。

**消费模式：Pull（拉模型）**

Kafka 消费是**消费者主动拉取**，不是 Broker 推送。核心流程是：

**1）poll 拉取**：消费者循环调用 `poll()`，从分区的 Leader 批量拉取消息，一次最多 `max.poll.records`（默认 500）条。

**2）长轮询优化**：如果暂时没数据，消费者会阻塞等待最多 `fetch.max.wait.ms`（默认 500ms），而不是空转，兼顾低延迟和低开销。

**3）处理 + 提交 offset**：消费完提交 offset 标记进度，下次从已提交位置继续。

**offset 提交两种方式：**

- **自动提交**：`enable.auto.commit=true`（默认），按 `auto.commit.interval.ms`（默认 5s）定期提交，简单但可能丢消息/重复。
- **手动提交**：`enable.auto.commit=false`，业务自己调 `commitSync()`（同步）或 `commitAsync()`（异步）提交，更可控，是生产推荐方式。

> 一句话总结：Consumer 靠 subscribe/assign 订阅，按 Pull 模型批量 poll + 长轮询，消费完提交 offset 记录进度。

## 三、扩展知识

### 1）拉模型消费流程

消费者主动拉取、批量处理、提交 offset，Broker 只被动响应，天然支持反压：

![Consumer 拉模型消费流程](Kafka面试题.assets/006-consumer-pull-flow.svg)

### 2）为什么拉模型天然抗堆积、可反压

拉模型下，**消费者自己控制消费速度**：处理不过来就降低 poll 频率或减少 `max.poll.records`，消息自然堆积在 Kafka 里（Kafka 磁盘便宜、顺序写吞吐高，扛得住堆积），不会像推模型那样把消费者压垮。这就是 Kafka 适合"削峰填谷"的底层原因。

### 3）poll 间隔与 max.poll.interval 的关系

消费者两次 `poll()` 之间处理消息的时间不能超过 `max.poll.interval.ms`（默认 5 分钟），否则会被认为"掉线"触发 Rebalance。所以**单次 poll 拉到的消息处理时间要控制在 5 分钟内**，处理慢的业务要么减小单次拉取量，要么缩短单条处理时间。

### 4）拉取线程模型

Kafka Consumer 是**单线程模型**：一个线程负责拉取 + 处理 + 提交。多线程消费通常有两种方案：**多个 Consumer 实例**（每个独立线程，天然隔离，推荐）或**单 Consumer 拉取 + 线程池处理**（要注意 offset 提交顺序，避免乱序提交）。

## 四、面试官追问

### 追问 1：subscribe 和 assign 有什么区别？什么时候用 assign？

- **subscribe**：指定 Topic，自动分配分区、自动 Rebalance，有组协调和容灾。
- **assign**：手动指定分区，无协调、无 Rebalance，分区全由你控制。

用 assign 的场景：需要按固定分区和业务绑定的特殊场景，或想完全掌控消费逻辑、自己实现容灾时。绝大多数业务用 subscribe。

### 追问 2：自动提交和手动提交怎么选？

追求**简单**用自动提交，但会有"消息处理到一半挂了，offset 已提交导致丢消息"或"处理完没提交导致重复"的问题。生产对一致性有要求，建议**手动提交**：处理成功后提交，配合业务幂等兜底。

### 追问 3：为什么 poll 一次能拉到多条消息？单条消费行不行？

可以，`max.poll.records` 调到 1 就是单条拉取，但吞吐会很低。批量 poll 的意义和批量发送一样——摊薄网络开销、提升吞吐，代价是单次处理时间要控制在 `max.poll.interval.ms` 内。

### 追问 4：Consumer 消费慢会导致 Kafka 崩溃吗？

不会。消费者慢，消息就堆积在 Kafka 里，Kafka 靠顺序写盘能长期扛住堆积。真正要担心的是：消息堆积导致的**数据过期**（超过 retention 被删）和**业务延迟**，所以要监控消费 lag（滞后量）并及时扩容消费者。

## 五、相关延伸知识点

- **Offset 与消费进度追踪**：offset 提交的细节与内部主题（见 012）。
- **Consumer Group 与负载均衡**：组内分区分配（见 013）。
- **Rebalance 再均衡**：poll 超时触发的重平衡（见 014）。
- **批量发送与批量消费**：批量在消费侧的表现（见 029）。
- **流量控制与反压**：拉模型与消费限速（见 028）。
