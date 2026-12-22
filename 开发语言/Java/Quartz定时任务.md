---
知识点: Quartz 定时任务
层级: 进阶
适用版本: Quartz 2.3 / Spring Boot 2.7.3
更新日期: 2026-12-22
关联:
  - Spring-Boot
  - 线程池
  - Flowable
标签:
  - Java
  - 实践
  - 定时任务
---

# Quartz 定时任务

## 1. 核心概念

Quartz 是 Java 生态最老牌的任务调度框架，解决 `@Scheduled` 解决不了的三件事：**任务持久化**（重启不丢）、**集群防重复**（多节点只跑一份）、**运行时动态增删改任务**。神农 e 贷法人版的对账、报表、催办提醒这类业务定时任务就属于这一档。

三个核心角色，关系必须分清：

下图是 Quartz 四个角色的关系：Scheduler 统一驱动，JobDetail 可被多个 Trigger 引用，一个 Trigger 只绑一个 JobDetail。

```mermaid
flowchart LR
    S[Scheduler 调度器] --> J[JobDetail 任务定义]
    S --> T[Trigger 触发规则]
    J --> Job[Job 任务逻辑 execute]
    T --> J
```

| 角色 | 是什么 | 关键点 |
| --- | --- | --- |
| `Job` | 任务逻辑，只写一个 `execute` 方法 | 每次触发都新建实例，按无状态写 |
| `JobDetail` | 任务定义：绑哪个 Job、身份（name/group）、参数 | 可被多个 Trigger 引用 |
| `Trigger` | 触发规则：何时跑、重复策略、错过怎么办 | 只绑一个 JobDetail |
| `Scheduler` | 调度器：注册 JobDetail + Trigger 统一驱动 | 应用内一般单例 |

- 参数传递走 `JobDataMap`：JobDetail 和 Trigger 各有一份，取值时 Trigger 的覆盖 JobDetail 的；`JobExecutionContext.getMergedJobDataMap()` 拿合并结果。
- 身份 = name + group，二者组合唯一，动态管理任务全靠它寻址。

## 2. 基础用法

```java
public class ReconcileJob implements Job {
    @Override
    public void execute(JobExecutionContext ctx) {
        String bankCode = ctx.getMergedJobDataMap().getString("bankCode");
        // 对账逻辑……
    }
}

JobDetail job = JobBuilder.newJob(ReconcileJob.class)
        .withIdentity("reconcile", "bank")
        .usingJobData("bankCode", "ABC")
        .storeDurably()
        .build();
Trigger trigger = TriggerBuilder.newTrigger()
        .withIdentity("reconcileTrigger", "bank")
        .startNow()
        .withSchedule(CronScheduleBuilder.cronSchedule("0 30 2 * * ?"))
        .build();
scheduler.scheduleJob(job, trigger);
```

### Cron 表达式：和 Linux cron 不是一回事

- Quartz 是 **6 或 7 段**：`秒 分 时 日 月 周 [年]`，秒打头；Linux 的五段写法直接贴过来必报错。
- `?` 只能用在「日」和「周」两位，表示「不指定」——这两位互斥，一位给了具体值另一位就写 `?`，这是新手第一大错点。
- 特殊符号：`L` 月末/周内最后一天，`W` 最近工作日，`#` 第几个星期几（如 `6#3` 每月第三个周五）。

| 表达式 | 含义 |
| --- | --- |
| `0 0 9 * * ?` | 每天 9:00 |
| `0 0/15 * * * ?` | 每 15 分钟 |
| `0 0 2 ? * MON-FRI` | 工作日凌晨 2:00 |
| `0 0 23 L * ?` | 每月最后一天 23:00 |

## 3. Spring Boot 集成与注入坑

- 引入 `spring-boot-starter-quartz`，Boot 自动装配 `Scheduler`，JobDetail/Trigger 注册为 Bean 即可生效；`spring.quartz.job-store-type` 选 `memory`（默认）或 `jdbc`，jdbc 模式 Boot 可自动建表（`spring.quartz.jdbc.initialize-schema`，生产建议手动执行官方 DDL 并管控版本）。
- **经典空指针坑**：Quartz 默认用反射自己 `new` Job 实例，不经过 Spring 容器，Job 里的 `@Autowired` 全是 null。解法是自定义 JobFactory 让创建走 Spring：

```java
@Component
public class SpringJobFactory extends AdaptableJobFactory {
    @Autowired private AutowireCapableBeanFactory beanFactory;
    @Override
    protected Object createJobInstance(TriggerFiredBundle bundle) throws Exception {
        Object job = super.createJobInstance(bundle);
        beanFactory.autowireBean(job);
        return job;
    }
}
// 配置类里 schedulerFactoryBean.setJobFactory(springJobFactory)
```

- Boot 2.7 用 `QuartzProperties` + 自定义 `SchedulerFactoryBeanCustomizer` 挂 JobFactory 是更顺手的写法，本质同上。

## 4. 集群与持久化

下图是 Quartz 集群防重复的流程：多节点连同一个库，触发前抢 QRTZ_LOCKS 行锁，抢到的才执行。

```mermaid
flowchart LR
    A[多节点连同一个库] --> B[isClustered true]
    B --> C[触发前抢 QRTZ_LOCKS 行锁]
    C --> D[抢到才执行 同一时刻只一个节点执行]
```

- JDBC JobStore 把触发器状态存进 `QRTZ_*` 系列表（11 张），多节点连同一个库、`org.quartz.jobStore.isClustered=true` 即成集群。
- 防重复原理：节点触发前要抢 `QRTZ_LOCKS` 里的行锁，抢到的才执行——所以集群是**抢占式单跑**，不是负载均衡分片：同一 Trigger 同一时刻只有一个节点执行，想并行分片得自己按数据范围拆多个 JobDetail。
- 集群节点时钟必须同步，时钟漂移会造成重复触发或错过触发，NTP 是前置条件（与链路追踪对时钟的要求同理）。
- 持久化用 OceanBase（MySQL 模式）存 `QRTZ_*` 表没有障碍，按普通 InnoDB 兼容表对待即可，表前缀可通过 `spring.quartz.properties.org.quartz.jobStore.tablePrefix` 修改。

## 5. Misfire：错过触发怎么办

下图是 CronTrigger 三种 misfire 策略的取舍：补一次、不补、错过几次补几次。

```mermaid
flowchart TD
    M[错过触发 超过 60 秒才算 misfire] --> F[FIRE_ONCE_NOW 立刻补跑一次]
    M --> D[DO_NOTHING 不补 等下个周期]
    M --> I[IGNORE_MISFIRE_POLICY 错过几次补几次]
    F --> F1[报表 对账 漏了要补但只补一次]
    D --> D1[催办提醒 状态同步 补跑反而重复打扰]
    I --> I1[慎用 停机一周能补跑上百次]
```

任务该跑时没跑上（应用停机、线程池被长任务占满、暂停太久）即 misfire，超过 `org.quartz.jobStore.misfireThreshold`（默认 60 秒）才算数。CronTrigger 的策略：

| 策略 | 行为 | 用法 |
| --- | --- | --- |
| `FIRE_ONCE_NOW` | 立刻补跑一次，之后按原计划 | 报表、对账：漏了要补，但只补一次 |
| `DO_NOTHING` | 不补，等下个周期 | 催办提醒、状态同步：补跑反而重复打扰 |
| `IGNORE_MISFIRE_POLICY` | 错过几次补几次 | 慎用，停机一周能瞬间补跑上百次打爆下游 |

- Boot 里配置：`CronScheduleBuilder.cronSchedule(expr).withMisfireHandlingInstructionDoNothing()`，别用默认 smart policy 蒙——smart policy 对 Cron 触发器等价于 FIRE_ONCE_NOW，不一定是你想要的。

## 6. 并发控制注解

- `@DisallowConcurrentExecution`（标在 Job 类上）：上一次没跑完，下一次触发排队等待而不是并发再起一个。对账、批处理必备，否则慢任务会自己压死自己。
- `@PersistJobDataAfterExecution`：把 execute 里对 JobDataMap 的修改写回（常与上一个注解搭配做计数器/游标推进）；不加则每次都是初始值。
- 长任务还会占满 Quartz 自己的工作线程池（`org.quartz.threadPool.threadCount`，Quartz 默认为 10）：线程被长任务占光后其他任务全部迟到并触发 misfire。长耗时任务要么调大线程数，要么任务里只做「投递」动作，把重活丢给业务线程池异步执行，见 [线程池](开发语言/Java/并发/线程池.md)。

## 7. 与 @Scheduled 的取舍

| 维度 | Spring `@Scheduled` | Quartz |
| --- | --- | --- |
| 上手成本 | 一个注解 | 依赖 + 配置 + 建表（jdbc 模式） |
| 持久化 | 无 | JDBC 存储，状态可查可恢复 |
| 集群 | 每节点各跑一份（需另配 ShedLock 防重） | 原生集群单跑 |
| 动态修改 | 改代码重启 | API/DB 增删改、暂停恢复 |
| 失败补偿 | 无 | misfire 策略 |

- 选型口径：单机、无状态、漏跑无所谓的任务用 `@Scheduled`；涉及资金、要审计、要集群、要运营侧可管理，一律 Quartz。中间地带（集群防重但不需要持久化）可以 `@Scheduled` + ShedLock，别为了防重硬上全套 Quartz。
- 与 Flowable 分工：Flowable 流程里的定时事件（边界定时器、延时节点）归 Flowable 自己的 Job 执行器管，**不要**再用 Quartz 去驱动流程；Quartz 只管流程之外的业务定时任务。两者共存时各自独立，别混表、别互相调用调度 API。见 [Flowable](工程实践/Flowable.md)。

## 8. 疑难杂症

- **任务在集群里重复执行**：先查 `isClustered` 是否真开启（共用库但没开集群 = 每节点独立调度，必重复）；再查是否有两套应用连了同一个库各自调度。
- **表达式对但就是不跑**：按顺序查——Trigger 被 pause、身份 group 写错、cron「日/周」两位同时给了具体值、时区不是 Asia/Shanghai（容器默认 UTC 让「凌晨 2 点」变北京时间 10 点）。时区在 Trigger 上显式 `inTimeZone(TimeZone.getTimeZone("Asia/Shanghai"))` 或统一 JVM 时区，别靠部署环境碰运气。
- **重启后任务消失**：memory JobStore 的必然结果，要么换 jdbc，要么靠启动时代码注册并保证幂等。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新 API，不补新数字，数字一律复用 §9 已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### Job / JobDetail / Trigger / Scheduler：为什么定义与触发要分开

本节只综合原文 §1 与 §10 参考答案的结论。四个角色分工不同：`Job` 是任务逻辑，只写一个 `execute` 方法，每次触发都新建实例，按无状态写；`JobDetail` 是任务定义，绑哪个 Job、身份（name + group）、参数；`Trigger` 是触发规则，何时跑、重复策略、错过怎么办，只绑一个 JobDetail；`Scheduler` 是调度器，注册 JobDetail + Trigger 统一驱动，应用内一般单例。分开后同一个 JobDetail 可被多个 Trigger 以不同时间规则引用，也便于按 name + group 寻址做动态增删改。参数传递走 `JobDataMap`：JobDetail 和 Trigger 各有一份，取值时 Trigger 的覆盖 JobDetail 的，`JobExecutionContext.getMergedJobDataMap()` 拿合并结果。身份 = name + group，二者组合唯一，动态管理任务全靠它寻址；`withIdentity("reconcile")` 只写名字不写 group 时，group 默认是 `"DEFAULT"`，所有没显式分组的 Job 和 Trigger 都落在同一个默认组里，不同业务的任务最好显式分组，别都挤在 DEFAULT 里。

### 集群防重复：抢锁单跑，不是分片

本节只综合原文 §4 与 §10 参考答案的结论。JDBC JobStore 把触发器状态存进 `QRTZ_*` 系列表（11 张），多节点连同一个库、`org.quartz.jobStore.isClustered=true` 即成集群。防重复原理是抢锁：节点触发前要抢 `QRTZ_LOCKS` 里的行锁，抢到的才执行——所以集群是抢占式单跑，不是负载均衡分片：同一 Trigger 同一时刻只有一个节点执行，想并行分片得自己按数据范围拆多个 JobDetail。集群节点之间靠 `clusterCheckinInterval` 互相“报到”，默认 7500 毫秒：每个节点每隔这段时间往 `QRTZ_SCHEDULER_STATE` 表写一次心跳，超过间隔没报到的节点会被其他节点判定为挂了，它手里正在跑的任务会被接管重跑。集群节点时钟必须同步，时钟漂移会造成重复触发或错过触发，NTP 是前置条件。持久化用 OceanBase（MySQL 模式）存 `QRTZ_*` 表没有障碍，按普通 InnoDB 兼容表对待即可。

### misfire 与线程池：错过不是“慢一点”，是直接变错过

本节只综合原文 §5、§6 与 §9 的结论。任务该跑时没跑上（应用停机、线程池被长任务占满、暂停太久）即 misfire，超过 `org.quartz.jobStore.misfireThreshold`（默认 60 秒）才算数；停机不足 60 秒、重启后在阈值内赶上的不算错过。CronTrigger 的三条策略分工不同：`FIRE_ONCE_NOW` 立刻补跑一次、之后按原计划，适合报表、对账这类漏了要补、但只补一次的任务；`DO_NOTHING` 不补、等下个周期，适合催办提醒、状态同步这类补跑反而重复打扰的任务；`IGNORE_MISFIRE_POLICY` 错过几次补几次，慎用，停机一周能瞬间补跑上百次打爆下游。Cron 触发器的默认 smart policy 等价于 FIRE_ONCE_NOW，不要蒙着用。线程池那头是另一条线：Quartz jar 内置的默认 `quartz.properties` 配的是 10，Spring Boot 不显式配置时走的就是这份内置默认值，实效 10 个工作线程；用 Little 定律估算可持续吞吐——并发数 = 到达速率 × 平均耗时，池子满载时到达速率上限 = 线程数 ÷ 平均耗时：10 线程、任务平均耗时 30 秒时上限约 20 次/分钟，60 秒时约 10 次/分钟，5 分钟时约 2 次/分钟。排队超过 60 秒就会触及 misfire 阈值：线程池满不是“慢一点”，而是直接让排队的触发变成错过。长任务要么调大线程数，要么只做投递、把重活丢给业务线程池（§6）。

### 并发控制：@DisallowConcurrentExecution 防的是自压

本节只综合原文 §6 与 §10 参考答案的结论。`@DisallowConcurrentExecution` 标在 Job 类上：上一次没跑完，下一次触发排队等待而不是并发再起一个。对账、批处理必备，否则慢任务会自己压死自己。它的作用域只在同一 JobDetail 维度、依赖调度器生效；分布式锁防重是跨系统的，不依赖同一调度器、能覆盖多系统重复执行的场景，两者不要混用。`@PersistJobDataAfterExecution` 把 execute 里对 JobDataMap 的修改写回，常与上一个注解搭配做计数器/游标推进；不加则每次都是初始值。长任务还会占满 Quartz 自己的工作线程池（默认 10 线程）：线程被长任务占光后其他任务全部迟到并触发 misfire。Little 定律算的是稳态均值，要求到达均匀、耗时稳定；突发同时触发或耗时长尾都会让实际排队比均值长，`@DisallowConcurrentExecution` 的排队还会再叠加一层等待（§9 边界条件）。

## 9. 调度体量定量：触发次数、线程池与错过量算一算

本节只做定量换算，不重复第 5、6 节的定性结论：先把触发次数、线程占用、错过次数、表行数换算成具体数字，再决定线程数配多少、misfire 策略选哪个。下面数字按一年 365 天算，默认值以 Quartz 2.3 官方文档为准。

### 触发频率：一年跑多少次

一年触发次数 = 每天触发次数 × 365，cron 表达式定下来，这个数就是确定的：

| 触发间隔 | 每天次数 | 一年次数 |
| --- | --- | --- |
| 每分钟 | 1,440 | 525,600 |
| 每 5 分钟 | 288 | 105,120 |
| 每 15 分钟 | 96 | 35,040 |
| 每 30 分钟 | 48 | 17,520 |
| 每小时 | 24 | 8,760 |
| 每天 1 次 | 1 | 365 |

读法：每 5 分钟跑一次的任务一年触发约 10.5 万次，每分钟跑一次则是一年约 52.6 万次——频率翻 5 倍，总量也翻 5 倍。评估量级时先看这个数：每天 1 次的报表任务一年才 365 次，谈不上体量压力；每分钟跑的任务一年 52 万多次触发，每次执行哪怕只多 1 秒，一年就多出约 146 小时的线程占用。

### 线程池：10 个线程能扛多少并发

默认口径：官方配置参考表把 `org.quartz.threadPool.threadCount` 列为必填项（表内默认值 -1），Quartz jar 内置的默认 `quartz.properties` 配的是 10；Spring Boot 不显式配置时走的就是这份内置默认值，实效 10 个工作线程。也就是说，默认状态下同一时刻最多 10 个任务在跑，第 11 个触发只能排队。

用 Little 定律估算可持续吞吐：并发数 = 到达速率 × 平均耗时，池子满载时到达速率上限 = 线程数 ÷ 平均耗时。按默认 10 线程：

| 任务平均耗时 | 可持续上限（次/分钟） |
| --- | --- |
| 30 秒 | 20 |
| 60 秒 | 10 |
| 5 分钟 | 2 |

【算例 1】每 5 分钟触发一次的任务，一年约 10.5 万次（288 × 365 = 105,120）；每分钟触发一次则一年约 52.6 万次（1,440 × 365 = 525,600），是前者的 5 倍。

【算例 2】20 个平均耗时 30 秒的任务在同一时刻触发：前 10 个占用全部线程跑 0–30 秒，后 10 个排队等 30 秒才启动，全部跑完要 60 秒；如果 10 个任务平均耗时 5 分钟同时启动，整池被占满 5 分钟，这期间任何新触发都要排队等满 5 分钟。

排队超过 60 秒就会触及下一节的 misfire 阈值：线程池满不是“慢一点”，而是直接让排队的触发变成错过。长任务要么调大线程数，要么只做投递、把重活丢给业务线程池（见第 6 节）。

### 错过量：停机多久、漏多少次

错过次数 = 停机时长 ÷ 触发间隔（向下取整）；只有延迟超过 `misfireThreshold` 默认 60 秒的才算 misfire，60 秒内赶上的不算：

| 停机时长 | 每 1 分钟触发 | 每 5 分钟触发 | 每 15 分钟触发 | 每天 1 次 |
| --- | --- | --- | --- | --- |
| 30 分钟 | 30 | 6 | 2 | 0 或 1 |
| 1 小时 | 60 | 12 | 4 | 0 或 1 |
| 7 天 | 10,080 | 2,016 | 672 | 7 |

【算例 3】停机 1 小时，每 5 分钟触发的任务错过 12 次（60 ÷ 5）；停机 7 天，每 15 分钟触发的任务错过 672 次（10,080 ÷ 15），每天 1 次的任务只错过 7 次。

补跑量取决于策略：`IGNORE_MISFIRE_POLICY` 是错过几次补几次，停机 7 天的每 15 分钟任务重启后要补跑 672 次，瞬间打爆下游的风险就来自这里；`FIRE_ONCE_NOW` 只补 1 次；`DO_NOTHING` 补 0 次，等下个周期。停机不足 60 秒则一次都不算错过，重启后在阈值内正常触发。

### 持久化体量：多少任务、多少行

JDBC 模式下定义类数据按“一个实体一行”落表：每个 JobDetail 在 `QRTZ_JOB_DETAILS` 占 1 行，每个 Trigger 在 `QRTZ_TRIGGERS` 占 1 行，再按类型在 `QRTZ_CRON_TRIGGERS` 或 `QRTZ_SIMPLE_TRIGGERS` 各占 1 行。

【算例 4】50 个 JobDetail、80 个 Trigger（60 个 cron + 20 个 simple）：`QRTZ_JOB_DETAILS` 50 行、`QRTZ_TRIGGERS` 80 行、`QRTZ_CRON_TRIGGERS` 60 行、`QRTZ_SIMPLE_TRIGGERS` 20 行，定义类行数合计 210 行。

其余表不随任务数线性增长：`QRTZ_FIRED_TRIGGERS` 只存进行中的触发，行数上限约等于同一时刻在跑的任务数（默认池 10 线程，正常不超过 10 行）；`QRTZ_SCHEDULER_STATE` 每节点 1 行；`QRTZ_LOCKS` 只有固定少量锁行。行数换算只管定义类表，`JobDataMap` 里塞大对象不增加行数、只撑大单行体积（估算口径、生产值以实测为准）。

### 边界条件

- 年触发量按 365 天算：闰年每日任务 366 次、每分钟任务一年 527,040 次（多 1,440 次）；`Asia/Shanghai` 无夏令时，时区切换不影响次数，跨夏令时地区会多减一次。
- Little 定律算的是稳态均值，要求到达均匀、耗时稳定；突发同时触发或耗时长尾都会让实际排队比均值长，`@DisallowConcurrentExecution` 的排队还会再叠加一层等待。
- misfire 只统计超过 60 秒阈值的延迟：停机不足 60 秒、重启后在阈值内赶上的不算错过；补跑量还取决于策略，`DO_NOTHING` 下停机再久补跑也是 0 次。
- 行数换算只覆盖定义类表（`QRTZ_JOB_DETAILS`、`QRTZ_TRIGGERS` 及类型子表）；`QRTZ_FIRED_TRIGGERS` 是瞬时在途量，`QRTZ_SCHEDULER_STATE` 按节点数算，`JobDataMap` 体积与单行大小以实测为准，不套用本节公式。

## 小技巧与冷知识

【小技巧】cron 表达式上线前先用 `CronExpression.isValidExpression(expr)` 静态方法校验一次：它在调度前就能拦住非法表达式，比等 `scheduler.scheduleJob` 抛异常再排查要早。动态录入 cron（运营后台填表达式）的场景必加这道校验，否则一条写错的表达式要到触发时才暴露，中间还可能静默不跑。

【小技巧】`storeDurably()` 不是可有可无的修饰：没加它的 JobDetail 在最后一个 Trigger 被删掉时会被调度器自动清理掉，加了才会留下来等新 Trigger 挂。动态增删 Trigger 的任务一定要配 durable，否则删一次触发器、任务定义就跟着没了，下次想重建还得重新注册 JobDetail。

【小技巧】JDBC 模式下 JobDataMap 里只放 String、数字这类可序列化值：持久化时 JobDataMap 是序列化后存进数据库的，放进一个没实现 `Serializable` 的业务对象，建任务时直接报错。参数能用字符串表达就用字符串，复杂对象只传 ID、执行时再查库，别把对象本身塞进 JobDataMap。

【小技巧】Job 里抛 `JobExecutionException` 可以控制“这次失败后怎么办”：`setRefireImmediately(true)` 让调度器立刻重跑一次，适合偶发失败（如下游短暂抖动）；`setUnscheduleAllTriggers(true)` 则直接把该任务的所有触发器都摘掉，适合“再跑也没用、需要人工介入”的坏数据。直接抛普通 RuntimeException 是没有这些语义的，失败就只记一条日志。

【小技巧】想中途停掉一个正在跑的长任务，Job 要实现 `InterruptableJob` 接口：它多一个 `interrupt()` 方法，调度器调 `scheduler.interrupt(jobKey)` 时会回调它，由你在里面置标志位、让 execute 里的循环尽早退出。普通 Job 没有这个入口，调度器只能等它自己跑完，`pauseJob` 也只能拦住下一次触发、停不掉正在跑的这一次。

【小技巧】应用停机时调 `scheduler.shutdown(true)` 而不是 `shutdown(false)`：传 true 会等正在执行的任务跑完再关，传 false 立刻返回、不管手头的任务。滚动发布、优雅停机走 true 这条路，正在跑的对账任务不会被半路掐断；但要先确认任务有超时兜底，否则一个死循环任务会把停机无限拖住。

【小技巧】“每天 9 点到 17 点、每 15 分钟跑一次”这种带时间窗口的规则，别硬拼 cron：用 `DailyTimeIntervalTrigger`，它天生就是“每天某个时间段内按间隔触发”，再配 `HolidayCalendar` 还能把法定节假日排除掉。cron 写这种窗口要写一串表达式还容易漏边界，专用触发器加日历才是正路。

【小技巧】暂停要分清 `pauseTrigger` 和 `pauseJob` 的范围：前者只停某一个触发器，后者停掉该 Job 下的全部触发器；恢复时 `resumeJob` 会把该 Job 下所有触发器一起恢复，包括你之前单独 pause 的那个。只想临时停某一条触发规则时用 pauseTrigger，想整组停再用 pauseJob，恢复前先确认有没有“本想继续停着”的触发器被顺带恢复了。

【小技巧】关键任务在 JobDetail 上开 `requestRecovery(true)`：节点崩溃时正在跑的任务，调度器恢复后会重新触发一次，相当于给“跑一半就宕机”留了后手。默认是不开的，崩溃时跑一半的任务直接按 misfire 逻辑走，不一定补跑；对账、资金类任务值得显式打开，非关键任务则没必要。

【冷知识】集群节点之间靠 `clusterCheckinInterval` 互相“报到”，默认 7500 毫秒：每个节点每隔这段时间往 `QRTZ_SCHEDULER_STATE` 表写一次心跳，超过间隔没报到的节点会被其他节点判定为挂了，它手里正在跑的任务会被接管重跑。把这个间隔设得太大，故障接管就慢；设得太小，心跳写库本身就成了负担。

【冷知识】`withIdentity("reconcile")` 只写名字不写 group 时，group 默认是 `"DEFAULT"`：`Scheduler.DEFAULT_GROUP` 就是这个字符串，所有没显式分组的 Job 和 Trigger 都落在同一个默认组里。按 name + group 寻址动态管理任务时，不知道这个默认值，查出来的任务可能比预期的多——不同业务的任务最好显式分组，别都挤在 DEFAULT 里。

【冷知识】`SimpleTrigger` 的无限重复用常量 `REPEAT_INDEFINITELY`，它的值就是 -1：`withRepeatCount(SimpleTrigger.REPEAT_INDEFINITELY)` 和直接写 -1 等价，但读代码时常量一眼能看出意图。Quartz 里不少“无限”都是用 -1 表达的，看到 -1 先别当成写错了，对照一下是不是这个常量。

## 实战案例

### 案例一：停机 2 小时重启后，对账任务瞬间补跑把下游打爆了

以下为设计演练示例，非真实生产事故。

**场景**：每 5 分钟触发一次的对账任务，应用停机 2 小时后重启，重启后下游系统瞬间被一波对账请求打满，接口超时、队列积压；停机前一切正常。

**排查**

先按 §9 的错过量算账：错过次数 = 停机时长 ÷ 触发间隔（向下取整），只有延迟超过 `misfireThreshold` 默认 60 秒的才算 misfire。停机 2 小时，每 5 分钟触发的任务错过 120 ÷ 5 = 24 次。再看补跑量取决于策略：`IGNORE_MISFIRE_POLICY` 是错过几次补几次，停机 7 天的每 15 分钟任务重启后要补跑 672 次（10,080 ÷ 15），瞬间打爆下游的风险就来自这里；`FIRE_ONCE_NOW` 只补 1 次；`DO_NOTHING` 补 0 次，等下个周期。本案的 24 次错过，IGNORE 策略会补跑 24 次，DO_NOTHING 补 0 次。再核对线程池能不能接住这波补跑：按 Little 定律，10 线程、任务平均跑 30 秒时上限约 20 次/分钟；20 个平均耗时 30 秒的任务在同一时刻触发，前 10 个占用全部线程跑 0–30 秒，后 10 个排队等 30 秒才启动，全部跑完要 60 秒——排队超过 60 秒就会触及 misfire 阈值，补跑的触发又变成新的错过。

**根因**

misfire 策略选错了：对账任务配了 `IGNORE_MISFIRE_POLICY`，停机 2 小时攒下的 24 次错过在重启后一次性全补跑，补跑本身又把线程池占满、把排队推过 60 秒阈值，错过与补跑互相放大。Cron 触发器的默认 smart policy 等价于 FIRE_ONCE_NOW，不是一定是你想要的，配策略时要显式写清（§5）。

**修复**

对账、报表这类漏了要补、但只补一次的任务改 `FIRE_ONCE_NOW`：立刻补跑一次、之后按原计划。催办提醒、状态同步这类补跑反而重复打扰的任务改 `DO_NOTHING`。`IGNORE_MISFIRE_POLICY` 只在“错过几次必须全补、且下游扛得住突发”的任务上用，停机一周可能瞬间补跑上百次，配之前先按 §9 的表算好补跑量。长任务侧同步整改：要么调大线程数，要么任务里只做“投递”动作，把重活丢给业务线程池异步执行（§6），别让 Quartz 自己的 10 个工作线程被长任务占光。

**复盘**

- 排障顺序：先算错过次数（停机时长 ÷ 触发间隔）→ 再看策略的补跑量（IGNORE 补几次、FIRE_ONCE_NOW 补 1 次、DO_NOTHING 补 0 次）→ 再用 Little 定律算线程池接不接得住；三步的数字全部来自 §9。
- 停机不足 60 秒则一次都不算错过，重启后在阈值内正常触发；补跑量还取决于策略，`DO_NOTHING` 下停机再久补跑也是 0 次。
- 持久化体量的账也要一起算：50 个 JobDetail、80 个 Trigger（60 个 cron + 20 个 simple）时定义类行数合计 210 行；`QRTZ_FIRED_TRIGGERS` 只存进行中的触发，行数上限约等于同一时刻在跑的任务数（默认池 10 线程，正常不超过 10 行）。

### 案例二：集群里同一个对账任务两个节点各跑了一份，账对了两遍

以下为设计演练示例，非真实生产事故。

**场景**：对账任务上了双节点集群，某天发现同一笔账被对了两遍，下游收到重复的对账结果；单节点时从没出过这问题。

**排查**

按 §8 的顺序查：先查 `isClustered` 是否真开启——共用库但没开集群 = 每节点独立调度，必重复；再查是否有两套应用连了同一个库各自调度。集群防重复的原理是抢锁：节点触发前要抢 `QRTZ_LOCKS` 里的行锁，抢到的才执行；没开 `isClustered`，抢锁这一步根本不存在，各节点按自己的调度表各自触发。时钟也要查：集群节点时钟必须同步，时钟漂移会造成重复触发或错过触发，NTP 是前置条件。再查任务身份：身份 = name + group，二者组合唯一；`withIdentity("reconcile")` 只写名字不写 group 时 group 默认是 `"DEFAULT"`，不同业务的任务都挤在 DEFAULT 里，动态管理时查出来的任务可能比预期的多。

**根因**

集群没真正形成：两个节点连了同一个库、但 `isClustered` 没开，等于两套独立的调度器在跑同一份任务定义，抢锁防重从未生效。另一类同根问题是两套应用（比如灰度与正式）连了同一个库各自调度，库是同一个、调度器是两套，同样重复。

**修复**

开集群：多节点连同一个库、`org.quartz.jobStore.isClustered=true`，节点触发前抢 `QRTZ_LOCKS` 行锁，同一 Trigger 同一时刻只有一个节点执行。时钟用 NTP 同步。任务显式分组，别都挤在 DEFAULT 里。想并行分片得自己按数据范围拆多个 JobDetail——集群是抢占式单跑，不是负载均衡分片（§4）。应用停机时调 `scheduler.shutdown(true)` 而不是 `shutdown(false)`：传 true 会等正在执行的任务跑完再关，传 false 立刻返回、不管手头的任务；滚动发布、优雅停机走 true 这条路，正在跑的对账任务不会被半路掐断（小技巧）。关键任务在 JobDetail 上开 `requestRecovery(true)`：节点崩溃时正在跑的任务，调度器恢复后会重新触发一次，相当于给“跑一半就宕机”留了后手（小技巧）。

**复盘**

- 排障顺序：先查 `isClustered` 是否真开启 → 再查是否有两套应用连同一个库 → 再查时钟是否 NTP 同步 → 再查任务身份分组；不要先怀疑业务代码。
- 表达式对但就是不跑时按顺序查：Trigger 被 pause、身份 group 写错、cron「日/周」两位同时给了具体值、时区不是 Asia/Shanghai（容器默认 UTC 让「凌晨 2 点」变北京时间 10 点），时区在 Trigger 上显式 `inTimeZone(TimeZone.getTimeZone("Asia/Shanghai"))` 或统一 JVM 时区（§8）。
- 重启后任务消失是 memory JobStore 的必然结果：要么换 jdbc，要么靠启动时代码注册并保证幂等（§8）。

## 10. 面试与自测

- JobDetail 与 Trigger 为什么要分开？一对多关系怎么理解？
- Quartz 集群如何保证同一任务只跑一个节点？是分片吗？
- misfire 是什么？三种策略分别适合什么任务？
- Job 里注入 Spring Bean 为 null 的原因与解法？
- `@DisallowConcurrentExecution` 解决什么问题？和分布式锁防重有何区别（前者只在同一 JobDetail 维度、依赖调度器，后者跨系统）？

- 一个每 5 分钟触发一次的对账任务，应用停机 2 小时后重启，线程池默认 10 线程、任务平均跑 30 秒：会错过多少次触发？用 `IGNORE_MISFIRE_POLICY` 会补跑多少次？改成 `DO_NOTHING` 呢？按 Little 定律，10 线程每分钟最多能稳定承接多少个 30 秒的任务？

### 参考答案

1. 因为二者职责不同、是一对多关系：JobDetail 是任务定义，绑哪个 Job、身份（name + group）、参数；Trigger 是触发规则，何时跑、重复策略、错过怎么办，只绑一个 JobDetail。分开后同一个 JobDetail 可被多个 Trigger 以不同时间规则引用，也便于按 name + group 寻址做动态增删改。
2. 靠 JDBC JobStore + 集群抢锁保证：多节点连同一个库、开启 org.quartz.jobStore.isClustered=true，节点触发前要抢 QRTZ_LOCKS 里的行锁，抢到的才执行，同一 Trigger 同一时刻只有一个节点执行。这不是分片负载均衡，想并行要自己按数据范围拆多个 JobDetail；集群节点时钟还必须用 NTP 同步，否则会重复或错过触发。
3. misfire 是任务该跑时没跑上（停机、线程池被长任务占满、暂停太久），超过 misfireThreshold（默认 60 秒）才算数。FIRE_ONCE_NOW 立刻补跑一次、之后按原计划，适合报表、对账这类漏了要补、但只补一次的任务；DO_NOTHING 不补、等下个周期，适合催办提醒、状态同步这类补跑反而重复打扰的任务；IGNORE_MISFIRE_POLICY 错过几次补几次，慎用，停机一周可能瞬间补跑上百次打爆下游。注意 Cron 触发器的默认 smart policy 等价于 FIRE_ONCE_NOW，不要蒙着用。
4. 因为 Quartz 默认用反射自己 new Job 实例，不经过 Spring 容器，所以 Job 里的 @Autowired 全是 null。解法是自定义 JobFactory 让创建走 Spring，如继承 AdaptableJobFactory、重写 createJobInstance 后用 AutowireCapableBeanFactory.autowireBean 注入，再挂到 SchedulerFactoryBean 上；Boot 2.7 也可用 QuartzProperties + SchedulerFactoryBeanCustomizer 实现，本质相同。
5. 它解决同一 JobDetail 的并发自压问题：标在 Job 类上后，上一次没跑完、下一次触发排队等待而不是并发再起一个，对账、批处理必备，否则慢任务会自己压死自己。区别在于作用域：它只在同一 JobDetail 维度、依赖调度器生效；分布式锁防重是跨系统的，不依赖同一调度器、能覆盖多系统重复执行的场景。

6. 停机 2 小时，每 5 分钟一次错过 24 次（120÷5）；IGNORE 策略错过几次补几次，补跑 24 次；DO_NOTHING 补 0 次，等下个周期。Little 定律下 10 线程、30 秒任务上限约 20 次/分钟，超过就会排队、进而 misfire。

## 11. 关联知识

### 前置知识

读本篇前建议先有以下基础，括号内是本篇用到它的那一点；路径均已在仓库 tree.json 中核对存在。

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)：自动装配与 starter 机制，quartz starter 的配置入口（§11）。
- [线程池](开发语言/Java/并发/线程池.md)：Quartz 工作线程池与业务线程池的隔离（§11）。
- [Flowable](工程实践/Flowable.md)：流程内定时事件的自有调度，与 Quartz 的分工边界（§11）。
- [Java](开发语言/Java/Java.md)：Java 语言基线，Job 接口与 cron 表达式的写法都以此为底。

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)：自动装配与 starter 机制，quartz starter 的配置入口。
- [线程池](开发语言/Java/并发/线程池.md)：Quartz 工作线程池与业务线程池的隔离。
- [Flowable](工程实践/Flowable.md)：流程内定时事件的自有调度，与 Quartz 的分工边界。

## 深化补充一（2026-12-22）

### 基础知识补充

Quartz 是 Java 生态的任务调度框架：Job 定义做什么，Trigger 定义何时做，Scheduler 负责调度，JobStore 决定状态存内存还是数据库。Cron 表达式按秒分时日月周描述周期，如每天凌晨两点跑对账。集群模式靠数据库锁保证同一任务只被一台机器执行，错过触发有 misfire 策略决定补跑还是跳过。它解决的是可靠调度，不只是定时器。

```mermaid
flowchart TD
    A[定义 Job 任务逻辑] --> B[配置 Trigger 触发规则]
    B --> C[Scheduler 调度中心]
    C --> D{集群抢锁}
    D -->|抢到| E[执行任务]
    D -->|未抢到| F[其他节点跳过]
    E --> G[状态写入 JobStore]
```

### 深化知识

**账一：线程池与任务时长的账。** Quartz 工作线程池默认 10 个线程，任务平均跑 30 秒、每分钟触发 30 个时，并发需求约 15，线程不够任务排队、触发延迟累积。估算公式是触发速率乘平均时长等于所需并发，配线程池前先算这笔账；长任务与短任务混池还会互相拖累，宜拆分调度器。

**账二：集群锁的开销账。** JDBC JobStore 每次触发要查库抢锁，触发间隔 1 秒级时数据库压力与锁竞争明显；内存 JobStore 快但重启丢状态、无集群。秒级高频任务更适合本地调度加分布式锁自理，分钟级可靠任务用 Quartz 集群。

**反例边界：** 任务本身必须幂等：节点执行中途宕机，任务可能被其他节点重跑，不幂等就会重复扣款重复发信。

复算代码（标准库 only）：

```python
rate_per_min = 30; duration_s = 30
need = rate_per_min/60*duration_s
print('所需并发线程约', need)
print('默认10线程利用率', round(need/10,2))
# 每天触发次数估算 每5分钟一次
print('每5分钟一次每天次数', 24*60//5)
```

### 延伸知识

- 与[开发语言/Java/并发/线程池.md](开发语言/Java/并发/线程池.md)衔接：工作线程池大小按并发账配置。
- 与[开发语言/Java/分布式锁实现与选型.md](开发语言/Java/分布式锁实现与选型.md)对照：集群抢锁与自研分布式锁的取舍。
- Spring 的 TaskScheduler 适合轻量场景，Quartz 胜在持久化与集群。

### 小技巧与冷知识

- misfire 策略提前想好：补跑一次还是全部补齐，后果天差地别。
- Job 类每次触发新建实例，状态别存在成员变量里。

### 面试与自测（新增1问）

1. Quartz 集群如何保证任务只执行一次，任务要注意什么？

参考答案：靠数据库行锁抢占触发记录，抢到的节点执行。节点宕机可能重跑，任务必须幂等，并配置 misfire 策略处理错过触发。
