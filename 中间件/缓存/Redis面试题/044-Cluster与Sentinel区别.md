# 044. Redis Cluster 模式与 Sentinel 模式的区别是什么？

## 一、回答逻辑（答题思路）

先一句话点明各自定位（Sentinel 管"高可用"，Cluster 管"分片 + 高可用"）→ 从「解决的问题、数据分布、架构、扩容、客户端」几个维度对比 → 最后给选型建议。

## 二、标准回答

两者定位完全不同：

- **Sentinel（哨兵）**：在**主从复制**基础上加一层监控，解决**高可用**——主节点挂了自动选新主、自动故障转移。但它**不做数据分片**，所有数据仍集中在一个主节点，受单机内存限制。
- **Cluster（集群）**：把数据按 **16384 个 hash slot** 切分到多个主节点（每个主节点负责一部分 slot），解决**数据分片 + 水平扩容**，且**每个分片内部自带主从 + 自动故障转移**（内建 Sentinel 类似能力）。

| 维度 | Sentinel 模式 | Cluster 模式 |
|------|--------------|-------------|
| 核心目标 | 高可用（故障转移） | 分片 + 扩容 + 高可用 |
| 数据分布 | 单主节点全量数据 | 16384 slot 分片到多主 |
| 容量上限 | 单机内存 | 可横向扩展（多主） |
| 故障转移 | 哨兵集群投票选新主 | 分片内自动选新主 |
| 客户端 | 只需知道哨兵地址，由哨兵返回主地址 | 需支持 cluster 协议，按 slot 路由 |
| 多 key 操作 | 随意 | 受限：跨 slot 的 key 需同 slot（hash tag） |

关键点：

1. Cluster 的故障转移能力**内建**，不依赖外部哨兵。
2. Cluster 单 key 操作按 `CRC16(key) % 16384` 定位 slot，再路由到对应节点；跨 slot 多 key 操作不支持，需用 `{hash tag}` 把 key 强制映射到同一 slot。
3. Cluster 至少 3 个主节点（官方推荐 3 主 3 从），slot 分布不均或节点故障会影响可用性。

> 一句话总结：**Sentinel 只解决"主挂了自动换主"，数据还是单机；Cluster 解决"数据拆分到多机 + 各自高可用"**。

## 三、扩展知识

### 1）Sentinel 与 Cluster 架构对比

<<<<<<< HEAD
![Sentinel 与 Cluster 对比](Redis面试题.assets/44-sentinel-vs-cluster.svg)
=======
![Sentinel 与 Cluster 对比](assets/44-sentinel-vs-cluster.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）Cluster 的数据路由

slot 计算公式：`CRC16(key) % 16384`。客户端（或代理）根据 key 算 slot，再查 slot→节点映射表，把请求路由到正确节点。节点变更（扩容/故障）会更新映射，客户端会收到 `MOVED`/`ASK` 重定向。

```bash
> CLUSTER KEYSLOT user:1001
(integer) 12345   # 该 key 落在 12345 号 slot
```

### 3）如何选型

- 数据量单机装得下、只需高可用 → **Sentinel**（简单够用）
- 数据量大、需水平扩容、吞吐要求高 → **Cluster**
- 也有「Codis / Twemproxy」等代理方案（非官方），原理类似分片。

## 四、面试官追问

### 追问 1：Cluster 还需要 Sentinel 吗？

不需要。Cluster 每个分片内建了主从复制和故障转移，官方不推荐再叠加 Sentinel。

### 追问 2：Cluster 模式下有哪些限制？

跨 slot 的多 key 操作（如 MGET 不同 slot 的 key）、事务、部分 Lua 脚本受限；需要保证 key 在同一 slot（用 hash tag `{user}`）。另外不能跨节点做批量操作。

### 追问 3：Cluster 的 slot 是什么？

16384 个逻辑槽位，每个 key 用 `CRC16(key) % 16384` 算 slot，每个主节点负责一部分 slot。slot 是数据分布和路由的基本单位。

### 追问 4：Cluster 主节点挂了怎么办？

该分片的从节点会被提升为新的主节点（由集群内其他主节点通过 gossip 协议投票确认），自动完成故障转移。

## 五、相关延伸知识点

- **主从复制**：两种模式的基础
- **hash slot 与一致性哈希**：数据分布算法
- **gossip 协议**：Cluster 节点间通信
- **Codis / Twemproxy**：代理式分片方案
