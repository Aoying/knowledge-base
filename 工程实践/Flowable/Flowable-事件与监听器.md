---
知识点: Flowable-事件与监听器
层级: 进阶
适用版本: Flowable 6.7.2
更新日期: 2026-12-22
关联:
  - Flowable
  - 工程实践知识点地图
标签:
  - Java
  - 工作流
  - 原理
  - 实践
---

# Flowable-事件与监听器

> 汇总与全景见 [工程实践/Flowable.md](工程实践/Flowable.md)。监听器是往流程节点上挂钩子的机制：不进主流程代码，在节点生命周期的关键点插入逻辑。

## 两类监听器

| 类型 | 挂载点 | 典型事件 | 入口接口 |
|---|---|---|---|
| 执行监听器 ExecutionListener | 流程、活动、连线 | `start`、`end`；连线上是 `take` | `ExecutionListener.notify(DelegateExecution)` |
| 任务监听器 TaskListener | 用户任务 | `create`、`assignment`、`complete`、`delete`；`all` 表示全部 | `TaskListener.notify(DelegateTask)` |

三种挂法，按推荐度：

```xml
<!-- 1. delegateExpression：Spring Bean，可注入、可测，首选 -->
<userTask id="approve" name="审批">
  <extensionElements>
    <flowable:taskListener event="create" delegateExpression="${auditTaskListener}"/>
  </extensionElements>
</userTask>
<!-- 2. class：全类名，引擎自己 new，不走 Spring 注入 -->
<!-- 3. expression：${bean.method(execution)}，轻量逻辑用 -->
```

```java
@Component("auditTaskListener")
public class AuditTaskListener implements TaskListener {
    public void notify(DelegateTask task) {
        // create 时任务还没落库定型，适合补默认值、改办理人
        task.setVariableLocal("createTime", new Date());
    }
}
```

- 执行顺序：同一事件挂多个监听器时按 XML 声明的先后执行；任务监听器的 `assignment` 在 `create` 之后触发，签收/改派时也会再触发，别在里面写只该跑一次的逻辑。
- 监听器与主流程**同一个事务**：抛异常则当前这次 API 调用整体回滚。想「记日志失败别影响审批」就在监听器内部自己 catch。
- `complete` 事件里结论类数据要写流程变量：任务马上销毁，写任务局部变量会随任务一起没。

## 全局事件监听：盯整个引擎

节点级监听器要逐个图挂；全局视角（审计、监控、告警）用事件监听器，在引擎配置里统一注册：

```java
// 注册：给 Spring 引擎配置加一个 EngineConfigurationConfigurer，把监听器塞进去
cfg -> cfg.setEventListeners(List.of(auditEventListener))

@Component
public class AuditEventListener extends AbstractFlowableEngineEventListener {
    @Override
    protected void processCompleted(FlowableEvent event) { /* 流程结束落审计 */ }
    @Override
    protected void jobExecutionFailure(FlowableEvent event) { /* 作业失败告警 */ }
}
```

- 事件类型在 `FlowableEngineEventType` 里：任务创建/完成、流程启动/结束/取消、作业执行失败等，覆盖绝大多数观测需求。
- `isFailOnException()` 默认 false：全局监听器抛异常默认不打断主流程（与节点监听器相反）。要发外部通知（MQ、HTTP）别在事务里直接发——主流程回滚了通知已发出去是经典不一致；可结合事务生命周期事件等提交后再触发。

## 信号、消息与 trigger：从外部唤醒流程

三种外部刺激作用域不同：trigger 推单个执行，消息绑指定实例，信号全局广播。

```mermaid
flowchart TD
    A[流程停在等待点] --> B{外部刺激}
    B --> C[trigger 单个执行 推过接收任务]
    B --> D[消息 指定实例 先查到在等消息的执行]
    B --> E[信号 全局广播 所有在等该信号的实例一起唤醒]
    D --> F[消息可启动流程 上游来单才建流程]
```

流程停在等待点（接收任务、事件子流程、中间捕获事件）时，靠三类外部刺激推进：

| 方式 | 作用域 | API | 语义 |
|---|---|---|---|
| trigger | 单个执行 | `runtimeService.trigger(executionId)` | 推过接收任务，无数据语义 |
| 消息 | 指定实例 | `runtimeService.messageEventReceived(name, executionId, vars)` | 与实例绑定，先查到在等消息的 executionId |
| 信号 | 全局广播 | `runtimeService.signalEventReceived(name, vars)` | 所有在等该信号的实例一起被唤醒 |

- 接收任务没有代码、没有办理人，是「等外部系统回调」的占位符，回调到了就 `trigger`；查它用 `runtimeService.createExecutionQuery().activityId("waitId")`。
- 信号是广播：同名信号被多个定义订阅时一次全醒，命名带业务域前缀防误触发；只唤醒单个实例用带 executionId 的重载。
- 消息可**启动**流程（消息启动事件）：`startProcessInstanceByMessage(name, businessKey, vars)`，适合「上游来单才建流程」。

## 异步、定时与死信

异步节点落 job 由执行器捞起执行，失败重试 3 次耗尽进死信表，修好后放回重试。

```mermaid
flowchart TD
    A[节点标 async] --> B[落一条 job 到 ACT_RU_JOB]
    B --> C[异步执行器捞起执行]
    C --> D{执行失败}
    D --> E[自动重试 默认 3 次]
    E --> F[耗尽进 ACT_RU_DEADLETTER_JOB]
    F --> G[修好后 moveDeadLetterJobToExecutableJob 放回重试]
```

- 节点标 `flowable:async="true"` 后落一条 job 到 `ACT_RU_JOB`，由异步执行器捞起执行——长耗时调用（外部 HTTP、批量计算）都走异步，别堵办理人的请求线程。
- 定时器同样靠执行器到点触发；执行器没开（`async-executor-activate`）或线程池打满，表现就是「时间到了流程不动」。
- job 抛异常自动重试（默认 3 次），耗尽进 `ACT_RU_DEADLETTER_JOB`。修好后用 `managementService.moveDeadLetterJobToExecutableJob(jobId)` 放回重试，别直接改表。

## 「流程汇总节点」怎么做

Flowable 没有原生的汇总节点元素，「各分支结论汇总到一处再决策」靠组合实现：

1. **网关汇聚 + 执行监听器**：汇聚点后接服务任务，或在汇聚活动的 `start` 执行监听器里读各分支写回的结论变量，汇总后写成流程变量供后续网关分流。各分支结论写进**带分支标识的变量**，别共用一个变量名互相覆盖。
2. **多实例子流程收口**：把「每人审一遍」放进多实例子流程，各实例完成时在任务监听器里往集合型流程变量 append 结论，子流程天然就是汇合点，出来后统一判断。会签比例判断也是这条路。
3. 纪律：汇总逻辑只读变量、只算一次、结果落变量；不要在监听器里再去 complete 别的任务，容易把令牌模型搅乱。

## 常见坑

1. **任务监听器 class 挂法注入失败**：`class` 挂法由引擎反射 new，`@Autowired` 的字段全是 null；要 Spring 注入必须用 `delegateExpression`。
2. **create 监听器里查任务查不到**：`create` 触发时任务还没持久化完，在监听器里用 `taskService.createTaskQuery()` 按 id 查会查不到，直接用入参 `DelegateTask` 本身。
3. **信号误广播**：随手发信号把一堆同名等待实例全唤醒；信号名、消息名按业务域命名并纳入发布检查。
4. **事件监听器里做重活**：全局监听器在引擎线程同步执行，查慢 SQL、调远程接口会拖慢每次任务办理；重活投递到自己的线程池或队列，监听器里只留轻量投递。
5. **异步节点异常被吞**：异步 job 的异常不回到办理人请求里，接口返回成功、流程却死在死信表。上线清单里必须有死信表监控项。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：监听器里注入的 Bean 全是 null

现象：任务监听器用 class 挂法，里面 `@Autowired` 的字段全是 null，一跑就空指针。

排查：class 挂法由引擎反射 new，不走 Spring 注入；要 Spring 注入必须用 `delegateExpression`。三种挂法按推荐度是 delegateExpression（Spring Bean，可注入、可测，首选）、class（全类名，引擎自己 new）、expression（轻量逻辑用）。

结论：改用 `delegateExpression="${auditTaskListener}"`。监听器里的 Spring 依赖用构造器注入，别只留字段注入——字段注入在单测里还得靠反射塞值。

### 案例二：异步节点挂了，接口却返回成功

现象：接口返回成功，流程却死在死信表，办理人完全不知道。

排查：异步 job 的异常不回到办理人请求里；job 抛异常自动重试，默认 3 次，耗尽进 `ACT_RU_DEADLETTER_JOB` 死信表。节点标 `flowable:async="true"` 后落一条 job 到 `ACT_RU_JOB`，由异步执行器捞起执行；执行器没开或线程池打满，表现就是「时间到了流程不动」。

结论：修好后用 `managementService.moveDeadLetterJobToExecutableJob(jobId)` 把它放回重试，别直接改表；放回前先看异常堆栈确认根因已修好，否则放回后立刻又失败进死信；上线清单里必须有死信表监控项。

## 小技巧与冷知识

【小技巧】流程级审计不用逐个节点挂监听器：ExecutionListener 可以直接挂在 `<process>` 元素的 `start` / `end` 上，流程启动和结束时各触发一次，在里面记开始时间、结束时间就能算出整条流程的耗时。节点级监听器只在需要定位“卡在哪一步”时再挂，流程级先搭好审计骨架。

【小技巧】assignment 事件想只通知一次，要自己打标记：`assignment` 在首次分配、签收、改派时都会触发，监听器里不能默认“只跑一次”。做法是在首次触发时用 `task.setVariableLocal("assignedNotified", true)` 打标记，之后再触发先看标记、有标记就跳过；标记用任务局部变量，别用流程变量，免得同流程其他任务互相干扰。

【小技巧】delete 事件是清理现场的钩子，不是业务收尾的钩子：任务被删除（流程实例被取消/终止、任务被 API 删除）时触发 `delete`，适合释放外部占用、删临时文件、注销回调。别把“审批通过”这类业务逻辑放进 delete 里——任务正常走完触发的是 `complete`，不是 `delete`，两条路不要混用。

【冷知识】`take` 事件只能挂在连线上：ExecutionListener 的 `take` 只在 sequence flow 上有效，令牌经过连线时触发；把它挂在活动上不会触发。想在令牌离开某个节点时插逻辑，要么挂连线的 `take`，要么挂活动的 `end`，别在活动上等 `take`。

【小技巧】死信 job 放回重试之前，先看异常堆栈再动手：`managementService.createDeadLetterJobQuery().jobId(jobId).singleResult().getExceptionStacktrace()` 能拿到 job 最后一次失败的堆栈。根因没修就放回，放回后会立刻又失败进死信；先确认堆栈里的根因已修好，再调 `moveDeadLetterJobToExecutableJob`。

【小技巧】监听器不用启动引擎就能单测：ExecutionListener 和 TaskListener 只是普通接口，直接 new 一个监听器、传 mock 的 DelegateExecution / DelegateTask 调 `notify` 就能测逻辑。想测得顺，监听器里的 Spring 依赖用构造器注入，别只留字段注入——字段注入在单测里还得靠反射塞值。

【冷知识】信号启动事件会同时启动多个流程定义：同名信号被多个流程定义订阅时，一次 `signalEventReceived` 会给每个订阅的流程定义各建一个实例；消息启动事件是 `startProcessInstanceByMessage` 指定某一个流程定义。信号名不带流程域前缀时，很容易一次信号多建几个本不该建的实例。

【小技巧】并行多实例收口时，别让各实例往同一个集合变量里 append 结论：两个实例同时完成、同时读写同一个集合变量，可能触发乐观锁冲突，其中一个失败重试。更稳的做法是每个实例写自己编号的变量（如 `conclusion_1`、`conclusion_2`），等子流程收口、令牌回到单线之后再统一汇总成集合。

## 面试与自测

1. 执行监听器和任务监听器的挂载点、典型事件、入口接口各是什么？
2. 节点监听器抛异常和全局事件监听器抛异常，对主流程的影响有什么不同？
3. 异步 job 抛异常后会怎样？耗尽重试进了死信表，正确的恢复办法是什么？
4. 监听器里做重活为什么拖慢办理？信号广播和死信重试的量级怎么估？

### 参考答案

1. 执行监听器挂在流程、活动、连线上，典型事件是 `start`、`end`，连线上是 `take`，入口是 `ExecutionListener.notify(DelegateExecution)`；任务监听器挂在用户任务上，典型事件是 `create`、`assignment`、`complete`、`delete`（`all` 表示全部），入口是 `TaskListener.notify(DelegateTask)`。
2. 节点监听器与主流程在同一个事务里，抛异常则当前这次 API 调用整体回滚，想“记日志失败别影响审批”要在监听器内部自己 catch；全局事件监听器的 `isFailOnException()` 默认是 false，抛异常默认不打断主流程，两者正好相反。
3. job 抛异常会自动重试，默认 3 次，耗尽后进入 `ACT_RU_DEADLETTER_JOB` 死信表。修好后用 `managementService.moveDeadLetterJobToExecutableJob(jobId)` 把它放回重试，别直接改表；另外异步 job 的异常不会回到办理人请求里，接口返回成功、流程却可能死在死信表，所以上线清单里必须有死信表监控项。
4. 节点监听器与主流程同事务、同步执行，耗时直接叠加到办理请求上：基础办理 200ms【假设】时，3 个各 20ms 的监听器把总耗时抬到 260ms（1.30 倍），1 个 300ms 的远程调用监听器直接抬到 500ms（2.50 倍），所以重活只投递不执行。信号是广播语义，同名等待实例有 N 个就唤醒 N 个，各跑 50ms【假设】时 1000 个就是 50 秒的串行推进量。死信概率按单次失败率 p 的三次方估（默认重试 3 次、假设各次独立）：p=0.1 时每千个 job 约 1 个进死信，p=0.5 时约 125 个——根因型失败各次高度相关，实际更接近 p 本身，别拿 p³ 安慰自己。

## 定量：监听器同步耗时、信号广播与死信概率的账

### 口径（先定好，再算账）

以下数字均为量级估算：基础办理耗时、单个监听器耗时、单次失败率都是【假设】，不是神农 e 贷的实测值；结论只看量级与倍数。复算代码在节末，可直接运行核对。

### 账①：监听器耗时是直接叠加在办理请求上的

节点监听器与主流程同事务、同步执行，没有「后台慢慢跑」这回事。设基础办理 200ms【假设】：

| 监听器配置【假设】 | 总耗时 | 倍数 |
| --- | --- | --- |
| 1 个 × 5ms（打标记/写变量） | 205ms | 1.02 倍 |
| 3 个 × 20ms（查字典/拼通知参数） | 260ms | 1.30 倍 |
| 5 个 × 50ms（查业务表） | 450ms | 2.25 倍 |
| 1 个 × 300ms（调远程接口） | 500ms | 2.50 倍 |

读法：监听器个数不是问题，单个耗时才是——1 个远程调用顶 60 个轻量监听器。这就是常见坑第 4 条「重活投递到自己的线程池或队列，监听器里只留轻量投递」的定量版：投递动作本身是毫秒级，执行挪出事务后办理耗时回到 1.0x 量级。

### 账②：信号广播的唤醒量随等待实例数线性涨

信号是广播语义：同名等待实例有 N 个，一次 `signalEventReceived` 就推进 N 个。设每个实例被唤醒后推进一格花 50ms【假设】，串行口径下总量是 10 个 0.5 秒、100 个 5 秒、1000 个 50 秒。实际执行器有线程池并行分摊，但数据库写入总量不变——信号名不带业务域前缀、误广播到上千实例时，压力是实打实的。消息（message）是点对点语义，只唤醒指定实例；「只叫醒一个」的需求用消息不用信号。

### 账③：死信概率——重试只救偶发失败，救不了根因失败

job 默认重试 3 次后进死信。设单次失败率 p、各次独立【假设】，进死信概率是 p³：p=0.1 时 0.001（每千个 job 约 1 个），p=0.3 时 0.027（约 27 个），p=0.5 时 0.125（约 125 个），p=0.9 时 0.729（约 729 个）。

边界条件：独立假设只对偶发失败（网络抖动、瞬时锁冲突）成立。根因型失败（配置错、数据脏、下游接口改了契约）三次重试面对的是同一个根因，高度相关，进死信概率更接近 p 本身而不是 p³。所以死信表监控的价值不在「等它自己好」，而在第一时间暴露根因；放回重试前先看异常堆栈，也是同一道理。

### 账④：异步执行器吞吐上限由线程数除以单 job 耗时决定

执行器线程池是异步节点的总闸门：吞吐上限 = 线程数 / 单 job 耗时。4 线程 × 单 job 2 秒【假设】= 7200 个/小时；8 线程 × 2 秒 = 14400 个/小时；8 线程但单 job 涨到 10 秒，只剩 2880 个/小时；2 线程 × 30 秒的长任务只有 240 个/小时。「时间到了流程不动」排查时先算这笔账：积压 job 数除以吞吐上限就是预计消化时间，消化时间远大于业务时限时，加线程或拆长任务，别只盯着定时器配置。

【小技巧】给监听器设耗时预算而不是个数预算：评审流程定义时逐个问「这个监听器最慢跑多久、会不会调远程」，总和超过办理接口耗时预算的十分之一就把重活投递出去。个数多不可怕，一个 300ms 的远程调用就顶 60 个 5ms 的轻量监听器。

### 复算口径

```python
# 复算口径：本节全部数字由此脚本算出，可直接运行
base = 200  # 基础办理耗时 ms【假设】
for k, ms in [(1, 5), (3, 20), (5, 50), (1, 300)]:
    print(k, ms, base + k * ms, round((base + k * ms) / base, 2))
for n in [10, 100, 1000]:  # 信号唤醒：每个推进 50ms【假设】
    print('signal', n, n * 0.05)
for p in [0.1, 0.3, 0.5, 0.9]:  # 死信概率 p^3（重试 3 次、独立假设）
    print('deadletter', p, round(p ** 3, 4), round(1000 * p ** 3, 1))
for threads, secs in [(4, 2), (8, 2), (8, 10), (2, 30)]:  # 执行器吞吐/小时
    print('executor', threads, secs, threads / secs * 3600)
```

来源与日期：监听器同步执行、信号广播、默认重试 3 次进死信均为本文前文已述机制（Flowable 6.7.2 口径）；本节数字为 2026-12-15 按上表假设复算的量级估算，非实测。

## 关联

### 前置知识

- [Flowable基础入门](工程实践/Flowable/Flowable基础入门.md)：流程定义、实例、任务与变量，监听器是挂在这些节点上的钩子（原文开篇与关联列表）。
- [Flowable-多实例与网关](工程实践/Flowable/Flowable-多实例与网关.md)：分支结论从哪来，「汇总节点」的组合实现要读各分支写回的结论变量（原文关联列表与汇总节点一节）。
- [Flowable-历史与部署](工程实践/Flowable/Flowable-历史与部署.md)：死信、作业的历史侧，异步 job 进死信表后的恢复与监控（原文关联列表与异步一节）。

- 多实例与网关（分支结论从哪来）：[工程实践/Flowable/Flowable-多实例与网关.md](工程实践/Flowable/Flowable-多实例与网关.md)
- 历史与部署（死信、作业的历史侧）：[工程实践/Flowable/Flowable-历史与部署.md](工程实践/Flowable/Flowable-历史与部署.md)
- 案例（边界定时器转办、自动节点异常转 BpmnError）：[项目沉淀/神农-e贷-审批流.md](项目沉淀/神农-e贷-审批流.md)

## 深化补充一（2026-12-22）

### 基础知识补充

本节补「边界事件」：挂在活动边界上的事件，活动执行期间被触发可打断或并行处理。生活类比：会议进行中火警响起（中断边界事件，会议取消疏散），或会议超时自动发提醒但会议继续（非中断边界事件）。逐步看审批场景：用户任务挂定时边界事件 48 小时，中断型触发后任务取消、流程走超时分支；非中断型只发催办、原任务保留。选型先问一句：触发后原活动还做不做。

```mermaid
flowchart TD
    A[活动执行中] --> B{边界事件触发}
    B -->|中断型| C[取消原活动 走边界分支]
    B -->|非中断型| D[并行走分支 原活动保留]
    B -->|未触发| E[活动正常完成]
```

### 深化知识

**账一：监听器的事务边界账。** 执行监听器默认在流程引擎同一事务内执行：监听器抛异常则整笔事务回滚，流程状态与业务数据一起撤销，保证一致；但监听器里发短信、调外部接口这类不可回滚动作，事务回滚后消息已发，造成不一致。外部副作用应走异步 job 或事务提交后回调，把一致性边界想清再写监听器。

**账二：信号与消息的区别。** 消息事件点对点、需关联键匹配到具体实例；信号事件广播给所有等待的实例。广播的代价是扇出：一个信号唤醒上万实例时形成瞬时洪峰，触发前先估等待实例数，必要时分批或改消息定向投递。

**反例边界：** 定时边界事件依赖异步执行器扫描到期 job，执行器停摆时超时分支永不触发；监控要盯 job 表积压与最老到期时间，不能只看流程图配置。

复算代码（标准库 only）：

```python
# 信号扇出账侧写
waiting = 10000
per_instance_ms = 5
print('信号唤醒总耗时秒约', waiting * per_instance_ms / 1000)
print('定时边界48小时秒数', 48 * 3600)
```

### 延伸知识

- 补偿事件在事务子流程失败时逆序执行补偿处理，是 Saga 思想在 BPMN 的落地。
- 与[Flowable基础入门](工程实践/Flowable/Flowable基础入门.md)衔接：版本与挂起是事件排障的前置检查。
- 错误边界事件捕获服务任务抛出的 BPMN 错误做业务分支，与技术异常分开治理。

### 小技巧与冷知识

- 监听器里只做事务内一致的事，外部副作用走异步。
- 边界事件选型先问原活动保留与否，再选中断或非中断。

### 面试与自测（新增1问）

1. 中断型与非中断型边界事件的区别？

参考答案：中断型触发后取消原活动、流程转入边界分支；非中断型并行启动分支、原活动继续，如超时催办用非中断、超时取消用中断。
