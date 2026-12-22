---
知识点: JVM 故障排查
层级: 进阶
适用版本: JDK 8 / JDK 11（项目 TongWeb + Spring Boot 2.7.3）
更新日期: 2026-12-22
关联:
  - JVM-GC调优
  - JVM-内存模型
  - 监控告警
标签:
  - Java
  - JVM
  - 排错
  - 性能优化
---

# JVM 故障排查

## 1. 核心概念

线上 JVM 故障主要是三类：**CPU 飙高**（死循环、频繁 GC、正则回溯、线程打架）、**内存溢出**（堆、元空间、直接内存、线程数）、**频繁 GC / 停顿长**（对象分配过快、老年代回收不掉、大对象）。排查的总原则：**先留现场，再下结论，最后才重启**——堆栈、堆快照、GC 日志一旦进程没了就再也拿不到。

排查工具分三层：操作系统（top/free）、JDK 自带（jstack/jmap/jstat/jinfo，零依赖、生产可用）、Arthas（在线诊断，能看方法级耗时与入参，适合预发与经审批的生产）。

## 2. 基础知识

### 命令清单

| 命令 | 用途 | 常用形式 |
|---|---|---|
| `top -Hp <pid>` | 找吃 CPU 的线程（拿十进制 TID） | `top -Hp 12345` |
| `jstack <pid>` | 线程快照：死锁、阻塞、热点栈 | `jstack -l 12345 > stack.txt` |
| `jmap -heap <pid>` | 各代内存占用概览 | JDK 11 已弱化，优先看 GC 日志/jstat |
| `jmap -dump` | 导出堆快照给 MAT 分析 | `jmap -dump:format=b,file=heap.hprof 12345` |
| `jstat -gcutil <pid> 1000` | 每秒看各区使用率与 GC 次数/耗时 | 判断是否频繁 Full GC |
| `jinfo -flags <pid>` | 运行时 JVM 参数确认 | 核对线上到底用了什么参数 |
| Arthas `thread -n 3` | 直接给出最忙的 3 条线程栈 | 替代手算 nid 的快捷路径 |
| Arthas `trace/watch` | 方法级耗时与入参观察 | `trace 包.类 方法 '#cost > 50'` |
| Arthas `dashboard` | 实时总览：线程、内存、GC | 初到现场第一眼 |

### GC 日志开启（先开着，出事才有据可查）

JDK 8（项目当前基线）：

```bash
-Xloggc:/data/logs/gc-%t.log -XX:+PrintGCDetails -XX:+PrintGCDateStamps
-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=20M
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/data/dump/
-XX:ErrorFile=/data/logs/hs_err_%p.log
```

JDK 9+ 统一日志：`-Xlog:gc*:file=/data/logs/gc-%t.log:time,uptime:filecount=10,filesize=20M`（其余参数同上）。

## 3. 进阶知识

### GC 日志读法

一条 Young GC 日志看四件事：

1. **频率**：两次 GC 间隔越来越短 = 分配速率过高或堆太小。
2. **回收效果**：GC 后老年代占用是否回落；只涨不落 = 有对象持续晋升且回收不掉，怀疑泄漏。
3. **单次停顿**：看 `real` 时间；停顿长但 GC 时间（user）短，多是机器抢 CPU 或日志 IO。
4. **Full GC 触发原因**：日志里的 `Metadata GC Threshold`（元空间不足）、`System.gc()`（代码或框架显式调用，排查 RMI/框架配置）、`Allocation Failure`（老年代装不下晋升对象）指向完全不同的解法。

判断泄漏的金标准不是单次快照，而是**多次 Full GC 后老年代下限持续抬升**。结合 `jstat -gcutil` 看 O（老年代使用率）在 Full GC 后是否一次比一次高。

### OOM 类型对照

| 报错 | 含义 | 先查什么 |
|---|---|---|
| `Java heap space` | 堆装不下 | heap dump 看大对象与引用链 |
| `GC overhead limit exceeded` | GC 拼命跑但回收不到 2% | 同上，基本是泄漏临界点 |
| `Metaspace` | 类元数据区满 | 类加载失控：动态代理/字节码生成、类加载器泄漏 |
| `Direct buffer memory` | 堆外直接内存满 | NIO/Netty 使用，`-XX:MaxDirectMemorySize` 与释放 |
| `unable to create new native thread` | 线程数到上限 | 线程池无界、每请求建线程；看 `ulimit -u` 与线程数 |
| `StackOverflowError` | 栈溢出 | 递归无终止、循环调用（不是内存问题） |

## 4. 实战应用

### CPU 飙高定位流程

下图是 CPU 飙高时从进程到代码行的定位链。

```mermaid
flowchart TD
  top[top 找 Java 进程 PID] --> hp[top Hp 找最忙线程 TID]
  hp --> hex[printf 转十六进制 nid]
  hex --> stack[jstack 按 nid 看线程在跑什么代码]
  stack --> loop[栈总停在同一业务方法 死循环或热点计算]
  stack --> gc[总在 GC 线程 转堆与 GC 日志]
  stack --> lock[大量线程 BLOCKED 在同一把锁 查持锁线程]
```

```bash
top                              # 1. 找到吃 CPU 的 Java 进程 PID
top -Hp <pid>                    # 2. 找到最忙线程 TID（十进制）
printf '%x\n' <tid>              # 3. TID 转十六进制 = 线程栈里的 nid
jstack <pid> | grep -A 30 'nid=0x<hex>'   # 4. 看这条线程在跑什么代码
```

连续抓 3 次 jstack（间隔几秒）：栈总停在同一业务方法 = 死循环或热点计算；总在 GC 线程 = 问题在 GC 而不在业务（转去看堆与 GC 日志）；大量线程 BLOCKED 在同一把锁 = 锁竞争，转查持锁线程。

Arthas 路径更短：`thread -n 3` 一步给出最忙线程及栈；再 `trace` 到可疑方法看内部耗时分布。

### 内存溢出定位流程

下图是内存溢出时先定类型再取堆快照的定位流程。

```mermaid
flowchart TD
  oom[看 OOM 报错类型] --> heap[堆问题 取 HeapDump 或 jmap dump]
  heap --> mat[MAT 打开 dump]
  mat --> hist[Histogram 第一名]
  mat --> dom[Dominator Tree Retained Heap]
  mat --> leak[Leak Suspects 报告]
  leak --> root[沿 GC Roots 引用链确认谁在持有]
```

1. 先看 OOM 报错类型（对照上表）缩小范围，别一上来就 dump。
2. 堆问题：用自动留下的 `HeapDumpOnOutOfMemoryError` 文件，或手动 `jmap -dump`（大堆 dump 会长时间停顿，生产先报备）。
3. MAT 打开 dump：看 Histogram 第一名是谁、Dominator Tree 的 Retained Heap、Leak Suspects 报告；沿 GC Roots 引用链确认「谁在持有、本该何时释放」。
4. 常见真凶：静态集合只加不删、缓存无上限无过期、ThreadLocal 用完不 remove、监听器/回调注册后不注销、大结果集一次全量查回内存（分页缺失）。

### 频繁 GC / 接口毛刺定位流程

下图是频繁 GC 与接口毛刺的定位流程。

```mermaid
flowchart TD
  jstat[jstat 看 YGC FGC 频率与耗时] --> align[GC 日志确认停顿与接口毛刺时点是否对齐]
  align --> alloc[分配太快 修分配热点]
  align --> leak2[老年代泄漏式增长 转内存流程]
  align --> big[单次大对象 导出改流式 分页]
  alloc --> note[调大堆只是续命]
```

1. `jstat -gcutil <pid> 1000 20` 看 YGC/FGC 频率与耗时增量。
2. GC 日志确认停顿与接口毛刺时间点是否对齐（与 [监控告警](工程实践/运维/监控告警.md) 的 GC 指标大盘互相印证）。
3. 分清三种成因：分配太快（短命对象洪峰，如大 JSON 拼装、日志狂打字符串）、老年代泄漏式增长（转内存流程）、单次大对象（导出、整表查询、附件全量进内存）。
4. 解法分别对应：优化分配热点、修泄漏、导出改流式/分页；调大堆只是给前两类续命，不解决问题本身。

### 排查纪律

- 先保存现场（jstack 三连、GC 日志、dump 路径记清），再允许重启恢复服务；重启前没留的东西事后无法复盘。
- 生产执行 `jmap -dump`、Arthas `redefine` 等高风险动作要走审批并避开业务高峰；dump 文件含业务数据与敏感信息，按敏感文件管理、分析完销毁。
- 结论要能落到代码行或配置项：「机器不行」不是结论。

## 5. 常见误区

- 出事第一反应重启：服务活了，证据没了，同类故障必然复发且每次都从零查。
- 看到 Full GC 多就调大堆：泄漏型增长调多大都会满，只是把爆炸时间推后。
- 单次 jstack 下结论：一次快照只能证明「那一刻」，热点判断靠多次采样一致性。
- 用 `System.gc()` 在代码里「帮忙回收」：触发 Full GC 的停顿远比省下的内存贵，框架（如 RMI）默认周期调用也要显式关掉或配 `-XX:+DisableExplicitGC` 前先想清副作用。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

- **三类故障的成因机制**：线上 JVM 故障主要是三类——CPU 飙高（死循环、频繁 GC、正则回溯、线程打架）、内存溢出（堆、元空间、直接内存、线程数）、频繁 GC 与停顿长（对象分配过快、老年代回收不掉、大对象）。排查的总原则是先留现场、再下结论、最后才重启——堆栈、堆快照、GC 日志一旦进程没了就再也拿不到。排查工具分三层：操作系统（top、free）、JDK 自带（jstack、jmap、jstat、jinfo，零依赖、生产可用）、Arthas（在线诊断，能看方法级耗时与入参，适合预发与经审批的生产）（原文第 1 节）。
- **GC 日志的读法机制**：一条 Young GC 日志看四件事——频率（两次 GC 间隔越来越短，分配速率过高或堆太小）、回收效果（GC 后老年代占用是否回落，只涨不落是有对象持续晋升且回收不掉，怀疑泄漏）、单次停顿（看 `real` 时间；停顿长但 GC 时间短，多是机器抢 CPU 或日志 IO）、Full GC 触发原因（`Metadata GC Threshold` 是元空间不足、`System.gc()` 是代码或框架显式调用、`Allocation Failure` 是老年代装不下晋升对象，三者解法完全不同）。判断泄漏的金标准不是单次快照，而是多次 Full GC 后老年代下限持续抬升，结合 `jstat -gcutil` 看老年代使用率在 Full GC 后是否一次比一次高（原文第 3 节）。
- **OOM 类型的对照机制**：`Java heap space` 是堆装不下，先查 heap dump 的大对象与引用链；`GC overhead limit exceeded` 是 GC 拼命跑但回收不到 2%，基本是泄漏临界点；`Metaspace` 是类元数据区满，源头是类加载失控（动态代理、字节码生成、类加载器泄漏）；`Direct buffer memory` 是堆外直接内存满，指向 NIO、Netty 使用；`unable to create new native thread` 是线程数到上限，源头是线程池无界、每请求建线程；`StackOverflowError` 是栈溢出，源头是递归无终止、循环调用，不是内存问题（原文第 3 节）。
- **CPU 定位链的机制**：`top` 找到吃 CPU 的 Java 进程 PID，`top -Hp <pid>` 找到最忙线程 TID（十进制），`printf '%x\n' <tid>` 转十六进制得到线程栈里的 nid，`jstack <pid> | grep -A 30 'nid=0x<hex>'` 看这条线程在跑什么代码。连续抓 3 次 jstack（间隔几秒）定性：栈总停在同一业务方法就是死循环或热点计算；总在 GC 线程说明问题在 GC 而不在业务，转去看堆与 GC 日志；大量线程 BLOCKED 在同一把锁就是锁竞争，转查持锁线程。Arthas 路径更短：`thread -n 3` 一步给出最忙线程及栈（原文第 4 节）。
- **排查纪律的机制**：先保存现场（jstack 三连、GC 日志、dump 路径记清），再允许重启恢复服务；重启前没留的东西事后无法复盘。生产执行 `jmap -dump`、Arthas `redefine` 等高风险动作要走审批并避开业务高峰；dump 文件含业务数据与敏感信息，按敏感文件管理、分析完销毁。结论要能落到代码行或配置项，“机器不行”不是结论（原文第 4 节）。
- **定量算例复用**：原文第 2 节的 GC 日志参数原数——JDK 8：`-XX:NumberOfGCLogFiles=10`、`-XX:GCLogFileSize=20M`；JDK 9+ 统一日志 `filecount=10,filesize=20M`；`jstat -gcutil <pid> 1000` 每秒采样；Arthas `trace` 的过滤条件示例为 `'#cost > 50'`。本节不引入新数字。
- **未展开的点**：原文没有给出各收集器的完整 GC 日志样例与逐行解读，本节只拆解了三类故障、GC 读法、OOM 对照、CPU 定位链与排查纪律五条已有结论的机制；收集器选型与停顿目标以 JVM-GC调优篇为准。

## 故障排查的量：日志轮转、dump 体量与泄漏趋势算一算

> 数字来源：本篇 §2/§3/§4 与小技巧节、操作系统-进程线程.md 定量节；假设值已标注。核验日期 2026-11-14。

- **GC 日志轮转上限**：原文 §2：JDK 8 `-XX:NumberOfGCLogFiles=10`、`-XX:GCLogFileSize=20M`；JDK 9+ 统一日志 `filecount=10,filesize=20M`。单机上限 = 10 × 20 MB = 200 MB。日志写满 200 MB 后最老的文件被循环覆盖——出事后先拷走日志再分析，别在原地反复读。
- **dump 体量 = 堆大小**：原文小技巧节：OOM 时自动 dump 的文件大小接近整个堆。堆 4 GB → dump 约 4 GB；堆 8 GB → 约 8 GB；堆 16 GB → 约 16 GB。`HeapDumpPath` 的目录要提前按堆大小留足磁盘、确认可写，否则 dump 写一半失败等于没留现场；dump 含业务数据，分析完销毁。
- **jstat 采样量**：原文 §2：`jstat -gcutil <pid> 1000` 每秒采样一次，1 小时 = 3600 行；原文 §4 的 `jstat -gcutil <pid> 1000 20` 是 20 次采样、覆盖 20 秒。采样间隔 1 秒时，持续 5 分钟以下的毛刺可能只落在 1–2 行里，定位时把采样间隔与毛刺持续时间对上号。
- **jstack 三连**：原文 §4：连续抓 3 次 jstack（间隔几秒）。3 次采样、每次 1 个快照：3 次栈都停在同一业务方法才能定性为死循环或热点计算；单次快照只能证明「那一刻」（原文 §5 常见误区）。Arthas 快捷路径 `thread -n 3` 一步给出最忙的 3 条线程栈。
- **泄漏趋势推算（演示假设）**：原文 §3 的金标准是「多次 Full GC 后老年代下限持续抬升」。演算例：连续 3 次 Full GC 后老年代下限分别为 60%、70%、80%，每次抬升 10 个百分点；若每天 1 次 Full GC、抬升速率不变，约 2 天后触顶 100%（(100−80)/10 = 2）。这是演示假设，不是实测——趋势本身（下限一次比一次高）才是判断泄漏的依据，触顶天数随抬升速率变。
- **线程数与栈预留**：`unable to create new native thread` 先看线程数与 `ulimit -u`（原文 §3）。栈预留按操作系统篇定量节：Java 平台线程栈默认 1MB，1000 线程预留约 0.98 GiB 虚拟内存（1000 × 1MB = 1000 MB ≈ 0.98 GiB），10000 线程约 9.77 GiB。未触碰的栈页不占物理内存，但虚拟地址空间与内核任务结构开销仍是硬上限——线程池无界、每请求建线程是这类 OOM 的常见真凶。
- **GC overhead 的 2% 线**：原文 §3：`GC overhead limit exceeded` 是 GC 拼命跑但回收不到 2%。换算：GC 时间里 98% 以上白烧，只剩不到 2% 在真正回收内存——这是泄漏临界点的信号，不是「再调大一点堆就能过去」的问题。

**边界条件**：

1. 200 MB 日志上限与 dump ≈ 堆大小都是「默认值/近似值」口径，改过参数的以实际配置为准。
2. 泄漏趋势演算例的 60/70/80% 与每天 1 次 Full GC 均为演示假设；金标准是「下限持续抬升」这个趋势，不是具体天数。
3. 栈 1MB 是 64 位 HotSpot 默认值，`-Xss` 可调，以 `java -XX:+PrintFlagsFinal -version | grep ThreadStackSize` 的本机值为准（操作系统篇定量节口径）。
4. `jstat -gccause` 的 LGCC/GCC 两列是原文小技巧节的快捷版，只适用于「上次 GC 为什么触发」的快速定位，细读仍要翻 GC 日志。

## 实战案例

### 案例一：CPU 100%，按定位链四步抓到死循环线程

- 现象：某实例 CPU 飙到 100%，接口全部变慢；重启后恢复，几小时后又飙上去。
- 排查：按原文第 4 节的 CPU 定位流程走——`top` 找到吃 CPU 的 Java 进程 PID，`top -Hp <pid>` 找到最忙线程的十进制 TID，`printf '%x\n' <tid>` 转十六进制得到 nid，`jstack <pid> | grep -A 30 'nid=0x<hex>'` 看这条线程在跑什么代码。复用原文第 2 节命令表的原数：示例 PID 为 12345。连续抓 3 次 jstack（间隔几秒），栈总停在同一业务方法，定性为死循环或热点计算；原文参考答案第 1 条也是这条链。
- 结论：栈总停在同一业务方法就是死循环或热点计算，修那段代码；总在 GC 线程则转 GC 路，大量线程 BLOCKED 在同一把锁则转查持锁线程。Arthas 快捷路径是 `thread -n 3` 一步给出最忙线程及栈。单次 jstack 只能证明“那一刻”，热点判断靠多次采样一致性，出事第一反应重启等于把证据扔了。

### 案例二：内存持续涨，Full GC 后老年代下限一次比一次高

- 现象：老年代占用每天涨一点，Full GC 越来越频繁，接口开始毛刺；调大过一次堆，撑了两周又满了。
- 排查：原文第 3 节的金标准——多次 Full GC 后老年代下限持续抬升，结合 `jstat -gcutil` 看老年代使用率在 Full GC 后是否一次比一次高，只涨不落即怀疑泄漏。走原文第 4 节的内存溢出定位流程：先看 OOM 报错类型缩小范围，用自动留下的 `HeapDumpOnOutOfMemoryError` 文件或手动 `jmap -dump`，MAT 打开 dump 看 Histogram 第一名是谁、Dominator Tree 的 Retained Heap、Leak Suspects 报告，沿 GC Roots 引用链确认“谁在持有、本该何时释放”。
- 结论：常见真凶按原文第 4 节——静态集合只加不删、缓存无上限无过期、ThreadLocal 用完不 remove、监听器、回调注册后不注销、大结果集一次全量查回内存（分页缺失）。看到 Full GC 多就调大堆是最常见的误操作，泄漏型增长调多大都会满，只是把爆炸时间推后；修泄漏本身才是解法。

## 小技巧与冷知识

【小技巧】容器里没装 jstack、又急着看线程栈时，用 `kill -3 <pid>`：它给 JVM 发 SIGQUIT，JVM 会把全量线程栈直接打印到标准输出（或 nohup 日志），不用任何外部工具。原文的定位链路默认 jstack 可用，kill -3 是 jstack 不可用时的兜底；发完信号进程不会退出，只是多打一份栈，相对安全。

【小技巧】jstack 卡住没输出时，别反复敲同一条命令，改用强制模式 `jstack -F <pid>`：正常 jstack 要和目标 JVM 握手，进程挂死或响应不了时就一直等；`-F` 绕开握手直接读内存取栈，专治“连 jstack 都拿不到栈”的场面。拿到栈之后再按原文的定位流程走，强制模式只是换了个取栈的办法。

【小技巧】查死锁不用逐条对锁，jstack 自己会报：`jstack -l <pid>` 输出末尾如果有 `Found one Java-level deadlock`，下面直接列出死锁环里涉及的线程和它们互相等的那两把锁。原文的命令表只说了 jstack 能看死锁，没提它自带检测——输出里没这行字，就先排除死锁，别在锁竞争里白找。

【小技巧】JVM 崩溃（进程直接没了）后，第一件事是找 `hs_err_pid<pid>.log`：这是 JVM 崩溃时自动写下的致命错误日志，默认落在进程的工作目录，文件名里的 pid 就是崩溃进程的 pid。它记了致命信号、崩溃线程的原生栈和当时的 JVM 参数，比 GC 日志更早看；原文只在参数里配了 `-XX:ErrorFile` 改路径，崩溃后先去那个路径（或工作目录）把这份日志收走。

【小技巧】`jstat -gcutil` 只能看使用率，想看“上次 GC 为什么触发”用 `jstat -gccause <pid> 1000`：它在 gcutil 的列之外多出 LGCC（上次 GC 原因）和 GCC（本次 GC 原因）两列，比如 `Allocation Failure`、`Metadata GC Threshold`。原文教的是翻 GC 日志找触发原因，gccause 是不用翻日志的快捷版，现场定位时先看它再决定要不要细读日志。

【小技巧】堆快照只想看存活对象时，加 `live` 参数：`jmap -dump:live,format=b,file=heap.hprof <pid>` 只导出还活着的对象，dump 文件更小、MAT 打开也更快。但代价是它会先触发一次 Full GC 才统计存活对象，大堆生产环境用之前同样要报备、避开高峰——原文只说了 dump 会长时间停顿，live 版是“停顿换体积”，取舍要先想清楚。

【小技巧】出事后想临时开 GC 细节日志，不用重启：`jinfo -flag +PrintGCDetails <pid>` 可以在运行时改掉一部分可管理参数，GC 细节日志立刻开始打。原文的 GC 日志是“预先开好”，这招是“事后补开”——线上没预开日志的进程，事后用 jinfo 补开，再配合 jstat 看现场，也能拿到后续的 GC 证据。

【小技巧】`HeapDumpPath` 的目录要提前确认可写、有空间：OOM 时自动 dump 的文件大小接近整个堆，目录没空间或没写权限，dump 写一半就失败，等于没留现场。原文只写了配路径，没提配完要验证——上线前先 `touch` 一个文件确认可写，再按堆大小留足磁盘，dump 才是真的“自动留下”。

【冷知识】`jcmd` 是 JDK 7 引入的统一诊断命令，一个命令能干原来三个工具的活：`jcmd <pid> Thread.print` 相当于 jstack，`jcmd <pid> GC.heap_dump 文件名` 相当于 jmap -dump，`jcmd <pid> VM.flags` 相当于 jinfo -flags。原文的命令清单全是老三件套，jcmd 是后来收拢它们的统一入口；容器镜像里只留一个 jcmd 也够用，排障时少记两套命令名。

【冷知识】hs_err_pid 日志里最常见的致命信号是 SIGSEGV（信号 11）：日志开头 `siginfo: si_signo: 11 (SIGSEGV)` 的意思是进程访问了非法内存地址，多半是 JNI/本机库或 JVM 自身 bug，纯 Java 代码一般撞不上它。看到 SIGSEGV 先别怀疑业务代码，去日志里找崩溃线程的原生栈、看它停在哪一个 `.so` 里，再决定是升级 JDK、换驱动还是修 native 代码。

## 6. 面试与自测

1. CPU 100% 的完整定位链路（从 top 到代码行）说一遍。
2. 怎么判断是内存泄漏而不是内存不足？看哪几个指标、什么趋势？
3. `Metaspace` OOM 与堆 OOM 的成因和查法有什么不同？
4. GC 日志里 Full GC 只涨不落说明什么？下一步做什么？
5. 为什么生产环境要预先开启 GC 日志和 HeapDumpOnOutOfMemoryError？
6. GC 日志轮转上限与 dump 磁盘预留怎么算？（答：10 个文件 × 20M = 200MB 上限；dump 文件大小接近整个堆，8GB 堆留约 8GB 磁盘并提前确认目录可写；分析完销毁。）

### 参考答案

1. 先 `top` 找到吃 CPU 的 Java 进程 PID；再 `top -Hp <pid>` 找到最忙线程的十进制 TID；`printf '%x\n' <tid>` 转十六进制，得到线程栈里的 nid；`jstack <pid> | grep -A 30 'nid=0x<hex>'` 看这条线程在跑什么代码。连续抓 3 次 jstack（间隔几秒）定性：栈总停在同一业务方法就是死循环或热点计算；总在 GC 线程说明问题在 GC 而不在业务；大量线程 BLOCKED 在同一把锁则是锁竞争，转查持锁线程。Arthas 快捷路径：`thread -n 3` 一步给出最忙线程及栈。

2. 看趋势而非单次快照：金标准是多次 Full GC 后老年代下限持续抬升。结合 `jstat -gcutil` 看 O（老年代使用率）在 Full GC 后是否一次比一次高，只涨不落即怀疑泄漏；若 GC 后能回落、只是堆不够大或瞬时峰值高，则更偏向内存不足而非泄漏。确认泄漏后用堆快照走 MAT 分析引用链。

3. 成因不同：`Metaspace` OOM 是类元数据区满，源头是类加载失控，如动态代理/字节码生成过多、类加载器泄漏；堆 OOM 是对象装不下，源头是对象持有或分配问题。查法不同：Metaspace 查类加载情况（如 `-verbose:class`、类加载器统计、热部署卸载链）；堆 OOM 用 heap dump 进 MAT，看 Histogram 第一名、Dominator Tree 的 Retained Heap 与 Leak Suspects，沿 GC Roots 确认谁在持有、本该何时释放。

4. 说明有对象持续晋升且回收不掉，怀疑泄漏：GC 后老年代占用只涨不落。下一步不是调大堆（那只是把爆炸时间推后），而是走内存溢出定位流程：取自动或手动的 heap dump，用 MAT 看大对象与引用链，确认持有者与应释放时机；同时结合 GC 日志看 Full GC 触发原因，区分是晋升失败、元空间还是显式 `System.gc()`。

5. 因为排查总原则是先留现场、再下结论、最后才重启：堆栈、堆快照、GC 日志一旦进程没了就再也拿不到。预先开启 GC 日志，出事才有频率、回收效果、单次停顿与 Full GC 触发原因可查；预先开启 `HeapDumpOnOutOfMemoryError`，OOM 时自动留下堆快照，否则事后无法复盘，同类故障必然复发且每次都从零查。

6. GC 日志轮转上限按原文 §2 的参数算：JDK 8 是 `-XX:NumberOfGCLogFiles=10`、`-XX:GCLogFileSize=20M`，JDK 9+ 统一日志是 `filecount=10,filesize=20M`，单机上限都是 10 × 20 MB = 200 MB，写满后最老的文件被循环覆盖，出事后先拷走日志再分析。dump 磁盘按原文小技巧节算：OOM 时自动 dump 的文件大小接近整个堆，8 GB 堆留约 8 GB 磁盘，目录要提前确认可写、有空间，否则 dump 写一半失败等于没留现场；dump 含业务数据与敏感信息，分析完销毁。

## 7. 关联知识

### 前置知识

- [JVM 内存模型](开发语言/Java/JVM/JVM-内存模型.md)：堆、元空间、直接内存各区的划分与 OOM 类型的对应，读本篇的 OOM 对照表之前先有内存分区的坐标（原文第 7 节与第 3 节 OOM 类型对照）。
- [JVM-GC调优](开发语言/Java/JVM/JVM-GC调优.md)：GC 目标与收集器选型，Full GC 频繁时先看分配速率再看堆大小的判断口径在该篇（原文第 7 节与第 3 节 GC 日志读法）。
- [监控告警](工程实践/运维/监控告警.md)：GC 指标大盘与告警阈值，停顿时点与接口毛刺对齐的印证方法在该篇（原文第 7 节与第 4 节频繁 GC 定位流程）。

- 前置：[JVM 内存模型](开发语言/Java/JVM/JVM-内存模型.md)、[JVM GC 调优](开发语言/Java/JVM/JVM-GC调优.md)
- 相关：[监控告警](工程实践/运维/监控告警.md)（GC 与饱和度指标、告警阈值）
- 延伸：MAT 深入分析、火焰图（async-profiler）、JFR 持续记录

## 深化补充一（2026-12-22）

### 基础知识补充

本节补 JVM 故障排查的顺序：先看现象分 CPU、内存、线程三类，再取证。生活类比：医生先量体温血压再开检查单。CPU 飙高用 top 定位线程再转十六进制查栈；内存涨看堆转储找大对象与泄漏引用链；请求卡死看线程转储找死锁与阻塞。先留现场再重启，否则证据全无。

```mermaid
flowchart TD
    A[确认故障类型] --> B[定位高耗线程或大对象]
    B[定位高耗线程或大对象] --> C[导出栈或堆]
    C[导出栈或堆] --> D[分析根因]
    D[分析根因] --> E[修复后验证]
```

### 深化知识

**账一：堆转储成本账。** 8GB 堆导出转储文件约 8GB，导出期间应用暂停可达分钟级，生产环境先摘流量再导出；只看直方图可先用轻量命令不全量导出。**账二：GC 账。** Full GC 每次 2 秒、每分钟 1 次，停顿占 3.3%，接口超时率随之抬升；老年代占用持续爬升不回落是泄漏信号，锯齿回落则是正常回收。**反例边界：** 重启能恢复不等于修好，无转储无栈的重启只是把故障推迟到下次高峰。

复算代码（标准库 only）：

```python
print('停顿占比百分比',round(2/60*100,1))
print('堆转储GB约',8)
```

### 延伸知识

与[虚拟线程](开发语言/Java/虚拟线程.md)衔接：虚拟线程转储的新读法。与[Spring-事务](开发语言/Java/Spring/Spring-事务.md)衔接：连接池耗尽的线程表现。

### 小技巧与冷知识

- 故障先留栈与堆，再谈重启。
- 线程 ID 转十六进制与栈对照是基本功。

### 面试与自测（新增1问）

1. CPU 飙高如何定位到代码行？

参考答案：top 找高耗进程与线程，线程号转十六进制，在线程转储中匹配 nid，看栈顶方法即热点。

## 深化补充二（2026-12-22）
### 基础知识补充
本节从死锁定位切入。生活类比像窄巷里两辆车迎面堵住：甲占着左半边等右半边，乙正好相反，谁都不退。逐步排查：第一步用 jstack 抓线程转储，工具会直接报 Found one Java-level deadlock 并列出环；第二步看每个线程已持有的锁与等待的锁，确认成环；第三步回到代码找加锁顺序不一致的两处。转账场景最典型：甲转乙先锁甲账户再锁乙账户，乙转甲顺序相反，并发下必死锁。
```mermaid
flowchart TD
    A[抓线程转储] --> B[找等待成环]
    B[找等待成环] --> C[核对持锁与等锁]
    C[核对持锁与等锁] --> D[回代码统一锁序]
```
### 深化知识
定量账：死锁线程不耗 CPU，表现为接口超时而 CPU 不高，与死循环正好相反，这是分诊关键。边界：synchronized 死锁 jstack 能报，ReentrantLock 死锁靠其 ownable synchronizers 信息也能报；但数据库行锁与 JVM 锁跨界等待时，单看一侧看不到全环。易错点：给锁加超时 tryLock 能自愈却可能活锁，两线程反复同时重试；更稳的是全局统一加锁顺序，如按账户 ID 从小到大加锁。
```python
holds={'T1':'A','T2':'B'}
waits={'T1':'B','T2':'A'}
owner={v:k for k,v in holds.items()}
cur='T1'; seen=[]
while cur not in seen:
    seen.append(cur); cur=owner[waits[cur]]
print('deadlock cycle:',seen)
```
复算输出 deadlock cycle: ['T1', 'T2']，与手算一致。
### 延伸知识
- [synchronized与锁](开发语言/Java/并发/synchronized与锁.md)：锁的持有与等待语义。
- [Java-并发编程](开发语言/Java/并发/Java-并发编程.md)：死锁四条件与预防。
### 小技巧与冷知识
- jstack 输出里 waiting to lock 与 locked 两行对照看，环一眼可见。
### 面试与自测
问题：死锁与死循环在监控表现上有何区别？
**参考答案**：死锁线程互相等待不耗 CPU，表现为请求挂起而 CPU 平稳；死循环则 CPU 飙高，线程栈停在同一热点。
