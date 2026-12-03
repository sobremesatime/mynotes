# 010. Kafka 的日志压缩（Log Compaction）是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（Log Compaction 不是"清理旧数据"，而是按 key 去重、只保留每个 key 的最新值，让日志变成"当前状态表"）→ 对比它和普通 retention 的区别 → 讲清它的适用场景（KV 状态、CDC、去重）→ 最后点出 tombstone（墓碑消息）和它不保序、不保时点的特点。

## 二、标准回答

**Log Compaction（日志压缩）**：一种特殊的日志清理策略，**按 key 去重**——同一个 key 只保留**最新（offset 最大）的一条消息**，删除该 key 的历史旧值。压缩后，日志从"完整的历史操作记录"变成"每个 key 的当前最新状态"。

**它和普通保留策略（retention）的本质区别：**

- **retention（时间/大小删除）**：按时间或大小删，适合"事件流"场景，删的是**整个段**。
- **compaction**：按 key 去重，适合"状态/表"场景，目的是**保留每个 key 的最新值**，即使是很久以前写入的。

**触发方式：**

- 通过 `cleanup.policy=compact`（或 `compact,delete` 混合）开启。
- 由后台的 **Log Cleaner** 线程异步执行，对非活跃段做压缩重写，不影响正常读写。

**典型应用场景：**

**1）键值状态存储**：把 Kafka 当"最新状态表"用，如保存每个用户的最新资料、最新余额，只需最新值。

**2）CDC 变更日志**：数据库变更流里，同一行会被多次更新，compact 后每个主键只留最新一行，方便下游重建当前表。

**3）幂等/去重缓存**：只关心 key 的最新状态，不关心历史。

**重要特点（易错点）：**

- **Tombstone（墓碑）**：要删除某个 key，写入一条 value 为 null 的"墓碑消息"，compact 后该 key 被真正删除。
- **不保全局顺序**：compact 后各 key 的最新值 offset 参差，日志不再有序。
- **不保证"当前状态一定是最新"**：压缩是异步的，正在压缩期间可能有更晚的 key 值还没被处理。

> 一句话总结：Log Compaction 按 key 去重、只留每个 key 的最新值，把日志变成"当前状态表"，用于 KV 状态、CDC 等场景。

## 三、扩展知识

### 1）压缩前后对比图

同 key 多条消息，压缩后只剩最新值，墓碑消息则删除整个 key：

![Log Compaction 压缩前后](Kafka面试题.assets/010-log-compaction.svg)

### 2）Compaction 是怎么工作的（实现要点）

- 由 **Log Cleaner** 在后台扫描**非活跃段**，对同一 key 只保留 offset 最大的记录，重写生成"干净段"。
- 用**偏移量映射 + 二分**高效定位，避免全量扫描所有消息。
- 压缩基于 key 的 **hash** 分组处理，保证同一个 key 的旧值一定在同一个"清理批次"里。

### 3）compaction 和 delete 能同时开吗

能。`cleanup.policy=compact,delete` 表示**同时**按 key 去重、又按时间/大小删除。实际常见于"既要保留最新状态、又不想无限保留过期 key"的场景（比如 CDC 表 + 定期清理超久没更新的 key）。

### 4）为什么不适合"事件流"场景

事件流（如点击流、日志）要求**完整保留每一次事件**，而 compaction 会把历史事件删掉只留最新值，破坏了"完整历史"语义。所以：**事件流用 delete 策略，状态表/CDC 用 compact 策略**。

## 四、面试官追问

### 追问 1：Log Compaction 和普通删除（retention）有什么区别？

- **retention**：按时间（retention.ms）或大小（retention.bytes）删**整个段**，不管 key，用于事件流。
- **compaction**：按 **key 去重**，只留每个 key 最新值，用于状态/表场景。

两者策略正交，可单独或组合（`compact,delete`）使用。

### 追问 2：怎么删除一个 key 的记录？

写入一条 **tombstone（墓碑）**：key 不变、**value 为 null**。Log Cleaner 看到墓碑消息，会把该 key 的**所有历史值（包括墓碑本身，在保留期后）全部删除**。这就是 Kafka 里"逻辑删除"的方式。

### 追问 3：compaction 会阻塞读写吗？

不会。压缩由后台 Log Cleaner **异步**执行，只处理非活跃段，活跃段的读写不受影响。但压缩会占用一定的 CPU 和磁盘 IO，极端情况下要关注对性能的影响。

### 追问 4：compact 之后消息还能保证有序吗？

**不能保证全局有序**。compact 后，每个 key 只剩一条最新值，不同 key 的 offset 各不相同、错落分布，日志不再按原 offset 顺序连续。所以 compact 的 Topic 不适合依赖"全局顺序"的消费语义。

## 五、相关延伸知识点

- **消息持久化与日志存储**：日志模型是 compaction 的基础（见 008）。
- **消息过期与删除策略**：delete 策略与 compact 的对比（见 011）。
- **日志分段机制**：压缩针对非活跃段执行（见 009）。
- **Kafka Streams 的 KTable**：其 changelog 常用 compaction 保存最新状态（见 036）。
- **CDC 与数据管道**：compaction 的典型应用（见 001）。
