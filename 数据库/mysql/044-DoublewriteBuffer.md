# 044. MySQL 的 Doublewrite Buffer 是什么？它有什么作用？

## 一、回答逻辑（答题思路）

先说它解决什么问题（**页写坏 / partial page write**）→ 解释为什么会写坏（页 16KB vs 扇区 4KB）→ 讲清**两段写流程**（先顺序写 doublewrite 区域，再离散写数据文件）→ 最后说代价和优化（写放大、SSD 上的处理）。

## 二、标准回答

Doublewrite Buffer（双写缓冲）是 InnoDB 用来**防止「页写坏」（partial page write）** 的机制。

**背景 / 问题**：InnoDB 的页是 **16KB**，但操作系统/磁盘扇区通常按 **4KB 或更小** 的单位写。刷脏页（把 16KB 页写回磁盘）时如果写到一半宕机，就会产生一个**「半写页」**——页损坏。而 **redo log 记录的是逻辑修改，没法修复一个「物理上损坏」的页**，这个页就永久坏了。

**Doublewrite 的原理（两段写）**：

1. 脏页刷盘时，先把这些页**顺序写**到 doublewrite buffer 区域（磁盘上 `ibdata` 系统表空间里连续的一块区域，共 **128 个页、2MB**），并 fsync。
2. 写完 doublewrite 后，再把同样的页**离散写**到各自真正的位置（数据文件 `.ibd`）。

**作用**：如果第 2 步（写数据文件）途中宕机导致某页写坏，重启恢复时 InnoDB 发现页损坏，就从 **doublewrite 区域里取回完整的页副本** 覆盖恢复，保证数据文件不损坏。

> 一句话总结：**Doublewrite 先顺序写一份完整副本到独立区域，再写数据文件；写坏时用副本恢复页，防止半写页损坏数据**。

参数：`innodb_doublewrite`（默认 **ON**）、`innodb_flush_method`。

## 三、扩展知识

### 1）Doublewrite 两段写流程

![Doublewrite Buffer 流程](mysql.assets/044-doublewrite.svg)

### 2）为什么 redo log 救不了写坏的页

redo log 是**逻辑/物理混合日志**，记录的是「对某个页的某个偏移做了某种修改」，它要求**页本身是完整、结构正确的**。如果一个页物理上被写坏（只写了一部分），redo log 无法在其上重放，所以需要 doublewrite 保存一份**物理完整页**来兜底。

### 3）Doublewrite 的代价

每次刷盘**多写一遍**（写放大）：先写 doublewrite 区域、再写数据文件。但因为 doublewrite 是**顺序写**、且可以攒一批页一起写，实际开销不大，通常是**个位数百分比**的性能损耗，换取数据安全很值得。

### 4）SSD 场景的优化

传统机械盘 + 4KB 扇区下 doublewrite 很有必要。但 **SSD 的原子写能力**（如 MySQL 8.0 的 `innodb_doublewrite` 新取值）让 doublewrite 可以优化：

- MySQL 8.0.20+ 支持 `innodb_doublewrite = DETECT_ONLY`（只检测不写，适合支持原子写、且 `innodb_flush_method` 用 `O_DIRECT` 的文件系统），以及把 doublewrite 文件**独立出来**（`#ib_16384_0.dblwr`），减少对 ibdata 的竞争。
- 前提是底层存储（如 NVMe SSD + 支持原子写的文件系统/设备）能保证「一个 16KB 页要么全写成功要么全不写」。

## 四、面试官追问

### 追问 1：Doublewrite Buffer 在内存里还是磁盘上？

**磁盘上**。doublewrite 区域在磁盘的 `ibdata`（系统表空间）里，是一块连续的 2MB 区域（128 个页）。刷盘时先把脏页顺序写进这块磁盘区域，再离散写到数据文件。内存中只有 doublewrite 的缓冲区，最终要落盘到这块区域。

### 追问 2：doublewrite 和 redo log 是什么关系？

两者互补：**redo log 防「事务丢失」（崩溃后重放恢复数据），doublewrite 防「页损坏」（写坏时用副本恢复页）**。先写 redo log（WAL）保证能重放，doublewrite 保证重放所依赖的页是完整可用的。缺一不可。

### 追问 3：能不能关掉 doublewrite？

能，`innodb_doublewrite=OFF` 会省掉那部分写放大，但**失去防页损坏的能力**，一旦发生半写页数据就坏了。只有在底层存储能保证原子写（如某些 SSD/文件系统组合）时才建议关闭或用 `DETECT_ONLY`，一般生产**默认保持开启**。

### 追问 4：半写页是怎么产生的？

因为 InnoDB 页是 16KB，而磁盘写入的最小单位可能是 4KB/512B，写 16KB 需要多次 IO。如果这几次 IO 之间宕机/断电，页就只写了一部分，形成「半写页」。doublewrite 的「先写完整副本」正是为了应对这种场景。

## 五、相关延伸知识点

- **Buffer Pool 与脏页刷盘**：doublewrite 发生在脏页刷盘这一步。
- **redo log / WAL**：与 doublewrite 互补的崩溃恢复机制。
- **InnoDB 页结构与存储**：16KB 页、表空间（ibdata / .ibd）。
- **崩溃恢复流程**：先 redo 重放 + undo 回滚，结合 doublewrite 修页。
