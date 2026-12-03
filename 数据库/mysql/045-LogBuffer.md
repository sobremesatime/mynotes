# 045. MySQL 中的 Log Buffer 是什么？它有什么作用？

## 一、回答逻辑（答题思路）

先一句话给结论（Log Buffer 是 redo log 在内存里的"中转站/蓄水池"）→ 说清它在 InnoDB 落盘链路里的位置 → 讲它的三大作用 → 讲刷盘时机和 `innodb_flush_log_at_trx_commit` 这个关键参数（引出追问）。

## 二、标准回答

Log Buffer 是 **InnoDB 存储引擎里的一块内存区域**，用来缓存即将写入磁盘的 **redo log（重做日志）** 记录。它的核心作用是把"写日志"这个动作先攒在内存里，再批量刷到磁盘，从而减少磁盘 I/O、提升写入性能。

具体位置和流程：

1. 事务执行时，产生的 redo log 记录**先写到内存中的 Log Buffer**（不是直接写磁盘）；
2. 在合适的时机，Log Buffer 里的日志再**刷（flush）到磁盘上的 redo log 文件**（`ib_logfile*`）；
3. 这背后的机制叫 **WAL（Write-Ahead Logging，先写日志再写数据）**：redo log 落盘后，即使数据页还没刷盘，崩溃后也能靠 redo log 恢复，保证事务的持久性。

它的三大作用：

- **减少磁盘 I/O**：把多次零散的日志写入合并成一次批量顺序写，避免每条日志都触发一次磁盘写；
- **提升事务吞吐**：配合 **组提交（group commit）**，多个事务的日志一起刷盘，摊薄每次 fsync 的开销；
- **保证崩溃恢复**：redo log 是崩溃恢复的依据，Log Buffer 是它最前面的那层缓冲。

> 一句话总结：**Log Buffer 是 redo log 的内存缓冲，先写内存再批量刷盘，兼顾性能与崩溃恢复。**

## 三、扩展知识

### 1）Log Buffer 在 InnoDB 落盘链路中的位置

一条 UPDATE 语句产生的数据，要经历"内存 → 日志 → 数据文件"两条链路：

![Log Buffer 与 redo log 落盘流程](mysql.assets/045-log-buffer-flow.svg)

### 2）Log Buffer 的默认大小和配置

Log Buffer 大小由参数 **`innodb_log_buffer_size`** 控制：

- MySQL 5.6 及以前默认 **8MB**；
- MySQL 5.7 / 8.0 默认 **16MB**。

一般 16MB~64MB 就够用了。**它不需要太大**：因为事务提交时日志就会刷盘，buffer 只是暂存，不像 Buffer Pool 需要长期缓存数据页。如果设置过大，反而可能因为"日志积压太多才刷盘"导致刷盘时出现瞬时抖动。

### 3）Log Buffer 什么时候会刷盘（flush）

主要有四个时机：

1. **事务提交时**：由 `innodb_flush_log_at_trx_commit` 控制（见下）；
2. **Log Buffer 空间不足时**：当 buffer 剩余空间不足（约写到一半以上）时，会强制刷盘腾空间；
3. **每秒一次**：InnoDB 后台线程 `master thread` 每秒刷新一次；
4. **检查点（checkpoint）时**：推进检查点前，需要保证对应日志已落盘。

### 4）关键参数 innodb_flush_log_at_trx_commit

这是本题最容易被追问的点，三个取值直接决定"性能 vs 安全"的取舍：

| 取值 | 事务提交时做什么 | 数据安全性 | 性能 |
|------|----------------|-----------|------|
| `0` | **不刷盘**，靠后台每秒刷一次 | 最差，可能丢最近 1 秒日志 | 最高 |
| `1` | **每次提交都刷盘**（fsync） | 最安全，不丢已提交事务 | 最低（默认值） |
| `2` | 写到**操作系统缓存（page cache）**，每秒刷一次 | 中等，MySQL 崩溃不丢、断电丢 1 秒 | 中等 |

- 值为 `1` 是**默认值**，最安全，也是绝大多数生产环境的选择；
- 值为 `2` 的一个微妙点：日志写到了 OS 缓存就算"成功"，**MySQL 进程崩溃**日志还在（OS 没挂），但**机器断电**就丢了。

```bash
# 查看当前值
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit';
# 查看 log buffer 大小
SHOW VARIABLES LIKE 'innodb_log_buffer_size';
```

### 5）Log Buffer 和 redo log、binlog 的关系

- **Log Buffer**：内存缓冲区，装的是 redo log；
- **redo log**：InnoDB 层的重做日志（物理日志），循环写，保证崩溃恢复；
- **binlog**：Server 层的逻辑日志（语句/行），用于主从复制和基于时间点的恢复，两者是**两套独立的日志体系**。

## 四、面试官追问

### 追问 1：为什么事务提交要写日志，而不是直接把数据写到磁盘？

因为写日志是**顺序写**，写数据页是**随机写**。顺序写比随机写快得多，所以先写日志（快），数据页后台慢慢刷（慢），就能在保证持久性的同时大幅提升吞吐。这就是 WAL 的核心思想。

### 追问 2：innodb_flush_log_at_trx_commit = 2 时，MySQL 宕机和机器断电分别会怎样？

- **MySQL 进程崩溃**：日志已经写到 OS 的 page cache 里，进程挂了数据不丢，重启后 OS 缓存里的日志还能落盘；
- **机器断电**：page cache 是易失的，断电就没了，会丢失最近约 1 秒的日志。

### 追问 3：Log Buffer 写满了怎么办？

写不下时会**强制刷盘**，把 buffer 里的日志 flush 到 redo log 文件后再继续写入。如果日志产生速度持续快于刷盘速度，事务会被"卡住"等待刷盘完成，表现为写入变慢。

### 追问 4：redo log 和 binlog 有什么区别？

- **redo log**：InnoDB 层，**物理日志**（记录"哪个数据页改成了什么"），**循环写**（固定大小文件），用于**崩溃恢复**；
- **binlog**：Server 层，**逻辑日志**（记录 SQL 语句或行变更），**追加写**，用于**主从复制**和**数据恢复**。

## 五、相关延伸知识点

- **WAL 机制**：先写日志再写数据，是 InnoDB 持久性的基础，也是 Log Buffer 存在的根本原因。
- **两阶段提交（2PC）**：事务提交时 redo log 和 binlog 的协调，保证两者一致。
- **Buffer Pool**：缓存数据页和索引页的内存区域，和 Log Buffer（缓存日志）是两个不同的东西，别搞混。
- **checkpoint 检查点**：决定 redo log 哪些可以覆盖、数据页什么时候刷盘。
