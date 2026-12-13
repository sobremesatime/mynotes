# 045. Redis 的 ListPack 数据结构是什么？

## 一、回答逻辑（答题思路）

先说「是什么、为什么出现」（解决 ziplist 的连锁更新）→ 讲内部结构（encoding + data + backlen）→ 讲它是如何从后往前遍历消除 prevlen 的 → 最后讲演进（7.0 全面替代 ziplist）。

## 二、标准回答

**ListPack（紧凑列表）**是 Redis **5.0 引入、7.0 全面启用**的一种紧凑内存数据结构，用来**替代 ziplist**，解决 ziplist 最痛的「连锁更新」问题。

**1）结构**

整体：`total-bytes(总字节数) + num-elements(元素数) + entry1 + entry2 + ... + 0xFF 结束标记`。

每个 entry 由三部分组成：

- **encoding**：编码类型 + 长度，支持小整数（0~127）和字符串（变长编码）
- **data**：实际数据
- **backlen**：记录「该 entry 总长度」，**用于从后往前遍历**

**2）核心设计：用 backlen 替代 prevlen**

ziplist 的 entry 存的是 `prevlen`（**前一个**元素的长度），当前一个元素长度变化时，会引发后面一连串 entry 的 prevlen 字段都要改，即**连锁更新**（cascade update），最坏 O(n²)。

listpack 不存 prevlen，改存 `backlen`（**本元素自己的长度**，放末尾）。从后往前遍历时，读最后一个字节就知道 entry 总长，从而定位到前一个 entry。**元素长度变化只影响自己，不会牵动后续元素**，从根本上消除了连锁更新。

**3）优点**

- 内存紧凑（和 ziplist 一样省内存）
- **无连锁更新**，插入删除更稳定
- 支持从后往前遍历（靠 backlen）

**4）应用范围**

Redis 7.0 起，Hash（小数据）、ZSet（小数据）、Set（纯整数小集合）、Stream 等底层都从 ziplist 换成了 listpack。

> 一句话总结：**ListPack 是 ziplist 的升级版，用「backlen 反向遍历」替代 prevlen，消除连锁更新，7.0 全面替代 ziplist**。

## 三、扩展知识

### 1）Ziplist vs ListPack 结构对比

<<<<<<< HEAD
![Ziplist 与 ListPack 结构对比](Redis面试题.assets/45-listpack.svg)
=======
![Ziplist 与 ListPack 结构对比](assets/45-listpack.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）为什么 backlen 能消除连锁更新

ziplist 依赖「前一个元素长度」来定位前一个元素，前元素一变长，后面所有 prevlen 都得跟着变；listpack 每个 entry 记录的是「自己的长度」，元素变长只改自己 entry，后面的 entry 完全不受影响。

### 3）listpack 的 encoding 编码

- 小整数 0~127：1 字节直接存
- 整数：多种变长编码（如 int13、int16、int32、int64）
- 字符串：变长长度 + 内容
- 所有编码都追求「能用短字节就不用长字节」，从而紧凑省内存

## 四、面试官追问

### 追问 1：ziplist 的连锁更新具体是什么？

ziplist 每个 entry 存 `prevlen`（前一个元素长度）。当某个元素长度从 ≤254 字节变成 ≥254 字节时，`prevlen` 要从 1 字节扩到 5 字节，导致下一个 entry 变长，下一个的下一个又变长……连锁反应，可能 O(n²)。

### 追问 2：listpack 怎么从后往前遍历？

每个 entry 末尾存 `backlen`（本 entry 总长度，变长编码）。从最后一个 entry 开始，读 backlen 就知道该 entry 占多少字节，往前跳相应字节即定位到前一个 entry，如此回溯。

### 追问 3：Redis 哪些结构用 listpack？

7.0 起：Hash、ZSet、Set（纯整数）、Stream 的小规模存储都改用 listpack 替代 ziplist；配置项也从 `*-ziplist-*` 改成了 `*-listpack-*`（如 `hash-max-listpack-entries`）。

## 五、相关延伸知识点

- **Ziplist / Quicklist**：listpack 的前身
- **连锁更新**：ziplist 的经典问题
- **紧凑内存结构设计**：变长编码
- **Hash / ZSet 底层**：ziplist → listpack 的迁移
