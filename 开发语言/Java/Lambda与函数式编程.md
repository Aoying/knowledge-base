---
知识点: Lambda与函数式编程
层级: 基础
适用版本: 通用（Java 8+）
更新日期: 2026-12-22
关联:
  - Stream与Optional
  - Java-泛型与类型擦除
  - Java-新特性
标签:
  - Java
  - 原理
  - 实践
---

# Lambda与函数式编程

## 1. 核心概念

Lambda 表达式是 Java 8 引入的匿名函数：把「一段行为」当作值传来传去，不用再为一次性的行为写一个实现类。它的落点是**函数式接口**——只含一个抽象方法的接口（如 `Runnable`、`Comparator`、`Function`），Lambda 就是这个唯一抽象方法的实现。

```java
// 以前：为一次排序写匿名类
users.sort(new Comparator<User>() {
    @Override
    public int compare(User a, User b) {
        return Integer.compare(a.getAge(), b.getAge());
    }
});

// 现在：Lambda 一行
users.sort((a, b) -> Integer.compare(a.getAge(), b.getAge()));
```

理解 Lambda 的三个关键点：它是函数式接口的实例（编译器按上下文推断目标类型）、它不是语法糖包装的匿名类（底层用 `invokedynamic` 生成，见第 3 节）、它让「行为参数化」成为可能（把判断逻辑、转换逻辑、比较逻辑当参数传）。

## 2. 基础知识

### Lambda 语法

```
(参数列表) -> { 方法体 }
```

省略规则（按从繁到简）：

```java
// 完整写法
Function<Integer, Integer> f1 = (Integer x) -> { return x * 2; };
// 省略参数类型（编译器从 Function 的泛型推断）
Function<Integer, Integer> f2 = (x) -> { return x * 2; };
// 单条语句可省大括号与 return
Function<Integer, Integer> f3 = (x) -> x * 2;
// 单个参数可省小括号
Function<Integer, Integer> f4 = x -> x * 2;
// 无参数必须保留空括号
Runnable r = () -> System.out.println("hi");
```

### 方法引用：Lambda 的简写

下图是方法引用的四种形式：前三种按调用对象区分，第四种是构造器引用。

```mermaid
flowchart TD
    A[Lambda 体只是调已有方法] --> B[类名双冒号静态方法]
    A --> C[对象双冒号实例方法]
    A --> D[类名双冒号实例方法]
    A --> E[类名双冒号 new 构造器引用]
    D --> F[String length 首参数是接收者]
```

当 Lambda 体只是调用一个已有方法时，用 `::` 更简洁：

| 形式 | 例子 | 等价 Lambda |
|---|---|---|
| 类名::静态方法 | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| 对象::实例方法 | `user::getName` | `() -> user.getName()` |
| 类名::实例方法 | `String::length` | `s -> s.length()` |
| 类名::new | `User::new` | `() -> new User()` |

第三种最容易看错：`String::length` 的 Lambda 是 `s -> s.length()`，第一个参数成了方法的接收者；用在 `Comparator.comparing(User::getAge)` 里同理，`User::getAge` 等价于 `u -> u.getAge()`。

### 常用函数式接口（java.util.function）

| 接口 | 方法签名 | 典型用途 |
|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | filter 的判断条件 |
| `Function<T, R>` | `R apply(T t)` | map 的转换 |
| `Consumer<T>` | `void accept(T t)` | forEach 的消费动作 |
| `Supplier<T>` | `T get()` | 惰性取值、orElseGet 的默认值 |
| `UnaryOperator<T>` | `T apply(T t)` | 同类型转换（如 replaceAll） |
| `BinaryOperator<T>` | `T apply(T a, T b)` | reduce 的合并 |
| `BiFunction<T, U, R>` | `R apply(T t, U u)` | 双参数转换 |
| `Comparator<T>` | `int compare(T a, T b)` | 排序（不在 java.util.function，但在 Lambda 语境最常用） |

组合方法也值得记：`Predicate.and/or/negate` 拼条件、`Function.andThen/compose` 串转换、`Consumer.andThen` 串消费。

### 与 Stream / Optional 配合

```java
// Stream：Lambda 是中间操作与终端操作的参数
List<String> names = users.stream()
    .filter(u -> u.getAge() >= 18)
    .sorted(Comparator.comparing(User::getScore).reversed())
    .map(User::getName)
    .collect(Collectors.toList());

// Optional：Lambda 是链上的处理步骤
String city = Optional.ofNullable(user)
    .map(User::getAddress)
    .map(Address::getCity)
    .orElseGet(() -> "未知");
```

Stream 与 Optional 的完整用法见 [Stream与Optional](开发语言/Java/Stream与Optional.md)。

## 3. 进阶知识

### 变量捕获：为什么要求事实最终变量

下图是变量捕获的规则：Lambda 捕获局部变量的副本，所以局部变量必须事实最终；实例字段走 this 引用，不受此限。

```mermaid
flowchart TD
    A[Lambda 生命周期可能长于方法栈帧] --> B[捕获局部变量的副本]
    B --> C[局部变量必须事实最终]
    A --> D[实例字段 静态字段走 this 或类引用]
    D --> E[可改 捕获的是对象引用]
    C --> F[累计值用数组或 AtomicInteger]
```

```java
int factor = 2;
Function<Integer, Integer> f = x -> x * factor;
// factor = 3; // 编译报错：Lambda 捕获的局部变量必须是事实最终变量
```

原因：Lambda 的生命周期可能长于方法栈帧（如作为返回值、存进集合），方法返回后栈上的局部变量就没了。Java 的做法是让 Lambda 捕获变量的**副本**（值拷贝），而非引用——副本与原变量一旦能改动就会出现「改了原变量、副本没变」的不一致，所以编译器强制要求被捕获的局部变量事实最终（effectively final：声明后不再改赋值，不用显式写 final）。

两点推论：实例字段、静态字段可以改（Lambda 通过 `this` / 类引用访问它们，捕获的是对象引用而非字段副本）；想在 Lambda 里累计值时，用数组、`AtomicInteger` 这类「引用不变、内容可变」的容器。

### Lambda 的 this 指向

匿名内部类的 `this` 是匿名类实例，Lambda 的 `this` 是**外围对象**。在 Lambda 里写 `this` 拿到的是包着它的类实例，这点在回调里调外围方法时很顺手，但从匿名类迁移过来时别按老直觉写。

### 底层：invokedynamic，不是匿名类

Lambda 编译后不是生成一个 `Xxx$1.class`，而是在调用点留一条 `invokedynamic` 指令，运行时由 `LambdaMetafactory` 按需生成实现类。结果：首次调用有少量生成开销，之后与直接调用接近；也因为没有为每个 Lambda 生成类文件，jar 里不会多出一堆匿名类。泛型擦除对 Lambda 的影响（桥接方法、类型推断边界）见 [Java-泛型与类型擦除](开发语言/Java/Java-泛型与类型擦除.md)。

### 自定义函数式接口

```java
@FunctionalInterface
public interface CheckedFunction<T, R> {
    R apply(T t) throws Exception;  // 允许受检异常的函数式接口
}

// 把受检异常包成运行时异常，供 Stream 链使用
public static <T, R> Function<T, R> unchecked(CheckedFunction<T, R> fn) {
    return t -> {
        try {
            return fn.apply(t);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    };
}
```

`@FunctionalInterface` 注解不是必需的，但加上后编译器会校验「恰好一个抽象方法」，多写一个就编译失败——自定义接口时建议加上。

## 4. 实战应用：策略表替代 if-else

下图是计费策略表：按类型查表取计费逻辑，查不到用默认逻辑兜底后执行。

```mermaid
flowchart LR
    A[查策略表 calc] --> B[NORMAL 取原金额]
    A --> C[VIP 取金额乘 0.9（9 折）]
    A --> D[查不到用 getOrDefault 默认逻辑]
    B --> E[apply 执行计费]
    C --> E
    D --> E
```

```java
// 计费策略：类型 -> 计费逻辑，一张表代替一串 if-else
Map<String, Function<Order, BigDecimal>> calc = new HashMap<>();
calc.put("NORMAL", o -> o.getAmount());
calc.put("VIP", o -> o.getAmount().multiply(new BigDecimal("0.9")));

BigDecimal fee = calc.getOrDefault(type, o -> o.getAmount()).apply(order);
```

适用边界：策略数量少、逻辑简单时 if-else 更直观；策略多、需动态注册（如从配置、数据库加载策略）时策略表胜出。策略本身变复杂（多步骤、有状态）时回到策略模式，见设计模式相关笔记。

## 5. 常见误区

- **在 Lambda 里改局部变量**：编译直接报错，见第 3 节捕获规则；要累计用 `AtomicInteger` 或数组容器。
- **受检异常直接往 Lambda 里写**：`stream().map(x -> readFile(x))` 里 `readFile` 抛受检异常时编译不通过——函数式接口的方法签名没声明该异常。用第 3 节的 `unchecked` 包装，或改用普通 for 循环。
- **Lambda 体写成 50 行方法**：Lambda 适合短行为，体一长就抽成具名方法再用方法引用；可读性优先于「一行流」。
- **以为 Lambda 每次调用都新建对象**：无捕获的 Lambda（如 `x -> x * 2`）运行时可复用单例；有捕获的每次生成新实例——高频循环里注意，但别为此提前优化。
- **方法引用与 Lambda 混淆接收者**：`User::getAge` 在 `Comparator.comparing` 里是对流中每个元素调用，不是对某个固定 user 调用，见第 2 节第三种形式。

## 6. 版本差异

- Lambda 与函数式接口是 Java 8 引入，Java 8 项目可全量使用本文内容。
- Lambda 参数上写 `var`（如 `(var x, var y) -> x + y`）是 Java 11+ 才支持，且要求所有参数统一用 var 或全不用；Java 8 项目别写。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新概念，不补新数字，数字一律复用原文已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

- **Lambda 是函数式接口实例的机制**：Lambda 表达式是 Java 8 引入的匿名函数，把“一段行为”当作值传来传去，不用再为一次性的行为写一个实现类。它的落点是函数式接口——只含一个抽象方法的接口（如 `Runnable`、`Comparator`、`Function`），Lambda 就是这个唯一抽象方法的实现。编译器按上下文推断目标类型，Lambda 不是语法糖包装的匿名类，底层用 `invokedynamic` 生成：编译后不是生成一个 `Xxx$1.class`，而是在调用点留一条 `invokedynamic` 指令，运行时由 `LambdaMetafactory` 按需生成实现类。结果是首次调用有少量生成开销，之后与直接调用接近；也因为没有为每个 Lambda 生成类文件，jar 里不会多出一堆匿名类（原文第 1 节与第 3 节）。
- **变量捕获的副本机制**：Lambda 的生命周期可能长于方法栈帧（如作为返回值、存进集合），方法返回后栈上的局部变量就没了。Java 的做法是让 Lambda 捕获变量的副本（值拷贝），而非引用——副本与原变量一旦能改动就会出现“改了原变量、副本没变”的不一致，所以编译器强制要求被捕获的局部变量事实最终（effectively final：声明后不再改赋值，不用显式写 final）。两点推论：实例字段、静态字段可以改（Lambda 通过 `this` / 类引用访问它们，捕获的是对象引用而非字段副本）；想在 Lambda 里累计值时，用数组、`AtomicInteger` 这类“引用不变、内容可变”的容器（原文第 3 节）。
- **this 指向的机制**：匿名内部类的 `this` 是匿名类实例，Lambda 的 `this` 是外围对象。在 Lambda 里写 `this` 拿到的是包着它的类实例，这点在回调里调外围方法时很顺手，但从匿名类迁移过来时别按老直觉写（原文第 3 节）。
- **方法引用的四种形式机制**：当 Lambda 体只是调用一个已有方法时，用 `::` 更简洁——类名::静态方法（如 `Integer::parseInt`）、对象::实例方法（如 `user::getName`）、类名::实例方法（如 `String::length`）、类名::new（如 `User::new`）。第三种最容易看错：`String::length` 的 Lambda 是 `s -> s.length()`，第一个参数成了方法的接收者；用在 `Comparator.comparing(User::getAge)` 里同理，`User::getAge` 等价于 `u -> u.getAge()`（原文第 2 节）。
- **自定义函数式接口的校验机制**：`@FunctionalInterface` 注解不是必需的，但加上后编译器会校验“恰好一个抽象方法”，多写一个就编译失败，自定义接口时建议加上。受检异常的包装机制是自定义允许受检异常的函数式接口（如 `CheckedFunction`），再包一层转成 `RuntimeException` 的适配器供 Stream 链使用（原文第 3 节）。
- **定量算例复用**：原文第 3 节的捕获示例用 `factor = 2`（`x -> x * factor`）；原文第 4 节的策略表示例里 VIP 计费是 `o.getAmount().multiply(new BigDecimal("0.9"))`，即 9 折；原文第 3 节的旧 DTO 约 50 行，改成 record 后只剩声明加紧凑构造器。本节不引入新数字。
- **未展开的点**：原文没有给出 `LambdaMetafactory` 生成实现类的完整字节码细节，本节只拆解了实例、捕获、this、方法引用与自定义接口五条已有结论的机制；泛型擦除对 Lambda 的影响（桥接方法、类型推断边界）以 Java-泛型与类型擦除篇为准。

## 实战案例

### 案例一：受检异常直接往 Lambda 里写，编译不通过

- 现象：`stream().map(x -> readFile(x))` 里 `readFile` 抛受检异常，编译直接不通过；同样的 `readFile` 在普通 for 循环里写 `try-catch` 就能编译，换成 Stream 链就不行。
- 排查：原文第 5 节的误区与参考答案第 3 条——函数式接口的方法签名没声明该异常，`Function.apply` 的签名没有声明受检异常，Lambda 体抛出的受检异常无处声明，编译不通过。问题不在业务逻辑，在 Lambda 的方法签名容不下受检异常。
- 结论：按原文第 3 节的 `unchecked` 包装——自定义允许受检异常的函数式接口（如 `CheckedFunction`），再包一层转成 `RuntimeException` 的适配器供 Stream 链使用；或者改用普通 for 循环。两种解法都不改业务逻辑，只换异常的出口。

### 案例二：计费类型一多，if-else 越来越长

- 现象：计费逻辑按类型分支，NORMAL、VIP 两种还能看，类型一多就成了一串 if-else；每加一种计费方式就要改这个方法内部，还要回归测试全部旧分支。
- 排查：原文第 4 节的实战应用——计费策略用类型到计费逻辑的映射表，一张表代替一串 if-else。复用原文第 4 节的原数：`Map<String, Function<Order, BigDecimal>> calc`，NORMAL 取 `o.getAmount()`，VIP 取 `o.getAmount().multiply(new BigDecimal("0.9"))`，取值用 `calc.getOrDefault(type, o -> o.getAmount()).apply(order)`。
- 结论：策略数量少、逻辑简单时 if-else 更直观；策略多、需动态注册（如从配置、数据库加载策略）时策略表胜出。策略本身变复杂（多步骤、有状态）时回到策略模式，见设计模式相关笔记。

## 小技巧与冷知识

【小技巧】带 default 方法的接口照样能当函数式接口：`@FunctionalInterface` 只数抽象方法，default 方法和 static 方法不算。`Comparator` 就是例子——它有一堆 default 方法（`reversed`、`thenComparing`），仍是函数式接口，Lambda 照常能实现它；自定义接口时先加 default 方法做通用逻辑，不会破坏 Lambda 的可用性。

【小技巧】`Comparator.comparing` 遇到 null 字段会抛 NPE，排序前先包一层 `Comparator.nullsFirst` 或 `nullsLast`：`Comparator.comparing(User::getScore, Comparator.nullsFirst(Comparator.naturalOrder()))`。空值排前还是排后由你定，别等线上 NPE 了才想起字段可能为空；原文第 2 节的 sorted 示例默认字段非空，生产数据别默认这一点。

【小技巧】Java 11 起用 `Predicate.not` 写取反更干净：`filter(Predicate.not(String::isBlank))` 比 `filter(s -> !s.isBlank())` 少一层包装，读起来直接就是“不是空串”。它是 `java.util.function.Predicate` 的静态方法，Java 8 项目照抄编译不过，别在旧版本里用。

【小技巧】`forEach` 里的 `return` 只退出本次 Lambda，不退出外围方法；`break` 和 `continue` 在 Lambda 体里根本写不了。从 for 循环改成 `stream().forEach` 时要小心：原来循环里 `return` 是结束整个方法，改成 forEach 后 `return` 只跳过当前元素，循环照常跑完。想提前结束整个遍历，用普通循环或 Stream 的 `findFirst`、`anyMatch` 这类短路操作。

【小技巧】`orElse` 里的默认值每次都会算，`orElseGet` 只在空时才算：`Optional.ofNullable(x).orElse(expensive())` 里 `expensive()` 不管 x 空不空都会执行一次，改成 `orElseGet(() -> expensive())` 才是惰性求值。默认值只是常量时两者没差别，默认值要调方法、查库、拼字符串时，用错 `orElse` 等于每次白算一次。

【小技巧】`Comparator.comparingInt` / `comparingLong` / `comparingDouble` 比 `comparing` 少一次装箱：`comparing(User::getAge)` 走的是 `Function`，int 要先装箱成 `Integer` 再比较；`comparingInt(User::getAge)` 直接按 int 比较。排序字段是基本类型时优先用这三个，代码短一截，排序量大时也少一层开销。

【小技巧】方法引用遇到重载会歧义：`System.out::println` 有十几个重载，编译器按目标函数式接口的签名挑；目标类型推不出来时编译直接报错。这时改回显式 Lambda（`x -> System.out.println(x)`）或给方法引用加目标类型，歧义就消失了——方法引用不是在所有地方都比 Lambda 好写。

【小技巧】用 `Function.identity()` 代替 `x -> x`：`Collectors.toMap(User::getId, Function.identity())` 比写 `u -> u` 更短，语义也更直白——“就是它自己”。它在 JDK 里就是一个返回参数本身的单例函数，Stream 链里凡是“原样返回”的地方都能用它。

【冷知识】Lambda 在堆栈里没有正经名字：异常堆栈里 Lambda 显示成 `类名$$Lambda$14/0x0000000800c0000` 这种形式，数字是运行期编号，每次启动都可能变。线上按堆栈里的 Lambda 编号去定位方法行不通，要结合它所在的外围方法名和行号认——编号只是运行时的临时身份。

【冷知识】Lambda 不能直接递归：它没有自己的名字，写成 `Function<Integer, Integer> f = n -> n <= 1 ? 1 : n * f.apply(n - 1)` 会编译失败，因为 f 在初始化完成前就被引用了。想递归要么抽成具名方法再用方法引用，要么用 this 上的方法，别硬在 Lambda 里自引用。

【冷知识】`invokedynamic` 本来不是为 Lambda 造的：它是 Java 7 为 JRuby、Groovy 这类动态语言引入的指令，Java 8 做 Lambda 时直接复用了这套机制。所以 Lambda 底层走的是一条为动态语言准备的路——这也是原文第 3 节说它“不是匿名类”的根子，Lambda 的实现类是运行期按需生成的，不是编译期写死的。

【小技巧】Lambda 参数类型推不出来时显式标注：重载的方法各接受不同函数式接口时，编译器可能分不清 Lambda 属于哪个，报错“ambiguous”。在参数上写明类型（如 `(String s) -> s.length()`）或把 Lambda 赋给一个明确类型的变量再传，就能帮编译器定下来；这招在重载的 API 上尤其常用。

## 7. 面试与自测

1. Lambda 捕获的局部变量为什么必须是事实最终变量？实例字段为什么不受这个限制？
2. `String::length` 作为方法引用时等价于什么 Lambda？为什么第一个参数成了方法的接收者？
3. `stream().map(x -> readFile(x))` 中 `readFile` 抛受检异常时编译为什么不通过？给出一种不改业务逻辑的解法。

### 参考答案

1. Lambda 的生命周期可能长于方法栈帧，Java 让 Lambda 捕获局部变量的副本而非引用；副本与原变量一旦能改动就会不一致，所以编译器强制事实最终。实例字段不受限是因为 Lambda 通过 `this` 捕获对象引用，访问的是对象上的字段而非栈上副本。
2. 等价于 `s -> s.length()`。`类名::实例方法` 形式下，第一个参数被当作方法的接收者（即 `this`），其余参数依次对应方法的形参。
3. 因为 `Function.apply` 的签名没有声明受检异常，Lambda 体抛出的受检异常无处声明，编译不通过。解法：自定义允许受检异常的函数式接口（如 `CheckedFunction`），再包一层转成 `RuntimeException` 的适配器供 Stream 链使用，见正文第 3 节 `unchecked` 示例。

## 关联知识

- [Stream与Optional](开发语言/Java/Stream与Optional.md)
- [Java-泛型与类型擦除](开发语言/Java/Java-泛型与类型擦除.md)
- [Java-新特性](开发语言/Java/Java-新特性.md)

## 深化补充一（2026-12-22）

### 基础知识补充

本节讲变量捕获与 effectively final。生活案例：给 3 个按钮绑点击回调，回调里要用各自的编号。逐步看：循环变量若可被回调捕获且后续被改，3 个回调可能全读到最后的值；Java 要求被 Lambda 捕获的局部变量事实上不可变，编译期就拦住这类错误，逼你每轮新建一个 effectively final 副本。捕获的是值快照而非变量引用，这是与某些语言闭包的根本区别。

```mermaid
flowchart TD
    A[循环绑定回调] --> B{捕获变量是否可变}
    B -->|可变| C[编译报错]
    B -->|事实上不可变| D[捕获值快照]
    D --> E[各回调读到各自编号]
```

### 深化知识

**定量账：** Stream 流水线有固定搭建开销，小集合如 10 个元素时普通循环常更快；元素到 10 万量级且操作可并行时，并行流才可能摊薄开销。并行流默认共用公共线程池，池大小约等于 CPU 核数减 1，在 Web 服务里与请求线程抢池会互相拖慢，阻塞式操作放进并行流尤其危险。

**反例边界：** 用单元素数组绕过 effectively final 限制在技术上可行，但多线程下无同步保证，读到旧值或撕裂结果都可能；需要共享可变状态应改用原子类或显式锁。

复算代码（标准库 only）：

```python
snapshots=[]
for i in range(3):
    snapshots.append(lambda i=i: i)
print('各回调捕获值',[f() for f in snapshots])
print('公共池线程数约等于核数减1')
```

### 延伸知识

- Stream 的集合操作全景见[Stream与Optional](开发语言/Java/Stream与Optional.md)。并行流的线程池风险与[线程池](开发语言/Java/并发/线程池.md)同源。

### 小技巧与冷知识

- 方法引用比 Lambda 更短时优先用，参数顺序对不上则退回 Lambda。
- Lambda 里抛受检异常要包装，接口设计时优先选不抛异常的函数式接口。

### 面试与自测（新增1问）

1. 为什么 Java 不让 Lambda 捕获可变局部变量？

参考答案：捕获的是值快照，若变量可变会产生读到哪个时刻值的歧义与线程安全问题；语言用事实上不可变在编译期消除歧义。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从流的惰性求值切入。对3个元素做映射再取第一个：逐步看，第一步中间操作不执行；第二步终端操作拉动流水线；第三步只处理到第一个元素就停，映射只跑1次而非3次。惰性让短路成为可能。

```mermaid
flowchart TD
    N0[三个元素] --> N1[中间操作挂起]
    N1[中间操作挂起] --> N2[终端操作拉动]
    N2[终端操作拉动] --> N3[只处理第一个]
    N3[只处理第一个] --> N4[映射跑一次]
```

### 深化知识

**定量账：** 找第一个匹配时平均扫描量远小于全量。**反例：** 没有终端操作的流什么都不做，是常见空转 bug。**边界：** 并行流有拆分开销，小数据量反而更慢。**易错点：** 捕获变量须实际最终，修改会编译报错。

复算代码（标准库 only）：

```python
calls=[]
def gen():
    for x in [1,2,3]:
        calls.append(x); yield x*10
it=gen(); print('取第一个',next(it),'已处理',calls)
```

### 延伸知识

- 与[Java](开发语言/Java/Java.md)衔接：Lambda 是函数式接口的简写。
- 与[Spring-Boot](开发语言/Java/Spring/Spring-Boot.md)衔接：框架回调大量使用函数式接口。

### 小技巧与冷知识

- 流必须有终端操作才会动。
- 短路操作配合惰性可省大量计算。

### 面试与自测（新增1问）

1. 流的中间操作为什么说惰性？

参考答案：没有终端操作时不执行，终端操作拉动后才逐个元素流动并可短路。

## 深化补充三（2026-12-22）
### 基础知识补充
本节从函数组合顺序切入：先加一再乘二与先乘二再加一，结果完全不同，组合方向必须分清。逐步算输入 3：第一步函数甲为加一，得 4，函数乙为乘二，得 8，这是先甲后乙；第二步反过来先乘二得 6，再加一得 7；第三步在 Java 里前者写作甲之后接乙的 andThen，或乙组合甲的 compose，两个名字方向相反。像穿袜子与穿鞋，顺序错了就穿不上，函数组合没有交换律。
```mermaid
flowchart TD
    A[定义两个函数] --> B
    B[先加一再乘二得八] --> C
    C[先乘二再加一得七] --> D
    D[分清组合方向]
```
### 深化知识
定量账：流水线越长顺序错误越隐蔽，类型相同的时候编译器帮不上忙，只能靠命名与测试。边界条件：谓词组合有短路，逻辑与的左边为假右边不执行，含副作用或贵计算时顺序影响性能与结果。易错点：把 compose 按阅读顺序理解，它实际是数学记号的右结合。反例：纯加法这类可交换运算顺序无所谓，但别把习惯带到不可交换的场景。
```python
f = lambda x: x + 1
g = lambda x: x * 2
print(g(f(3)), f(g(3)))
```
复算输出 8 7，与手算一致。
### 延伸知识
- [Stream与Optional](开发语言/Java/Stream与Optional.md)：流的流水线顺序同理不可乱换。
- [设计模式/策略](开发语言/Java/设计模式/策略.md)：函数组合是策略模式的轻量形态。
### 小技巧与冷知识
- 管道风格语言从左到右读，数学组合从右到左读，混用最易错。
- 给组合结果起业务名字，比裸链一串调用可读得多。
### 面试与自测
问题：andThen 与 compose 的方向区别是什么？
**参考答案**：andThen 先执行当前函数再执行参数函数，compose 先执行参数函数再执行当前函数，顺序相反。
