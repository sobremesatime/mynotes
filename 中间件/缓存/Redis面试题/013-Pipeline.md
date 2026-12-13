# 013. Redis 的 Pipeline 功能是什么？

## 一、回答逻辑（答题思路）

先一句话说结论（批量打包命令、减少 RTT）→ 用「有/无 Pipeline 的往返次数」对比讲清原理 → 给命令和代码示例 → 最后点出与事务/Lua 的区别和注意事项（引出追问）。

## 二、标准回答

**Pipeline（管道）就是把多个命令一次性打包发送给 Redis，服务端按顺序执行完后，再一次性把结果返回**，核心目的是**减少网络往返次数（RTT）**。

在普通模式下，客户端每发一条命令都要等 Redis 回复才能发下一条，N 条命令就有 N 次 RTT；而 Pipeline 让客户端可以**连续把 N 条命令都发出去、不等回复**，服务端处理完后**一起返回 N 个结果**，只需要 **1 次 RTT**（严格说是 1 次往返 + N 条命令的传输）。

典型收益：在跨机房、RTT 较高（比如几十 ms）的场景下，批量操作几百上千条命令时，Pipeline 能把耗时的数量级从「N × RTT」降到「1 × RTT + 批量传输」，性能提升非常明显。

使用方式（以 Redis 自带客户端工具为例）：

```bash
# 用 --pipe 批量灌入（适合批量初始化数据）
cat commands.txt | redis-cli --pipe

# 其中 commands.txt 是 RESP 协议格式的命令流
(echo -en "PING\r\nPING\r\nPING\r\n"; sleep 1) | redis-cli
```

Go 代码示例（go-redis）：

```go
pipe := rdb.Pipeline()
for i := 0; i < 1000; i++ {
    pipe.Incr(ctx, "counter") // 只入队，不立刻发
}
cmds, err := pipe.Exec(ctx) // 一次性发送并接收全部结果
```

## 三、扩展知识

### 1）有无 Pipeline 的 RTT 对比

<<<<<<< HEAD
![Pipeline 减少 RTT](Redis面试题.assets/013-pipeline-rtt.svg)
=======
![Pipeline 减少 RTT](assets/013-pipeline-rtt.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）Pipeline 不是原子操作（重点）

Pipeline 只是**批量发送 + 批量接收**的传输优化，**不保证原子性**。服务端收到这批命令后，仍是**逐条执行**，中间可能**穿插其他客户端的命令**。所以别把 Pipeline 当「批量原子操作」用。

想要「原子」要另用别的手段：

- **MULTI/EXEC 事务**：命令一起排队、一起执行、不被打断，保证原子性（但没有条件分支）。
- **Lua 脚本**：脚本整体原子执行，还能写逻辑分支。

三者关系：**Pipeline 省 RTT（不原子）→ 事务保证原子（也能配合 Pipeline 用）→ Lua 脚本既有原子性又能写逻辑**。

### 3）Pipeline + 事务组合使用

事务本身每次也要来回，可以把「MULTI、多条命令、EXEC」整体塞进一个 Pipeline 一起发，进一步省 RTT：

```bash
MULTI
INCR counter
INCR counter
EXEC
```

### 4）使用注意事项

- **别一次塞太多命令**：服务端要把所有结果缓存在输出缓冲区里一次性回复，命令太多会撑爆 `client-output-buffer-limit`，甚至 OOM。
- **命令之间没有依赖时收益最大**：Pipeline 里后面的命令不能依赖前面命令的结果（因为是一起发出去的，拿不到中间结果做判断），需要中间结果的场景要么拆多批，要么用 Lua。
- **它优化的是网络，不是执行速度**：Redis 还是单线程逐条执行命令，Pipeline 省的是「网络等待」，不是「CPU 执行时间」。

## 四、面试官追问

### 追问 1：Pipeline 和事务（MULTI/EXEC）有什么区别？

- **目的不同**：Pipeline 为了**省 RTT（性能）**；事务为了**原子性（正确性）**。
- **原子性**：事务执行期间不插入其他命令；Pipeline 不保证原子，命令可能和其他客户端命令穿插。
- 两者可以**组合**：把事务命令用 Pipeline 发送，既省 RTT 又保证原子。

### 追问 2：Pipeline 和 Lua 脚本都是批量，怎么选？

- 只是**简单地把多条互不依赖的命令发过去**、追求性能 → 用 **Pipeline**。
- 需要**原子性 + 逻辑分支/依赖中间结果** → 用 **Lua 脚本**。
- Lua 脚本能做的事（读值→判断→写）Pipeline 做不到，因为 Pipeline 拿不到中间结果。

### 追问 3：Pipeline 能提升多少性能？什么场景收益最大？

本质是把「N 次 RTT」降到「约 1 次 RTT」。**RTT 越高、命令条数越多**，收益越大。同机房 RTT 很低（零点几 ms）时提升有限；跨机房/跨地域部署时提升非常可观。

### 追问 4：Pipeline 里某条命令执行失败会怎样？

Pipeline 不中断，其他命令**照常执行**，失败的那条会在对应位置返回错误，客户端按顺序取结果时能拿到该错误。这也是它「非原子」的体现——不像事务里某个命令失败有回滚/标记机制。

## 五、相关延伸知识点

- **Redis 事务**：MULTI / EXEC / DISCARD / WATCH 乐观锁。
- **Lua 脚本**：原子性 + 流程控制的批量操作。
- **client-output-buffer-limit**：控制客户端输出缓冲区，Pipeline 一次性回复量过大会触及它。
- **RESP 协议**：Redis 客户端/服务端的通信协议，`redis-cli --pipe` 批量灌数据就是用 RESP 格式。
