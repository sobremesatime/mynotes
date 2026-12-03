# 043. 从 MySQL 获取数据，是从磁盘读取的吗？（buffer pool）

## 一、回答逻辑（答题思路）

先直接回答「**不是每次都从磁盘读**，先在 Buffer Pool 内存缓存里找」→ 讲 Buffer Pool 是什么、有哪些结构（free list / LRU list / flush list）→ 讲读和写两条流程 → 最后点出改进版 LRU 和 change buffer 两个加分点。

## 二、标准回答

**不是每次都从磁盘读。** InnoDB 里有一块内存区域叫 **Buffer Pool（缓冲池）**，数据页和索引页会先缓存在这里。查询时**先到 Buffer Pool 找**，命中了直接返回；没命中（称为缺页/缓存未命中）才去磁盘读，读到后也先加载进 Buffer Pool 再返回，下次再查就快了。

Buffer Pool 是 InnoDB 最重要的内存结构，几个关键点：

- **大小**：由 `innodb_buffer_pool_size` 控制，**默认 128MB**，生产通常调到物理内存的 **60%~80%**（MySQL 8.0 官方建议）。
- **存储单元**：按 **页（Page）** 管理，默认页大小 `innodb_page_size` = **16KB**，缓存的是数据页和索引页。
- **三大链表**：
  - **free list（空闲页链表）**：记录哪些页空闲，加载新数据时从这里取页。
  - **LRU list（缓存页链表）**：管理已缓存的页，按最近使用排序，淘汰时从尾部（最久未用）淘汰。
  - **flush list（脏页链表）**：记录被修改但还没写回磁盘的「脏页」，由后台线程统一刷盘。

**读流程**：查 Buffer Pool → 命中返回；未命中 → 磁盘读页 → 从 free list 拿空闲页装入 → 挂到 LRU list 头部 → 返回。

**写流程**（核心是 WAL）：更新时**先改 Buffer Pool 里的页**，标记为脏页（加入 flush list），**不立即写磁盘**，而是先写 redo log（WAL 机制），由后台线程异步把脏页刷回磁盘。这样写操作也很快。

> 一句话总结：**数据优先在 Buffer Pool 内存里读写，miss 才碰磁盘；写是先改内存 + 记 redo log，异步刷盘**。

## 三、扩展知识

### 1）Buffer Pool 结构与读写流程

![Buffer Pool 结构与流程](mysql.assets/043-buffer-pool.svg)

### 2）改进版 LRU（防止缓存污染）

Buffer Pool 的 LRU 链表不是简单的一条，而是分成两段：

- **young 区（新生代/热点区）**：占约 5/8，存放真正的热点数据。
- **old 区（老年代）**：占约 3/8，新读入的页先放在 old 区头部。

这么设计是为了防止**全表扫描/预读**把大量一次性数据塞进缓存、把热点页挤掉。只有 old 区页被**再次访问**且满足一定条件，才会晋升到 young 区。相关参数：`innodb_old_blocks_pct`（默认 37，即 old 区占 37%）、`innodb_old_blocks_time`。

### 3）Change Buffer（写缓冲）

当要修改**二级索引**的页、而该页又**不在 Buffer Pool** 中时，InnoDB 不会立刻去磁盘读这个页，而是把修改先记到 **change buffer** 里，等该页后续被读到 Buffer Pool 时再合并（merge）。好处是减少随机磁盘 IO，加速写入。参数 `innodb_change_buffering`（默认 all）、`innodb_change_buffer_max_size`（默认占 Buffer Pool 25%）。

### 4）Buffer Pool 为什么对性能影响巨大

内存读写比磁盘快几个数量级。**命中率越高越快**：命中率 = 命中次数 / 总访问次数。生产会监控 Buffer Pool 命中率，命中率低说明池太小或数据热点分散，需要调大 `innodb_buffer_pool_size`。MySQL 8.0 支持 `innodb_buffer_pool_in_core_file`、动态调整等能力。

## 四、面试官追问

### 追问 1：Buffer Pool 满了怎么办？

按 **LRU 算法淘汰**：从 LRU 链表尾部（最久未访问）淘汰页。被淘汰的页如果是**脏页**，要先写回磁盘再腾出空间给新页；干净页直接覆盖。同时新加载的页会从 free list 取，free list 空了就从 LRU 尾部淘汰补充。

### 追问 2：脏页是什么时候写回磁盘的？

不是每次改完就写，而是**后台异步刷盘**，几种触发时机：flush list 脏页比例超过阈值（`innodb_max_dirty_pages_pct`，默认 75%）、redo log 快写满、free list 不够、后台线程定期刷、数据库正常关闭时。配合 redo log 保证崩溃时数据可恢复（WAL）。

### 追问 3：为什么写操作要「先写 redo log 而不是直接写数据页」？

这就是 **WAL（Write-Ahead Logging）**：redo log 是**顺序写**、很小，写它很快；而数据页是**随机写**、16KB，直接刷盘很慢。先把修改记到 redo log（顺序 IO），数据页在内存改完就行，异步刷盘，崩溃后用 redo log 重放恢复，既保证持久性又保证性能。

### 追问 4：全表扫描会污染 Buffer Pool 吗？怎么防？

会。全表扫描会读入海量页，把热点数据挤出缓存。靠**改进版 LRU** 缓解：新读入的页先放 old 区，`innodb_old_blocks_time`（默认 1 秒）内再次访问才允许晋升 young 区，一次性扫过、1 秒内不重复访问的页很快被淘汰，不会挤走热点。

## 五、相关延伸知识点

- **redo log / WAL**：脏页异步刷盘的持久性保障。
- **Doublewrite Buffer**：脏页刷盘时防止「页写坏」。
- **Change Buffer**：二级索引的写缓冲。
- **页（Page）与行格式**：Buffer Pool 的基本存储单元。
