---
知识点: JVM 类加载
层级: 进阶
适用版本: JDK 8+（涉及 JDK9 模块化变化时注明）
更新日期: 2026-12-22
关联:
  - Java
  - JVM-内存模型
  - JVM-GC调优
标签:
  - Java
  - JVM
  - 实践
---

# JVM 类加载

## 1. 核心概念
- 类加载：把 `.class` 字节码读入内存，生成 `java.lang.Class` 对象。
- 类的唯一性 = 类加载器 + 全限定名共同决定，两者任一不同即为不同类。
- 生命周期：加载 → 连接 → 初始化 → 使用 → 卸载。

下图是类的生命周期，连接内部又分验证、准备、解析三步。

```mermaid
flowchart LR
  load[加载] --> verify[验证] --> prep[准备] --> parse[解析] --> init[初始化] --> use[使用] --> unload[卸载]
```
- 连接分三步：验证、准备、解析，三步可交叉，解析可延后到初始化后。

| 阶段 | 做什么 | 关键点 |
| --- | --- | --- |
| 加载 | 读字节码、建 Class 对象、建方法区结构 | 来源：文件、jar、网络、动态代理 |
| 验证 | 校验字节码、符号引用、栈映射 | 防止恶意字节码破坏 JVM |
| 准备 | 为静态变量分配内存并赋零值 | 仅分配 + 零值，不执行赋值 |
| 解析 | 符号引用转为直接引用 | 可延后到首次使用时才解析 |
| 初始化 | 执行 `<clinit>`：静态块 + 静态赋值 | 父类先于子类初始化 |
| 使用 | new、调用方法、读写字段 | 正常运行期 |
| 卸载 | 类加载器被回收时卸载 | 需 Class、实例、加载器均无引用 |

## 2. 基础知识
### 2.1 三层类加载器

下图是三层类加载器的父子关系与加载范围。

```mermaid
flowchart TD
  boot[Bootstrap 加载 JDK 核心] --> ext[Extension Platform 加载 ext 目录 平台模块]
  ext --> app[Application 加载 classpath]
  boot --> null1[getClassLoader 返回 null]
  app --> def[默认上下文加载器]
```
| 加载器 | 实现 | 加载范围 | getClassLoader() |
| --- | --- | --- | --- |
| Bootstrap | C++，JVM 内部 | JDK 核心：`java.*`，JDK8 为 `rt.jar` | `null` |
| Extension / Platform | Java，JDK9 改名 Platform | JDK8：`ext` 目录；JDK9：平台模块 | 非 null |
| Application | Java | `classpath` / `-cp` | 默认上下文加载器 |

- 打印父链：
```java
ClassLoader cl = Demo.class.getClassLoader();
while (cl != null) {
    System.out.println(cl);
    cl = cl.getParent();
}
System.out.println("Bootstrap: null 表示顶层");
```
### 2.2 初始化触发：主动引用
满足任一才执行 `<clinit>`：
- `new` 创建对象。
- 读写非 `final` 静态字段，如 `Demo.count` 的 getstatic / putstatic。
- 调用静态方法，如 `Demo.run()` 的 invokestatic。
- 反射：`Class.forName("com.example.Demo")`，默认 `initialize=true`。
- 初始化子类时，先初始化父类。
- 含 `main` 方法的类，JVM 启动时初始化。
- JDK7+：`MethodHandle` 解析时涉及的类。
### 2.3 被动引用：不触发初始化
```java
class Parent { static int v = 10; static { System.out.println("Parent init"); } }
class Child extends Parent { static { System.out.println("Child init"); } }
// 1. 引用父类字段，只初始化 Parent，不初始化 Child
System.out.println(Child.v);
// 2. 数组声明，只加载不初始化
Parent[] arr = new Parent[10];
// 3. 编译期常量直接进常量池，不初始化（需 final + 编译期可定值）
class Const { static final int K = 3; static { System.out.println("init"); } }
System.out.println(Const.K); // 不打印 init
```

## 3. 进阶知识
### 3.1 静态赋值时机
| 阶段 | 动作 | 例：`static int a = 5;` |
| --- | --- | --- |
| 准备 | `a = 0` | 零值：int→0、引用→null、boolean→false |
| 初始化 | `a = 5` | 按源码顺序合并进 `<clinit>` 执行 |

- 例外：`static final` 编译期常量在准备阶段直接赋真实值。
### 3.2 经典输出题：计数器顺序
```java
public class Singleton {
    private static Singleton inst = new Singleton(); // 先于 count 声明
    public static int count1;
    public static int count2 = 0;
    private Singleton() { count1++; count2++; }
    public static Singleton get() { return inst; }
    public static void main(String[] args) {
        Singleton.get();
        System.out.println(Singleton.count1); // 1
        System.out.println(Singleton.count2); // 0
    }
}
```
- 解析：`<clinit>` 按顺序执行，先构造 `inst` 使两计数变 1。
- 随后 `count2 = 0` 显式赋值覆盖为 0，`count1` 无赋值保留 1。

## 4. 原理剖析
### 4.1 双亲委派：`loadClass` 流程

下图是 loadClass 先查缓存再委派父加载器的流程。

```mermaid
flowchart TD
  start[loadClass] --> cache[findLoadedClass 查缓存]
  cache --> hit[已加载直接返回]
  cache --> miss[未加载委派父加载器]
  miss --> parent[父加载器 loadClass]
  parent --> found[父加载到返回]
  parent --> notfound[父加载不到自己 findClass]
  notfound --> define[findClass 加载]
```
```java
// ClassLoader.loadClass 简化逻辑，勿重写它，优先重写 findClass
protected Class<?> loadClass(String name, boolean resolve) {
    Class<?> c = findLoadedClass(name);   // 1. 查缓存，已加载直接返回
    if (c == null) {
        c = (parent != null) ? parent.loadClass(name) // 2. 委派父加载器
                             : findBootstrapClass(name);
        if (c == null) c = findClass(name); // 3. 父加载不到，自己加载
    }
    return c;
}
```
| 好处 | 说明 |
| --- | --- |
| 防篡改 | `java.lang.String` 永远由 Bootstrap 加载，自定义同名类不生效 |
| 避免重复 | 同一类只被上层加载一次，类型体系唯一 |
| 安全分层 | 核心类、扩展类、应用类职责隔离 |

### 4.2 打破双亲委派
| 场景 | 打破方式 | 说明 |
| --- | --- | --- |
| SPI / JDBC | 线程上下文加载器 TCCL | 接口在 Bootstrap，实现在应用 classpath |
| Tomcat | WebAppClassLoader 优先自己 | 每 webapp 隔离 + 热部署，核心类除外 |
| OSGi / 热部署 | 网状委派、自研加载器 | 按 bundle 依赖委派，点到为止，生产慎用 |

- JDBC 例：`DriverManager` 由 Bootstrap 加载，`java.sql.Driver` 接口也在核心层。
- 驱动实现如 `com.mysql.cj.jdbc.Driver` 在应用层，父加载器看不见。
- 解法：`Thread.currentThread().getContextClassLoader()` 取应用加载器反向加载。
```java
// ServiceLoader 本质即用 TCCL 加载 META-INF/services 实现
ServiceLoader<Driver> loaders = ServiceLoader.load(Driver.class);
ClassLoader tccl = Thread.currentThread().getContextClassLoader();
```
- Tomcat：每个 webapp 一个 `WebAppClassLoader`，优先加载 `WEB-INF/classes`、`WEB-INF/lib`。
- 例外：`java.*` 等核心类仍走双亲委派，防止伪造核心类。
- 隔离收益：同名不同版本依赖可共存；卸载 webapp 即卸载其加载器实现热部署。

## 5. 实战应用
### 5.1 自定义类加载器骨架
```java
public class FileClassLoader extends ClassLoader {
    private final Path dir;
    public FileClassLoader(Path dir) { this.dir = dir; }
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        try {
            Path f = dir.resolve(name.replace('.', '/') + ".class");
            byte[] bytes = Files.readAllBytes(f);
            return defineClass(name, bytes, 0, bytes.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name, e);
        }
    }
    public static void main(String[] args) throws Exception {
        ClassLoader loader = new FileClassLoader(Path.of("/tmp/classes"));
        Class<?> clazz = loader.loadClass("com.example.Hello");
        Object obj = clazz.getDeclaredConstructor().newInstance();
        clazz.getMethod("say").invoke(obj);
        System.out.println(clazz.getClassLoader()); // FileClassLoader 实例
    }
}
```
- 要点：只重写 `findClass`，不重写 `loadClass` 即保留双亲委派。
- 字节数组来源可换：加密文件解密、网络下载、数据库读取，逻辑不变。
### 5.2 排查命令
| 目的 | 命令 |
| --- | --- |
| 类从哪加载 JDK8 | `java -verbose:class -jar app.jar` |
| 类从哪加载 JDK9+ | `java -Xlog:class+load=info -jar app.jar` |
| 类卸载跟踪 JDK9+ | `java -Xlog:class+unload=info -jar app.jar` |
| 类层级与加载器 | `jcmd <pid> VM.class_hierarchy` |
| 系统属性与类路径 | `jcmd <pid> VM.system_properties` |
| 堆中加载器统计 | `jmap -clstats <pid>`（部分 JDK 已移除，看 jcmd 替代） |
| Arthas 看加载器 | `classloader -l`、`classloader -c <hash>`、`sc -d <类名>` |

- 代码定位来源：
```java
System.out.println(Demo.class.getProtectionDomain().getCodeSource().getLocation());
System.out.println(Demo.class.getClassLoader());
```

## 6. 疑难杂症
### 6.1 `NoClassDefFoundError` vs `ClassNotFoundException`
| 维度 | ClassNotFoundException | NoClassDefFoundError |
| --- | --- | --- |
| 类型 | 受检异常 `Exception` | `Error`，`LinkageError` 子类 |
| 时机 | 显式加载：`forName`、`loadClass` 找不到 | 编译时在、运行时缺失或 `<clinit>` 失败 |
| 常见因 | classpath 缺 jar、类名写错 | 依赖 jar 运行时缺失、静态块抛异常 |
| 排查 | 查 `-cp`、查 jar 是否含该类 | 看首个报错根因，常伴 `ExceptionInInitializerError` |

- 排查：`jar tf app.jar | grep Demo`、`unzip -l lib.jar | grep Demo` 确认类是否存在。
- 静态块失败后再访问只报 `NoClassDefFoundError`，必须翻最早一条日志找根因。
### 6.2 同名类 `ClassCastException: X cannot be cast to X`
```text
java.lang.ClassCastException: com.example.User cannot be cast to com.example.User
```
- 根因：类名相同但加载器不同，JVM 视为两个不同类型。
- 场景：热部署残留、Tomcat 与应用各放一份 jar、插件系统重复加载。
- 排查：分别打印两边 `obj.getClass().getClassLoader()` 与 `User.class.getClassLoader()` 对比。
- 解法：共享类只放父加载器可见位置，子加载器不重复放同一 jar。
### 6.3 类加载器泄漏 → Metaspace OOM
- 现象：反复热部署后 `OutOfMemoryError: Metaspace`，老类卸载不掉。
- 原因：旧加载器被引用持有 → 其全部类无法卸载 → Metaspace 只涨不降。
- 常见持有链：静态集合存对象、未清理的 `ThreadLocal`、未注销的 JDBC 驱动与监听器、未停的线程。
- 排查：`jcmd <pid> GC.class_stats`、`jmap -dump` 后用 MAT 查 `ClassLoader` 的 GC Root。
- 修复：部署卸载时清静态集合、注销驱动、停线程，`ThreadLocal` 用完 `remove()`。

## 7. 常见误区
- 误区：`Class.forName` 与 `loadClass` 相同。实际前者默认初始化，后者默认不初始化。
- 需不初始化加载时用 `Class.forName(name, false, loader)` 或 `loader.loadClass(name)`。
- 误区：准备阶段就赋源码值。实际除编译期常量外一律先零值，初始化才赋值。
- 误区：同名类能强转。实际加载器不同即不同类型，必抛 `ClassCastException`。
- 误区：重写 `loadClass` 才算自定义。实际应重写 `findClass`，重写前者易破坏委派。

## 8. 性能优化
- 减少启动期类加载：懒加载非关键类，避免启动时反射全量扫描包。
- 预热：核心链路启动后主动触发一次初始化，避免首请求承担 `<clinit>` 成本。
- 控制加载器数量：避免频繁新建加载器，防止 Metaspace 碎片与重复加载。
- 监控：`-XX:MetaspaceSize` 设下限减少早期扩容，观察 `-Xlog:class+load` 峰值。
- CDS：JDK 共享类数据归档 `java -Xshare:dump` 可加速重复启动，容器场景收益明显。

## 9. 版本差异
| 项 | JDK 8 | JDK 9+ |
| --- | --- | --- |
| 中间加载器名 | ExtClassLoader | PlatformClassLoader |
| 核心类存放 | `rt.jar`、`tools.jar` | 模块镜像 `jimage`，`rt.jar` 消失 |
| 日志参数 | `-verbose:class` | `-Xlog:class+load`（前者仍兼容） |
| 委派与模块 | classpath 全可见 | 模块封装：非导出包不可见，委派先查模块 |

- JDK9 后三层加载器仍在，但 Bootstrap 加载部分平台模块，Platform 加载其余平台模块。
- 模块化下同包拆分受限，`--add-exports` / `--add-opens` 仅作迁移期临时放行。

## 10. 类加载耗时与 Metaspace 定量

> 口径说明：本节数字分三类——【已验证事实】有官方文档或规范来源；【假设】是为估算设定的口径，不同应用差异大；【待验证】是拿不准、需实测确认的量。来源核验日期：2026-11-30。

### 10.1 启动加载类数与耗时

一个普通 Spring Boot Web 应用启动约加载 1 万个类：实测中位数启动 7.32 秒、加载 10319 个类（Spring Boot 4.1.2、JDK 25，来源见本节末尾）。

典型 Spring Boot 应用启动加载约 8000–12000 个类；单类平均加载加验证约 0.2–0.5ms。单类耗时是假设口径，含读字节码、验证、准备与解析，不含类初始化执行静态块的时间。

手算：耗时等于类数乘单类耗时。

- 下限：8000 类乘 0.2ms 等于 1600ms，约 1.6 秒。
- 上限：12000 类乘 0.5ms 等于 6000ms，约 6 秒。
- 基准点：10000 类、单类 0.3ms 时，耗时为 3.0 秒。

| 启动加载类数 | 单类 0.2ms | 单类 0.3ms | 单类 0.5ms |
| --- | --- | --- | --- |
| 4000 | 0.8 秒 | 1.2 秒 | 2.0 秒 |
| 8000 | 1.6 秒 | 2.4 秒 | 4.0 秒 |
| 12000 | 2.4 秒 | 3.6 秒 | 6.0 秒 |
| 16000 | 3.2 秒 | 4.8 秒 | 8.0 秒 |
| 24000 | 4.8 秒 | 7.2 秒 | 12.0 秒 |

类数翻倍时耗时线性增长：同样单类耗时下，8000 类约 1.6–4.0 秒，16000 类约 3.2–8.0 秒，正好翻倍。实测佐证：nipafx 的实测应用加载约 25100 个类，启动约 15 秒，与本表 24000 类、单类 0.5ms 的 12 秒处于同一量级（其余时间为 Spring 初始化等工作）。

### 10.2 Metaspace 占用

JDK 8 起永久代被移除，类元数据放在本地内存的 Metaspace；`MaxMetaspaceSize` 默认 unlimited，只受操作系统可用内存限制（Oracle 官方调优指南）。`MetaspaceSize` 初始高水位默认约 12–20MB，依平台而定。

每个已加载类的元数据约 1–2KB（含 Klass 结构与方法元数据）。这是假设口径、标待验证：方法多的类占用更大，空接口类占用更小，精确值需用 `jcmd` 实测。

手算：占用等于类数乘单类占用，1KB 按 1024 字节换算。

| 已加载类数 | 每类 1KB | 每类 2KB |
| --- | --- | --- |
| 5000 | 约 4.9MB | 约 9.8MB |
| 10000 | 约 9.8MB | 约 19.5MB |
| 20000 | 约 19.5MB | 约 39.1MB |
| 50000 | 约 48.8MB | 约 97.7MB |

即 10000 个类约 10–20MB。两个推论：

- 与默认 unlimited 的关系：默认不设上限时，10000 个类只占 10–20MB，远不到触发 OOM 的程度；Metaspace 真正吃紧时，瓶颈在泄漏而不在正常加载量。设了 `MaxMetaspaceSize` 才有硬上限，超限即报 `OutOfMemoryError: Metaspace`。
- 与初始高水位的对比：`MetaspaceSize` 默认约 12–20MB，10000 个类的 10–20MB 刚好跨过初始高水位，启动早期会触发一到两次为卸载类而做的 GC；把 `MetaspaceSize` 设到实测稳态值附近，可减少早期扩容（原文第 8 节已有此建议）。

OOM 前的征兆数字（结合原文 §6.3 类加载器泄漏）：

- `jcmd` 查看 Metaspace 时，已用（used）持续逼近已提交（committed），且每次热部署后已用不回落，只涨不降。
- 泄漏量级估算：每次热部署残留 500 个类、每类按 1.5KB 计，100 次部署约残留 73.2MB；按此速度，一个上限 256MB 的 Metaspace 约 350 次部署即被泄漏占满。数字是假设口径下的算术，意在说明泄漏是线性累积、不是一次性爆掉。
- 发现征兆后先查 GC Root，确认是哪个加载器被持有，再按原文 §6.3 清静态集合、注销驱动、停线程。

### 10.3 双亲委派查找次数

`loadClass` 流程是先查缓存、再委派父加载器、父加载不到才自己加载（原文 §4.1）；三层加载器为 Bootstrap、Platform（JDK 8 为 Extension）、Application。

单次类加载请求最多走多少步：以应用类为例，应用加载器先调 `findLoadedClass` 查缓存，未命中则委派给 Platform，Platform 同样先查缓存、再委派给 Bootstrap，Bootstrap 查不到后逐层返回，各层依次尝试 `findClass`：Bootstrap 找不到、Platform 找不到，最后由应用加载器加载成功。计数如下：

- `findLoadedClass` 缓存检查：最多 3 次（三层各 1 次）。
- `findClass` 尝试：最多 3 次（三层各 1 次），其中应用类有 2 次是失败尝试（Bootstrap 与 Platform 各失败 1 次）。

N 个类冷启动时，查找总次数随类数线性增长：

- 缓存检查总数为 3N；N 等于 10000 时为 30000 次。
- `findClass` 尝试上限为 3N；N 等于 10000 时为 30000 次，其中约 2N（20000 次）是失败尝试。
- JDK 核心类由 Bootstrap 直接命中，失败尝试更少；上式是按“全部为应用类”的上限口径。

并行类加载的收益：JDK 7 引入并行类加载能力，自定义加载器在静态块中调 `registerAsParallelCapable` 注册后，锁从“整个加载器一把锁”变成“按类名分锁”（Oracle 官方文档）；未注册时两个线程加载不同类也会串行排队。定性结论是：注册后只有加载同一个类才互斥，不同类可并发加载。

数字对照（模型估算，非实测）：N 等于 10000、单类 0.3ms 时，串行加载约 3.00 秒；4 线程理想并行约 0.75 秒；按 70% 并行效率计约 1.07 秒。实际收益受线程数、磁盘 IO 与锁竞争影响，达不到理想线性加速，但“串行排队”这个瓶颈本身是被消除的。

### 10.4 AppCDS 收益

AppCDS（JEP 310，JDK 10）把应用类数据预处理进共享归档，启动时内存映射复用，减少类加载时间；JDK 12 起 JDK 类归档默认自带并默认启用，应用类需自行生成归档。

官方与实测给出的收益口径（适用条件各不相同，不可直接混用）：

| 来源 | 收益口径 | 适用条件 |
| --- | --- | --- |
| JEP 310 成功指标 | JEdit 基准启动提升 20–30%；6 个 JVM 进程的 Java EE 应用服务器省约 340MB 内存；Felix 基准内存降 18% | JEP 文本注明的特定基准，不具普遍适用性 |
| nipafx 实测 | 加载约 25100 个类的大型桌面应用，启动从约 15 秒降到约 12 秒，省约 3 秒（20%） | 归档含 24212 个类，约 900 个类无法归档 |
| javabrahman 实测 | Spring Boot 应用启动中位数从 7.32 秒降到 4.05 秒，省 3.27 秒（约 45%） | Spring Boot 4.1.2、JDK 25、CDS 归档 |

换算到一个假设的启动 20 秒的应用上：

| 收益口径 | 节省秒数 | 剩余启动时间 |
| --- | --- | --- |
| 20%（JEP 310 下限、nipafx 实测） | 4.0 秒 | 16.0 秒 |
| 30%（JEP 310 上限） | 6.0 秒 | 14.0 秒 |
| 45%（Spring Boot CDS 实测） | 9.0 秒 | 11.0 秒 |

注意三点：

- CDS 只对归档内的共享类有效：未进归档的类（动态生成类、自定义加载器加载的类等）仍走正常加载，收益随归档覆盖率波动。
- 应用类需自行生成归档：先用 `-XX:DumpLoadedClassList` 导出加载类清单，再用 `-Xshare:dump` 加 `-XX:SharedArchiveFile` 生成归档文件，启动时用 `-Xshare:on` 加 `-XX:SharedArchiveFile` 指定归档；JDK 13 起可用 `-XX:ArchiveClassesAtExit` 在退出时动态生成归档，省去手动导清单一步。
- 生成归档时的 classpath 必须与使用时一致（或为其前缀），否则 JVM 会拒绝启动（`-Xshare:on`）或静默禁用 AppCDS、按正常加载启动（`-Xshare:auto`，默认）；依赖升级后要重新生成归档。

### 10.5 边界条件

- 启动类数是假设口径：8000–12000 只覆盖典型 Spring Boot Web 应用；微服务、桌面应用、只含少量依赖的工具类应用差异大，实测应以 `ClassLoadingMXBean` 的已加载类数或 `-Xlog:class+load` 日志计数为准。
- 单类耗时受磁盘与验证开关影响：机械硬盘、冷缓存、jar 包未解压时读字节码更慢；`-Xverify:none`（JDK 13 起已移除，勿用）曾能跳过验证压低耗时，现代 JDK 上不存在这个捷径。
- Metaspace 单类占用因方法数而异：1–2KB 只是量级假设，方法多、常量池大的类占用更高，精确值需用 `jcmd VM.metaspace` 或 `GC.class_stats` 实测，不可把估算值当预算依据。
- CDS 收益随应用不同波动大：20–45% 都是特定基准或特定应用的实测值，类加载占启动比重越低、归档覆盖率越低，收益越小；以“20 秒省 4–9 秒”作承诺前，先在自己的应用上实测。
- 并行类加载的加速是模型估算：4 线程 70% 效率的 1.07 秒是算术推导，不是压测结果；IO 瓶颈下多线程未必加速，先测再下结论。
- 类初始化时间不包含在本节耗时内：静态块执行、Spring Bean 创建、连接池建连等都不属于类加载阶段，启动总时间比本节数字大。

### 复算口径

以下 Python 3 代码重算本节全部关键数字，实测跑通过，输出与正文逐项一致：

```python
# 复算: 类加载耗时、Metaspace 占用、委派查找次数、CDS 节省秒数
def load_time(n, t_ms):
    return n * t_ms / 1000.0

# 10.1: 8000 类 x 0.2ms = 1.6 秒; 12000 类 x 0.5ms = 6.0 秒
print(load_time(8000, 0.2), load_time(12000, 0.5))
assert load_time(8000, 0.2) == 1.6
assert load_time(12000, 0.5) == 6.0
assert load_time(10000, 0.3) == 3.0

# 10.2: 10000 类 x 1KB = 9.8MB; x 2KB = 19.5MB
assert round(10000 * 1 / 1024, 1) == 9.8
assert round(10000 * 2 / 1024, 1) == 19.5
# 泄漏估算: 100 次部署 x 500 类 x 1.5KB = 73.2MB
assert round(100 * 500 * 1.5 / 1024, 1) == 73.2

# 10.3: N=10000 时缓存检查 3N = 30000, 失败尝试约 2N = 20000
assert 3 * 10000 == 30000
assert 2 * 10000 == 20000
# 串行 3.00 秒; 4 线程理想并行 0.75 秒; 按 70% 效率 1.07 秒
assert load_time(10000, 0.3) == 3.0
assert round(load_time(10000, 0.3) / 4, 2) == 0.75
assert round(load_time(10000, 0.3) / 4 / 0.7, 2) == 1.07

# 10.4: 启动 20 秒的应用, 20% 省 4.0 秒, 30% 省 6.0 秒, 45% 省 9.0 秒
assert 20 * 0.20 == 4.0
assert 20 * 0.30 == 6.0
assert 20 * 0.45 == 9.0
print("全部复算通过")
```

来源（核验日期 2026-11-30）：

- JVM 规范类加载流程（加载、连接、初始化）：https://www.cs.cornell.edu/andru/javaspec/12.doc.html
- JEP 310 Application Class-Data Sharing：https://openjdk.org/jeps/310
- Oracle JDK 8 调优指南，Metaspace 默认 unlimited、`MetaspaceSize` 默认约 12–20MB：https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/considerations.html
- Oracle 并行类加载文档（JDK 7，`registerAsParallelCapable` 按类名分锁）：https://docs.oracle.com/javase/8/docs/technotes/guides/lang/cl-mt.html
- nipafx AppCDS 实测（25100 类、15 秒省 3 秒）：https://nipafx.dev/java-application-class-data-sharing/
- javabrahman Spring Boot 实测（10319 类、7.32 秒到 4.05 秒）：https://www.javabrahman.com/spring/spring-boot-startup-memory-tuning-cds-aot/

## 实战案例

### 案例一：同名类强转报 ClassCastException，类名明明一样

- 现象：`com.example.User cannot be cast to com.example.User`，报错信息左右两边类名一模一样，代码里怎么看都该转得过去。
- 排查：原文第 6.2 节的根因——类名相同但加载器不同，JVM 按“加载器 + 全限定名”判定唯一性，视为两个不同类型，强转必抛 `ClassCastException`。常见场景是热部署残留、Tomcat 与应用各放一份 jar、插件系统重复加载。
- 结论：分别打印两边 `obj.getClass().getClassLoader()` 与 `User.class.getClassLoader()` 对比，也可用 Arthas 的 `classloader -l`、`sc -d <类名>` 查看。解法是共享类只放父加载器可见位置，子加载器不重复放同一 jar。原文第 1 节的定义就是这条排查的依据：类的唯一性由类加载器加全限定名共同决定，两者任一不同即为不同类。

### 案例二：反复热部署后 Metaspace OOM，老类卸载不掉

- 现象：反复热部署几次后报 `OutOfMemoryError: Metaspace`，重启后恢复，再部署几次又满；堆内存看着正常，问题只出在 Metaspace。
- 排查：原文第 6.3 节的机制——旧加载器被引用持有，其全部类无法卸载，Metaspace 只涨不降。常见持有链：静态集合存对象、未清理的 `ThreadLocal`、未注销的 JDBC 驱动与监听器、未停的线程。排查用 `jcmd <pid> GC.class_stats`、`jmap -dump` 后用 MAT 查 `ClassLoader` 的 GC Root。
- 结论：部署卸载时清静态集合、注销驱动、停线程，`ThreadLocal` 用完 `remove()`。原文第 8 节的性能口径也指向同一方向：控制加载器数量，避免频繁新建加载器，防止 Metaspace 碎片与重复加载；`-XX:MetaspaceSize` 设下限减少早期扩容，观察 `-Xlog:class+load` 峰值。

## 小技巧与冷知识

【小技巧】依赖升级后要重新生成 AppCDS 归档，否则归档会被静默禁用：归档生成时的 classpath 必须与使用时一致，改了依赖版本、换了 jar 就等于 classpath 变了，旧归档直接失效、启动时间悄悄回到没开 CDS 的水平（`-Xshare:on` 时 JVM 会直接拒绝启动）。验证办法是启动时加 `-Xlog:class+load=info`，看日志里类的来源是不是共享归档文件；看不到共享来源就说明归档没生效，先重新走一遍导清单、生成归档的流程。

【小技巧】`URLClassLoader` 用完要 `close()`：Java 7 起它实现了 `Closeable`，close 后释放占用的 jar 文件句柄，加载器本身也不再加载新类。插件、热部署场景不 close，Windows 上最明显——应用还跑着，jar 文件删不掉、覆盖升级直接失败；Linux 上旧文件 inode 也一直被占着。用 `try-with-resources` 包起来最省事，卸载顺序是先停用加载器、再 close，别反过来。

【小技巧】`getResourceAsStream` 拿到的流用完要关：从 jar 里读配置、读模板的流不关闭，jar 文件句柄会一直被占着；Windows 上应用还跑着，jar 就删不掉、覆盖升级失败。资源流和普通文件流一样是需要关的资源，读完 `close()`，或者用 `try-with-resources` 包起来；只读一次的小配置也别偷懒，句柄泄漏攒多了照样出问题。

【小技巧】`Class.getResource` 与 `ClassLoader.getResource` 的斜杠规则正好相反：`SomeClass.class.getResource("/config.xml")` 开头带 `/` 表示从 classpath 根找，不带 `/` 表示相对当前类所在包；`loader.getResource("config.xml")` 则永远从根找，前面不能加 `/`。两者混用时最容易错的就是斜杠——一个方法要加、一个方法不能加，写反了返回的是 null 而不是报错，排障时先看斜杠在不在。

【小技巧】框架扫描类时用 `Class.forName(name, false, loader)`：第三个参数 false 表示只加载、不初始化，静态块不会执行。扫描注解、做依赖分析时这点很关键——用默认的 `forName(name)` 会连带触发 `<clinit>`，静态块里连数据库、读配置的副作用会在扫描阶段就被触发，框架启动就跑偏了。

【小技巧】自定义加载器记得注册并行类加载能力：静态块里调 `ClassLoader.registerAsParallelCapable()`，类加载锁就从“整个加载器一把锁”变成“按类名分锁”。不注册时两个线程加载不同类也会串行排队，容器启动这种并发加载场景会卡在锁上；注册后只有加载同一个类才互斥。注意必须在类初始化之前注册，写在自定义加载器的 static 块第一行最稳。

【小技巧】`Thread.getContextClassLoader()` 可能返回 null：系统线程、刚启动的线程上下文加载器可能是 null，框架代码里直接 `tccl.loadClass(...)` 会抛 NPE。稳妥写法是先取 TCCL、为 null 时回落到当前类的加载器再加载；SPI 和 ServiceLoader 内部也是这么兜底的，别假设上下文加载器永远有值。

【小技巧】`getProtectionDomain().getCodeSource()` 拿到的可能是 null：JDK 内部类、动态生成的代理类都没有 CodeSource，直接 `.getLocation()` 会抛 NPE。原文 5.2 节的定位代码对应用类没问题，写通用工具时先判空再取 location；拿不到 jar 路径时，改用 `clazz.getResource(类名转成的路径)` 反推类文件在哪。

【冷知识】Lambda 生成的类是隐藏类：Java 15 正式引入的隐藏类（Hidden Class），`LambdaMetafactory` 生成的 `$$Lambda$...` 类就是隐藏类。它们不能通过 `Class.forName` 按名字加载，也不会出现在类枚举里，`isHidden()` 返回 true。理解这点就明白为什么 lambda 的类名每次运行都不一样、且无法用反射直接取到——它们天生就是“只能用、不能找”的类。

【冷知识】JDK 9 之后应用类加载器的类名变了：JDK 8 是 `sun.misc.Launcher$AppClassLoader`，JDK 9+ 改成 `jdk.internal.loader.ClassLoaders$AppClassLoader`。日志里靠打印加载器类名做判断的代码，升级 JDK 后字符串匹配会悄悄失效；要判断是不是应用加载器，用 `ClassLoader.getSystemClassLoader()` 比较对象，别比类名字符串。

【小技巧】同一个加载器不能重复定义同名类：`defineClass` 对同一个名字调两次，第二次抛 `LinkageError: attempted duplicate class definition`。字节码增强、热替换工具想让新版本生效，必须新建一个加载器重新加载，而不是在旧加载器上再 define 一次；这也是热部署“新加载器 + 丢旧加载器”这个套路的底层原因。

## 11. 面试与自测
- 类生命周期七阶段是什么？准备阶段为何只赋零值？
- 主动引用 6 种场景？被动引用 3 个例子分别说明什么？
- 双亲委派流程三步？为何说重写 `findClass` 而非 `loadClass`？
- TCCL 解决什么问题？JDBC 为何不用它不行？
- `cannot be cast to X` 同名异常的根因与定位命令是什么？
- 自测答案标准：能默写 `loadClass` 伪代码 + 手写 `findClass` 骨架即过关。
- 7. 一个 Spring Boot 应用启动加载 10000 个类、单类平均加载加验证 0.3ms，类加载阶段大约耗时多久？按 JEP 310 的 20–30% 口径，AppCDS 能把一个 20 秒启动的应用省到多少秒？为什么实测比例可能偏离这个区间？

### 参考答案

1. 七阶段：加载 → 连接（验证、准备、解析）→ 初始化 → 使用 → 卸载；其中连接分验证、准备、解析三步，可交叉，解析可延后。准备阶段只赋零值，是因为静态变量的真实赋值被合并进 `<clinit>`，要到初始化阶段才按源码顺序执行；例外是 `static final` 编译期常量，在准备阶段直接赋真实值。

2. 主动引用（正文 2.2 列出 7 种，问题所说的 6 种指前 6 项核心情形，第 7 项为 JDK 7+ 补充）：new 创建对象；读写非 final 静态字段；调用静态方法；反射 `Class.forName`（默认 initialize=true）；初始化子类时先初始化父类；含 main 方法的类在 JVM 启动时初始化；JDK 7+ 的 MethodHandle 解析时涉及的类。被动引用 3 例：通过子类引用父类字段，只初始化父类、不初始化子类；数组声明只加载、不初始化；编译期常量（final + 编译期可定值）直接进常量池，不触发初始化。

3. 三步：先 `findLoadedClass` 查缓存，已加载直接返回；未加载则委派父加载器（父为 null 时找 Bootstrap）；父加载不到，自己执行 `findClass` 加载。应重写 `findClass` 而非 `loadClass`，因为 `loadClass` 承载的就是这套双亲委派逻辑，重写它容易破坏委派、防篡改与去重；只重写 `findClass` 提供“自己如何取字节码”，即可保留双亲委派。

4. TCCL 解决“父加载器看不见子加载器范围的类”的反向加载问题。JDBC 中 `DriverManager` 由 Bootstrap 加载，`java.sql.Driver` 接口也在核心层，但驱动实现（如 `com.mysql.cj.jdbc.Driver`）在应用 classpath，父加载器看不见；不用 TCCL 就加载不到实现。解法是 `Thread.currentThread().getContextClassLoader()` 取应用加载器反向加载，`ServiceLoader` 本质即用 TCCL 加载 `META-INF/services` 下的实现。

5. 根因：类名相同但加载器不同，JVM 按“加载器 + 全限定名”判定唯一性，视为两个不同类型，强转必抛 `ClassCastException`。定位：分别打印两边 `obj.getClass().getClassLoader()` 与 `User.class.getClassLoader()` 对比；也可用 Arthas 的 `classloader -l`、`sc -d <类名>` 查看。常见场景是热部署残留、Tomcat 与应用各放一份 jar、插件重复加载；解法是共享类只放父加载器可见位置，子加载器不重复放同一 jar。

6. 过关标准即两部分。loadClass 伪代码关键步骤：`findLoadedClass(name)` 查缓存，命中直接返回；未命中则委派父加载器（父为 null 时找 Bootstrap）；父加载不到才调自己的 `findClass(name)`。findClass 骨架要点：只重写 `findClass`、不重写 `loadClass`；把类名中的 `.` 换成 `/` 并拼上 `.class` 定位文件；读出字节数组后调 `defineClass(name, bytes, 0, bytes.length)` 生成 Class 对象；读不到或 IO 异常时包装为 `ClassNotFoundException` 抛出；字节来源可换成解密、网络或数据库，骨架逻辑不变。

7. 类加载阶段约 3.0 秒：10000 乘 0.3ms 等于 3000ms。按 JEP 310 的 20–30% 口径，20 秒启动的应用可省 4–6 秒，剩 14–16 秒。实测比例可能偏离的原因有三点：第一，20–30% 是 JEP 310 针对 JEdit 基准的成功指标，不是通用承诺，nipafx 实测大型桌面应用省 20%、javabrahman 实测 Spring Boot 应用省约 45%，不同应用差异大；第二，CDS 只对归档内的共享类有效，归档覆盖率低、动态类多时收益打折；第三，类加载占启动总时间的比重不同，Spring 初始化、建连等耗时占比高的应用，省掉类加载时间后整体启动降幅会被摊薄。

## 12. 关联知识

### 前置知识

- [JVM 内存模型](开发语言/Java/JVM/JVM-内存模型.md)：方法区、Metaspace 是类元数据存放处，类卸载与 Metaspace OOM 的关系都在该篇（原文第 12 节与第 6.3 节）。
- [JVM-GC调优](开发语言/Java/JVM/JVM-GC调优.md)：类卸载由 GC 回收加载器触发，Metaspace OOM 需结合 GC 日志看（原文第 12 节与第 6.3 节）。
- [Java](开发语言/Java/Java.md)：反射、SPI、`ServiceLoader`、Tomcat 容器隔离均建立在类加载之上，读本篇前先有 Java 语言基础的坐标（原文第 12 节与第 4.2 节）。
- JVM-内存模型：方法区 / Metaspace 是类元数据存放处，卸载与之直接相关。
- JVM-GC调优：类卸载由 GC 回收加载器触发，Metaspace OOM 需结合 GC 日志看。
- Java：反射、SPI、`ServiceLoader`、Tomcat 容器隔离均建立在类加载之上。

## 深化补充一（2026-12-22）

### 基础知识补充

类加载是 JVM 把字节码变成可用类的过程：加载、验证、准备、解析、初始化五阶段。双亲委派是核心规则：类加载器先请父加载器加载，父加载不了才自己来，保证核心类库不被冒充、同一类不被重复加载出两份。启动类加载器管核心库，平台类加载器管扩展，应用类加载器管 classpath，自定义加载器实现热部署与隔离。

```mermaid
flowchart TD
    A[请求加载类] --> B[委派父加载器]
    B --> C{父能否加载}
    C -->|能| D[父加载器完成]
    C -->|不能| E[子加载器自己加载]
    E --> F[验证准备解析初始化]
```

### 深化知识

**账一：类唯一性的账。** 类的身份等于全限定名加加载器：同一字节码被两个加载器加载，就是两个不同的类，互相赋值会报类型转换异常。热部署靠新建加载器加载新版类、旧加载器连同旧类被回收；旧类若被静态变量或线程引用钉住，加载器无法回收，元空间泄漏随部署次数累积。

**账二：初始化时机的账。** 类初始化只在首次主动使用时触发：new、读静态变量、调静态方法。静态初始化块与静态变量赋值按代码顺序执行，循环依赖时可能读到未赋完的默认值。常量编译期折叠不触发初始化，是面试常考点。

**反例边界：** 双亲委派不是铁律：SPI 如 JDBC 驱动由核心库反向调用应用类，靠线程上下文类加载器打破委派；OSGi 等模块系统更是整套自定义规则。

复算代码（标准库 only）：

```python
# 模拟双亲委派查找顺序
loaders = ['应用类加载器','平台类加载器','启动类加载器']
print('请求委派链', ' -> '.join(loaders))
print('实际加载顺序自顶向下', ' -> '.join(reversed(loaders)))
# 元空间泄漏估算 每次部署泄漏5MB
print('部署20次泄漏MB约', 20*5)
```

### 延伸知识

- 与[开发语言/Java/JVM/JVM-字节码与JIT.md](开发语言/Java/JVM/JVM-字节码与JIT.md)衔接：加载之后字节码如何被执行与编译。
- 与[开发语言/Java/Java-反射与注解.md](开发语言/Java/Java-反射与注解.md)衔接：反射拿到的 Class 与加载器绑定。
- Tomcat 为每个 Web 应用建独立加载器实现隔离与热部署。

### 小技巧与冷知识

- 类型转换异常先查是不是同名类被不同加载器加载。
- 热部署后元空间只涨不降，查旧加载器的引用钉子。

### 面试与自测（新增1问）

1. 双亲委派解决什么问题，什么时候被打破？

参考答案：保证核心类不被冒充、类身份唯一。SPI 场景核心库需加载应用实现，靠线程上下文类加载器打破委派。
