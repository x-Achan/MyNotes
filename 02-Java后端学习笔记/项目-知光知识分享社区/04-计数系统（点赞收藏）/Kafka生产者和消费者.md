## 一、Kafka配置

### 1. yaml参数配置

```yaml
spring:
  kafka:
    # Kafka 集群入口地址，多个 broker 用逗号分隔，例如 localhost:9092,localhost:9093
    bootstrap-servers: localhost:9092

    producer:
      # key 序列化器：key 类型是 String（这里 key = "eid:uid"），按字符串转字节发送
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      # value 序列化器：value 是 JSON 字符串（CounterEvent 序列化结果），同样按字符串发送
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      # 所有同步副本（ISR）都写入成功才返回确认；配合副本数保证 broker 确认过的消息不丢
      acks: all
      # 可重试异常（网络抖动、leader 切换等）最多重试 3 次
      retries: 3
      properties:
        # 开启幂等生产者：重试不会产生重复消息（broker 按 producer id + 序列号去重）
        # 注意：开启后要求 acks=all，且 retries 实际不能为 0/1，与上面 acks: all 匹配
        enable.idempotence: true
        # 发送前最多等 5ms 攒批，提高吞吐；当前项目每条 .get(5s)，攒批收益有限
        linger.ms: 5
        # 单个批次最大 16KB，攒满就发，避免单批过大
        batch.size: 16384

    consumer:
      # 消费组名：同一 groupId 下的消费者共同分担分区，一个分区同一时刻只给组内一个消费者
      group-id: counter-persist
      # 消费组没有已提交 offset 时，从最早的消息开始消费，避免漏掉启动前已写入的事件
      auto-offset-reset: earliest
      # 关闭 Kafka 自动提交 offset；改由业务处理完手动 ack，失败不提交让消息重投
      enable-auto-commit: false
      # 一次 poll 最多拉 500 条记录，决定 onMessages(List<String>) 单批上限
      max-poll-records: 500
      # key 反序列化器：把 broker 中的字节还原成 String key（当前业务其实不读 key）
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      # value 反序列化器：把事件 JSON 字符串还原成 String，再在 Consumer 里用 ObjectMapper 解析
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer

    listener:
      # 批量监听模式：一次 poll 的整批消息作为 List<String> 传进 onMessages，而不是逐条回调
      type: batch
      # 手动提交位点模式：与上面 enable-auto-commit: false 配合，SQL 成功后才调用 ack.acknowledge()
      ack-mode: manual

```

### 2. 分区配置 KafkaConfig
显式建 topic：分区键 key 是 eid:uid，==🟠key 的唯一作用就是决定分区（partition = hash(key) % 分区数）==
- eid 做 key，一个帖子的所有事件绑定一个分区 → 热帖热点分区
- eid:uid 做 key，一个用户×一个帖子的操作绑定一个分区 → 热帖不同用户分散到多个分区并行

```java
@Configuration  
public class CounterKafkaConfig {  
    @Bean  
    public NewTopic counterEventsTopic(@Value("counter-events") String topic) {  
        return TopicBuilder.name(topic).partitions(6).replicas(1).build();  
    }  
}
```
replicas 副本因子，如果写成 replicas(3)：
- 每个分区会有 3 份副本；
- 1 个 leader 加 2 个 follower；
- 这 3 份副本必须放在不同的 broker 上；
- leader 挂了可以从 follower 里选新 leader

本地/开发环境只有一个 Kafka broker，所以这里replicas(1)，因为副本数不能超过 broker 数量，生产环境通常broker >= 3，replicas = 3

---
## 二、事件对象 CounterEvent
```java
/**  
 * 计数增量事件：从同步写路径发往 Kafka，由消费端批量落库。  
 *  
 * @param eventId 事件唯一 ID（排障用；消费端幂等靠唯一键，不依赖它）  
 * @param etype   实体类型，如 knowpost  
 * @param eid     实体 ID  
 * @param metric  指标名，如 like / fav（即 like_record.type）  
 * @param uid     触发用户  
 * @param delta   增量：+1 点赞 / -1 取消  
 * @param ts      事件产生时间（毫秒）  
 */
public record CounterEvent(  
        String eventId,  
        String etype,  
        String eid,  
        String metric,  
        long uid,  
        int delta,  
        long ts  
) {
```

----
## 三、生产者 producer

 Kafka 生产者模板：key 和 value 都是字符串；调用它的 send(topic, key, payload) 把点赞事件异步提交给 Kafka，返回 Future，底层复用共享的 KafkaProducer、缓冲区和 Sender 线程

```java
private final KafkaTemplate<String, String> kafkaTemplate;
```
publish中 发布事件，将消息对象 CounterEvent 传入，首先序列化为 payload，如果序列化失败，抛 IllegalStateException 给上层，上层收到任何异常都会回滚

```java
try {  
    payload = objectMapper.writeValueAsString(event);  
} catch (Exception e) {  
    throw new IllegalStateException("计数事件序列化失败: " + event.eventId(), e);  
}
```
调用 kafkaTemplate.send，传入：topic、Key、payload，消息送进本地的producer缓冲区（还没有发送），等到缓冲区满了或者等待时间到了，才会真的发送给broker，broker 返回 future，future.get(5, TimeUnit.SECONDS)等待五秒阻塞，有以下返回情况：
- ==🟠正常返回 SendResult==：消息已经按 Producer 配置（目标 acks=all）被 broker 确认写入分区日志，此时只代表 Producer → Broker 成功，不代表消费端已经处理、也不代表 like_record 已写入
- ==🟠超时抛 TimeoutException==：5 秒内还没完成，当前代码 log.warn 后吞掉，按成功继续，.get(5s) 超时，只说明当前线程不等了，==🟠消息可能还在 Producer 缓冲/重试队列里，之后仍可能成功到达 broker，最坏情况消息最终还是丢了 → 计数比 like_record 多 1 → 计数键 TTL 到期后从 like_record 重建时自动校正==，所以代码只打一条 warn 日志，不抛异常，publish() 正常返回
- ==🟠线程中断抛 InterruptedException==：等待期间线程被中断，例如应用关闭、线程池关闭，本代码恢复中断标记，抛 IllegalStateException， 按失败回滚，==🟠但消息可能之后送达 → like_record 有记录、位图被回滚、计数没加，反而少算==
- ==🟠抛 ExecutionException==：Future 以异常结束，Future 在 5 秒内被标记为失败，例如broker 不可用、消息过大、网络异常，Producer 判定这条消息发送失败，本代码抛 IllegalStateException
- ==🟠其他同步异常==：统一包装成 IllegalStateException。问题在于没有区分“超时结果未知”和“明确失败”，上层 toggle() 统一回滚位图
```java
try {  
    kafkaTemplate.send(topic, event.eid() + ":" + event.uid(), payload)  
            .get(5, TimeUnit.SECONDS);  
} catch (TimeoutException e) {    
    log.warn("[计数事件] 等待 broker 确认超时(5s)，按已发送处理 eventId={}", event.eventId());  
} catch (InterruptedException e) {  
    Thread.currentThread().interrupt();  
    throw new IllegalStateException("发送计数事件被中断: " + event.eventId(), e);  
} catch (Exception e) {   
    throw new IllegalStateException("发送计数事件失败: " + event.eventId(), e);  
}
```

----
## 四、消费者 consumer

>职责：把一批计数事件按最终状态合并，然后批量写/删 `like_record` 明细表

@KafkaListener这个注解表明：监听方法属于 counter-persist 这个消费组，@KafkaListener 默认 concurrency = 1，也就是每个应用实例、这个监听方法默认只创建一个消费者线程，想要并行，要配置 concurrency 或多实例，添加字段 concurrency = "3"
```java
@KafkaListener(topics = "counter-events", groupId = "counter-persist")
```

onMessages 单次收到的 messages 最多 500条，手动确认
```java
// 一批消息messages，确认工具ack
public void onMessages(List<String> messages, Acknowledgment ack)
```

首先反序列化，对于反序列化失败的消息直接跳过，根据delta对事件进行分类，点赞事件执行批量插入，取消点赞事件执行批量删除，最后手动 ack
```java
likeRecordMapper.batchInsertIgnore(inserts);
likeRecordMapper.batchDelete(deletes);
```

---
## 五、面试问题

##### Q1：如果事件没有发送成功都有哪些情况？如何处理？

>这个问题我会分三段看：发送前确定失败、发送结果不确定、消息进了 Kafka 之后消费端失败。
第一类是确定失败。比如序列化失败、消息过大、权限或配置错误，或者 broker 不可用、Producer 重试耗尽，最终 send 同步抛异常，或者 Future 以 ExecutionException 结束。这种事件可以确认没有成功交付，我们就把刚改的位图回滚，不更新计数，把业务异常抛给上层提示重试，同时日志里记录 eventId 和原因。
第二类是结果未知。最典型的是 future.get(5, TimeUnit.SECONDS) 超时，或者等待线程被中断。这里要强调，超时不等于发送失败，只是当前线程不等了，消息可能还在 Producer 的重试队列里，之后可能成功，也可能最终失败。所以不能简单当成失败直接回滚。我们当前的策略是：超时打 warn 日志，按成功继续更新计数；如果消息最后真丢了，Redis 计数会比 like_record 多 1，计数键 TTL 到期后从 like_record 重建会自动修正，同时有对账任务兜底。中断分支目前是恢复中断标记后抛异常、上层回滚位图，严格讲中断和超时一样属于结果未知，这里有误回滚的风险；更稳妥的做法是记录 eventId、异步确认结果，或者用本地消息表 Outbox，不立刻回滚。
第三类是消息已经进 Kafka，但消费端没落库。这部分我们用至少一次消费 + 业务幂等：消费端写 like_record 成功之后才手动 ack，失败就不提交 offset，让 Kafka 重投；写入用唯一键加 INSERT IGNORE，删除本身幂等，所以重复消费不会产生脏数据。消费延迟靠 lag 监控和对账任务兜底。
在可靠性配置上，Producer 侧用 acks=all 和幂等 Producer，生产环境 topic 副本数 3、min.insync.replicas=2；本地单机用 replicas=1 是开发环境折中，这点风险我们清楚。
总结一下，当前项目没有上 Outbox，是为了避免过度设计，选择了 同步等待 broker 确认 + 超时乐观处理 + 计数 TTL 重建 + 对账和消费端幂等 这套轻量方案；如果要求更严格的零丢失，我会演进到 Outbox，配合 eventId 消费幂等。



