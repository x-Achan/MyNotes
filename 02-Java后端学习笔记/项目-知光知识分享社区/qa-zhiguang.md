# 知光知识社区 · 面试问答速查（按项目真实实现整理）

> 说明：本文所有答案均对照仓库真实代码（`counter` / `feed` / `relation` / `auth` / `knowpost` 各包、`db/schema.sql`、`src/main/resources/application.yaml`）整理。
> 标注 **⚠️ 短板** 的地方是当前实现确实没做到或做得不完整的，面试被追问时要主动承认并给出改进方案，比硬撑更容易得分。
> 标注 **📌 延伸** 的地方是代码里没有、但面试官很可能问的，按"如果我来做会怎么设计"回答。

---

## 一、登录注册

### Q1. 解释下什么是双令牌模式？

答：

双令牌就是把"身份凭证"拆成两个短期/长期配合的 JWT：

| | Access Token | Refresh Token |
| --- | --- | --- |
| 用途 | 每次业务请求带在 `Authorization: Bearer` 上 | 只用于换取新的 Access Token |
| 存放 | 前端内存/请求头，不落库 | 落 Redis 白名单（服务端可撤销） |
| 有效期 | 短（15 分钟） | 长（7 天） |

为什么这么设计：JWT 是自包含的，服务端验签通过就放行、不查库，这是它无状态的优势；但代价是**签发后无法主动作废**。有效期设长了，token 被偷都会一直有效到过期。所以用"短 Access + 长 Refresh"折中：日常请求走 Access，享受无状态的高性能；Access 过期后用 Refresh 换新的。而 Refresh 走 Redis 白名单校验，就有了撤销能力——改密码、登出时删掉白名单 key，这个 Refresh 立刻失效，也就断掉了后续所有续签。

面试话术：**"双令牌是把'高频校验'和'可撤销'分开：Access 短命无状态扛流量，Refresh 长命有状态管安全。"**

### Q2. 访问令牌与刷新令牌的有效期分别是多少？为什么这么设置？

答：Access **15 分钟**，Refresh **7 天**
- Access 15 分钟：把"token 泄露后的攻击窗口"压到一刻钟以内，同时又不至于让用户频繁无感刷新（15 分钟内几十个请求都复用同一个 token，无状态的优势能吃满）。
- Refresh 7 天：对应"一周内打开过 App 就不用重新登录"的体验；再长会让被盗 token 的存活期过长，再短会伤害留存。

还有一个细节：刷新时我做了**轮换（rotation）**——旧的 Refresh 用过一次立刻从 Redis 删掉，发一对全新的。这样 Refresh 是"一次性凭证"，被重放时第二次必然失败。

⚠️ 短板：`refresh` 里 `jwtService.decode()` 会先验签，但 Redis TTL 是按"签发时剩余时间"算的，配的是固定 `refreshTokenTtl`（`AuthService.refresh` 里直接用了 properties 而不是 `Duration.between(now, expiresAt)`），和登录注册处写法不一致——这是个应该统一的点，被问"你代码里为什么两处不一样"要能答出"应该统一成按剩余有效期算"。

### Q3. 登录状态是无状态还是有状态？有什么区别？为何选择？

答：**主体无状态、局部有状态**。

- Access Token 链路完全无状态：服务端只验 RSA 签名 + `exp`，不查库不查 Redis。这是"无状态"——会话信息都在 token 里，任何一台实例都能独立校验，天然支持水平扩容，不需要 session 粘滞。
- Refresh Token 链路是有状态的：Redis 里存 `auth:rt:{userId}:{tokenId}` 白名单。因为"可撤销"本质上需要服务端记一笔，纯无状态做不到。
- 另外 Security 配置里显式 `SessionCreationPolicy.STATELESS`，不创建 HttpSession，CSRF 也关掉（token 放 Header 不放 Cookie，浏览器不会自动携带，天然免 CSRF）。

为什么选这个组合：社区平台读多写多，共享 session 需要引入 Redis session 或粘滞，成本和故障面都更大；而 JWT 无状态让任意实例可服务任意请求。同时完全无状态的方案又没法"踢人下线/改密后强退"，所以只在 Refresh 这一层保留状态，把有状态的范围缩到最小。

一句总结：**"用有状态换可撤销，但只在一个低频链路上付这个代价。"**

### Q4. 验证码是怎么做的？过期时间用什么做的？

答（`RedisVerificationCodeStore` + `VerificationService`）：

1. 发送：按场景（REGISTER / LOGIN / RESET_PASSWORD）+ 账号维度拼 key `auth:code:{scene}:{identifier}`，用 **Redis Hash** 存三个字段 `code` / `maxAttempts` / `attempts`，然后 `EXPIRE` 设置 TTL。
2. 过期：**完全交给 Redis 的 key TTL**，不自己存 `expireAt` 时间戳。好处是过期是 Redis 自己惰性/定期删的，不需要业务定时清理，也不会出现"业务时钟和存储时钟不一致导致判断错"的问题。
3. 有效期 **5 分钟**（`auth.verification.ttl`），最大尝试 **5 次**，发送间隔 **60 秒**，每日上限 **10 次**。
4. 校验逻辑：取 Hash → 没有则 `NOT_FOUND`/过期 → 达到 maxAttempts 返回 `TOO_MANY_ATTEMPTS` → 比对成功就 `DELETE` key（一次性，防重放）→ 失败则 `attempts+1` 写回，并在达到上限时把 TTL 延长到 30 分钟（惩罚性冷却）。
5. 防刷做在两处：发送间隔用 `auth:code:last:{scene}:{identifier}` 的 SET + 60s TTL（存在即拒绝）；每日上限用 `auth:code:count:{scene}:{identifier}:{yyyyMMdd}` 的 `INCR`，首次创建时设 1 天 TTL。

⚠️ 短板：校验时"读→比对→写回 attempts"不是原子的，并发下可能多试几次。要严谨的话应该把整段做成 Lua 脚本，或对验证码 key 加短锁。这个点面试官很容易抓，主动说出来更安全。

### Q5. 接口鉴权中，用户 userId 是怎么拿到的？

答：

- 过滤器链上配了 `.oauth2ResourceServer(oauth -> oauth.jwt(...))`，Spring Security 用公钥解 `Authorization: Bearer` 的 JWT 并验签、验 `exp`、验 `iss`，解析结果作为一个 `Jwt` principal 放进 `SecurityContext`。
- Controller 方法上写 `@AuthenticationPrincipal Jwt jwt` 直接注入这个 principal，再调 `jwtService.extractUserId(jwt)` 取 `uid` claim。
- `JwtService.extractUserId` 里兼容了 `Number` 和 `String` 两种 claim 类型（JSON 解析数字类型可能退化），取不到就抛异常，不会静默返回 0。
- 公开接口（`/knowposts/detail/{id}`）允许匿名，此时 `jwt == null`，代码里用 `(jwt == null) ? null : extractUserId(jwt)` 得到 `currentUserIdNullable`，用于判断"是不是作者本人/是否关注了作者"，不登录也能看公开内容。

关键点：**userId 永远来自 token 的 `uid` claim，绝不允许前端在 body/query 里传 userId**——传了也不采信，否则就是水平越权。项目里所有写接口（发帖、点赞、关注、presign）都是这么做的。

### Q6. 项目中是如何对接口鉴权的？公共接口与需 Token 的接口分别有哪些，怎么拦截？

答：**拦截机制**（`SecurityConfig.securityFilterChain`）：

- `.anyRequest().authenticated()` 是兜底——**默认全部需要登录**，白名单是显式声明的，这叫"默认拒绝"。这样新加接口忘了配也不会裸奔，只会 401。
- `.requestMatchers(...).permitAll()` 声明公开接口。
- 无状态 + 关 CSRF + 开 CORS（`/api/v1/auth/me` 这类需要身份，所以不在白名单）。

**公共接口（permitAll）**：

| 接口 | 理由 |
| --- | --- |
| `POST /api/v1/auth/send-code` | 发验证码，此时还没有身份 |
| `POST /api/v1/auth/register`、`/login` | 认证入口 |
| `POST /api/v1/auth/token/refresh` | Access 已过期，只能靠 Refresh 自证 |
| `POST /api/v1/auth/logout` | 🔴 待改 |
| `POST /api/v1/auth/password/reset` | 用验证码找回密码，此时无 token |
| `GET /api/v1/knowposts/feed` | 首页 Feed，游客可刷 |
| `GET /api/v1/knowposts/detail/*` | 详情页，公开内容允许游客看；非公开由 Service 层二次校验 |
| `GET /actuator/health`、`/actuator/info` | 健康检查给运维/K8s 探针 |

**需要 Token 的接口**：其余全部，例如 `PATCH /knowposts/{id}/patch`、`POST /knowposts/{id}/publish`、`POST /storage/presign`、`/counter/**` 的点赞收藏、`/relation/**` 的关注、`/auth/me`、`/profile/**`。

**两层鉴权**，这是这套设计里比较关键的一点：

1. **入口层（认证 Authentication）**：Security 过滤链判断"你是谁"——token 不合法直接 401，业务代码根本不会执行。
2. **服务层（授权 Authorization）**：判断"你能对这条数据做什么"。比如详情接口虽然公开，但 `getDetail` 里仍然要判断 `owner / publicPost / followerPost` 三种可见性；`updateMetadata` 的 SQL 里带 `AND creator_id = #{creatorId}`，`updated == 0` 就抛"草稿不存在或无权限"——用**受影响行数**做越权判断，比先查再判断更防并发。

一句话：**"入口层解决'登录没登录'，SQL 的 where 条件解决'能不能动这条数据'。"**

**发现的一个真实问题（面试可主动讲，很加分）**：`/auth/logout` 和 `/token/refresh` 在 Security 里是 `permitAll` 的，但请求体里带了 Refresh Token 原文，这是对的（Access 已过期也得能登出）；不过 `logout` 在白名单里意味着任何人都能拿别人的 Refresh 去调——虽然只会删掉对方白名单（等于替对方登出），不构成越权访问，但这属于"可用性问题"，正规做法是 logout 也要求带有效 Access，或者至少做限流。

---

## 二、发布流程

### Q7. 讲述一下项目里的发布流程，从用户点击"发布"到发布成功都发生了什么？

答：整条链路是**"三段式 + 事件驱动"**，不是一个大事务（`KnowpostController` → `KnowpostServiceImpl`）：

**① 建草稿：`POST /knowposts/draft`**
- 用雪花算法生成 `postId`（64 位，含时间戳，趋势递增），插一条 `status='draft'` 的记录，同时往 `outbox` 表写一条 `UPSERT` 事件。
- 为什么一开始就要 ID：正文和图片的 OSS objectKey 都是按 `posts/{postId}/...` 拼的，没有 ID 就无法直传。

**② 拿预签名 + 前端直传 OSS**
- 前端 `POST /storage/presign`，带上 `postId`、`scene`（`knowpost_content` / `knowpost_image`）、`contentType`、`ext`。
- 后端做三件事：校验 postId 确实属于当前用户（防越权上传到别人目录）；拼 objectKey（正文 `posts/{id}/content.md`，图片 `posts/{id}/images/{yyyyMMdd}/{8位随机}.png`）；调 OSS SDK 生成 **10 分钟有效**的 PUT 预签名 URL，连同必需的 `Content-Type` 头一起返回。
- 前端拿着这个 URL **直接把文件 PUT 到 OSS**，一个字都不经过我的服务器。

**③ 回传确认：`POST /knowposts/{id}/content/confirm`**
- 前端把 `objectKey`、`etag`、`size`、`sha256` 回传，后端 `updateContent` 写进 `know_posts`，同时把 `content_url` 用 `ossStorageService.publicUrl(objectKey)` 算出来存下。
- `etag/size/sha256` 是"客户端上报 + 服务端可校验"的完整性凭据，防止"传了一半就确认"（虽然当前没做服务端 HEAD 校验，见 Q11 短板）。
- 同时写 outbox `UPSERT` 事件，并**立即 `evictPost(postId)` 删掉旧缓存片段**——先删，让老卡片马上不可见，重建交给异步。

**④ 编辑元数据：`PATCH /knowposts/{id}/patch`** —— 标题、摘要、标签、图片列表、可见性、是否置顶，同样写 outbox + evict。

**⑤ 真正发布：`POST /knowposts/{id}/publish`**
- `UPDATE ... SET status='published', publish_time=NOW() WHERE id=? AND creator_id=?`，`updated==0` 就抛"草稿不存在或无权限"。
- 写 outbox `UPSERT`，evict 缓存片段。**到这里接口就返回 204 了。**

**⑥ 异步投影（发布之后几百毫秒内发生）**
- Outbox Relay / Canal 把 `outbox` 行投到 Kafka，消费者做三件事：
  1. 刷新 Redis 里的帖子分片缓存（`feed:post:{id}` 存标题/摘要/封面/作者信息/状态/可见性快照，TTL 2h+抖动）；
  2. 更新各个 Feed 索引 ZSet（作者索引 `feed:author:{id}`、粉丝收件箱 `feed:inbox:{uid}`，大 V 走拉模式）；
  3. bump 版本号（`authorVersion` / `followingVersion` / `bigVEpoch`），让页面缓存 key 自然失效。

关键设计：**写 MySQL 和发事件在同一个本地事务里**（`outbox` 表插入和 `know_posts` 更新同事务），保证"数据改了但事件没发"这种情况不会出现——这就是 Outbox 模式解决的问题（见 Q12）。

### Q8. 你简历上的"渐进式发布流程"是什么意思？

答：指发布不是一个"一次性大提交"，而是**被拆成几个可以各自成功、各自失败、失败可重试的步骤**，每一步做完系统就有一致状态：

| 步骤 | 状态 | 失败后果 | 重试成本 |
| --- | --- | --- | --- |
| 建草稿 | `draft` | 无副作用，重新点一次 | 极低 |
| 预签名 + 直传 | `draft`（有 objectKey） | 重新签名重传，不碰数据库 | 低（只重传这一个大文件） |
| confirm | `draft`（元数据完整） | 重新 confirm | 极低 |
| patch 元数据 | `draft` | 重新 PATCH | 极低 |
| publish | `published` | 重新点发布 | 低 |
| 异步投影 | 索引最终一致 | 消费者重放 / 对账重建 | 自动 |

为什么不一次性提交：正文可能有几 MB，如果走"前端上传到后端→后端转存 OSS→再写库"，那一次失败要重传整个文件，而且占满 Tomcat 线程；拆开以后，**大文件传输和业务事务彻底解耦**，任何一步失败都只重做那一步。

另一个"渐进"的含义是**可见性渐进**：先 `draft`（只有自己可见）→ `published + private`（自己可见）→ `published + followers`（粉丝可见）→ `published + public`（所有人可见）。改可见性走 `PATCH /visible`，只动一个字段、只 bump 版本号，不重建内容。

⚠️ 短板：目前**没有"审核中"状态的实际流转**（表里 `status` 注释预留了 `auditing`/`rejected`，但没有审核逻辑）。被问"内容合规怎么办"时，要答"一期没做审核，生产环境应该在 publish 时进入 `auditing`，异步送审通过后再置 `published`，且审核结果也要走 outbox 保证与索引一致"。

### Q9. 前端直传 OSS 和给后端传到 OSS 有什么差别？优势在哪？

答：

| 维度 | 前端直传 OSS（现状） | 后端转存 |
| --- | --- | --- |
| 带宽 | **不占应用服务器带宽**，文件从用户浏览器直接打到 OSS | 双倍流量：用户→后端→OSS |
| 应用线程 | 一次 HTTP 调用只做签名（毫秒级），不长时间占 Tomcat 线程 | 大文件上传会长时间占用 worker 线程/内存 |
| 扩展性 | 应用实例无状态，扩容与上传量无关 | 上传高峰期要按带宽扩容应用 |
| 安全 | 预签名 URL 限定 objectKey + 方法 + Content-Type + **10 分钟过期**，泄露也只能写那一个 key | 后端持有 AK/SK，任何 SSRF/日志泄露风险更高 |
| 成本 | OSS 直传，内网流量省掉 | 走公网/内网出流量，费用更高 |
| 缺点 | 前端要知道 OSS 细节；服务端拿不到字节流，**内容校验/病毒扫描要在 confirm 阶段补**；签名接口本身要防刷 | 服务端可以即时处理（压缩、水印、转码、审核） |

结论：**大文件、以静态资源为主、后端无强处理需求的场景，直传是更优解**。后端保留两个"控制点"就够：签名时管权限和路径，confirm 时管元数据和一致性。

### Q10. 预签名是什么？解释一下

答：预签名 URL（Presigned URL）是**把"用 AK/SK 签名"这件事从客户端搬到了服务端**。

原理：OSS/S3 的私有对象默认禁止匿名访问，请求必须带 `Authorization` 签名头。预签名就是服务端用自己持有的 AK/SK（只在服务端，绝不下发），对"我要做的这个操作"做一次 HMAC 签名，拼成一个带 `OSSAccessKeyId` / `Expires` / `Signature` 查询参数的 URL。这个 URL **自带授权，谁拿到谁在有效期内都能执行那一个操作**。

关键性质：

1. **作用域最小**：签名时把 HTTP 方法、objectKey、Content-Type 一起签进去，所以这个 URL 只能 `PUT` 到那一个路径，改路径签名就对不上。
2. **有保质期**：项目里给 **600 秒**（`expiresIn = 600`）。过期后 OSS 直接拒绝，逼迫前端"用之前才申请"。
3. **不泄露长期凭证**：前端拿到的是"一次性门票"，AK/SK 永远不出后端。即使这张票被截获，能造成的损失就是覆盖一个还没发布的内容文件，上限很低。
4. **无状态**：OSS 那边不需要建任何会话，纯靠签名验证——本质上是把"凭证"变成了"对某次操作的授权"。

代码在 `StorageController.presign` + `OssStorageService.generatePresignedPutUrl`，返回 `{objectKey, putUrl, headers, expiresIn}`，前端必须原样带上 `headers` 里的 `Content-Type`，否则签名不匹配。

### Q11. 为什么内容的正文也要存储到 OSS？存在数据库不行吗？

答：不是"不行"，是**代价不对**。正文是 Markdown/HTML，单篇几 KB 到几百 KB，几个具体原因：

1. **行宽和页大小**：InnoDB 默认页 16KB，一条记录超过页就溢出到 off-page，`TEXT/LONGTEXT` 还会产生额外 IO 和碎片。把大字段放进主表会让 `know_posts` 的**主表扫描和二级索引回表都变贵**——而 Feed 列表只需要标题/摘要/封面，根本不需要正文，正文放进去等于每次都拖着一个大尾巴。
2. **缓冲池效率**：InnoDB Buffer Pool 是按页缓存的。正文占掉大量页，会把真正热点的索引页挤出去，命中率下降。放在 OSS 后，`know_posts` 每行都很小，一页能装更多行，缓冲池效率高一个量级。
3. **读写分离的解耦**：正文是**一次写、多次读、几乎不变**的大对象，天然适合对象存储 + CDN；数据库适合"频繁按条件查询的小字段"。这是按数据访问模式做的存储选型，不是技术炫技。
4. **成本**：OSS 存储单价远低于 RDS 的磁盘，而且 CDN 回源成本低。
5. **发布/编辑不需要重写大字段**：改标题就 `PATCH` 一行小记录，不触碰正文；如果正文在主表，每次 `UPDATE` 都可能触发整行重写和 undo/redo 放大。

项目里的落地：`know_posts` 只存 `content_object_key` / `content_etag` / `content_size` / `content_sha256` / `content_url`，正文实体在 OSS，数据库只做"指针 + 校验和"。这和"图片只存 URL 不存 BLOB"是同一个道理，只是正文也享受同样待遇。

📌 延伸（被问"那全文检索怎么做"）：正文不在库里，SQL 的 `LIKE` 就搜不到正文，所以检索要走 ES —— 把正文从 OSS 拉下来解析后入 ES 索引，MySQL 只作为权威存储。见 Q13。

### Q12. 为什么要在发布流程里进行预索引？ElasticSearch 那块

答：需要先**纠正一个事实**：当前代码里**没有 ElasticSearch**，`pom.xml` 也没有 ES 客户端。项目里所谓的"预索引"是**在 Redis 里预先构建 Feed 索引（ZSet + 分片快照）**，不是 ES。

先说 Redis 这一层为什么叫"预索引"、为什么必须在发布链路里做：

1. **读路径不能做重活**：Feed 首页是最高频的请求。如果读的时候才去 `SELECT ... WHERE creator_id IN (关注列表) ORDER BY create_time`，关注 500 个人就是一张巨型 IN + filesort，DB 直接被打穿。
2. **所以写时把"倒排关系"提前铺好**：发布时就把 `postId` 按 `create_time` 写进 ① 作者索引 ZSet `feed:author:{authorId}`；② 每个粉丝的收件箱 ZSet `feed:inbox:{followerId}`（普通作者推模式）；③ 大 V（粉丝 ≥ 10000）不进粉丝收件箱，只进 `feed:pull:authors` 集合，读的时候再拉（推拉结合）。读路径就退化成一次 `ZREVRANGEBYSCORE`，O(logN + M)。
3. **"索引"必须和"真相"解耦**：索引是派生数据，可以重建、可以丢。所以发布时不直接写 Redis，而是**写 outbox 事件，由消费者来投影**——保证"库改了索引一定能追上"。
4. **写后立刻失效旧快照**：`writeFeedEvent` 里 evict 掉 `feed:post:{id}` 片段缓存，避免可见性从 public 改成 private 之后，读端还在 2 小时 TTL 内返回旧卡片（这是"先删再异步重建"的经典做法）。

📌 延伸——如果真上 ES，应该这样接：

- **索引时机**：同样不放在 `publish` 方法里同步调 ES（ES 抖动会拖慢甚至打断发布）。正确做法是复用现有 outbox：消费者收到 `UPSERT` 事件后，从 OSS 拉正文（或用事件里的摘要）组装文档写 ES；`DELETE` 事件做软删除。**发布链路对 ES 完全无感**。
- **索引内容**：`title`（boost 高）、`description`、`tags`、`authorNickname`、`content`（正文，analyzer 用 IK）、`status/visible`（过滤条件，避免搜到未发布内容）。
- **一致性**：ES 是"近实时"（refresh_interval 默认 1s），所以搜索结果是最终一致，这和 Feed 的取舍一致；要"发布后立刻可搜"可以 `refresh=wait_for`，但会牺牲吞吐，不建议在发布主链路做。
- **失败处理**：消费失败靠 Kafka 重试 + 死信队列，再加一个"发布成功但 ES 没索引"的对账任务（按 `publish_time` 扫最近 N 小时，比对 ES 文档是否存在），思路和计数对账完全一样。
- **为什么不在 MySQL 上做搜索**：`%keyword%` 走不了索引必然全表扫；中文分词、相关度打分、高亮、聚合，MySQL 都做不了。

一句话：**"预索引的本质是'把读时计算挪到写时'，而挪的载体必须是一条可靠的事件流，否则索引就会和真相分叉。"**

---

## 三、计数系统

### Q13. 为什么要单独将计数模块抽离出来？有什么好处？

答：

1. **访问模式完全不同**：计数是"极高频读 + 高频写 + 值很小 + 允许短暂不精确"；帖子内容是"低频写 + 中频读 + 值很大 + 必须强一致"。放在一张表里，两种模式互相伤害——每次点赞都 `UPDATE know_posts` 会造成热点行更新、行锁排队、redo 膨胀，还会把 Buffer Pool 里的内容页挤走。
2. **热点隔离**：一篇爆款文章被点赞，所有请求打到同一行；抽离后打到 Redis 的一个 key，单 key 也能扛几万 QPS（还能再按 key 分片）。
3. **可替换/可降级**：计数只是"展示数字"，挂了不影响主流程。抽成独立模块后可以给它单独的 TTL、单独的限流、单独的降级开关（读不到就显示 0 或"..."），主业务不受牵连。
4. **异步化有地方放**：明细落库走 Kafka 批量写，必须有个"聚合层"来承接同步写入、异步落库的差异，这个层就是计数模块。
5. **一次抽象多处复用**：`CounterKeys` 的 key 设计是 `cnt:{entityType}:{entityId}:{metric}`，`entityType` 传 `knowpost` 就是帖子，换成 `comment`/`user` 直接复用；`UserCounterType` 又复用到关注数/粉丝数上。

⚠️ 短板（**必答**）：当前 `know_posts` 表里其实还留着 `like_count` / `fav_count` 两列（`db/schema.sql` 第 115 行），但代码里已经没有任何地方更新它们了——这是"抽离做了但没做干净"的遗留。诚实的说法是："这两列目前是死列，应该删掉，否则会和 Redis 的计数形成第二个真相源，以后一定有人踩。"

### Q14. 为什么选择 Redis 作为底层存储系统？有什么优势？可靠吗？

答：优势（按重要性排）：

1. **单线程 + 内存 + epoll**：省掉锁竞争和上下文切换，单实例 10w 级 QPS，延迟亚毫秒。计数这种"一个 key 上一个 INCR"的操作几乎零成本。
2. **原子命令**：`INCRBY` / `SETBIT` / `GETBIT` 本身原子，不用像 MySQL 那样"先查再改"或者加分布式锁。
3. **数据结构刚好够用**：String 存总数、Bitmap 存"谁点过"、Hash 存多字段、ZSet 存排行、Set 存索引，不需要额外建模。
4. **Lua 脚本**：把"判断 + 修改"合成一次原子执行，这是 MySQL 做不到的（要么加锁要么乐观重试）。
5. **TTL 内建**：计数是派生数据，天然可以"设 TTL、过期就从真相源重建"，这在关系库里反而难做。

可靠性：**不可靠，Redis 本来就是缓存定位**。所以这个项目里 Redis 只是"加速层 + 同步计数层"，**真相源始终是 MySQL 的 `like_record` 表**：

- Redis 挂了：计数读不到 → 回源 `COUNT(*)` 重建；点赞状态读不到 → 全部按"未点赞"显示，用户重新点一次会被唯一键拦掉（不会重复计数），只是体验上要刷新一次。
- Redis 丢数据：所有 key 都是可重建的派生数据，`rebuild` 从 `like_record` 重算即可。
- **唯一的风险点**是"同步路径先 `INCR` 再异步落明细"这个窗口（见 Q19/Q28），这也是为什么要加对账任务。

一句总结：**"Redis 不可靠，但它承载的数据可以被重建，所以整体是可靠的。"**

### Q15. 讲一下 Redis 存储计数的实现细节

答：分三层存，各司其职（`CounterKeys`）：

```
① 计数层（number）  cnt:knowpost:{postId}:like     -> String "1234"（TTL 7200s + 随机 0~1200s）
② 事实层（bit）     bitmap:knowpost:{postId}:like:{chunk} -> Bitmap，用户 uid 在 bit 位上的 0/1
③ 索引层（set）     cnt:index -> Set，成员 "postId:like"，供对账随机抽样
```

- **读总数**：`GET cnt:...`，命中直接返回；未命中走 single-flight 重建（本地 `ConcurrentHashMap` 按 key 加锁 + 双重检查），`COUNT(*) FROM like_record` 回填并设 TTL。
- **读"我是否点赞"**：`GETBIT bitmap:...:{chunk} {bit}`，O(1)。
- **写**：先用 Lua `TOGGLE_BIT` 做"读当前位 → 与目标不同就 SETBIT → 返回是否真的变化"，用返回值做**幂等判重**；只有真的变化了才发 Kafka 事件、才 `INCRBY` 计数；如果发 Kafka 失败，就把位图改回去（补偿），并抛"请重试"。
- **批量读**：Feed 一页 20 条，用 `MGET` 一次拿 20 个计数（缺失的用一次 `GROUP BY post_id` 批量查库、`SETNX` 回填防覆盖新写入），`GETBIT` 用 `executePipelined` 一次发 20 条，彻底消掉 N+1。
- **写聚合落库**：Kafka 消费端按 `(uid, postId, metric)` 合并同批次事件，只保留最终状态，然后一次 `INSERT IGNORE ... VALUES (...),(...)` 或一次 `DELETE ... WHERE (user_id,post_id,type) IN (...)` 批量执行。

⚠️ 短板：`CounterService` 里的 `baseTtlSeconds/jitterSeconds` 是**硬编码字段**，而 `application.yaml` 里的 `counter.cache.base-ttl-seconds` 没被注入，改了配置不生效。这是真 bug，被问"配置为什么不生效"要能承认并说"应该用 `@Value` 或 `@ConfigurationProperties` 注入"。

### Q16. SDS 是什么？为什么用固定结构字节串，不用 Hash 存多个字段？

答：SDS（Simple Dynamic String）是 Redis 自己实现的字符串结构，组成是 `len + alloc + flags + buf[]`：

- `len`：已用长度，**O(1) 取长度**（C 字符串要 `strlen` 扫到 `\0`）。
- `alloc`：分配的总容量，**预分配 + 惰性释放**——追加时按倍数扩容，避免每次都 realloc；缩短时不立刻归还内存。
- `buf`：实际字节，**二进制安全**，可以存 `\0`（C 字符串不行）。
- `flags`：标识类型（sdshdr5/8/16/32/64），小字符串用更小的头部省内存。

为什么"计数用固定结构字节串（String）"而不用 Hash：**这是按访问模式选的**。

1. **读写路径决定**：`GET cnt:...` / `INCRBY cnt:...` 是对整个值做一次原子数值运算，String 直接命中。用 Hash（`HSET cnt:{id} like 123 fav 45`）的话，读"点赞数"要 `HGET`、写要 `HINCRBY`，虽然也能做，但：
   - **锁和热点击穿更严重**：所有帖子的计数挤进同一个 key 的同一个 hash？那才是真热点；按帖子分 key 的 Hash 又和 String 没区别，反而多一层 field 寻址。
   - **批量读变复杂**：`MGET` 一次能拿 N 个 String，但 Hash 的批量需要 pipeline 发 N 个 `HGET`，多一个数量级的 RTT。
2. **过期粒度**：TTL 是 **key 级**的。把 `like`/`fav` 塞进一个 Hash，就只能整组过期；分离成两个 key，可以各自 TTL、各自抖动、各自重建——雪崩防护的粒度也更细。
3. **内存开销**：Hash 在字段少时用 listpack 是省的，但 key 数量 ×2 会引入额外 `dictEntry`/expires 开销；单值场景下 String 的 `sdshdr` 头部最小（sdshdr5 只有 1 字节），"一个数字"就是这个场景的最优结构。
4. **语义清晰**：`cnt:knowpost:{id}:like` 一个 key 一个指标，key 名自带维度，`SCAN`/对账/监控都直观。

一句话：**"Hash 适合'一个对象的多个属性频繁一起读写'，计数是'一个指标独立高频读写'，强行合并只会放大热点和 TTL 粒度。"**

### Q17. 为什么要位图分片？分片大小怎么选？

答：先看问题：如果按"一篇帖子一个 Bitmap"存点赞，`SETBIT key userId 1` 时 Redis 必须把字符串**扩展到 `userId/8` 字节**。用户 ID 是雪花生成的 64 位，即使按 1 亿用户算也要 12MB 一个 key——一篇帖子 12MB，一万篇帖子 120GB，不可接受。

分片解决的就是这个：**按 user_id 范围切片，每片只覆盖 32768 个用户**（`BitmapShard`）：

```
chunk = userId / 32768
bit   = userId % 32768
key   = bitmap:knowpost:{postId}:like:{chunk}
```

- 每片固定 **32768 位 = 4096 字节 = 4KB**，正好是一个内存页/一次 IO 的量级，不会因为 ID 大就膨胀。
- 用户 0~32767 落在 chunk 0，32768~65535 落在 chunk 1；**某个 chunk 只要有一个人点过赞才占 4KB**，没人点过的 chunk 根本不存在。
- 单篇帖子的实际内存 ≈ `涉及的用户去重后的 chunk 数 × 4KB`。真实场景的点赞用户分散在少数几个 chunk 上，实际开销是"活跃用户区间数 × 4KB"，比 12MB 小三个数量级。

为什么是 32768：**4KB 是内存页的经典大小**，一个 SETBIT 只影响一个 4KB 块，不会触发大范围的内存分配和碎片；同时 32768 位能把"活跃用户"压到很少的分片里（ID 稠密），分片数不会爆炸。如果取 2^16=65536 位=8KB，单 key 变大、内存碎片更明显；取 2^14=16384（2KB）则分片数翻倍、key 数量翻倍、每篇帖子的 key 元数据开销上升。**4KB 是"单 key 体积"与"key 数量"的平衡点。**

另一个好处：**大 key 被天然拆开**。如果所有用户都写一个 Bitmap，那个 key 会变成几十 MB 的巨型 key，`GETBIT` 虽然快，但主从同步、RDB 重写、迁移 slot 时都会卡。分片后每个 key 只有 4KB，复制和迁移都是平滑的。

⚠️ 短板（**必答**）：当前分片基数用的是 **用户 ID**，所以"一篇帖子被点赞的用户"如果 ID 跨很多 chunk，仍会有稀疏问题——比如 10 万个点赞但用户 ID 分散在 1000 个 chunk，就是 4MB。**进一步优化**：改成 `Roaring Bitmap`（压缩位图，分容器存：array / bitmap / run），稀疏场景下内存能再降 1~2 个数量级；或者在帖子维度改用"点赞用户 ID 的 Set"（`SADD`），稀疏时 Set 更省、稠密时 Bitmap 更省，可以按点赞数动态切换。分片大小本身也应该做**按量级自适应**——粉丝数少的用户不需要 4KB 的片。

### Q18. 如果 Redis 宕机了怎么办？那你计数不是丢了吗？（哨兵、主从、持久化、重建）

答：分两部分答——**当前实现**和**生产该怎么做**。

**当前实现（单机 Redis）**：
- 计数和点赞位图都在 Redis，宕机后内存数据全丢。但**真相源是 MySQL `like_record`**，所以：
  - 读计数：`getCount` 未命中 → single-flight 回源 `COUNT(*)` → 重建并回填；
  - 读点赞状态：`GETBIT` 返回空 → 一律显示"未点赞"。这是**有意的降级**：假阴性（明明点过显示没点）比假阳性（没点过显示点过，用户点了会撞唯一键报错）体验更好；
  - 主流程继续可用，只是短时间"数字归零然后慢慢重建"。
- 所以**计数不会永久丢**，丢的只是"加速层"，代价是重建期的 DB 压力和短暂的展示不一致。

**生产环境该怎么补齐**（📌 延伸，按标准答法）：

1. **主从复制**：一主多从，从节点做读扩展 + 故障接管基础。异步复制有窗口，Redis 丢的最后一段数据仍然会丢——但这里丢的是派生数据，可重建。
2. **哨兵 Sentinel**：3 个以上哨兵（奇数的 quorum）监控主节点，主观下线 → 客观下线（quorum 达成）→ 选一个从升主 → 通知客户端新地址。业务侧用 `Lettuce` 的 `RedisSentinelConfiguration` 或 `Redisson` 的 sentinel 模式就能自动切换。哨兵解决的是"自动故障转移"，不解决"数据不丢"。
3. **持久化**：RDB（快照，恢复快但会丢最后一次快照后的数据）+ AOF（`appendonly yes`，`appendfsync everysec` 最多丢 1 秒）。生产一般 **RDB + AOF 混合**：`aof-use-rdb-preamble yes`，重启时用 RDB 打底、AOF 重放尾部。要"尽量不丢"就 `appendfsync always`（性能代价大），但对计数这种数据，**其实不需要，因为重建比持久化更便宜**。
4. **重建策略**：这是真正的兜底，见 Q19。
5. 再往上：Cluster 分片解决容量和单点，`min-replicas-to-write` 防止主节点网络分区时脑裂写入。

一句总结：**"Redis 宕机对这个系统是'性能事故'而不是'数据事故'，因为我从一开始就没让 Redis 成为真相源。"** 这句话是这道题的满分点。

### Q19. 讲一下你这个计数恢复的重建策略吧

答：分四种触发场景，对应四套入口：

**① 懒重建（读时触发，最主要）**
- `getCount`：先 `GET`，未命中则进 single-flight 锁 → 双重检查 → `COUNT(*) FROM like_record WHERE post_id=? AND type=?`（走 `ix_post_type` 索引）→ `SET cnt:... value EX ttl` → 登记 `cnt:index`。
- 批量版 `getCounts`：`MGET` 一次查 N 个 key，漏掉的用**一次 `GROUP BY post_id` 查询**（不是循环 N 次 `COUNT`）拿真值，再用 **`SETNX`** 回填——`SETNX` 而不是 `SET` 是为了不覆盖"查库期间新写入的增量"。
- 空值也回填 0（防穿透），TTL 带随机抖动（防雪崩）。

**② 写时重建（异常触发）**
- `applyDeltaAtomic` 用 Lua 做 `INCRBY`，但如果 key 不存在（`EXISTS==0` 返回 -1）或算出来是负数（说明基数错了），直接走 `rebuild` 覆盖成真值。

**③ 定时对账（后台兜底）**
- `CounterReconcileTask` 每 **5 分钟**跑一次（`fixedDelay`，上一轮跑完才开始计时，不会叠加）。
- 从 `cnt:index` 这个 Set 里 **`RANDOMMEMBERS` 抽 200 个** `postId:type`（用索引集合而不是 `SCAN`/`KEYS`，避免全库扫描和阻塞）。
- 对每个样本执行 Lua `CORRECT_COUNTER`：读当前值 `cur`、读真值 `truth`，差值 `diff = cur - truth`：
  - `diff == 0` → 不动；
  - `0 < diff <= tolerance(1000)` → 认为是"异步落库还没追上"的在途增量，**跳过**；
  - 否则 → `INCRBY (truth - cur)` 原子修正。
- 整个任务用 **Redisson 分布式锁** `lock:counter-reconcile` 包住，`tryLock(0)` 抢不到就跳过本轮（定时任务不需要排队，下一轮会补）。

**④ 索引自愈**
- 对账时发现 `GET cnt:...` 为 null（key 已过期），就把这条从 `cnt:index` 里 `SREM` 掉，索引集合不会无限膨胀。

⚠️ 这块必须承认的三个短板：
1. **是在途增量容忍，不是真正的不丢**：`diff ≤ 1000` 一律跳过，意味着如果这 1000 是"真的错了"（不是异步没追上），对账永远修不了它。**根因是消费端只写明细、同步路径直接改计数，造成"计数可能偏大、明细可能偏少"的不对称**（见 Q20/Q28）。
2. **抽样不是全量**：每次 200 个，热门帖错很久也可能一直没被抽到。改进：按"最近有写入"的 key 优先对账，或对高价值 key 全量对账。
3. **Redisson 锁** `tryLock(0)` 不等超时、**没有显式 leaseTime**，靠看门狗续期；如果任务卡死，`finally` 里 `lock.unlock()` 如果抛 `IllegalMonitorStateException`（锁已过期被别的实例拿走），会掩盖真实异常。改进：`try/finally` 里判断 `isHeldByCurrentThread` 再 unlock（`FeedIndexService` 里就是这么写的，这里没写，是个不一致点）。

### Q20. 你提到用分布式锁防止并发回源风暴？具体讲讲

答：**准确的实现是两级，不是一把 Redis 分布式锁**：

**① 进程内 single-flight**（`CounterService.getCount`）：
```
GET 命中 → 直接返回
未命中 → flightLocks.computeIfAbsent(key) 拿一个本地 Object 锁
       → synchronized → 二次 GET（可能别人已经重建好了）→ 仍然没有才回源 DB
       → finally remove 掉这个锁对象
```
- 这是**同一 JVM 内**的互斥：1000 个请求同时打到一个冷 key，只有 1 个线程查库，其余 999 个在锁上等，然后拿到重建后的值。这就是"防缓存击穿"的单飞模式。
- 用 `ConcurrentHashMap` 而不是 `synchronized(this)`：锁粒度按 key，不同 key 之间不互相阻塞。
- `finally` 里 `remove` 是为了避免 map 无限增长（虽然有泄漏竞态：A 释放后 B 拿到新锁对象，但语义上可接受）。

**② 跨实例互斥**（`FeedIndexService.ensureAuthor` / `ensureFollowing`、`CounterReconcileTask`）：
- 用 **Redisson 的 `RLock`**，`tryLock(waitTime, leaseTime, unit)`，抢不到就直接返回（`return` 而不是等待），让这次请求先返回空列表/跳过本轮，下一次再来。
- 抢到锁后**再检查一次 key 是否存在**（双重检查），避免排队进来的线程重复重建。
- 重建完成后 `unlock`，并且判断 `isHeldByCurrentThread`。

**为什么两级都要**：进程内锁解决"单个实例的惊群"，成本是纳秒级；分布式锁解决"多实例同时回源"，成本是一次 Redis 往返。**大量并发热点用本地锁扛，少数跨实例场景才用分布式锁**——如果所有请求都去抢分布式锁，Redis 本身就成了瓶颈。

⚠️ 短板：`CounterService` 的 single-flight **只在单实例内有效**。多实例部署时，N 个实例同时冷启动打同一批 key，会同时回源 DB（N 次而不是 1 次）。更严谨的做法是 `SETNX lock:rebuild:{key} EX 3` 抢到才重建、抢不到短暂等待后重读——但会引入"等多久"的复杂度。这个取舍要能讲出来。

### Q21. Redis 计数落库失败怎么办？

答：按失败位置分四种，项目里的处理方式：

| 失败点 | 现象 | 当前处理 | 应改进为 |
| --- | --- | --- | --- |
| ① 发 Kafka 就失败（broker 挂了） | 事件没出去，明细永远不会有 | **补偿**：`toggleBitmap` 把位图改回去，抛"点赞失败，请重试" | 位图回滚是对的；但**计数还没加**（`INCRBY` 在发事件之后），所以这一步是一致的——这是设计得好的地方 |
| ② 事件发出、消费端写库失败 | 计数加了，明细少了 → 计数**偏大** | 消费端抛异常 → Kafka 不 ack、重投（`enable-auto-commit: false` + 手动 ack） | 加重试次数上限 + 死信队列，避免坏消息无限阻塞分区 |
| ③ 消费端批量写库中途失败 | 整批不 ack，全批重投 | 靠 `INSERT IGNORE` + 条件 `DELETE` 幂等，重投无害 | 同上；另外批次不宜过大（当前 500），失败重放成本要可控 |
| ④ 计数偏大没被消费端纠正 | Redis 比 DB 多 | **对账任务兜底**：`diff > tolerance` 才修正，`diff ≤ 1000` 视为在途跳过 | 这里就是最大风险：**≤1000 的偏差永远修不了** |

**这个设计的自洽之处**：同步路径"先发事件成功 → 再加计数"，消费端"只写明细、不改计数"。所以事件成功 = 计数一定加过；事件失败 = 两个都没动（位图回滚了）。**唯一的缺口是"事件成功但明细没落"**，那会导致计数偏大。

**更彻底的方案（面试主动给）**：把"写明细"变成真相源，"计数"完全由明细派生——
- 方案 A：消费端在同一个事务里 `INSERT IGNORE` 后，用 `SELECT COUNT(*)` 或 `UPDATE ... SET like_count = like_count + 1` 更新 DB 计数；Redis 计数只是 DB 的缓存（`GET` 不到就回源），这样 Redis 不可能偏大。
- 方案 B：消费端把事件累积成"计数变更表"，由它来驱动 Redis 计数（`INCRBY`），同步路径只写位图不改计数——代价是读到的计数有延迟（用户点完赞看到的数字可能还是旧的）。
- 方案 A 更简单也更正确，本项目的 `tolerance=1000` 就是在为"方案 A 没做"打的补丁。

### Q22. 计数怎么做幂等的？会重复加算吗？

答：**幂等点有四个，从外到内**：

1. **位图 toggle 做业务幂等**（最关键）：`TOGGLE_BIT` 这个 Lua 脚本先 `GETBIT` 看当前值，和目标值一样直接返回 `0`（无变化），不一样才 `SETBIT` 并返回 `1`。`toggle()` 里 `if (!changed) return` ——**同一用户重复点赞/重复取消，第二次根本不会发事件、不会加计数**。这是用"事实位"做幂等，比"数据库唯一键兜底"更早一层。
2. **数据库唯一键做最终兜底**：`like_record` 上有 `uk_user_post_type (user_id, post_id, type)`。就算事件重复、就算位图被冲掉，落库也不可能出现重复行。
3. **消费端 `INSERT IGNORE` + 条件 `DELETE`**：重投时插入被忽略、删除影响 0 行，天然幂等。**为什么批量路径用 `INSERT IGNORE` 而单条路径用裸 `INSERT`**：单条路径是同步的用户请求，需要区分"唯一键冲突（已点过）"和其他错误（数据截断），裸 INSERT 让异常语义明确；批量路径的值全是服务端生成的 `long + long + enum`，唯一可能错的就是唯一键冲突，而冲突恰好该被吞掉。
4. **同批次事件合并**：消费端用 `LinkedHashMap<LikeRecordRow, Integer>` 按消息顺序覆盖，**同一个用户对同一帖子在一批里连续点赞/取消，只保留最后一次操作**。这个很重要——否则 `[+1, -1]` 两个事件如果先执行 delete 再执行 insert，最终状态就错了（代码里能先取消后点赞的场景）。

**会重复加算吗？** 
- 重复**点赞事件**：不会，被位图 toggle 挡在发事件之前。
- 重复**消费**（Kafka 至少一次）：不会影响计数，因为消费端只写明细不碰计数。
- **但**：如果位图数据本身丢了（Redis 挂），用户对同一个帖子再点一次，位图置 1（之前是空，视为 0），于是**又发一次 +1 事件、又 `INCRBY` 一次**——而明细里早就有这一行（`INSERT IGNORE` 忽略），**计数就偏大了**。这就是 Q28 里说的"重复增量"问题，也是 `tolerance` 存在的原因。
- 正确修法：位图重建（从 `like_record` 反向重建位图），或者在 `toggle` 前先校验位图是否"已初始化"（用一个 marker key），没初始化就先重建。**当前实现没有位图重建，这是明确短板。**

---

## 四、点赞系统

### Q23. 点赞写路径如何设计的，如何保证幂等与不丢增量？

答：**同步保正确、异步保明细、对账保兜底**，一共五步（`CounterService.toggle`）：

```
① 校验帖子存在且未删除
② Lua TOGGLE_BIT：位图原子判重 + 置位，返回 changed
   changed == false → 幂等短路，直接返回当前计数（不发事件、不加计数）
③ Kafka 同步发送（key = eid，acks=all，.get(5s) 等待确认）
   失败 → 位图补偿回滚 + 抛"请重试"
④ Redis INCRBY 计数（Lua：key 不存在或结果为负 → 走 rebuild）
⑤ 返回 {type, liked, count, changed}
```

**幂等**：靠 ② 的位图原子切换（业务幂等）+ `like_record` 唯一键（存储幂等）+ 消费端 `INSERT IGNORE`（重复消费幂等）。三层叠加，任何一层挂掉还有下一层。

**不丢增量**，拆开看：
- **Redis 计数不丢**：③ 成功后 ④ 立刻 `INCRBY`，是同步的。③ 失败则两个都不做（位图回滚）。所以"事件存在 ⟺ 计数加过"。
- **明细不丢**：Kafka `acks=all` + `enable.idempotence=true`（幂等生产者，重试不产生重复）+ 同步 `.get()` 等确认（**不是 fire-and-forget**，这是关键设计——异步发的话进程崩溃会丢事件，导致明细少一行而计数已加，这种"偏大"对账默认不修）。
- **消费端不丢**：`listener.type: batch` + `ack-mode: manual` + `enable-auto-commit: false`，处理完才 ack；一批 500 条，反序列化失败的单条跳过（不拖垮整批）。

⚠️ 短板：
1. **③ 和 ④ 之间不是原子的**：如果 Kafka 发送成功、`INCRBY` 之前进程崩溃，计数就少加了（**偏小**）。好在"偏小"对账会修（`diff < 0` 必然修正），所以这个方向是安全的。
2. **同步发 Kafka 增加了写延迟**：`.get(5s)` 一次往返 1~3ms，点赞 P99 会被 Kafka 的尾延迟影响。这是"不丢增量"换来的代价，面试时要主动说清楚这个 trade-off。

### Q24. 读路径如何同时支持"总数统计"和"我是否点赞"这个判断？

答：两个问题用两种结构，一次请求里各取所需：

- **总数** → `cnt:knowpost:{postId}:like`（String）。走 `MGET` 批量拿：Feed 一页 20 条就是 1 次往返拿 20 个数字。未命中的用一次 `GROUP BY` 批量回源 + `SETNX` 回填。
- **我是否点赞** → `bitmap:knowpost:{postId}:like:{chunk}` 的 `GETBIT`。一篇帖子一个位图（按用户分片），O(1) 判断，且**不随用户数增长**。批量版用 `executePipelined` 一次发 20 个 `GETBIT`。
- 两个结果在 `hydrate()` 里拼成同一个 `FeedItemResponse`（`likes` + `liked` 两个字段）。
- 详情页 `getDetail` 同理：`getCount` + `isLiked`（`fav` 也复用同一套，只是 `CounterType` 不同）。

为什么不用"一个 Set 存所有点赞用户，`SCARD` 取总数、`SISMEMBER` 判是否点赞"？——功能上完全等价，但内存差很多：Set 每个成员至少几十字节（redis 的 `dictEntry` + SDS），100 万点赞就是几十 MB；Bitmap 100 万位只有 125KB。**"能用位图就不要用 Set"是计数型去重场景的通用经验**。

代价：Bitmap **无法回答"谁点了赞"**（拿不到用户列表）。所以需要"点赞列表"功能时，得回 MySQL `like_record` 查（走 `ix_post_type`），或者额外维护一个 Set/ZSet 作为"最近点赞"的物化视图。项目里目前没做"点赞用户列表"，这是可以主动说明的取舍。

### Q25. 点赞收藏是强一致性还是最终一致性？

答：**分级一致性，不是一句话能答完的**——这是这道题的关键。

| 数据 | 一致性级别 | 说明 |
| --- | --- | --- |
| 计数（`cnt:...` 那个数字） | **同步强一致（读己之写）** | 用户点赞的请求里就 `INCRBY` 了，返回的 `count` 是他自己操作后的值 |
| 点赞状态（位图） | **同步强一致** | 同一个请求里改的，立刻可读 |
| 明细（`like_record`） | **最终一致** | 走 Kafka 异步批量落库，正常毫秒~秒级追上 |
| 跨客户端可见（A 点赞，B 看到数字 +1） | **准实时**（缓存 TTL 内） | 计数在 Redis，B 读的就是最新值，所以其实很快 |
| 计数 vs 明细 | **最终一致 + 对账兜底** | 允许在途偏差，5 分钟对账修正超阈值偏差 |

为什么这么分：**点赞是"用户自己的确定性操作"，但"全站数字的精确性"可以放宽**。用户点了赞，界面必须立刻变成已赞、数字必须立刻 +1，否则是 bug；而"这个数字在数据库里精确到个位"对业务价值没那么大，晚几百毫秒完全可接受。

这也是面试官想听的答案：**不要笼统说"最终一致"，要说清"哪个数据、在哪个窗口内、由谁来收敛"。** 本项目里：
- 收敛机制 1：Kafka 消费（毫秒级）
- 收敛机制 2：5 分钟对账（分钟级）
- 收敛机制 3：TTL 过期后懒重建（最长 2h20m）
- 最坏情况：Kafka 挂了 + 对账抽不到这个 key → 偏差保留到下次重建。**这就是为什么 `tolerance` 是个必须承认的妥协。**

### Q26. Kafka 消费"至少一次"带来的重试导致重复增量如何解决？

答：先澄清一个容易搞混的点：**这个项目里"重复增量"不是消费端造成的**。因为消费端**只写明细、不碰计数**（`CounterEventConsumer` 里没有 `INCRBY`），重复消费只会重复 `INSERT IGNORE`/`DELETE`，不会让计数变大。这就是"计数同步、明细异步"这个拆分的最大收益——**把 at-least-once 的影响限制在一个幂等的写操作上**。

那真正会导致"重复增量"的场景是什么？是**位图与明细不一致**：

1. Redis 挂掉/位图 key 被淘汰 → 位图空了，但 `like_record` 里还有这条记录。
2. 用户再次点赞 → 位图视为从 0 → 1，`changed=true` → 又发 +1 事件、又 `INCRBY`。
3. 明细侧 `INSERT IGNORE` 被忽略（行已存在）→ **计数 +1，明细没变 → 永久偏大**。

解决思路（按优先级）：

1. **位图重建（根治）**：位图是派生数据，应该能从 `like_record` 反向重建——`SELECT user_id FROM like_record WHERE post_id=? AND type=?` 然后批量 `SETBIT`。项目里**没做**，这是明确缺口。触发时机：位图 key 未命中时先重建再 toggle。
2. **初始化标记**：给位图加一个 `bitmap:init:{postId}:{chunk}` 的 marker，toggle 前若 marker 不存在就先重建——避免"位图为空"被误解为"没人点赞"。
3. **用幂等键去重（如果计数也在消费端做）**：事件带 `eventId`（`CounterEvent.of` 里有），消费端用 Redis `SETNX event:{eventId}` 或数据库"已处理事件表"去重，TTL 大于 Kafka 保留期。**本项目没用**，因为不需要（计数不在消费端）。
4. **让计数变成明细的纯派生量**：不再同步 `INCRBY`，而是消费端 `INSERT IGNORE` 后 `UPDATE know_posts SET like_count = like_count + 1`（受影响行数 = 1 才加），Redis 只做缓存。这样 at-least-once 完全无害。
5. **对账兜底**：现有 `tolerance=1000` 对"偏大"是放过的——**这是当前最弱的一环**，要能说清"这 1000 是为了容忍在途增量，代价是小于 1000 的真实错误修不掉"。

另外，**乱序**也要防：生产端用 `eid`（帖子 ID）做 Kafka key，保证同一帖子的 `+1/-1` 落在同一分区、**分区内有序**；消费端再按 `(uid, postId, metric)` 合并取最后一次状态，双保险。

### Q27. 使用位图判断点赞与否不会存在内存浪费的问题吗？（稀疏问题，后续可换 Roaring Bitmap）

答：会，而且这是位图方案最真实的代价，要主动承认。

**浪费从哪来**（有个必须讲清的机制）：
- 分片后的最小单位是 **4KB/片**，但 Redis 的 String 是**连续内存**，`SETBIT` 到偏移 `chunk*32768 + bit` 时，会把这个字符串**扩展到 `(chunk*32768+bit)/8 + 1` 字节**——也就是说 `chunk 0 ~ chunk-1` 的空间**会同时被分配**（中间不能有洞）。
- 所以单篇帖子的真实开销 ≈ **"点赞用户里最大的 chunk 号" × 4KB**，而不是"去重后的 chunk 数 × 4KB"。一个 1 万粉丝的大 V 和一个只有 3 个点赞的新帖，理论上不该是一个量级，但位图会按"最大那个用户的 ID 区间"来分配。

**而且这里有个实现层面的事实要澄清**：本项目的 `users.id` 在 `db/schema.sql` 里是 `BIGINT UNSIGNED AUTO_INCREMENT`（**不是**雪花 ID——雪花只用在 `know_posts.id` / `following.id` / `outbox` 相关记录上）。所以 `chunkOf(userId)=userId/32768` 目前是"每 32768 个注册用户一个 chunk"，ID 稠密、增长缓慢，**当前是能跑的**。
- 估算：10 万注册用户 → 最大 chunk ≈ 3 → 单篇帖子上限约 16KB（还取决于点赞用户的最大 ID）；100 万用户 → 最大 chunk ≈ 30 → 约 120KB/篇。**这个量级可以接受，但会随注册用户数线性增长。**
- ⚠️ **隐患**：一旦用户 ID 改成雪花（或手动插入超大 ID、分库分表后 ID 带机器位），`userId/32768` 就会变成天文数字，`SETBIT` 直接尝试分配 TB 级内存并失败。所以这个方案**强依赖"user_id 连续自增且从 1 开始"这个前提**，面试时要主动说明前提。
- 加固方向：分片键不直接用原始 ID，改成 **`murmur3(userId) & (N-1)` 哈希到固定 N 个逻辑分片**（N 按"单帖最大点赞量"估算），内存上限就与用户总数无关；或者用 **Roaring Bitmap**（下节详述）。

**Roaring Bitmap 为什么能解决**：
- 它把 32 位整数空间切成 65536 一个的"高 16 位容器"，每个容器内部按密度选三种编码：
  - **array container**：稀疏（基数 ≤ 4096）时存有序的 16 位数组，N 个元素占 2N 字节；
  - **bitmap container**：稠密（基数 > 4096）时存 8KB 定长位图；
  - **run container**：连续区间用 `(start, length)` 表示，进一步压缩。
- 所以"1 万点赞"在稀疏分布下只占 ~20KB，而分片位图可能要几 MB。**"按密度自适应"是它相对裸 Bitmap 的本质优势。**
- 代价：需要客户端库（Java 有 `RoaringBitmap`）、Redis 里要存序列化后的 blob（不能 `GETBIT` 了，得整取整写，**写放大**），所以适合"读多写少、集合整体操作"的场景，比如"共同关注""每日活跃用户去重"。点赞是写多，直接上 Roaring 反而可能更慢。

**更实际的演进路径**（给出结论，别只背对比表）：
1. 短期：修掉分片键用原始 ID 的问题（哈希到固定数量的逻辑分片）；
2. 中期：稀疏时用 Set（`SADD like:{postId}`，小集合内存最优），稠密时切 Bitmap，用点赞数阈值在线切换；
3. 长期：如果要做"共同点赞/相似用户"这类集合运算，再上 Roaring Bitmap 离线算。

---

## 五、综合问题

### Q28. 你项目中有什么亮点吗，可以简单讲讲？

答：讲三个，按"技术深度"排序，每个都带数字或结构：

**① 点赞链路的三层拆分：同步保正确、异步保明细、对账保兜底**
把"用户看到的数字对不对"和"明细准不准"解耦：位图 + 同步 `INCRBY` 保证读己之写是强一致的；明细走 Kafka 批量落库（一次多值 INSERT 替 200 次单条 INSERT，消除了唯一索引的 gap 锁竞争——`CounterEventConsumer` 注释里记着实测从 721ms 降到 35ms、锁等待归零）；对账任务每 5 分钟抽样 200 个修正超阈值偏差。**亮点不在用了 Kafka，而在想清了"哪部分必须同步、哪部分可以异步、异步之后谁来兜底"。**

**② 推拉结合的 Feed + 多级缓存 + 版本号驱动失效**
普通作者推（写时进粉丝收件箱 ZSet），粉丝 ≥ 1 万的"大 V"走拉（读时按需从作者索引拉，用 `feed:pull:authors` 集合标记），避免"一个大 V 发一条动态要写 100 万次 Redis"。缓存做 Caffeine 本地 L1（30s，2 万条）+ Redis L2（页面 120s、帖子片段 2h）+ 分片快照，用 `authorVersion`/`followingVersion`/`bigVEpoch` 三个版本号做**缓存键的一部分**——数据一变版本号自增，旧 key 自然不再命中、靠 TTL 自然淘汰，不需要精确删除。

**③ Outbox + Canal 做关系链投影**
关注/取关在同一个本地事务里写 `following` 和 `outbox`，Canal 订阅 binlog 投 Kafka，消费端做缓存失效 + 计数刷新 + Feed 投影。**避免了"双写 DB 和 Redis"的经典不一致问题**（先写库后删缓存失败、先删缓存后写库并发穿透等）。消费端刷新粉丝数不是 `INCR/DECR`，而是**直接查真值写回**——因为重复消息和乱序消息对增量操作是致命的，对"覆盖写"则无害。

### Q29. 自己做的过程中遇到过什么难点或者卡点吗，怎么解决的？

答（选真实的、有排查过程的，不要选"配置写错了"这种）：

**卡点 1：批量落库"写了但没生效"**
现象：消费者明明一次拉了 500 条，落库耗时却没降下来，日志里是一条条 INSERT。
排查：先看 MyBatis 的 SQL 日志，发现确实在一次 batch 里，但耗时还是按条数线性增长 → 怀疑是 JDBC 驱动没开批量重写 → 查 MySQL Connector/J 文档确认：**不配 `rewriteBatchedStatements=true` 时，驱动只会把 batch 拆成一条条发**，服务端根本看不到多值 INSERT。
解决：JDBC URL 加 `rewriteBatchedStatements=true`，同时把 SQL 写成显式多值 `INSERT ... VALUES (...),(...)`（不依赖驱动的 rewrite），耗时降两个数量级。
**这个坑我在 `application.yaml` 里专门写了注释**，因为"漏了等于白做"。

**卡点 2：点赞的重复计数**
现象：同一个人快速连点两次"点赞"，计数变成了 2。
原因：`GETBIT` 判断和 `SETBIT` 写入之间不是原子的，两个并发请求都读到 0、都以为自己是"第一次"。
解决：把"判断 + 置位"合成一个 Lua 脚本 `TOGGLE_BIT`，Redis 单线程执行脚本保证原子；返回值是"是否真的变化"，业务用它做幂等短路。
**这是典型的"读-改-写"竞态，凡是这种模式都应该往 Lua / `SETNX` / 乐观锁上想。**

**卡点 3：对账任务多实例重复跑**
现象：部署两台后，对账日志出现两套。
解决：Redisson `RLock` + `tryLock(0)`，抢不到直接跳过本轮（定时任务不需要排队）。顺带发现 `finally` 里无条件 `unlock` 会在锁过期后抛 `IllegalMonitorStateException`，改成 `isHeldByCurrentThread` 判断后再释放（`FeedIndexService` 里是这个正确写法，`CounterReconcileTask` 还没改——**这是个可以主动讲的"待修项"**）。

### Q30. 项目中如何处理高并发的？挑一个部分讲讲。

答：讲计数，按"削峰、扩容、隔离、兜底"四层组织：

1. **写路径削峰**：点赞请求只做"Redis 位图 Lua + 同步发 Kafka + INCRBY"，不做任何 DB 写。DB 的压力被攒成 Kafka 的批次，一次多值 INSERT 顶 500 次单条 INSERT。**把"随请求线性增长的随机 IO"变成"固定频率的顺序批量 IO"**——这是 Async 的核心价值。
2. **读路径批量**：Feed 一页 20 条，计数用 `MGET` 一次拿 20 个，点赞状态用 `executePipelined` 一次发 20 个 `GETBIT`，缺的用一次 `GROUP BY` 回源——**消灭 N+1**。一页 Feed 的 Redis 往返从 41 次降到 3 次。
3. **热点隔离**：计数 key 按帖子分散（`cnt:knowpost:{postId}:like`），位图按用户分片，避免单 key 大热点；大 V 的 Feed 用拉模式，避免一次发布写 100 万次收件箱。
4. **击穿防护**：single-flight 单飞锁（本地）+ 分布式锁（跨实例）+ `SETNX` 回填，保证冷 key 重建只发生一次；TTL 随机抖动防雪崩；空值写 0 防穿透。
5. **兜底**：对账任务、可重建索引（`cnt:index`）、降级（Redis 挂了显示旧值/0 而不是报错）。

一句可以背的话：**"高并发不是靠某一个中间件，而是靠'把同步变异步、把单条变批量、把热点拆开、把失败兜住'这四件事组合出来的。"**

⚠️ 老实说：项目**没做过压测**，上面除了代码注释里记的 721ms→35ms，没有 QPS/P99 数据。被追问"你的系统能扛多少 QPS"时，诚实回答"没压测过，但可以从结构上估算：单 Redis 实例 10w QPS 量级，瓶颈会在 Kafka 的 `.get()` 同步等待和位图的内存增长上"，比编数字安全。

### Q31. 项目里面的架构设计是从哪学的？

答：**不是从现成架构图抄的，是"按问题倒推"出来的**，具体来源分四类：

1. **经典模式**：Outbox（Transactional Outbox，微服务事务一致性）、Cache-Aside + 单飞（缓存击穿标准解法）、推拉结合 Feed（微博/Twitter timeline 的公开设计）、CQRS（写明细/读计数的读写分离思路）——这些是看论文/技术博客/《数据密集型应用系统设计》这类书得来的，然后**对照自己的场景裁剪**。
2. **开源实现**：参考过 `RuoYi`/`mall` 这类项目的分层，但发现它们大多是 CRUD，没有我需要的热点计数和 Feed，所以只借用了包结构和异常处理的写法。
3. **踩坑倒推**：很多设计是踩出来的——批量落库因为 gap 锁打架才有了"消费端合并 + 多值 INSERT"；重复计数因为 `GETBIT/SETBIT` 竞态才有了 Lua；对账因为"Kafka 至少一次 + 同步计数"必然产生偏差才加的。**架构是被 bug 推着演进的，不是一开始就设计好的。**
4. **对照中间件文档**：Kafka 的 `acks=all`/幂等生产者/手动 ack、Redisson 的看门狗、Redis 的 `SETNX`/Lua 语义，都是从官方文档里一条条抠出来的，不是"看到别人配了我也配"。

诚实补一句：**这个架构有明显的"过度设计"风险**——单机 MySQL + 单机 Redis 的项目，上 Kafka + Canal + 两级缓存，运维复杂度远超收益。如果重来一次，我会先用"MyBatis + Redis 计数 + 定时落库"把功能跑通，有真实流量再拆。（**这句话在面试里是加分项，它证明你在思考"为什么用"而不是"用了什么"。**）

### Q32. MySQL、Redis、Caffeine 如何保证一致性的？

答：三者是**不同层级的缓存，用不同策略**，不能用一个"一致性方案"套：

**① MySQL 是唯一真相源（Source of Truth）**
所有派生数据（Redis 计数、位图、Caffeine 快照、Feed 索引）都能从 MySQL 重建。这条原则决定了后面所有取舍：**只要"能重建"，就不需要强一致。**

**② Redis（L2）与 MySQL：Cache-Aside + 版本号/事件驱动失效**
- 写：**先写 DB，事务提交后用 outbox 事件驱动缓存失效**（`writeFeedEvent` 里 `evictPost`），不做"写 DB 后同步删缓存"——因为删缓存失败就会长期不一致，而 outbox 事件可靠、可重放。
- 读：未命中回源 DB 重建（计数的 `rebuild`、Feed 的 `getPosts`）。
- 为什么"先写库、再删缓存"而不是"先删缓存、再写库"：先删后写会产生"删完、DB 还没写、并发读把旧值又缓存回来"的窗口。
- 为什么不"更新缓存"而"删除缓存"：更新有并发覆盖问题（两个写者先后更新缓存可能旧值覆盖新值），删除是幂等的，下次读自然重建。
- 版本号兜底：Feed 缓存 key 里带 `authorVersion`/`followingVersion`/`bigVEpoch`，数据一变版本自增，旧 key **逻辑失效**（不再命中），靠 TTL 物理回收。这比"精确删所有相关 key"简单可靠得多。

**③ Caffeine（L1）与 Redis：短 TTL 容忍，不做主动广播**
- L1 是**进程内的页面快照缓存**：`maximumSize(20_000)`、`expireAfterWrite(30s)`。
- 多实例下 L1 无法精确失效（一个实例删了，别的实例还留着）。策略是**用极短 TTL 把不一致窗口压到 30 秒以内**，且 L1 存的只是"postId 列表 + 分页游标"，真正的帖子内容/计数还是每次从 L2 拿——所以 L1 陈旧最多导致"列表顺序/条数旧一点"，不会导致"数字或状态错"。
- 如果要求更强：用 Redis Pub/Sub 或 Kafka 广播失效消息，各实例清自己的 Caffeine；代价是引进了一条新的消息链路和"消息丢失"问题。**当前选择是"接受 30s 窗口"，因为 Feed 列表本身不是强一致数据。**

**④ 三者一致性的收敛路径**（完整闭环）：
```
写 MySQL（事务）→ 写 outbox（同事务）→ 事件投 Kafka → 消费端：
   ① 删 Redis 缓存（L2）→ 下次读重建
   ② 刷新分片快照
   ③ bump 版本号 → 页面 key 失效
   ④ Caffeine 靠 30s TTL 自然过期
兜底：TTL 过期（Redis 2h/120s、Caffeine 30s）+ 5 分钟对账
```

一句话：**"能删就不改，能异步就不双写，能靠 TTL 过期就不精确通知，但真相源永远只认 MySQL。"**

### Q33. 你的计数都存在 Redis，没用 MySQL 兜底。那如果 Redis 挂了怎么办？

答：**先纠正前提**——计数事实上是有 MySQL 兜底的，只是兜的单位不是"计数那一行"，而是**明细表 `like_record`**：`COUNT(*) WHERE post_id=? AND type=?` 就够了。Redis 里的 `cnt:...` 只是它的缓存。

但"没用 MySQL 兜底"这个质疑指向的是一个**真实问题**：`know_posts` 上的 `like_count/fav_count` 两列确实没人维护（见 Q13 短板），如果面试官的意思是"你的主表计数列和 Redis 不一致"，那答案是**这两列应该直接删掉**，不要留第二个真相源。

Redis 挂了的完整应对：

| 影响 | 表现 | 恢复 |
| --- | --- | --- |
| 读计数 | `GET` 返回空 → 回源 `COUNT(*)` → 重建 | 首次读变慢（几百 ms），之后正常 |
| 读点赞状态 | `GETBIT` 空 → 一律显示"未点赞" | **假阴性**，用户再点会撞唯一键，不会重复计数 |
| 写点赞 | 位图 Lua 失败 → 请求报错 | Redis 回来后重试即可 |
| Feed | 页面缓存和索引全空 → 回源 DB 重建索引 | **这是最痛的**：`ensureAuthor` 会在请求路径上重建，冷启动瞬间 DB 压力大 |
| 对账 | 无法执行 | 无害，恢复后继续 |

**生产该怎么补**（📌）：Sentinel/Cluster 做高可用（Q18）、AOF 持久化减少重建量、**位图反向重建**（这是目前缺的，从 `like_record` 重建位图，否则 Redis 重启后"假阴性 → 重复点赞 → 计数偏大"的链条会被触发）、Feed 索引改成"启动时预热 + 异步重建"而不是削在请求路径上。

一句关键话：**"Redis 挂了我不会丢数据，但会丢'性能'和'一段时间的准确展示'；真正的风险不是数据丢失，而是位图没有重建机制导致的计数偏大。"**

### Q34. 你项目中点赞和关注这种都是异步写，那用 Kafka 投递消息的时候，Kafka 挂了怎么办？消息会丢失吗？

答：**分两条链路回答，因为这两个链路的设计目标完全不同，这一点很多人会答混。**

**① 点赞链路：不是"异步写"，是"同步等确认"**
- `CounterEventProducer.publish` 里是 `kafkaTemplate.send(...).get(5, TimeUnit.SECONDS)`——**同步阻塞等 broker 确认**，配置是 `acks=all` + `enable.idempotence=true` + `retries=3`。
- 所以 Kafka 挂了/超时，**会抛异常**，`toggle` 捕获后**把位图回滚**并返回"点赞失败，请重试"。对用户来说是"这次操作没成功"，不是"成功但丢了"。
- 结论：**这条链路不丢消息**，代价是写延迟多了 1~3ms 和一次依赖。这也是为什么我没用 fire-and-forget——异步发的话进程崩溃就丢事件，结果是"明细少一行、计数已加"（偏大），而对账默认不修偏大。

**② 关注链路：真正的异步 Outbox**
- `follow/unfollow` 只在**本地事务**里写 `following` + `outbox` 两张表，**不碰 Kafka**。事务提交成功 = 数据一定在库里、事件一定在 outbox 里。
- Canal 订阅 MySQL binlog 把 outbox 变更投到 Kafka（`canal-outbox` 主题）。**Kafka 挂了只影响"投影的及时性"，不影响"关注关系本身"**——关系已经落库了，最坏情况是粉丝数、Feed 收件箱暂时没更新。
- Kafka 恢复后，Canal 从 binlog 位点继续投 → 消费者补处理 → 最终一致。**binlog 就是天然的"消息持久化 + 位点"**，所以消息不丢（只要 binlog 还在保留期内）。
- 消费端失败会抛异常 → 不 ack → Kafka 重投；`relation-projection` 消费组是幂等语义（缓存失效 + **直接查真值覆盖写**，不是 `INCR/DECR`），重放无害。

**③ 如果 Kafka 整体长时间不可用**（面试官继续追问）：
- 点赞会直接失败（同步链路），这是**有意的失败模式**——宁可让用户重试，也不接受"假成功"。
- 关注/发帖不受影响（走本地 outbox），只是投影延迟。outbox 表会积压，需要监控表大小，Kafka 恢复后要控制 relay 的投射速率（避免瞬间冲垮消费者）。
- 📌 更彻底的方案：把 outbox relay 从 Canal 换成应用内轮询（`SELECT WHERE id > cursor ORDER BY id LIMIT 500`，这也正是 `outbox.id` 必须自增的原因，见 `OutboxMapper.xml` 注释），减少对 Canal 的依赖——但会引入"轮询延迟 + 表膨胀"，需要定期清理。

### Q35. 你项目中用令牌桶做限流，那如果瞬时流量很大，消息堆积了怎么办？

答：先讲清楚当前的限流**只做了一处，而且不覆盖点赞**——这是必须主动说的：

**现状**（`TokenBucketRateLimiter`）：
- Lua 实现，Hash 存 `last`（上次补充时间）+ `tokens`（当前令牌数），时间取 **Redis 的 `TIME`** 而不是应用服务器时间（多实例必须共用一个时间基准，否则各算各的），`capacity=100`、`rate=1/s`，`EXPIRE 60`。
- 只用在**关注/取关**（`RelationService.follow/unfollow`）。**点赞没有限流**——这是个明显缺口：点赞是写热点，被刷的风险比关注高得多。
- 令牌桶 vs 漏桶 vs 固定窗口：令牌桶允许"攒着的令牌一次性用掉"，能**容忍突发**；固定窗口有临界问题（窗口边界双倍流量）；滑动窗口内存开销大。**对"用户操作"这种场景，令牌桶最合适。**

**"消息堆积了怎么办"分四层答**：

**① 先看是哪一段堆积**（诊断优先，不要上来就说扩容）：
- Kafka **生产端**堆积：`linger.ms`/`batch.size` 导致的延迟，不是堆积。
- Kafka **消费 lag**：看 `kafka-consumer-groups --describe` 的 `LAG`，看是"持续增长"还是"周期性冲高回落"。周期性 → 正常；持续增长 → 消费能力不足或消费端卡住（DB 慢、锁等待、异常重试风暴）。
- **DB 侧**：看 `SHOW ENGINE INNODB STATUS` 的锁等待、慢查询日志。

**② 消费侧扩容（最直接）**：
- 消费并行度的上限是**分区数**。`counter-events` 以 `eid`（帖子 ID）做 key，同一帖子进同一分区保证有序；要扩容就得先加分区（`kafka-topics --alter --partitions`）。
- 加分区会**改变 key→分区的映射**，历史消息不会重分布，但"同一帖子有序"在扩容前后仍成立（同一时刻一条帖子只映射到一个分区），所以是安全的。
- 注意：`max-poll-records: 500` 的批量大小要和"单批落库耗时"匹配——批太大单次 DB 事务长、失败重放成本高；批太小吞吐上不去。

**③ 削峰 / 反压**：
- 限流（把令牌桶补到点赞接口，按用户维度 `capacity=10, rate=1/s`）——**在入口把流量削掉，比在消费端扛堆积便宜**。
- 降级：堆积超过阈值时，消费端从"批量 + 手动 ack"降级为"丢弃低优先级指标"（比如只保 like，丢弃浏览数）——这个项目里没有多指标，但设计上要留这个开关。
- 缓冲：outbox 表本身就是缓冲，可以容忍消费者慢。

**④ 兜底**：对账任务不依赖 Kafka，即使堆积严重也能修正计数偏差；Feed 的索引重建也有懒加载路径，不依赖实时投影。

一句可以背的：**"堆积不是靠扩容一个动作解决的，要先判断是生产太快、消费太慢、还是消费卡死；限流是削峰、加分区是扩容、批量是提效、对账是兜底。"**

### Q36. 你的项目中有对缓存雪崩、缓存击穿、缓存穿透做预防和处理吗？怎么做的？

答：三个都做了，但**做在不同位置、强度不同**，逐个说：

**① 雪崩（大量 key 同时失效 → 同时回源）**
- **TTL 随机抖动**：计数 `7200s + random(0~1200s)`、Feed 页面 `120s + random(0~30s)`、帖子片段 `7200s + random(0~600s)`。核心思想是**打散过期时刻**，让回源在时间上摊平。
- 空值也设 TTL（不是永久缓存 0）。
- 没有做的：**多级缓存的熔断/限流回源**。生产上还应该在回源 DB 前加信号量（最多 N 个并发回源），否则雪崩时 DB 还是会被冲垮。
- ⚠️ 短板：`CounterService` 的 TTL 是硬编码的（Q15 讲过），配置不生效。

**② 击穿（单个热点 key 失效 → 大量请求打 DB）**
- **single-flight 单飞锁**：`getCount` 用 `ConcurrentHashMap` 按 key 拿本地锁 + 双重检查，只有一个线程回源。
- **分布式锁**：跨实例场景用 Redisson（`FeedIndexService.ensureAuthor/ensureFollowing`），`tryLock` 失败直接返回而不是等待。
- **`SETNX` 回填**：批量重建时只在 key 不存在时写，避免覆盖并发写入的新值（这是"重建"最容易出的 bug——查库期间来了新点赞，`SET` 会把新值覆盖成旧的）。
- **逻辑过期**：**没做**。逻辑过期（value 里存 `expireAt`，异步刷新）能彻底避免"击穿瞬间的等待"，但实现复杂度高（要处理"刷新期间的旧值返回"和"刷新失败重试"）。如果面试官追问，说清这个取舍。

**③ 穿透（查不存在的数据 → 每次穿透到 DB）**
- **空值缓存**：`rebuild` 里注释明确写了"空值 0 也要写回 Redis"——`COUNT(*)` 返回 0 也 `SET "0"` 带 TTL，下次直接命中。这挡住了"反复点不存在的帖子"的穿透。
- **接口层前置校验**：`toggle` 里先 `findById(postId)` 判断帖子存在且未删除，不存在直接抛"帖子不存在"，不会走到 Redis 计数/位图。
- **没有**布隆过滤器。对本项目来说没必要（帖子 ID 是雪花 ID，不存在"恶意构造 ID 枚举"的高危场景，且有前置 `findById` 兜底）；如果要做"防批量扫描帖子 ID"的接口，才值得上布隆过滤器或"ID 是否在合法区间"的判断。
- ⚠️ 细节 bug：`getCounts` 批量路径里，未命中的帖子 `SETNX` 回填了 0，但**没有走 `findById` 校验存在性**，所以对"不存在的 postId"也会缓存 0——这其实是好的（防穿透），但要注意"缓存 0 的 TTL 不能太长，否则帖子创建后计数一直显示 0"。当前 TTL 是 2h，偏长，应该给"空值"更短的 TTL（比如 60s）。

**④ 补充：Caffeine L1 的雪崩/击穿**
- L1 是进程内缓存，失效只会让请求落到 L2（Redis），不会直接打到 DB，天然有缓冲。所以 L1 不需要额外的击穿保护——**这本身就是多级缓存的价值：每一级都在为下一级挡流量。**

### Q37. 遇到多事件乱序到达（Kafka）时计数与缓存如何保持正确？如何做幂等与重放防护？

答：分三个层面：

**① 生产端：先保证"不乱序"**
- `producer.send(topic, event.eid(), payload)`——**用帖子 ID 作为 Kafka key**。Kafka 只保证分区内有序，同一个 key 必然 hash 到同一个分区，所以"同一帖子的 +1/-1"天然有序。
- `enable.idempotence=true`：生产者侧幂等，重试不会产生重复消息（靠 PID + 序列号）。
- 关键理解：**Kafka 的顺序保证是"分区级"，所以设计 key 就是在设计顺序保证的范围。** 如果需要"同一用户的所有事件有序"，key 就得用 uid（但那会让同一帖子的并发点赞分散到不同分区，是另一种取舍）。

**② 消费端：用"最终状态覆盖"代替"增量累加"**
- 计数：**消费端不碰计数**（不 `INCR/DECR`），所以乱序对计数没有影响——计数在同步路径就加好了。这是最省事的正确性来源。
- 明细：`CounterEventConsumer` 用 `LinkedHashMap` 按消息顺序覆盖，同一个 `(uid, postId, metric)` 在一个批次里只保留最后一次的 `delta`，然后"最终是 +1 就 INSERT、是 -1 就 DELETE"。**即使批次内乱序（虽然同一分区不会乱序），结果也只取决于最后一次操作**，符合业务语义。
- 关系链：`RelationEventConsumer` 不做 `INCR/DECR`，而是"缓存失效 + 查真值覆盖写"——**覆盖写对乱序天然免疫**（最后写的那个一定是最后查的真值）。

**③ 幂等与重放防护**：
- 明细：`INSERT IGNORE`（唯一键 `uk_user_post_type`）+ 条件 `DELETE` → 重放无害。
- 关系：`insertFollowingIfAbsent` + `reviveFollowing`（软删除关系的"复活"）+ 计数覆盖写 → 重放无害。
- Feed 投影：`ZADD`（同 member 覆盖分数）+ 版本号自增 → 重放无害（最多多 bump 一次版本，只是多一次缓存失效）。
- **如果将来计数也放到消费端**，就必须有 `eventId` 去重（`SETNX event:{eventId}` 带 TTL、或"已处理事件表"），因为 `INCR` 不幂等。项目里 `CounterEvent` 已经带了 `eventId`，是为此预留的。

⚠️ 必须承认的乱序残留风险：
- **跨批次乱序**：同一用户在同一分区内有序，但如果同一个帖子的事件被分到不同 key（不是当前设计，但假设 key 换成 uid 就会），跨分区顺序无法保证。
- **消费端"按批合并"的边界**：合并只在单批次内生效，`[+1]` 在批 1、`[-1]` 在批 2，两批按顺序执行结果正确；但如果批 2 先被消费（不可能，同分区顺序消费），就会错。所以**"分区内有序 + 单消费者组"是这套合并逻辑成立的前提**，要能说出来。

### Q38. 项目中是如何处理批量计数重建的数据库压力与锁等待的？

答：分三步：**批量查询替代 N 次查询、`SETNX` 替代 `SET`、随机抽样替代全量扫描**。

**① 批量重建不能循环单查**（`CounterService.getCounts`）
- 错误做法：Feed 20 条缺计数，`for` 循环 20 次 `COUNT(*)` —— 20 次往返 + 20 次索引扫描，DB 直接被放大 20 倍。
- 正确做法（现状）：`MGET` 先探一遍 → 缺失的 ID 集合**一次性** `WHERE post_id IN (...) AND type=? GROUP BY post_id` → 一次查询拿到所有真值。
- `LikeRecordMapper.xml` 里专门注释了"批量重建必须用它，不能循环调 `countByPostAndType`（那就退化成 N 次查询了）"。
- 走的是 `ix_post_type (post_id, type)` 覆盖索引，**不回表**，`COUNT(*)` 只扫索引。

**② `SETNX` 避免覆盖与重复写**
- 回填用 `setIfAbsent(key, value, ttl)` 而不是 `set`：查库期间如果有新点赞把计数写进去了，`SETNX` 会失败，随后 `GET` 到的是新值——**不会用旧真值覆盖新值**。
- 这个细节很多人会漏，是"重建路径"最容易出的 bug（重建把并发写入冲掉，计数永远少一）。

**③ 锁等待：不同路径用不同锁，避免长事务**
- 重建是**单条 `COUNT(*)` 查询 + 一次 `SET`**，不加 DB 锁、不写表，所以不会产生行锁等待。**重建只读不写**是设计前提。
- 写路径（`toggle`）里的 `@Transactional` 只包了 `findById` 和位图/计数操作，**Kafka 发送在事务里**（同步 `.get()` 最多 5s）——⚠️ 这是个**真实风险**：如果 Kafka 慢，事务会持有数据库连接 5 秒，Hikari 池 50 个连接会被迅速耗尽。**正确的做法是把 Kafka 发送移出事务**（或者用编程式事务只包 DB 部分）。这点要能主动说。
- `batchInsertIgnore` 是**一次多值 INSERT**，只在语句开始时对唯一索引加锁、结束时释放，锁持有时长是"一次语句"，而不是"500 次语句"。这就是"批量写"缓解 gap 锁竞争的原理：`CounterEventConsumer` 注释里记着实测 200 并发点赞从 721ms 锁等待 238 次降到 35ms、锁等待 0。
- 消费端 `batchInsertIgnore` 的批大小 500 与 `max-poll-records: 500` 对齐，避免"一次拉太多、单批事务过长"。

**④ 对账扫描不扫全库**
- `cnt:index` 是一个 Set，对账 `RANDOM MEMBERS 200`——**O(200) 而不是 O(全库 key 数)**。如果用 `KEYS cnt:*` 会阻塞 Redis（单线程），用 `SCAN` 也要遍历全库。
- 对账用 Lua `CORRECT_COUNTER` 在 Redis 侧完成"比较 + 修正"，一次往返，不在应用侧做"读-比较-写"三次往返。

**⑤ 还没做但应该做的**（主动给出改进方向）：
- **重建限流**：冷启动时大量 key 同时缺失（Redis 重启后），重建会集中打 DB。应该加信号量（比如最多 8 个并发重建）或令牌桶，把"回源速率"控制住。
- **批量重建的优先级**：Feed 首屏的 key 优先重建，翻页的 key 可以延后。
- **异步预热**：Redis 重启后不要等用户触发，用对账任务的变体主动扫"最近 N 天有写入的帖子"预热。

---

## 附录 A：面试前必须能秒答的数字

| 项 | 值 | 出处 |
| --- | --- | --- |
| Access / Refresh TTL | 15m / 7d | `AuthProperties.Jwt` |
| JWT 算法 | RS256（RSA 公私钥） | `keys/private.pem`、`public.pem` |
| BCrypt 强度 | 12 | `auth.password.bcrypt-strength` |
| 验证码 | 6 位、5 分钟、最多 5 次、60s 间隔、每日 10 次 | `AuthProperties.Verification` |
| Kafka 生产侧重试 | 3 次 | `application.yaml` |
| Kafka 消费者批量 | 500 条/批，手动 ack | 同上 |
| 计数 TTL | 7200s + 0~1200s 抖动 | 代码字段 |
| 对账周期 / 抽样 / 容忍 | 5 分钟 / 200 个 / 1000 | `counter.reconcile` |
| 位图分片 | 32768 位 = 4KB | `BitmapShard.CHUNK_SIZE` |
| 预签名有效期 | 600s | `StorageController` |
| Hikari 连接池 | 50 | `application.yaml` |
| Feed L1 | Caffeine 2 万条 / 30s | `FeedCacheConfig` |
| Feed 页面 / 片段 TTL | 120s(+30) / 7200s(+600) | `FeedCacheService` |
| 大 V 阈值 | 粉丝 ≥ 10000 | `FeedIndexService.BIG_V_THRESHOLD` |
| 收件箱上限 | 1000 条 | `INBOX_REBUILD_SIZE` |
| 限流（关注） | capacity 100 / rate 1 per sec | `TokenBucketRateLimiter` |
| 批量落库实测 | 721ms / 238 次锁等待 → 35ms / 0 | 代码注释 |

## 附录 B：主动暴露的短板清单（面试时主动讲，比被问出来好）

1. **`know_posts.like_count/fav_count` 是死列**，与 Redis 计数形成第二真相源，应删除。
2. **`CounterService` 的 TTL 硬编码**，`application.yaml` 的配置不生效。
3. **位图没有重建机制**（从 `like_record` 反向重建），Redis 重启后会导致重复点赞 → 计数偏大。
4. **位图分片键用原始 user_id**，方案依赖 `users.id` 连续自增的前提（当前成立），若改成雪花 ID 会 `SETBIT` 分配爆炸，应哈希到固定分片数。
5. **`CounterReconcileTask` 的 `finally` 无条件 unlock**，锁过期后会抛异常，应加 `isHeldByCurrentThread`。
6. **`toggle` 里的 Kafka 同步发送在 `@Transactional` 内**，最坏持有连接 5s，应移出事务。
7. **验证码校验的"读-改-写"非原子**，并发下可绕过尝试次数限制，应改 Lua。
8. **点赞接口没限流**，只有关注有。
9. **`/auth/logout` 在 permitAll 白名单里**，任何人都能拿别人的 Refresh 替他登出。
10. **`refresh` 的 Redis TTL 用固定值**，与 `register/login` 的"按剩余有效期算"不一致。
11. **没有压测数据**，所有性能结论来自代码注释里的局部实测，不能外推成 QPS。
12. **没有审核状态流转**，`status` 字段预留了但没实现。
13. **没有 ElasticSearch**，简历上的"预索引"指 Redis Feed 索引，别被问到时说漏嘴。
