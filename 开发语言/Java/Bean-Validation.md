---
知识点: Bean Validation 参数校验
层级: 基础
适用版本: Spring Boot 2.7
更新日期: 2026-12-22
关联:
  - Java
  - Spring-Boot
标签:
  - Java
  - 实践
---

# Bean Validation 参数校验

## 1. 核心概念

Bean Validation（JSR 380，校验注解规范）+ Hibernate Validator（默认实现）的分工是：注解声明「字段长什么样才合法」，框架在入参绑定后自动校验，业务代码不再写满屏 if 判空。它只管**格式与范围这类无状态规则**（非空、长度、正则、数值区间）；「客户状态必须正常」「额度够不够」这类要查库的业务规则不在它的范围，仍放 Service。

```xml
<!-- Boot 2.3+ 必须显式加，web starter 里没有了 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

## 2. 常用注解速记

| 注解 | 作用 | 注意 |
|---|---|---|
| `@NotNull` | 不能为 null | 对字符串拦不住空串 |
| `@NotBlank` | 字符串不能为 null/纯空白 | 只能用在 CharSequence 上 |
| `@NotEmpty` | 集合/字符串长度 > 0 | 拦不住纯空白字符串 |
| `@Size(min,max)` | 字符串长度/集合大小 | 用在数值上会校验失败 |
| `@Pattern(regexp)` | 正则 | 写错正则启动即报错，先本地验 |
| `@DecimalMin/@DecimalMax` | BigDecimal 区间，字符串参数 | 比用 double 的 `@Min` 安全 |
| `@Min/@Max` | 整数区间 | 用 long 传参 |
| `@Email` | 邮箱格式 | 只验格式，不验域名真实性 |
| `@Past/@Future` | 日期在过去/未来 | 用在生日、到期日 |
| `@Positive/@Negative` | 正数/负数 | JDK 与版本差异小，可放心用 |

区分 `@NotNull/@NotEmpty/@NotBlank` 是最常见的面试与实战混淆点：校验字符串必填一律 `@NotBlank`，只用 NotNull 会漏掉 `""`。

## 3. 触发与级联

下图是校验的触发与级联链路：入参 @Valid 触发，嵌套对象和集合元素都要单独标 @Valid 才会级联。

```mermaid
flowchart LR
    Controller[Controller 入参] --> Valid[Valid 触发校验] --> DTO[LoanApplyDTO 字段校验]
    DTO --> Nested[嵌套对象 Valid 级联]
    DTO --> ListElem[集合元素 Valid 加泛型注解双写]
```

```java
@Data
public class LoanApplyDTO {
    @NotBlank(message = "客户名称不能为空")
    private String custName;
    @Pattern(regexp = "^1[3-9]\\d{9}$", message = "手机号格式错误")
    private String mobile;
    @DecimalMin(value = "10000", message = "金额不能小于1万")
    private BigDecimal amount;
    @Valid // 嵌套对象级联校验，别漏
    private List<@NotBlank String> materials;
}

@PostMapping("/apply")
public R<String> apply(@Valid @RequestBody LoanApplyDTO dto) { ... }
```

- `@Valid` 只在 Controller 入参 / `@Validated` 的 Service 方法上才触发；DTO 字段上的注解本身不会"自动"生效。
- 嵌套对象要单独标 `@Valid` 才会级联进去校验；嵌套集合校验要双写：字段上 `@Valid` + 泛型上注解（`List<@NotBlank String>`），否则集合元素不校验。
- 非 `@RequestBody` 的散参数（`@RequestParam`、路径变量、方法参数直接是基本类型）要校验，注解标在参数上，且类上必须加 `@Validated`，触发的异常也换成 `ConstraintViolationException`，全局处理要单独接。
- Service 层方法校验同样靠类上 `@Validated` + 参数注解，适合内部接口的二次防线。

## 4. 统一异常返回

下图是两条异常通道的分流：RequestBody 校验失败与散参数校验失败抛不同的异常，全局处理要各接一个。

```mermaid
flowchart TD
    Fail[校验失败] --> A[RequestBody 失败]
    Fail --> B[散参数 方法校验失败]
    A --> E1[MethodArgumentNotValidException]
    B --> E2[ConstraintViolationException]
    E1 --> Handler[ValidateHandler 统一返回]
    E2 --> Handler
```

```java
// 统一异常返回
@RestControllerAdvice
public class ValidateHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public R<?> handle(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining("; "));
        return R.fail("参数校验失败: " + msg);
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public R<?> handle(ConstraintViolationException e) {
        return R.fail("参数校验失败: " + e.getMessage());
    }
}
```

两个异常都要接：`@RequestBody` 校验失败抛 `MethodArgumentNotValidException`（表单绑定是 `BindException`），散参数/方法校验失败抛 `ConstraintViolationException`。只接一个，另一条路径就会漏成 500，是联调时最常见的「校验没生效」假象——其实校验生效了，只是异常没人接。

## 5. 分组与自定义校验

- 新增/修改共用 DTO 时用分组：`@Validated(Create.class)` / `@Validated(Update.class)`，`@NotNull(groups = Update.class)` 按场景生效。分组接口是普通空接口；注意一旦用了分组，未指定 groups 的注解属于默认组 `Default`，触发时没带 Default 就不会校验，这是分组最容易踩的坑——要么全字段都标组，要么触发时把 `Default.class` 一起带上。
- 跨字段规则（如「结束日期必须晚于开始日期」）单个字段注解表达不了，用类级自定义注解：写一个标在类上的注解 + `ConstraintValidator` 实现，在 `isValid` 里拿整个对象判断。
- 与数据库相关的唯一性等校验（如证件号不能重复）不要塞进 Validator 里查库：校验层会变得难测且时机不对（经验：放 Service，且数据库唯一索引兜底）。

## 6. 快速失败

默认会把所有字段错误收集完再抛。入参层层嵌套、校验很重时可开快速失败：给 `Validator` 配置 `fail_fast=true`（Hibernate Validator 属性），第一个错误就返回。网关层/对外接口更适合快速失败，省时间也少暴露内部结构。

## 7. 边界

- 校验是第一道防线，不是唯一防线：金额、状态机流转这类业务规则放 Service 里再查一遍。
- message 里别拼用户输入，防日志注入；对外返回的错误信息只给字段名与规则描述，不回显完整入参。


## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 注解与校验器的分工

Bean Validation（JSR 380，校验注解规范）加 Hibernate Validator（默认实现）的分工是：注解声明「字段长什么样才合法」，框架在入参绑定后自动校验，业务代码不再写满屏 if 判空。它只管格式与范围这类无状态规则（非空、长度、正则、数值区间）；「客户状态必须正常」「额度够不够」这类要查库的业务规则不在它的范围，仍放 Service。Boot 2.3 起 web starter 里没有 validation，必须显式加 `spring-boot-starter-validation` 依赖。

### 触发点机制

`@Valid` 只在 Controller 入参与 `@Validated` 的 Service 方法上才触发；DTO 字段上的注解本身不会「自动」生效。非 `@RequestBody` 的散参数（`@RequestParam`、路径变量、方法参数直接是基本类型）要校验，注解标在参数上，且类上必须加 `@Validated`，触发的异常也换成 `ConstraintViolationException`，全局处理要单独接。

### 级联机制

嵌套对象要单独标 `@Valid` 才会级联进去校验；嵌套集合校验要双写：字段上 `@Valid` 加泛型上注解（`List<@NotBlank String>`），否则集合元素不校验。漏写任何一边，校验链就断在那一层，表现为「校验没生效」。

### 分组机制

新增与修改共用 DTO 时用分组：`@Validated(Create.class)` 与 `@Validated(Update.class)`，`@NotNull(groups = Update.class)` 按场景生效。分组接口是普通空接口。`@Valid` 不支持分组，`@Validated` 才支持——`@Valid` 没有 groups 属性，Controller 入参只写 `@Valid` 时，分组注解永远按默认组跑。最容易踩的坑是一旦用了分组，未指定 groups 的注解属于默认组 `Default`，触发时没带 `Default` 就不会校验；要么全字段都标组，要么触发时把 `Default.class` 一起带上。

### 两条异常通道

`@RequestBody` 校验失败抛 `MethodArgumentNotValidException`（表单绑定是 `BindException`），散参数与方法校验失败抛 `ConstraintViolationException`。全局处理两个都要接，只接一个，另一条路径就会漏成 500，是联调时最常见的「校验没生效」假象——其实校验生效了，只是异常没人接。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：嵌套集合校验「没生效」

现象：`LoanApplyDTO` 的 `materials` 是 `List<@NotBlank String>`，提交了含空字符串元素的材料清单，接口却直接通过了校验。

排查：字段上漏标了 `@Valid`，嵌套集合根本没被级联校验；泛型上的 `@NotBlank` 只在字段 `@Valid` 存在时才对元素生效。原文第 3 节的规则是双写——字段上 `@Valid` 加泛型上注解，只写一个集合元素不校验。

结论：字段补上 `@Valid`，与泛型注解双写。修完后同一请求返回字段级错误，`materials` 的空字符串元素被拦下。

### 案例二：校验生效了，却返回 500

现象：散参数校验失败（`@RequestParam` 上标了注解），接口返回 500 而不是参数错误，前端拿不到字段级提示。

排查：全局处理只接了 `MethodArgumentNotValidException`，散参数失败抛的是 `ConstraintViolationException`，没人接就漏成 500。原文第 4 节明确要求两个异常都要接。

结论：全局处理补接 `ConstraintViolationException`，与 `MethodArgumentNotValidException` 分开处理。修完后同一请求返回统一的参数校验失败响应，不再是 500。

## 小技巧与冷知识

【小技巧】`@Valid` 不支持分组，`@Validated` 才支持：标准的 `@Valid` 没有 groups 属性，想按新增/修改分组校验，必须用 Spring 的 `@Validated(Create.class)`。Controller 入参只写 `@Valid` 时，分组注解永远按默认组跑，分组写了等于白写；原文第 5 节的分组用法，触发端必须配 `@Validated` 才能生效。

【小技巧】`@Pattern` 的正则不用写 `^...$`：Bean Validation 默认用全串匹配（`Matcher.matches()`），正则本来就要整个字符串都合上才算通过，两端锚点是多余的。原文手机号例子里的 `^1[3-9]\d{9}$` 去掉 `^` 和 `$` 效果完全一样；少了锚点，正则也更短、更好读。

【小技巧】`BindingResult` 紧跟 `@Valid` 参数时不抛异常：想在方法里自己处理校验错误（比如只返回第一个字段的错误），在被校验参数后面立刻加一个 `BindingResult` 参数，校验失败就不再抛 `MethodArgumentNotValidException`，而是把错误装进它里面等你取。位置必须紧跟被校验参数，中间隔一个别的参数就失效，又会回到抛异常的老路。

【小技巧】`@NotBlank` 标在数字上会直接报错：它只能用在 CharSequence 上，标在 `Integer`、`Long` 这类字段上，校验跑到它时会抛 `UnexpectedTypeException`，而不是“拦不住”。数字必填用 `@NotNull`，范围用 `@Min`/`@Max`；把字符串的注解顺手复制到数字字段上，是复制粘贴时最常见的翻车。

【小技巧】`message` 里能插注解的属性值：`@Size(min = 2, max = 20, message = "长度必须在 {min} 到 {max} 之间")`，`{min}`、`{max}`、`{regexp}` 这些占位符会被替换成注解上写的实际值。改了注解的数值不用再改文案，提示语和规则永远对得上；原文例子里的 message 全是写死数字，规则一改文案就跟着过期。

【小技巧】快速失败的属性全名是 `hibernate.validator.fail_fast`：原文第 6 节只写了 `fail_fast`，创建 `ValidatorFactory` 时要传这个全名才生效，配置文件里只写 `fail_fast=true` 是配不上的。Spring Boot 里没有现成的开关，要自定义 `LocalValidatorFactoryBean` 或在建 Validator 时显式传这个属性；配完拿一个非法 DTO 测一下，只报一个错才是真的开了快速失败。

【小技巧】单元测试里直接校验 DTO，不用启动 Spring：`Validation.buildDefaultValidatorFactory().getValidator().validate(dto)` 返回 `Set<ConstraintViolation>`，几行代码就能验证注解写没写对、分组生没生效。比起调一次接口再看返回 400，这招在测试里定位“到底是哪个注解没生效”快得多；DTO 改了注解，先跑这个测试再联调。

【冷知识】`@Size` 数的是 UTF-16 代码单元，不是用户看到的字符数：一个 emoji 在 Java 字符串里占两个 char，`@Size(max = 10)` 的字段里放 6 个 emoji 就超了。按“用户看到的字符数”限长得自己写校验，用 `codePointCount` 数码点；昵称、备注这类允许 emoji 的字段直接用 `@Size` 限长，边界上会比预期严一倍。

【冷知识】Bean Validation 一共三代：JSR 303（1.0，2009 年）、JSR 349（1.1，2013 年）、JSR 380（2.0，2017 年，新增容器元素约束和 `@NotBlank`、`@PositiveOrZero` 这些注解）。3.0 改名 Jakarta Validation，包名从 `javax.validation` 改成 `jakarta.validation`；Spring Boot 2.7 用的还是 2.0 的 `javax` 包，照着新版文档抄导入会编译不过。

【小技巧】`@Email` 默认只验格式骨架，想卡具体域名要自己收紧：它不管域名是不是真实存在，也不限制后缀，用 `@Email(regexp = ".*@company\\.com$")` 才能限定只收公司邮箱。原文第 2 节说了“只验格式，不验域名真实性”，落地时要么接受这个宽松度、要么用 `regexp` 属性或再叠一个 `@Pattern` 收紧，别指望默认的 `@Email` 替你挡住随便填的邮箱。

## 8. 面试与自测

1. 字符串必填该用 `@NotNull`、`@NotEmpty` 还是 `@NotBlank`？三者各拦不住什么？
2. 嵌套对象和集合元素校验经常漏写什么，导致“校验没生效”？
3. `@RequestBody` 入参和散参数（`@RequestParam`、路径变量）校验失败抛的异常一样吗？全局处理要接哪几个？

### 参考答案

1. 字符串必填一律 `@NotBlank`：`@NotNull` 只拦 null，拦不住 `""`；`@NotEmpty` 拦不住纯空白字符串；`@NotBlank` 拦 null 与纯空白，但只能用在 CharSequence 上。
2. 嵌套对象漏标 `@Valid` 就不会级联校验；集合元素要双写——字段上 `@Valid` 加泛型上注解（如 `List<@NotBlank String>`），只写一个集合元素不校验。
3. 不一样：`@RequestBody` 失败抛 `MethodArgumentNotValidException`（表单绑定是 `BindException`），散参数/方法校验失败抛 `ConstraintViolationException`，后者还要求类上加 `@Validated`。两个都要在全局处理里接，只接一个另一条路径会漏成 500。

## 深化：自定义约束、null 语义与校验成本账（2026-12-17）

### 基础知识补充：一个约束注解由三件套组成

原文讲了用现成注解。自己写约束（比如校验手机号、证件号）时是三件套：注解本身（带 `message`、`groups`、`payload` 三个必填属性，用 `@Constraint(validatedBy = ...)` 指向校验器）、`ConstraintValidator` 实现类（`initialize` 读注解参数，`isValid` 写判断）、以及默认错误消息。跨字段规则（开始时间不能晚于结束时间）把注解标在类上，校验器拿到整个对象，再用 `ConstraintValidatorContext` 把错误挂到具体字段上，前端才能定位。

最重要的一条语义：**除 `@NotNull`/`@NotEmpty`/`@NotBlank` 外，几乎所有约束都把 null 判为合法**。`@Size`、`@Email`、`@Pattern`、`@Positive` 遇到 null 直接放行。这是有意设计：一个注解只管一件事，「可空但填了就必须合法」只标格式注解，「必填且合法」叠加 `@NotNull`。自定义校验器也要守这个约定，`isValid` 里先 `if (value == null) return true;`，否则可选字段会被误杀。

### 深化知识：校验成本与错误响应定量账

校验不是免费的，账要算在集合字段上：一个 DTO 里有 1000 个元素的列表、每元素 3 个约束，就是 3000 次约束判断；每元素 5 个约束就是 5000 次。单次判断本身便宜，但两处会放大：

- **错误响应体积**：默认收集全部错误，3000 条错误消息按每条约 120 字节估算，响应体约 351.6 KB，还没算 JSON 结构开销。批量导入接口不设上限，非法输入能把响应撑到 MB 级。原文第 6 节的快速失败（fail-fast）在这里的价值不只是省 CPU，更是给响应体积封顶；或在全局处理里只回前 N 条 + 总数。
- **正则约束**：`@Pattern` 的正则在每个元素上重复执行，写出回溯爆炸的表达式（嵌套量词），1000 个元素就是 1000 次爆炸机会。校验层是离用户输入最近的地方，正则要按「不可信输入」标准写。

边界与易错点：

- 校验器实例会被复用且可能并发调用，`ConstraintValidator` 里不要存可变状态（把当前值存成员变量是经典线程安全 bug），参数只在 `initialize` 里读、之后只读。
- 分组顺序用 `@GroupSequence`：先查必填组、通过了再查格式组，避免 null 字段上格式约束的无意义报错刷屏。
- 校验只保证「形状对」，不保证「业务对」：金额为正、日期合法之后，余额够不够、状态能不能流转仍是业务层的事，别把业务规则全塞进注解。

### 延伸知识：校验分层，别只靠一层

| 层 | 负责什么 | 例子 |
|---|---|---|
| 前端校验 | 体验，提前提示 | 表单必填、格式提示；可被绕过，不可信 |
| Bean Validation | 入参形状 | 必填、长度、格式、范围 |
| 业务校验 | 规则与状态 | 余额、权限、状态机流转 |
| 数据库约束 | 最后防线 | NOT NULL、唯一键、CHECK |

四层各管一段：前端挡手滑，注解挡形状，业务挡规则，数据库挡并发与绕过。只靠注解层，绕过接口直写库或并发竞态就能穿过去；只靠数据库层，错误信息没法友好返回。OpenAPI 文档里的字段约束（minLength、pattern）可以由同一套注解生成，避免文档和校验两处维护、互相漂移。

### 复算代码

```python
# 复算：本节定量数字（标准库 only；每条错误 120B 为明示假设）
for items, constraints in [(100, 3), (1000, 3), (1000, 5)]:
    print(items, '元素 x', constraints, '约束 =', items * constraints, '次判断')
print('3000 条错误响应约 KB =', round(3000 * 120 / 1024, 1))  # 351.6
```

【小技巧】自定义约束先写 null 放行、再写业务判断，并配一个「字段为 null 应通过」的用例；可选字段被误杀，十有八九是漏了这一行。

【面试与自测】字段标了 `@Email` 却能传 null 进来，是校验没生效吗？自定义约束为什么也要对 null 放行？
参考答案：不是没生效。Bean Validation 约定除 `@NotNull`/`@NotEmpty`/`@NotBlank` 外，约束对 null 一律判合法，一个注解只管一件事；必填要叠加 `@NotNull`。自定义校验器同理，null 放行让「是否必填」由 `@NotNull` 单独决定，组合才灵活。

来源与核验（2026-12-17）：null 语义与自定义约束三件套为 Bean Validation 规范约定（Hibernate Validator 官方文档「Creating custom constraints」），成本账为乘法估算，复算代码已本地跑通；每条错误 120 字节为量级假设。

## 关联知识

- [Spring Boot](开发语言/Java/Spring/Spring-Boot.md)

## 深化补充一（2026-12-22）

### 基础知识补充

本节从分组校验切入：同一 DTO 在创建时要求 id 为空、更新时要求 id 非空，靠分组接口区分。逐步走：定义 Create 与 Update 两个标记接口，字段注解写明所属分组，控制器方法参数用 Validated 指定分组，未指定分组的约束只在默认组校验时触发。级联校验靠在嵌套对象字段上加 Valid 注解，漏加则嵌套对象内部约束全部不查，这是最常见的假校验。

```mermaid
flowchart TD
    A[请求进入] --> B{指定校验分组}
    B -->|创建组| C[查创建约束]
    B -->|更新组| D[查更新约束]
    C --> E[级联查嵌套对象]
    D --> E
```

### 深化知识

**定量账：** 表单 20 个字段，默认全量校验会收集全部违规再返回，前端可一次标红 20 处；开启快速失败模式后第一个违规即抛错，用户改一处提交一次，最坏要提交 20 次才改完。体验与服务端开销的取舍：面向用户的表单用全量，内部服务间调用可用快速失败省序列化。校验本身走反射加缓存元数据，单字段开销在微秒级，真正的成本在错误响应组装。

**反例边界：** 在基本类型字段上写 NotNull 永远不触发，因为基本类型不可能为 null；字符串判空要用 NotBlank，只用 NotNull 会放过空串与纯空格。

复算代码（标准库 only）：

```python
fields=['id','name','phone','amount']
rules={'create':['name','phone','amount'],'update':['id','name','phone','amount']}
for g,fs in rules.items():
    print(g,'校验字段数',len(fs))
print('20字段快速失败最坏提交次数',20)
```

### 延伸知识

- 校验失败的统一响应格式与[Spring-MVC基础](开发语言/Java/Spring/Spring-MVC基础.md)的异常处理衔接。DTO 字段约束与数据库约束的关系见[数据库设计与范式](数据库/数据库设计与范式.md)，两层都要有但职责不同。

### 小技巧与冷知识

- 自定义约束注解要配校验器类，并在注解上用 Constraint 元注解绑定。
- 分组接口可继承，子组校验会连带父组约束，适合增量场景。

### 面试与自测（新增1问）

1. 嵌套对象字段上的约束不生效，最先查什么？

参考答案：先查嵌套字段是否加了 Valid 级联注解，再查约束所属分组与当前校验分组是否一致，最后查约束是否误用在基本类型上。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从分组校验切入。类比入职与转正两套表单：新建用户必须填密码，更新资料可不改密码。用分组把同一字段在不同场景的规则分开，避免为更新接口复制一个几乎一样的 DTO，也避免更新时误报密码必填。

```mermaid
flowchart TD
    N0[请求进入接口] --> N1[按场景选分组]
    N1[按场景选分组] --> N2[执行字段规则]
    N2[执行字段规则] --> N3[收集全部错误]
    N3[收集全部错误] --> N4[统一返回提示]
```

### 深化知识

**边界：** 分组不写时默认组规则在指定分组校验时不会自动执行，漏加默认组是常见坑。**定量账：** 一个字段挂3条规则，3个字段最多一次返回9条错误，前端应按字段聚合展示而非只弹第一条。**易错点：** 嵌套对象要加级联校验标记，否则内层规则形同虚设。

复算代码（标准库 only）：

```python
rules={'create':['name必填','password必填','age范围'],'update':['name必填','age范围']}
for scene,rs in rules.items(): print(scene,len(rs),rs)
print('最多错误数示例',3*3)
```

### 延伸知识

- 与[Spring-Boot](开发语言/Java/Spring/Spring-Boot.md)衔接：校验失败异常由全局异常处理统一转成响应体。
- 与[Java](开发语言/Java/Java.md)衔接：注解是声明式元数据，运行时由校验框架反射读取。

### 小技巧与冷知识

- 校验注解写在 DTO 上，不要污染数据库实体。
- 错误信息写清字段与期望，方便前端定位。

### 面试与自测（新增1问）

1. 指定分组校验时默认组规则会自动执行吗？

参考答案：不会。需要把默认组一并列入分组序列，否则只跑指定组的规则。

## 深化补充三（2026-12-22）
### 基础知识补充
本节从级联校验切入：订单里嵌着明细列表，只校验订单本身，明细里的非法数量会漏过去。逐步走：第一步在明细字段上加级联注解，校验器会递归进入每个明细对象；第二步明细列表有 100 条、每条 3 个约束，完整校验共执行 300 次约束检查；第三步若开启快速失败模式，第一个错误出现就停，平均检查次数大幅下降，但调用方一次只能看到一个错误。像安检逐件开箱，全查慢但一次报全，抽到违禁品就停则快但要反复排队。
```mermaid
flowchart TD
    A[字段加级联注解] --> B
    B[递归校验嵌套对象] --> C
    C[统计约束检查次数] --> D
    D[按需选快速失败]
```
### 深化知识
定量账：嵌套层级与集合大小相乘决定检查量，100 条明细乘 3 约束是 300 次，每次多为简单比较，毫秒级可完成，真正的成本在自定义约束里查数据库那种。边界条件：集合元素本身也要校验时，注解要写在泛型参数上，写在字段上只校验集合非空。易错点：漏加级联注解是最常见的漏检，嵌套对象默认不会被自动校验。循环引用对象图级联可能无限递归，设计 DTO 时应避免双向引用。
```python
items, rules = 100, 3
print(items * rules)
```
复算输出 300，与手算一致。
### 延伸知识
- [接口设计与文档](工程实践/接口设计与文档.md)：入参校验是接口契约的一部分。
- [Spring-Boot](开发语言/Java/Spring/Spring-Boot.md)：校验器由自动配置装配进容器。
### 小技巧与冷知识
- 快速失败适合内部接口，全量报错适合表单一次回显所有问题。
- 校验分组加级联时，分组要沿级联继续传递才生效。
### 面试与自测
问题：嵌套对象为什么默认不被校验，如何开启？
**参考答案**：校验器默认只检查当前对象的字段约束，在嵌套字段或集合元素上加级联注解后才会递归校验其内部约束。
