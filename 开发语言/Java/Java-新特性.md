---
知识点: Java 新特性
层级: 基础
适用版本: JDK 17 / 21
更新日期: 2026-12-22
关联:
  - Java
  - 虚拟线程
  - Stream与Optional
  - JVM-字节码与JIT
标签:
  - Java
  - 原理
  - 实践
---

# Java 新特性

## 1. 核心概念

下图是 JDK 17 与 21 两个 LTS 站点的特性主线：数据建模、模式匹配与并发模型。

```mermaid
flowchart LR
    A[JDK 10 var] --> B[JDK 14 switch 表达式]
    B --> C[JDK 15 文本块]
    C --> D[JDK 16 instanceof 模式匹配 record]
    D --> E[JDK 17 sealed 类]
    E --> F[JDK 21 switch 模式匹配 record 模式 虚拟线程]
```

从 JDK 8 基线看 17/21，三条主线：**数据建模**（record、sealed）、**模式匹配**（instanceof、switch、record 模式）、**并发模型**（虚拟线程）；其余是可读性改进。判断标准：能不能让银行后端代码少写样板、少出状态错误。

| 特性 | 正式版本 | JEP |
|---|---|---|
| var 局部变量推断 | 10 | 286 |
| switch 表达式 | 14 | 361 |
| 文本块 | 15 | 378 |
| instanceof 模式匹配 | 16 | 394 |
| record | 16 | 395 |
| sealed 类 | 17 | 409 |
| switch 模式匹配 | 21 | 441 |
| record 模式 | 21 | 440 |
| 虚拟线程 | 21 | 444 |
| Sequenced Collections | 21 | 431 |
| String Templates | 21 仅预览 | 430，未正式，不要生产用 |

## 2. 基础知识

**var（10）**：只限局部变量，编译期推断，不是动态类型。

```java
// 旧
Map<String, List<Order>> map = new HashMap<String, List<Order>>();
// 新：类型一眼可见时才用；返回类型不明显时别用 var 藏信息
var map2 = new HashMap<String, List<Order>>();
```

**switch 表达式（14）**：有返回值、不用 break、`->` 分支不穿透。

```java
// 旧
String desc;
switch (status) { case 1: desc = "待审"; break; default: desc = "未知"; }
// 新
String desc2 = switch (status) {
    case 1 -> "待审";
    case 2 -> "通过";
    default -> "未知";
};
```

**文本块（15）**：写 SQL、JSON 不再拼加号，注意内容以换行开头的写法。

```java
String sql = """
        SELECT id, amt FROM loan_apply
        WHERE status = ?
        """;
```

**instanceof 模式匹配（16）**：判断即绑定，省掉强转。

```java
// 旧
if (obj instanceof String) { String s = (String) obj; use(s); }
// 新
if (obj instanceof String s) { use(s); }
```

## 3. 进阶知识

**record（16）**：不可变数据载体，编译器生成构造器、访问器、`equals/hashCode/toString`。组件访问器是 `name()` 不是 `getName()`。

```java
// 旧 DTO：字段+构造器+getter+equals/hashCode 约 50 行
// 新
public record LoanApplyDTO(Long id, BigDecimal amt, String status) {
    public LoanApplyDTO {  // 紧凑构造器：只做校验，不写 this.x =
        if (amt == null || amt.signum() < 0) throw new IllegalArgumentException("金额非法");
    }
}
```

**sealed 类（17）**：用 `permits` 封闭继承范围，子类必须是 `final`、`sealed` 或 `non-sealed`。

```java
public sealed interface ApproveState permits Pending, Approved, Rejected {}
```

下图是 sealed 审批状态的封闭继承关系：ApproveState 只允许 Pending、Approved、Rejected 三个子类。

```mermaid
classDiagram
    class ApproveState {
        <<sealed>>
    }
    class Pending {
        String auditor
    }
    class Approved {
        Instant at
    }
    class Rejected {
        String reason
    }
    ApproveState <|-- Pending
    ApproveState <|-- Approved
    ApproveState <|-- Rejected
```
```java
public record Pending(String auditor) implements ApproveState {}
public record Approved(Instant at) implements ApproveState {}
public record Rejected(String reason) implements ApproveState {}
```

**switch 模式匹配 + record 模式（21）**：对 sealed 类型做穷尽匹配，漏一个状态编译报错；record 模式直接解构组件，可带 `when` 守卫。

下图是 sealed 状态的 switch 模式匹配分支：带 when 守卫的驳回分支要放在普通驳回分支之前。

```mermaid
flowchart TD
    S[switch state] --> P[Pending 待审]
    S --> A[Approved 已通过]
    S --> R1[Rejected 且 reason 为空 驳回无原因]
    S --> R2[Rejected 驳回加原因]
```

```java
String msg = switch (state) {
    case Pending p            -> "待审，审批人=" + p.auditor();
    case Approved(var at)     -> "已通过 " + at;          // record 模式解构
    case Rejected r when r.reason().isBlank() -> "驳回（无原因）";
    case Rejected r           -> "驳回：" + r.reason();
    // sealed 已穷尽，不需要 default
};
```

**Sequenced Collections（21）**：`SequencedCollection/Map/Set` 统一首尾操作：`addFirst/addLast/getFirst/getLast` 等及反序视图 `reversed()`；`List`、`Deque`、`LinkedHashMap` 等都实现了它。

**虚拟线程（21）**：本篇只给结论——IO 密集请求收益大、不是线程池。创建、pinning、连接池注意点全在 [虚拟线程](开发语言/Java/虚拟线程.md)，不重复。

## 4. 原理剖析

这些特性大多是**编译期语法 + 少量标准库/字节码约定**，不是运行时魔法：

- var、文本块、switch 表达式编译后基本等价于旧写法，无运行时代价。
- record 是 `final` 类，字段 `private final`、没有 setter，`equals/hashCode` 由 `invokedynamic` 按组件生成。字节码细节见 [JVM 字节码与 JIT](开发语言/Java/JVM/JVM-字节码与JIT.md)。
- 模式匹配编译为类型检查 + 转换，switch 靠 typeSwitch 分发；穷尽性在编译期检查，所以 sealed 新增子类后旧 switch 直接编译失败——这是它建模状态机的价值。

## 5. 实战应用

银行后端「值不值得用」的判断：

| 特性 | 判断 |
|---|---|
| record | **推荐**：接口入参/出参 DTO、内部查询结果、事件对象。**不要**用在 JPA/MyBatis 实体上——实体需要可变字段和框架反射填充，和不可变 record 冲突；MyBatis 可映射到 record 的查询结果是例外，需逐个验证 |
| sealed + switch 模式匹配 | **推荐**：审批状态、单据状态这类封闭状态集建模，比枚举多带数据、比继承开放体系多穷尽检查。状态散落在字符串字段里的老代码，新模块先从这里改 |
| 文本块 | **推荐**：原生 SQL、JSON 模板、测试数据 |
| instanceof / record 模式 | **推荐**：消灭强转和重复解构，低风险渐进替换 |
| var | **克制**：只在右侧类型显而易见时用，链式调用、字面量场景别用 |
| Sequenced Collections | **按需**：LRU、队列型结构受益，一般业务集合不必为它改代码 |
| String Templates | **不用**：21 里只是预览（需 `--enable-preview`），后续版本已调整方向，别写进生产代码 |

Stream 侧的配合用法（`toList()` 不可变结果等 JDK 16 起的小改进）见 [Stream 与 Optional](开发语言/Java/Stream与Optional.md)。

## 6. 疑难杂症

- **record 当实体改不动字段**：record 不可变是设计而非 bug。要「改」状态就新建对象，或该类本就不该是 record。
- **sealed 子类编译报错 `class is not allowed to extend sealed class`**：子类没写进 `permits`，或子类没声明 `final/sealed/non-sealed` 三者之一。
- **switch 穷尽还要求 default**：匹配的不是 sealed 类型（普通接口/类编译器无法证明穷尽），或类路径上是旧版本编译的 sealed 类。
- **开启预览特性后换 JDK 跑不了**：预览特性与 class 文件版本绑定，`--enable-preview` 编出的字节码换版本直接拒绝加载——这也是 String Templates 不进生产的原因。

## 7. 常见误区

- 「var 是弱类型」：错。var 是静态推断，编译后类型固定，`var x = null` 直接编译失败。
- 「record 就是 Lombok @Data」：错。record 不可变、无 setter、访问器无 `get` 前缀；Lombok 生成的是可变 Bean，两者定位不同。
- 「升到 21 就该全面拥抱预览特性」：错。预览特性 API 可能变、二进制不兼容，生产只用正式特性。
- 「新特性 = 要重写老代码」：错。以上特性全部可增量使用，老代码不动也能编译运行。

## 8. 性能优化

语言特性本身几乎不带来性能变化，别指望换语法提速。21 的性能收益主要在两处：一是虚拟线程提升 IO 密集服务的并发承载（见 [虚拟线程](开发语言/Java/虚拟线程.md)）；二是 GC 进步——G1 自 JDK 9 起是默认 GC，21 主要是持续调优；分代 ZGC 在 21 以 JEP 439 落地（` -XX:+UseZGC -XX:+ZGenerational` 显式开启，不是默认），低延迟场景可选。GC 选型与调优见 [JVM-GC 调优](开发语言/Java/JVM/JVM-GC调优.md)，本篇不展开。

## 9. 版本差异

**两个 LTS 站点**：17 = record 收尾 + sealed 正式，模式匹配只到 instanceof；21 = 模式匹配补全（switch + record 模式）+ 虚拟线程 + Sequenced Collections。只记两站即可，中间的非 LTS 版本（18–20）全是这些特性的预览期，不必单独学。

**迁移专节（结合现项目 Spring Boot 2.7.3，必须分清两件事）**：

1. **只用 17 的语言特性**：只需把 JDK 升到 17。Spring Boot 2.7 支持在 JDK 17 上运行（其基线仍是 JDK 8），record、sealed、文本块都能用，框架不用动。风险点是老字节码库、旧 JDBC 驱动在 17 强封装下的反射报错，先在测试环境跑通。
2. **要用虚拟线程等 Web 层新能力**：必须升 Spring Boot 3.x（`spring.threads.virtual.enabled` 是 Boot 3.2+ 的能力，且要求 JDK 21）。这一步的最大坑是 **Jakarta 命名空间迁移**：Boot 3 基于 Jakarta EE 9+，`javax.servlet.*`、`javax.persistence.*`、`javax.validation.*` 等要整体改成 `jakarta.*`，漏改的表现是编译不过或启动时类找不到。注意只有 Jakarta EE 的包改名，JDK 自带的 `javax.sql`、`javax.crypto` 等**不改**，别全局替换误伤。配套的还有 Spring Framework 6、Security 配置 API 变化，工作量按「一次大版本升级」评估，不要和升 JDK 混为一谈。

语言基础总览见 [Java](开发语言/Java/Java.md)。

## 实战案例

### 案例一：record 当实体，字段改不动

- 现象：把查询结果的 DTO 改成 record 后，某处代码想改其中一个字段再保存，编译报错；按普通类的直觉给 record 加 setter，也加不上。
- 排查：原文第 6 节的疑难杂症——record 不可变是设计而非 bug。record 是 final 类、字段 private final、没有 setter，编译器生成构造器、访问器与 equals/hashCode/toString，组件访问器是 `name()` 而不是 `getName()`。原文第 5 节的判断表也写了：不要把 record 用在 JPA/MyBatis 实体上，实体需要可变字段和框架反射填充，和不可变 record 冲突。
- 结论：要“改”状态就新建对象，或该类本就不该是 record。复用原文第 3 节的例子：`LoanApplyDTO(Long id, BigDecimal amt, String status)`，紧凑构造器只做校验（`amt == null || amt.signum() < 0` 时抛 `IllegalArgumentException("金额非法")`），不能写 `this.x = ...` 赋值，字段赋值由编译器自动完成。判断口诀按原文小技巧节：这个对象创建后字段还改不改——只读快照、接口 DTO、查询结果、事件对象用 record，JPA/MyBatis 实体、带 setter 的表单对象、需要继承扩展的用普通类。

### 案例二：sealed 子类编译报错，类不允许继承 sealed 类

- 现象：新加一个审批状态类去继承 sealed 接口，编译报错 `class is not allowed to extend sealed class`；同样的类继承普通接口就能编译。
- 排查：原文第 6 节的疑难杂症——子类没写进 `permits`，或子类没声明 `final`、`sealed`、`non-sealed` 三者之一。复用原文第 3 节的例子：`sealed interface ApproveState permits Pending, Approved, Rejected`，三个子类分别是 `record Pending(String auditor)`、`record Approved(Instant at)`、`record Rejected(String reason)`，新状态必须先写进 `permits` 清单。
- 结论：新状态先加进 `permits`，再给子类声明三者之一。sealed 的价值正在这里：对 sealed 类型做 switch 模式匹配时漏一个状态就编译报错，sealed 新增子类后旧 switch 也会直接编译失败，穷尽性在编译期检查。复用原文第 3 节的 switch 例子：`Pending p -> "待审，审批人=" + p.auditor()`，`Approved(var at) -> "已通过 " + at`，带 `when` 守卫的 `Rejected r when r.reason().isBlank() -> "驳回（无原因）"` 要放在普通 `Rejected r` 之前，否则通用分支会先匹配、把带守卫的分支吞掉。

## 小技巧与冷知识

【小技巧】`var` 推断和菱形写在一起会丢类型：`var list = new ArrayList<>()` 推断出的是 `ArrayList<Object>`，不是你心里想的那个泛型。右侧类型写不全时 var 会按最宽的类型推断，链式调用返回类型不明显时也一样；用 var 之前先确认右侧表达式的类型本身就是完整的，类型信息藏不住才安全。

【小技巧】文本块末尾的空格会被悄悄删掉，想留住用 `\s`：文本块会按规则剥离每行行首的公共缩进，行尾空格也被当作偶然空白处理掉。SQL、固定宽度报文里行尾空格有意义时，在行尾显式写 `\s` 转义；另外行尾加 `\` 可以把下一行拼到同一行，写长 SQL 时不用硬换行。

【小技巧】switch 模式匹配里可以单独写一个 `case null` 分支：JDK 21 正式的 switch 模式匹配支持 `case null`，空值不再是先抛 `NullPointerException` 再处理，而是能像普通分支一样匹配。老代码习惯在 switch 前先判空，新写法可以把 `case null -> "未传入"` 直接放进 switch 里，和其他状态放一块穷尽。

【小技巧】record 的 `toString` 自带“类名 + 组件名 = 值”格式：`Point[x=1, y=2]` 这种输出是编译器按组件自动生成的，日志里一眼能看出是哪个字段的值，比手写 toString 漏字段强。想改格式只能自己重写 `toString`，但别顺手把 `equals`/`hashCode` 也重写了——record 的相等语义是按全部组件比较的，改一半容易埋坑。

【小技巧】sealed 类的子类清单可以用反射一次拿到：`Class.getPermittedSubclasses()`（JDK 17 引入）返回 `permits` 里列的全部直接子类。做状态机注册表、做“所有审批状态枚举”式校验时，用它就不用手写一份子类清单再维护两份；sealed 新增子类后反射结果自动跟着变，手写清单却不会。

【冷知识】`var` 能用在 lambda 参数上，JDK 11 才允许：`(var x, var y) -> x + y` 这种写法不是为了省字，而是为了能在参数上加注解——比如给参数标校验注解时，普通 lambda 参数写不了注解，加了 `var` 才能写。日常 lambda 没必要加 var，只有“参数上要挂注解”这个场景才用得上它。

【冷知识】record 模式匹配的 `var` 解构可以只取你关心的组件：`case Point(var x, var y)` 是全取，JDK 21 里也可以写成 `case Point(var x, _)`，用 `_` 表示“这个组件我不关心”。无名模式 `_` 在 21 里还是预览特性（JEP 443），22 才正式；只取部分组件时先确认项目用的 JDK 版本，别在 21 的生产代码里直接用。

【冷知识】String Templates 在 JDK 23 已经被移除了：它在 21 只是预览（JEP 430），后续演进没达成共识，JDK 23 用 JEP 459 把它从 JDK 里拿掉，而不是转正。照着 21 预览文档抄 `STR."..."` 模板写进新项目，升级 JDK 23 直接编译不过——这也是原文说它“别写进生产代码”的最硬理由。

【小技巧】判断“该用 record 还是普通类”先看一句话：这个对象创建后字段还改不改。只读快照、接口 DTO、查询结果、事件对象用 record；JPA/MyBatis 实体、带 setter 的表单对象、需要继承扩展的用普通类。拿不准时先写普通类，record 是“确定不可变”后的简化，不是默认选项。

【冷知识】JDK 25 也是 LTS：LTS 的节奏是 17、21、25，每隔 4 个版本一个长期支持版。只记“17 和 21 两个站点”的口径对当前项目够用，但做技术选型时要知道 25 已经是下一个 LTS 站点，JDK 8/11/17/21/25 这条线才是完整的升级阶梯，中间的非 LTS 版本依然是预览特性的试验场。

## 10. 面试与自测

- record 为什么不能做 JPA 实体？紧凑构造器能做什么、不能做什么？
- sealed 相比枚举和普通继承各强在哪？穷尽检查靠什么实现？
- switch 模式匹配里 `when` 守卫和嵌套 if 有何区别？分支顺序为什么重要？
- String Templates 为什么不能在生产用？预览特性的二进制代价是什么？
- 项目在 Boot 2.7，用上 sealed 需要动框架吗？用上虚拟线程呢？

### 参考答案

1. record 是不可变数据载体：final 类、字段 private final、没有 setter，编译器生成构造器、访问器与 equals/hashCode/toString，组件访问器是 `name()` 而不是 `getName()`。JPA/MyBatis 实体需要可变字段和框架反射填充，与不可变 record 冲突，所以不能做实体；紧凑构造器只能做校验，不能写 `this.x = ...` 赋值，字段赋值由编译器自动完成。
2. 相比枚举，sealed 类型每个状态可以是携带不同数据的 record，表达力更强；相比普通开放继承，sealed 用 `permits` 封闭继承范围，子类必须是 final、sealed 或 non-sealed 之一。穷尽检查靠编译期检查实现：对 sealed 类型做 switch 模式匹配时漏一个状态就编译报错，sealed 新增子类后旧 switch 也会直接编译失败，这正是它建模审批、单据等封闭状态集的价值。
3. `when` 守卫是分支匹配条件的一部分：守卫不满足时该分支不算匹配，会继续尝试下一个分支；而嵌套 if 是已经进入分支后的内部判断，条件不满足仍停留在该分支内。分支顺序因此重要：更具体、带守卫的分支要放在前面，如「驳回且原因空白」要放在普通「驳回」之前，否则通用分支会先匹配、把带守卫的分支吞掉。
4. String Templates 在 JDK 21 里只是预览特性（JEP 430，未正式），需要 `--enable-preview` 才能用，API 可能变化、二进制不兼容。预览特性与 class 文件版本绑定，用 `--enable-preview` 编出的字节码换版本直接拒绝加载，所以不能写进生产代码。
5. 用 sealed 不需要动框架：它只是 JDK 17 的语言特性，只需把 JDK 升到 17，Spring Boot 2.7 支持在 JDK 17 上运行（其基线仍是 JDK 8），record、sealed、文本块都能用，风险点是老字节码库、旧 JDBC 驱动在 17 强封装下的反射报错。用虚拟线程则必须升 Spring Boot 3.x（`spring.threads.virtual.enabled` 是 Boot 3.2+ 的能力，且要求 JDK 21），最大坑是 Jakarta 命名空间迁移：`javax.servlet.*`、`javax.persistence.*`、`javax.validation.*` 等要整体改成 `jakarta.*`，而 JDK 自带的 `javax.sql`、`javax.crypto` 等不改，别全局替换误伤；这是一次大版本升级，不能和升 JDK 混为一谈。

## 11. 关联知识

- [Java](开发语言/Java/Java.md)
- [虚拟线程](开发语言/Java/虚拟线程.md)
- [Stream 与 Optional](开发语言/Java/Stream与Optional.md)
- [JVM 字节码与 JIT](开发语言/Java/JVM/JVM-字节码与JIT.md)
- [JVM-GC 调优](开发语言/Java/JVM/JVM-GC调优.md)

## 深化补充一（2026-12-22）

### 基础知识补充

本节算虚拟线程的内存账：为什么能开百万级并发。生活案例逐步算：平台线程栈默认约 1 MB，开 1 万个线程光栈就约 10 GB，内存先爆。虚拟线程栈在堆上按需增长，阻塞时挂起释放载体线程，单个占用量级为 KB 级，1 万个约几十 MB。适合大量阻塞等待的 IO 场景：一请求一线程的写法不用改，吞吐却接近异步模型。

```mermaid
flowchart TD
    A[高并发阻塞IO] --> B{线程模型}
    B -->|平台线程| C[栈约1MB 数量受限]
    B -->|虚拟线程| D[堆上小栈 阻塞挂起]
    D --> E[一请求一线程写法保留]
```

### 深化知识

**账一：载体线程账。** 虚拟线程最终跑在少量载体线程上，数量约等于 CPU 核数。CPU 密集任务开再多虚拟线程也只会排队抢核，不增吞吐；收益只在阻塞等待占比高时兑现。

**账二：钉住问题。** 虚拟线程在 synchronized 块内阻塞会钉住载体线程无法释放，少量钉住就能拖垮吞吐；新版本逐步缓解，但老代码迁移要排查同步块内 IO，改用 ReentrantLock。

**反例边界：** 虚拟线程不适合池化复用，创建廉价应随用随建；线程局部变量在海量虚拟线程下内存账要重算，别把大对象塞 ThreadLocal。

复算代码（标准库 only）：

```python
threads = 10000
print('平台线程栈GB约', threads * 1 // 1000)
print('虚拟线程按每条2KB估MB约', threads * 2 // 1000)
print('百万虚拟线程按2KB估GB约', 1000000 * 2 // 1000000)
```

### 延伸知识

- 与[虚拟线程](开发语言/Java/虚拟线程.md)衔接：虚拟线程的完整使用与避坑。
- 与[线程池](开发语言/Java/并发/线程池.md)衔接：平台线程池与虚拟线程的选型边界。

### 小技巧与冷知识

- 虚拟线程随用随建别池化，池化反而限制并发。
- 排查 synchronized 内阻塞 IO，防载体钉住。

### 面试与自测（新增1问）

1. 虚拟线程适合什么场景，不适合什么？

参考答案：适合大量阻塞 IO、一请求一线程模型；不适合 CPU 密集任务，核数决定吞吐上限，且要注意同步块钉住载体线程。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从手机系统升级切入：新特性不是全都要用，而是解决老痛点。生活案例逐步看记录类：以前写一个数据载体要字段、构造、getter、equals、hashCode几十行，record一行搞定且不可变。类比以前手工记账，现在自动生成账本。选特性先问它消除了哪类样板代码或哪类错误，再决定是否引入。

```mermaid
flowchart TD
    A[老写法几十行样板] --> B[record一行定义]
    B[record一行定义] --> C[自动生成方法]
    C[自动生成方法] --> D[不可变更安全]
    D[不可变更安全] --> E[按痛点选特性]
```

### 深化知识

**定量账：** 一个5字段数据类手写约60行，record约1行，样板减少约98%，且equals与hashCode自动一致，少一类手写不一致的bug。**边界：** record不可变且不能继承，需要可变状态或框架反射设值时不适用。**反例：** 为追新把稳定代码全改虚拟线程，遇到 synchronized 钉住载体线程反而更慢。**易错：** 新特性要看团队JDK版本与框架兼容，本地能跑不等于生产能升。

复算代码（标准库 only）：

```python
print(60, 1, round((1-1/60)*100), 'percent less')
```

### 延伸知识

- 与[Java-异常体系](开发语言/Java/Java-异常体系.md)衔接：新特性与异常处理常配合演进。
- 与[LinkedHashMap与LRU](开发语言/Java/集合/LinkedHashMap与LRU.md)衔接：集合新方法减少样板代码。

### 小技巧与冷知识

- 引入新特性先说清消除了哪类样板或错误。
- 升级前查框架兼容，本地能跑不算数。

### 面试与自测（新增1问）

1. record适合什么场景、不适合什么？

参考答案：适合不可变数据载体，自动生成构造与equals等；需可变状态或继承时不适合。

## 深化补充三（2026-12-22）
### 基础知识补充
本节看密封类与模式匹配的穷尽检查。生活案例像快递分拣：包裹只有文件、食品、易碎三类，分拣口必须三类都有去处，漏一类编译器当场报警。逐步走：第一步用 sealed 声明接口只允许三个实现类；第二步 switch 按类型模式匹配逐个处理；第三步若新增第四个实现类而 switch 没加分支，编译直接报错，而不是上线后走进默认分支悄悄吞掉。穷尽性从运行时纪律变成编译期保证。
```mermaid
flowchart TD
    A[密封声明子类清单]
    B[模式匹配逐类处理]
    C[新增子类漏分支]
    D[编译期报错拦截]
    A --> B
    B --> C
    C --> D
```
### 深化知识
定量账：状态机、支付渠道、消息类型这类封闭集合，漏处理一类的事故在运行时才暴露，排查成本以小时计；密封加穷尽检查把暴露点提前到编译期，成本为零。边界：密封只适合子类集合确实封闭的场景，开放扩展的插件式设计用它会绑死手脚。反例易错点：加了 default 分支就放弃了穷尽检查，新子类会被默认分支吞掉，密封的保护当场失效；要穷尽就别写 default。
```python
kinds = ["文件", "食品", "易碎"]
handled = ["文件", "食品"]
print([k for k in kinds if k not in handled])
```
复算输出 未处理类别为易碎一类，与手算一致。
### 延伸知识
- [Java-异常体系](开发语言/Java/Java-异常体系.md)：编译期拦截与运行时抛错是两种防线。
- [设计模式](开发语言/Java/设计模式.md)：封闭集合用密封，开放扩展用策略。
### 小技巧与冷知识
- 写 switch 处理密封类型时忍住不写 default，穷尽检查才生效。
- 枚举适合无数据的封闭集合，密封类适合各子类带不同数据。
### 面试与自测
问题：密封类加模式匹配解决了什么问题？
**参考答案：** 它把子类集合封闭并让编译器检查 switch 是否处理全部分支，新增子类漏处理时编译报错，避免运行时走默认分支被悄悄吞掉；代价是不适合开放扩展场景。
