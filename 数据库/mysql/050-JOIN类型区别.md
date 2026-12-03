# 050. MySQL 中 INNER JOIN、LEFT JOIN 和 RIGHT JOIN 的区别是什么？

## 一、回答逻辑（答题思路）

先用"以哪张表为基准"一句话点破本质（INNER 取交集、LEFT 以左表为基准、RIGHT 以右表为基准）→ 各举一个小例子说明匹配结果 → 补一个"没匹配上时用什么值填充"的关键点 → 收尾点出 LEFT JOIN 最常用、RIGHT JOIN 可被改写。

## 二、标准回答

三者的区别，核心在**"以哪张表为主表（基准表）"**，以及**"匹配不上时保留谁、用什么填充"**：

- **INNER JOIN（内连接）**：只返回**两表都匹配上**的行，相当于取**交集**。任何一边匹配不上，这一行都不出现。
- **LEFT JOIN（左连接）**：以**左表为基准**，左表所有行都返回；右表匹配上就拼上，匹配不上用 **NULL** 填充。
- **RIGHT JOIN（右连接）**：以**右表为基准**，右表所有行都返回；左表匹配上就拼上，匹配不上用 **NULL** 填充。

举例，假设：

```sql
-- 员工表 emp：id=1 张三, id=2 李四
-- 部门表 dept：id=1 研发部, id=3 市场部
```

```sql
SELECT * FROM emp INNER JOIN dept ON emp.dept_id = dept.id;
-- 结果：只有 (张三, 研发部) 这一行。李四没部门、市场部没人，都不出现

SELECT * FROM emp LEFT JOIN dept ON emp.dept_id = dept.id;
-- 结果：(张三, 研发部) + (李四, NULL)   ← 左表李四保留，右表补 NULL

SELECT * FROM emp RIGHT JOIN dept ON emp.dept_id = dept.id;
-- 结果：(张三, 研发部) + (NULL, 市场部)  ← 右表市场部保留，左表补 NULL
```

> 一句话总结：**INNER 取交集，LEFT 以左表为准（右表缺的补 NULL），RIGHT 以右表为准（左表缺的补 NULL）。**

## 三、扩展知识

### 1）三种 JOIN 的集合关系（维恩图）

![INNER / LEFT / RIGHT JOIN 集合关系](mysql.assets/050-join-types.svg)

### 2）为什么实际工作中 LEFT JOIN 用得最多

因为业务上常见的需求是"**主表为主，关联表可有可无**"：比如查订单列表，顺便带出用户昵称（没昵称也要显示订单）。这种"保主表"的语义正好是 LEFT JOIN。而 RIGHT JOIN 完全可以**把两表位置对调**改写成 LEFT JOIN，所以工程上一般统一用 LEFT JOIN，避免两种写法混用带来的可读性问题。

```sql
A RIGHT JOIN B  等价于  B LEFT JOIN A
```

### 3）ON 和 WHERE 在 LEFT JOIN 里的区别（高频坑点）

- **ON 里的条件**：是"连接条件"，只影响**匹配过程**——不满足条件的右表行匹配不上，但**左表行依然保留**（补 NULL）；
- **WHERE 里的条件**：是"过滤条件"，作用在**连接后的结果集**上——会把补了 NULL 的行也过滤掉，效果上可能变成 INNER JOIN。

```sql
-- 左表行即使没匹配也会被 WHERE 过滤掉，等于变相 INNER JOIN
SELECT * FROM emp LEFT JOIN dept ON emp.dept_id = dept.id WHERE dept.id IS NOT NULL;
```

### 4）JOIN 条件的字段要建索引

关联字段（如 `emp.dept_id` 和 `dept.id`）必须有索引，否则 JOIN 会走全表扫描/BNLJ，性能急剧下降。这是 JOIN 优化的第一优先级。

## 四、面试官追问

### 追问 1：LEFT JOIN 时，过滤条件写在 ON 里和写在 WHERE 里结果一样吗？

**不一样**。ON 是连接条件，左表行不会因为 ON 不满足而被丢弃；WHERE 是结果过滤，会把补 NULL 的行也过滤掉。`WHERE 右表字段 IS NOT NULL` 会直接把 LEFT JOIN 变成 INNER JOIN 的效果。

### 追问 2：怎么用 LEFT JOIN 找出"只存在于左表、右表没有"的记录？

利用"匹配不上补 NULL"的特性，用 `WHERE 右表主键 IS NULL` 过滤：

```sql
SELECT * FROM emp LEFT JOIN dept ON emp.dept_id = dept.id
WHERE dept.id IS NULL;   -- 没有部门的员工（李四）
```

注意这里 `IS NULL` 必须写在 **WHERE**（不是 ON），且要用**右表的主键/非空字段**判断，避免右表本身有 NULL 造成误判。

### 追问 3：INNER JOIN 和 LEFT JOIN 在性能上有区别吗？

在**结果集相同**的情况下，性能差异不大，优化器可能生成相同的执行计划。真正的性能差异来自**驱动表选择**和**索引**。但注意：LEFT JOIN 会强制**左表为驱动表**（因为要保留左表所有行），所以 LEFT JOIN 时左表的大小直接影响性能，不能像 INNER JOIN 那样由优化器自由挑小表做驱动表。

### 追问 4：MySQL 有没有 FULL JOIN？

MySQL 本身**不支持 `FULL OUTER JOIN`**。要模拟"两表全集"（左有右无、右有左无都保留），通常用 **`LEFT JOIN ... UNION ... RIGHT JOIN`**（或 UNION ALL 去重）实现。

## 五、相关延伸知识点

- **驱动表**：LEFT JOIN 强制左表为驱动表，关联效率与左表大小、右表索引直接相关。
- **JOIN 底层算法**：Nested Loop Join、Block Nested Loop Join、MySQL 8.0 的 Hash Join。
- **外键约束**：JOIN 是查询行为，外键是数据约束，两者没有必然联系。
- **UNION / UNION ALL**：模拟 FULL JOIN、合并多结果集，注意 UNION 会去重、UNION ALL 不去重。
