---
知识点: Stream 与 Optional
层级: 基础
适用版本: JDK 8+
更新日期: 2026-12-31
关联:
  - Java
标签:
  - Java
  - 实践
---

# Stream 与 Optional

## 1. Stream：集合管道

下图是原文的 Stream 管道：数据源经惰性的中间操作，到终端操作才真正跑起来。

```mermaid
flowchart LR
    A[数据源 集合 数组 IO] --> B[中间操作 filter map sorted limit 惰性]
    B --> C[终端操作 collect forEach reduce count]
    C --> D[整条管道真正跑起来]
```

Stream 是对集合的声明式处理管道：你描述「要什么」，不写「怎么遍历」。一条管道由三部分组成：数据源（集合/数组/IO）、中间操作（`filter`、`map`、`sorted`、`limit` 等，惰性求值，只登记不执行）、终端操作（`collect`、`forEach`、`reduce`、`count` 等，触发整条管道真正跑起来）。理解惰性求值是理解 Stream 行为的关键：没有终端操作，中间操作一行都不执行。

```java
// Stream：集合管道，一行顶五行 for
List<String> names = users.stream()
    .filter(u -> u.getAge() >= 18)
    .sorted(Comparator.comparing(User::getScore).reversed())
    .limit(10)
    .map(User::getName)
    .collect(Collectors.toList());
```

常用操作速记：

- `filter` 过滤；`map` 一对一转换；`flatMap` 一对多再拉平（拆嵌套集合、把 `Stream<Optional<T>>` 摊平都靠它）。
- `distinct` 去重（依赖 equals/hashCode）；`sorted` 排序；`peek` 只用于调试打印，别在里面改状态。
- 终端：`collect(Collectors.toList()/toMap()/groupingBy())` 分组聚合是业务里最常用的；`reduce` 做累计计算；`anyMatch/allMatch/noneMatch` 做判断；`findFirst/findAny` 返回 Optional。
- 基本类型流 `IntStream/LongStream/DoubleStream` 避免装箱，`IntStream.range(0, n)` 替代带下标的 for 很顺手。

分组与收集的例子（业务高频）：

```java
// 按状态分组统计金额
Map<Integer, BigDecimal> sumByStatus = orders.stream().collect(
    Collectors.groupingBy(Order::getStatus,
        Collectors.reducing(BigDecimal.ZERO, Order::getAmount, BigDecimal::add)));

// toMap 必须处理 key 冲突，否则重复 key 直接抛异常
Map<Long, User> byId = users.stream().collect(
    Collectors.toMap(User::getId, u -> u, (a, b) -> a)); // 冲突保留先出现的
```

## 2. 并行流的取舍

下图是并行流的取舍：只在数据量大、单元素处理重、无共享状态时才考虑，阻塞 IO 不能放公共池。

```mermaid
flowchart TD
    A[parallelStream] --> B{数据量大 单元素处理重 无共享状态}
    B --> C[可考虑并行 实测对比]
    B --> D[默认不用串行]
    A --> E[共用 ForkJoinPool 公共池]
    E --> F[阻塞 IO 会拖累同 JVM 其他并行流]
```

`parallelStream()` 把任务拆给 ForkJoinPool 公共池跑。听起来免费提速，实际只在「数据量大、单元素处理重、且无共享状态」时才划算；普通业务集合（几百几千条、元素处理就是简单取值判断）并行化的拆分调度开销反而更慢（经验）。更危险的是它共用全局公共池，在里面做阻塞 IO 会拖累同 JVM 里其他并行流。结论：默认不用，确认是 CPU 密集大批量再考虑，并实测对比。

## 3. Optional：把「可能没有」写进类型

下图是原文的 Optional 取值链：ofNullable 包装后 map 逐层取值，空时用 orElse 给默认值。

```mermaid
flowchart LR
    A[ofNullable user] --> B[map 取 Address]
    B --> C[map 取 City]
    C --> D[orElse 未知]
```

`Optional` 的设计意图是做**方法返回值**：调用方从签名上就知道结果可能为空，必须显式处理，而不是靠文档和自觉判空。

```java
// Optional：告别 != null 金字塔
String city = Optional.ofNullable(user)
    .map(User::getAddress)
    .map(Address::getCity)
    .orElse("未知");
```

- 创建：`Optional.of(x)`（x 为 null 直接抛异常，用于确非空）、`ofNullable(x)`（可能空）、`Optional.empty()`。
- 取值：`orElse(默认值)` 参数会**总是先求值**，默认值构造贵时用 `orElseGet(() -> ...)` 惰性构造；没有就该报错时用 `orElseThrow(() -> new BizException("..."))`，别调 `get()`——`get()` 在空时抛 `NoSuchElementException`，和 NPE 一样难定位。
- 组合：`map` 里别再 `return null`，用 `flatMap` + `Optional` 保持链式（返回 Optional 的 getter 用 flatMap 接）；`filter` 可在链上加条件；`ifPresentOrElse`（JDK 9+）处理「有则消费、无则兜底」。
- JDK 版本差异：`stream()`（把 Optional 转成 0/1 元素流）是 JDK 9+ 才有，JDK 8 项目别写。

## 4. 常见误区

- **Stream 复用**：Stream 是"用一次就废"，复用同一个 stream 会抛 `IllegalStateException`（已被操作或关闭）。需要重复处理就每次从集合重新 `.stream()`。
- **拿 Optional 当字段和入参**：实体字段、DTO 入参不要用 Optional 包——序列化框架支持参差、语义也错（入参缺失与值为 null 是两回事）；Optional 只做返回值。
- **Optional 判空写回老样子**：`if (opt.isPresent()) { x = opt.get(); }` 等于白用；用 `map/orElse` 链或 `ifPresent` 消费。
- **在 Stream 里改外部状态**：`forEach` 里往外部 List 里 add 是并发不安全且语义不清的，收集结果一律走 `collect`。
- **排序稳定性**：对已按某字段排序的流再 `sorted` 其他字段，Stream 对有序流保证稳定排序，List 流就是有序的，这点可以依赖。
- 性能敏感的大循环还是老 for，Stream 的可读性优先于那点性能——前提是先确认它真是热点，别凭感觉在业务代码里到处回退 for。


## 实战案例

### 案例一：toMap 遇到重复 key 直接抛异常，报表接口偶发 500

- 现象：按用户 id 建 Map 的接口平时正常，某天两个同名用户的数据一进来就抛异常，接口直接 500；复现时发现是 `Collectors.toMap(User::getId, u -> u)` 在 key 重复时没有合并函数。
- 排查：原文第 1 节的规则——toMap 必须处理 key 冲突，否则重复 key 直接抛异常。复用原文第 1 节的例子写法：`Collectors.toMap(User::getId, u -> u, (a, b) -> a)`，冲突保留先出现的；不写第三个参数，重复 key 时收集器没有合并策略，只能抛异常。
- 结论：toMap 一律写上合并函数，冲突策略按业务定（保留先出现、保留后出现、或合并成列表）。同理，分组统计用原文第 1 节的 `groupingBy(Order::getStatus, Collectors.reducing(BigDecimal.ZERO, Order::getAmount, BigDecimal::add))`，按状态分组统计金额，聚合逻辑写进收集器而不是事后循环累加。

### 案例二：orElse 的默认值每次都先算，空值还调了 get()

- 现象：查用户所在城市的链式调用里，默认值是调一次下游接口算出来的；即使 user 和 address 都有值，下游接口还是每次都被调到，多了一次无意义的调用。另一处代码用 `opt.get()` 取值，空时抛 `NoSuchElementException`，和 NPE 一样难定位。
- 排查：原文第 3 节的规则——`orElse(默认值)` 的参数会总是先求值，默认值构造贵时用 `orElseGet(() -> ...)` 惰性构造；没有就该报错时用 `orElseThrow(() -> new BizException("..."))`，别调 `get()`。复用原文第 3 节的例子：`Optional.ofNullable(user).map(User::getAddress).map(Address::getCity).orElse("未知")`，默认值是廉价常量 `"未知"` 时用 orElse 没问题，默认值要现算时必须换 orElseGet。
- 结论：默认值是常量用 orElse，要现算用 orElseGet，该报错用 orElseThrow；`map` 里别再 `return null`，返回 Optional 的 getter 用 flatMap 接，保持链式。组合上还有原文第 3 节的另一条：`filter` 可在链上加条件，`ifPresentOrElse`（JDK 9+）处理“有则消费、无则兜底”。

## 5. 并行流定量：什么时候才划算（2026-12-11 深化）

第 2 节的结论是「默认不用」，这里把账算细。两条定量工具：

**工具一：Amdahl 定律**——加速比上限 = 1 / ((1-p) + p/N)，p 是可并行部分占比，N 是工作线程数（8 核机器公共池默认并行度 7，见小技巧一节）：

| 可并行占比 p | N=3 | N=7 | N=15 |
|---|---|---|---|
| 0.5 | 1.50 | 1.75 | 1.88 |
| 0.8 | 2.14 | 3.18 | 3.95 |
| 0.9 | 2.50 | 4.38 | 6.25 |
| 0.99 | 2.94 | 6.60 | 13.16 |

读表要点：p=0.5 时堆再多核也到不了 2 倍；串行部分（拆分、合并、排序保序）占比决定天花板，不是核数。业务集合处理里收集、排序这类串行收尾占比不低，p 很难到 0.99。

**工具二：N×Q 经验法则**（Brian Goetz 提出的并行流粗筛）：N 是元素数，Q 是单元素处理成本（纳秒量级），N×Q 小于约 10000 时并行基本不划算。换算：单元素约 10ns 的简单取值判断要 1000 个元素才够格；100ns 要 100 个；1μs 的重计算只要 10 个。反过来说，几百条简单判断的业务集合，N×Q 往往就在门槛附近甚至以下——这正是第 2 节说「几百几千条反而更慢」的定量出处。

再加一笔开销账（假设单元素 100ns、并行固定开销 200μs、N=7）：

| 元素数 | 串行 | 并行（含开销） | 谁赢 |
|---|---|---|---|
| 1,000 | 0.100 ms | 0.214 ms | 串行 |
| 10,000 | 1.000 ms | 0.343 ms | 并行 |
| 100,000 | 10.000 ms | 1.629 ms | 并行 |
| 1,000,000 | 100.000 ms | 14.486 ms | 并行 |

边界条件：① 上表开销 200μs 是示例假设，真实开销随机器与管道复杂度变，结论只用于判断量级，最终以实测为准；② 元素处理里有阻塞 IO 时两条工具全失效——公共池线程被堵住，N 名存实亡，还拖累同 JVM 其他并行流（第 2 节）；③ 数据源可拆分性差（如 LinkedList、Stream.iterate）时拆分本身串行化，p 直接塌掉。

复算代码：

```python
for p in [0.5, 0.8, 0.9, 0.99]:
    print(p, [round(1/((1-p)+p/n), 2) for n in (3, 7, 15)])
for n in [1000, 10000, 100000, 1000000]:
    print(n, n*100/1e6, round(n*100/7/1e6 + 0.2, 3))
```

【小技巧】上并行流前先过两道筛：N×Q 过没过 10000、串行收尾占比 p 估不估得到 0.9 以上。两道都过再实测对比，任一道不过就老实串行——省下的是公共池被无谓任务占住的风险。

## 小技巧与冷知识

【小技巧】`IntStream.range(0, n)` 的结束是开区间，别写成 `rangeClosed` 的语义：`range(0, 3)` 只出 0、1、2，`rangeClosed(0, 3)` 才出 0、1、2、3。原文只给了 `range(0, n)` 替代下标 for 的例子，换下标循环时先想清楚原来 for 的结束条件是 `< n` 还是 `<= n`，写错一个方法名就是差一错误，编译器不会拦。

【小技巧】`limit` 要放在 `sorted` 之前还是之后，结果完全不同：`sorted().limit(10)` 是“先排好序再取前 10”，`limit(10).sorted()` 是“先取前 10 个再排这 10 个”，后者取的是原顺序的前 10 条、不是最大的 10 条。短路操作放的位置决定了它截断的是哪一步的结果，链式顺序调换前先在纸上走一遍数据。

【小技巧】`Collectors.toList()` 不保证返回哪种 List：JDK 文档明确写了不保证返回列表的类型、可变性与线程安全性，JDK 8 到 15 的实现返回的是 ArrayList、可以改，但别把这个实现细节当契约用。想要确定不可变的列表，用 JDK 16 起的 `Stream.toList()`；想要确定可变的，先 `collect` 再 `new ArrayList<>(...)` 包一层。

【小技巧】`reduce` 的 identity 必须是“中性元”：求和用 `0`、求积用 `1`、拼字符串用 `""`，identity 错了并行流下结果直接错。`reduce` 不带 identity 的重载返回的是 `Optional`，空流时是 `Optional.empty()` 而不是抛异常，适合“空了就该没有结果”的聚合；原文的 `groupingBy` + `reducing` 例子用的是带 identity 的版本，两种重载按“空流怎么办”选。

【小技巧】`flatMap(Optional::stream)` 是 JDK 9 起摊平 `Stream<Optional<T>>` 最干净的写法：`Optional.stream()` 把有值转成 1 个元素的流、空转成空流，`flatMap` 一接就只剩有值的元素。原文 §1 只说“把 `Stream<Optional<T>>` 摊平靠 flatMap”，这行就是具体的写法；JDK 8 项目没有 `Optional.stream()`，只能 `filter(Optional::isPresent).map(Optional::get)` 绕过去。

【小技巧】`Optional.or()`（JDK 9+）是“有则用、无则换另一个 Optional”的链式兜底：`opt.or(() -> loadFromCache()).or(() -> loadFromDb())`，比 `orElseGet` 适合“备选值本身也可能没有”的场景。`orElse`/`orElseGet` 接的是普通值，`or` 接的是另一个 `Optional`，三者按“备选值会不会为空”选，别把 `or` 当成 `orElse` 的同义词。

【小技巧】`Collectors.joining` 拼字符串不用自己循环加逗号：`collect(Collectors.joining(", "))` 直接拼，`joining(",", "[", "]")` 还能一次加上前后缀，空流时返回空字符串而不是 null。手写循环拼分隔符最容易在首尾多一个逗号，收集器把这点一次性包掉。

【小技巧】并行流里想保序用 `forEachOrdered`：普通 `forEach` 在并行流里不保证输出顺序，日志、写文件这类“顺序有意义”的终端操作要改成 `forEachOrdered`。代价是它要协调顺序、会吃掉一部分并行收益；顺序不重要时用 `forEach`，顺序重要时别为了省这点开销丢了正确性。

【小技巧】`findAny` 在并行流里比 `findFirst` 快：`findFirst` 必须尊重流的 encounter order，并行时要等前面分片确认没有更早的元素；`findAny` 哪个分片先算完就返回哪个，不用等。只要“任意一个就行”，并行流优先写 `findAny`；串行流两者没区别，写 `findFirst` 语义更直白。

【冷知识】`Optional` 没有实现 `Serializable`：它从设计上就不是用来存字段、做 DTO、放缓存的容器，序列化框架遇到它要么报错要么行为各异。原文第 4 节说“实体字段、DTO 入参不要用 Optional 包”，根子就在这里——连 JDK 自己都没让它可序列化，框架更没义务替你兜底。

【冷知识】并行流的公共池默认并行度是 CPU 核数减 1：`ForkJoinPool.commonPool()` 的并行度默认取 `Runtime.getRuntime().availableProcessors() - 1`，留一核给提交任务的线程。原文第 2 节只说并行流共用全局公共池，这个减 1 解释了为什么“8 核机器上并行流最多只有 7 个工作线程在跑”——不是池子坏了，是默认值就这么定的。

【冷知识】`groupingBy` 默认返回的是 `HashMap`，分组结果没有顺序：想按插入顺序出结果，用 `groupingBy(key, LinkedHashMap::new, downstream)` 的三参数重载显式指定 Map 工厂；并行流场景还有 `groupingByConcurrent`，返回的是 `ConcurrentHashMap`。分组后按顺序展示报表时，先看你用的是哪个重载，别指望默认的 HashMap 按你插入的顺序出数。

## 6. 面试与自测

1. 写了一串 `filter`、`map` 却没有任何输出或副作用，为什么？Stream 的执行时机是怎样的？
2. `parallelStream()` 为什么不能默认用？什么情况下才考虑？
3. `orElse` 与 `orElseGet` 有什么区别？为什么不要用 `get()` 取值？
4. 并行流划不划算怎么粗算？Amdahl 定律与 N×Q 法则各管什么？

### 参考答案

1. 中间操作是惰性求值，只登记不执行；没有终端操作（`collect`、`forEach`、`reduce`、`count` 等），整条管道一行都不会跑。
2. 它共用 ForkJoinPool 公共池，数据量小或单元素处理轻时拆分调度开销反而更慢，在里面做阻塞 IO 还会拖累同 JVM 其他并行流。只在数据量大、单元素处理重、无共享状态时才考虑，且要实测对比。
3. `orElse(默认值)` 的参数总是先求值，默认值构造贵时用 `orElseGet(() -> ...)` 惰性构造；空时该报错用 `orElseThrow`。`get()` 在空时抛 `NoSuchElementException`，和 NPE 一样难定位，不要用。
4. N×Q 法则管「够不够格」：元素数 N 乘单元素成本 Q（纳秒）小于约 10000 并行基本不划算；Amdahl 定律管「上限多少」：加速比 = 1/((1-p)+p/N)，可并行占比 p=0.5 时堆核也到不了 2 倍。两道筛都过、且无阻塞 IO、无共享状态，才实测考虑并行。

## 7. 关联知识

- [Java](开发语言/Java/Java.md)

## 深化补充（2026-12-22）

前文已讲并行流的定量门槛，本节换角度：惰性求值与短路——Stream 的中间操作不执行，直到终止操作拉动。

### 基础知识补充

list.stream().filter(...).map(...) 写完什么都不会发生，中间操作只登记流水线；遇到 collect、findFirst 等终止操作才逐个元素拉过流水线。短路操作 findFirst、anyMatch 找到即停，后面的元素根本不处理。一百万条数据找第一个匹配，平均只扫一半；若写成先 filter 全表再取第一个，白扫全表。Optional 同理是容器不是值：orElse 无论有无都执行参数，orElseGet 才惰性。

```mermaid
flowchart TD
    A[登记中间操作] --> B[终止操作拉动]
    B --> C[元素逐个过流水线]
    C --> D{短路条件满足吗}
    D -->|是| E[立即停止剩余不处理]
    D -->|否| C
```

### 深化知识

**账一：扫描账（假设值）。** 一百万条记录、匹配率千分之一，anyMatch 期望扫约 1000 条就命中；先 collect 再判断要扫满一百万条，差约 1000 倍。反过来，链上每步都产生装箱（Integer）时，Stream 比原始 for 循环慢数倍，热点路径用 IntStream 或普通循环。

**账二：反例边界。** Stream 只能消费一次，复用抛 IllegalStateException；中间操作里写副作用（改外部集合）并行时竞态、串行时也难读。Optional 不要作字段和参数类型，不要用 get 硬取——那是把空指针换个马甲。orElse 传昂贵计算是经典浪费，改 orElseGet。

复算代码（标准库 only，假设值）：

```python
n=1000000; rate=0.001
print('anyMatch期望扫描约',int(1/rate),'全表扫描',n,'倍数',int(n*rate))
assert int(1/rate)==1000
```

### 延伸知识

- 与 [Java-并发编程](开发语言/Java/并发/Java-并发编程.md) 衔接：并行流共用公共线程池，阻塞操作会拖垮全应用。
- 集合遍历选型见 [ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)，数据结构决定遍历成本下限。
- 惰性求值与生成器同源，见 [生成器](开发语言/Python/生成器.md)。

### 小技巧与冷知识

- 找第一个用 findFirst，别 filter 后 collect 再取头。
- orElse 只放现成值，计算一律 orElseGet。

### 面试与自测（新增1问）

1. Stream 中间操作为什么不立即执行？anyMatch 快在哪？

参考答案：中间操作只登记流水线，终止操作才拉动元素逐个处理；anyMatch 是短路操作，命中即停，剩余元素不处理，期望扫描量远小于全表。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从Optional的误用边界切入。生活类比像快递柜取件码：Optional是明确告诉你可能没货，别拿它当普通盒子层层套。概念补齐：Optional用于方法返回值表达可能为空，强迫调用方处理缺失；它不该做字段、参数或集合元素，序列化与性能都会添乱。Stream则适合声明式流水线，简单循环别硬改流。

```mermaid
flowchart TD
    A[返回值可能为空] --> B[用Optional表达]
    B[用Optional表达] --> C[调用方必须处理]
    C[调用方必须处理] --> D[不做字段与参数]
    D[不做字段与参数] --> E[流适合流水线]
    E[流适合流水线] --> F[简单循环别硬改]
```

### 深化知识

**定量账：** 假设一百万次调用里空值占1%，用Optional的orElseGet懒求值可避免99万次无谓的默认值构造；若默认值构造要查一次缓存约1微秒，省下约0.99秒。orElse则不管空不空都先构造。**边界反例：** 集合返回值用空集合而非Optional包装集合，调用方少一层拆包；Optional里再套Optional是设计异味。

复算代码（标准库 only）：

```python
calls=1000000;empty_rate=0.01
wasted=int(calls*(1-empty_rate))
print('orElse无谓构造次数',wasted)
print('每次1微秒浪费秒数',round(wasted*1e-6,2))
```

### 延伸知识

- 与[Async-异步](开发语言/Java/Async-异步.md)衔接：异步结果的空值与异常处理要分开设计。
- 与[Java-并发编程](开发语言/Java/并发/Java-并发编程.md)衔接：并行流的线程池是公共池需谨慎。

### 小技巧与冷知识

- 默认值构造贵就用orElseGet，便宜常量用orElse。
- Optional只出现在返回值，字段和参数保持普通类型。

### 面试与自测（新增1问）

1. orElse与orElseGet的区别是什么？

参考答案：orElse总是先构造默认值，orElseGet只在为空时才求值，构造贵时后者更省。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从多人分工搬砖切入，看并行流的加速上限。生活案例：一批数据处理中 90% 可并行、10% 必须串行汇总。逐步算：第一步，单核总时间设为 1；第二步用 4 核时并行部分缩到 0.9 除以 4 等于 0.225，加串行 0.1 得 0.325，加速约 3.08 倍；第三步核数无限多时时间下限是 0.1，加速上限 10 倍。这就是阿姆达尔定律：串行比例锁死加速天花板。

```mermaid
flowchart TD
    A[拆分数据] --> B[并行处理] --> C[串行汇总] --> D[算加速比]
```

### 深化知识

定量账：数据只有 1000 条、每条处理 1 微秒时总工作 1 毫秒，并行拆分与合并的开销可能超过收益；经验上每条成本乘条数要足够大才值得并行。边界条件：有状态或保序操作会引入同步，并行收益打折。反例：对小集合开并行流反而更慢，还占用公共线程池影响其他任务。易错点：并行流默认用公共 ForkJoinPool，阻塞操作会拖垮全局。

```python
def speedup(p, cores):
    return round(1 / ((1 - p) + p / cores), 2)
print(speedup(0.9, 4))  # 3.08
print(speedup(0.9, 1000000))  # 10.0
```

### 延伸知识

- [Java-并发编程](开发语言/Java/并发/Java-并发编程.md)：线程池与并行任务的调度基础
- [Async-异步](开发语言/Java/Async-异步.md)：异步与并行的区别和组合

### 小技巧与冷知识

- 并行前先估串行比例，天花板由它决定。
- 小数据别开并行流，拆分开销比收益大。

### 面试与自测

90% 可并行时 4 核加速约多少倍，上限多少？

**参考答案：** 4 核约 3.08 倍；核数无限时上限 10 倍，由 10% 串行部分锁死。

## 深化补充三（2026-12-31）
### 基础知识补充
本节从 Optional 的求值时机切入：orElse 的参数在调用前就已算好，哪怕 Optional 里有值也白算；orElseGet
传的是供应者，有值时根本不执行。生活类比像点外卖时先把备用餐做出来，与没饭时才现做，浪费完全不同。逐步算：兜底逻辑是一次查库耗时 2
毫秒，接口每天调用 1 万次且 90% 有值，第一步用 orElse 时 1 万次全查库，白花 20 秒总耗时；第二步用 orElseGet
只在 10% 空值时查，耗时 2 秒；第三步差出的 18 秒全是无谓开销，还给数据库添了 9000 次无用查询。

```mermaid
flowchart TD
    A[准备兜底值] --> B[orElse 先求值]
    B[orElse 先求值] --> C[orElseGet 延迟求值]
    C[orElseGet 延迟求值] --> D[有值时跳过兜底]
    D[有值时跳过兜底] --> E[省下无谓开销]
```

### 深化知识
深化看边界：兜底是常量或已算好的变量时两者无差别，用 orElse 更直白；兜底含查库、远程调用、构造大对象时必须用 orElseGet。反例是
orElse 里写抛异常的构造或写日志副作用，有值时也会触发，曾经把正常路径误报成异常。定量上若兜底耗时 50 毫秒、命中率 99%、日调用
10 万次，orElse 每天白耗 4950 秒线程时间。易错点是把 orElseGet
的供应者写成已执行的方法调用结果，延迟就失效了，传的必须是 lambda 或方法引用。

```python
calls = 10000
present_rate = 0.9
cost_ms = 2
or_else_ms = calls * cost_ms
or_else_get_ms = calls * (1 - present_rate) * cost_ms
print(or_else_ms // 1000, round(or_else_get_ms / 1000))
```
复算输出 20 2，与手算一致。

### 延伸知识
- [Lambda与函数式编程](开发语言/Java/Lambda与函数式编程.md)：供应者 lambda 的延迟求值语义。
- [Java-新特性](开发语言/Java/Java-新特性.md)：Optional 在各版本中的演进。

### 小技巧与冷知识
- 兜底含查库或远程调用时一律用 orElseGet。
- orElseGet 传 lambda，不要传已执行的结果。

### 面试与自测
问题：为什么 orElse 查库兜底在有值时也耗资源？
**参考答案**：Java 先求参数再调用方法，orElse 的兜底表达式在判断有无值之前已执行完毕。
