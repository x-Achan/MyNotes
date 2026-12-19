## 一、位图的价值

>场景：Feed 展示已赞状态靠位图批量读，点赞判重靠位图 Lua 原子读写；两条热路径都不查 MySQL，但真正的事实落库和最终防重复仍然由 like_record 唯一键保证

### 1.不加位图：数据库同时承担“判重 + 存关系 + 读状态”

- 写路径：用户点赞直接访问 MySQL like_record **判断**是否已赞，或依赖唯一索引执行 INSERT IGNORE；**插入**成功才对点赞数 +1，唯一键冲突说明重复点赞，直接返回；
- 读路径：Feed要展示当前用户对每页帖子的已赞状态，只能查 like_record，即使优化成批量查，也仍然每次 Feed 都访问这张大表
- 问题：热帖高并发点赞时，大量请求在唯一索引上竞争，产生行锁/间隙锁等待，数据库同时承担判重和 Feed 状态查询，热路径压力大；

### 2.加了位图：Redis 承担高频判重和状态查询，MySQL 退到事实层

- 读路径：Feed获取一页帖子 ID，getActionPostIds() 用 pipeline 批量 GETBIT 位图，直接得到当前用户对这页帖子的已赞集合，不查 like_record；
- 写路径：用户点赞 TOGGLE_BIT Lua 在 Redis 内原子完成，GETBIT 判断当前状态，状态没变化，返回重复操作，不生成事件，状态需要改变，SETBIT 并返回成功，发送点赞事件到 Kafka，同步等待 broker 确认，失败则回滚位图，Kafka 消费端把一批事件合并后，批量写入或删除 like_record，靠唯一键保证最终幂等。
- 优点：MySQL不在点赞判重路径上，不在 Feed 已赞状态查询路径上，主要作为事实账本，供 Kafka 异步落库、计数重建、对账修复使用
- 代价：多一个 Redis 依赖和内存占用，位图、计数、like_record 之间存在短暂不一致，需要 Kafka 消费、对账和失败补偿，Redis 整体数据丢失后，位图需要从 like_record 重建，未恢复前不能把“位图缺失”当成“未点赞”，Redis 故障会影响点赞写路径，需要持久化、监控和降级预案。

---
## 二、分片位图实现

位图本质上是 like_record 的派生缓存

>把"谁对谁做了什么"的事实按用户 ID 分片存位图

Redis 中位图 Bitmap 的每一位，记录用户是否点赞这篇帖子，比如，id为10000的用户点赞，则将bit[10000] = 1

问题：用户id的大小决定了存储空间，用户id越来越大，且帖子点赞数少，但是存储的id号很大，导致存储稀疏，浪费空间
方法：对key分片，分片大小决定了每个key的存储空间，本项目每个分片32768 bit = 4KB
```java
// bitmap:entityType:entityId:metric:chunk
bitmap:knowpost:12345:like:3
```
用户id首先计算所在分片号，得到 key
```java
userId / CHUNK_SIZE
```
再计算片内偏移量
```java
userId % CHUNK_SIZE
```
得到自己的bit位，再进行修改

---

## 三、位图加上TTL和Ready标记

##### 1.为什么位图要设置TTL？
- 没有 TTL：bitmap chunk 键会永久保留，只能一直占用 Redis 内存
- ==🟠丢失后没有恢复机制：如果 Redis 重启、发生内存淘汰，isLiked 会返回 false，用户明明点过赞，页面却显示未点赞，用户再点一次时，TOGGLE_BIT 会看到 bit 从 0 变成 1，于是返回 changed=1，发出一条 +1 事件，计数因此增加；但 like_record 的唯一键用 INSERT IGNORE 会忽略重复行，导致计数偏高，并且无法自动恢复==
所以，位图本质上是 like_record 的派生缓存，所以正确的处理方式是：像普通缓存一样设置 TTL；一旦缺失，就从事实表 like_record 重建

设置TTL导致问题：**位图TTL过期**或者**位图没有已经加赞但是点赞为0**时，获取位图的结果都是0，需要用Ready标记做区分

##### 2.核心设计是两个东西：
- chunk 键 TTL：每个位图分片 bitmap:knowpost:{postId}:{type}:{chunk} 都设 30 天过期
- ==🟠ready 标记：每个 (帖子, 指标) 一个 bm:ready:knowpost:{postId}:{type} 键，用来区分“从没加载过”和“加载过但没人点赞（所有位都是 0）”。TTL要比位图大，没有这个标记，空位图和过期位图无法区分，每次访问都得查 DB==

##### 3.位图并发重建
>读位图和写位图时，缺失时，都会触发重建
- 读路径 **isLiked**：当判断某篇帖子的点赞状态时，Ready存在，位图chunk不在，说明直接返回 false 未点赞，当Ready不存在时，说明位图过期或帖子还没有人赞，就要进行重建 ensureBitmapReady
- 写路径 **toggle**：当用户对某篇帖子点赞时，首先判断Ready是否存在，如果存在，代表位图已经加载，可以写，如果 Ready不存在，代表位图已经过期，需要重建 ensureBitmapReady，重建完成后再写
 
synchronized + rebuildLockOf(readyKey)单飞锁重建，位图重建 ensureBitmapReady 核心逻辑：redis.executePipelined(...)把多条 Redis 命令一次网络发送、批量执行、批量取回结果，==🟠写位图->设置TTL->设置Ready键==

```java
redis.executePipelined(new org.springframework.data.redis.core.SessionCallback<>() {  
    @Override  
    @SuppressWarnings({"rawtypes", "unchecked"})  
	public Object execute(...) {  
        Set<String> touchedChunks = new HashSet<>();  
        for (Long uid : userIds) {  
            String key = CounterKeys.bitmap(...);  
            ops.opsForValue().setBit(key, BitmapShard.bitOf(uid), true);  
            touchedChunks.add(key);  
        }  
        for (String key : touchedChunks) {  
            ops.expire(key, ttl, TimeUnit.MILLISECONDS);  
        }  
        return null;  
    }  
});
```

设置Ready标记，因为chunk的 TTL 加了随机抖动，所有TTL 比 最短的chunk 短 1 分钟，保证 marker 存在时 chunk 一定还没过期

```java 
long readyTtl = Math.max(bitmapTtlSeconds * 1000L - 60_000L, 1_000L);  
redis.opsForValue().set(readyKey, "1", Duration.ofMillis(readyTtl));
```

## 三、批量读位图 getActionPostIds

Feed流中，要判断当前用户是否对Feed流的20个帖子点赞？不能逐个判断 isLiked，批量场景只需要知道“当前这个用户在这批帖子里点了哪些”，不需要重建整个帖子所有用户的位图

通过 redis.executePipelined ，==🟠pipeline查每个帖子两条命令 → ready 标记 + 位图位，将Ready不存在的帖子直接读数据库，一条 SQL 查当前用户在这批帖子里的点赞兜底==
```java
result.addAll(likeRecordMapper.findPostIdsByUserAndType(userId, notReady, type.value()));
```

