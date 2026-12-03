# 039. Redis List 类型的常见操作命令有哪些？

## 一、回答逻辑（答题思路）

按「用途」分组列举（写入 / 读取 / 删除 / 阻塞 / 高级），每组给 1~2 个代表命令 + 时间复杂度，别死记顺序。

## 二、标准回答

Redis List 是**双向链表**实现的有序列表，命令按用途分五类：

**1）写入（头 / 尾插入）**

- `LPUSH key v1 v2 ...`：从**头部**插入，返回列表长度，O(1)（每个元素）
- `RPUSH key v1 v2 ...`：从**尾部**插入，O(1)
- `LINSERT key BEFORE|AFTER pivot value`：在指定元素前/后插入，O(n)

**2）读取**

- `LRANGE key start stop`：取区间，支持负数下标（-1 表示最后一个），O(n)
- `LINDEX key index`：按下标取元素，O(n)
- `LLEN key`：列表长度，O(1)

**3）删除 / 弹出**

- `LPOP key [count]`：从头部弹出；`RPOP key [count]` 从尾部弹出，O(1)
- `LREM key count value`：删除指定值的元素（count>0 从前往后删 count 个，count<0 从后往前，count=0 全删），O(n)
- `LTRIM key start stop`：只保留区间内元素，O(n)
- `LSET key index value`：按下标设置元素值，O(n)

**4）阻塞命令**

- `BLPOP key timeout` / `BRPOP key timeout`：列表为空时**阻塞等待**，超时返回 nil，timeout=0 表示永久阻塞。常用于消息队列消费端。

**5）高级命令**

- `RPOPLPUSH src dst`：从 src 尾部弹出并插入 dst 头部（6.2 起建议用 `LMOVE`）
- `LMOVE src dst LEFT|RIGHT LEFT|RIGHT`：灵活指定弹出 / 插入方向
- `LPOS key element`：返回元素首次出现的下标

## 三、扩展知识

### 1）常用命令速查

```bash
> RPUSH tasks a b c        # 尾部插入 [a,b,c]
> LPUSH tasks x            # 头部插入 [x,a,b,c]
> LRANGE tasks 0 -1        # 全部 [x,a,b,c]
> LPOP tasks               # 弹出头部 x
> RPOP tasks               # 弹出尾部 c
> LLEN tasks               # 2
> LREM tasks 1 a           # 删 1 个 a
> BRPOP tasks 0            # 阻塞等待尾部元素
```

### 2）注意点

- List 底层是**双向链表**（3.2 起是 quicklist），头尾操作 O(1)，中间操作 O(n)。
- `LRANGE` 返回整个区间，范围大时开销大，谨慎 `LRANGE key 0 -1` 拉大列表。
- 阻塞命令返回的是**两个元素**（key + value），很容易忽略 key 导致取错值。

## 四、面试官追问

### 追问 1：LPOP 和 RPOP 有什么区别？

一个从**头**弹出、一个从**尾**弹出。配合插入方向就能实现队列 / 栈：`RPUSH+LPOP` 是队列（先进先出），`LPUSH+LPOP` 是栈（后进先出）。

### 追问 2：BLPOP 和 LPOP 的区别？

LPOP 列表为空立即返回 nil；BLPOP 列表为空会**阻塞**直到有数据或超时，常用于消息队列消费端避免空轮询。

### 追问 3：List 底层是数组还是链表？

是**双向链表**（quicklist），所以头尾 O(1)、中间按下标访问 O(n)。因此 List 适合做队列 / 栈，不适合随机访问。

## 五、相关延伸知识点

- **队列 / 栈实现**：LPUSH/RPUSH + LPOP/RPOP 组合
- **消息队列**：BRPOP 阻塞消费
- **quicklist 数据结构**：List 底层实现
- **List 与 Stream**：Redis 5.0 的 Stream 是更强的消息队列
