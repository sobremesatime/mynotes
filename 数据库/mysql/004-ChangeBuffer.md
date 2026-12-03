# 004. MySQL 的 Change Buffer 是什么?它有什么作用?

## 一、回答逻辑（答题思路）

先一句话定性（Change Buffer 是 InnoDB 对「非唯一二级索引」的写缓冲）→ 讲它解决什么问题（随机 IO 昂贵）→ 讲工作流程（不在内存就写缓冲、后续 merge）→ 讲限制（唯一索引不能用）和适用场景（写多读少）。

## 二、标准回答

**Change Buffer** 是 InnoDB 存储引擎的一种**写优化机制**：当更新**非唯一二级索引**时，如果目标索引页**不在 Buffer Pool（内存）里**，就不立刻把磁盘上的页读进来修改，而是先把这次变更记录到 **Change Buffer** 里，等之后该页被读入内存时，再把缓冲的变更**合并（merge）**到页上。

它解决的核心问题是：二级索引的更新在磁盘上是**随机写**，如果每次更新都要先把页从磁盘读进内存、改完再刷回，IO 代价很高。Change Buffer 把「读页 + 改页」这个动作**延迟、合并**，把多次随机写攒成批量操作，从而**加速写入、减少磁盘 IO**。

**关键限制**：Change Buffer **只能用于非唯一二级索引**。唯一索引不行，因为插入/更新时必须先读页做**唯一性校验**，无法延迟，所以必须立即读页。

> 一句话总结：**Change Buffer = 非唯一二级索引的"延迟写"缓冲，把随机 IO 攒起来批量合并，加速写、省磁盘**。

## 三、扩展知识

### 1）工作流程

![Change Buffer 工作流程](mysql.assets/04-change-buffer.svg)

### 2）什么时候触发 merge（合并）

Change Buffer 里的变更会在以下时机合并回真正的索引页：

1. **访问触发**：该索引页被读到 Buffer Pool 时，顺带把 change buffer 里针对它的变更合并。
2. **后台线程**：InnoDB 的 master thread 会**定期**合并一部分。
3. **关闭数据库**：正常关闭时会把所有 change buffer 变更合并落盘。

### 3）关键参数

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `innodb_change_buffering` | all | 允许缓冲的操作类型（`all`/`inserts`/`deletes`/`changes`/`purges`/`none`） |
| `innodb_change_buffer_max_size` | 25 | Change Buffer 占 Buffer Pool 的最大百分比（8.0 默认 25%） |

### 4）适用与不适用场景

- **适用**：**写多读少**的场景，比如账单流水、日志、订单流水等大量插入、且这些二级索引页很少被查询命中的情况，收益明显。
- **不适用**：**读多写少**、或数据库内存充足（页基本都在 Buffer Pool 里）时，Change Buffer 收益低，反而占用内存。官方也建议：如果二级索引本身是「写后立刻要读」的热点，收益也有限。

## 四、面试官追问

### 追问 1：Change Buffer 和 redo log 有什么区别？

- **Change Buffer**：优化**二级索引**的写入，把「读页+改页」延迟合并，减少随机读 IO；它是**内存结构**（持久化靠 redo log）。
- **redo log**：记录**所有**数据页的物理变更，用于**崩溃恢复**（WAL）。Change Buffer 本身的变更也会先写 redo log，保证断电不丢。

### 追问 2：为什么唯一索引不能使用 Change Buffer？

因为唯一性校验必须读到真实数据才能判断是否冲突，所以更新唯一索引时必须**立即把页读进内存**，也就没法「延迟合并」了。所以唯一索引的写入天然比非唯一索引多一次「读页」。

### 追问 3：什么时候应该关闭 Change Buffer？

当业务是**读多写少**、或索引页命中率已经很高时，可以设 `innodb_change_buffering=none` 关闭，避免 Change Buffer 白白占用 Buffer Pool 空间（`innodb_change_buffer_max_size` 控制上限）。

## 五、相关延伸知识点

- **Buffer Pool**：Change Buffer 与它强相关（占其空间、页被读入时 merge），是 InnoDB 内存核心结构。
- **聚簇/二级索引**：Change Buffer 只针对二级索引，聚簇索引的更新不经过它，见 009。
- **redo log / WAL**：Change Buffer 的持久化依赖 redo log。
- **批量插入优化**：大量插入时 Change Buffer + 批量提交能显著提速，见 005 批量数据入库。
