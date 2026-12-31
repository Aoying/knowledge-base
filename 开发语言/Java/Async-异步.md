---
知识点: "@Async 异步"
层级: 进阶
适用版本: Spring Boot 2.7
更新日期: 2026-12-31
关联:
  - Java
  - Java-并发编程
  - Spring-Boot
标签:
  - Java
  - 并发
  - 实践
---

# @Async 异步

## 1. 核心概念

下图把 @Async 的调用链画出来：调用方经 AOP 代理把方法提交到 Executor 后立即返回，执行在异步线程里完成。

```mermaid
flowchart LR
    Caller[调用方] --> Proxy[AOP 代理] --> Executor[Executor] --> AsyncThread[异步线程执行]
    Proxy --> Return[调用方立即返回]
    AsyncThread --> Task[发短信 发邮件 记操作日志 推送通知]
```

`@Async` 是 Spring 的声明式异步：标注的方法经 AOP 代理后被提交到一个 `Executor` 里执行，调用方立即返回。它的价值是把「主流程不必等的活」（发短信、发邮件、记操作日志、推送通知）从请求线程上剥离，缩短接口响应时间。代价是执行脱离了调用方的线程上下文：事务、ThreadLocal、异常感知统统断开，用之前先想清楚这笔账。

## 2. 必须自定义线程池

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    @Bean("bizExecutor")
    public Executor bizExecutor() {
        ThreadPoolTaskExecutor e = new ThreadPoolTaskExecutor();
        e.setCorePoolSize(10);
        e.setMaxPoolSize(50);
        e.setQueueCapacity(500);
        e.setThreadNamePrefix("biz-async-");
        e.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        e.setWaitForTasksToCompleteOnShutdown(true); // 优雅停机：等任务跑完
        e.setAwaitTerminationSeconds(60);
        e.initialize();
        return e;
    }
    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
            log.error("异步任务异常 {}.{} 参数={}", method.getDeclaringClass().getSimpleName(), method.getName(), Arrays.toString(params), ex);
    }
}
```

```java
@Service
public class NotifyService {
    @Async("bizExecutor")                      // 必须指定线程池名，否则走默认
    public CompletableFuture<Void> sendSms(String mobile) {
        smsClient.send(mobile);
        return CompletableFuture.completedFuture(null);
    }
}
```

- **默认执行器是坑**：不配线程池时 Spring 用 `SimpleAsyncTaskExecutor`，每个任务起一个新线程，无上限——流量一上来线程爆炸 OOM（官方 Javadoc 明确写了不复用线程）。生产必须配 `ThreadPoolTaskExecutor`。
- **线程池参数怎么定**：异步任务多是 IO 型（等下游返回），核心线程数可以给得比 CPU 核数大得多；上限要按下流能承受的并发反推，别让异步把下游打挂。队列满后的拒绝策略见下条。
- 拒绝策略别用默认 `AbortPolicy`（直接抛异常丢任务），IO 型业务一般用 `CallerRunsPolicy` 让调用线程兜底执行，天然限流。

## 3. 经典失效与语义坑

- **同类自调用失效**：跟 `@Transactional` 一个原理，`this.sendSms()` 绕过代理，同步执行。解法：注入自己调，或把异步方法拆到另一个 Bean。
- **void 方法异常会"消失"**：调用方拿不到异常，只能靠 `AsyncUncaughtExceptionHandler` 记日志；要感知结果就返回 `CompletableFuture`。注意返回 `CompletableFuture` 后，异常会包在 future 里，调用方 `get()`/编排时才暴露，编排代码不处理等于照样消失。
- **事务不传播**：`@Async` 方法里拿不到调用方的事务，新线程 = 新事务；需要事务就自己加 `@Transactional`。反过来更隐蔽：主事务还没提交，异步线程就去查刚写的数据，会查不到——「异步读不到主流程刚落库的数据」先怀疑这个时序，而不是怀疑数据库。
- **上下文不传播**：请求线程上的 ThreadLocal（登录用户、链路 traceId、动态数据源 key）默认都不跟随异步线程。需要传递时，在调用前把值取出来作参数传入是最稳的做法；MDC 的 traceId 可用 TaskDecorator 在提交时复制一份过去。动态数据源场景里 `@DS` 要标在异步方法上，见 [多数据源](开发语言/Java/多数据源.md)。
- **`@Async` 标在 private 方法、或类没被 Spring 管理**：代理不生效，静默同步执行，排查时先确认方法确实走了代理。

## 4. CompletableFuture 编排

下图是原文的并行汇合编排：两个 supplyAsync 并行取数，thenCombine 汇合，orTimeout 设超时后 join。

```mermaid
flowchart LR
    F1[supplyAsync 取 User] --> Combine[thenCombine 汇合]
    F2[supplyAsync 取 Order 列表] --> Combine
    Combine --> Timeout[orTimeout 3 秒] --> Join[join 取结果]
```

多个异步任务要并行并汇合时，用 CompletableFuture 而不是裸 @Async：

```java
CompletableFuture<User> f1 = CompletableFuture.supplyAsync(() -> userClient.get(id), bizExecutor);
CompletableFuture<List<Order>> f2 = CompletableFuture.supplyAsync(() -> orderClient.list(id), bizExecutor);
Result r = f1.thenCombine(f2, (u, os) -> new Result(u, os))
            .orTimeout(3, TimeUnit.SECONDS)      // 必须设超时，否则一个慢下游拖死整条链
            .join();
```

- `supplyAsync` 不传执行器会走 ForkJoinPool 公共池，阻塞 IO 别放公共池，永远显式传自己的池。
- 汇合点必须设超时和异常兜底（`exceptionally` 给降级结果），否则异步编排的故障模式是「接口偶发卡死」，比同步还难查。
- 经验分工：**单向通知类**（发完就不管）用 @Async；**并行聚合类**（等多个结果拼返回值）用 CompletableFuture；**任务本身要重试、要落状态、不能丢**的，两者都不够，上消息队列。

## 5. 停机与可观测

- 优雅停机已在配置里开了 `waitForTasksToCompleteOnShutdown`：发布重启时在途异步任务有机会跑完，但超过 `awaitTerminationSeconds` 仍会被中断；发短信这类任务要按「可能执行一半被杀」设计幂等。
- 线程名前缀必须有意义（`biz-async-`），日志里一眼能分清是哪个池的线程；再配合对队列长度、活跃线程数的监控告警，池打满在用户感知前就能发现。


## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### AOP 代理机制

`@Async` 标注的方法经 AOP 代理后被提交到一个 `Executor` 里执行，调用方立即返回。同一个类里 `this.sendSms()` 绕过代理，等于直接调原方法，所以同步执行——跟 `@Transactional` 一个原理。解法是注入自己再调，或把异步方法拆到另一个 Bean。`@Async` 标在 private 方法上、或类没被 Spring 管理时，代理同样不生效，静默同步执行，排查时先确认方法确实走了代理。

### 默认执行器的坑

不配线程池时 Spring 用 `SimpleAsyncTaskExecutor`，每个任务起一个新线程，无上限——流量一上来线程爆炸 OOM。生产必须配 `ThreadPoolTaskExecutor`，并显式指定线程池名，否则走默认。异步任务多是 IO 型（等下游返回），核心线程数可以给得比 CPU 核数大得多；上限要按下流能承受的并发反推，别让异步把下游打挂。队列满后的拒绝策略别用默认 `AbortPolicy`（直接抛异常丢任务），IO 型业务一般用 `CallerRunsPolicy` 让调用线程兜底执行，天然限流。

### 异常通道分叉

void 方法的异常调用方拿不到，只能靠 `AsyncUncaughtExceptionHandler` 记日志；要感知结果就返回 `CompletableFuture`，异常会包在 future 里，调用方 `get()` 或编排时才暴露，编排代码不处理等于照样消失。`@Async` 方法返回 `CompletableFuture` 时，方法里抛的异常不会进 `AsyncUncaughtExceptionHandler`——异常被包进 future 里，handler 只管返回 void 的方法，两者是互斥的异常通道。

### 事务与上下文断开

`@Async` 方法里拿不到调用方的事务，新线程等于新事务；需要事务就自己加 `@Transactional`。反过来更隐蔽：主事务还没提交，异步线程就去查刚写的数据，会查不到——「异步读不到主流程刚落库的数据」先怀疑这个时序，而不是怀疑数据库。请求线程上的 ThreadLocal（登录用户、链路 traceId、动态数据源 key）默认都不跟随异步线程；需要传递时，在调用前把值取出来作参数传入是最稳的做法，MDC 的 traceId 可用 TaskDecorator 在提交时复制一份过去，动态数据源场景里 `@DS` 要标在异步方法上。

### 优雅停机只等已提交的任务

配置里开了 `waitForTasksToCompleteOnShutdown`，发布重启时在途异步任务有机会跑完，但超过 `awaitTerminationSeconds` 仍会被中断；发短信这类任务要按「可能执行一半被杀」设计幂等。关机流程一旦开始，往池里新提交的任务会被直接拒绝——停机保护的是已提交的任务，不是还没提交的。线程名前缀必须有意义，日志里一眼能分清是哪个池的线程，再配合对队列长度、活跃线程数的监控告警，池打满在用户感知前就能发现。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：@Async 写了却还是同步执行

现象：同一个类里 `this.sendSms()` 调用 `@Async` 方法，接口响应时间没变短，日志里看不到异步线程在跑，短信是同步发出去的。

排查：先确认方法确实走了代理——`this.` 自调用绕过代理，等于直接调原方法；再确认方法不是 private、类确实被 Spring 管理，代理不生效时是静默同步执行，不会报错。

结论：注入自己再调，或把异步方法拆到另一个 Bean 里调。修完后同一调用在日志里能看到 `biz-async-` 前缀的线程在执行，接口立即返回。

### 案例二：异步读不到主流程刚落库的数据

现象：主流程写完数据立刻触发异步任务，异步线程去查却查不到，怀疑数据库丢了数据。

排查：先怀疑时序不是数据库——主事务还没提交，异步是新线程、新事务，自然查不到刚写的数据；再看 ThreadLocal 上下文（登录用户、traceId、动态数据源 key）是不是也没跟过去，默认都不跟随。

结论：把异步触发点移到事务提交后，或用消息与事件解耦；上下文用调用前把值取出来作参数传入最稳，traceId 用 TaskDecorator 复制 MDC，动态数据源在异步方法上标 `@DS`。

## 小技巧与冷知识

【小技巧】线程池 Bean 叫 taskExecutor 会被 Spring 自动当成默认异步执行器：@Async 不指定池名时，Spring 会先找一个名字叫 taskExecutor 的 TaskExecutor Bean，找到了就用它，找不到才回落到 SimpleAsyncTaskExecutor。项目里只有一个异步池时，把 Bean 名定成 taskExecutor，@Async 上就不用每个方法都写池名；有多个池再显式指定，默认池只留给最通用的那个。

【小技巧】@Async 方法返回 CompletableFuture 时，方法里抛的异常不会进 AsyncUncaughtExceptionHandler：异常会被包进 future 里，handler 只管返回 void 的方法。调用方必须在编排里处理（exceptionally、handle 或 get 时捕获），否则异常悄悄躺在 future 里没人看；想让 handler 生效就别返回 future，两者是互斥的异常通道。

【小技巧】thenApply 和 thenApplyAsync 跑的线程不一样：不带 Async 的回调直接跑在让上游 future 完成的那个线程上，可能是调用方线程、也可能是上游任务的线程；带 Async 的回调才会被提交到指定执行器。想把回调也隔离到业务池，必须写 thenApplyAsync(fn, bizExecutor)，只写 thenApply 等于把回调偷偷塞回了别人的线程。

【小技巧】join 和 get 的异常类型不一样：join 抛 unchecked 的 CompletionException，get 抛 checked 的 ExecutionException 和 InterruptedException。编排链里用 join 写起来顺手，但拿根因要一层层剥 CompletionException.getCause()；日志里只打外层异常，真正的下游报错会被藏一层，排障先剥到 cause 再看。

【小技巧】orTimeout 和 completeOnTimeout 是两种超时策略：orTimeout 超时后抛 TimeoutException，整条链直接失败；completeOnTimeout 超时后用你给的默认值继续往下走。想“超时就降级”用后者，想“超时就报错”用前者；两者都是 Java 9 才加进 CompletableFuture 的，Java 8 的项目照抄会编译不过。

【小技巧】用 TaskDecorator 复制 MDC 时，任务跑完要清掉：装饰器在提交时把调用方的 traceId 拷进异步线程，任务结束时必须在 finally 里 MDC.clear()，否则线程回池后，旧 traceId 会被下一个复用该线程的任务带上，日志里出现“一个 traceId 串了两件不相干的事”。复制和清理是一对，装饰器里只写复制不写清理等于埋了串号的坑。

【冷知识】@Async 是 Spring 3.0 才引入的：2009 年发布的 Spring Framework 3.0 首次带来 @Async 和 @Scheduled 这一对声明式注解，之前想异步只能自己 new Thread 或往 Executor 里 submit。理解这点就明白为什么它和 @Transactional 共享同一套 AOP 代理机制——两者都是 3.0 时代“用注解声明横切关注点”这个思路的产物。

【冷知识】ForkJoinPool 公共池的大小默认是 CPU 核数减 1：CompletableFuture 不传执行器走的就是这个池，机器 8 核它只有 7 个线程。阻塞 IO 的任务一旦占满这 7 个线程，并行流、别的 supplyAsync 全都会被拖住；原文说“阻塞 IO 别放公共池”，根子就是这个池子小到经不起任何一个阻塞任务。

【冷知识】优雅停机只等“已经提交的”任务：setWaitForTasksToCompleteOnShutdown(true) 让容器关闭时等在途任务跑完，但关机流程一旦开始，往池里新提交的任务会被直接拒绝。发布窗口里“最后一批通知还没发完”时，先停掉新任务的入口、再让容器关机，顺序反了就会丢任务；停机保护的是已提交的任务，不是还没提交的。

## 6. 面试与自测

1. 同一个类里 `this.sendSms()` 调用 `@Async` 方法，为什么还是同步执行？怎么修？
2. `@Async` 方法返回 void 时异常为什么会“消失”？要让调用方感知结果该怎么改？
3. 主流程刚落库的数据，异步线程去查却查不到，最可能是什么原因？ThreadLocal 上下文（如 traceId、动态数据源 key）又该怎么传？

### 参考答案

1. `@Async` 靠 AOP 代理生效，`this.` 自调用绕过代理，等于直接调原方法，所以同步执行。修法：注入自己（自注入）再调，或把异步方法拆到另一个 Bean 里调。
2. void 方法没有返回值可承载异常，调用方拿不到，只能靠 `AsyncUncaughtExceptionHandler` 记日志。改返回 `CompletableFuture`，异常会包在 future 里，调用方 `get()`/编排时处理；但编排代码不处理，异常照样等于消失。
3. 异步是新线程、新事务，主事务还没提交时异步线程自然查不到刚写的数据——先怀疑时序，不是数据库。上下文默认不跟随：最稳是调用前把值取出来作参数传入；traceId 可用 TaskDecorator 在提交时复制 MDC；动态数据源要在异步方法上标 `@DS`。

## 关联知识

### 前置知识

- [线程池](开发语言/Java/并发/线程池.md)：@Async 底下就是线程池，核心与最大线程数、队列、拒绝策略的定法都在这一篇（原文第 2 节与关联列表）。
- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)：@EnableAsync 与异步执行器的装配、优雅停机配置都在 Spring Boot 侧（原文第 2 节与关联列表）。
- [Java-并发编程](开发语言/Java/并发/Java-并发编程.md)：CompletableFuture 编排、线程上下文与并发模型的基础（原文第 4 节与关联列表）。

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)
- [虚拟线程](开发语言/Java/虚拟线程.md)

## 深化补充（2026-12-22）

前文已讲线程池、CompletableFuture 与停机可观测，本节换角度：异步不等于并行——省的是等待，不是计算。

### 基础知识补充

生活案例逐步算：一个请求要调 3 个下游，各耗时 100 毫秒且主要是等网络。串行总耗时 300 毫秒；异步并发发起、全部完成再汇总，耗时约等于最慢的一个 100 毫秒加调度开销。省下的 200 毫秒是等待重叠，不是 CPU 变快了。若 3 个任务是纯计算各吃满 1 核 100 毫秒，单核机器异步也压不下去，总计算量不变。

```mermaid
flowchart TD
    A[请求到达] --> B[并发发起3个下游调用]
    B --> C[等待全部完成或超时]
    C --> D[汇总返回]
    B --> E[等待期间线程可服务其他请求]
```

### 深化知识

**账一：线程占用账。** 同步阻塞模型下，1000 并发请求各占 1 线程等下游，线程池要 1000 线程，栈内存按每线程 1MB 算就是约 1GB。异步模型等待不占线程，少量线程即可扛住大量在途请求，省的是内存与上下文切换。代价是代码复杂度、异常传播与上下文（traceId、事务）传递都要手工管。

**账二：反例边界。** 下游有并发上限时无脑并发会把对方打爆，要配信号量或限流；异步任务里再同步阻塞等待子任务，线程池可能死锁（池中线程全在等排队任务）。超时必须设：没有超时的异步等于把故障无限期挂起。

复算代码（标准库 only）：

```python
print('串行毫秒',3*100,'并发约毫秒',100)
print('1000线程栈内存MB约',1000*1)
print('省等待比例%',round((300-100)/300*100,1))
```

### 延伸知识

- 虚拟线程把阻塞写法的简单与异步的省线程结合，见 [Java-并发编程](开发语言/Java/并发/Java-并发编程.md)。
- 异步边界处要传上下文：日志 traceId、安全上下文、事务都不会自动跟随。
- 批量异步加信号量限流，是调下游的标配组合。

### 小技巧与冷知识

- 先分清任务是等 IO 还是吃 CPU，前者异步收益大。
- 每个异步调用都要有超时与失败兜底，别裸奔。

### 面试与自测（新增1问）

1. 异步为什么能提高吞吐？什么场景下没用？

参考答案：异步让等待 IO 的时间重叠、等待不占线程，同样线程数能处理更多在途请求。纯 CPU 计算或单核瓶颈时总计算量不变，异步只加调度开销。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从异步的线程占用账切入。生活类比像餐厅点餐：同步是站在柜台等出餐，异步是拿号回座位，柜台能接待下一位。概念补齐：异步不等于多线程，核心是等待期间不占线程；回调、Future、响应式都是组织异步结果的方式。阻塞调用套上异步外壳仍占线程，是最常见的假异步。

```mermaid
flowchart TD
    A[发起远程调用] --> B[等待期间释放线程]
    B[等待期间释放线程] --> C[结果回来再续跑]
    C[结果回来再续跑] --> D[线程服务其他请求]
    D[线程服务其他请求] --> E[阻塞套壳仍占线程]
    E[阻塞套壳仍占线程] --> F[真异步看等待方式]
```

### 深化知识

**定量账：** 每请求远程等待200毫秒、本地处理5毫秒，同步模型单线程每秒约处理1000除以205约4.9个请求，200线程约975 QPS；异步模型线程只花5毫秒处理，理论上20线程就能支撑4000 QPS量级，瓶颈转到下游与连接池。**边界反例：** CPU密集任务异步不省算力，线程数应贴近核数；异步链里混入阻塞调用会把收益吃光。

复算代码（标准库 only）：

```python
wait,work=200,5
print('同步单线程QPS',round(1000/(wait+work),1))
print('同步200线程QPS',round(200*1000/(wait+work)))
print('异步20线程QPS量级',20*1000//work)
```

### 延伸知识

- 与[Java-并发编程](开发语言/Java/并发/Java-并发编程.md)衔接：异步的线程池隔离决定故障会不会扩散。
- 与[Stream与Optional](开发语言/Java/Stream与Optional.md)衔接：流式处理与异步编排常配合使用。

### 小技巧与冷知识

- 异步方法里禁止直接调阻塞接口，要切到专用线程池。
- 给异步链设超时与熔断，无限等待比同步更危险。

### 面试与自测（新增1问）

1. 异步为什么能用更少线程支撑更高QPS？

参考答案：等待期间线程被释放去处理其他请求，线程只花在真正计算的时间上。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从奶茶店出杯速度切入，看异步系统的积压账。生活案例：订单每秒来 120 单，店员每秒只能做 100 单。逐步算：第一步，每秒净积压 20 单；第二步 60 秒后积压 1200 单；第三步新订单要等 1200 除以 100 等于 12 秒才轮到。异步只是把等待从线程挪到队列，处理能力不够时队列会无限变长，延迟随之爆炸，这就是为什么异步必须配有界队列与拒绝或限流策略。

```mermaid
flowchart TD
    A[请求到达] --> B[进入队列] --> C[线程池处理] --> D[积压监控]
```

### 深化知识

定量账：到达率 120、处理率 100 时利用率 1.2，大于 1 必然积压；把处理率提到 150，利用率降到 0.8，队列才能稳定。边界条件：短时突发可以靠队列削峰，前提是平均到达率低于处理率且队列有界。反例：无界队列看似不丢请求，实则把故障变成内存溢出和全员超时。易错点：只看线程池大小不看下游瓶颈，线程再多也突破不了下游的处理率上限。

```python
arrive, serve, seconds = 120, 100, 60
backlog = (arrive - serve) * seconds
print(backlog)  # 1200
print(backlog / serve)  # 12.0 秒等待
print(arrive / 150)  # 0.8 利用率
```

### 延伸知识

- [线程池](开发语言/Java/并发/线程池.md)：线程池参数决定处理率与队列行为
- [限流熔断与降级](开发语言/Java/限流熔断与降级.md)：到达率超过处理率时靠限流保护系统

### 小技巧与冷知识

- 异步队列长度是最诚实的健康指标，持续增长就是处理能力不足。
- 给队列设上限并明确拒绝策略，比无界排队更能保住可用性。

### 面试与自测

到达率每秒 120、处理率每秒 100，60 秒后积压多少、新请求约等多久？

**参考答案：** 每秒净积压 20，60 秒积压 1200 个，新请求约等 1200 除以 100 等于 12 秒；利用率大于 1 时必须扩容或限流。

## 深化补充三（2026-12-31）
### 基础知识补充
本节从重试放大切入：下游一抖动，所有调用方同时重试，流量会被成倍放大，反而把下游压垮。生活类比像堵车时人人按喇叭加塞，路更堵。逐步算：每请求最多
重试 3 次即共 4 次尝试，下游失败率 50% 且各次独立，第一步期望尝试次数是 1 加 0.5 加 0.25 加 0.125，等于
1.875；第二步入口 1000 请求每秒打到下游变成 1875 次每秒；第三步若失败率升到 90%，期望尝试约 3.44 次，流量放大到约
3440 次每秒，越失败越重试、越重试越失败，形成正反馈。

```mermaid
flowchart TD
    A[设定重试上限] --> B[失败率决定期望尝试]
    B[失败率决定期望尝试] --> C[入口流量被放大]
    C[入口流量被放大] --> D[下游更忙失败更多]
    D[下游更忙失败更多] --> E[正反馈形成重试风暴]
```

### 深化知识
深化看治理账：三件套缺一不可，指数退避把重试摊开到时间轴，加随机抖动避免同刻齐射，熔断在失败率超阈值时直接拒绝、把放大系数压回 1
以下。多层调用链更危险，三层各重试 3 次，最坏放大是 4 的 3 次方等于 64 倍，所以重试只应放在一层。边界是只对幂等操作重试，非幂等写操
作重试会重复下单。易错点是把超时设得比下游正常耗时还短，正常请求也被判失败触发重试，放大从第一天就埋下。

```python
# 期望尝试次数为几何级数部分和
# 三层各重试三次的最坏放大单独打印
def expected_attempts(p_fail, retries=3):
    return sum(p_fail ** k for k in range(retries + 1))
res = [(round(expected_attempts(p), 3), round(1000 * expected_attempts(p))) for p in (0.5, 0.9)]
print(res, 4 ** 3)
```
复算输出 [(1.875, 1875), (3.439, 3439)] 64，与手算一致。

### 延伸知识
- [限流熔断与降级](开发语言/Java/限流熔断与降级.md)：熔断如何截断重试正反馈。
- [幂等设计与接口防重](开发语言/Java/幂等设计与接口防重.md)：重试安全的前提是幂等。

### 小技巧与冷知识
- 重试只放一层，并配指数退避加随机抖动。
- 非幂等操作不自动重试。

### 面试与自测
问题：三层调用各重试 3 次，最坏流量放大多少倍？
**参考答案**：每层最多 4 次尝试，三层相乘为 4 的 3 次方，即 64 倍。
