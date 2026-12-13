# 053. Redisson 看门狗 (watch dog) 机制了解吗？

## 一、回答逻辑（答题思路）

先一句话说 watch dog 是干什么的（**业务没跑完就自动给锁续期，防止锁提前过期**）→ 讲触发条件（`lock()` 不传 leaseTime）→ 讲默认参数（30s 有效期、每 10s 续一次）→ 深入内部实现（`ExpirationEntry` + `renewExpirationAsync` + 定时任务 + Lua 续期脚本）→ 讲停止条件（unlock / 进程挂）→ 收尾点出"指定 leaseTime 就不续期"这个易考点。

## 二、标准回答

Redisson 的看门狗（watchdog）是**客户端侧的自动续期机制**：加锁时不指定过期时间，Redisson 就起一个后台定时任务，**只要业务还在执行、锁还在自己手里，就周期性把锁的过期时间重置**，避免"业务没跑完锁先过期"。

**触发条件：**

- 调用 `lock()` **不传 leaseTime**（内部视为 -1）时，走默认有效期 **30 秒**（`internalLockLeaseTime = 30000ms`），并启动看门狗。
- 调用 `lock(leaseTime, unit)` **显式指定过期时间**时，Redisson 认为用户自己管过期，**不启动看门狗**，到期就过期。

**续期节奏：**

- 每隔 **`internalLockLeaseTime / 3` = 10 秒**执行一次续期，把锁重新续到 30 秒。
- 续期用 **Lua 脚本原子执行**，先判断锁的 `field` 是不是自己，是自己才 `pexpire`：

```lua
-- KEYS[1]=锁名  ARGV[1]=leaseTime(30000)  ARGV[2]=UUID:threadId
if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then
    redis.call('pexpire', KEYS[1], ARGV[1]);
    return 1;   -- 续期成功，继续下一轮
end;
return 0;       -- 锁已不在（被释放/被删），停止续期
```

**内部实现（重点，体现深度）：**

1. 加锁成功后，Redisson 维护一个 **`EXPIRATION_RENEWAL_MAP`**，把锁名映射到一个 **`ExpirationEntry`**。
2. `ExpirationEntry` 里记录：**持锁的线程 ID 列表**（`getThreadIds()`，用于同进程多线程重入）和**续期定时任务句柄**（`Timeout`）。
3. 通过 `renewExpirationAsync()` 启动一个**定时任务**（底层用 Netty 的 `HashedWheelTimer` 时间轮），每 10 秒执行上面的 Lua 脚本：
   - 返回 1（续期成功）→ 继续调度下一轮；
   - 返回 0（锁没了）→ 停止续期。
4. **停止条件**：业务 `unlock()` 时，`ExpirationEntry` 里的线程 ID 减一，**最后一个线程解锁时才 `cancel` 定时任务**并移除 `ExpirationEntry`；若进程整个挂掉，定时任务自然停止，锁会在 30 秒后自动过期。

> 一句话总结：**watchdog = 客户端定时任务，每 10 秒用 Lua 判断"锁还是不是我的"，是则续到 30 秒，直到 unlock 或进程退出才停**。

## 三、扩展知识

### 1）看门狗内部机制

<<<<<<< HEAD
![Redisson 看门狗内部机制](Redis面试题.assets/053-watchdog-mechanism.svg)
=======
![Redisson 看门狗内部机制](assets/053-watchdog-mechanism.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）为什么是"1/3 有效期"这个节奏

看门狗间隔取 `internalLockLeaseTime / 3 = 10s`，是**资源开销和安全的平衡**：

- 太频繁（每秒续）：Redis 要处理大量续期请求，浪费资源；
- 太稀疏（25 秒才续）：可能在续期前锁就过期，被别人抢走；
- 1/3（30s → 10s）保证**过期前有 2 次以上续期机会**，即使某次续期失败/延迟也有缓冲。

### 3）ExpirationEntry 与线程计数（细节）

同一个 JVM 进程里，多个线程可能**重入同一把锁**（同一个 key）。Redisson 用 `ExpirationEntry` 维护持锁的线程集合：

- 第一个线程 `lock()` 成功 → 创建 `ExpirationEntry`、启动看门狗；
- 后续线程重入同一把锁 → 只把线程 ID 加进 `getThreadIds()`，**不再重复启动看门狗**（一个 key 只有一个定时任务）；
- `unlock()` 时线程 ID 逐个移除，**最后一个线程解锁才取消定时任务**。

这避免了"多个线程重入 → 起多个续期任务"的浪费，也保证锁被彻底释放前一直有人续期。

### 4）看门狗是客户端还是服务端实现

**客户端实现**。Redis 服务端只有 `SET`/`PEXPIRE`/Lua 这些原语，它不知道"业务执行完没有"。看门狗是 Redisson 客户端在本地 JVM 里用 **Netty 时间轮（HashedWheelTimer）** 起的定时任务，主动调 Redis 续期。

### 5）为什么续期必须用 Lua 脚本

续期要"先判断锁还是不是自己，再 `pexpire`"两步。如果分开执行，可能出现：锁已过期被别人拿走，自己却给它续了期，把别人的锁有效期无限拉长。Lua 脚本把"`hexists` 判断 + `pexpire`"打包原子执行，只续自己的锁。

### 6）看门狗也救不了的情况（GC 停顿）

如果客户端进程发生 **GC 长时间停顿（stop-the-world）**，看门狗线程也无法调度，锁照样会过期——这是分布式锁的经典难题（锁与租约的固有矛盾），RedLock、Fencing Token 也只能缓解、无法根治。生产上要配合 GC 调优、把 leaseTime 设合理。

## 四、面试官追问

### 追问 1：`lock()` 和 `lock(leaseTime, unit)` 有什么区别？

`lock()` 不传时间 → 默认 30 秒有效期 + **启动看门狗自动续期**；`lock(leaseTime, unit)` 显式指定过期时间 → **不启动看门狗**，到期直接过期，业务超时锁就丢。这是面试最高频的考点。

### 追问 2：看门狗多久续一次期？为什么？

每 **10 秒**续一次（`internalLockLeaseTime / 3`）。这是"资源开销"和"安全余量"的平衡：太频繁浪费 Redis 请求，太稀疏可能在续期前锁就过期，1/3 节奏能保证过期前有多次续期机会。

### 追问 3：业务结束后忘记 unlock，锁会怎样？

如果进程还活着，看门狗会**一直续期，锁永远不释放**（锁泄漏），其他客户端拿不到锁。所以 `unlock()` 必须放 `finally`。如果进程整个挂掉，看门狗停了，锁会在 30 秒后自动过期。

### 追问 4：同一进程多个线程重入同一把锁，会启动多个看门狗吗？

不会。Redisson 用 `ExpirationEntry` 记录持锁线程集合，**只有第一个加锁的线程启动一个看门狗**；后续重入只加线程 ID。解锁时线程 ID 逐个移除，**最后一个线程解锁才取消定时任务**，保证锁释放前一直有人续期。

## 五、相关延伸知识点

- **Redisson 分布式锁原理**：Hash 存锁 + 可重入 + Lua，见 `050-Redisson分布式锁`。
- **锁过期问题**：业务没跑完锁过期怎么办（watchdog 的应用场景），见 `023-分布式锁过期`。
- **Redis 分布式锁基础**：`SET NX PX` 最小实现，见 `022-分布式锁`。
- **RedLock 算法**：多实例锁的可靠性，见 `024-RedLock`。
- **Netty HashedWheelTimer**：看门狗底层的时间轮调度器，了解它有助于理解"单线程低开销定时任务"。
