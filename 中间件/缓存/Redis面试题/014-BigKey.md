# 014. Redis 中的 Big Key 问题是什么？如何解决？

## 一、回答逻辑（答题思路）

先一句话定义 Big Key → 讲清它的四大危害（内存不均、阻塞、网络、影响复制持久化）→ 讲如何「发现」（排查命令）→ 讲如何「解决」（拆分、异步删除等）→ 最后点出 4.0 的 lazy-free 机制（引出追问）。

## 二、标准回答

**Big Key 就是「单个 key 的 value 过大」**——要么是一个 String 的 value 很大，要么是一个集合（List / Hash / Set / ZSet）的元素特别多。经验上的参考阈值：

- **String**：value 超过 **10KB**（也有团队按 1MB 从严）就值得警惕；
- **集合类型**：元素数量超过 **5 万个**，或整体达到几十 MB 以上。

Big Key 的危害主要有四点：

1. **内存不均**：集群（Cluster）按 slot 分片，一个超大 key 全落在一个节点上，造成**节点间内存严重倾斜**。
2. **阻塞**：Redis 是单线程，读一个超大 key（如几十 MB 的 String）要长时间占用主线程，其他命令排队；删除超大 key 时 `DEL` 更会**直接阻塞主线程**（4.0 之前尤其严重）。
3. **网络开销**：超大 value 在传输时占满带宽、造成网络拥塞。
4. **拖累复制与持久化**：主从复制、RDB 快照、AOF 重写都会放大这个超大对象的处理成本。

**解决思路**分「发现」和「治理」两步：

- **发现**：用 `redis-cli --bigkeys` 扫描统计各类型最大的 key；或用 `SCAN` + 类型长度命令（`STRLEN`/`LLEN`/`HLEN`/`SCARD`/`ZCARD`）逐批排查；也可用 `MEMORY USAGE key` 查单个 key 的内存占用。
- **治理**：拆分大 key、用异步删除 `UNLINK` 替代 `DEL`、清理历史数据、改结构等（详见扩展知识）。

## 三、扩展知识

### 1）Big Key 的危害与排查手段

<<<<<<< HEAD
![Big Key 危害与排查](Redis面试题.assets/014-bigkey-hazards.svg)
=======
![Big Key 危害与排查](assets/014-bigkey-hazards.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）如何发现 Big Key

```bash
# 扫描各类型中最大的 key（按类型给出 top 1，并统计整体）
redis-cli --bigkeys

# 查单个 key 的实际内存占用（字节）
MEMORY USAGE mykey

# 逐批扫描（避免 KEYS 全量阻塞）
SCAN 0 MATCH * COUNT 1000
# 拿到 key 后按类型查长度
STRLEN mystr   # String
LLEN mylist    # List
HLEN myhash    # Hash
SCARD myset    # Set
ZCARD myzset   # ZSet
```

注意：`redis-cli --bigkeys` 底层也是用 `SCAN` 遍历，**大 key 多时仍会占用一段时间 CPU**，建议在业务低峰执行；它统计的是「类型内最大」，不是「全部超过阈值的 key」，精确治理还需结合业务日志。

### 3）如何治理 Big Key

1. **拆分大 key**：
   - 大 String 按业务维度拆成多个小 String（如一个大 JSON 拆成字段级小 key）；
   - 大 Hash 按字段/前缀拆分到多个小 Hash，或按 `field` 哈希分散到 N 个小 Hash。
2. **异步删除 `UNLINK`（4.0+，重点）**：
   - `DEL` 是同步删除，释放大对象内存会阻塞主线程；
   - `UNLINK` 只是把 key 从字典「摘除」并标记，真正的内存释放交给**后台线程（lazy-free）**异步做，不阻塞主线程。
3. **开启 lazy-free 相关开关**：让「过期删除、淘汰、服务端主动删除」也走异步释放：

```bash
CONFIG SET lazyfree-lazy-expire yes     # 过期删除异步
CONFIG SET lazyfree-lazy-eviction yes   # 淘汰异步
CONFIG SET lazyfree-lazy-server-del yes # 服务端删除（如改名覆盖）异步
CONFIG SET replica-lazy-flush yes       # 从节点清库异步
```

4. **结构性优化**：能存 String 的别存大 List；用合适的数据结构减少内存放大。
5. **加过期时间、清理历史无用数据**：从源头避免 key 无限膨胀。

### 4）删除大 key 为什么危险

4.0 之前，删除一个超大集合（如几十万元素的 Hash）时，`DEL` 需要**在主线程里逐元素释放内存**，可能阻塞几百 ms 甚至数秒，导致整个 Redis 卡顿。4.0 引入 **lazy-free 机制**后，`UNLINK` 把释放内存的工作交给后台异步线程，主线程只做「摘除 key」这一轻量动作，几乎不阻塞。

## 四、面试官追问

### 追问 1：为什么不能用 KEYS 命令排查 Big Key？

`KEYS pattern` 会**一次性遍历全库所有 key 并阻塞主线程**，数据量大时直接把 Redis 卡死，生产禁用。正确做法是用 **`SCAN` 游标分批扫描**，它是增量遍历，不长时间阻塞。

### 追问 2：UNLINK 和 DEL 有什么区别？

- `DEL`：同步删除，立刻在当前线程释放内存，大 key 会阻塞。
- `UNLINK`：异步删除，先把 key 从字典摘除（此时已不可见），内存释放交给**后台 lazy-free 线程**，主线程不阻塞。日常删除建议用 `UNLINK`，小 key 两者差别不大。

### 追问 3：Big Key 和 Hot Key 是一回事吗？

不是。**Big Key** 指「value 大 / 元素多」（空间维度）；**Hot Key** 指「被高频访问」（时间/访问量维度）。一个大 key 可能同时是热点 key，但二者产生原因和治理手段不同：Big Key 靠拆分 + 异步删除，Hot Key 靠多级缓存 + 复制多份分散。

### 追问 4：主从复制场景下，Big Key 会带来什么额外风险？

全量同步时，主节点要把 RDB 快照发给从节点，超大 key 会拉长 RDB 生成和传输时间；从节点加载 RDB 也会变慢。若删除大 key 用的是同步 `DEL`，删除命令本身会传播到从节点，从节点也要阻塞执行一次删除。所以治理 Big Key 对复制链路同样重要。

## 五、相关延伸知识点

- **SCAN 游标遍历**：增量遍历 key 的正确姿势，配合 `COUNT` 控制每批数量。
- **Lazy-free（异步删除）**：4.0 引入，`UNLINK` + 一组 `lazyfree-*` 配置。
- **热点 key**：与 Big Key 并列的另一个常见问题，治理思路不同。
- **内存碎片整理**：`activedefrag` 主动整理碎片，与内存占用问题相关。
