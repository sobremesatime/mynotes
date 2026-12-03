# 055. MySQL 中 TEXT 类型最大可以存储多长的文本？

## 一、回答逻辑（答题思路）

先纠正问题本身（TEXT 是一族类型，不是一个类型，各子类型长度不同）→ 直接给出四种 TEXT 类型的长度表 → 点出"最大能存 4GB（LONGTEXT）"这个答案 → 补充两个容易被忽略的关键点（实际受 max_allowed_packet 限制、存的是字节不是字符）。

## 二、标准回答

MySQL 里的 TEXT 其实是**一族文本类型**，按最大长度从小到大分四种：

| 类型 | 最大长度（字节） | 通俗说法 |
|------|----------------|---------|
| `TINYTEXT` | 255（2⁸−1） | 256 字节以内 |
| `TEXT` | 65,535（2¹⁶−1） | 64KB |
| `MEDIUMTEXT` | 16,777,215（2²⁴−1） | 16MB |
| `LONGTEXT` | 4,294,967,295（2³²−1） | 4GB |

所以"TEXT 最大能存多长"要分两层回答：

- 单说 TEXT 这一族里**最大的 LONGTEXT**，理论上限是 **4GB**（约 42.9 亿字节）；
- 具体到某种：TINYTEXT 255B、TEXT 64KB、MEDIUMTEXT 16MB、LONGTEXT 4GB。

**但实际能存多少，还要受 `max_allowed_packet` 限制**（默认 4MB，很多环境调到 64MB）。一次写入的数据包（含这条 SQL 携带的文本）不能超过这个值，所以 LONGTEXT 的 4GB 只是理论上限，**实际可用长度通常卡在 max_allowed_packet 上**。

> 一句话总结：**TEXT 分四档，最大的 LONGTEXT 理论 4GB，但实际受 max_allowed_packet 限制，默认 4MB。**

## 三、扩展知识

### 1）四种 TEXT 类型的长度阶梯

![TEXT 四种类型的长度阶梯](mysql.assets/055-text-type-length.svg)

### 2）几个重要补充

- **单位是"字节"不是"字符"**：UTF8 下一个中文占 3 字节、UTF8MB4 下占 4 字节。所以 `TEXT`（64KB）在 UTF8MB4 下实际能存的**字符数**是 65535 / 4 ≈ 16383 个字符左右。
- **`max_allowed_packet` 是硬上限**：默认 4MB（MySQL 5.7 为 4MB，8.0 为 64MB），一条语句/一次通信包不能超过它。要存大文本需同步调大这个参数。
- **TEXT 与 VARCHAR 的区别**：
  - `VARCHAR(n)` 长度可变、可参与索引、和行数据一起存储，适合较短的字符串；
  - `TEXT` 超过一定阈值会把数据**存到外部溢出页（off-page）**，行里只留指针，索引和排序受限。
- **TEXT 建索引要指定前缀长度**：TEXT 不能直接对整个列建索引，需 `INDEX idx (col(10))` 指定前缀。

### 3）实际选型建议

- 几十字符以内的短文本（名字、标题）→ `VARCHAR`；
- 几百到几千字符（简介、摘要）→ `TEXT` 或较大的 `VARCHAR`；
- 长文章、日志、富文本（几 KB ~ 几十 MB）→ `MEDIUMTEXT` / `LONGTEXT`；
- 超大文件（视频、图片等）不建议塞数据库，存**文件系统 / 对象存储（OSS）**，库里只存路径。

## 四、面试官追问

### 追问 1：LONGTEXT 最大是 4GB，那我直接存 4GB 的文本行不行？

理论上类型允许，但**实际几乎不可行**：`max_allowed_packet` 默认只有 4MB~64MB，一条语句根本塞不下 4GB；而且这么大的文本会让内存、网络、备份都扛不住。超大内容应该走对象存储，库里存路径。

### 追问 2：TEXT 和 VARCHAR 有什么区别？什么时候用哪个？

- 长度与存储：`VARCHAR` 适合较短、行内存储的字符串，可直接作为索引的一部分；`TEXT` 适合大文本，数据可能溢出到外部页，索引要指定前缀长度。
- 选型：短字符串用 VARCHAR，长文本用 TEXT/MEDIUMTEXT/LONGTEXT。

### 追问 3：TEXT 类型能建索引吗？

能，但**必须指定前缀长度**（不能对整个列建索引）：

```sql
ALTER TABLE article ADD INDEX idx_content (content(100));  -- 只索引前 100 字节
```

前缀长度要权衡"选择性"和"索引大小"，太短区分度差，太长索引变大。

### 追问 4：max_allowed_packet 是干嘛的？怎么改？

它是 MySQL 服务器和客户端之间**单次通信包（含一条 SQL 及其中数据）的最大字节数**，大 INSERT、大文本、大 BLOB 都可能超限报错 `Packet too large`。修改：

```sql
SET GLOBAL max_allowed_packet = 67108864;  -- 64MB
```

配置文件里设 `max_allowed_packet=64M`。客户端连接参数也要对应调大。

## 五、相关延伸知识点

- **BLOB 家族**：二进制大对象（TINYBLOB/BLOB/MEDIUMBLOB/LONGBLOB），长度阶梯与 TEXT 完全对应，只是存字节流。
- **VARCHAR(n) 的 65535 限制**：行级字节上限，与 TEXT 的设计取舍相关。
- **字符集与字节数**：UTF8MB4 下一个字符最多 4 字节，影响"字符长度 vs 字节长度"的换算。
- **对象存储（OSS）**：大文件/大文本的落地方案，数据库只存元数据和路径。
