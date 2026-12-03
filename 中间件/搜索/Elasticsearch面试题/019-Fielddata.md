# 019. Elasticsearch 中的 Fielddata 是什么？如何优化其性能？

## 一、回答逻辑（答题思路）

先一句话给结论（Fielddata 是 text 字段做排序/聚合时、在内存里按"字段→文档值"构建的正排结构，非常吃内存，优化就是尽量用 doc_values 替代、限制缓存、避免在 text 上聚合）→ 讲清 Fielddata 是什么、为什么需要 → 讲它的内存问题 → 重点讲优化手段 → 最后点出 doc_values 是默认更好的替代。

## 二、标准回答

**Fielddata**：Elasticsearch 中，当需要对 **text 类型字段**做**排序、聚合**时，ES 在**内存（堆）**里临时构建的一种结构，记录"每个字段值 → 对应文档列表"（类似正排）。

**为什么需要 Fielddata：**

- 排序/聚合需要"**从字段值出发找文档**"的正排能力。
- 但 text 字段是**分词后建倒排**的（词 → 文档），本身没有现成的正排数据。
- 所以 ES 只能**现场把倒排"反转"**成 Fielddata（词 → 文档列表），供排序聚合使用。

**它的问题（内存杀手）：**

- Fielddata 构建在 **JVM 堆内存**里，**不落盘**、不压缩（早期版本）。
- 对大量 text 字段做聚合/排序，会**瞬间吃掉大量堆内存**，引发频繁 GC 甚至 **OOM**。

**如何优化（核心考点）：**

**1）用 doc_values 替代（首选）**

`keyword`、数值、日期等非 text 字段默认开启 **doc_values**——一种**列式、存磁盘（经 OS 缓存）** 的正排结构，排序聚合**不走堆内存 Fielddata**，性能好、不 OOM。所以能用 keyword 就用 keyword，别用 text。

**2）避免对 text 字段聚合/排序**

text 字段要排序聚合，改用它的 `keyword` 子字段（如 `title.keyword`），走 doc_values。

**3）限制 Fielddata 缓存大小**

`indices.fielddata.cache.size`（默认无限制）设为堆内存的一个比例（如 20%），超限触发 **circuit breaker（熔断）**，拒绝请求而不是 OOM。

**4）启用熔断器（Circuit Breaker）**

`indices.breaker.fielddata.limit` 限制 Fielddata 占堆上限，超限直接报错，保护集群。

> 一句话总结：Fielddata 是 text 字段排序聚合时在堆内存构建的正排结构、易 OOM；优化首选 doc_values、改 keyword 子字段、限制缓存和熔断。

## 三、扩展知识

### 1）Fielddata 与 doc_values 对比

Fielddata 走堆内存、易 OOM，doc_values 走磁盘列式、更安全：

![Fielddata 与 doc_values](Elasticsearch面试题.assets/019-fielddata.svg)

### 2）Fielddata vs doc_values 的本质区别

| 维度 | Fielddata | doc_values |
|------|-----------|-----------|
| 适用字段 | text（分词）| keyword/数值/日期 |
| 存储 | JVM 堆内存 | 磁盘（列式，经 OS 缓存）|
| 构建时机 | 首次排序聚合时懒加载 | 索引时就构建好 |
| 内存风险 | 高（易 OOM）| 低 |

所以 **doc_values 是默认更优的方案**，Fielddata 只在"不得不对 text 聚合"时才用。

### 3）为什么 doc_values 更适合

doc_values 是**列式存储**（按字段列存所有文档的值），排序聚合时**顺序读一列**即可，且走磁盘 + OS 页缓存，**不占 JVM 堆**，所以稳定、不易 OOM。这是它成为默认的原因。

### 4）什么场景还不得不用 Fielddata

极少数场景：要对 **text 字段本身**（而非 keyword 子字段）做排序或聚合，且无法改 mapping 时，才被迫用 Fielddata。但现代 ES 会**默认禁止**对 text 字段做排序/聚合（报错），需要显式 `fielddata=true` 才允许，且强烈不建议。

## 四、面试官追问

### 追问 1：Fielddata 和 doc_values 有什么区别？

Fielddata 是对 **text 字段**排序聚合时在**堆内存**构建的结构，易 OOM；doc_values 是 **keyword/数值/日期**字段的**磁盘列式**正排，索引时构建、走 OS 缓存、不占堆。doc_values 更安全，是默认方案。

### 追问 2：为什么 text 字段聚合容易 OOM？

因为 text 字段没有 doc_values，聚合时要**现场在堆内存里构建 Fielddata**，Fielddata 不落盘、占堆大，数据量大时瞬间吃满堆内存导致 OOM。所以应避免对 text 聚合，改用 keyword 子字段。

### 追问 3：怎么避免 Fielddata 导致的内存问题？

① 排序聚合用 keyword 子字段（走 doc_values）；② 不用 text 做聚合；③ 限制 `indices.fielddata.cache.size`；④ 开启熔断器 `indices.breaker.fielddata.limit`，超限拒绝请求保护集群。

### 追问 4：ES 默认允许对 text 字段排序吗？

**默认不允许**。现代 ES 对 text 字段排序/聚合会报错（因为代价太高），需要显式在 mapping 里设 `fielddata: true` 才允许。这本身就是一个"防呆"保护，提醒你别在 text 上做聚合。

## 五、相关延伸知识点

- **支持的数据类型**：text vs keyword 的选型（见 003）。
- **正向索引与倒排索引的区别**：Fielddata/doc_values 是正排（见 006）。
- **倒排索引**：text 字段的分词倒排（见 004）。
- **性能调优**：堆内存与 GC 优化（见 013）。
- **底层数据存储**：doc_values 的列式存储（见 013）。
