# 041. Redis 中的 Ziplist 和 Quicklist 数据结构的特点是什么？

## 一、回答逻辑（答题思路）

先分别讲清两者「是什么、什么结构、优点、缺点」→ 再点出「quicklist 是 ziplist 的链表」→ 最后说演进（ListPack 替代 ziplist）。

## 二、标准回答

**1）Ziplist（压缩列表）**

是一块**连续内存**的紧凑结构，把多个元素顺序塞进同一块内存。结构：`zlbytes(总字节数) + zltail(尾偏移) + zllen(元素数) + entry1 + entry2 + ... + zlend(0xFF 结束标记)`。每个 entry 包含 `prevlen(前一个元素长度) + encoding(编码) + data(数据)`。

- **优点**：内存紧凑、无指针开销，小数据量（少量短元素）时极省内存，且连续内存缓存友好。
- **缺点**：插入/删除要移动后面所有元素（O(n)）；`prevlen` 可能引发**连锁更新**（一个元素变长导致后面 prevlen 都变长）；元素多了效率低。

**2）Quicklist（快速列表）**

本质是**「ziplist 组成的双向链表」**。Redis 3.2 起 List 底层用 quicklist：把多个 ziplist 用双向指针串起来，每个节点是一个 ziplist。

- **优点**：兼顾内存紧凑（每个节点仍是压缩的 ziplist）和头尾操作高效（链表 O(1) 头尾插入）；避免了单个超长 ziplist 的性能问题。
- **参数**：`list-max-ziplist-size`（默认 -2，即每个 ziplist 节点 ≤8KB）控制单个节点大小；`list-compress-depth`（默认 0，不压缩）控制中间节点是否 LZF 压缩（只压缩中间、两端不压缩，因为两端常被访问）。

> 一句话总结：**Ziplist 是「一段紧凑内存」；Quicklist 是「一串 Ziplist 串成的双向链表」**。

## 三、扩展知识

### 1）Ziplist 与 Quicklist 结构对比

<<<<<<< HEAD
![Ziplist 与 Quicklist 结构](Redis面试题.assets/41-ziplist-quicklist.svg)
=======
![Ziplist 与 Quicklist 结构](assets/41-ziplist-quicklist.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）为什么 Quicklist 每个节点不直接用一个大 ziplist？

单 ziplist 越大，插入删除移动成本越高、连锁更新风险越大。拆成多个小 ziplist（默认 8KB），头尾操作只影响相邻节点，中间节点还可 LZF 压缩省内存。

### 3）连锁更新（cascade update）

Ziplist 的 entry 用 `prevlen` 记录前一个元素长度。当前一个元素从 254 字节以下变成 254 字节以上时，`prevlen` 字段要从 1 字节扩成 5 字节，导致后续所有 entry 都要跟着扩，连锁反应、最坏 O(n²)。这是 ziplist 的核心痛点，也是 ListPack 诞生的原因之一。

## 四、面试官追问

### 追问 1：List 底层在 3.2 之前和之后有什么区别？

3.2 之前 List 底层在元素少时用 ziplist、元素多或单个元素长时切换为普通双向链表（linkedlist）；3.2 起统一用 **quicklist**（ziplist 链表），不再用裸 linkedlist。

### 追问 2：ziplist 和 listpack 有什么区别？

listpack 用「backlen 反向遍历」代替 ziplist 的「prevlen」，从根本上消除了连锁更新，Redis 7.0 起全面替代 ziplist。

### 追问 3：quicklist 的压缩是怎么做的？

`list-compress-depth` > 0 时，中间节点用 LZF 压缩，两端各留 depth 个节点不压缩（保证头尾操作高效）。默认 0 不压缩。

## 五、相关延伸知识点

- **ListPack**：ziplist 的替代者，7.0 全面启用
- **Hash / Sorted Set 底层**：也用过 ziplist，后换 listpack
- **LZF 压缩算法**：quicklist 节点压缩
