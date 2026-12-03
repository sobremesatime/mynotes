# 031. 如何使用 MySQL 的 EXPLAIN 语句进行查询分析?

## 一、回答逻辑（答题思路）

先说 EXPLAIN 是干嘛的（看执行计划、不真正执行）→ 给基本用法和 SQL 示例 → 讲重点看哪几列（type / key / rows / Extra）→ 每个关键列说明"好/坏"标准 → 补 `EXPLAIN ANALYZE` 这个 8.0 增强。

## 二、标准回答

`EXPLAIN` 用来查看一条 SQL 的**执行计划**：走哪个索引、扫描多少行、是否排序/临时表等，**只做分析、不真正执行**（`EXPLAIN ANALYZE` 除外）。

```sql
EXPLAIN SELECT * FROM user WHERE age > 20 ORDER BY create_time DESC LIMIT 10;
```

结果是一张表，**重点看这几列**：

**1）type（访问类型，最关键）**

表示"怎么找到数据的"，从好到差排序：

```
system > const > eq_ref > ref > range > index > ALL
```

- `const`：主键/唯一索引等值查，最多一行（最快）。
- `eq_ref`：连表时用主键/唯一索引匹配。
- `ref`：非唯一索引等值查。
- `range`：索引范围扫描（`>`、`<`、`BETWEEN`、`IN`）。
- `index`：全索引扫描（扫整个索引而非整表，略好于 ALL）。
- `ALL`：**全表扫描（最差，要优化）**。

**2）key / possible_keys**

- `possible_keys`：可能用到的索引。
- `key`：**实际用到的索引**。如果 possible_keys 有、key 为 NULL，说明没用上索引。

**3）rows（预估扫描行数）**

优化器预估要扫描多少行，**越少越好**。它和实际可能偏差，但量级有参考价值。

**4）Extra（附加信息，重点）**

- `Using index`：**覆盖索引**，只读索引不回表（好）。
- `Using where`：在 Server 层用 WHERE 过滤（未完全走索引条件）。
- `Using index condition`：**索引条件下推（ICP）**，把过滤下推到存储引擎（好）。
- `Using temporary`：用了**临时表**（排序/去重/分组，要警惕）。
- `Using filesort`：**额外排序**，没走索引排序（要优化）。
- `Using join buffer`：连表用了 join buffer（说明关联字段可能没索引）。

> 优化目标一句话：**type 尽量到 range 及以上（最好 ref/const），key 不为空，rows 尽量小，Extra 尽量是 Using index、避免 Using filesort / Using temporary**。

## 三、扩展知识

### 1）EXPLAIN 关键列速查

type 等级从好到差、Extra 各字段的"好/坏"含义，是判断 SQL 是否高效的核心。

![EXPLAIN 关键列速查](mysql.assets/031-explain-columns.svg)

### 2）EXPLAIN 各列含义速查表

| 列名 | 含义 |
| --- | --- |
| id | 查询序号，值越大越先执行，相同 id 从上到下 |
| select_type | 查询类型：SIMPLE / PRIMARY / SUBQUERY / DERIVED / UNION |
| table | 当前访问的表 |
| partitions | 命中的分区 |
| type | **访问类型（最重要）** |
| possible_keys | 可能用到的索引 |
| key | **实际使用的索引** |
| key_len | 索引使用长度（字节） |
| ref | 与索引比较的列或常量 |
| rows | **预估扫描行数** |
| filtered | 按表条件过滤后剩余行的百分比 |
| Extra | **附加信息（重点）** |

### 3）MySQL 8.0 的 EXPLAIN ANALYZE

`EXPLAIN ANALYZE` 会**真正执行**这条 SQL 并统计真实耗时，输出比普通 EXPLAIN 多了**实际时间、实际行数**，能发现"预估行数和实际行数差很多"的统计信息失真问题：

```sql
EXPLAIN ANALYZE SELECT * FROM user WHERE age > 20;
-- 输出里带 actual time、rows 等真实执行数据（注意：真的会执行 SQL）
```

### 4）常见优化动作（对应上面的坏信号）

- `type=ALL` → 检查 WHERE 是否命中索引、是否函数包裹了索引列（`WHERE YEAR(create_time)=2024` 会导致索引失效）。
- `Extra=Using filesort` → 让 `ORDER BY` 的字段走索引（或加联合索引）。
- `Extra=Using temporary` → 优化 GROUP BY / DISTINCT，尽量用索引排序。
- `rows` 巨大 → 看是否缺少过滤条件或索引选择性差。

### 5）索引失效的常见场景（结合 EXPLAIN 排查）

- 对索引列用**函数/运算**：`WHERE LEFT(name,3)='abc'`、`WHERE age+1=20`。
- 隐式类型转换：`WHERE phone = 13800000000`（phone 是 varchar）。
- 前导模糊：`LIKE '%abc'`。
- `OR` 连接非索引列、`!=`/`<>`、`IS NULL` 等（视版本与优化器而定）。

## 四、面试官追问

### 追问 1：type 里的 index 和 ALL 有什么区别？

`index` 是**全索引扫描**：扫描的是索引树而不是数据页，因为索引比整行数据小，扫描成本略低于 ALL；`ALL` 是**全表扫描**：扫整张表的数据页。两者都是"全扫"，都需要优化，但 index 通常比 ALL 略好（尤其在覆盖索引场景）。

### 追问 2：rows 是精确值吗？

不是。rows 是优化器根据**统计信息（索引基数 cardinality）**预估的值，可能和实际偏差较大。若偏差大，说明统计信息过期，可 `ANALYZE TABLE` 重新收集。要精确用 `EXPLAIN ANALYZE`。

### 追问 3：key_len 有什么用？

`key_len` 表示这次用到的索引**字节长度**。它可以判断**联合索引用到了几列**：联合索引 (a,b,c)，如果 key_len 只覆盖了 a 的长度，说明只用了最左前缀 a，后面的列没用到。是排查"联合索引到底用了多少"的重要依据。

### 追问 4：Using index 和 Using index condition 有什么区别？

`Using index` = **覆盖索引**，所需列全在索引里，**不回表**（最优）；`Using index condition` = **索引条件下推（ICP）**，把部分 WHERE 过滤下推到存储引擎在索引遍历时做，减少回表次数，但**仍可能回表**。两者都算优化，但 Using index 更彻底。

## 五、相关延伸知识点

- **索引原理 / 最左前缀 / 覆盖索引**：EXPLAIN 结果背后的索引知识。
- **联合索引设计**：结合 key_len 判断索引使用程度。
- **慢查询分析**：EXPLAIN 是 `slow log` 里慢 SQL 优化的第一步。
- **统计信息与 cardinality**：影响 rows 预估值。
- **optimizer trace**：`SET optimizer_trace='enabled=on'` 查看优化器选择索引的过程。
