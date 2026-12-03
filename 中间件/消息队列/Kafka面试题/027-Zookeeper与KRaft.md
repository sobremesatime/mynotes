# 027. Kafka 中的 ZooKeeper 有什么用？KRaft 又是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（ZooKeeper 是 Kafka 老架构的"协调者 + 元数据仓库"，KRaft 是去掉 ZK、把元数据内置进 Kafka 的新架构）→ 讲清楚 ZK 在 Kafka 里的四大作用 → 讲 ZK 带来的问题 → 讲 KRaft 怎么解决、有什么变化 → 最后点出演进方向（去 ZK 化）。

## 二、标准回答

**ZooKeeper（ZK）在 Kafka 中的作用：**

在 ZooKeeper 模式下（Kafka 3.x 之前的主流架构），ZK 承担了 Kafka 的**元数据管理和协调**：

**1）Controller 选举**：通过 `/controller` 临时节点选举唯一 Controller。

**2）Broker 注册与发现**：每个 Broker 在 ZK 注册自己的信息（`/brokers/ids`），集群成员通过 ZK 感知彼此上下线。

**3）元数据存储**：存储 Topic、分区、副本分配等元数据（`/brokers/topics`）。

**4）配置与 ACL**：存储部分动态配置和访问控制信息。

**ZK 模式的问题：**

- **多一个分布式系统**：要单独部署、运维一套 ZK 集群，复杂度高。
- **元数据一致性滞后**：元数据要经过 ZK 同步，Controller 要监听 ZK，存在一致性和性能瓶颈。
- **双写问题**：元数据既在 ZK 又在 Controller，可能出现不一致。
- **扩展性受限**：单 Controller + ZK 成为大规模集群的瓶颈。

**KRaft（Kafka Raft）：**

Kafka 从 **2.8 开始引入、3.x 逐步成熟**的**去 ZooKeeper** 架构：把元数据直接**内置到 Kafka**，用 **Raft 共识协议**在若干 **Controller 节点**（Controller Quorum）之间维护一份**统一的元数据日志（metadata log）**。

KRaft 的变化：

- **去掉 ZK**：集群只有 Kafka 本身，部署运维更简单。
- **Controller Quorum**：一组 Controller 节点（通常 3~5 个）通过 Raft 保证元数据强一致，不再依赖单 Controller + ZK。
- **元数据即日志**：Controller 节点维护一份 `@metadata` 日志，Broker 通过复制这份日志拿到元数据。
- **更快的故障恢复**：不经过 ZK 中转，Controller 选举和元数据传播更快。

> 一句话总结：ZK 是旧架构的协调者与元数据仓库，带来额外复杂度和瓶颈；KRaft 用 Raft + Controller Quorum 把元数据内置进 Kafka，实现去 ZK 化。

## 三、扩展知识

### 1）ZooKeeper 模式 vs KRaft 模式对比

两种架构的元数据流和组件差异：

![ZooKeeper vs KRaft](Kafka面试题.assets/027-zookeeper-vs-kraft.svg)

### 2）为什么 Kafka 要"去 ZK"

核心动机：**简化部署**（少一套 ZK）、**提升一致性**（元数据单一来源）、**突破扩展瓶颈**（单 Controller + ZK 在大集群下是瓶颈）、**加快故障恢复**（Raft 选举更快）。这是 Kafka 走向"自带元数据管理"的关键演进。

### 3）KRaft 的 Controller Quorum 怎么工作

KRaft 模式下有专门的 **Controller 节点**（和 Broker 角色分离，也可混合部署），它们用 **Raft** 协议维护一份**元数据日志**：一个 Leader Controller 负责写入元数据变更，Follower Controller 复制，多数派确认后生效。Broker 从 Controller 拉取元数据快照 + 增量日志，保持同步。

### 4）版本兼容性

- Kafka 2.8~3.x：KRaft 处于**预览/早期可用**，默认仍用 ZK。
- Kafka 3.3+：KRaft 标记为**生产可用（production-ready）**。
- Kafka 4.0：**移除 ZooKeeper 支持**，只保留 KRaft。所以新项目直接上 KRaft，老项目从 ZK 逐步迁移。

## 四、面试官追问

### 追问 1：客户端需要连 ZooKeeper 吗？

**不需要**。新版本客户端（Producer/Consumer）只连 `bootstrap.servers`（Broker 地址），通过 Broker 获取元数据，**不再直接连 ZK**。只有老版本 Consumer（用 `zookeeper.connect` 的旧 API）才直连 ZK，已废弃。

### 追问 2：ZooKeeper 在 Kafka 里存了哪些东西？

主要存：Controller 选举节点（`/controller`）、Broker 注册信息（`/brokers/ids`）、Topic/分区/副本元数据（`/brokers/topics`）、部分动态配置和 ACL。它是元数据和协调信息的集中地。

### 追问 3：KRaft 相比 ZK 模式有什么优势？

① 部署运维更简单（少一套 ZK）；② 元数据强一致、单一来源；③ Controller Quorum 突破单 Controller 瓶颈、扩展性更好；④ 故障恢复更快（Raft 选举比 ZK 中转快）。

### 追问 4：老项目怎么从 ZK 迁移到 KRaft？

用 Kafka 提供的 **迁移工具**（`kafka-metadata-quorum` / 迁移流程）在运行中把元数据从 ZK 迁移到 KRaft，经过"双写/验证"阶段后切换到 KRaft，最终下线 ZK。新项目建议直接用 KRaft（3.3+ 生产可用，4.0 只支持 KRaft）。

## 五、相关延伸知识点

- **Controller 与 Failover**：Controller 在两种模式下的差异（见 026）。
- **基本架构与核心组件**：ZK/KRaft 在架构中的位置（见 002）。
- **高可用与 Broker 故障转移**：元数据一致性对故障转移的影响（见 025）。
- **横向扩展与集群扩缩容**：KRaft 对扩展性的提升（见 031）。
- **性能调优**：元数据架构对性能的影响（见 033）。
