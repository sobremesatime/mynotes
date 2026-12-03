# 064. MySQL 中 EXISTS 和 IN 的区别是什么？

## 一、回答逻辑（答题思路）

先一句话给结论（IN 是"值是否在集合里"，EXISTS 是"是否存在至少一行"）→ 分别讲两者语义和执行方式 → 用等价改写说明关系 → 重点讲性能差异和 NULL 这个坑 → 收尾给选型建议。

## 二、标准回答

`IN` 和 `EXISTS` 都能表达"子查询匹配"的语义，但本质不同：

- **IN**：判断**某个值是否在子查询返回的结果集合里**。子查询返回一个"值列表"，主查询的列去和列表里的每个值比较。
- **EXISTS**：判断**子查询是否返回了至少一行**。它只关心"有没有"（返回 true/false），不关心返回什么值，通常是**相关子查询**（子查询里引用外层表的列）。

经典例子（查"有订单的用户"）：

```sql
-- IN 写法
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders);

-- EXISTS 写法（相关子查询）
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

两者可以**互相等价改写**，但执行思路不同：

- **IN**：MySQL 会把子查询结果**物化（materialize）成一个临时表/值列表**，再做匹配（现代优化器常转换成 semi-join 优化）；
- **EXISTS**：外层表**逐行**去执行子查询，子查询里通常走索引，**找到一行就短路返回 true**，不继续扫。

> 一句话总结：**IN 判断"值在不在集合里"，EXISTS 判断"有没有至少一行"，两者可等价改写，EXISTS 通常逐行短路判断。**

## 三、扩展知识

### 1）IN 与 EXISTS 的执行方式对比

![IN vs EXISTS 的执行差异](mysql.assets/064-exists-vs-in.svg)

### 2）性能上的经验结论

经典经验（也受索引、数据量、MySQL 版本影响）：

- **外层表大、子查询表小** → 用 `IN`（子查询结果集小，物化成本低）；
- **外层表小、子查询表大** → 用 `EXISTS`（外层逐行到子查询走索引，短路判断）。

但要注意：**MySQL 5.6 之后优化器会做 semi-join 半连接优化**，很多场景 IN 和 EXISTS 的执行计划已经趋同，性能差距不像老版本那么大。真正决定性能的还是**有没有合适的索引**。

### 3）NOT IN 的 NULL 大坑（重点）

`NOT IN` 遇到子查询结果里含 **NULL** 时会出问题：`x NOT IN (1, 2, NULL)` 的结果永远不是 TRUE（因为和 NULL 比较结果未知），导致**查不到任何行**。所以：

- 用 `NOT EXISTS` 替代 `NOT IN` 更安全（EXISTS 只看"是否存在匹配行"，不受 NULL 干扰）：

```sql
-- 有坑：若 orders.user_id 含 NULL，NOT IN 结果可能为空
SELECT * FROM users WHERE id NOT IN (SELECT user_id FROM orders);

-- 安全：NOT EXISTS
SELECT * FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

同理，`IN` 本身一般不受 NULL 影响，但 `NOT IN` 要格外小心。

### 4）EXISTS 和 IN 的等价改写规则

- `A IN (SELECT c FROM B)` ≈ `EXISTS (SELECT 1 FROM B WHERE B.c = A.某列)`
- `NOT IN` ≈ `NOT EXISTS`（但 NOT EXISTS 对 NULL 更安全）
- EXISTS 的子查询里 `SELECT 1` / `SELECT *` 都无所谓，因为只判断"有无行"，返回内容被忽略。

### 5）什么时候用哪个

- 判断"**值是否在某个集合**"、子查询结果集小且非 NULL → `IN`，语义直观；
- 判断"**是否存在匹配行**"、子查询表大但索引好、或担心 NULL 问题 → `EXISTS`；
- `NOT IN` 一律谨慎，尽量用 `NOT EXISTS`。

## 四、面试官追问

### 追问 1：EXISTS 子查询里 SELECT 1 和 SELECT * 有区别吗？

没区别。EXISTS 只关心子查询**是否返回至少一行**，返回的具体列被忽略，写 `SELECT 1`、`SELECT *` 或 `SELECT 任意列` 效果一样（`SELECT 1` 只是习惯写法，语义上更明确）。

### 追问 2：为什么说 NOT IN 有 NULL 的坑？

因为 `x NOT IN (1, 2, NULL)` 会展开成 `x<>1 AND x<>2 AND x<>NULL`，而任何值和 NULL 比较结果都是 NULL（未知），整个条件不为 TRUE，所以查不到行。若子查询结果里出现 NULL，NOT IN 会意外地"查空"。NOT EXISTS 不受影响。

### 追问 3：IN 和 EXISTS 到底哪个快？

没有绝对答案，取决于**外层表/子查询表大小、索引、MySQL 版本**。经验上：外层大、子查询小用 IN；外层小、子查询大用 EXISTS。但 5.6+ 的 semi-join 优化让两者经常趋同，**关键还是索引是否合适**，可以用 EXPLAIN 对比实际执行计划。

### 追问 4：IN 的子查询结果太大怎么办？

结果集太大会让"物化"成本高、内存/临时表压力大。可以：改用 EXISTS（短路判断）、或改写成 JOIN、或给子查询列加索引减少扫描。必要时用 EXPLAIN 看优化器实际走了什么。

## 五、相关延伸知识点

- **相关子查询 vs 非相关子查询**：EXISTS 通常是相关子查询，理解其逐行执行方式。
- **semi-join 半连接优化**：MySQL 对 IN/EXISTS 的现代优化手段。
- **JOIN 改写**：IN/EXISTS 常可改写为 JOIN，三者的性能权衡。
- **NULL 三值逻辑**：SQL 中与 NULL 比较的"真/假/未知"三值逻辑。
