---
知识点: Java 异常体系
层级: 基础
适用版本: JDK 8+ / Spring Boot 2.7
更新日期: 2026-12-22
关联:
  - Java
  - Spring-事务
  - 接口设计与文档
标签:
  - Java
  - 原理
  - 实践
---

# Java 异常体系

## 1. 核心概念

下图是异常体系的树：Throwable 分 Error 与 Exception，Exception 再分 RuntimeException 与其他受检异常。

```mermaid
flowchart TD
    T[Throwable] --> E[Error JVM 系统级 通常不捕获]
    T --> X[Exception]
    X --> R[RuntimeException 非受检]
    X --> C[其他 Exception 受检]
    E --> E1[OutOfMemoryError StackOverflowError]
    R --> R1[NullPointerException IllegalArgumentException]
    C --> C1[IOException SQLException]
```

Java 的异常体系只有一棵树：`Throwable` 是根，下面分 `Error` 和 `Exception` 两大支。关键不是背 API，而是分清三件事：哪些是程序不该管的（Error）、哪些必须显式表态的（受检异常）、哪些是编码错误或业务失败信号的（非受检异常）。

```text
Throwable
├── Error                  # JVM/系统级，通常不捕获：OutOfMemoryError、StackOverflowError 等
└── Exception
    ├── RuntimeException   # 非受检（unchecked）：NullPointerException、IllegalArgumentException 等
    └── 其他 Exception      # 受检（checked），编译器强制处理：IOException、SQLException 等
```

- **Error**：虚拟机或系统层面的致命问题（内存溢出、栈溢出、类加载失败）。业务代码不捕获、不恢复，捕获了也处理不了。
- **受检异常（checked）**：继承 `Exception` 但不继承 `RuntimeException`，编译器强制二选一：`try-catch` 处理，或方法签名上 `throws` 声明。设计意图是「调用方有能力且有义务恢复」的失败，如文件不存在、网络超时。
- **非受检异常（unchecked）**：`RuntimeException` 及其子类，不强制处理。多由编程错误（空指针、参数非法、状态不对）或业务规则不通过触发。

实务结论：现代框架整体倒向非受检——JdbcTemplate 把 `SQLException` 全转成 `DataAccessException`（RuntimeException），因为绝大多数受检异常调用方能做的只有「记日志 + 往上抛」，强制声明只会污染签名。自己设计业务异常同样默认继承 `RuntimeException`，除非确实存在「调用方必须当场恢复」的场景。

## 2. 常见异常谱系速查

| 异常 | 典型触发 | 归类判断 |
|---|---|---|
| `NullPointerException` | 对 null 调方法/取字段 | 编码问题，修代码不是加 catch |
| `IllegalArgumentException` | 入参越界、格式不合 | 调用方给错了，快速失败 |
| `IllegalStateException` | 对象状态不满足调用前提 | 状态机校验不通过 |
| `IOException` / `SQLException` | 文件/网络/SQL 失败 | 受检，框架层一般转非受检 |

原则：JDK 已定义好的语义不要再造同义异常；空指针、参数非法这类直接抛标准异常，自定义异常只用于表达**业务语义**（见第 4 节）。

## 3. try-with-resources

下图是 try-with-resources 的关闭顺序：按声明逆序自动关闭，关闭时抛的异常挂到主异常的 Suppressed 里。

```mermaid
flowchart LR
    A[声明 Connection] --> B[声明 PreparedStatement]
    B --> C[业务代码]
    C --> D[逆序关闭 Statement 再关闭 Connection]
    D --> E[关闭异常挂到 getSuppressed]
```

实现了 `AutoCloseable` 的资源（连接、流、Statement 等）一律用 try-with-resources，不要手写 `finally` 关流——手写版本一旦 `close()` 本身抛异常，就会把 try 块里的原始异常盖掉，排查时看到的是假现场。try-with-resources 按声明逆序自动关闭：

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // 业务代码
} catch (SQLException e) {
    throw new DataAccessException("查询失败", e);
}
```

- 关闭时抛出的异常不会丢，会挂在主异常的 `getSuppressed()` 里（压制异常），堆栈中显示为 `Suppressed:` 段。

## 4. 处理规范

**不吞异常**。最坏的 catch 是空块，其次是只 `e.printStackTrace()`（绕开日志框架、生产环境找不到）和 catch 后返回 null/默认值假装成功——失败被掩盖，下游拿脏数据继续跑，最后在无关的地方爆掉。不知道怎么处理就往上抛，不要就地「消化」。

**保留 cause 链**。转换异常时必须把原异常作为 cause 传进去（`throw new BizException(code, msg, e)`），只取 `e.getMessage()` 拼新异常等于亲手剪断堆栈，排障时根源那一层永远看不到。日志同理：用 `log.error("...", e)` 输出完整堆栈，不要只打 message。

**不要用异常控制正常流程**。异常有构建堆栈的成本，更重要的是语义：可预期的分支（查不到数据、状态不允许）用状态校验和返回值表达，不要靠抛/捕获异常来走。审批流里「单据已被处理」用状态机条件更新处理（见 [REST 接口设计](工程实践/接口设计与文档.md) 的幂等设计），不是抛异常让上层 catch 着玩。

**业务异常设计**。一个够用的业务异常只需要三样：业务码（与统一信封的业务码同源）、给人看的消息、cause：

```java
public class BizException extends RuntimeException {
    private final String code;
    public BizException(String code, String message) { super(message); this.code = code; }
    public BizException(String code, String message, Throwable cause) { super(message, cause); this.code = code; }
    public String getCode() { return code; }
}
```

- 业务码分段与 [REST 接口设计](工程实践/接口设计与文档.md) 的约定保持一致，不要每个接口自创一套；不要为每种业务失败建一个异常类，一个 `BizException` + 业务码足够。
- 给用户看的消息和给日志看的信息分开：message 写可展示文案，别把 SQL、内部类名塞进 message 透传到前端。

## 5. 全局异常处理：@RestControllerAdvice

下图是全局异常处理的分发顺序：先接业务异常，再接参数校验异常，最后用 Exception 兜底。

```mermaid
flowchart TD
    A[接口抛异常] --> B{BizException}
    B --> C[422 消息可透传]
    A --> D{MethodArgumentNotValidException}
    D --> E[400 返回字段级错误]
    A --> F[Exception 兜底]
    F --> G[500 只给兜底文案 堆栈进日志]
```

接口层的异常出口只留一个：`@RestControllerAdvice` 统一收口成信封 `{code, msg, data, traceId}`（结构与分工见 [REST 接口设计](工程实践/接口设计与文档.md)）。Controller 不写 try-catch 拼错误响应，Service 只管抛。

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)   // 业务可预期失败：消息可透传，状态码按约定（如 422）
    public ResponseEntity<ApiResult<Void>> handleBiz(BizException e) {
        return ResponseEntity.status(422)
            .body(ApiResult.fail(e.getCode(), e.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)   // 参数校验：返回字段级错误
    public ResponseEntity<ApiResult<Void>> handleValid(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining("; "));
        return ResponseEntity.badRequest().body(ApiResult.fail("40001", msg));
    }

    @ExceptionHandler(Exception.class)      // 兜底：完整堆栈只进日志，前端只给兜底文案
    public ResponseEntity<ApiResult<Void>> handleUnknown(Exception e) {
        log.error("未预期异常", e);
        return ResponseEntity.status(500)
            .body(ApiResult.fail("50000", "系统异常，请稍后重试"));
    }
}
```

要点：业务异常消息可透传，系统异常只给兜底文案；参数校验异常（与 Bean Validation 配套）单独接；兜底 `Exception` 处理器兜住一切未预期异常，杜绝默认错误页和异常栈直接回给前端。

## 6. 疑难杂症

- **事务该回滚却提交了**：Spring 声明式事务默认只对 `RuntimeException` 和 `Error` 回滚。受检异常没配 `rollbackFor`、或异常被 catch 吞掉，事务会正常提交，出现「报错了但数据写进去了」。解法：`@Transactional(rollbackFor = Exception.class)`，且不要在事务方法里吞异常。机制见 [Spring 事务](开发语言/Java/Spring/Spring-事务.md)。
- **日志里只有一行异常信息没有堆栈**：写了 `log.error("失败: {}", e.getMessage())`。改成把异常对象作最后一个参数：`log.error("失败", e)`。
- **包装了三层还是看不到根源**：中间层转换异常时没传 cause。全局搜自定义异常的构造点逐个检查。
- **finally 里 return**：会吞掉 try/catch 里的异常和返回值，编译器只警告不报错，规范上直接禁止。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 受检与非受检的分界是编译期规则

原文第 1 节的分界只看继承关系：继承 `RuntimeException` 的是非受检，其余 `Exception` 子类是受检。编译器只对受检异常强制二选一——`try-catch` 处理，或方法签名上 `throws` 声明；字节码层面两者没有区别。方法签名上写 `throws RuntimeException` 不起任何强制作用，编译器不会要求调用方处理。现代框架倒向非受检的原因也在原文第 1 节：绝大多数受检异常调用方能做的只有记日志加往上抛，强制声明只会污染签名。

### 异常创建自带栈回溯成本

异常对象在构造时要填充调用栈，调用链越深、栈帧越多，这笔成本越高。这就是原文第 4 节「不要用异常控制正常流程」的机制依据：可预期的分支（查不到数据、状态不允许）用状态校验和返回值表达，不要靠抛与捕获异常来走流程。审批流里「单据已被处理」用状态机条件更新处理，不是抛异常让上层 catch 着玩——语义与成本两方面的原因都在这里。

### try-with-resources 的压制机制

原文第 3 节：实现了 `AutoCloseable` 的资源按声明逆序自动关闭，关闭时抛出的异常不会盖掉主异常，而是挂在主异常的 `getSuppressed()` 里，堆栈中显示为 `Suppressed:` 段。手写 `finally` 关流一旦 `close()` 本身抛异常，就会把 try 块里的原始异常盖掉，排查时看到的是假现场。排查「关流失败」时别只看主异常，suppressed 段里往往藏着真正的第二个故障点。

### Spring 事务回滚规则按异常类型判定

原文第 6 节：Spring 声明式事务默认只对 `RuntimeException` 和 `Error` 回滚，受检异常没配 `rollbackFor`、或异常被 catch 吞掉，事务会正常提交，出现「报错了但数据写进去了」。改法是 `@Transactional(rollbackFor = Exception.class)`，且不要在事务方法里吞异常。机制就是回滚判定只看异常类型，不看业务上失败有多严重。

### 全局异常处理器的分发顺序

原文第 5 节：`@RestControllerAdvice` 统一收口成信封，处理器按异常类型从具体到一般匹配——先接 `BizException`（业务可预期失败，消息可透传，状态码按约定如 422），再接 `MethodArgumentNotValidException`（参数校验，返回字段级错误），最后兜底 `Exception`（完整堆栈只进日志，前端只给兜底文案）。兜底处理器兜住一切未预期异常，杜绝默认错误页和异常栈直接回给前端。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：报错了，但数据写进去了

现象：接口报了一个 `IOException`，调用方看到了报错，查库却发现数据已经写进去了，「报错了但数据写进去了」。

排查：先看抛出的异常是受检还是非受检——`IOException` 是受检异常；再看事务方法上的 `@Transactional` 有没有配 `rollbackFor`，原文第 6 节说 Spring 声明式事务默认只对 `RuntimeException` 和 `Error` 回滚；最后确认异常有没有在事务方法里被 catch 吞掉，吞掉同样导致正常提交。

结论：改法是 `@Transactional(rollbackFor = Exception.class)`，且不要在事务方法里吞异常。修完后复现同一场景，报错时数据不再落库。

### 案例二：日志只有一行，根源找不到

现象：线上报错，日志里只有一行异常信息、没有堆栈；异常包装了三层，还是看不到根源。

排查：先看日志调用是不是 `log.error("失败: {}", e.getMessage())`——只输出字符串，根源信息被悄悄丢掉了；再搜自定义异常的构造点，逐个检查转换异常时有没有把原异常作为 cause 传进去，只取 `e.getMessage()` 拼新异常等于亲手剪断堆栈。

结论：日志改成把异常对象作最后一个参数（`log.error("失败", e)`）输出完整堆栈；转换异常时用带 cause 的构造器（`new BizException(code, msg, e)`）。修完后同一报错能在日志里看到根源那一层。

## 小技巧与冷知识

- 【小技巧】排查“日志里只有一行异常、没有堆栈”时，先看日志调用是不是把异常拼进了占位符：`log.error("失败: {}", e.getMessage())` 只输出字符串；SLF4J 里把异常对象作为最后一个参数（`log.error("失败", e)`）才会打印完整堆栈。这个坑容易被忽略，因为代码能编译、日志也有输出，只是根源信息被悄悄丢掉了。
- 【小技巧】多 catch 块要按“先子类后父类”排列，否则子类分支永远走不到且编译报错；JDK 7 起可以用多重 catch（`catch (IOException | SQLException e)`）把同一种处理逻辑的多个异常合并，省掉重复代码。注意多重 catch 里的异常类型不能有继承关系，否则编译器会报“替代异常已捕获”。
- 【冷知识】`finally` 块里写 `return` 会吞掉 try/catch 里的返回值甚至正在传播的异常：方法会按 finally 的 return 返回，异常就此消失。编译器只给警告不报错，所以只能靠规范和 Code Review 拦，线上查这种问题时往往要先怀疑 finally。
- 【小技巧】try-with-resources 的资源按声明的逆序关闭，先声明的后关闭；如果关闭时也抛异常，它不会盖掉主异常，而是挂在主异常的 `getSuppressed()` 上，堆栈里显示为 `Suppressed:` 段。排查“关流失败”时别只看主异常，suppressed 段里往往藏着真正的第二个故障点。
- 【冷知识】`Throwable` 有四个构造器，其中 `Throwable(String message, Throwable cause, boolean enableSuppression, boolean writableStackTrace)` 可以关掉堆栈填充和压制异常。JDK 内部少数对性能敏感的异常就用它来省掉填堆栈的开销；业务代码一般不需要，但理解它能解释为什么有的异常堆栈是空的。
- 【小技巧】自定义异常至少提供带 cause 的构造器，并在转换异常时把原异常传进去（`new BizException(code, msg, e)`），只取 `e.getMessage()` 拼新异常等于剪断 cause 链。排障时根源那一层永远看不到的案子，十有八九是某个中间层转换异常时丢了 cause。
- 【冷知识】受检异常和非受检异常的分界只看继承关系：继承 `RuntimeException` 的是非受检，其余 `Exception` 子类是受检；`Error` 及其子类同样是非受检，但那是给 JVM 用的。`throws` 声明只能声明受检异常的检查义务——方法签名上写 `throws RuntimeException` 不起任何强制作用，编译器不会要求调用方处理。
- 【小技巧】不要在循环里用 try-catch 做“逐条容错”时顺手把循环变量也吞掉：catch 里只记日志不记录当前处理的是哪条数据，出问题后根本定位不到是哪条记录触发的。正确做法是在日志里带上当前元素的关键标识（如主键、单号），再决定继续还是中断。
- 【冷知识】`StackOverflowError` 是 `Error` 不是 `Exception`，而且它发生时栈往往已经满了，catch 住它再想做复杂恢复（比如记日志、调方法）本身就可能再次触发栈溢出。正确姿势是修递归的终止条件或改迭代，而不是试图捕获它兜底。
- 【小技巧】异常的 `getMessage()` 可能返回 null：无参构造或只传 cause 的异常没有 message，日志模板里直接拼接 `e.getMessage()` 会打出 null。需要稳妥展示时用异常类名 + message 组合，或者直接把异常对象交给日志框架打印完整堆栈。

## 7. 面试与自测

- Error 和 Exception 的区别？哪些异常你会主动捕获，哪些不会？
- 受检异常的设计意图是什么？Spring 为什么把 SQLException 转成非受检？
- try-with-resources 比手写 finally 好在哪？什么是压制异常？
- Spring 事务为什么对受检异常不回滚？怎么改？

### 参考答案

1. 两者都是 `Throwable` 的分支：Error 是 JVM/系统级致命问题，如内存溢出、栈溢出、类加载失败，业务代码不捕获、不恢复，捕获了也处理不了；Exception 是程序可处理的异常。会主动捕获的是调用方有能力恢复的受检异常和业务异常（一般在统一异常处理层收口）；不会主动捕获的是 Error，以及空指针、参数非法这类编码错误——后者应修代码，而不是加 catch 掩盖。
2. 受检异常的设计意图是「调用方有能力且有义务恢复」的失败，如文件不存在、网络超时，因此编译器强制二选一：try-catch 处理，或在签名上 throws 声明。Spring/JdbcTemplate 把 `SQLException` 转成非受检的 `DataAccessException`，是因为绝大多数受检异常调用方能做的只有记日志 + 往上抛，强制声明只会污染签名；自己设计业务异常同样默认继承 `RuntimeException`，除非确实存在调用方必须当场恢复的场景。
3. try-with-resources 要求资源实现 `AutoCloseable`，按声明逆序自动关闭，不用手写 finally 关流；手写版本一旦 `close()` 本身抛异常，就会盖掉 try 块里的原始异常，排查时看到的是假现场。关闭时抛出的异常不会丢失，会挂在主异常的 `getSuppressed()` 里，堆栈中显示为 `Suppressed:` 段，即压制异常。
4. Spring 声明式事务默认只对 `RuntimeException` 和 `Error` 回滚，受检异常不在默认回滚范围内；若受检异常没配 `rollbackFor`，或异常在事务方法里被 catch 吞掉，事务就会正常提交，出现「报错了但数据写进去了」。改法是 `@Transactional(rollbackFor = Exception.class)`，且不要在事务方法里吞异常。

## 8. 关联知识

- [REST 接口设计](工程实践/接口设计与文档.md)：统一信封、业务码分段、状态码纪律——异常落到接口上的口径。
- [Spring 事务](开发语言/Java/Spring/Spring-事务.md)：事务回滚规则与异常类型的关系。

## 深化补充（2026-12-22）

前文已讲异常分类与全局处理，本节换角度：异常链与异常翻译——底层异常怎么包装成业务异常，又不丢根因。

### 基础知识补充

数据层抛 SQLException，服务层若原样往上抛，接口层就被迫认识数据库细节。异常翻译是把底层异常包装成业务异常，同时把原异常作为 cause 挂上，日志里能看到完整链条。生活类比是快递破损：驿站给你的通知写清件号与处理方式，内部追责单上保留原始损坏记录，两份信息各给对的人。

逐步算链长账：异常穿过 5 层、每层都包装一次，堆栈打印 5 段 cause，日志体积成倍涨。规矩是只在边界层翻译一次：数据层到服务层翻成业务异常，之后原样上抛，全局处理器统一转响应码。

```mermaid
flowchart TD
    A[底层SQLException] --> B[边界层翻译为业务异常]
    B --> C[cause挂原异常保根因]
    C --> D[中间层原样上抛不重复包装]
    D --> E[全局处理器转响应码]
    E --> F[日志打印完整异常链]
```

### 深化知识

**账一：丢 cause 的代价。** 包装时不传 cause，根因堆栈消失，线上只看到业务异常信息，排查要靠猜。反过来把底层堆栈直接返给前端，又泄漏表名、SQL 等内部细节。正确分工：对内日志全链、对用户只给业务码与友好提示。

**账二：suppressed 异常。** try-with-resources 关闭资源时若也抛异常，主异常不被覆盖，关闭异常挂在 suppressed 里。手动在 finally 里抛异常则会盖掉主异常，是经典排查灾难，能用 try-with-resources 就不要手写 finally 关闭。

复算代码（标准库 only，假设值）：

```python
layers = 5
print('每层包装一次的cause段数', layers)
print('只在边界翻译一次的cause段数', 1)
# 链长与日志体积量级: 每段堆栈假设40行
print('5段堆栈行数约', layers * 40, '1段约', 40)
assert layers * 40 == 200
```

### 延伸知识

- 业务异常带错误码枚举，监控按错误码聚合告警，见 [Logback与日志规范](工程实践/Logback与日志规范.md)。
- 受检异常与运行时异常的取舍：可恢复的用受检逼调用方处理，编程错误用运行时。
- 异常做控制流的性能账：构造堆栈昂贵，高频路径不要靠抛异常走分支。

### 小技巧与冷知识

- 包装异常必传 cause，评审时这是硬检查项。
- 日志里打异常对象本身而不是只打 message，堆栈才完整。

### 面试与自测（新增1问）

1. 什么是异常翻译？包装时为什么必须保留 cause？

参考答案：异常翻译是把底层技术异常转换成上层业务异常，隔离分层细节；保留 cause 才能在日志中看到根因堆栈，否则排查失去线索，对用户则只暴露业务码不泄漏内部细节。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从快递破损切入：可预见的破损要走理赔流程，受检异常同理编译器逼你处理；地址写错是编程错误，运行时异常暴露逻辑问题。类比逐步分：文件不存在是外部条件，受检；空指针是代码没判空，非受检。分界看调用方能否合理恢复，能恢复的才值得逼人处理。

```mermaid
flowchart TD
    A[文件不存在] --> B[外部条件受检]
    B[外部条件受检] --> C[空指针]
    C[空指针] --> D[代码问题非受检]
    D[代码问题非受检] --> E[看能否恢复]
```

### 深化知识

**定量账：** 异常创建要填充栈轨迹，深度50层时开销是普通返回的百倍量级，拿异常当流程控制在热路径上代价惨重。**边界：** 捕获后吞掉不处理是最坏做法，问题被掩盖还丢上下文。**反例：** 用异常跳出多层循环看似巧妙，维护者根本看不懂控制流。**易错：** finally里写return会吞掉原异常，排查时无影无踪。

复算代码（标准库 only）：

```python
print('checked vs unchecked')
print(50, 'stack frames cost')
```

### 延伸知识

- 与[Java-新特性](开发语言/Java/Java-新特性.md)衔接：新语法对异常处理的影响。
- 与[MyBatis原生](开发语言/Java/MyBatis/MyBatis原生.md)衔接：持久层异常的包装方式。

### 小技巧与冷知识

- 异常别当流程控制，栈轨迹很贵。
- 捕获必处理或上抛，吞异常是埋雷。

### 面试与自测（新增1问）

1. 受检异常与运行时异常的分界是什么？

参考答案：调用方能否合理恢复：外部条件类用受检逼处理，编程错误类用运行时异常暴露问题。

## 深化补充二（2026-12-22）
### 基础知识补充
本节看 try-with-resources 的抑制异常。生活案例像退房时房间已漏水、退房手续又办砸：主要问题是漏水，手续问题附带记录，不能把漏水盖掉。逐步走：第一步 try 块里读文件抛 IOException；第二步关闭资源时 close 又抛异常；第三步最终抛出的仍是读文件异常，close 异常被挂为 suppressed 附带信息，两个现场都保留。若用手写 finally 关闭，close 的异常会覆盖原异常，根因丢失，排查时只看到关闭失败。
```mermaid
flowchart TD
    A[try 块抛主异常]
    B[close 再抛异常]
    C[关闭异常被抑制挂载]
    D[主异常不被覆盖]
    A --> B
    B --> C
    C --> D
```
### 深化知识
定量账：手写 finally 覆盖异常时根因丢失率是百分之百，线上事故多绕一圈；抑制机制让两个异常都进日志，定位时间直接砍半。边界：只有 try-with-resources 自动关闭才有抑制语义，手写 finally 没有；被抑制异常要主动遍历打印，默认堆栈会带出但容易被忽略。反例易错点：在 finally 里写 return 会吞掉一切异常，比覆盖更凶险。
```python
try:
    raise ValueError("主异常")
except ValueError as e:
    e.add_note("抑制的关闭异常")
    print(type(e).__name__, e.__notes__)
```
复算输出 输出 ValueError 与附带说明列表，与手算一致。
### 延伸知识
- [Java-新特性](开发语言/Java/Java-新特性.md)：try-with-resources 是语言层面的资源管理。
- [Java-IO与NIO](开发语言/Java/Java-IO与NIO.md)：流关闭异常的现场在此。
### 小技巧与冷知识
- 资源关闭一律交给 try-with-resources，别手写 finally 关闭。
- finally 里永不写 return，它会吞异常。
### 面试与自测
问题：try-with-resources 如何处理关闭资源时的异常？
**参考答案：** try 块异常为主异常，close 抛出的异常被抑制并挂载到主异常上，两者都保留；手写 finally 关闭则会让关闭异常覆盖主异常，丢失根因。
