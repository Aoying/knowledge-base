---
知识点: Kafka 生产者可靠性
层级: 进阶
适用版本: Kafka 4.x
更新日期: 2026-12-22
关联:
  - Kafka-消息队列
  - Kafka-消费者组与Rebalance
  - 消息可靠性
标签:
  - 消息队列
  - 实践
---

# Kafka 生产者可靠性

> 从 [Kafka 消息队列](消息队列/Kafka-消息队列.md) 拆分。生产端「不丢、不重、不乱序」分别由不同机制负责，先分清再配参数，别指望一个开关全包。

## 1. acks：确认到什么程度才算发成功

下图是 acks 三档的语义与风险：acks=all 单独开没用，必须和 broker 侧参数配套才叫不丢。

```mermaid
flowchart TD
    A{"acks 确认到什么程度才算发成功"} --> B["acks=0：发出即不管，broker 没收到也认为成功，生产别用"]
    A --> C["acks=1：leader 落盘即确认，leader 刚确认就宕机、follower 没同步到，丢"]
    A --> D["acks=all（-1）：leader + 全部 ISR 副本同步才确认，最稳，必须与 broker 侧参数配套"]
    D --> E["不丢三件套：acks=all + min.insync.replicas（≥2）+ unclean.leader.election.enable=false"]
    E --> F["ISR 少于 min.insync.replicas 时直接拒绝写入，宁可失败也不假成功；非 ISR 副本不许当选 leader"]
```

| `acks` | 语义 | 风险 |
|---|---|---|
| `0` | 发出即不管 | broker 没收到也认为成功，生产别用 |
| `1` | leader 落盘即确认 | leader 刚确认就宕机、follower 没同步到，丢 |
| `all`（-1） | leader + 全部 ISR 副本同步才确认 | 最稳，必须与 broker 侧参数配套 |

- `acks=all` 单独开没用：要和 broker 的 `min.insync.replicas`（≥2）配套——ISR 少于这个数时直接拒绝写入，宁可失败也不假成功。再加 broker 的 `unclean.leader.election.enable=false`（非 ISR 副本不许当选 leader），三件套齐了才叫「不丢」。
- 代价是延迟：等多个副本确认必然比 `acks=1` 慢，重要链路认这个成本，日志类链路可以放宽。

## 2. 重试与它带来的两个副作用

下图是重试的两个固有副作用与消除办法：重复靠幂等消除，乱序靠幂等序列号重排或把在途数设为 1。

```mermaid
flowchart TD
    A["重试配置：acks=all，retries=Integer.MAX_VALUE，delivery.timeout.ms=120000，enable.idempotence=true"] --> B["重复：消息已落盘、确认在路上丢了，生产者以为失败而重试，broker 收两份"]
    A --> C["乱序：多批在途时先发的批次失败重试，后发的先落盘，分区内顺序就反了"]
    B --> D["靠幂等生产者消除重复"]
    C --> E["开幂等后 Kafka 用序列号在 broker 侧重排，乱序一并解决；不开幂等时把 max.in.flight.requests.per.connection 设为 1 来规避"]
    A --> F["delivery.timeout.ms 是总预算，超时才真正报失败；业务发送接口的超时要比它大"]
```

```properties
acks=all
retries=Integer.MAX_VALUE          # 配合下面的总超时一起用，别单独理解成"永远重试"
delivery.timeout.ms=120000         # 一条消息从发到确认的总预算，超时才真正报失败
enable.idempotence=true            # 幂等生产者（见下节），开启后 retries 等参数有约束
```

- **重复**：消息已落盘、确认在路上丢了，生产者以为失败而重试，broker 收两份——这是重试的固有副作用，靠幂等生产者消除。
- **乱序**：多批在途时先发的批次失败重试，后发的先落盘，分区内顺序就反了。`max.in.flight.requests.per.connection` 大于 1 时存在这个风险；开幂等后 Kafka 用序列号在 broker 侧重排，这个问题一并解决。
- 重试不是越久越好：`delivery.timeout.ms` 是总预算，业务发送接口的超时要比它大，否则客户端已放弃、生产者还在后台重试，行为对不齐。

## 3. 幂等生产者

- 原理：开启 `enable.idempotence=true` 后，broker 给每个生产者分配 PID，并对每个分区维护发送序列号；重试携带同一序列号，broker 识别出重复批次直接丢弃。解决的是**单生产者、单会话内**的重试重复。
- 约束：开启后要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection ≤ 5`，配置不满足直接报错——这是好事，别为了绕报错关幂等。
- 边界：生产者重启换了新 PID，序列号体系重来，跨会话的重复它管不了；那种重复只能靠事务或业务幂等兜底。

## 4. 事务消息（概念）

下图是 Kafka 事务消息的流程：跨分区原子写与消费位点包进同一个事务，消费端配 read_committed 才看不到已回滚的消息。

```mermaid
sequenceDiagram
    participant P as 生产者
    participant B as Broker
    participant C as 消费者
    P ->> B: initTransactions
    P ->> B: beginTransaction
    P ->> B: send record1
    P ->> B: sendOffsetsToTransaction 把消费位点纳入同一事务
    P ->> B: commitTransaction 或 abortTransaction 回滚
    C ->> B: isolation.level=read_committed 只读已提交消息
    Note over P,C: 解决跨分区原子写 + 消费位点与产出消息的原子性
```

```properties
transactional.id=orders-producer-1   # 稳定的事务 id，同一业务身份重启后保持不变
```

```java
producer.initTransactions();
producer.beginTransaction();
producer.send(record1);
producer.sendOffsetsToTransaction(offsets, groupMetadata); // 消费-处理-生产场景：把消费位点也纳入同一事务
producer.commitTransaction();   // 或 abortTransaction() 回滚，两阶段提交，消息对 read_committed 消费者才可见
```

- 解决的是**跨分区原子写 + 消费位点与产出消息的原子性**（consume-transform-produce 链路的 exactly-once 就靠它）。
- 消费者侧要配 `isolation.level=read_committed` 才看不到已回滚的事务消息；默认 `read_uncommitted` 等于没隔离。
- 与 RocketMQ 事务消息不是一回事：RocketMQ 是 half message + 事务回查，解决「本地事务与发消息一致」；Kafka 事务解决「多条消息 + 位点」的原子性，别混着选型。
- 成本实打实：事务协调、多一轮提交、吞吐与延迟都受影响（见疑难杂症），非必要不开。

## 5. 顺序性

- Kafka 只保证**分区内有序**：同一个 key 的消息进同一个分区才有序，跨分区无序，这是模型定义不是参数问题。
- key 的选择即保序维度：按下单用户保序就用 userId 做 key；不需要保序就别设 key，让消息打散换吞吐（key 设计细则见 [Kafka 消息队列](消息队列/Kafka-消息队列.md) 的分区 key 一节）。
- 不开幂等时，重试 + 多在途会破坏顺序（见第 2 节）；强顺序链路要么开幂等，要么把 `max.in.flight.requests.per.connection` 设为 1 认吞吐损失。

## 6. 发送回调与异常处理

```java
producer.send(new ProducerRecord<>("orders", userId, orderJson), (meta, ex) -> {
    if (ex != null) { /* 发送失败兜底：记失败表/告警，别在回调里再同步重试堵住发送线程 */ }
    else { /* meta.topic()/partition()/offset() 是这条消息的最终坐标，排查时全靠它 */ }
});
producer.close();   // 退出前必须 close/flush，没发完就关进程会丢消息
```

- 发送是异步攒批的：`send()` 返回只代表进了缓冲区；同步 `get()` 等结果只适合排障和低频场景，业务主链路用回调。
- 异常分两类看：可重试的（网络抖动、leader 选举中、ISR 变动）由内部重试消化，回调里拿到的是重试耗尽后的最终失败；不可重试的（消息过大、序列化错误、参数非法）直接失败，记下来修数据或代码，别盲目重发。
- 缓冲区打满（`buffer.memory` 不够、`max.block.ms` 超时抛异常）是背压信号：先查 broker 与网络，别只调大缓冲掩盖问题。
- Spring Kafka 的 `KafkaTemplate.send` 返回 future，异常处理与死信/失败表落点要在发送侧就设计好，别只管消费端。

## 7. 疑难杂症

### exactly-once 的代价

- **现象**：开了幂等 + 事务，吞吐明显下降、延迟升高。
- **原因**：exactly-once = 幂等生产者 + 事务 + 消费者 `read_committed` + 消费端处理，三重成本叠加。
- **解决**：不是所有业务都要 exactly-once；能接受「至少一次 + 消费端幂等」就别开事务；真要开，先压测出基准再上线。

### ISR 收缩与 unclean leader election 丢数据

- **现象**：broker 挂了一个，恢复后发现少了一段消息。
- **原因**：`unclean.leader.election.enable=true` 时，非 ISR 副本也能当选 leader，它没同步到的数据就丢了。
- **解决**：生产设 `unclean.leader.election.enable=false`，宁可短暂不可用也不丢数据；`min.insync.replicas` 至少 2，与 `acks=all` 配套。

## 8. 可靠性三件套的代价定量

本节所有数字均为手算，Python 3 本地复算（见节末“### 复算口径”）。【官方】指 Apache Kafka 官方文档事实，附来源链接与核验日期 2026-11-08；【估算】指按简化假设手算的结果，不是官方数字、不是实测值，换一组假设数字会变、结论方向不变。

### 8.1 acks=all 比 acks=1 贵多少：多一轮 follower 往返

【估算】假设：同机房单向网络时延 0.5 ms，leader 落盘 1 ms，follower 落盘 1 ms，两个 follower 并行复制、取最慢者；不计序列化与排队。

- `acks=1`：发 0.5 + leader 写 1 + 回确认 0.5 = **2.0 ms**。
- `acks=all`（RF=3、ISR=3）：发 0.5 + leader 写 1 + follower 复制往返（0.5 + 写 1 + 回 leader 0.5 = 2.0）+ 回生产者 0.5 = **4.0 ms**，是 `acks=1` 的 **2.0 倍**。多出来的正好是一轮 follower 复制往返。
- 但单条总延迟里还有 `linger.ms`：Kafka 4.x 默认 `linger.ms=5`【官方】，含攒批等待后是 7.0 ms 对 9.0 ms，比值只剩 **1.29 倍**——延迟大头不在 acks，而在攒批等待。
- 吞吐方向：同一条连接、单批在途时，每秒请求上限 = 1000 / 单批延迟，`acks=1` 约 500 次/秒，`acks=all` 约 250 次/秒；`max.in.flight.requests.per.connection=5`【官方】默认值时，流水线后上限各乘 5，即 2500 对 1250 次/秒。`acks=all` 在相同在途数下吞吐大约减半，补救靠攒批和在途数，而不是降 acks：每批 16 条时 `acks=all` 的上限是 20000 条/秒/连接。

### 8.2 min.insync.replicas=2（3 副本）下的可用性换算

【官方】`min.insync.replicas` 默认值是 1；官方典型场景就是 RF=3、`min.insync.replicas=2`、`acks=all`；ISR 少于该数时生产者报 `NotEnoughReplicas` 或 `NotEnoughReplicasAfterAppend`。

- 允许坏几台：可写条件是 ISR ≥ 2，即 RF − min = **1 台**。0 台坏（ISR=3）可写，1 台坏（ISR=2）可写，2 台坏（ISR=1）**写直接被拒绝**，不是降级成 `acks=1`、不是悄悄少写一份。
- 【估算】若每台 broker 独立宕机概率 p=1%，写被拒概率 = P(3 副本中 ≥2 台同时坏) = 3p²(1−p) + p³ ≈ **0.0298%**；对照组 `min.insync.replicas=1` 时只有 3 台全坏才拒写，概率约 0.0001%。`min=2` 换来的是一次“宁可拒写也不假成功”的底线，代价是可用性从 99.9999% 量级降到约 99.97% 量级（仍按独立宕机假设，真实机房里同机架/同批次故障会让相关性推高这个数）。
- 与 `unclean.leader.election.enable=false` 的组合：【官方】该项默认 false，非 ISR 副本不许当选 leader。组合后的语义是分层的——ISR ≥ 2 时可写；ISR=1 时拒写但数据还在；若连最后一个 ISR 成员也宕机，分区暂时无 leader、不可写，但已确认的数据不会被一个落后的副本“复活”后截断丢掉。把该项改成 true 能恢复可用性，代价是落后副本当选后会丢掉它没同步到的已确认数据。

### 8.3 幂等生产者的开销与约束定量

【官方】`enable.idempotence=true` 要求 `acks=all`、`retries > 0`、`max.in.flight.requests.per.connection ≤ 5`；显式配了冲突值会抛 `ConfigException`，没显式开则幂等会被静默关掉；4.1 版 `enable.idempotence` 默认 true、`acks` 默认 all。去重机制是 broker 给每个生产者分配 PID、按（PID、分区）维护序列号，重试带同一序列号的批次直接丢弃。

- 开销不在多一次往返：幂等去重是 broker 侧按批次查序列号，不增加复制轮次，延迟代价约等于 0（【估算】，一次哈希/查表相对毫秒级网络可忽略）；真正的开销是 broker 侧的状态——【官方】broker 对每个生产者至多保留 5 个批次，这正是 `max.in.flight ≤ 5` 的硬约束来源。按默认 `batch.size=16384` 字节【官方】换算，单个（生产者、分区）去重窗口的保留上限是 5 × 16384 = **81920 字节（80 KB）**。
- 重试预算：`retries` 默认 2147483647【官方】，但它几乎不起约束作用，真正起作用的是 `delivery.timeout.ms` 默认 120000 ms【官方】。`delivery.timeout.ms` 应 ≥ `request.timeout.ms` + `linger.ms`【官方】，默认值下 120000 ≥ 30000 + 5，余量 89995 ms。
- 【估算】按单次请求超时 30000 ms、`retry.backoff.ms=100` ms 计，120 秒预算内最多容纳 **3 次完整 30 秒超时尝试**（3 × 30100 = 90300 ms），第 4 次尝试只剩 29700 ms 预算；反过来每次尝试若只花 `acks=all` 的 4 ms，预算内可尝试约 120000 / (4 + 100) ≈ **1153 次**。所以“重试次数”这个参数名是误导：调 `retries` 不如调 `delivery.timeout.ms`，后者才是总预算。

### 8.4 batch.size / linger.ms：攒批的账

【官方】`batch.size` 默认 16384 字节，是单批上限、攒满立即发；`linger.ms` 默认 5 ms（4.0 起由 0 改为 5），是攒批等待上限。【估算】设单条消息 1 KB，则一批最多 16 条；到达率 λ（条/秒）决定攒满要多久：

| 到达率 λ | 攒满 16 条需 | linger=5 ms 时实际每批 | 每秒请求数 | 相对 linger=0 |
|---|---|---|---|---|
| 100 条/秒 | 160 ms | 约 1 条 | 100 次/秒 | 1 倍（没省） |
| 1000 条/秒 | 16 ms | 约 5 条 | 200 次/秒 | 5 倍 |
| 10000 条/秒 | 1.6 ms | 16 条（满） | 625 次/秒 | 16 倍 |

- 读法：`linger.ms` 只在到达率够高时才换来请求数下降；低到达率下 5 ms 等了个寂寞，每批仍是 1 条，请求数一点没省，白加 5 ms 延迟。把 `linger.ms` 从 5 ms 调到 50 ms，低到达率链路的单条延迟上限直接 +45 ms、吞吐不变；高到达率链路请求数已触顶（16 条/批），同样只加延迟不加吞吐——只有中等到达率（本例约 1000 条/秒附近）调大 `linger.ms` 才能继续把每批从 5 条推向 16 条。
- 与 8.1 节连起来看：低到达率下单条延迟 = linger 5 ms + acks=all 4 ms = 9 ms，其中 linger 占 56%，是最大头；高到达率下攒批摊薄了 linger，acks 的 2 ms 差值才重新变得可见。

### 8.5 边界条件

- ISR 掉到 1 时写被拒绝，而不是静默降级：`min.insync.replicas=2` 下 ISR=1 的分区对 `acks=all` 生产者直接报 `NotEnoughReplicas`，调用方必须按失败处理（记失败表/告警），不能当成“已发送”继续走流程。
- 单条消息大于 `batch.size` 时不攒批：`batch.size` 是上限不是目标，超大单条直接单独成批发出，`linger.ms` 对它无效；想发更大消息要同步调 `max.request.size`（默认 1048576 字节【官方】）与 broker 侧上限，只调 `batch.size` 不够。
- `batch.size=0` 等于禁用攒批：【官方】批大小为 0 时不做 batching，每条消息单独一个请求，请求数与到达率 1:1，是吞吐下限；排障时可临时用它隔离“攒批导致的问题”，别留在生产配置里。
- `max.in.flight.requests.per.connection > 5` 时去重窗口会被顶掉：【官方】broker 每个生产者至多保留 5 个批次，超过 5 个在途批次时旧批次可能在 broker 侧被移除，幂等去重就可能漏网——这就是 5 这个上限的物理含义，不是拍脑袋的数字。
- 本节的毫秒数只在“同机房、低延迟”假设下成立：跨机房/跨地域复制时单向时延从 0.5 ms 变成几十毫秒，`acks=all` 的 2.0 倍关系不变，但绝对延迟会从 4 ms 量级变成几十毫秒量级，`linger.ms=5` 的占比随之缩到可以忽略——选型时先量自己环境的 RTT 再套公式。

### 复算口径

```python
# Python 3 本地复算（与正文数字一一对应；假设见各节，均非官方、非实测）
one_way, leader_write, follower_write, linger = 0.5, 1.0, 1.0, 5.0  # ms
t_acks1 = one_way + leader_write + one_way          # 2.0 ms
t_acks_all = one_way + leader_write + (one_way + follower_write + one_way) + one_way  # 4.0 ms
assert (t_acks1, t_acks_all, t_acks_all / t_acks1) == (2.0, 4.0, 2.0)
assert round((t_acks_all + linger) / (t_acks1 + linger), 3) == 1.286  # 含 linger: 9.0 / 7.0
assert (round(1000 / t_acks1), round(1000 / t_acks_all)) == (500, 250)  # 单在途请求上限/秒
assert (5 * round(1000 / t_acks1), 5 * round(1000 / t_acks_all)) == (2500, 1250)
assert round(5 * 1000 / t_acks_all * 16) == 20000  # 16 条/批, acks=all, 条/秒/连接

RF, MIN = 3, 2
assert RF - MIN == 1  # 允许坏 1 台 broker 仍可写
from math import comb
p = 0.01
p_reject = sum(comb(RF, k) * p**k * (1 - p)**(RF - k) for k in range(RF - MIN + 1, RF + 1))
assert abs(p_reject - 0.000298) < 1e-9  # 0.0298%
assert 120000 >= 30000 + 5 and 120000 - 30000 - 5 == 89995  # delivery 余量 ms
assert 120000 // (30000 + 100) == 3 and 120000 - 3 * (30000 + 100) == 29700  # 完整 30s 尝试数
assert 120000 // (4 + 100) == 1153  # 每次 4ms+100ms backoff 时的尝试数上限
assert 5 * 16384 == 81920  # 幂等保留上限字节数 = 80 KB

batch_size, rec = 16384, 1024
per_batch = batch_size // rec  # 16 条/批
for lam, fill_ms, eff in ((100, 160.0, 1), (1000, 16.0, 5), (10000, 1.6, 16)):
    assert abs(per_batch / lam * 1000 - fill_ms) < 1e-9
    assert min(per_batch, max(1, -(-lam * 5 // 1000))) == eff  # linger=5ms 内到达数向上取整
    assert round(lam / eff) in (100, 200, 625)  # 每秒请求数
print("复算全部通过")
```

来源（Apache Kafka 官方文档，核验日期 2026-11-08）：

- 生产者配置（`acks`、`enable.idempotence`、`max.in.flight.requests.per.connection`、`retries`、`delivery.timeout.ms`、`request.timeout.ms`、`linger.ms`、`batch.size`、`max.request.size` 的语义与默认值，Kafka 4.1）：https://kafka.apache.org/41/generated/producer_config.html
- Broker / Topic 配置（`min.insync.replicas` 默认 1、典型 RF=3/min=2/`acks=all` 场景、`unclean.leader.election.enable` 默认 false，Kafka 4.1）：https://kafka.apache.org/41/configuration/broker-configs/

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新概念，不补新数字，数字一律复用 §8 已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### acks=all 的确认链：为什么要等 ISR

`acks` 回答的是“生产者凭什么认为一条消息发成功了”（§1）。`acks=0` 是发出即不管，broker 没收到也认为成功；`acks=1` 是 leader 落盘即确认，leader 刚确认就宕机、follower 还没同步到，消息就丢了；`acks=all`（-1）是 leader 加全部 ISR 副本同步后才确认。所谓“最稳”，稳的不是 leader 一个人写成功了，而是确认的那一刻已有多个同步中的副本持有这条消息。

但 `acks=all` 单独开没用（§1）：它必须和 broker 侧的 `min.insync.replicas`（≥2）配套——ISR 少于这个数时直接拒绝写入，宁可失败也不假成功；再加 `unclean.leader.election.enable=false`，非 ISR 副本不许当选 leader，三件套齐了才叫“不丢”。这里的分工是：`acks=all` 决定“等谁确认”，`min.insync.replicas` 决定“至少几个同步中的副本才配确认”，`unclean.leader.election.enable=false` 决定“掉队副本事后不能靠当选 leader 把已确认的数据截断丢掉”（§8.2 的组合语义）。

代价按 §8.1 的算例拆开看：同机房单向网络时延 0.5 ms、leader 落盘 1 ms、follower 落盘 1 ms、两个 follower 并行复制取最慢者，`acks=1` 是 2.0 ms，`acks=all`（RF=3、ISR=3）是 4.0 ms，是 `acks=1` 的 2.0 倍，多出来的正好是一轮 follower 复制往返（0.5 + 写 1 + 回 leader 0.5 = 2.0 ms）。但单条总延迟里还有 `linger.ms`，Kafka 4.x 默认 `linger.ms=5`，含攒批等待后是 7.0 ms 对 9.0 ms，比值只剩 1.29 倍——延迟大头不在 acks，而在攒批等待。吞吐方向也一样：同一条连接、单批在途时，每秒请求上限 `acks=1` 约 500 次/秒，`acks=all` 约 250 次/秒；`max.in.flight.requests.per.connection=5` 时流水线后上限各乘 5，即 2500 对 1250 次/秒，`acks=all` 在相同在途数下吞吐大约减半，补救靠攒批和在途数，而不是降 acks：每批 16 条时 `acks=all` 的上限是 20000 条/秒/连接（以上均出自 §8.1）。

原文未展开：§8.1 的“两个 follower 并行复制、取最慢者”是一组简化假设，follower 复制的实际调度细节原文未展开，不作定论；跨机房时单向时延从 0.5 ms 变成几十毫秒，`acks=all` 的 2.0 倍关系不变，但绝对延迟会从 4 ms 量级变成几十毫秒量级（§8.5），选型时先量自己环境的 RTT 再套公式。

### 重试的重复与乱序：确认丢失与在途重排

重试的配置原文 §2 已给出：`acks=all`、`retries=Integer.MAX_VALUE`、`delivery.timeout.ms=120000`、`enable.idempotence=true`。`retries` 别单独理解成“永远重试”，它要配合总超时一起用：`delivery.timeout.ms` 是一条消息从发到确认的总预算，超时才真正报失败。

重复的机制是确认丢失，不是消息丢失（§2）：消息已落盘、确认在路上丢了，生产者以为失败而重试，broker 就收了两份。这是重试的固有副作用，靠幂等生产者消除（见下一小节）。乱序的机制是在途重排（§2）：多批在途时先发的批次失败重试，后发的先落盘，分区内顺序就反了；`max.in.flight.requests.per.connection` 大于 1 时存在这个风险，开幂等后 Kafka 用序列号在 broker 侧重排，这个问题一并解决。

“重试次数”这个参数名是误导（§8.3）：`retries` 默认 2147483647，但它几乎不起约束作用，真正起作用的是 `delivery.timeout.ms` 默认 120000 ms。`delivery.timeout.ms` 应 ≥ `request.timeout.ms` + `linger.ms`，默认值下 120000 ≥ 30000 + 5，余量 89995 ms。按单次请求超时 30000 ms、`retry.backoff.ms=100` ms 计，120 秒预算内最多容纳 3 次完整 30 秒超时尝试（3 × 30100 = 90300 ms），第 4 次尝试只剩 29700 ms 预算；反过来每次尝试若只花 `acks=all` 的 4 ms，预算内可尝试约 120000 / (4 + 100) ≈ 1153 次。所以调 `retries` 不如调 `delivery.timeout.ms`，后者才是总预算。还有一条对齐关系（§2）：业务发送接口的超时要比 `delivery.timeout.ms` 大，否则客户端已放弃、生产者还在后台重试，行为对不齐。

原文未展开：§6 说可重试的异常（网络抖动、leader 选举中、ISR 变动）由内部重试消化，回调里拿到的是重试耗尽后的最终失败，但选举期间重试与元数据刷新的具体配合细节原文未展开，不作定论；确认在路上丢了之后生产者如何区分“没写进去”与“写进去但确认丢了”，原文除“靠幂等消除重复”外未再展开，不作定论。

### 幂等生产者与事务消息：序列号去重与原子写的分工

幂等生产者解决的是单生产者、单会话内的重试重复（§3）：开启 `enable.idempotence=true` 后，broker 给每个生产者分配 PID，并对每个分区维护发送序列号；重试携带同一序列号，broker 识别出重复批次直接丢弃。它的硬约束是开启后要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection ≤ 5`，配置不满足直接报错——这是好事，别为了绕报错关幂等。

§8.3 把“≤ 5”这个上限的物理含义算清楚了：幂等去重是 broker 侧按批次查序列号，不增加复制轮次，延迟代价约等于 0；真正的开销是 broker 侧的状态——broker 对每个生产者至多保留 5 个批次，这正是 `max.in.flight ≤ 5` 的硬约束来源。按默认 `batch.size=16384` 字节换算，单个（生产者、分区）去重窗口的保留上限是 5 × 16384 = 81920 字节（80 KB）。§8.5 的边界条件与之呼应：`max.in.flight.requests.per.connection > 5` 时去重窗口会被顶掉，超过 5 个在途批次时旧批次可能在 broker 侧被移除，幂等去重就可能漏网——5 这个上限不是拍脑袋的数字。

幂等的边界也在 §3 说清了：生产者重启换了新 PID，序列号体系重来，跨会话的重复它管不了；那种重复只能靠事务或业务幂等兜底。

事务消息解决的是另一层问题（§4）：跨分区原子写 + 消费位点与产出消息的原子性，consume-transform-produce 链路的 exactly-once 就靠它。配置只复用原文已出现的写法：稳定的 `transactional.id`（如 `transactional.id=orders-producer-1`，同一业务身份重启后保持不变），以及 `initTransactions()` / `beginTransaction()` / `send()` / `sendOffsetsToTransaction()`（把消费位点也纳入同一事务）/ `commitTransaction()` 或 `abortTransaction()` 回滚。消费者侧要配 `isolation.level=read_committed` 才看不到已回滚的事务消息，默认 `read_uncommitted` 等于没隔离。事务与 RocketMQ 事务消息不是一回事（§4）：RocketMQ 是 half message + 事务回查，解决“本地事务与发消息一致”；Kafka 事务解决“多条消息 + 位点”的原子性，别混着选型。成本上原文 §4 与 §7 的结论一致：事务协调、多一轮提交，吞吐与延迟都受影响，非必要不开。

原文未展开：PID 的分配时机与序列号在 broker 侧的校验细节原文未展开，不作定论；事务两阶段提交中事务协调器的内部交互步骤原文未展开，不作定论；事务开启后吞吐与延迟具体下降多少，原文 §7 只给方向性结论、§8 没有为事务单独列算例，不作定论。

### 攒批与超时预算：延迟账里谁是大头

发送是异步攒批的（§6）：`send()` 返回只代表进了缓冲区，同步 `get()` 等结果只适合排障和低频场景，业务主链路用回调。攒批的两个旋钮在 §8.4：`batch.size` 默认 16384 字节，是单批上限、攒满立即发；`linger.ms` 默认 5 ms，是攒批等待上限。设单条消息 1 KB，则一批最多 16 条；到达率 λ 决定攒满要多久（§8.4 的表）：100 条/秒时攒满 16 条需 160 ms，`linger=5` ms 时实际每批约 1 条，每秒 100 次请求，相对 `linger=0` 是 1 倍（没省）；1000 条/秒时攒满需 16 ms，实际每批约 5 条，每秒 200 次请求，5 倍；10000 条/秒时攒满需 1.6 ms，实际每批 16 条（满），每秒 625 次请求，16 倍。

读法也在 §8.4 说清了：`linger.ms` 只在到达率够高时才换来请求数下降；低到达率下 5 ms 等了个寂寞，每批仍是 1 条，请求数一点没省，白加 5 ms 延迟。把 `linger.ms` 从 5 ms 调到 50 ms，低到达率链路的单条延迟上限直接 +45 ms、吞吐不变；高到达率链路请求数已触顶（16 条/批），同样只加延迟不加吞吐——只有中等到达率（本例约 1000 条/秒附近）调大 `linger.ms` 才能继续把每批从 5 条推向 16 条。与 §8.1 连起来看：低到达率下单条延迟 = linger 5 ms + acks=all 4 ms = 9 ms，其中 linger 占 56%，是最大头；高到达率下攒批摊薄了 linger，acks 的 2 ms 差值才重新变得可见。

两个边界条件出自 §8.5：单条消息大于 `batch.size` 时不攒批，超大单条直接单独成批发出，`linger.ms` 对它无效；想发更大消息要同步调 `max.request.size`（默认 1048576 字节）与 broker 侧上限，只调 `batch.size` 不够。`batch.size=0` 等于禁用攒批，批大小为 0 时不做 batching，每条消息单独一个请求，请求数与到达率 1:1，是吞吐下限；排障时可临时用它隔离“攒批导致的问题”，别留在生产配置里。

原文未展开：§6 说缓冲区打满（`buffer.memory` 不够、`max.block.ms` 超时抛异常）是背压信号，先查 broker 与网络，别只调大缓冲掩盖问题，但 `buffer.memory` 与 `batch.size` / `linger.ms` 之间的定量关系原文未展开，不作定论。

## 实战案例

### 案例一：开了幂等 + 事务后，吞吐明显下降、延迟升高

**现象：** 现象本身出自原文 §7“exactly-once 的代价”：开了幂等 + 事务，吞吐明显下降、延迟升高。

**排查：** 先拆延迟账，再拆吞吐账，都只用 §8 已核验的数字。延迟侧按 §8.1：`acks=all`（RF=3、ISR=3）单条 4.0 ms，是 `acks=1` 的 2.0 ms 的 2.0 倍，多出来的是一轮 follower 复制往返；但含 `linger.ms=5` ms 的攒批等待后是 9.0 ms 对 7.0 ms，比值只剩 1.29 倍，延迟大头不在 acks，而在攒批等待——如果只盯着 `acks=all` 的 2.0 倍去优化，方向就错了。吞吐侧按 §8.1：`max.in.flight.requests.per.connection=5` 时流水线后每秒请求上限是 2500 对 1250 次/秒，`acks=all` 在相同在途数下吞吐大约减半；补救靠攒批和在途数，而不是降 acks，每批 16 条时 `acks=all` 的上限是 20000 条/秒/连接。再看幂等本身的开销，按 §8.3：幂等去重不增加复制轮次，延迟代价约等于 0，真正的开销是 broker 侧的状态——每个生产者至多保留 5 个批次，单个（生产者、分区）去重窗口保留上限是 5 × 16384 = 81920 字节（80 KB），所以吞吐下降的主因不在幂出去重这一项，而在 `acks=all` 的确认等待与事务协调、多一轮提交（§4、§7）。

**结论：** 结论复用原文 §7：不是所有业务都要 exactly-once；能接受“至少一次 + 消费端幂等”就别开事务；真要开，先压测出基准再上线。exactly-once = 幂等生产者 + 事务 + 消费者 `read_committed` + 消费端处理，三重成本叠加，排查时要先分清哪一重在账上占大头，再决定降哪一重，而不是笼统地怪到某一个开关上。

### 案例二：broker 挂了一台恢复后，写请求被直接拒绝

**现象：** 现象的骨架出自原文 §7“ISR 收缩与 unclean leader election 丢数据”与 §8.5 的边界条件：broker 挂了之后，写请求没有静默降级，而是被直接拒绝；调用方必须按失败处理，不能当成“已发送”继续走流程。

**排查：** 先按 §8.2 对照配置：RF=3、`min.insync.replicas=2`、`acks=all` 下，可写条件是 ISR ≥ 2，即 RF − min = 1 台——0 台坏（ISR=3）可写，1 台坏（ISR=2）可写，2 台坏（ISR=1）写直接被拒绝，不是降级成 `acks=1`、不是悄悄少写一份。拒写时生产者报 `NotEnoughReplicas` 或 `NotEnoughReplicasAfterAppend`（§8.2、§8.5）。再算这条底线的代价，按 §8.2：若每台 broker 独立宕机概率 p=1%，写被拒概率 = P(3 副本中 ≥2 台同时坏) ≈ 0.0298%；对照组 `min.insync.replicas=1` 时只有 3 台全坏才拒写，概率约 0.0001%。`min=2` 换来的是一次“宁可拒写也不假成功”的底线，代价是可用性从 99.9999% 量级降到约 99.97% 量级（仍按独立宕机假设，真实机房里同机架/同批次故障会让相关性推高这个数）。最后核对组合语义（§8.2）：与 `unclean.leader.election.enable=false` 组合后是分层的——ISR ≥ 2 时可写；ISR=1 时拒写但数据还在；若连最后一个 ISR 成员也宕机，分区暂时无 leader、不可写，但已确认的数据不会被一个落后的副本“复活”后截断丢掉。

**结论：** 结论复用原文 §7 与 §8.5：生产设 `unclean.leader.election.enable=false`，宁可短暂不可用也不丢数据；`min.insync.replicas` 至少 2，与 `acks=all` 配套；ISR=1 时写被拒绝是预期行为，调用方必须按失败处理（记失败表/告警），不能当成“已发送”继续走流程。把 `unclean.leader.election.enable` 改成 true 能恢复可用性，代价是落后副本当选后会丢掉它没同步到的已确认数据（§8.2），这笔账要在改之前先算清。

## 小技巧与冷知识

- 【冷知识】Kafka 3.0 起（KIP-679），新生产者的默认值已经是“安全组合”：`enable.idempotence=true`、`acks=all`、`retries=Integer.MAX_VALUE`、`max.in.flight.requests.per.connection=5`。原文第 2、3 节逐项配的那些参数，在 4.x 上很多只是把默认值写明。但显式写仍有价值：一旦配了冲突参数（比如 `acks=1`）而又没显式开启幂等，幂等会被静默关掉，不会报错提醒你。
- 【小技巧】调超时要成对调：官方文档要求 `delivery.timeout.ms` 应当大于等于 `request.timeout.ms` 与 `linger.ms` 之和（默认值分别是 120000、30000、0）。只调大 `delivery.timeout.ms` 而不动 `request.timeout.ms`，单次请求照样 30 秒就超时，重试预算等于没加够；反过来 `request.timeout.ms` 接近 `delivery.timeout.ms` 时，一次超时就几乎耗尽整条消息的重试预算。
- 【冷知识】Kafka 4.0 把 `linger.ms` 的默认值从 0 改成了 5：发送前多等 5 毫秒攒批，批次更大、请求更少，多数场景下延迟不升反降。原文没提这个参数，但它是“异步攒批”真正的节拍器；把 `linger.ms` 设得很大（如几百毫秒）之前，先确认业务能不能接受这段固定等待。
- 【小技巧】回调里拿到失败，不等于消息没写入：`delivery.timeout.ms` 超时、确认在路上丢了，消息都可能已经落盘，回调给你的其实是“结果未知”，而不是“肯定没发”。所以失败兜底不能无脑重发整条业务消息，要先靠业务幂等键或去重表判断这条是不是已经写进去了，否则超时重试本身就会造重复。
- 【冷知识】`acks=all` 里的“all”只是 ISR 全体，不是全部副本：掉出 ISR 的副本不参与确认。ISR 收缩时 `acks=all` 的实际耐久性会下降，这正是 `min.insync.replicas` 必须 ≥2 的原因——它卡的是“至少几个同步中的副本确认”，而不是副本总数。
- 【小技巧】幂等生产者防得住客户端重试，防不住应用层重发：broker 去重只认 PID + 分区序列号，客户端内部重试携带同一序列号才会被识别；业务代码自己重新 `send()` 一次是新的序列号，broker 会当成两条不同消息照单全收。回调失败后想重发，走失败表 + 幂等键的业务兜底，别在应用层再调一次 `send()`。
- 【冷知识】事务生产者重启有“围栏”机制：同一 `transactional.id` 重启后，新实例的 epoch 会加 1，旧实例如果没死透、还在写，事务协调器会用 `ProducerFencedException` 把它挡下来，避免两个实例同时写。这就是 `transactional.id` 必须稳定的深层原因——它不只是个名字，还是区分“新旧 incarnation”的身份。
- 【小技巧】退出前别只调无参 `close()`：无参关闭会一直等缓冲区排空，broker 挂了或网络断了时可能长时间卡住、关不掉进程。生产代码用带超时的 `close(Duration)`，超时后还没发完的消息按失败处理、记失败表兜底，而不是让关机流程无限等下去。
- 【冷知识】`read_committed` 消费者跳过已回滚的事务时，位点照样推进：abort 的消息仍占 offset，消费者直接跳过、offset 继续前进。所以“消费位点”和“可见消息数”对不上是正常的，排查“丢消息”时先看是不是回滚事务留下的空洞，别一上来就怀疑生产者丢了数据。
- 【小技巧】`acks=0` 时 `retries` 根本不生效：官方文档写明，`acks=0` 下生产者收不到任何失败信号、不知道消息有没有到 broker，重试无从谈起，回调里拿到的 offset 恒为 -1。`acks=0` 不是“快一点的可靠发送”，而是彻底放弃确认，别把它和重试、幂等搭配着配。
- 【小技巧】无 key 时默认分区器是粘性（sticky）的：同一批次的消息粘在同一个分区里攒批，批次之间再轮换分区。原文说“不需要保序就别设 key，让消息打散换吞吐”，sticky 分区器正是这个行为的实现——既攒批省请求，又不会把所有无 key 消息堆到同一个分区。
- 【冷知识】`max.block.ms` 默认 60 秒，是 `send()` 的阻塞上限：缓冲区满或元数据不可用时，`send()` 最多阻塞 60 秒，之后抛异常。原文第 6 节说缓冲区打满是背压信号，这个 60 秒就是背压变成显性异常的时刻；调大 `buffer.memory` 之前，先确认这 60 秒里 broker 与网络是不是真的有问题。

## 面试与自测

1. `acks=all` 单独开为什么还不够？“不丢”的三件套是什么？
2. 幂等生产者解决什么重复、管不了什么重复？开启后对配置有什么硬约束？
3. Kafka 事务消息和 RocketMQ 事务消息解决的是同一个问题吗？消费者侧要配什么才看不到回滚的消息？

4. 在 `acks=all`、`min.insync.replicas=2`、RF=3 的配置下，坏 1 台 broker 还能写吗？坏 2 台呢？如果把 `linger.ms` 从 5 ms 调到 50 ms，单条消息延迟与吞吐会怎么变？用本节的数字说明。

### 参考答案

1. 还不够，必须和 broker 侧参数配套：`min.insync.replicas`（≥2），ISR 少于这个数时直接拒绝写入，宁可失败也不假成功；再加 `unclean.leader.election.enable=false`，非 ISR 副本不许当选 leader；三件套齐了才叫“不丢”。代价是延迟，等多个副本确认必然比 `acks=1` 慢。
2. 解决的是单生产者、单会话内的重试重复：broker 给每个生产者分配 PID，并对每个分区维护发送序列号，重试携带同一序列号，broker 识别出重复批次直接丢弃。生产者重启换了新 PID，序列号体系重来，跨会话的重复它管不了，只能靠事务或业务幂等兜底。硬约束：开启后要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection ≤ 5`，配置不满足直接报错。
3. 不是同一个问题：Kafka 事务解决跨分区原子写 + 消费位点与产出消息的原子性（consume-transform-produce 链路的 exactly-once 就靠它）；RocketMQ 是 half message + 事务回查，解决“本地事务与发消息一致”，别混着选型。消费者侧要配 `isolation.level=read_committed` 才看不到已回滚的事务消息，默认 `read_uncommitted` 等于没隔离。

4. 坏 1 台还能写：ISR 从 3 掉到 2，仍满足 `min.insync.replicas=2`，写继续成功；坏 2 台不能写：ISR 只剩 1，小于 2，生产者直接报 `NotEnoughReplicas` 被拒绝，不是降级写。`linger.ms` 从 5 ms 调到 50 ms：低到达率（如 100 条/秒）下每批本来就只有约 1 条，请求数不变，单条延迟上限白加 45 ms；高到达率（如 10000 条/秒）下每批早已攒满 16 条，请求数也不变，同样只加延迟；只有中等到达率（如 1000 条/秒）附近，每批能从约 5 条推向 16 条、请求数从 200 次/秒降到约 63 次/秒，才算拿延迟换到了吞吐。

## 9. 关联知识

### 前置知识

- [Kafka 消息队列](消息队列/Kafka-消息队列.md)：本篇从该总览篇拆分，acks、分区 key 与顺序性的模型定义先见该篇，本文 §1、§5 引用其分区 key 一节。
- [Kafka 消费者组与 Rebalance](消息队列/Kafka-消费者组与Rebalance.md)：消费端配套，本文 §4 事务消息中 `sendOffsetsToTransaction()` 把消费位点纳入同一事务，位点语义先见该篇。
- [消息可靠性](消息队列/消息可靠性.md)：三档投递语义的边界与选型清单，本文 §4、§7 的 exactly-once 与“至少一次 + 消费端幂等”选型先见该篇。

- 总览与选型：[Kafka 消息队列](消息队列/Kafka-消息队列.md)
- 消费端配套：[Kafka 消费者组与 Rebalance](消息队列/Kafka-消费者组与Rebalance.md)
- 三档投递语义的边界与选型清单：[消息可靠性](消息队列/消息可靠性.md)

## 深化补充一（2026-12-22）

### 基础知识补充

本节看生产者重试为什么会产生重复消息。生活类比寄快递：你把包裹交给驿站，驿站没回确认，你以为丢了又寄一份，结果两份都到。Kafka 生产者发消息后等 broker 确认，网络抖动时确认丢失，生产者重试，broker 可能已写入第一份，于是同一条消息在分区里出现两次。开启幂等生产者后，每条消息带生产者 ID 与递增序号，broker 按序号去重：序号已见过就丢弃重复。逐步看序号：生产者发序号 41、42、43，42 的确认丢失后重发 42，broker 发现 42 已存，直接返回成功但不重复写入，重复被挡在门外。

```mermaid
flowchart TD
    A[生产者发送带序号] --> B[broker写入并记序号]
    B --> C{确认到达吗}
    C -->|到达| D[继续下一条]
    C -->|丢失| E[生产者重发同序号]
    E --> F[broker识别重复丢弃]
    F --> D
```

### 深化知识

**账一：acks 的可靠性与延迟账。** acks 等于 0 不等确认，延迟最低但 broker 宕机即丢；acks 等于 1 只等 leader 写入，leader 宕机且未同步副本时丢；acks 等于 all 等全部同步副本确认，配合 min.insync.replicas 等于 2，单机宕机不丢，代价是延迟多一个副本同步往返，跨机房时可达数十毫秒。吞吐靠批量与流水线补，延迟账要单独算。

**账二：重复概率的量级。** 假设确认丢失概率千分之一，每天发 1000 万条，重试产生的重复约 1 万条每天。没有幂等与消费端去重，下游计数、扣款类逻辑每天被污染上万次；幂等生产者把这笔账在写入侧清零，但只覆盖单个生产者会话内的单分区去重，跨会话与跨分区仍需业务唯一键兜底。

**反例边界：** 幂等不等于事务：多分区原子写入要开事务生产者；生产者重启后 ID 变化，旧序号作废，重启前未确认的消息仍可能重复。

复算代码（标准库 only）：

```python
daily = 10000000
loss_rate = 0.001
dups = daily * loss_rate
print('每日消息', daily, '预期重复', int(dups))
seq_seen = {41, 42, 43}
print('重发42是否重复', 42 in seq_seen)
```

### 延伸知识

- 与[消息可靠性](消息队列/消息可靠性.md)衔接：生产、存储、消费三段可靠性要拼成完整链路。
- 与[Kafka-消息队列](消息队列/Kafka-消息队列.md)衔接：分区与副本是 acks 语义的载体。

### 小技巧与冷知识

- enable.idempotence 开启后 acks 自动变 all、重试自动开，手动改回去会被校验拦下。
- 消费端去重表要带过期清理，否则唯一键表无限膨胀反成瓶颈。

### 面试与自测（新增1问）

1. 幂等生产者靠什么识别重复消息，边界在哪？

参考答案：靠生产者 ID 加单分区递增序号，broker 记录已见序号丢弃重发；边界是只覆盖单会话单分区，跨会话与多分区原子性需业务键或事务。
