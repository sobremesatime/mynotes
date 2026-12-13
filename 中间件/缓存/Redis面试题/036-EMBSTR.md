# 036. Redis 中 EMBSTR 对象的阈值设置为何为 44？其调整历史是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（44 字节是"embstr 编码的字符串最大长度"，由"64 字节对齐 CPU cache line"推导出来）→ 拆开 64 字节的组成（redisObject 16B + sdshdr8 头 3B + buf 44B + 结尾 \0 1B）→ 讲历史（Redis 3.2 之前 SDS 头是 8 字节，所以阈值是 39，3.2 改头结构后变 44）→ 最后说 embstr 的特点（只读、一次分配）。

## 二、标准回答

Redis 字符串有 **int / embstr / raw** 三种编码。其中 **embstr** 用于**长度 ≤ 44 字节**的短字符串，它的特点是把 `redisObject` 和字符串数据 **SDS** 放在**一块连续内存**里，一次 `malloc` 搞定。

**44 这个数字是怎么来的？** 关键在于把整块内存压进 **64 字节**（一个 CPU cache line 大小）：

```
redisObject 头 16 字节
+ sdshdr8 头     3 字节
+ buf 数据      44 字节
+ 结尾 '\0'      1 字节
= 64 字节
```

- 64 位系统上 `redisObject` 占 **16 字节**：`type`(4bit) + `encoding`(4bit) + `lru`(24bit) 共 4 字节，`refcount` 4 字节，`ptr` 指针 8 字节。
- 字符串用 **sdshdr8** 头，占 **3 字节**：`len` + `alloc` + `flags`。
- 剩下 `64 - 16 - 3 - 1 = 44` 字节给数据，所以 embstr 阈值就是 **44**。

> 一句话：**44 = 64(cache line) − 16(redisObject) − 3(sdshdr8) − 1(\0)**。

## 三、扩展知识

### 1）64 字节内存布局图

<<<<<<< HEAD
![embstr 编码 64 字节内存布局](Redis面试题.assets/036-sds-embstr.svg)
=======
![embstr 编码 64 字节内存布局](assets/036-sds-embstr.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）调整历史：39 → 44

早期 Redis（3.2 之前）的 SDS 头不是现在的 `len/alloc/flags`，而是 `int len + int free` 两个字段，各 4 字节，共 **8 字节**。那时：

```
64 - 16(redisObject) - 8(旧 SDS 头) - 1(\0) = 39 字节
```

所以**老版本 embstr 阈值是 39 字节**。

**Redis 3.2** 把 SDS 头改成了按长度分级的结构（`sdshdr5/8/16/32/64`），短字符串用 `sdshdr8`，头从 8 字节缩到 **3 字节**（`len` 1 字节 + `alloc` 1 字节 + `flags` 1 字节），于是阈值从 39 提升到 **44 字节**。

### 3）embstr 的特点和为什么这么做

- **一次分配、连续内存**：`redisObject` 和 SDS 数据紧挨着，减少 malloc 次数、提高缓存局部性。
- **只读**：embstr 是不可变的，任何修改（`APPEND`、`SETRANGE`、`INCR` 之外的写）都会先转成 raw 再改，因为 embstr 是连续内存，数据变长没法原地扩容。
- **超过 44 字节用 raw**：raw 的 `redisObject` 和 SDS 是两次分配，SDS 头还会升级为更大容量的 `sdshdr16/32/64`，支持原地扩容、预分配。

### 4）怎么验证

```bash
redis-cli set a "hello"
redis-cli object encoding a    # embstr
redis-cli set b "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"  # 44 个 a
redis-cli object encoding b    # embstr（≤44）
redis-cli set c "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" # 45 个 a
redis-cli object encoding c    # raw（>44）
```

## 四、面试官追问

### 追问 1：为什么一定要对齐 64 字节？

64 字节是 CPU **cache line** 的大小。让 embstr 对象整体落在一条 cache line 内，访问时**一次内存读取就能命中**，缓存局部性最好；超过一条 cache line 就要多次读取，性能会变差。这是 Redis 刻意控制短字符串对象体积的原因。

### 追问 2：embstr 修改会发生什么？为什么？

embstr 会把 `redisObject` 和数据紧挨着放，数据一旦变长就**没有预留空间原地扩容**，所以任何可能导致变长的修改，Redis 都会**先把 embstr 转成 raw**（重新分配、拷贝），再执行修改。这也是 embstr 被设计成"只读"的原因。

### 追问 3：Redis 3.2 之前阈值是 39，改到 44 带来了什么收益？

SDS 头从"`len`+`free` 共 8 字节"瘦身为"`len`+`alloc`+`flags` 共 3 字节"，节省了 5 字节，正好把阈值从 39 提到 44。收益：**更多短字符串能走 embstr**，享受一次分配 + cache line 对齐的好处，进一步减少内存和提升访问性能。

### 追问 4：sdshdr5/8/16/32/64 分别用在什么场景？

SDS 按字符串长度选不同大小的头，减少头开销：

- `sdshdr5`：极短（已基本废弃，只在特殊场景用）。
- `sdshdr8`：长度 < 256，如 embstr 的短字符串。
- `sdshdr16`：< 65536；`sdshdr32`：< 2^32；`sdshdr64`：更长的字符串（对应 raw 大字符串）。

## 五、相关延伸知识点

- **SDS（Simple Dynamic String）**：Redis 字符串底层，二进制安全、预分配、惰性释放。
- **int / embstr / raw 三种编码**：见"字符串类型最大值"那篇。
- **cache line 与缓存局部性**：数据结构的对齐优化思想。
- **redisObject 结构**：type/encoding/lru/refcount/ptr 各字段的作用。
