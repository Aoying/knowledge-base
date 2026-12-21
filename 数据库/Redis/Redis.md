---
知识点: Redis
层级: 进阶
适用版本: Redis 7
更新日期: 2026-12-21
关联:
  - 数据库知识点地图
  - MySQL-数据库
  - Redis-集群
标签:
  - 数据库
  - 缓存
  - 实践
---

# Redis

> 每晚 20:30 自动补充完善。贴合 Redis 7/8（项目在用 Redis 7/8）。

## 数据结构与典型场景

| 结构 | 场景 |
|---|---|
| String | 缓存、计数器、分布式锁 |
| Hash | 对象缓存（用户信息） |
| List | 队列、时间线 |
| Set | 去重、共同好友 |
| ZSet | 排行榜、延迟队列（score=时间戳） |
| Stream | 消息队列（替代 List 的可靠队列） |
| Bitmap / HyperLogLog | 签到、UV 统计 |

## 常用命令速查

```bash
# String
SET key val EX 3600 NX        # 带过期+仅不存在时设置（分布式锁核心）
GETSET key val                # 原子 get+set
INCR / DECR                   # 计数器
MSET / MGET                   # 批量

# Hash
HSET user:1 name 张三 age 18
HGETALL user:1

# ZSet
ZADD rank 100 "u1" 95 "u2"
ZREVRANGE rank 0 9 WITHSCORES  # 前10名

# 过期与删除
TTL key
DEL key                        # 大 key 用 UNLINK（异步删，不阻塞）
SCAN 0 MATCH "user:*" COUNT 1000  # 生产禁用 KEYS *
```

## 持久化（速记）

RDB 定时快照（恢复快、丢快照后的数据）；AOF 记录写命令，`appendfsync everysec` 为折中；生产一般两者都开。深挖见专题篇：[Redis 持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)。

## 缓存三大问题（速记）

- **穿透**（查不存在的数据）：布隆过滤器 + 空值缓存短过期。
- **击穿**（单热点 key 过期瞬间回源）：互斥锁只放一个回源，或逻辑过期 + 异步刷新。
- **雪崩**（大量 key 同时过期/宕机）：过期时间加随机抖动 + 高可用 + 本地缓存兜底。

区分口径、逻辑过期与一致性方案见专题篇：[Redis 缓存问题与分布式锁](数据库/Redis/Redis-缓存问题与分布式锁.md)。

## 分布式锁（速记）

四件套：`SET key uuid NX PX 超时`、uuid 标识归属、Lua 比对后解锁、超时大于业务耗时；耗时不可控用 Redisson 看门狗，锁只做削峰、强一致靠 DB 兜底。深挖见上行专题篇。

## 内存淘汰策略（速记）

缓存场景一般 `allkeys-lru` + 设 `maxmemory` 上限；默认 `noeviction` 写满报错。8 种策略的分组与选型见专题篇：[Redis 持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)。

## 常见坑

1. **大 key**：单个 key 几十 MB，`DEL` 会阻塞。用 `UNLINK`，或拆分成 hash。
2. **热 key**：单 key QPS 过高打爆单节点 → 本地缓存 + key 加后缀打散。
3. **pipeline**：批量操作一次 RTT，用 pipeline 别循环单条。
4. **连接池**：Lettuce 默认够用，别每个请求 new 连接。
5. **序列化**：Java 项目用 `GenericJackson2JsonRedisSerializer` 或 String，别用 JDK 原生序列化（臃肿且跨语言不可读）。

## 疑难杂症

### 1. 生产环境用了 KEYS * 直接打挂
- **现象**：想查个 key 模式，`KEYS *` 一执行，Redis 整个卡死。
- **原因**：`KEYS` 是 O(N) 全量扫描，单线程模型下直接阻塞所有请求。
- **解决**：一律用 `SCAN` 游标分批扫；生产环境可以 rename 掉 `KEYS` 命令防手滑。

### 2. RDB/AOF 选型与数据恢复
- **现象**：Redis 重启后数据丢了，或恢复巨慢。
- **原因**：纯 RDB 两次快照之间的数据会丢；纯 AOF 文件太大恢复慢；`appendfsync` 策略影响写入性能。
- **解决**：生产用 RDB+AOF 混合持久化；`appendfsync everysec` 是常用折中；定期把 RDB 备份到异机。

### 3. Cluster 模式 key 报错 CROSSSLOT
- **现象**：`MGET`/`MSET` 多个 key 报 `CROSSSLOT Keys in request don't hash to the same slot`。
- **原因**：Cluster 按 key 的哈希槽分片，多 key 操作要求 key 落在同一个槽。
- **解决**：用 hash tag 把相关 key 绑一起：`{user:1}:name`、`{user:1}:age`，花括号内的部分决定槽位。

## Stream 消费者组实战

```bash
XADD orders * user 1001 amount 99          # 生产
```

下图是 Stream 消费者组的实战流程。

```mermaid
flowchart TD
    A[XADD 生产] --> B[XGROUP CREATE 建消费组]
    B --> C[XREADGROUP 消费]
    C --> D[XACK 确认]
    C --> E[XPENDING 查未确认]
```
```bash
XGROUP CREATE orders g1 0 MKSTREAM        # 建消费组（0=从头消费）
XREADGROUP GROUP g1 c1 COUNT 10 BLOCK 5000 STREAMS orders >   # 消费
XACK orders g1 <message-id>                # 确认
XPENDING orders g1                         # 查未确认的（掉线消费者的活儿）
```

- `>` 表示"还没人领过的"，消费者崩了没 ACK 的消息会进 Pending，用 `XPENDING` + `XCLAIM` 认领。
- 比 List 的 `BRPOPLPUSH` 可靠：有消费组、ACK、Pending 三件套，消息队列场景优先用 Stream。
- 配合 `MAXLEN ~ 10000` 给 stream 封顶，防止无上限膨胀。

## Redis 8 新特性（2026-10-18 按 redis.io 核验）

- **Vector Set（beta）**：原生向量数据类型，做语义检索不用再搭外部向量库，小说引擎 RAG 可选它当轻量向量层。
- **HGETEX / HSETEX / HGETDEL**：hash 字段级"读并设置过期"，缓存/会话场景少一次往返。
- 命令执行快 87%（官方数据）；Community Edition 改名 Redis Open Source。
- 许可注意：Redis 2024 年后一度换 SSPL，2025-05 已改回 AGPL；纯自用/内网无影响，云上托管 Redis 注意合规。
- 来源：https://redis.io/docs/latest/develop/whats-new/8-0/

## Cluster 槽位与扩缩容（导读）

下图是 Cluster 槽位与扩缩容的路线。

```mermaid
flowchart TD
    A[16384 槽] --> B[加节点]
    B --> C[reshard 迁槽]
    C --> D[rebalance]
```

16384 槽按 CRC16(key) % 16384 分配，多 key 同槽靠 `{tag}`；扩缩容走加节点 → `reshard` 迁槽 → `rebalance`。完整机制见专题篇：[Redis 集群与哨兵](数据库/Redis/Redis-集群.md)。

## Redisson 常用件（限流、信号量）

```java
// 分布式限流：每秒 10 个
RRateLimiter limiter = redisson.getRateLimiter("api:limit");
limiter.trySetRate(RateType.OVERALL, 10, 1, RateIntervalUnit.SECONDS);
limiter.acquire();  // 拿不到就阻塞，可 tryAcquire(0) 非阻塞

// 分布式信号量：最多 5 个并发
RSemaphore s = redisson.getSemaphore("job:slots");
s.trySetPermits(5);
if (s.tryAcquire()) { try { /* 干活 */ } finally { s.release(); } }
```

- 比手写 Lua 省心：Redisson 的 Lua 脚本久经考验，自己写容易漏边界。
- 注意：Redisson 客户端版本要和 Redis Server 版本对上，差太多会有命令不支持。

## 内存分析：MEMORY DOCTOR

```bash
MEMORY STATS                    # 总览：peak、fragmentation ratio
MEMORY USAGE mykey              # 单个 key 占多少
--bigkeys                       # 找大 key（redis-cli --bigkeys）
MEMORY DOCTOR                   # 一句话诊断
```

- `mem_fragmentation_ratio` < 1 说明内存碎片严重（used 比 RSS 小），重启或等碎片整理。
- 碎片处理与大 key / 热 key 的发现和治理，见专题篇：[Redis 持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)。

## 基础知识补强

### 核心概念与术语

- 心智模型：Redis 是跑在内存里的键值数据库——key 永远是字符串，value 是带类型的结构（String/Hash/List/Set/ZSet 等）；所有操作先想「这个 key 是什么类型」。
- 为什么快：纯内存读写 + 单线程执行命令（命令按顺序一条条来，单条命令天然原子）+ IO 多路复用。推论：一条慢命令会堵住后面所有命令。
- 数据库编号：单机默认 16 个逻辑库（0~15），用 `SELECT 3` 切换；只是命名空间隔离，不做权限/资源隔离，Cluster 模式只用 0 号库。团队项目一般约定只用一个库 + key 前缀区分业务。
- key 命名规范：`业务:对象:ID` 冒号分层，如 `order:detail:1001`；便于按前缀排查和批量管理，禁止无意义的 `a`、`test1` 混进生产库。
- 过期是惰性 + 定时双机制：key 到期不会立刻删（访问时发现过期才删，后台再定期抽查清理），所以「已过期」的 key 短时间还占内存是正常现象。
- 序列化心智：value 最终都是字节，存对象要选定一种序列化方式全队统一，中途换格式老数据会全部反序列化失败。

### 基础语法与用法

```bash
# 连接与自检
redis-cli -h 127.0.0.1 -p 6379 -a ******   # 带密码连接
PING                        # 回 PONG 说明通了
INFO                        # 服务器全景：内存、连接数、命中率；INFO memory 只看内存段
DBSIZE                      # 当前库 key 数量
CONFIG GET maxmemory        # 看配置（改配置用 CONFIG SET，但重启失效，要落配置文件）

# 通用 key 命令（五大类型都适用）
EXISTS order:detail:1001        # 存在返回 1
TYPE order:detail:1001          # 看类型：string/hash/list/set/zset/none
EXPIRE pay:lock:1001 60         # 60 秒后过期；PEXPIRE 用毫秒
PERSIST pay:lock:1001           # 取消过期，变永久
RENAME oldkey newkey            # 改名（目标存在会被覆盖，慎用）
DEL key1 key2                   # 返回实际删掉的个数

# Hash 补全（对象字段）
HSET user:1 name "张三" age 18
HGET user:1 name
HMGET user:1 name age
HINCRBY user:1 age 1
HDEL user:1 age
HEXISTS user:1 name

# List（双端队列，LPUSH+RPOP 就是队列）
LPUSH queue:task t1 t2      # 从左塞入
RPOP queue:task             # 从右取出（FIFO 队列）；BLPOP 是阻塞版取不到就等
LRANGE list 0 -1            # 看全部（0 到 -1）；LTRIM 可裁掉多余部分
LLEN queue:task             # 长度，做队列积压监控

# Set（无序不重复）
SADD tag:java u1 u2 u3
SADD tag:python u2 u4
SISMEMBER tag:java u2       # 是否在集合内（权限/黑名单判断）
SINTER tag:java tag:python  # 交集：共同成员
SUNION / SDIFF              # 并集 / 差集
SMEMBERS tag:java           # 全量成员——大集合禁用，改 SSCAN 分批

# String / ZSet 补全（基础高频）
APPEND counter_log "x"          # 末尾追加，不存在当新建
STRLEN order:detail:1001        # value 长度，排查大 value 用
SET session:abc token EX 1800   # 登录会话经典写法：半小时过期
ZINCRBY rank 10 "u1"            # 分数 +10（游戏积分、热度榜）
ZRANGE rank 0 9 WITHSCORES      # 正序前 10；榜单展示常用
ZRANK rank "u1"                 # 查名次（从 0 开始），查不到返回 nil
ZREM rank "u1"                  # 移除成员
ZCARD rank                      # 成员总数

# 数据选型速决（先问访问模式，再选结构）
# 只存一个值/计数     → String
# 一个对象多个字段    → Hash（别把对象 JSON 塞 String 又想改单字段）
# 队列/最近 N 条      → List
# 去重/成员判断/交集  → Set
# 排序/榜单/按分取范围 → ZSet
# 要交集并集就别用 Hash 硬凑，用 Set 的 SINTER/SUNION 原生命令。

# 慢命令自查
SLOWLOG GET 10              # 最近 10 条慢命令（默认阈值 10ms，slowlog-log-slower-than）
CLIENT LIST                 # 当前连接一览：谁在连、各连了多久
OBJECT ENCODING mykey       # 看底层编码，同一结构数据形态不同编码不同（排查内存异常用）

# 事务与发布订阅（基础了解）
MULTI                       # 开事务，后续命令入队不执行
SET a 1
INCR a
EXEC                        # 一次性顺序执行；中途某条出错其余照常执行（不是关系型事务，不回滚）
SUBSCRIBE ch:notify         # 订阅频道
PUBLISH ch:notify "hello"   # 发布（发后即忘，没订阅就丢，不做可靠消息用）
```

### 关键机制速览

- 单命令原子 ≠ 组合操作原子：`GET` 后判断再 `SET` 两步之间别人能插进来，组合逻辑要靠 Lua 脚本一次发送、整体执行。
- 命中率看 `INFO stats` 的 keyspace_hits /（hits + misses）：长期低于 90% 说明缓存策略或容量有问题，先查再扩容。
- 主从复制是异步的：主机写完立刻返回，从机稍后同步，所以「写完马上读从机可能读不到」是设计如此不是 bug。
- 内存上限与淘汰是一对：只设过期不设 maxmemory，冷数据堆积照样能打满内存；两个一起设。
- value 大小经验线：单 value 控制在 10KB 以内、集合元素数控制在万级以内，超过就拆 key 或换存储。

### 新手易错点

- 把 Redis 当主数据库：关了持久化、又没备份，重启/宕机数据就没；重要数据必须有权威来源（MySQL），Redis 里只放可重建的副本。
- FLUSHDB / FLUSHALL 清空数据：危险命令，FLUSHALL 连其他逻辑库一起清；生产环境建议改名或禁用（rename-command），执行前三确认。
- key 不设过期：缓存、验证码、临时锁都必须带过期时间，否则内存只涨不降，最后靠淘汰误删业务 key。
- 用一个大 Hash/大 Set 装全量数据：元素越多操作越慢且无法按元素过期，拆成多个小 key。
- 循环里逐条发命令：网络往返比命令本身贵得多，批量取用 MGET、批量写用 pipeline，别在 for 里一条条 GET。
- 计数器 INCR 后忘了它对不存在的 key 从 0 开始：`INCR newkey` 直接得 1 并生成永久 key，做限流计数时记得补 EXPIRE。
- 在 Cluster 下还按单机习惯用 SELECT 切库、多 key 命令不带 hash tag：Cluster 只有 0 号库，多 key 操作要同槽（花括号 hash tag）。

## 实战案例（项目沉淀）

- [神农-e贷-法人版](项目沉淀/神农-e贷-法人版.md)：Redis 在贷款平台中的使用

### 前置知识

- [Redis-持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)：本篇持久化一节与内存淘汰策略一节只作速记，RDB/AOF 与 8 种淘汰策略的分组与选型见该专题篇。
- [Redis-缓存问题与分布式锁](数据库/Redis/Redis-缓存问题与分布式锁.md)：本篇缓存三大问题一节与分布式锁一节只作速记，区分口径、逻辑过期与一致性方案见该专题篇。
- [Redis-集群](数据库/Redis/Redis-集群.md)：本篇 Cluster 槽位与扩缩容一节只作导读，16384 槽的完整机制与哨兵见该专题篇。
- [MySQL-数据库](数据库/MySQL/MySQL-数据库.md)：本篇新手易错点原话是"重要数据必须有权威来源（MySQL），Redis 里只放可重建的副本"。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 为什么是 16384 个槽

原文 Cluster 槽位一节给的结论是"16384 槽按 CRC16(key) % 16384 分配"。16384 等于 2 的 14 次方（Python 复算：2**14 = 16384），槽数是一个固定的分区粒度：key 先算 CRC16 再对 16384 取模，余数就是它归属的槽，槽再按区间分给各个节点。多 key 同槽靠花括号 hash tag，`{user:1}:name` 与 `{user:1}:age` 的花括号内都是 `user:1`，所以落在同一个槽，多 key 操作不再报 CROSSSLOT。扩缩容时原文只写了"加节点 → reshard 迁槽 → rebalance"这条路线：迁移的单位是槽而不是逐个 key，槽数本身不再变。原文没有展开槽位表如何在节点间同步，此处只讲到 reshard 迁槽这一步为止，不作定论。

### 为什么单线程还能快

原文基础知识补强的原话是"纯内存读写 + 单线程执行命令（命令按顺序一条条来，单条命令天然原子）+ IO 多路复用"。拆开讲：快的第一层是纯内存读写，没有磁盘寻道；第二层是单线程串行执行命令，没有锁竞争、没有线程切换，单条命令天然原子；第三层是 IO 多路复用，一个线程同时盯着多个连接，哪个连接有数据就处理哪个，不用为每个连接配一个线程。推论原文也给了："一条慢命令会堵住后面所有命令"——单线程的代价就是队头阻塞：KEYS 是 O(N) 全量扫描，疑难杂症第 1 条的原话是"单线程模型下直接阻塞所有请求"，所以生产一律用 SCAN 游标分批扫；慢命令的阈值原文给了 10ms，SLOWLOG GET 10 查最近 10 条慢命令。

### 为什么穿透要用布隆过滤器而不是直接查库

原文缓存三大问题一节给的定义是：穿透是"查不存在的数据"，缓存永远不命中。拆开讲：不存在的数据在缓存里永远没有命中项，每次请求都会穿透到数据库；攻击者或脏数据循环用不存在的 key 请求时，数据库会被打满。布隆过滤器放在缓存前面，在内存里先判断"这个 key 一定不存在"，直接拦截，不让请求走到数据库；空值缓存短过期是第二道兜底——把"查过、确实没有"这个结果本身缓存一小会儿。击穿与雪崩不是同一个问题：击穿是单个热点 key 过期瞬间并发回源，对策是互斥锁只放一个回源；雪崩是大量 key 同时过期或 Redis 整体宕机，对策是过期时间加随机抖动加高可用加本地缓存兜底。三者的定义与对策都在原文同一节，不可混用。

### 为什么 BigKey 的危害是阻塞而不是占内存

原文常见坑第 1 条的原话是"单个 key 几十 MB，DEL 会阻塞"，解法是"用 UNLINK，或拆分成 hash"。拆开讲：占内存只是容量问题，阻塞才是可用性问题——Redis 单线程执行命令，一条 DEL 删几十 MB 的大 key 要花很长时间，这段时间里后面所有命令都在排队，整个实例看起来像卡死。UNLINK 是异步删除，只把 key 从字典里摘掉就返回，真正的内存回收由后台线程做，所以不阻塞。同一条线上的经验值原文给了两个：单 value 控制在 10KB 以内、集合元素数控制在万级以内，超过就拆 key 或换存储；大集合禁用 SMEMBERS 全量取，改 SSCAN 分批。判断大 key 用 `redis-cli --bigkeys` 或 MEMORY USAGE 看单个 key 占多少。

## 小技巧与冷知识

【小技巧】更新缓存值时用 `SET key 新值 KEEPTTL`，不要用不带过期参数的普通 `SET`。普通 `SET` 会丢弃 key 原来的剩余过期时间，容易把一个本该过期的缓存写成永久 key；`KEEPTTL`（Redis 6.0 起）只换值、不动原过期时间。这样既不用先查 `TTL` 再算剩余时间重设，也不会因为忘记补 `EX` 而让缓存越积越多。

【小技巧】用 `INCR` 做固定窗口限流时，只在返回值为 1 时才补 `EXPIRE`。`INCR` 对不存在的 key 会从 0 起算并返回 1，这说明当前窗口是新建的；之后每次请求都补 `EXPIRE` 会不断续命，窗口永远关不上。只在返回 1 时设一次过期时间，窗口结束就自然清零，代码里也不用再单独判断 key 是否存在。

【冷知识】Redis 7.4 起可以用 `HEXPIRE` 给 Hash 里的单个字段单独设过期时间，不必整个 Hash 一起过期。比如 `HEXPIRE user:1 3600 FIELDS 1 session_token` 只让会话令牌字段一小时后消失，`name`、`age` 等字段不受影响。容易被忽略的是：`HSET` 或 `HDEL` 改写过的字段会清掉它自己的过期时间，所以不要用 `HSET` 去更新一个已设过期时间的字段。

【冷知识】`SWAPDB 0 1` 可以把两个逻辑库的内容整个对调，而且是立即生效的，Redis 4.0 起就有。做法是先把新数据写进备用库，确认无误后再用 `SWAPDB` 一次切换，相当于给缓存做了一次不停机的整体替换。容易被忽略的是：它只换库里的数据，不换客户端的连接目标，连在 0 号库的客户端切换后看到的就是原来 1 号库的数据。

## 面试与自测

1. 生产环境用 `KEYS *` 查个 key 模式为什么会把 Redis 打挂？正确做法是什么？
2. 缓存穿透、击穿、雪崩三者的本质各是什么？各对应什么核心对策？
3. 分布式锁的四件套是什么？本篇给锁的定位是什么？
4. 100 万个小 key、每个 value 100 字节，内存大头在哪？pipeline 为什么能把 1000 条命令的耗时压下来？

### 参考答案

1. `KEYS` 是 O(N) 全量扫描，Redis 单线程模型下会直接阻塞所有请求，整个实例卡死。正确做法是一律用 `SCAN` 游标分批扫，生产环境可以把 `KEYS` 命令 rename 掉防手滑。
2. 穿透是查根本不存在的数据、缓存永远不命中，对策是布隆过滤器 + 空值缓存短过期；击穿是单个热点 key 过期瞬间并发回源，对策是互斥锁只放一个回源，或逻辑过期 + 异步刷新；雪崩是大量 key 同时过期或 Redis 整体宕机，对策是过期时间加随机抖动 + 高可用 + 本地缓存兜底。
3. 四件套是 `SET key uuid NX PX 超时`、uuid 标识归属、Lua 比对后解锁、超时大于业务耗时；耗时不可控用 Redisson 看门狗。本篇给锁的定位是只做削峰，强一致靠 DB 兜底。
4. 大头在每 key 的固定开销：dictEntry、key 对象、value 对象头与过期字典条目合计约 90 字节【量级假设】，100 万 key 光开销约 90 MB，value 本身 100 MB，开销占比约 47%——小 value 场景优化方向是合并 key（Hash 打包）而不是压 value。pipeline 压的是往返次数：逐条发是 1000 次 RTT，pipeline 一批发出是 1 次 RTT 加服务端串行执行时间，RTT 1 毫秒【假设】时从约 1000 毫秒压到个位数毫秒；代价是一批命令的响应要整批攒齐才返回，批大小要与单条耗时一起定。

## 定量：小 key 开销、pipeline 往返与大 key 删除的账

前面各节讲了数据结构与坑，本节把三笔最常见的账算成数：小 key 的内存开销占比、pipeline 省下的往返、大 key 同步删除的阻塞量级。口径先明示：以下均为算术假设（每 key 开销、RTT、释放速率都是假设值），不是实测数据，代入 `MEMORY USAGE` 与自家网络实测后使用。

### 账①：小 key 开销——value 越小，开销占比越高

每个 key 除了 value 本身，还要付 dictEntry、key 字符串对象、value 对象头，有过期时间的再加一条过期字典记录，合计按约 90 字节【量级假设】估：

| key 数 | value 大小 | value 总量 | 开销总量 | 开销占比 |
|---|---|---|---|---|
| 100 万 | 10 字节 | 约 10 MB | 约 90 MB | 约 90% |
| 100 万 | 100 字节 | 约 100 MB | 约 90 MB | 约 47% |
| 100 万 | 1 KB | 约 1 GB | 约 90 MB | 约 8% |

读法：小 value 场景内存大头是 key 的个数不是 value 的大小，优化方向是减 key 数——同类小字段用 Hash 打包成一个 key（字段数少时走 listpack 编码，开销远低于逐 key），而不是给 value 做压缩。反过来 value 到 KB 量级后开销占比降到个位数，压缩与拆分才轮得到。

### 账②：pipeline——省的是往返次数，不是服务端执行

逐条发命令的耗时约等于命令数 × RTT，pipeline 一批发出约等于 1 次 RTT + 服务端串行执行总和。RTT 按 1 毫秒【假设】（同机房量级）、单条执行忽略不计：100 条命令逐条约 100 毫秒、pipeline 约 1 毫秒；1000 条逐条约 1000 毫秒、pipeline 仍约 1 毫秒量级。边界：pipeline 不减少服务端工作量，单线程照样串行执行整批；批太大时响应整批攒齐才返回，尾延迟与客户端内存一起涨，批大小按「一批执行总时长可接受」定，不要无脑攒一万条。

### 账③：大 key 删除——同步释放的阻塞量级

`DEL` 一个大 key 是同步释放全部元素：假设每元素释放约 0.1 微秒【量级假设】，10 万元素的 Hash 删除阻塞约 10 毫秒，100 万元素约 100 毫秒——单线程模型下这段时间所有请求排队。`UNLINK` 把释放挪到后台线程，主线程只摘引用，阻塞降到常数级；大 key 删除一律 UNLINK，`DEL` 只留给小 key。同一道理适用于大 key 的覆盖写与过期淘汰：先看元素数再决定操作方式。

### 边界条件

- 90 字节/key 是量级假设，实际随 Redis 版本、编码（listpack/intset/skiplist）与是否带过期时间浮动；精确值用 `MEMORY USAGE key` 抽样乘 key 数，别拿假设做容量承诺。
- pipeline 的账假设命令彼此独立；后一条依赖前一条结果时不能同批，要拆批或用 Lua 把逻辑挪到服务端一次执行。
- 大 key 阻塞的释放速率假设只看量级；元素是复杂对象时单元素释放更贵，阻塞比表中更长。

### 复算代码

```python
# 复算：本节定量数字（标准库 only；输入均为本节明示的算术假设）
for vsize in [10, 100, 1024]:
    vtotal = 1_000_000 * vsize / 1e6
    overhead = 1_000_000 * 90 / 1e6
    print('value', vsize, '总量MB', round(vtotal, 1), '开销MB', overhead, '占比%', round(overhead / (vtotal + overhead) * 100, 1))
for n in [100, 1000]:
    print(n, '逐条ms', n * 1, 'pipeline ms约', 1)
for elems in [100_000, 1_000_000]:
    print(elems, 'DEL阻塞ms约', elems * 0.1 / 1000)
```

来源与核验（2026-12-16）：单线程模型、编码与淘汰机制沿用本文前文口径；本节数字均为明示假设下的算术推导，非实测，精确占用以 `MEMORY USAGE` 与 `MEMORY DOCTOR`（见内存分析一节）为准。

【小技巧】估 Redis 内存先数 key 数再看 value：`DBSIZE` 拿到 key 数，乘每 key 约 90 字节开销【量级假设】就是开销地板，再加 value 总量才是内存量级。key 数上千万而 value 都很小时，内存告警的根因通常是 key 太多，合并 Hash 或设过期比扩容先见效。

## 深化补充（2026-12-21）

前文已讲数据结构与小 key、pipeline、大 key 三笔账，本节换角度：过期删除——惰性加定期采样如何平衡内存与 CPU。

### 基础知识补充

- 带过期时间的 key 到期后不会立刻消失。Redis 用两招清理：惰性删除，访问时发现过期才删；定期删除，每轮随机抽样一批带过期时间的 key，删掉其中已过期的。
- 只靠惰性删除，冷 key 过期后永远占内存；只靠全量扫描，key 多时扫描本身阻塞主线程。采样是折中：每轮成本固定，靠多轮逼近清理干净。
- 官方策略要点：每轮抽 20 个，过期比例超过 25% 就再抽一轮，直到比例降下来或时间预算用完。

```mermaid
flowchart LR
    A[key到期] --> B[访问时惰性删除]
    A --> C[定期随机抽样20个]
    C --> D{过期比例超25%}
    D -->|是| C
    D -->|否| E[本轮结束]
```

### 深化知识

**账一：采样账。** 明示假设：100 万个带过期时间的 key，其中 10 万已过期（10%）。每轮抽 20 个期望命中 2 个过期，比例 10% 不触发续抽，靠固定频率轮次慢慢清；若过期比例升到 50%，每轮期望删 10 个且持续续抽，清理加速。采样比例自适应过期密度，这是该策略的精妙处。

**账二：反例边界。** 大量 key 同一时刻过期（如整批缓存同一 TTL）会形成过期风暴：采样续抽占满时间预算、内存陡降又陡升。对策是 TTL 加随机抖动打散过期时刻。另注意过期删除不等于内存立刻还给操作系统，碎片整理是另一笔账，见 [Redis-持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)。

复算代码（标准库 only，规模为明示假设）：

```python
def expected_deleted(sample, expired_ratio):
    return sample * expired_ratio
for ratio in (0.1, 0.25, 0.5, 0.9):
    print('过期比例', ratio, '每轮期望删除', expected_deleted(20, ratio), '续抽' if ratio > 0.25 else '停')
# TTL抖动打散
import random
random.seed(1)
ttls = [3600 + random.randint(-300, 300) for _ in range(5)]
print('抖动后TTL示例', ttls)
```

### 延伸知识

- 淘汰策略（maxmemory）与过期删除是两套机制：一个管容量、一个管时间。
- 客户端缓存也要学这招：惰性校验加后台采样清理，避免全表扫描。

### 小技巧与冷知识

- 批量写缓存时 TTL 加随机抖动，防同一时刻集体过期。
- 内存不降先查过期 key 占比与碎片率，别急着重启。

### 面试与自测（新增1问）

1. Redis 过期删除为什么用惰性加定期采样，而不是到期立刻删或全量扫描？

参考答案：立刻删需要为每个 key 维护定时器、全量扫描阻塞主线程；惰性删除零成本处理热 key，定期采样以固定成本逐步清理冷 key，过期比例高时自动续抽加速。
