
（1）**TOGGLE_BIT**：写位图，查位图和目标值是否相同，不同则写，相同则返回
```lua
local cur = redis.call('GETBIT', KEYS[1], ARGV[1])  
local want = tonumber(ARGV[2])  
if cur == want then  
    return 0
end  
redis.call('SETBIT', KEYS[1], ARGV[1], want)  
redis.call('PEXPIRE', KEYS[1], ARGV[3])  
return 1
```

>为什么把 PEXPIRE 放在 Lua 里：SETBIT 和 PEXPIRE 必须原子完成；如果拆到 Java 里，进程在这两步之间挂掉就会留下永久键

---

（2）**INCR_IF_EXISTS**（写路径）：Redis中的点赞计数键，如果不存在，就返回 -1，如果存在且发生计数飘逸（为负数），则重置为0，==🟠正常存在且大于0时，直接返回计数值==
```lua
if redis.call('EXISTS', KEYS[1]) == 0 then  
    return -1
end  
local v = redis.call('INCRBY', KEYS[1], ARGV[1])  
if v < 0 then  
    redis.call('SET', KEYS[1], '0')    
    return 0
end  
return v
```

---

（3）**INIT_AND_INCR**：当INCR_IF_EXISTS查到计数键不存在时，==🟠重建Redis计数键（真值初始化），并且叠加本次增量，并且设置抖动TTL==，如果真值是0，且本次是取消点赞操作，v就是负数，不能让这种情况存在，则置0（任何让点赞计数为负的情况）
```lua
if redis.call('EXISTS', KEYS[1]) == 0 then  
    redis.call('SET', KEYS[1], ARGV[1])    
    redis.call('PEXPIRE', KEYS[1], ARGV[3])
end  
local v = redis.call('INCRBY', KEYS[1], ARGV[2])  
if v < 0 then  
    redis.call('SET', KEYS[1], '0')    
    return 0
end  
return v
```

计数写路径用 INCRBY 而不是 GET 后算好再 SET。因为 SET 传的是绝对快照，GET 和 SET 之间不原子，两个并发请求会双双读到旧值、后写的覆盖先写的；INCRBY 传的是相对增量，由 Redis 单线程在执行时基于当前值原子叠加，不依赖调用方知道当前值——这样无论并发多少、真值延迟多少，已经发生的增量都不会丢。SET 只用在初始化、且必须在同一个 Lua 里被 EXISTS 守护

---

（4）**CORRECT_COUNTER**：在 Redis 里原子地把计数向 like_record 真值校准，==🟠同时用容差保护异步落库中的在途事件，避免误把正常在途计数当成漂移修掉==，这个脚本的取舍是靠 tolerance 容忍在途异步事件；如果容差设置不合理，或者短时间出现超过容差的突发点赞，仍然可能误修，所以容差要结合消费延迟和并发量配置，同时返回码 -1、0、-2 和修正的 delta 要打点监控

```lua
local v = redis.call('GET', KEYS[1])  
if not v then  
    return -1
end  
local cur = tonumber(v)  
local truth = tonumber(ARGV[1])  
local tol = tonumber(ARGV[2])  
local diff = cur - truth  
if diff == 0 then  
    return 0
end  
if diff > 0 and diff <= tol then  
    return -2
end  
local delta = truth - cur  
redis.call('INCRBY', KEYS[1], delta)  
return delta
```