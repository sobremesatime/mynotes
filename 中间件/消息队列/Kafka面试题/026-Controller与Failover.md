# 026. Kafka 的 Controller 是什么？它挂了怎么办？

## 一、回答逻辑（答题思路）

先一句话给结论（Controller 是集群里"当管家"的那台 Broker，负责分区 Leader 选举、副本分配、元数据管理）→ 讲清楚 Controller 的职责 → 讲 Controller 是怎么选出来的 → 重点讲 Controller 挂了如何 Failover（重新选举）→ 最后点出单 Controller 是潜在瓶颈。

## 二、标准回答

**Controller（控制器）**：Kafka 集群中的一个**特殊角色**，由**某一台 Broker 兼任**。它不存业务数据，专门负责集群的**协调和管理**。

**Controller 的核心职责：**

**1）监听 Broker 上下线**：Broker 加入/退出集群时，更新集群成员信息。

**2）分区 Leader 选举**：某分区的 Leader 所在 Broker 挂了，Controller 从该分区的 ISR 里选新 Leader（见 025）。

**3）副本分配与管理**：新建 Topic、增加分区时，把副本分配到不同 Broker；管理 ISR 的变更。

**4）元数据维护**：维护「分区 → Leader / ISR」的映射，并把元数据同步给所有 Broker 和客户端。

**Controller 是怎么产生的：**

- 所有 Broker 启动时都会尝试"抢占" Controller 角色，通过 **ZooKeeper**（`/controller` 临时节点）或 **KRaft** 的选举机制，**只有第一个抢到的 Broker** 成为 Controller，其余都是普通 Broker。
- Controller 通过 ZK 临时节点维持自己的"存活"，节点存在就代表 Controller 还活着。

**Controller 挂了怎么办（Failover）：**

1. Controller 对应的 ZK 临时节点因会话超时而**消失**。
2. 其他 Broker 通过 **Watcher** 监听到 `/controller` 节点变化，触发**重新选举**。
3. 第一个抢到新 `/controller` 节点的 Broker 成为**新 Controller**。
4. 新 Controller 从 ZK 读取全部元数据，重建集群状态，继续管理集群。

**局限：** 传统 ZooKeeper 模式下 Controller 是**单点**（同一时刻只有一个），虽然挂了能重选，但切换期间集群的 Leader 选举等管理操作会**短暂停顿**，且单 Controller 在大集群下是性能瓶颈。KRaft 模式下 Controller 变为**可扩展的 Quorum 集群**（见 027）。

> 一句话总结：Controller 是集群的"管家"，负责 Leader 选举、副本分配、元数据管理；它挂了靠 ZK 临时节点消失触发重新选举，新 Controller 接管。

## 三、扩展知识

### 1）Controller 职责与 Failover 图

Controller 的职责，以及挂了之后通过 ZK 重新选举：

![Controller 职责与 Failover](Kafka面试题.assets/026-controller-failover.svg)

### 2）Controller 和 Leader 副本的区别（易混点）

- **Controller**：集群**管理**角色（Broker 级），负责协调，不处理业务读写。
- **Leader 副本**：某个**分区**的读写副本（分区级），负责该分区的数据读写。

一个集群只有一个 Controller，但每个分区都有自己的 Leader 副本。两者维度不同。

### 3）Controller 选举用到的 ZK 机制

Controller 选举是典型的**ZK 分布式锁/临时节点**用法：`/controller` 是临时节点，谁创建成功谁就是 Controller；创建者会话一断，节点自动删除，触发其他 Broker 抢占。这体现了 ZK 在 Kafka 里的"协调"作用。

### 4）Controller 切换的影响

Controller 切换期间，新的 Leader 选举、分区管理会短暂停摆（通常几百毫秒到几秒）。这也是为什么 KRaft 要引入 **Controller Quorum**——用一组 Controller 替代单 Controller，减少单点影响、提升扩展性。

## 四、面试官追问

### 追问 1：Controller 是怎么选出来的？

所有 Broker 抢着在 ZooKeeper 的 `/controller` 节点上**创建临时节点**，谁先创建成功谁就是 Controller；其他 Broker 监听这个节点。节点随会话断开自动删除，触发重新选举。KRaft 模式下则用 Raft 协议在 Controller 节点间选举。

### 追问 2：Controller 挂了集群还能读写吗？

**已建立的分区读写通常不受影响**（数据读写走各分区的 Leader，不经过 Controller），但**管理操作会受影响**：新的 Leader 选举、Broker 上下线处理、新建 Topic 等会暂时停摆，直到新 Controller 选出并接管。所以 Controller 挂了要尽快恢复。

### 追问 3：Controller 和 ZooKeeper 是什么关系？

ZooKeeper 模式下，Controller 依赖 ZK 做：**选举**（`/controller` 临时节点）、**存元数据**（Broker 列表、分区分配等）、**监听变更**（Watcher）。Controller 是"执行者"，ZK 是"协调者 + 元数据仓库"。

### 追问 4：为什么说 Controller 是单点瓶颈？

同一时刻只有一个 Controller，所有 Broker 上下线、分区变更、Leader 选举都要经它串行处理。集群规模很大、分区很多时，Controller 会成为瓶颈。KRaft 引入 Controller Quorum（多 Controller）就是为了解决这个问题。

## 五、相关延伸知识点

- **高可用与 Broker 故障转移**：Controller 执行的选主（见 025）。
- **ZooKeeper 与 KRaft**：Controller 的元数据基础（见 027）。
- **副本机制与 Leader/Follower**：Controller 管理的副本（见 016）。
- **优先副本选举**：Controller 执行的归位（见 018）。
- **横向扩展与集群扩缩容**：Controller 在扩容中的职责（见 031）。
