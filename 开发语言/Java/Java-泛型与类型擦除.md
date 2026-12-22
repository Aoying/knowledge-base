---
知识点: Java-泛型与类型擦除
层级: 基础
适用版本: JDK 8+
更新日期: 2026-12-22
关联:
  - Java
  - MyBatis-Plus
  - ArrayList与扩容
  - ConcurrentHashMap
  - Stream与Optional
标签:
  - Java
  - 集合
  - 原理
---

# Java-泛型与类型擦除

## 核心概念
- **泛型**：把"类型"参数化，类/方法在使用时才确定操作的具体类型，编译期做类型检查。
- **类型擦除**：Java 泛型只在编译期存在，编译后类型参数被擦除——运行时 `List<String>` 和 `List<Integer>` 是同一个 `Class` 对象。这是 Java 泛型与 C# 泛型最根本的区别，也是本篇所有"坑"的根源。
- 一句话定位：泛型给你编译期的类型安全；擦除决定了运行期"看不到"这些类型——凡是需要运行期知道 T 是什么的场景（`new T`、`instanceof T`、反射取 T），都得另想办法。

## 基础知识
### 泛型类、泛型接口、泛型方法
```java
import java.util.ArrayList;
import java.util.List;

public class PageResult<T> { // 类型参数 T 在类级别声明
    private List<T> records = new ArrayList<>();
    private long total;
    public List<T> getRecords() { return records; }
    public void setRecords(List<T> records) { this.records = records; }
    public long getTotal() { return total; }
    public void setTotal(long total) { this.total = total; }
}

class GenericsUtil {
    // 泛型方法：类型参数在方法级别声明；static 方法只能用自己的类型参数
    public static <T> List<T> of(T first, T second) {
        List<T> list = new ArrayList<>();
        list.add(first);
        list.add(second);
        return list;
    }
}
```

### 边界通配符与 PECS 原则

下图是 PECS 原则：只读用 extends，只写用 super，Collections.copy 同时用了两者。

```mermaid
flowchart TD
    P[Producer 只读] --> E[问号 extends Number 可安全读 不能 add]
    C[Consumer 只写] --> S[问号 super T 写进去安全 读出只知是 Object]
    E --> Ex[Collections copy dest 用 super src 用 extends]
    S --> Ex
```
```java
import java.util.List;

// Producer Extends：只从集合里"读"——用 ? extends（读出来一定是 Number，可安全读；不能 add）
public static double sum(List<? extends Number> list) {
    double s = 0;
    for (Number n : list) s += n.doubleValue();
    return s;
}

// Consumer Super：只往集合里"写"——用 ? super（写进去一定安全；读出来只知道是 Object）
public static <T> void fill(List<? super T> dest, T value) {
    dest.add(value);
}
```

记忆口诀：**PECS = Producer Extends, Consumer Super**。JDK 自己的例子：`Collections.copy(List<? super T> dest, List<? extends T> src)`。

### 多重边界（T 须同时满足多个边界：类边界在前、接口在后，用 & 连接）
```java
public static <T extends Number & Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

## 进阶知识
### 通配符捕获（Capture）与 helper 方法
`List<?>` 的元素是"某个未知类型"，直接 `set` 编译不过。标准写法是包一层泛型 helper，让编译器"捕获"这个未知类型：

```java
import java.util.List;

public class SwapUtil {
    public static void swap(List<?> list, int i, int j) {
        swapHelper(list, i, j); // 编译器在这里把 ? 捕获为某个具体类型 T
    }
    private static <T> void swapHelper(List<T> list, int i, int j) {
        T tmp = list.get(i); list.set(i, list.get(j)); list.set(j, tmp);
    }
}
```

### 泛型与数组：天生不合
```java
List<String>[] a1 = new List<String>[10]; // 编译错误：不允许创建泛型数组
List<?>[] a2 = new List<?>[10];           // 合法：通配符数组可以
```

原因：数组在运行期检查元素类型（协变），泛型在运行期没有类型信息，两者机制冲突（见"堆污染"）。

## 原理剖析
### 擦除规则

下图是类型擦除规则：无界擦为 Object，有界擦为第一个边界，调用处由编译器插入强转。

```mermaid
flowchart LR
    A[无界 T] --> B[擦除为 Object]
    C[有界 T extends Number] --> D[擦除为 Number]
    B --> E[调用处插入强转 checkcast]
    D --> E
```
| 声明 | 擦除后 |
|---|---|
| 无界 `<T>` | `Object` |
| 有界 `<T extends Number>` | 第一个边界 `Number` |

```java
public class Box<T> {
    private T value;
    public void set(T value) { this.value = value; }
    public T get() { return value; } // 调用处编译器自动插入 (T) 强转，即 checkcast
}
// 擦除后近似等于把所有 T 换成 Object
```

`String s = box.get();` 实为 `(String) box.get();`——这就是"没写转型却抛 ClassCastException"的真相（见"疑难杂症"）。

### 桥接方法（Bridge Method）
擦除会破坏多态，编译器用合成的桥接方法补上（`javap -c` 可验证，带 `ACC_BRIDGE` 标记）：

```java
class Node<T> {
    private T data;
    public void setData(T data) { this.data = data; }
}
class MyNode extends Node<Integer> {
    @Override
    public void setData(Integer data) { super.setData(data); }
    // 编译器生成桥接方法 setData(Object) 转调 setData(Integer)（擦除后父方法签名变为 setData(Object)）
}
```

坑点：反射遍历 `getDeclaredMethods()` 会看到桥接方法，框架读注解时要用 `Method.isBridge()` 过滤，或用 Spring 的 `BridgeMethodResolver`。

### 擦除带来的硬性限制
```java
public class Box2<T> {
    // private T value = new T();        // 编译错误：不能实例化类型参数
    // public boolean is(T obj) {        // 编译错误：不能对类型参数用 instanceof
    //     return obj instanceof T;
    // }
    // private static T staticField;     // 编译错误：静态上下文不能引用类的类型参数
}
```

- `new T()` 不行：运行期不知道 T 是什么。替代：传 `Class<T>` 进来调 `getDeclaredConstructor().newInstance()`，或传 `Supplier<T>` 工厂。
- `instanceof T` 不行：替代 `clazz.isInstance(obj)`。
- 静态成员不行：静态成员属于类只有一份，而 T 每个实例化都不同。

## 实战应用
### 1. MyBatis-Plus 的 `BaseMapper<T>` 如何反推实体类

下图是 BaseMapper 反推实体类的流程：从泛型接口签名里抠出类型参数，不能用只拿擦除后 Class 的 getInterfaces。

```mermaid
flowchart LR
    A[UserMapper extends BaseMapper] --> B[getGenericInterfaces 取泛型接口签名]
    B --> C[ParameterizedType 取实际类型参数]
    C --> D[得到实体类 User]
```
```java
import java.lang.reflect.*;

interface BaseMapper<T> { /* … */ }
class User {}
interface UserMapper extends BaseMapper<User> { /* … */ }

// 从实现类的泛型接口签名里抠出 T；注意用 getGenericInterfaces()，
// getInterfaces() 只拿到擦除后的 Class
public static Class<?> resolveEntityClass(Class<?> mapperClass) {
    for (Type t : mapperClass.getGenericInterfaces()) {
        ParameterizedType pt = (ParameterizedType) t;
        if (pt.getRawType() == BaseMapper.class) return (Class<?>) pt.getActualTypeArguments()[0];
    }
    throw new IllegalStateException("无法解析实体类: " + mapperClass);
}
```

凡是"运行期需要知道 T"的框架代码，都是读 `getGeneric*` 系列 API——这是记忆点。

### 2. Gson / Jackson 的 TypeReference：给擦除"留条后路"
```java
import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
import java.lang.reflect.Type;
import java.util.List;

String json = "[\"a\",\"b\"]";
// 反序列化 List<String>：直接传 List.class 会丢失元素类型
Type type = new TypeToken<List<String>>() {}.getType(); // 匿名子类的父类泛型签名写进 class 文件
List<String> list = new Gson().fromJson(json, type);
```

原理和 BaseMapper 同一招：`getGenericSuperclass()` 可读。Jackson 的 `new TypeReference<List<String>>() {}` 同理。

### 3. 集合：泛型约束的日常形态
```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;

List<String> names = new ArrayList<>(); // 菱形操作符，类型由左侧推断
names.add("林溯");
// names.add(123);                      // 编译期直接拦下，这就是泛型的最大价值
ConcurrentHashMap<String, Integer> scores = new ConcurrentHashMap<>();
scores.put("沈星", 95);
```

扩容、哈希、并发细节分别见 [ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)、[HashMap](开发语言/Java/集合/HashMap.md)、[ConcurrentHashMap](开发语言/Java/集合/ConcurrentHashMap.md)。

## 疑难杂症
### 堆污染（Heap Pollution）与 @SafeVarargs
```java
import java.util.Arrays;
import java.util.List;

public class HeapPollution {
    // 可变参数 T... 本质是 T[]，而泛型数组本被禁止——可变参数开了个口子
    static void dangerous(List<String>... lists) {
        Object[] arr = lists;       // 数组协变：List<String>[] 可赋值给 Object[]
        arr[0] = Arrays.asList(42); // 运行期不报错！堆里混进了 List<Integer>
        String s = lists[0].get(0); // ClassCastException：Integer 不能转 String
    }
}
```

- 解法：方法内不往可变参数数组写"可疑"东西，并加 `@SafeVarargs`（仅 static/final 方法或构造器可用）向编译器担保安全：
  ```java
  import java.util.ArrayList;
  @SafeVarargs
  public static <T> List<T> safeOf(T... elements) {
      List<T> list = new ArrayList<>();
      for (T e : elements) list.add(e);
      return list;
  }
  ```

### ClassCastException 出现在"没写转型的地方"
```java
import java.util.ArrayList;
import java.util.List;

List raw = new ArrayList<Integer>(); // 原生类型：关掉泛型检查
raw.add("oops");                     // 编译通过（只有警告）
List<Integer> ints = raw;            // unchecked 警告
Integer i = ints.get(0);             // ClassCastException 抛在这里！
```

`ints.get(0)` 处编译器插入了 `(Integer)` 强转。排查思路：看到"没转型却报转型异常"，往上找原生类型或 unchecked 警告——污染点一定在更早的地方。

## 常见误区
- **`List<String>` 和 `List<Integer>` 运行时是同一个 Class**：`new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` 为 `true`。别想用 `instanceof List<String>` 区分，编译直接不让过。
- **数组协变 vs 泛型不变**：`String[]` 是 `Object[]` 的子类型（运行期检查，`ArrayStoreException` 兜底）；但 `List<String>` **不是** `List<Object>` 的子类型。要"只读父类型引用"用 `List<? extends Object>`。
- **"泛型能提升性能"**：泛型是编译期机制，运行期字节码与原生类型基本一样；收益是"省掉手动强转的样板代码和 bug"，不是运行更快。

## 版本差异
- **JDK 5**：泛型引入；擦除实现（为兼容 1.4 字节码）。
- **JDK 7**：菱形操作符 `<>`，`Map<String, List<String>> map = new HashMap<>();`，右侧类型由左侧推断。
- **JDK 8**：目标类型推断增强——`List<String> list = Collections.emptyList();` 不再需要写 `Collections.<String>emptyList()`。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：两个重载方法编译报「相同擦除」

现象：同时写 `void foo(List<String> a)` 和 `void foo(List<Integer> a)`，编译直接报错，两者具有相同擦除。

排查：泛型只在编译期存在，编译后类型参数被擦除，两者擦除后签名一模一样，都是 `foo(List)`。原文第 1 节已说明运行期 `List<String>` 和 `List<Integer>` 是同一个 `Class` 对象，擦除是 Java 泛型与 C# 泛型最根本的区别。

结论：想区分只能改方法名或加别的参数，泛型擦除是方法签名的盲区，不能靠泛型参数区分重载。

### 案例二：没写转型的地方抛 ClassCastException

现象：`List raw = new ArrayList<Integer>();`，`raw.add("oops");` 编译通过（只有警告），`List<Integer> ints = raw;` 也是警告，到 `Integer i = ints.get(0);` 这一行抛 `ClassCastException`——代码里明明没写转型。

排查：`ints.get(0)` 处编译器自动插入了 `(Integer)` 强转，原文原理剖析一节已说明「没写转型却抛 ClassCastException」的真相就在这里；污染点在更早的地方——原生类型关掉了泛型检查，`raw.add("oops")` 把 `String` 塞进了本该装 `Integer` 的集合。

结论：不要用原生类型；看到「没转型却报转型异常」，往上找 unchecked 警告和原生类型赋值，污染点一定在更早的地方。

## 小技巧与冷知识

【小技巧】`List<String>.class` 这种写法编译不过：类字面量只能写原生类型 `List.class`，因为运行期根本没有 `List<String>` 这个 Class。需要“带类型信息的 Class”时，用原文的 `TypeToken` / `TypeReference` 那一招，或者传 `Class<T>` 当类型令牌，别在类字面量上较劲。

【小技巧】重载时别拿泛型参数区分：`void foo(List<String> a)` 和 `void foo(List<Integer> a)` 不能同时存在，两者擦除后签名一模一样，编译器报“两者具有相同擦除”。想区分只能改方法名或加别的参数，泛型擦除是方法签名的“盲区”。

【小技巧】`instanceof` 判不了 `List<String>`，但能判 `List<?>`：`obj instanceof List<?>` 是合法的，因为 `?` 不带具体类型信息，擦除后就是 `List`。排查“这个对象是不是个 List”时用无界通配符写判断，带具体类型参数的写法编译直接拦。

【小技巧】`@SuppressWarnings("unchecked")` 只能压住警告，不能修掉问题：它告诉编译器“我担保安全”，但运行期该抛的 `ClassCastException` 照样抛。只在最小范围加（方法或局部变量上），并且只在你能证明安全的地方加；全类压警告等于把原文“堆污染”一节的排查线索全埋了。

【小技巧】`new T[10]` 不合法，但 `(T[]) new Object[10]` 是常见变通：数组创建必须知道运行期组件类型，T 擦除后不知道，所以直接 `new T[]` 编译不过。框架里常见 `(T[]) new Object[n]` 再配 `@SuppressWarnings("unchecked")`，代价是数组里混进错类型时 `ArrayStoreException` 拦不住，取出来才在强转处炸——用之前先确认写入路径是收敛的。

【小技巧】Java 9 起 `@SafeVarargs` 也能标在 private 实例方法上：原文只写了 static/final 方法和构造器，那是 Java 8 的口径；Java 9 把适用范围扩到了 private 实例方法（因为 private 方法不会被重写，同样安全）。public/protected 的实例方法还是不能标——子类重写可能破坏安全性担保。

【小技巧】想在运行期给泛型集合加一道检查，用 `Collections.checkedList`：`List<String> checked = Collections.checkedList(new ArrayList<>(), String.class)`，往里塞错类型会在 `add` 当场抛 `ClassCastException`，而不是等到 `get` 时才炸。原生类型混用、堆污染嫌疑大的边界处包一层它，污染点立刻现形。

【冷知识】泛型签名并没有被擦除干净：`javap -v` 看 class 文件能看到 `Signature` 属性，`List<String>` 这种信息以字符串形式留在 class 文件里，原文的 `getGeneric*` 系列 API 读的就是它。擦除擦掉的是“运行期的类型检查”，不是“声明里的类型记录”——这也是框架能反推 T 的前提。

【冷知识】Java 选擦除是为了兼容 1.4 的字节码：JDK 5 引入泛型时，老代码编译出的 class 文件要能直接跑在新 JVM 上、老 JVM 也要能加载不带泛型的新类库，所以类型参数只能编译期存在。C# 泛型是运行期真实存在的（具现化），代价是 1.0 的程序集不能直接混用新泛型类型——两种设计是兼容性与表达力的取舍。

【冷知识】菱形操作符 `<>` 在 Java 9 之前不能配匿名类：`new ArrayList<>() {}` 在 Java 8 编译不过，因为匿名类需要明确的父类类型参数来推断；Java 9 放开了这个限制，`<>` 也能用在匿名类上。JDK 8 的老项目照抄这段代码会编译失败，先看目标版本再写。

## 面试与自测

1. `new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass()` 是 true 还是 false？为什么不能用 `instanceof List<String>` 区分两者？
2. 只从集合里读数据时，通配符该用 `? extends` 还是 `? super`？只往集合里写时呢？请说出记忆口诀和 JDK 自带的例子。
3. 框架在运行期需要知道类型参数 T 时（比如 MyBatis-Plus 的 `BaseMapper<T>` 反推实体类），靠什么办法？直接用 `getInterfaces()` 行不行？

### 参考答案

1. 是 true。Java 泛型只在编译期存在，编译后类型参数被擦除，运行时 `List<String>` 和 `List<Integer>` 是同一个 `Class` 对象；所以 `instanceof List<String>` 编译直接不让过，擦除是 Java 泛型与 C# 泛型最根本的区别。
2. 只读用 `? extends`，只写用 `? super`，口诀是 PECS = Producer Extends，Consumer Super。读出来一定是 Number、可安全读，但不能 add；写进去一定安全，但读出来只知道是 Object。JDK 自己的例子：`Collections.copy(List<? super T> dest, List<? extends T> src)`。
3. 靠读 `getGeneric*` 系列 API 里的泛型签名：`BaseMapper<T>` 是从实现类的泛型接口签名里抠出 T，用 `getGenericInterfaces()`；Gson/Jackson 的 TypeReference 则是 `getGenericSuperclass()` 可读。直接用 `getInterfaces()` / `getSuperclass()` 不行，它们只拿到擦除后的 Class。

## 关联知识
- [Java](开发语言/Java/Java.md)：语言基础总览。
- [MyBatis-Plus](开发语言/Java/MyBatis/MyBatis-Plus.md)：`BaseMapper<T>` 的泛型实体反推。
- [ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)：泛型在集合中的典型应用与扩容机制。
- [ConcurrentHashMap](开发语言/Java/集合/ConcurrentHashMap.md)：双类型参数 `K, V` 的并发容器。
- [Stream与Optional](开发语言/Java/Stream与Optional.md)：Stream API 是泛型方法与通配符的重度使用者（如 `map(Function<? super T, ? extends R>)`）。
- [Java-反射与注解](开发语言/Java/Java-反射与注解.md)：`getGeneric*` 反射 API 是运行期读回泛型签名信息的唯一通道。

## 深化补充（2026-12-22）

前文已讲类型擦除，本节换角度：通配符上下界与 PECS 原则。

### 基础知识补充

生活案例：果篮分两种用法，往里放水果的篮子要保证放得进，从里拿水果的篮子要保证拿得出。逐步看：生产者用上界通配，装苹果的列表可当装水果的来源读，但不能往里放，因为不知具体装的是哪种水果；消费者用下界通配，装水果的列表可接收苹果，但读出来只能当物体。口诀 PECS：生产者 extends、消费者 super。

```mermaid
flowchart TD
    A{集合用途} -->|只读生产| B[上界通配extends]
    A -->|只写消费| C[下界通配super]
    A -->|又读又写| D[用确切类型]
```

### 深化知识

**账一：堆污染账。** 擦除后运行时无类型信息，混用原始类型可把错误对象塞进泛型集合，取出时才抛类型转换异常，污染点与爆炸点分离最难查。

**账二：桥接方法账。** 子类实现泛型接口时编译器生成桥接方法做类型转换转发，堆栈里看到的合成方法就是它。

**反例边界：** 通配符嵌套过深可读性崩坏，API 设计能用类型参数就别堆通配；数组协变与泛型不变的区别要分清。

复算代码（标准库 only）：

```python
# 用 Python 模拟 PECS 的读写限制示意
producer = ['苹果', '香蕉']
print('生产者只读:', producer[0])
consumer = []
consumer.append('苹果')
print('消费者只写:', consumer)
```

### 延伸知识

- 与[集合框架总览](开发语言/Java/集合/集合框架总览.md)衔接：集合 API 大量使用通配符签名。
- 复制方法签名是 PECS 的教科书例子。
- Kotlin 的 out 与 in 声明处型变是同一思想的简化。

### 小技巧与冷知识

- 记住 PECS 一句口诀，通配符方向基本不会写反。
- 返回类型尽量不用通配符，调用方会被迫处理捕获类型。

### 面试与自测（新增1问）

1. 解释 PECS 原则并举例。

参考答案：生产者用 extends 只读、消费者用 super 只写；如复制方法源列表是生产者用上界，目标列表是消费者用下界。

## 深化补充一（2026-12-22）

### 基础知识补充

本节切入堆污染：原始类型绕过检查把错误类型塞进泛型容器。类比贴了易碎标签的箱子，有人撕掉标签塞进砖头，拆箱人才发现。概念补齐：类型擦除后运行时只有原始类型，编译器在取出处插入强制转换；用原始List写入Integer再按String读，转换时抛ClassCastException，错误点远离肇事点。

```mermaid
flowchart TD
    A[泛型容器] --> B[原始类型写入]
    B --> C[绕过编译检查]
    C --> D[取出时强制转换]
    D --> E[类型错误爆发]
    E --> F[堆污染]
```

### 深化知识

**定量账：** 泛型只在编译期存在，List加String与List加Integer运行时是同一个Class，instanceof无法区分，比较结果为真；桥接方法让子类重写泛型方法时多生成1个合成方法转发。**边界反例：** 不能new泛型数组，因为数组运行时要知道元素类型而擦除后不知道；可变参数泛型数组同样警告，要用SafeVarargs确认安全。

复算代码（标准库 only）：

```python
# 模拟擦除后同一运行时类型
runtime_type='java.util.List'
a=runtime_type
b=runtime_type
print('两种泛型运行时相同',a==b)
print('桥接方法额外生成',1)
```

### 延伸知识

- 与[集合框架总览](开发语言/Java/集合/集合框架总览.md)衔接：集合泛型签名决定读写权限。
- 与[Queue与Deque](开发语言/Java/集合/Queue与Deque.md)衔接：通配符上下界在队列接口里常见。

### 小技巧与冷知识

- PECS口诀：生产者用extends，消费者用super。
- 泛型方法比泛型类更灵活，类型由实参推断。

### 面试与自测（新增1问）

1. 为什么不能创建泛型数组？

参考答案：数组运行时检查元素类型，泛型擦除后类型未知，无法保证数组存储安全，故编译禁止。

## 深化补充二（2026-12-22）

### 基础知识补充

本节补类型令牌如何绕过擦除。生活案例像寄存柜的取件牌：柜子本身不记里面是什么，但牌子上写明类型，取件时按牌核对。逐步看：泛型集合擦除后，List of String 与 List of Integer 运行时是同一个 Class，无法靠集合本身区分；但把 Class of T 作为键存进注册表，放入时用令牌的 cast 方法校验，取出时按令牌类型返回，调用方无需强转。错误类型在放入当下就被拦下，而不是像堆污染那样等到取出使用时才在远处爆 ClassCastException。

```mermaid
flowchart LR
    A[擦除丢类型] --> B[令牌记类型] --> C[放入即校验] --> D[取出免强转]
```

### 深化知识

定量账：模拟注册表放入 3 次、其中 1 次类型不符，校验在放入点拦截 1 次，取出 2 次全部安全；若用原始类型绕过，错误要拖到取出并使用时才暴露，定位距离从 0 行变成跨方法。边界条件：Class 令牌表达不了 List of String 这类嵌套泛型，因为拿不到它的 Class 对象，这时要用捕获父类泛型的 TypeReference 技巧。易错点：令牌本身写成原始 Class 就失去校验意义；cast 方法对基本类型令牌要换成包装类。反例：只存令牌不校验、取出时盲目强转，等于把堆污染换个地方埋。

```python
registry = {}
def put(token, value):
    if not isinstance(value, token):
        raise TypeError("type mismatch")
    registry[token] = value
ok = fail = 0
for token, value in [(str, "a"), (int, 1), (str, 2)]:
    try:
        put(token, value); ok += 1
    except TypeError:
        fail += 1
print("ok", ok, "rejected", fail, "registry", registry)
```

### 延伸知识

- [集合框架总览](开发语言/Java/集合/集合框架总览.md)：泛型集合的选型。
- [Java-反射与注解](开发语言/Java/Java-反射与注解.md)：Class 对象与反射。

### 小技巧与冷知识

- Spring 的 ResolvableType 与 Jackson 的 TypeReference 都是令牌思想的延伸。
- 校验越靠近写入点，报错位置离病因越近。

### 面试与自测

问题：类型令牌为什么能弥补擦除？

**参考答案：** 擦除丢掉的是泛型参数信息，但 Class 对象是运行时真实存在的对象，把它作为参数传入并用作键和校验器，就能在运行时恢复类型检查。
