# 050. 说说 Redisson 分布式锁的原理？

## 一、回答逻辑（答题思路）

先一句话点出 Redisson 相比手写 `SET NX PX` 解决了什么（**可重入 + 自动续期 + 失败重试**）→ 讲它的核心数据结构（Hash：key=锁名、field=线程标识、value=重入次数）→ 讲加锁/解锁都用 Lua 脚本原子执行（给脚本）→ 讲可重入如何用计数实现 → 带一句 watchdog（引出 053）→ 收尾一句话总结。

## 二、标准回答

Redisson 是 Java 的 Redis 客户端，它把 Redis 分布式锁封装成 **`RLock`**，核心解决了手写 `SET NX PX` 的三个痛点：**可重入、自动续期（watchdog）、加锁失败自动重试**。

**1）数据结构：用 Hash 存锁**

Redisson 的锁在 Redis 里是一个 **Hash**：

- `key`：锁名（如 `myLock`）；
- `field`：**持有锁的线程标识**（`UUID:threadId`，如 `a3f2...:42`），用来区分"是谁的锁"；
- `value`：**重入次数**（计数）。

这就是它**可重入**的关键：同一个线程重复加锁，只把 value 计数 +1，不会覆盖别人的锁。

**2）加锁：Lua 脚本原子执行**

```lua
-- KEYS[1]=锁名  ARGV[1]=leaseTime(毫秒)  ARGV[2]=UUID:threadId
if (redis.call('exists', KEYS[1]) == 0) then
    redis.call('hset', KEYS[1], ARGV[2], 1);          -- 锁不存在：直接加锁，重入=1
    redis.call('pexpire', KEYS[1], ARGV[1]);          -- 设过期时间
    return nil;
end;
if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then
    redis.call('hincrby', KEYS[1], ARGV[2], 1);       -- 锁是自己的：重入次数 +1
    redis.call('pexpire', KEYS[1], ARGV[1]);          -- 续期
    return nil;
end;
return redis.call('pttl', KEYS[1]);                   -- 别人的锁：返回剩余 TTL（失败）
```

三种情况：锁不存在 → 加锁成功；锁是自己 → 重入 +1；锁是别人 → 返回剩余 TTL，客户端据此判断要不要等待重试。

**3）解锁：Lua 脚本原子执行 + 计数递减**

```lua
-- KEYS[1]=锁名  KEYS[2]=解锁通知channel  ARGV[1]=解锁消息  ARGV[2]=leaseTime  ARGV[3]=UUID:threadId
if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then
    return nil;                                       -- 锁不是自己的，不能删
end;
local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1);   -- 重入次数 -1
if (counter > 0) then
    redis.call('pexpire', KEYS[1], ARGV[2]);          -- 还没完全释放：续期
    return 0;
else
    redis.call('del', KEYS[1]);                       -- 计数归零：真正删锁
    redis.call('publish', KEYS[2], ARGV[1]);          -- 发消息通知等待的线程
    return 1;
end;
```

**4）自动续期 + 失败重试**

- `lock()` 不指定过期时间时，默认有效期 **30 秒**，并启动**看门狗**每 10 秒续期（详见 053）。
- 加锁失败时，Redisson 会**订阅该锁的 channel**，等别的线程释放锁后收到通知，再**自旋重试**（可配置等待超时 `tryLock(waitTime, leaseTime, unit)`）。

> 一句话总结：**Redisson 用「Hash + Lua 脚本」实现可重入的分布式锁，靠 value 计数支持重入，靠 watchdog 自动续期，靠 pub/sub 通知重试**。

## 三、扩展知识

### 1）Redisson 锁的数据结构与加锁流程

<<<<<<< HEAD
![Redisson 分布式锁原理](Redis面试题.assets/050-redisson-lock.svg)
=======
![Redisson 分布式锁原理](assets/050-redisson-lock.svg)
>>>>>>> b0fdc064716afa4b035d02c7c9c644ea941da5a7

### 2）为什么用 Hash 而不是简单的 String？

手写方案用 `SET key value NX PX`，value 只存一个唯一标识，**无法记录重入次数**。Redisson 用 Hash 的 `field` 存线程标识、`value` 存重入次数，天然支持：

- **同一线程可重入**：重复 `lock()` 时 `hincrby +1`；
- **不同线程互斥**：`field` 不同即视为不同持有者，加锁失败；
- **精确释放**：`unlock` 时先校验 `field` 是否是自己，避免误删别人的锁。

### 3）Java 端使用示例

```java
RLock lock = redisson.getLock("myLock");
lock.lock();                    // 不指定 leaseTime：默认 30s + watchdog 续期
try {
    // 业务逻辑（可能执行较久）
} finally {
    lock.unlock();              // 释放，watchdog 停止
}
```

带超时的重试版本：

```java
// 最多等 10 秒拿锁，拿到后 30 秒过期（指定 leaseTime 时不触发 watchdog）
boolean ok = lock.tryLock(10, 30, TimeUnit.SECONDS);
```

### 4）Redisson 锁的类型

- **可重入锁 `RLock`**：默认，Hash + 计数。
- **公平锁 `RFairLock`**：内部用队列维护等待顺序，先到先得。
- **读写锁 `RReadWriteLock`**：读读共享、读写互斥。
- **联锁 `RMultiLock` / 红锁 `RedLock`**：多实例加锁，对应 RedLock 算法（见 024）。

### 5）Go 里没有 Redisson，怎么做等价实现

Go 常用 `go-redis` 手写（`SetNX` + Lua 释放 + 自己起 goroutine 续期），或引入 `redsync` 库。核心思路一致：**Hash 存锁（或 String + value）+ Lua 原子操作 + 定时续期**。

## 四、面试官追问

### 追问 1：Redisson 锁是怎么实现可重入的？

用 Hash 的 `value` 存**重入次数**。同一线程（相同 `field`）再次 `lock()` 时，Lua 脚本执行 `hincrby +1`；每次 `unlock()` 执行 `hincrby -1`，只有计数减到 0 才真正 `del` 锁。这样同一线程可以多次加锁，只要解锁次数配对即可。

### 追问 2：加锁和解锁为什么要用 Lua 脚本？

因为加锁（判断 + hset/hincrby + pexpire）和解锁（校验 field + 递减 + 可能 del + publish）都是**多步操作**，必须**原子**执行，否则中间会被别的请求插入，出现"误删别人的锁""重入计数错乱"等问题。Lua 脚本在 Redis 里是单命令原子执行的。

### 追问 3：Redisson 加锁失败会一直重试吗？

不会无脑一直试。`lock()` 默认**阻塞等待直到拿到锁**（内部靠 pub/sub 订阅通知 + 自旋）；`tryLock(waitTime, leaseTime, unit)` 则**最多等待 waitTime**，超时返回 `false`。可以通过配置控制重试间隔，避免空转打爆 Redis。

### 追问 4：Redisson 的锁如果 Redis 宕机了会怎样？

如果锁所在的 Redis 实例宕机且没有持久化/副本，锁就丢了，其他客户端可能同时拿到锁，出现并发。这是**单实例分布式锁的固有局限**，Redisson 提供 `RedLock`（多实例加锁）来缓解，但仍不能 100% 保证（见 024-RedLock）。

## 五、相关延伸知识点

- **Redis 分布式锁基础**：`SET NX PX` + Lua 释放的最小实现，见 `022-分布式锁`。
- **锁过期与续期**：业务没跑完锁过期怎么办，见 `023-分布式锁过期`。
- **RedLock 算法**：多实例锁的可靠性方案，见 `024-RedLock`。
- **分布式锁问题汇总**：误删、过期、脑裂、不可重入等，见 `025-分布式锁问题`。
- **Redisson 看门狗**：自动续期的内部实现，见 `053-Redisson看门狗`。
