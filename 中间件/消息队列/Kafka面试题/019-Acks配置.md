# 019. Kafka 的 acks 参数有哪几种取值？分别有什么含义？

## 一、回答逻辑（答题思路）

先一句话给结论（acks 控制生产者"等到哪些副本确认后才算发送成功"，有 0、1、all 三种，是可靠性与吞吐的权衡）→ 逐个讲三种取值的确认时机和丢数据风险 → 讲 acks=all 与 min.insync.replicas 的配合 → 最后给生产推荐配置。

## 二、标准回答

`acks`（acknowledgements）是 Producer 的关键参数，决定一条消息**写入到哪些副本后，才向生产者返回成功确认**。三种取值：

**1）acks=0（不等待确认，最快）**

生产者发出消息就认为成功，**不等待任何确认**。吞吐最高、延迟最低，但消息可能在 Broker 还没写入就丢（网络故障、Broker 崩溃都丢）。**不推荐生产使用**。

**2）acks=1（Leader 确认，默认）**

消息写入**分区 Leader** 后返回成功，不等 Follower 同步。性能较好，但如果 **Leader 在 Follower 同步前崩溃**，消息会丢。适合能容忍少量丢失、追求性能的场景。

**3）acks=all（或 -1，全部 ISR 确认，最可靠）**

消息要写入**所有 ISR 副本**（Leader + 所有同步 Follower）后才返回成功。可靠性最高，但延迟最高、吞吐较低。**生产强一致场景推荐**。

**acks=all 要配合 min.insync.replicas 使用（高频考点）：**

`acks=all` 说的是"等 ISR 全部确认"，但如果 ISR 只剩 Leader 一个，就退化成了"只等 Leader"。所以要用 **`min.insync.replicas`（最小同步副本数）** 兜底：当 ISR 中副本数少于该值时，写入**直接失败**，宁可拒绝也不降低可靠性。

**典型生产配置：** 副本数 3、`acks=all`、`min.insync.replicas=2`，即"至少 2 个副本（Leader + 1 个 Follower）确认才算成功"。

> 一句话总结：acks=0 不等确认最快但最易丢，acks=1 只等 Leader 默认、折中，acks=all 等全部 ISR 最可靠；生产用 acks=all + min.insync.replicas=2。

## 三、扩展知识

### 1）三种 acks 对比图

不同 acks 的确认时机与丢数据风险：

![acks 三种取值对比](Kafka面试题.assets/019-acks.svg)

### 2）acks 与吞吐/延迟的权衡

`acks` 越大，生产者要等的副本越多，网络往返和等待时间越长，吞吐越低；越小则越快但越容易丢。这是经典的**可靠性与性能权衡**，没有免费午餐。

### 3）acks=all 为什么还可能有重复

`acks=all` 保证的是"**不丢**"，但不能保证"**不重复**"：如果 Leader 已写入并确认，但**确认响应在返回途中丢失**，生产者会重试，导致同一消息写两次。所以"不重复"要靠**幂等 Producer**（见 022）来解决。

### 4）acks 配置示例

```java
Properties props = new Properties();
props.put("acks", "all");
props.put("min.insync.replicas", 2);
props.put("retries", Integer.MAX_VALUE);
props.put("enable.idempotence", true);
```

## 四、面试官追问

### 追问 1：acks=1 在什么情况下会丢消息？

Leader 写入成功并返回确认后，如果 **Leader 在把数据同步给 Follower 之前就崩溃**，而这时 Controller 从 Follower 里选了新 Leader（新 Leader 没有这条消息），这条已"确认成功"的消息就丢了。

### 追问 2：acks=all 就一定不丢消息吗？

在**集群正常、min.insync.replicas 合理**的前提下，acks=all 能保证"写入的消息不因副本故障丢失"。但极端情况（所有副本同机房断电、磁盘同时损坏、配置错误）仍有风险。严格说它是"最多丢失已确认但未落盘"级别的保证，配合副本冗余已经是生产最强的可靠性配置。

### 追问 3：min.insync.replicas 设为多少合适？

一般设为**副本数 - 1**（如 3 副本设 2），含义是"允许 1 个副本故障，同时写入仍要求有 2 个副本确认"。设太大（等于副本数）则任一 Follower 故障就写入失败、可用性差；设 1 则退化成只要 Leader。

### 追问 4：生产上应该选哪个 acks？

强一致、不能丢消息的场景（订单、支付）：**acks=all + min.insync.replicas=2**；能容忍少量丢失、极致性能的场景（日志、埋点）：**acks=1**。**acks=0 基本不用于生产**。

## 五、相关延伸知识点

- **ISR 机制**：acks=all 等待的确认对象（见 017）。
- **消息丢失处理**：acks 与丢消息场景（见 020）。
- **幂等性 Producer**：acks 重试导致的重复如何解决（见 022）。
- **副本机制与 Leader/Follower**：Leader 确认与副本同步（见 016）。
- **性能调优**：acks 对吞吐/延迟的影响（见 033）。
