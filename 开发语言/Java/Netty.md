---
知识点: Netty
层级: 进阶
适用版本: Netty 4.1.x
更新日期: 2026-12-22
关联:
  - Java-IO与NIO
  - 计算机网络
  - 线程池
标签:
  - Java
  - 网络
  - 原理
---

# Netty

## 1. 核心概念

原生 NIO 能用但难用：Buffer 指针要自己 flip、Selector 空轮询要自己兜底、粘包拆包要自己设计、堆外内存泄漏要自己排查。Netty 是把这套东西工程化封装的标准答案——Dubbo、RocketMQ、gRPC-Java、Elasticsearch 的传输层都是它。[Java IO 与 NIO](开发语言/Java/Java-IO与NIO.md) 是原理底座，本篇只讲 Netty 自己的模型，不重复 NIO 基础。

四个核心抽象，先建立地图：

| 抽象 | 是什么 | 类比 |
|---|---|---|
| EventLoop | 一个线程 + 一个 Selector + 一个任务队列 | NIO 篇里手写的大循环 |
| Channel | 一条连接的抽象 | SocketChannel 的封装 |
| ChannelPipeline | 挂在 Channel 上的处理器链 | 拦截器链 |
| ChannelHandler | 链上的一节处理器 | 一个编解码/业务环节 |

## 2. 线程模型：EventLoop 与无锁化

- `EventLoopGroup` 是线程池：服务端典型配两个，boss 只负责 accept 新连接，worker 负责已建立连接的读写。连接数远小于 EventLoop 数时，一个 EventLoop 同时管成百上千条 Channel。

下图是 boss 与 worker 的分工及一条 Channel 只绑一个 EventLoop 的规则。

```mermaid
flowchart TD
  boss[boss 只负责 accept 新连接] --> worker[worker 负责已建立连接的读写]
  worker --> bind[一条 Channel 只由一个 EventLoop 线程处理]
  bind --> serial[所有 IO 事件和 handler 回调串行执行]
  serial --> nolock[同一连接数据天然无并发 不用加锁]
  bind --> block[handler 里绝不能阻塞]
  block --> stall[堵住一个 EventLoop 挂在上面的所有连接一起卡死]
```
- 绑定规则是理解 Netty 并发模型的关键：**一条 Channel 从创建到关闭，只由一个 EventLoop 线程处理**。所有 IO 事件和 handler 回调都在这一个线程里串行执行，所以 handler 里处理同一连接的数据天然无并发，不用加锁。
- 代价：**绝不能在 handler 里做阻塞操作**（查数据库、调远程接口、Thread.sleep）。堵住一个 EventLoop，挂在它上面的所有连接一起卡死。耗时业务要扔到业务线程池，或用 `DefaultEventExecutorGroup` 把某个 handler 单独绑到另一组线程上执行。
- 普通任务（execute）和定时任务（schedule）都进 EventLoop 的任务队列，与 IO 事件在同线程穿插执行，所以定时任务里同样不能阻塞。

## 3. Pipeline 与 Handler

- Pipeline 是双向链表：入站事件从 head 往 tail 传，出站操作（write）从 tail 往 head 反着走；顺序由 addLast 的先后决定。

下图是 Pipeline 入站与出站相反的传播方向。

```mermaid
flowchart LR
  ord[顺序由 addLast 先后决定] --> ih[head]
  ord --> ot[tail]
  ih --> id[解码]
  id --> ib[业务]
  ib --> it[tail]
  ot --> ob[业务]
  ob --> oe[编码]
  oe --> oh[head]
```
- 事件靠手动接力：入站 handler 处理完要调 `ctx.fireChannelRead(msg)` 才传给下一节，不调就到此为止；异常往 tail 冒泡到 `exceptionCaught`。写数据用 `ctx.writeAndFlush`（从当前节往 head）还是 `channel.writeAndFlush`（从 tail 全程），结果可能不同，排查编解码没生效时先看这个。
- 常用基类：`ChannelInboundHandlerAdapter`（自己管消息释放）、`SimpleChannelInboundHandler`（处理完自动 release，业务 handler 默认用它）、`ByteToMessageDecoder`（攒字节做解码，见第 5 节）。
- 无状态 handler 加 `@ChannelHandler.Sharable` 才能多连接共用一个实例；带成员变量的必须每连接 new 一个，这是新手最常见的并发 bug 来源。

## 4. ByteBuf：与 ByteBuffer 的差别

- **双指针**：readerIndex / writerIndex 分开，不需要 flip，这是对 ByteBuffer 最大的易用性改进。
- **池化**：默认 `PooledByteBufAllocator` 复用堆外内存块，高频分配不打 GC 和系统调用；池化代价是**引用计数**——每节 handler 用完消息要 release，漏放就是内存只涨不降。
- 引用计数规则：谁最后用完谁负责 release；`SimpleChannelInboundHandler` 自动处理入站消息；自己在 handler 里把消息转发给异步线程池时，必须 `retain()` 一份并在用完后 release，否则异步线程读到的是已被回收复用的脏数据。

## 5. 编解码与粘包拆包

TCP 是字节流，没有消息边界（原理见 [计算机网络](计算机基础/计算机网络.md)），Netty 把常见拆包策略做成了现成的帧解码器：

| 解码器 | 协议形态 | 适用 |
|---|---|---|
| `FixedLengthFrameDecoder` | 每帧定长 | 简单定长报文 |
| `DelimiterBasedFrameDecoder` | 分隔符（行）结尾 | 文本协议、按行日志 |
| `LengthFieldBasedFrameDecoder` | 长度域声明后续字节数 | 二进制协议，最常用 |

`LengthFieldBasedFrameDecoder` 的五个参数是最容易配错的地方：`maxFrameLength`（超限直接抛异常防内存打爆）、`lengthFieldOffset`、`lengthFieldLength`、`lengthAdjustment`（长度域的值是否包含头部剩余字节）、`initialBytesToStrip`（解码后砍掉几个头部字节）。配错的表现是错位解码出乱码报文，对着协议文档逐字节数一遍再写。

自定义二进制协议的常规套路：魔数 + 版本 + 长度 + 正文，解码器先校验魔数防非法连接乱发数据，校验不过直接关连接。

## 6. 心跳与空闲检测

长连接必须有心跳，否则中间设备（防火墙、NAT、负载均衡）会悄悄回收空闲连接，表现为「连着但永远收不到消息」。

- `IdleStateHandler(readerIdleTime, writerIdleTime, allIdleTime)` 挂在 pipeline 里，空闲超时触发 `IdleStateEvent` 到 `userEventTriggered`。
- 两种处置策略：服务端常用**读空闲**——超过 N 秒没收到任何数据（含心跳）判定对端已死，直接关连接释放资源；客户端常用**写空闲**——空闲时主动发一个心跳包保活。
- 心跳间隔与判定阈值要错开：如客户端 10 秒发一次，服务端 30 秒无数据才关，留出网络抖动余量；一发一判设成同值会大面积误杀。
- 心跳包要与业务包在协议上可区分（消息类型字段），且不要无意义地全网广播心跳，连接量大时心跳本身就是可观流量。

## 7. 可运行示例：回声服务器

与 NIO 篇手写回声对比，看 Netty 省掉了哪些活（Buffer 管理、Selector 循环、就绪集遍历）：

```java
EventLoopGroup boss = new NioEventLoopGroup(1);
EventLoopGroup worker = new NioEventLoopGroup();
try {
    ServerBootstrap b = new ServerBootstrap()
        .group(boss, worker)
        .channel(NioServerSocketChannel.class)
        .childHandler(new ChannelInitializer<SocketChannel>() {
            @Override protected void initChannel(SocketChannel ch) {
                ch.pipeline()
                  .addLast(new IdleStateHandler(30, 0, 0))          // 读空闲 30 秒
                  .addLast(new LengthFieldBasedFrameDecoder(8192, 0, 4, 0, 4))
                  .addLast(new LengthFieldPrepender(4))            // 出站补长度头
                  .addLast(new EchoHandler());
            }
        });
    b.bind(8080).sync().channel().closeFuture().sync();
} finally {
    boss.shutdownGracefully(); worker.shutdownGracefully();
}

class EchoHandler extends SimpleChannelInboundHandler<ByteBuf> {
    @Override protected void channelRead0(ChannelHandlerContext ctx, ByteBuf msg) {
        ctx.writeAndFlush(msg.retain()); // 回声；retain 后由出站路径释放
    }
    @Override public void userEventTriggered(ChannelHandlerContext ctx, Object evt) {
        if (evt instanceof IdleStateEvent) ctx.close(); // 读空闲判死
    }
}
```

粘包在这个示例里由长度域编解码器解决，handler 拿到的永远是完整一帧。

## 8. 背压与水位线：下游慢时别把内存写爆

- **问题**：`writeAndFlush` 是异步的，下游读得慢时 Netty 不会替你挡——写请求照单全收，攒在 `ChannelOutboundBuffer` 里等 socket 可写。生产者（上游读得快）持续写，待发缓冲会无界增长，直到 OOM。这是长连接网关、代理转发最常见的内存事故形态。
- **水位线机制**：每个 Channel 有一对水位线，`ChannelOption.WRITE_BUFFER_WATER_MARK`，默认值低水位 32KB、高水位 64KB。待发字节超过高水位，`channel.isWritable()` 变 false；排空回落到低水位以下，变回 true 并触发 `channelWritabilityChanged` 事件到 pipeline。
- **标准用法**：在 handler 里写之前先查 `isWritable()`，不可写时 `config().setAutoRead(false)` 暂停读上游（停止从 socket 拿新数据，也就停止产生新写请求）；`channelWritabilityChanged` 里可写恢复时再 `setAutoRead(true)`。转发代理场景同理：出站 Channel 不可写时，停掉入站 Channel 的 AUTO_READ，可写恢复后再开——背压就沿着链路反向传回了源头。

下图是水位线不可写时停读、可写恢复时重开的背压流程。

```mermaid
flowchart TD
  check[写之前查 isWritable] --> unw[不可写 超过高水位 64KB]
  check --> w[可写 正常写]
  unw --> stop[setAutoRead false 暂停读上游]
  stop --> evt[channelWritabilityChanged]
  evt --> resume[排空回落到低水位 32KB 以下 可写恢复]
  resume --> reopen[setAutoRead true]
  reopen --> check
```
- **三个边界条件**：
  - 水位线只管「通知」，不管「拦截」：不可写时继续 `writeAndFlush` 依然会入队，内存照涨；必须业务层自己停手，框架不会替你丢数据。
  - 水位线按待发字节数算，不是按消息条数：一条 10MB 的大消息一次就能冲过高水位；大文件下发要分片写，每片写完查一次可写性。
  - 默认值偏保守：64KB 高水位对高吞吐转发偏小，调大前先想清楚——水位越高，单连接能积压的内存越大，连接数 × 高水位就是最坏情况下的待发内存上限，乘完再定。
- **与流量控制的关系**：这是应用层背压，与 TCP 滑动窗口（内核层，见 [计算机网络](计算机基础/计算机网络.md)）是两层机制：TCP 窗口挡的是对端发来的数据，Netty 水位线挡的是本进程攒着没发出去的数据；两层都要管，只管一层另一层照样爆。

（来源：Netty 4.1 官方 API 文档 `io.netty.channel.ChannelConfig` / `WriteBufferWaterMark`，`ChannelOption.WRITE_BUFFER_WATER_MARK` 默认低 32KB、高 64KB；核验日期 2026-11-03）

## 9. 线程数与内存定量：EventLoop 线程数、直接内存与池化算一算

### 9.1 EventLoop 线程数：默认 2×核数

- 无参 `new NioEventLoopGroup()` 的默认线程数是 `max(1, -Dio.netty.eventLoopThreads, availableProcessors() × 2)`：8 核机器默认 16 条，4 核默认 8 条；boss 另算，§7 示例在 8 核机器上是 boss 1 条 + worker 16 条，共 17 条 Netty 线程。
- 线程数与连接数是两笔账：16 条线程各管一批连接，连接再多也不会自动加线程；连接数涨只影响每条线程管的连接数，加线程只影响单线程的事件处理量，不解决“连接数多”本身。
- 覆盖方式：启动参数 `-Dio.netty.eventLoopThreads=N`，或构造器显式传参；容器里核数感知可能与限额不一致时，显式指定最稳妥（见边界条件）。

### 9.2 直接内存上限：默认等于最大堆

- 未设 `-XX:MaxDirectMemorySize` 时，Netty 直接内存上限默认等于 JVM 最大堆（`Runtime.maxMemory()`）：`-Xmx4g` 的服务，直接内存预算约 4 GiB；`-Xmx8g` 则约 8 GiB。
- 池化 ByteBuf 与 NIO DirectByteBuffer 共用这笔预算：§4 的池化复用、§8 的待发缓冲都从这里出，泄漏时先看这笔预算的占用（排查见 §10）。

### 9.3 池化分块：page 8KB、chunk 16MB/4MB、arena 数

- `PooledByteBufAllocator` 的分块公式：`chunkSize = pageSize × 2^maxOrder`，pageSize 默认 8192。4.1.x 早期 maxOrder 默认 11 → chunk 16 MiB（2048 页）；后续版本默认改为 9 → chunk 4 MiB（512 页）。以所用版本的源码为准，可用 `io.netty.allocator.maxOrder` 覆盖；maxOrder 减 1，chunk 减半。
- arena 数默认取 `min(2×核数, 直接内存上限 / chunkSize / 2 / 3)`：8 核 + 8 GiB 直接内存 + chunk 16 MiB → min(16, 85) = 16 个直接 arena；64 核同等内存 → min(128, 85) = 85 个。
- 池子预算校验（源码注释口径：每个 arena 按 3 个 chunk 估、池子不超过直接内存上限的一半）：16 arena × 3 chunk × 16 MiB = 768 MiB ≤ 4 GiB（8 GiB 的一半）；85 arena × 3 × 16 MiB = 4080 MiB，刚好卡在 4 GiB 上限之下——arena 数公式就是按这个约束反推的。
- 超过 chunkSize 的大对象不走池化，直接分配；小对象按 16 字节对齐归一化（≤496 字节按 16 的倍数取整，如 490 字节归一化为 496）。

### 9.4 待发内存上限：连接数 × 高水位

- 复用 §8 的水位线：10,000 连接 × 64KB 高水位 = 625 MiB；100,000 连接 × 64KB = 6250 MiB ≈ 6.1 GiB。调高水位前先乘，连接数一上来，待发上限比单连接的水位线数字吓人得多。
- 与直接内存预算对照：待发缓冲走堆外池化内存，计入 §9.2 的直接内存预算。10 万连接 × 64KB 的待发上限 6.1 GiB，已经超过 `-Xmx4g` 时 4 GiB 的直接内存预算——高水位、连接数、直接内存上限三者要成套算，单调一个会顾此失彼。

- **边界条件**：
  - 容器里 `availableProcessors()` 的返回值受 JDK 版本与 cgroup 配置影响，核数不对时默认线程数跟着错，显式指定 `-Dio.netty.eventLoopThreads` 最稳妥。
  - chunk 大小有版本差异：maxOrder 默认值在 4.1.x 内从 11 变到 9，抄旧文章的 16MB 会算错新版池子，按所用版本的 `PooledByteBufAllocator` 源码或 `io.netty.allocator.maxOrder` 核对。
  - Netty 4.2 的默认分配器已换成 `AdaptiveByteBufAllocator`（4.2.0.Final，2025-04 发布），本节的池化算式只适用于 4.1.x 的 `PooledByteBufAllocator`；本篇适用版本见 Frontmatter。
  - arena 数公式里的 `/2/3` 是源码里的经验约束（每个 arena 3 个 chunk、池子不超一半），不是精确预算，估算用；精确占用以 `PooledByteBufAllocatorMetric` 为准。

（来源：Netty 4.1 源码 `MultithreadEventLoopGroup#DEFAULT_EVENT_LOOP_THREADS`、`PooledByteBufAllocator`（pageSize 8192、maxOrder 默认值、arena 数公式与“每个 arena 3 个 chunk、池子不超过最大内存一半”注释）、`PlatformDependent.maxDirectMemory()`；Netty 官方文档 Analyzing Memory Allocator Behavior（4.2 默认 Adaptive 分配器）；核验日期 2026-11-15）

## 10. 疑难杂症

- **内存只涨不降**：九成是 ByteBuf 引用计数漏放。开启 `-Dio.netty.leakDetection.level=PARANOID`（或 ResourceLeakDetector 的 SIMPLE/ADVANCED 级别）在测试环境定位漏放的分配栈，生产用 SIMPLE 抽样即可，全量 PARANOID 开销大。
- **连接处理莫名卡顿、全员延迟**：某个 handler 里做了阻塞调用堵住 EventLoop。排查思路：看业务线程与 EventLoop 线程的命名（`nioEventLoopGroup-x-y`）和线程栈，确认耗时逻辑跑在哪条线程上。
- **收到半包就业务报错**：拆包器没挂或参数配错，handler 直接按完整报文解析。先打印原始字节核对帧边界，不要先怀疑业务代码。
- **客户端断开服务端不感知**：没配读空闲也没开 TCP keepalive，或 keepalive 的系统默认探测间隔以小时计。长连接一律应用层心跳自己管。

## 11. 常见误区

- 误区：Netty 是异步的，所以 handler 里可以随便阻塞。不行，EventLoop 的串行模型决定了阻塞一节、卡死一片。
- 误区：writeAndFlush 返回了就是对方收到了。它只表示数据进了内核发送缓冲，送达确认要靠应用层 ack。
- 误区：把 Netty 的「零拷贝」理解成 sendfile。它主要是 ByteBuf 层面的逻辑合并与池化，与文件 sendfile 是两回事（见 NIO 篇第 5 节）。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新概念，不补新数字，数字一律复用 §8 已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### EventLoop 串行：一条连接只绑一个线程

串行模型的核心是一条绑定规则（§2）：一条 Channel 从创建到关闭，只由一个 EventLoop 线程处理，该连接的所有 IO 事件和 handler 回调都在这一个线程里串行执行。串行执行的意思是同一连接的数据不会在两个线程里同时被处理，所以 handler 里处理同一连接的数据天然无并发，不用加锁——无锁不是因为没有共享状态，而是因为同一连接的访问被串行化到了一个线程上。

这个结论的另一面是代价（§2）：EventLoop 线程既跑 IO 事件，也跑进其任务队列的普通任务和定时任务，handler 里一旦做阻塞操作，堵住的不只是当前这一次处理，而是该 EventLoop 线程后续要跑的所有事件和任务，挂在它上面的所有连接一起卡死。耗时业务要扔到业务线程池，或用 `DefaultEventExecutorGroup` 把某个 handler 单独绑到另一组线程上执行，本质都是把阻塞工作移出 EventLoop 线程，让串行链路只留非阻塞的事件处理。

原文未展开：一个 EventLoop 同时管多条 Channel 时，各连接事件在该线程内的调度顺序与公平性，原文只说一个 EventLoop 同时管多条 Channel，未展开事件之间的排队与调度细节，不作定论。

### Pipeline 双向传播：入站与出站走相反方向

Pipeline 是挂在 Channel 上的双向链表，顺序由 addLast 的先后决定（§3）。入站事件从 head 往 tail 传，出站操作从 tail 往 head 反着走，两条方向相反是因为入站与出站的处理顺序天然相反：入站要先解码再做业务处理，出站要先经过业务侧的出站处理再编码写出，同一条链按相反方向走，恰好让编解码与业务 handler 各自落在正确的顺序上。

事件靠手动接力（§3）：入站 handler 处理完要调 `ctx.fireChannelRead(msg)` 才传给下一节，不调就到此为止；异常往 tail 冒泡到 `exceptionCaught`。写数据时 `ctx.writeAndFlush` 从当前节往 head 走，`channel.writeAndFlush` 从 tail 全程走，结果可能不同，排查编解码没生效时先看用的是哪一个——编解码 handler 若在当前节的上游方向之外，从当前节出发的写操作根本不会经过它。

原文未展开：异常冒泡到 tail 之后若仍无 handler 处理会发生什么，原文只说异常往 tail 冒泡到 `exceptionCaught`，未展开默认的兜底行为，不作定论。

### ByteBuf：双指针、池化与引用计数是一套机制

ByteBuf 对 ByteBuffer 的改进首先是双指针（§4）：readerIndex 与 writerIndex 分开，读和写各记各的位置，不需要 flip。flip 在 ByteBuffer 里是读模式与写模式之间切换指针的动作，双指针把它省掉，是因为读游标与写游标互不干扰，写完直接读、读完继续写都不用先切换模式。

池化与引用计数是同一枚硬币的两面（§4）：默认 `PooledByteBufAllocator` 复用堆外内存块，高频分配不打 GC 和系统调用；池化意味着内存不是用完就由 GC 回收，而是要还回池子复用，还的凭证就是引用计数。谁最后用完谁负责 release，`SimpleChannelInboundHandler` 自动处理入站消息，自己把消息转发给异步线程池时必须 `retain()` 一份并在用完后 release，否则异步线程读到的是已被回收复用的脏数据——计数归零即回收，回收即可能被下一个分配复用，脏数据就是这么来的。

原文未展开：池化分配器的分块与复用细节，原文只说默认池化复用堆外内存块，未展开内存块的切分、归还与复用过程，不作定论。

### 背压与水位线：只通知、不拦截

`writeAndFlush` 是异步的（§8）：调用返回只表示写请求已入队，不表示数据已发出。下游读得慢时 Netty 不会替调用方挡，写请求照单全收，攒在 `ChannelOutboundBuffer` 里等 socket 可写，生产者持续写，待发缓冲会无界增长，直到 OOM。这是长连接网关、代理转发最常见的内存事故形态，根因不在写得快，而在写请求入队与实际发出之间没有反压。

水位线机制就是补上这个反压信号（§8）：每个 Channel 有一对水位线，`ChannelOption.WRITE_BUFFER_WATER_MARK`，默认值低水位 32KB、高水位 64KB。待发字节超过高水位 64KB，`channel.isWritable()` 变 false；排空回落到低水位 32KB 以下，变回 true 并触发 `channelWritabilityChanged` 事件到 pipeline。低水位与高水位之间留了一段回滞区间：恢复的阈值比触发的阈值低，避免待发字节在高水位附近来回抖动时可写状态反复翻转。

标准用法是把信号接成动作（§8）：写之前先查 `isWritable()`，不可写时 `config().setAutoRead(false)` 暂停读上游，停止从 socket 拿新数据，也就停止产生新写请求；`channelWritabilityChanged` 里可写恢复时再 `setAutoRead(true)`。转发代理场景同理，出站 Channel 不可写时停掉入站 Channel 的 AUTO_READ，可写恢复后再开，背压就沿着链路反向传回了源头。

三个边界条件决定了这套机制的用法边界（§8）：其一，水位线只管通知，不管拦截，不可写时继续 `writeAndFlush` 依然会入队，内存照涨，必须业务层自己停手，框架不会替调用方丢数据；其二，水位线按待发字节数算，不是按消息条数，一条 10MB 的大消息一次就能冲过高水位 64KB，大文件下发要分片写，每片写完查一次可写性；其三，默认值偏保守，64KB 高水位对高吞吐转发偏小，调大前先想清楚，连接数 × 高水位就是最坏情况下的待发内存上限，乘完再定——水位越高，单连接能积压的内存越大。

水位线与 TCP 滑动窗口是两层机制（§8）：TCP 窗口挡的是对端发来的数据，Netty 水位线挡的是本进程攒着没发出去的数据，两层都要管，只管一层另一层照样爆。

原文未展开：`channelWritabilityChanged` 事件在 pipeline 中的传播细节与默认处理，原文只说该事件会触发到 pipeline，未展开各 handler 是否需要显式处理它，不作定论。

## 实战案例

以下两则均按 §8 已核验的定量算例推演，不引入原文之外的数字与事实；现象、排查、结论三段均只用原文 §2、§8 已给出的结论与数字，代码只复用原文已出现的写法。

### 案例一：一条 10MB 大消息一次冲过 64KB 高水位

现象：按 §8 的算例，一条 10MB 的大消息一次就能冲过高水位 64KB。10MB 约为 64KB 的 160 倍（10240 / 64 = 160），单条消息的待发字节在一次写操作后就远超高水位，`channel.isWritable()` 变 false。此时待发缓冲里攒着整条大消息，要排空回落到低水位 32KB 以下、可写状态才会恢复，几乎整条消息都要先发出去，恢复不会很快到来。

排查：先查可写状态与水位线（§8）：待发字节是否超过高水位 64KB，`channel.isWritable()` 是否已变 false，`channelWritabilityChanged` 是否已触发。再看写侧的用法：是否在写之前查了 `isWritable()`，不可写时是否 `config().setAutoRead(false)` 暂停读上游；若写侧是“一条大消息整条写出、写完才查可写性”，说明分片环节缺失——按 §8 的做法，大文件下发要分片写，每片写完查一次可写性，而不是整条写完再查。

```java
if (ctx.channel().isWritable()) {
    ctx.writeAndFlush(msg);
} else {
    ctx.channel().config().setAutoRead(false);
}
```

结论：这不是下游突然变慢，而是单条消息的体量本身就超过了水位线的度量单位（§8）：水位线按待发字节数算，不是按消息条数，一条 10MB 的消息一次写出，条数上只有一条，字节数上已是高水位 64KB 的 160 倍。解决方向在写侧分片与逐片查可写性，不在调大水位线——调大高水位只是把单连接能积压的内存上限抬高，按“连接数 × 高水位”算，最坏待发内存也跟着放大。

原文未展开：分片大小取多少合适，原文只说大文件下发要分片写、每片写完查一次可写性，未给出分片大小的数值，不作定论。

### 案例二：出站不可写时不停入站，待发缓冲无界增长

现象：转发代理场景中，出站 Channel 的待发字节超过高水位 64KB，`channel.isWritable()` 已变 false，但入站 Channel 仍在以 AUTO_READ 读上游、持续产生新的写请求。写请求照单全收，攒在 `ChannelOutboundBuffer` 里等 socket 可写，待发缓冲无界增长，直到 OOM（§8）。水位线已经发出了不可写的信号，但信号没有接成停读的动作，背压没有沿着链路反向传回源头。

排查：先确认信号是否发出（§8）：出站 Channel 待发字节是否超过高水位 64KB，`isWritable()` 是否为 false，`channelWritabilityChanged` 是否触发。再确认信号是否接成了动作：不可写时是否 `config().setAutoRead(false)` 停掉了入站 Channel 的读，可写恢复、排空回落到低水位 32KB 以下时是否 `setAutoRead(true)` 重新打开。若只查了 `isWritable()` 却没有停读，或停读后没有在恢复时重开，问题就在信号与动作的接线处，不在水位线本身。

```java
@Override
public void channelWritabilityChanged(ChannelHandlerContext ctx) {
    if (ctx.channel().isWritable()) {
        ctx.channel().config().setAutoRead(true);
    } else {
        ctx.channel().config().setAutoRead(false);
    }
}
```

结论：水位线只管通知，不管拦截（§8）：不可写时继续 `writeAndFlush` 依然会入队，内存照涨，必须业务层自己停手，框架不会替调用方丢数据。本则的根因就是“只收到了通知、没执行停手”，补上“出站不可写时停入站 AUTO_READ、可写恢复后再开”这一环，背压才能反向传回源头；同时按“连接数 × 高水位”复核最坏待发内存，高水位 64KB 定下来之前先乘完再定。

原文未展开：停读期间上游数据的去向，原文只说暂停读上游即停止从 socket 拿新数据，未展开停读期间上游侧的积压位置与恢复后的补读过程，不作定论。

## 小技巧与冷知识

【小技巧】`writeAndFlush` 返回的 ChannelFuture 要挂监听器，别直接 `sync()`：`writeAndFlush(msg).addListener(ChannelFutureListener.CLOSE_ON_FAILURE)` 写失败才关连接，`sync()` 会阻塞当前线程。尤其别在 EventLoop 线程里调 `sync()` 等另一个 ChannelFuture——等的那一方也要同一个 EventLoop 执行，直接死锁；EventLoop 里一律用 addListener。

【小技巧】攒一批消息只 flush 一次：`ctx.write(msg)` 只是把数据挂进出站缓冲，`ctx.flush()` 才真正发出。循环里每条都 writeAndFlush 等于每次都触发一次系统调用，改成循环里只 write、循环结束再 flush 一次，批量写场景的系统调用次数直接降下来；原文的心跳与回声示例都是一次一 flush，批量下发时别照抄。

【小技巧】`ByteBuf.slice()` 切出来的片和原 Buf 共用同一份引用计数：slice 不产生新的计数，release 原 Buf 后片里的字节可能已被池子回收复用。要把一片数据单独交给别的线程或攒起来稍后发，先 `retain()` 再传走，用完再 release；只在当前 handler 内同步用完的片才不用 retain。直接拿 slice 当独立消息发出去，是原文第 4 节漏放问题的变体。

【小技巧】测 handler 不用起真 socket，用 `EmbeddedChannel`：`new EmbeddedChannel(new MyDecoder(), new MyHandler())`，`writeInbound` 喂字节、`readOutbound` 取出站结果，编解码逻辑在单元测试里就能跑通。它只跑 Pipeline 不走网络，断言帧边界、半包、异常冒泡都比起服务器快得多；原文的回声示例要验证，EmbeddedChannel 是最省事的办法。

【小技巧】`option()` 和 `childOption()` 作用对象不一样，别配反：`option()` 配的是服务端监听套接字（ServerSocketChannel），如 `SO_BACKLOG`；`childOption()` 配的是 accept 出来的子连接，如 `TCP_NODELAY`、`SO_KEEPALIVE`。把 `TCP_NODELAY` 写进 option() 里对已建立的连接完全不起作用，调优没效果时先看配进了哪一个。

【小技巧】Pipeline 可以运行时动态插拔 handler：登录前挂解码器、登录后 `ctx.pipeline().remove("decoder")`，或握手成功后再 `addLast("ssl", sslHandler)`。这比“一个 handler 里用 if 分支处理前后两种状态”干净，状态切换就是 handler 的增删；拆包器、鉴权、业务 handler 各管一段，出了问题先看当前 Pipeline 里实际挂了谁。

【小技巧】`Unpooled.wrappedBuffer(byte[])` 不拷贝、`copiedBuffer` 才拷贝：wrapped 直接包住你传进去的数组，改数组等于改 Buf 内容；copied 会复制一份再包。构造发送报文时用 wrapped 省一次拷贝没错，但前提是发完之前别再改那个数组；发完要复用数组的场景用 copied，否则会出现“发出的数据被后续写入覆盖”的灵异问题。

【小技巧】优雅停机有等待期：`shutdownGracefully()` 默认静默期 2 秒、超时 15 秒，静默期内没新任务才真正停，超时到了就强制停。进程退出前只调一次、等它走完，别紧接着 `System.exit`；连接量大、关闭回调多时 15 秒可能不够，`shutdownGracefully(quietPeriod, timeout, unit)` 可以显式放宽，原文示例里 finally 块的停机调用走的就是这套默认值。

【小技巧】不确定当前线程是不是 EventLoop，先问一句再动手：`ctx.executor().inEventLoop()` 返回 true 说明已经在该连接的 EventLoop 线程里，可以直接操作 Channel；返回 false 就用 `ctx.executor().execute(...)` 把任务递进去。跨线程直接调 `channel.writeAndFlush` 虽然线程安全，但“回调里更新共享状态”这类逻辑必须先确认线程，否则就回到了原文第 2 节说的“同一连接天然无并发”之外的竞争。

【冷知识】Netty 5 曾经立项，后来被放弃了：Netty 5（alpha）尝试重写 API，2019 年左右官方决定停止开发，4.1 成为长期主线。所以“等 Netty 5 稳定再升级”这个说法已经过时，生产选型直接看 4.1.x 的版本说明；原文 Frontmatter 写的适用版本 4.1.x 就是这个背景。

【冷知识】Netty 出自 JBoss，作者是 Trustin Lee：2004 年他在 JBoss 做即时通讯时觉得 NIO 太难用，写了 Netty 的前身；后来 Dubbo、RocketMQ、gRPC-Java、Elasticsearch 都拿它做传输层。知道这个出处就明白为什么 Netty 的线程模型和 JBoss 时期的“一个线程管一批连接”思路一脉相承。

【冷知识】Epoll 传输是 Linux 下的另一条路：`EpollEventLoopGroup` + `EpollServerSocketChannel` 走 Linux 原生 epoll，比 NIO 实现少一层 Java 层的 Selector 封装，连接量大的服务端常用它。代码层面只换 group 和 channel 类，Pipeline 与 handler 不用动；但它只在 Linux 上能跑，跨平台部署时要按系统选实现，别写死。

## 12. 面试与自测

- 一个 EventLoop 管理多条 Channel 时，线程安全靠什么保证？
- ChannelPipeline 里入站与出站的传播方向为什么相反？
- LengthFieldBasedFrameDecoder 五个参数分别解决什么问题？
- ByteBuf 引用计数漏放会怎样？怎么检测？
- 心跳应该由哪一端发、哪一端判定？阈值怎么配合？

- 下游读得慢时，Netty 的 writeAndFlush 会发生什么？水位线机制怎么用？

- `new NioEventLoopGroup()` 不传参时默认多少线程？直接内存上限默认是多少？池化 chunk 默认多大？

- 10 万条长连接、每 10 秒一个心跳，心跳本身是多少 QPS 和带宽？半包攒帧的最坏内存怎么算？

### 参考答案

1. 靠「一条 Channel 只绑定一个 EventLoop 线程」保证：该连接的所有 IO 事件和 handler 回调都在这一个线程里串行执行，同一连接的数据处理天然无并发，因此 handler 内不用为单连接数据加锁。代价是 handler 里绝不能阻塞，否则挂在该 EventLoop 上的所有连接一起卡死。
2. 因为 Pipeline 是双向链表，且入站与出站的处理顺序天然相反：入站是解码、业务处理，要从 head 往 tail 依次进行；出站是编码、写出，要按相反顺序从 tail 往 head 回推。顺序由 addLast 的先后决定，排查编解码没生效时要先确认用的是 ctx.writeAndFlush（从当前节往 head）还是 channel.writeAndFlush（从 tail 全程）。
3. maxFrameLength 是帧长上限，超限直接抛异常、防止内存被打爆；lengthFieldOffset 是长度域在帧中的起始偏移；lengthFieldLength 是长度域本身占几个字节；lengthAdjustment 是长度域的值是否包含头部剩余字节的修正量；initialBytesToStrip 是解码后砍掉几个头部字节。配错的表现是错位解码出乱码报文，要对着协议文档逐字节核对。
4. 漏放会造成内存只涨不降：池化的堆外 ByteBuf 没被回收复用，久了会把内存耗尽。检测方法是开启泄漏检测，如测试环境用 -Dio.netty.leakDetection.level=PARANOID 定位漏放的分配栈，生产用 SIMPLE 抽样即可，全量 PARANOID 开销大。另外注意 SimpleChannelInboundHandler 会自动 release 入站消息，转发给异步线程时要先 retain、用完再 release。
5. 一般由客户端发、服务端判定：客户端用写空闲在空闲时主动发心跳包保活，服务端用读空闲在超过 N 秒没收到任何数据（含心跳）时判定对端已死、直接关连接。阈值要错开、留出网络抖动余量，如客户端 10 秒发一次、服务端 30 秒无数据才关，一发一判设成同值会大面积误杀；心跳包要与业务包在协议上可区分。

6. writeAndFlush 是异步的：下游慢时写请求照单全收、攒在 ChannelOutboundBuffer 里等 socket 可写，生产者持续写会让待发缓冲无界增长直至 OOM。水位线机制的做法是：每个 Channel 有一对水位线（ChannelOption.WRITE_BUFFER_WATER_MARK，默认低 32KB、高 64KB），待发字节超高水位时 channel.isWritable() 变 false、排空回落到低水位以下变回 true 并触发 channelWritabilityChanged；标准用法是写前查 isWritable()，不可写时 config().setAutoRead(false) 暂停读上游、可写恢复时再 setAutoRead(true)，转发代理场景把背压沿链路反向传回源头。注意水位线只通知、不拦截：不可写时继续 writeAndFlush 依然入队，必须业务层自己停手；水位线按字节数算，一条 10MB 大消息一次就能冲过高水位，大文件下发要分片写、每片查一次可写性；调大高水位前要按“连接数 × 高水位”算最坏待发内存。

7. 默认线程数是 `availableProcessors() × 2`（可 `-Dio.netty.eventLoopThreads` 覆盖）：8 核 16 条、4 核 8 条，boss 另算。直接内存上限默认等于 JVM 最大堆：`-Xmx4g` 时约 4 GiB，池化 ByteBuf 与待发缓冲共用这笔预算。池化 chunk 大小是 `8192 × 2^maxOrder`：4.1.x 早期 maxOrder 默认 11 → chunk 16 MiB，后续版本默认 9 → chunk 4 MiB，按所用版本核对；arena 数默认取 `min(2×核数, 直接内存上限 / chunkSize / 2 / 3)`。本节算式只适用于 4.1.x 的 `PooledByteBufAllocator`，Netty 4.2 默认已换成 Adaptive 分配器。


8. 心跳 QPS = 连接数 ÷ 心跳间隔：10 万连接、10 秒一跳 = 10,000 次/秒；按每包 64 字节【假设】算，单向带宽约 0.61 MiB/s，请求加响应双向约 1.22 MiB/s——心跳的成本主要不在带宽，在每秒一万次的定时器触发与读写事件，所以心跳间隔能拉长就拉长、判定阈值与间隔错开（§6）。半包攒帧的最坏内存 = maxFrameLength × 连接数：帧上限 8192 字节、10 万连接时约 781 MiB；帧上限放宽到 1 MiB、1 万连接就是约 9.8 GiB——maxFrameLength 不是越大越安全，它乘上连接数就是解码器能攒出的内存上限，要与 §9.2 的直接内存预算成套算。


## 定量：心跳流量、每连接常驻内存与半包攒帧的账

§6 说了心跳要配、§9 算了线程与池化，本节把长连接规模化时的三笔账补上：心跳本身的流量、每连接常驻内存、半包攒帧的最坏内存。口径先明示：以下均为算术假设（心跳包大小、每连接对象占用都是假设值），不是压测数据，代入自家协议与堆转储实测后使用。

### 账①：心跳流量——带宽不大，事件量不小

心跳 QPS = 连接数 ÷ 心跳间隔。按每包 64 字节【假设】（魔数 + 类型 + 长度头的量级）：

| 连接数 | 间隔 10 秒 QPS | 单向带宽 | 间隔 30 秒 QPS |
|---|---|---|---|
| 10,000 | 1,000/秒 | 约 0.06 MiB/s | 约 333/秒 |
| 100,000 | 10,000/秒 | 约 0.61 MiB/s | 约 3,333/秒 |
| 1,000,000 | 100,000/秒 | 约 6.1 MiB/s | 约 33,333/秒 |

读法：带宽从来不是问题，事件量才是——10 万连接 10 秒一跳，就是每秒一万次定时器触发加读写事件，全部压在 §9.1 的 16 条 EventLoop 线程上。间隔从 10 秒拉到 30 秒，事件量直接降到三分之一；§6「间隔与判定阈值错开」之外再加一条：间隔本身按连接数定，连接越多间隔越要拉长，并给心跳加随机抖动错峰，避免整点齐发。

### 账②：每连接常驻内存——连接数先撞上的是这个乘法

一条空闲连接在 JVM 侧的常驻占用包括 Channel 对象、Pipeline、handler 状态与待读缓冲，假设合计约 8 KB/连接【假设量级，实际以堆转储为准】：1 万连接约 78 MiB，10 万连接约 781 MiB，100 万连接约 7.6 GiB——还没算 §9.4 的待发缓冲和内核侧 socket 缓冲。文件描述符是另一道硬墙：10 万连接就是 10 万个 fd，进程的 ulimit 必须先放到这个量级之上，否则连接数到不了内存账先到的位置。

### 账③：半包攒帧——maxFrameLength 乘连接数就是内存上限

`LengthFieldBasedFrameDecoder` 攒半包时，单连接最多攒到 maxFrameLength 才抛异常（§5）。最坏情况所有连接同时攒满：帧上限 8192 字节（§7 示例值）× 10 万连接 ≈ 781 MiB；帧上限放宽到 1 MiB × 1 万连接 ≈ 9.8 GiB，已经超过 §9.2 里 `-Xmx4g` 对应的 4 GiB 直接内存预算。结论：maxFrameLength 按协议真实最大帧定，不要「怕不够先给大」；它和连接数、直接内存上限是同一个乘法里的三个数。

### 账④：批量 flush 的系统调用账

小技巧节说攒一批只 flush 一次，定量版是：1,000 条消息逐条 `writeAndFlush` 是 1,000 次写系统调用，循环里只 `write`、结束 flush 一次是 1 次——差三个数量级。批量下发、心跳广播这类场景，flush 次数就是系统调用次数，先数这个再谈优化。

### 边界条件

- 8 KB/连接是量级假设：handler 链越长、每连接状态越多，实际值越大；上线前用堆转储按 Channel 实例数除总占用实测，别拿假设值做容量承诺。
- 心跳账假设所有连接都空闲；业务流量本身能替代心跳保活时（§6 读空闲判的是「无任何数据」），实际心跳量低于表中数字。
- 半包攒帧是全连接同时攒满的最坏口径，正常流量远达不到；但它决定了恶意或故障客户端能逼出的内存上限，防的是上限不是均值。

### 复算代码

```python
# 复算：本节定量数字（标准库 only；输入均为本节明示的算术假设）
for conns in [10_000, 100_000, 1_000_000]:
    qps = conns / 10
    print(conns, '心跳QPS', qps, '单向MiB/s', round(qps * 64 / 1048576, 2), '30秒间隔QPS', round(conns / 30))
for conns in [10_000, 100_000, 1_000_000]:
    print(conns, '常驻MiB', round(conns * 8 / 1024, 1))
print('攒帧 8192x10万 MiB', 8192 * 100_000 / 1048576)
print('攒帧 1MiBx1万 GiB', 1048576 * 10_000 / 1073741824)
print('flush 系统调用', 1000, 'vs', 1)
```

来源与核验（2026-12-16）：心跳与空闲检测机制沿用 §6、帧解码器参数沿用 §5、直接内存预算沿用 §9.2；本节数字均为明示假设下的算术推导，非实测。

【小技巧】给心跳加随机抖动错峰：所有连接同一时刻建连、同一间隔发心跳，会形成周期性的心跳尖峰，每 10 秒一波一万次事件砸在 EventLoop 上。启动心跳定时器时加一个 0 到间隔一半的随机偏移，尖峰就摊平了；账①的 QPS 是平均值，尖峰值能到平均值的数倍，错峰省的是峰值不是均值。

## 13. 关联知识

### 前置知识

- [Java IO 与 NIO](开发语言/Java/Java-IO与NIO.md)：本篇的原理底座，EventLoop 与 Selector 的对应关系（§2）须先理解 NIO 的大循环再看封装。
- [计算机网络](计算机基础/计算机网络.md)：TCP 字节流与粘包的根源（§5），以及 TCP 滑动窗口与 Netty 水位线的两层关系（§8）须先理解 TCP 再区分。
- [线程池](开发语言/Java/并发/线程池.md)：耗时业务扔到业务线程池的分工边界（§2），须先理解线程池再定 EventLoop 与业务线程池的分工。

- [Java IO 与 NIO](开发语言/Java/Java-IO与NIO.md)：本篇的原理底座，Buffer/Selector/零拷贝都在那里。
- [计算机网络](计算机基础/计算机网络.md)：TCP 字节流与粘包的根源。
- [线程池](开发语言/Java/并发/线程池.md)：业务线程池与 EventLoop 的分工边界。

## 深化补充一（2026-12-22）

### 基础知识补充

本节算 Netty 零拷贝与内存池的账。传统文件发送要经历磁盘到内核缓冲、内核到用户缓冲、用户到套接字缓冲、套接字到网卡四次拷贝与多次上下文切换。零拷贝用 sendfile 或 mmap 把路径缩短，数据不进用户空间。生活类比仓库直发客户，不经门店中转。逐步算：发送 1GB 文件，传统方式用户空间拷贝约 2GB 内存搬运；零拷贝省掉这 2GB，按内存带宽 20GB 每秒算省约 0.1 秒 CPU 时间，高并发下省的是整机吞吐。Netty 的 FileRegion 与 CompositeByteBuf 的逻辑合并都是此思想。

```mermaid
flowchart TD
    A[文件发送] --> B{传统拷贝还是零拷贝}
    B -->|传统| C[四次拷贝 多次切换]
    B -->|零拷贝| D[内核直达网卡]
    D --> E[省用户空间搬运]
    C --> F[CPU与带宽双耗]
```

### 深化知识

**账一：直接内存的分配账。** 堆外内存（DirectBuffer）避免了 IO 时堆内到堆外的额外拷贝，但分配与释放昂贵：一次分配要走系统调用并清零，微秒到毫秒级。Netty 内存池把大块内存切成小块复用，分配降到纳秒级指针操作。代价是引用计数管理，漏 release 就堆外内存泄漏，且不受 GC 及时回收，排查比堆内泄漏难得多。

**账二：事件循环的线程账。** 一个 EventLoop 线程管成千上万连接，非阻塞 IO 加多路复用，线程数约等于 CPU 核数。对比阻塞模型每连接一线程，1 万连接就是 1 万线程、每线程栈 1MB 共 10GB。代价是单个 handler 阻塞会拖死整个 EventLoop 上所有连接，耗时任务必须丢业务线程池。

**反例边界：** 零拷贝在需要加密、压缩等用户空间加工时失效，数据必须进用户空间；小数据包场景拷贝成本可忽略，系统调用次数才是主账。

复算代码（标准库 only）：

```python
size_gb = 1
saved_gb = size_gb*2
print('省搬运GB', saved_gb, '省时秒约', saved_gb/20)
print('阻塞模型1万线程栈GB', 10000*1/1024)
```

### 延伸知识

- 与[volatile与JMM](开发语言/Java/并发/volatile与JMM.md)衔接：事件循环单线程化绕开大量并发可见性问题。
- 与[分布式系统理论](计算机基础/分布式系统理论.md)衔接：网络 IO 是分布式通信的底座。

### 小技巧与冷知识

- ByteBuf 引用计数漏减是 Netty 第一大坑，开泄漏检测级别排查。
- 粘包拆包靠长度字段或分隔符解码器，TCP 本身无消息边界。

### 面试与自测（新增1问）

1. Netty 零拷贝省的是哪部分开销，什么场景失效？

参考答案：省数据进出用户空间的拷贝与上下文切换；需要加密压缩等用户空间加工时数据必须进用户空间，零拷贝失效。
