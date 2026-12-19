##### 事务内绝不做外部 IO
在 `@Transactional` 方法里写的任何非数据库操作（调 Redis、同步等 Kafka、调外部 HTTP / 大模型），都是在“占着宝贵的数据库连接干等外部网络 IO