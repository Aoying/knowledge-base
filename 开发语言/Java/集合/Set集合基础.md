---
知识点: Set集合基础
层级: 基础
适用版本: Java 8+
更新日期: 2026-12-22
关联:
  - HashMap
  - TreeMap与红黑树
  - LinkedHashMap与LRU
标签:
  - Java
  - 集合
  - 实践
---

# Set集合基础

## 1. 核心概念

- `Set` 是“不重复元素的集合”：语义只有去重，没有索引，不能按位置取元素。
- 去重不等于有序：`HashSet` 的遍历顺序不固定；要插入顺序用 `LinkedHashSet`，要排序用 `TreeSet`，顺序需求必须显式选实现。
- `Set` 的去重标准由实现决定：哈希实现看 `equals/hashCode`，排序实现看比较器返回是否为 0，两套标准不要混用。
- 典型用途：判重（黑名单、已处理 ID）、去重（日志 ID、标签）、集合运算（交集、并集、差集）。

## 2. 基础知识

### 2.1 四种实现一览

| 实现 | 底层结构 | 遍历顺序 | 复杂度 | null 元素 |
|---|---|---|---|---|
| `HashSet` | `HashMap`（value 是固定占位对象） | 不固定 | 增删查平均 O(1) | 允许 1 个 |

下图是四种 Set 实现的底层：HashSet 和 TreeSet 都是薄壳，里面各包了一个 Map。

```mermaid
classDiagram
    HashSet --> HashMap : 元素当 key value 是固定占位对象
    TreeSet --> TreeMap : 元素当 key value 是固定占位对象
    LinkedHashSet --|> HashSet : 继承
    EnumSet --> BitVector : 位向量
```
| `LinkedHashSet` | 哈希表 + 双向链表 | 插入顺序 | 增删查平均 O(1) | 允许 1 个 |
| `TreeSet` | 红黑树 | 按比较器排序 | 增删查 O(log n) | 不允许（无比较器时抛异常） |
| `EnumSet` | 位向量（`long` 或 `long[]`） | 枚举声明顺序 | 增删查接近 O(1) | 不允许 |

- `CopyOnWriteArraySet` 是 `CopyOnWriteArrayList` 的 Set 包装，读多写极少且需线程安全时用；写时全量复制，写多会很慢。
- Java 9 起 `Set.of(...)` 可创建不可变 Set：元素不允许为 `null`，重复元素直接抛 `IllegalArgumentException`，适合常量集合。
- Java 21 起 `LinkedHashSet` 实现了 `SequencedSet`，可用 `getFirst/getLast/reversed()` 等统一的有序操作（Java 21）。

### 2.2 常用 API

- 增删查：`add`（已存在返回 `false`，这是判重的常用写法）、`remove`、`contains`。
- 集合运算：`addAll`（并集）、`retainAll`（交集）、`removeAll`（差集），都会原地修改当前集合；要保留原集合先 `new HashSet<>(原集合)` 拷贝一份。
- 遍历：增强 for、`forEach`、迭代器；`Set` 没有 `get(int)`，想按位置取先转 `List`。

## 3. 原理剖析

### 3.1 哈希约定：HashSet/LinkedHashSet 的地基

- 只有一条铁律：`equals` 相等的对象，`hashCode` 必须相等；反过来不要求（冲突允许，用 `equals` 二次确认）。
- 自定义元素必须同时重写两个方法：只重写 `equals` 会导致“逻辑上相等”的两个对象哈希不同，`HashSet` 认不出来，`contains` 返回 `false`。
- `hashCode` 必须用参与 `equals` 比较的字段计算；拿无关字段算哈希，等于没实现约定。

### 3.2 排序约定：TreeSet 的地基

- `TreeSet` 不看 `hashCode`，只看比较器：构造时传 `Comparator`，或元素实现 `Comparable`（自然排序）。
- 比较器返回 0 即视为相等：`TreeSet.add` 会拒绝加入，哪怕两个对象的 `equals` 并不相等。比较逻辑与相等逻辑不一致时，去重行为会出乎意料。

下图是 TreeSet 的去重判定：只看比较器返回是不是 0，不看 equals。

```mermaid
flowchart TD
    A[TreeSet add 元素] --> B[比较器返回 0 吗]
    B -->|是| C[视为相等 拒绝加入]
    B -->|否| D[加入集合]
    C --> E[哪怕 equals 并不相等也会被去重]
```
- 比较器必须满足自反、反对称、传递三性；比较逻辑里混用多个字段时注意溢出（整数相减可能溢出，优先用 `Integer.compare`）。

### 3.3 EnumSet 的位向量

- `EnumSet` 不用哈希也不用红黑树：枚举常量个数固定，直接用位向量表示“在不在集合里”，一个 `long` 可表示 64 个枚举值。

下图是 EnumSet 的位向量：枚举个数固定，一位代表一个常量在不在集合里。

```mermaid
flowchart TD
    A[枚举常量个数固定] --> B[一位代表一个常量在不在集合里]
    B --> C[一个 long 表示 64 个枚举值]
    C --> D[增删查都是位运算]
    D --> E[比 HashSet 更省内存更快]
```
- 因此它比 `HashSet` 更省内存、更快，但只能装同一枚举类型的常量，且不允许 `null`。
- 创建用静态工厂：`EnumSet.of(...)`、`EnumSet.allOf(...)`、`EnumSet.noneOf(...)`，没有公开构造器。

## 4. 选型指南

| 场景 | 首选 | 理由 |
|---|---|---|
| 只判重/去重，不关心顺序 | `HashSet` | 平均 O(1)，最省事 |
| 去重且要保留插入顺序 | `LinkedHashSet` | 哈希 + 链表，顺序稳定 |
| 去重要排序（如排行榜、区间） | `TreeSet` | 天然有序，支持范围操作（`subSet/headSet/tailSet`） |
| 枚举类型的小集合 | `EnumSet` | 位向量，最快最省 |
| 常量集合 | `Set.of`（Java 9） | 不可变，防误改 |
| 读多写极少 + 多线程 | `CopyOnWriteArraySet` | 无锁读，写时复制 |

## 5. 实战应用与常见坑

- 去重实战：`new HashSet<>(list)` 一行去重；要保序用 `new LinkedHashSet<>(list)`；去重后转回 `List` 用 `new ArrayList<>(set)`。
- 判重写法：`if (!seen.add(id))` 表示“已处理过”，比先 `contains` 再 `add` 少一次查找。
- 可变对象作元素是大坑：对象进 `HashSet` 后改了参与 `hashCode` 的字段，哈希桶位置变了，`contains/remove` 就找不到了，集合里出现“删不掉的脏数据”。规矩：进 Set 的对象，参与哈希/比较的字段必须不可变。
- `TreeSet` 比较与相等不一致坑：`compareTo` 只比了年龄、`equals` 比了全部字段时，两个同年龄不同人会被 `TreeSet` 当成同一个而去重。修法是比较逻辑与相等逻辑用同一组字段。
- `Set.of` 的两个雷：元素重复直接抛异常（不是静默去重）、元素为 `null` 抛 `NullPointerException`，构造常量集合前先保证输入干净。
- 并发坑：普通 `Set` 多线程读写必须换并发实现或外部加锁；`Collections.synchronizedSet` 只保证单操作安全，遍历仍需手动 `synchronized (set)` 包住整个循环。

## 实战案例

### 案例一：可变对象进 HashSet 后改了字段，contains 与 remove 都找不到它

- **现象**：一个 Person 对象先 add 进 HashSet，再改它的 name，之后 `contains` 返回 false，`remove` 也删不掉它，集合里多了一条删不掉的脏数据。
- **排查**：对象进集合时按旧 name 的哈希值落桶，改名后哈希值变了，查找按新哈希值去另一个桶找，自然找不到；对象实际还在旧桶里（原文第 6 节参考答案第 5 条）。复现就是原文第 6 节自测题的写法：写一个可变 Person 类（name 参与 equals/hashCode），先 add 进 HashSet 再改 name，验证 contains 与 remove 是否还能找到它。根子在哈希约定本身：只有一条铁律，equals 相等的对象 hashCode 必须相等；hashCode 必须用参与 equals 比较的字段计算（原文第 3 节）。改了参与哈希的字段，等于改了对象在桶里的“地址”，按新地址自然找不到旧位置的人。
- **结论**：进 Set 的对象，参与哈希/比较的字段必须不可变（原文第 5 节）。元素类型优先用 record 或不可变类，别拿可变 POJO 当 Set 元素：record 会按全部组件自动生成一致的 equals/hashCode，字段全是 final，天然满足这条规矩（引自原文小技巧节）。手写 POJO 时 equals/hashCode 容易只写一半字段、或漏掉一个字段，去重语义要由编译器兜底，而不是靠每次 code review 人肉检查。

### 案例二：TreeSet 里同年龄不同人，被当成同一个去重

- **现象**：两个同年龄、不同姓名的人放进 TreeSet，最后只剩一个，另一个被静默去重。
- **排查**：TreeSet 不看 hashCode，只看比较器：比较器返回 0 即视为相等，add 会拒绝加入，哪怕两个对象的 equals 并不相等（原文第 3 节）。复现：compareTo 只比了年龄、equals 比了全部字段时，两个同年龄不同人会被 TreeSet 当成同一个而去重（原文第 5 节）。根子是“比较逻辑定义了去重标准”：比较字段少于相等字段，比较器眼里的“相等”比 equals 眼里的“相等”更宽松，宽松的那一方先把人拦在了门外。
- **结论**：修法是比较逻辑与相等逻辑用同一组字段（原文第 5 节）。多级排序用比较器链起来，先比主字段、再比次字段——年龄相同比姓名，比较结果为 0 才真正意味着“同一个元素”。整数比较用 `Integer.compare`，不要写 `a - b`（原文第 3 节），比较器还必须满足自反、反对称、传递三性（原文同节）。这条与 TreeMap 篇“比较结果为 0 即同一 key”是同一根子在 Set 侧的落地。

## 小技巧与冷知识

【小技巧】`TreeSet` 的 `subSet/headSet/tailSet` 返回的是“活视图”，不是拷贝：对子集视图增删元素会直接改原集合，反过来原集合在视图范围内的改动也会在视图里看见。拿子集做区间统计、批量删除时很顺手，但别把它当快照用——想定格一份区间数据，先 `new TreeSet<>(set.subSet(...))` 拷一份；遍历视图时原集合在范围外改动同样可能触发 fail-fast。

【小技巧】想倒序遍历 `TreeSet` 别先拷成 List 再倒排，直接用 `descendingSet()` 或 `descendingIterator()`：`descendingSet()` 返回的仍是活视图，倒序遍历零拷贝；`descendingIterator()` 一次倒序走完就够。排行榜“取后 N 名”这类需求，`set.descendingSet().stream().limit(n)` 一行搞定，比先转 List 再 `Collections.reverse` 少一次全量拷贝。

【小技巧】`LinkedHashSet` 里重复 `add` 一个已存在的元素，不会把它挪到队尾：它是插入顺序，不是访问顺序——已存在的元素 `add` 返回 `false`、位置纹丝不动。想“最近用过的排最后”得用访问顺序的 `LinkedHashMap`，或者先 `remove` 再 `add`；指望重复 `add` 刷新顺序，淘汰逻辑会悄悄算错。

【小技巧】遍历中删元素用迭代器的 `remove()` 或 `removeIf`，别在增强 for 里调 `set.remove()`：增强 for 内部就是迭代器，循环体里直接删会改 `modCount`、下一次 `hasNext` 抛 `ConcurrentModificationException`。批量按条件删直接用 `removeIf(条件)`，它内部一次遍历完成，比手写迭代器循环更短；想“删一批、留一批”时 `retainAll` 同样是一次原地操作。

【小技巧】元素类型优先用 record 或不可变类，别拿可变 POJO 当 Set 元素：record 会按全部组件自动生成一致的 `equals/hashCode`，字段全是 final，天然满足“参与哈希的字段不可变”这条规矩。手写 POJO 时 `equals/hashCode` 容易只写一半字段、或漏掉一个字段；用 record 或 Lombok 的 `@Value`，去重语义由编译器兜底，而不是靠每次 code review 人肉检查。

【小技巧】`Set.of` 和 `Collections.unmodifiableSet` 不是一回事：`Set.of` 是彻底不可变的独立拷贝，元素不能为 `null`、不能重复；`unmodifiableSet` 只是给原集合包一层“只读壳”，原集合改了，透过壳读到的内容也会变。常量集合用 `Set.of`，想“对外只读、对内可改”才用 `unmodifiableSet`；把后者当常量用，内部一改就从外部漏出去。

【小技巧】`EnumSet` 还有 `range` 和 `complementOf` 两个少用的工厂：`EnumSet.range(周一, 周五)` 一行取连续一段枚举，`EnumSet.complementOf(工作日)` 直接取补集，位运算在内部完成。权限位、星期、状态机这种“枚举子集”场景，别手写循环一个个 `add`，工厂方法本身就是按位向量设计的入口。

【小技巧】`CopyOnWriteArraySet` 的 `add` 是 O(n)，别拿它当高频判重表：它的 `add` 内部先线性扫描整个数组确认不存在再拷贝写入，元素一多、每次 `add` 都是一次全表扫描加一次全表拷贝。读多写极少的小监听器集合才适合它；判重频率高、数据量上千时，`ConcurrentHashMap.newKeySet()` 才是 O(1) 的选择。

【小技巧】流式去重想保序用 `distinct()`，别先 `collect(toSet())` 再排序：有序流的 `distinct()` 会保留元素首次出现的顺序，内部按插入顺序去重，效果等同 `new LinkedHashSet<>(list)`。无序流或并行流的 `distinct()` 不保证顺序；顺序有要求时先确认流是有序的，或者显式用 `LinkedHashSet` 收尾，别把顺序寄托在 `HashSet` 的遍历上。

【小技巧】`HashSet` 有初始容量构造器，大集合去重前先估规模：注意 `new HashSet<>(n)` 里的 n 是初始桶容量，不是“期望元素数”——扩容阈值是容量 × 加载因子 0.75，传 10000 只装得下 7500 个元素不扩容；要装 N 个元素不触发扩容，应传 `(int)(N / 0.75f) + 1`。已知要装 10 万个 ID 时按这个公式给够容量，避免装到一半反复扩容重哈希；估不准也别乱给一个极大值，桶数组本身占内存，容量和元素量要成比例。

【小技巧】`TreeSet` 里 `null` 能不能放，看比较器而不是看 Set：无比较器时 `add(null)` 直接抛 `NullPointerException`，因为自然排序没法比较 `null`；传了 `Comparator.nullsFirst(...)` 或 `nullsLast(...)` 的比较器，`null` 就能正常入队。判空逻辑别写在 `add` 之前，先确认比较器对 `null` 的态度，`null` 在 `TreeSet` 里是“比较器说了算”，不是“Set 说了算”。

【小技巧】需要“元素个数”而不是“去重”时，别用 Set 充数：Set 会静默丢掉重复元素，统计词频、计数出现次数时用它等于主动丢数据。计次用 `Map<元素, Integer>` 或 `merge(key, 1, Integer::sum)`，多重集语义用 Guava 的 `Multiset`；Set 只回答“在不在”，不回答“有几个”，拿它计数是语义错配。

【冷知识】`Set.of` 的遍历顺序不保证，而且同一份输入在不同次运行里顺序可能不同：JDK 文档只说迭代顺序未指定，实现里用了每次启动随机的盐值打乱顺序。所以别拿 `Set.of(a, b, c)` 的打印顺序写断言，也别指望它和 `HashSet` 的顺序一致——不可变集合的顺序是“未定义”，不是“插入顺序”也不是“哈希顺序”，测试里按顺序比较 `Set.of` 的元素是注定会 flaky 的写法。

【冷知识】`Set` 接口是 JDK 1.2（1998 年）随集合框架一起进 JDK 的：Java 1.0/1.1 时代只有 `Vector`、`Hashtable` 这些遗留类，没有统一的集合接口；JDK 1.2 由 Joshua Bloch 主导的集合框架一次性带来了 `Collection`、`Set`、`List`、`Map` 和 `HashSet`、`TreeSet` 等实现。`EnumSet`、`CopyOnWriteArraySet`、`Set.of` 都是后来才补上的——Set 的核心语义二十多年没变，变的是实现和构造方式。

【冷知识】`HashSet` 只是 `HashMap` 的一层薄壳，`TreeSet` 也只是 `TreeMap` 的薄壳：`HashSet` 内部就是一个 `HashMap`，元素当 key、value 是同一个固定的占位对象；`TreeSet` 内部就是一个 `TreeMap`，排序、范围操作全是 `NavigableMap` 的能力透传。这也是为什么 `HashSet` 的遍历顺序、扩容行为和 `HashMap` 一模一样——理解了 `HashMap`，`HashSet` 就只剩“value 被藏起来了”这一个差别。
- 【小技巧】估判重表内存时用“每元素约 37 字节结构开销 + 元素本身”快速心算：100 万个 `Long` ID 的 `HashSet` 约 61 MB 量级，若堆预算吃紧，先考虑原始类型集合库（如 fastutil 的 `LongOpenHashSet`）或布隆过滤器预判，而不是调小负载因子硬撑。

## 6. 定量与三层深化：契约细节、内存账与去重选型（2026-12-16）

> 来源：JDK 17 `java.util` 源码与 API 文档（`HashMap`、`TreeMap`、`EnumSet`、`Set`）及本篇原文口径；内存数字为下文假设下的估算，非实测。整理日期：2026-12-16。

### ① 基础知识补充

- `equals` 完整契约不止一条：自反、对称、传递、一致（字段不变时多次调用结果不变），且 `x.equals(null)` 必须为 `false`。子类新增字段又重写 `equals` 最容易破坏对称性，这类类型优先用组合或 `record`，不要靠继承扩展相等语义。
- `hashCode` 的一致性只要求同一次运行内、参与比较的字段不变时结果不变，不要求跨 JVM 启动稳定；因此不能把 `hashCode` 当持久化 ID 或分片键落库，重启后同一字符串之外的对象哈希可能变化（`String.hashCode` 有规范定义，属例外）。
- `Set` 自身也有相等定义：两个 `Set` 只要元素个数相同且互相包含即 `equals`，与实现类和遍历顺序无关；`Set.hashCode()` 定义为各元素 `hashCode` 之和。于是 `new HashSet<>(List.of(1,2)).equals(Set.of(2,1))` 为 `true`，拿 Set 当 Map 的 key 时也要意识到它整体参与哈希。
- 不可变 Set 有两个入口：`Set.of(...)`（Java 9，重复或 `null` 直接抛异常）与 `Set.copyOf(collection)`（Java 10，先去重再拷贝，含 `null` 抛 `NullPointerException`）。已有集合要冻结用 `copyOf`，手写常量用 `of`；两者都不允许后续增删。
- `EnumSet` 内部按枚举个数分两种实现：不超过 64 个常量用单个 `long` 的 `RegularEnumSet`，超过 64 个用 `long[]` 的 `JumboEnumSet`；调用方无感，但这解释了它为什么没有公开构造器——工厂要按枚举类大小选实现。
- `BitSet` 不是 `Set`：它不实现 `Collection`，装的是非负 `int` 下标的位，适合“稠密整数集合/标记位”场景（如已处理的用户序号），不能装任意对象；与 `EnumSet` 的区别是下标无类型约束、也没有枚举语义。
- `TreeSet` 的导航方法常被漏用：`floor/ceiling`（不大于/不小于给定值的最近元素）、`lower/higher`（严格小于/大于）、`pollFirst/pollLast`（取出并删除首尾）。区间、最近匹配、Top-K 淘汰这类需求不必先转 `List` 再二分。

### ② 深化知识

**原理拆解**

- `HashSet.add(e)` 本质是 `map.put(e, PRESENT)`，`PRESENT` 是全类共享的占位对象；判重、扩容、树化全部复用 `HashMap`：默认容量 16、负载因子 0.75，哈希先做扰动 `h ^ (h >>> 16)` 再定位桶，单桶链表长度达树化阈值 8 且表容量不小于 64 时转红黑树，退化阈值 6 时转回链表。细节见 [HashMap](开发语言/Java/集合/HashMap.md)。
- `TreeSet` 同理是 `TreeMap` 的薄壳，元素当 key；比较次数随树高走，红黑树保证树高为 O(log n)，机制见 [TreeMap与红黑树](开发语言/Java/集合/TreeMap与红黑树.md)。
- 哈希质量决定下限：`hashCode` 分布均匀时平均 O(1)；若大量元素哈希相同且不可比较，桶内只能链表扫描，单次查找退化为 O(桶内长度)，`add` 返回值仍正确但性能塌陷——正确性靠 `equals` 兜底，性能靠 `hashCode` 分布。

**定量账（假设：64 位 JVM 开压缩指针，引用 4 字节，对象头 12 字节，8 字节对齐）**

| 元素数 n | HashSet 桶容量 | 扩容阈值 | 桶数组字节 | 桶数组/元素 | 容量利用率 | TreeSet 单次比较上限约 | TreeSet 建集比较约 | List.contains 去重比较 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | 2,048 | 1,536 | 8,192 | 8.19 B | 48.8% | 10 | 10,000 | 499,500 |
| 10,000 | 16,384 | 12,288 | 65,536 | 6.55 B | 61.0% | 14 | 140,000 | 49,995,000 |
| 100,000 | 262,144 | 196,608 | 1,048,576 | 10.49 B | 38.1% | 17 | 1,700,000 | 4,999,950,000 |
| 1,000,000 | 2,097,152 | 1,572,864 | 8,388,608 | 8.39 B | 47.7% | 20 | 20,000,000 | 499,999,500,000 |

- 每元素节点开销（不含元素对象本身）：`HashMap.Node` 为头 12 + `hash` 4 + key/value/next 三个引用 12 = 28 字节，对齐后 32 字节；再摊桶数组 4 / 0.75 ≈ 5.33 字节，合计约 37.33 字节/元素。元素若是 `Long`（约 24 字节），`HashSet<Long>` 合计约 61.33 字节/元素——判重表装 100 万个 ID，光结构加元素就约 61 MB 量级，估容量时不能只算 ID 本身。
- `LinkedHashSet` 的节点多 `before/after` 两个引用，节点 40 字节，合计约 45.33 字节/元素，比 `HashSet` 每元素多 8 字节，买的是插入顺序。
- `TreeSet` 的 `TreeMap.Entry` 为头 12 + key/value/left/right/parent 五个引用 20 + `color` 1 = 33 字节，对齐后 40 字节/元素，无桶数组；代价不在内存而在每次操作约 log n 次比较（见上表）。
- `EnumSet` 的位向量载荷：不超过 64 个枚举只要 8 字节，200 个枚举也只要 32 字节，与实际装了几个元素无关——这是它与哈希/树实现最本质的内存差。
- 扩容摊还：从默认容量装到 100,000 个元素，历次扩容按阈值估算共搬移约 196,596 个节点，约 1.966 次/元素；几何级数求和使总搬移量与最终规模同阶，所以平均仍是 O(1)，但单次扩容那一刻是 O(n) 停顿，延迟敏感路径应预先给容量。
- 去重成本对照：`List.contains` 线性判重是 n(n-1)/2 次比较，n=100,000 时约 50 亿次，实际不可用；换 `HashSet` 是 100,000 次哈希加桶内少量 `equals`。n 在 1,000 以内时两者差距（约 50 万次比较）尚可接受，选型拐点主要看 n 的量级而非写法偏好。

```python
import math

for n in [1000, 10000, 100000, 1000000]:
    cap = 16
    while cap * 0.75 < n:
        cap *= 2
    cmp_tree = math.ceil(math.log2(n + 1))
    print(n, cap, int(cap * 0.75), cap * 4, f"{cap * 4 / n:.2f}",
          f"{n / cap * 100:.1f}%", cmp_tree, n * cmp_tree, n * (n - 1) // 2)

for name, node, bucket in [("HashSet", 32, 4 / 0.75),
                           ("LinkedHashSet", 40, 4 / 0.75),
                           ("TreeSet", 40, 0)]:   # TreeSet 无桶数组
    print(name, f"{node + bucket:.2f}")
print("HashSet<Long>", f"{32 + 4 / 0.75 + 24:.2f}")

cap, moved = 16, 0
while cap * 0.75 < 100000:
    moved += int(cap * 0.75)
    cap *= 2
print("rehash moved", moved, f"{moved / 100000:.3f}")

for k in [64, 200]:
    print("EnumSet bits bytes", k, math.ceil(k / 64) * 8)

n, p = 1000000, 0.01
m = -n * math.log(p) / (math.log(2) ** 2)
print("bloom bits", round(m), "MiB", f"{m / 8 / 1024 / 1024:.3f}",
      "bits/elem", f"{m / n:.3f}", "k", f"{m / n * math.log(2):.3f}")
```

**边界条件与反例**

- 反例：`hashCode` 恒返回常量的元素类，`HashSet` 功能完全正确，但所有元素挤在一个桶里，`contains` 退化为线性扫描；单元测试只验正确性测不出这个坑，要靠代码评审或压测暴露。
- 边界：`HashSet` 允许一个 `null`（哈希按 0 处理），`TreeSet` 无比较器时不允许，`EnumSet`、`Set.of`、`Set.copyOf` 都不允许——迁移实现类时先核对 `null` 口径，否则上线才抛异常。
- 易错点：用 `Set` 去重后又按原 `List` 下标回查位置，顺序已丢；要“去重且知道首次出现位置”应遍历时用 `LinkedHashSet` 记录或用 `Map<元素, 首次下标>`，不要事后猜。

### ③ 延伸知识

- 与布隆过滤器对比：只需判“可能在/一定不在”且允许误判时，布隆过滤器用位数组换内存。按上式估算，100 万元素、误判率 1% 时约需 9,585,058 位 ≈ 1.143 MiB、每元素 9.585 位、约 7 个哈希函数（k≈6.644 取整）；而 `HashSet<Long>` 同规模约 61 MB 量级。代价是不能删除（计数布隆除外）、不能遍历、误判需回源确认，适合缓存穿透防护、海量 ID 预判重，不适合精确去重。
- 与 [HashMap](开发语言/Java/集合/HashMap.md) 的衔接：`HashSet` 的一切性能问题先去 `HashMap` 篇查（扰动、扩容、树化）；需要“元素到次数/首次位置”的映射时直接升级为 `Map`，不要用两个 Set 硬凑。
- 与 [TreeMap与红黑树](开发语言/Java/集合/TreeMap与红黑树.md) 的衔接：`TreeSet` 的范围与导航能力来自 `NavigableMap`；需要按 key 排序又要带 value 时用 `TreeMap`，只要有序集合用 `TreeSet`，不要自己维护“排序 List + HashSet”双结构，两边一致性迟早出问题。
- 生产实践：大批量判重先估 n 再给初始容量，避免扩容停顿与桶数组浪费（上表 100,000 个元素时利用率只有 38.1%，容量跳变点附近最浪费）；并发判重用 `ConcurrentHashMap.newKeySet()`，不要给 `HashSet` 外包一层粗锁还指望高吞吐。
- 延伸方向：不可变集合的内部实现（`Set.of` 的探测式哈希表）、`SequencedSet`（Java 21）统一有序集合 API、以及 Roaring Bitmap 对稠密整数集合的压缩表示，可作为后续专题。

## 7. 面试与自测

- `HashSet`、`LinkedHashSet`、`TreeSet` 各自的遍历顺序是什么？分别由什么机制保证？
- 为什么重写 `equals` 必须重写 `hashCode`？只重写 `equals` 时 `HashSet` 会出什么具体问题？
- `TreeSet` 是靠 `equals` 去重的吗？比较器返回 0 但 `equals` 为 `false` 的两个对象会怎样？
- `EnumSet` 为什么比 `HashSet` 快？它有什么使用限制？
- 自测：写一个可变 `Person` 类（`name` 参与 `equals/hashCode`），先 `add` 进 `HashSet` 再改 `name`，验证 `contains` 与 `remove` 是否还能找到它，并说清原因。
- 100 万个 `Long` ID 用 `HashSet` 判重，大约占多少内存？如果内存不够，有哪些替代方案，各自代价是什么？

### 参考答案

1. `HashSet` 遍历顺序不固定，由哈希桶分布决定，扩容后可能变化；`LinkedHashSet` 是插入顺序，靠哈希表之外的双向链表维护；`TreeSet` 是比较器定出的排序，由红黑树的中序遍历保证。顺序需求必须显式选实现，不能默认 `HashSet` 有序。
2. 因为哈希容器先靠 `hashCode` 定位桶、再靠 `equals` 精确匹配。只重写 `equals` 时，两个逻辑相等的对象哈希值不同，会落到不同桶，`HashSet` 认不出它们相等：`add` 会重复收录、`contains` 返回 `false`，去重彻底失效。铁律是 `equals` 相等则 `hashCode` 必相等，且 `hashCode` 必须用参与 `equals` 的字段计算。
3. 不是。`TreeSet` 只看比较器：比较器返回 0 即视为相等，`add` 会拒绝加入第二个对象，哪怕它们的 `equals` 并不相等。后果是“比较逻辑定义了去重标准”，比较字段少于相等字段时会出现误去重，修法是比较逻辑与相等逻辑用同一组字段。
4. `EnumSet` 用位向量表示集合：枚举常量个数固定，一个 `long` 可表示 64 个值，增删查就是位运算，没有哈希计算也没有树操作，所以更快更省。限制是只能装同一枚举类型的常量，不允许 `null`，且只能通过 `EnumSet.of/allOf/noneOf` 等静态工厂创建。
5. 验证结果：改名后 `contains` 与 `remove` 都找不到该对象。原因是对象进集合时按旧 `name` 的哈希值落桶，改名后哈希值变了，查找按新哈希值去另一个桶找，自然找不到；对象实际还在旧桶里，成了删不掉的脏数据。教训是进 Set 的对象中参与哈希/比较的字段必须不可变。
6. 按压缩指针估算，每元素节点 32 字节 + 桶数组摊还约 5.33 字节 + `Long` 对象约 24 字节，合计约 61.33 字节/元素，100 万个约 61 MB 量级（另有桶容量跳变带来的利用率波动）。替代方案：原始类型集合（如 fastutil `LongOpenHashSet`）省掉节点与装箱，代价是引入第三方库；布隆过滤器在 1% 误判率下约 1.143 MiB，代价是不能删除、不能遍历、误判要回源确认；落盘/外部存储（如 Redis Set）代价是网络往返与运维成本。选型先问是否允许误判、是否需要删除与遍历，再谈内存。

## 8. 关联知识

- `集合框架总览`：全景与选型，本篇是其中 Set 一节的展开。
- `HashMap`：`HashSet` 底层就是 `HashMap`，哈希约定与扩容细节以该篇为准。
- `TreeMap与红黑树`：`TreeSet` 底层是 `TreeMap`，红黑树机制以该篇为准。
- `LinkedHashMap与LRU`：`LinkedHashSet` 的链表保序思想与 `LinkedHashMap` 同源。

## 深化补充一（2026-12-22）

### 基础知识补充

本节算 HashSet 去重的内存与扩容账：去重不是免费的。导入 100 万个用户 ID 去重，HashSet 底层是 HashMap，默认负载因子 0.75，容量需扩到 2 的 21 次方即约 209 万个桶；每个条目节点加键对象开销粗估 50 字节量级，100 万条约 50MB。若 ID 本身是字符串还要另算字符串内存。扩容从 16 一路翻倍到 209 万，历次 rehash 搬运的条目总数约 200 万量级，是最终规模的约 2 倍，预先指定容量可省掉大半搬运。

```mermaid
flowchart TD
    A[一百万个ID去重] --> B{是否预设容量}
    B -->|未预设| C[多次扩容搬运]
    B -->|预设容量| D[一次到位]
    C --> E[耗时与内存峰值更高]
    D --> F[直接去重]
```

### 深化知识

**账一：容量按负载因子反推。** 目标 100 万条、负载因子 0.75，需要桶数至少 100 万除以 0.75 约 133 万，向上取 2 的幂为 2097152。构造时传初始容量约 133 万，内部自动对齐，避免中途扩容。

**账二：扩容搬运总量。** 容量每次翻倍，扩容时搬运已有全部条目：各阶段条目数约 12、24、48 一路到 78 万，几何级数求和约 156 万次搬运，约为最终条目数的 1.6 倍。单次看不大，高频批量任务里是实打实的 CPU。

**反例边界：** 元素很少或规模未知时预设大容量反而浪费内存；预设只适用于已知量级的批量场景。

复算代码（标准库 only）：

```python
import math
need = 1000000 / 0.75
cap = 2 ** math.ceil(math.log2(need))
print('所需桶数至少', round(need), '对齐容量', cap)
total, size = 0, 12
while size < 1000000:
    total += size
    size *= 2
print('扩容搬运总量约', total)
print('条目内存粗估MB', 1000000 * 50 // 1000000)
```

### 延伸知识

- 与[HashMap](开发语言/Java/集合/HashMap.md)衔接：Set 的去重语义就是 Map 的键唯一性。
- 与[ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)对照：一个按 0.75 负载扩容，一个按 1.5 倍扩容，账本结构相同。

### 小技巧与冷知识

- 只判存在不需遍历顺序时 HashSet 最快；要保插入顺序用 LinkedHashSet，多付链表指针。
- 自定义对象入 Set 必须同时重写 equals 与 hashCode，只改一个必出重复。

### 面试与自测（新增1问）

1. HashSet 存 100 万元素为什么建议预设容量？

参考答案：默认从小容量按负载因子 0.75 反复翻倍扩容，每次 rehash 搬运全部已有条目，总搬运约最终规模的 1.6 倍；预设容量按元素数除以 0.75 一次到位，省 CPU 也降内存峰值。
