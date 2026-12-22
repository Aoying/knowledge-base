---
知识点: TreeMap与红黑树
层级: 进阶
适用版本: JDK 8+
更新日期: 2026-12-22
关联:
  - HashMap
  - LinkedHashMap与LRU
标签:
  - Java
  - 集合
  - 数据结构
---

# TreeMap与红黑树

## 1. 核心概念

- `TreeMap` 是基于红黑树的有序 `Map`，实现 `NavigableMap`：所有 key 按序排列，遍历即有序。
- 排序依据二选一：key 的自然顺序（key 实现 `Comparable`），或构造时传入的 `Comparator`，后者优先。
- `put` / `get` / `remove` 都是 O(log n)，没有 [HashMap](开发语言/Java/集合/HashMap.md) 的 O(1)，换来的是顺序与范围查询能力。
- 非线程安全；自然顺序下不允许 `null` key（比较时会抛 `NullPointerException`）。

## 2. 基础知识

```java
TreeMap<Integer, String> map = new TreeMap<>();
map.put(30, "c"); map.put(10, "a"); map.put(20, "b");
map.keySet();            // 10, 20, 30，与插入顺序无关
```

下图是按 30、10、20 的顺序 put 进去后的有序树：遍历即 10、20、30，与插入顺序无关。

```mermaid
flowchart TD
    R[20 根] --> L[10 左子树]
    R --> RR[30 右子树]
    F[按序遍历得 10 20 30] --> G[floorKey 25 得 20]
    G --> H[ceilingKey 25 得 30]
    H --> I[higherKey 20 得 30]
    I --> J[firstKey 10 lastKey 30]
```
map.firstKey();          // 10
map.lastKey();           // 30
map.floorKey(25);        // ≤25 的最大 key：20
map.ceilingKey(25);      // ≥25 的最小 key：30
```java
map.higherKey(20);       // 严格大于 20：30
map.pollFirstEntry();    // 弹出最小键值对
```

### 范围视图（活视图，不是拷贝）

```java
map.subMap(10, 25);      // [10, 25) 区间的视图
map.headMap(20);         // <20 的视图
map.tailMap(20);         // ≥20 的视图
map.descendingMap();     // 逆序视图
```

- 视图与原 map 双向联动：改视图影响原 map，反之亦然。
- 向视图里 put 区间外的 key 抛 `IllegalArgumentException`，这是最常见的范围视图坑。

## 3. 进阶知识

### Comparator 与 equals 一致性

- TreeMap 判断「同一个 key」只看比较结果是否为 0，**不看 equals**。

下图是按长度比较时的覆盖事故：ab 与 cd 长度相同，比较结果为 0，就被当成同一个 key。

```mermaid
flowchart TD
    A[put ab 长度 2] --> B[put cd 长度 2]
    B --> C[比较结果为 0]
    C --> D[视为同一 key 覆盖为 2]
    D --> E[key 仍是 ab size 仍为 1]
```
- 《Map》接口建议比较与 equals 保持一致，但不强制。不一致时的典型事故：

```java
// 按字符串长度比较：长度相同即视为同一 key
TreeMap<String, Integer> m = new TreeMap<>(Comparator.comparingInt(String::length));
m.put("ab", 1);
m.put("cd", 2);   // 比较结果 0，被当成同一 key，覆盖为 2，且 key 仍是 "ab"
```

- 另两个比较器坑：比较逻辑用了可变字段，put 之后字段变化，树的有序性被破坏，后续 get/remove 按新值找旧节点会失败；比较器不满足传递性（a<b、b<c、c<a），树结构会被悄悄插乱且不报任何异常，只在查不到数据时暴露。

## 4. 原理剖析

### 红黑树的五条性质

1. 节点非红即黑；
2. 根节点黑色；
3. 叶子（NIL 空节点）黑色；
4. 红节点的两个子节点都是黑（红不能相邻）；
5. 任一节点到其所有叶子路径的黑节点数相同。

- 由 4、5 推出：最长路径（红黑交替）不超过最短路径（全黑）的 2 倍，树高 ≤ 2·log(n+1)，所以增删查稳定 O(log n)，不会退化成链表。
- 它是「近似平衡」而非严格平衡：比 AVL 树旋转次数少，插入删除更便宜，适合写多读多的通用容器——这也是 HashMap 冲突树化、以及各类语言有序容器普遍选红黑树的原因。

### 实现要点

- 节点 `Entry` 含 `key`、`value`、`left`、`right`、`parent`、`color` 五个字段，父引用让插入后回溯修复（变色 + 左右旋）不需要栈。

下图是红黑树节点的五个字段：key、value、左右子节点、父节点与颜色。

```mermaid
classDiagram
    class Entry {
        Object key
        Object value
        Entry left
        Entry right
        Entry parent
        boolean color
    }
    Entry --> Entry : left 左子节点
    Entry --> Entry : right 右子节点
    Entry --> Entry : parent 父节点
```
- 插入新节点默认涂红（对性质 5 无影响），再按叔叔节点颜色分情况修复；删除修复更复杂，是源码里最长的一段。
- 注意区分：HashMap 树化用的 `TreeNode` 是另一套独立实现，只是同为红黑树思想，不要混为一谈（`TreeNode` 继承自 [LinkedHashMap](开发语言/Java/集合/LinkedHashMap与LRU.md) 的 Entry）。

## 5. 实战应用

- 典型场景：按时间/价格/分数的区间统计、排行榜取 Top N 前后邻居、需要 floor/ceiling 语义的配置分段（如按分值查档位）。
- 选型对比：只要顺序不要范围查询，用 [LinkedHashMap与LRU](开发语言/Java/集合/LinkedHashMap与LRU.md)（顺序是插入/访问序）；key 无序且量大，用 HashMap；并发有序需求用 `ConcurrentSkipListMap`（跳表实现，弱一致）。
- 构造带比较器的 TreeMap 后，比较器就是这份数据的「身份定义」，序列化、跨服务传递时要把比较规则一并说清。

## 6. 疑难杂症

### 场景 1：put 进去却 get 不到

- 排查：key 是否可变且比较字段被改过；比较器是否对两个不同 key 返回了 0；自然顺序的 key 类 `compareTo` 是否与预期一致（如大小写、数值类型混用）。
- 定位手法：同一数据灌进 HashMap 能 get 到、TreeMap 不能，问题必在比较逻辑。

### 场景 2：遍历顺序「差不多对」但个别元素乱序

- 多半是比较器不满足传递性或全序要求（如只比了高位字段、浮点数直接相减溢出）。整数比较用 `Integer.compare`，不要写 `a - b`。

## 7. 常见误区

- 误区：TreeMap 是 HashMap 的有序版平替。复杂度从 O(1) 变 O(log n)，无序场景白白变慢。
- 误区：subMap 是拷贝。实为活视图，改动互相影响，且有区间准入限制。
- 误区：比较器返回 0 只是「相等」。在 TreeMap 里它就是同一 key，会覆盖。

## 8. 性能优化

- 大数据量下 get 的常数比 HashMap 大一个量级；读热点且不需要顺序时别硬用 TreeMap。
- 范围查询用视图或 `floorKey` 等导航方法，不要全表遍历过滤。

## 9. 版本差异

- `NavigableMap` 的 floor/ceiling/poll 等方法自 JDK 6 引入后稳定；JDK 8 起可配合函数式 API 使用，无结构变化。

## 实战案例

### 案例一：按长度比较的 TreeMap，“ab” 与 “cd” 只剩一个

- **现象**：按字符串长度比较的 TreeMap，先 put “ab” 再 put “cd”，最后 map 里只剩一个键值对，key 还是 “ab”。
- **排查**：TreeMap 判断“同一个 key”只看比较结果是否为 0，不看 equals（原文第 3 节）。复现代码就是原文第 3 节的例子：

```java
// 按字符串长度比较：长度相同即视为同一 key
TreeMap<String, Integer> m = new TreeMap<>(Comparator.comparingInt(String::length));
m.put("ab", 1);
m.put("cd", 2);   // 比较结果 0，被当成同一 key，覆盖为 2，且 key 仍是 "ab"
```

对照原文第 10 节参考答案第 6 条：复现后 size 仍为 1，key 仍是“ab”，后 put 的值 2 覆盖了前一个的值 1。根子不在 put 的顺序，在比较器把“长度相同”等同于“同一个 key”。
- **结论**：多级排序用 `Comparator.comparing(...).thenComparing(...)` 链起来，先比主字段、再比次字段（长度相同比字典序），比较结果为 0 才真正意味着“同一个 key”（引自原文小技巧节）。修复后“ab”与“cd”共存、size 为 2（原文第 10 节参考答案第 6 条的验证要点）。另两个同根的坑要一起避开：比较逻辑用了可变字段，put 之后字段变化会破坏树的有序性；比较器不满足传递性会悄悄插乱树结构且不报任何异常（原文第 3 节）。

### 案例二：往 subMap 视图里 put 区间外的 key，直接抛异常

- **现象**：取了 `map.subMap(10, 25)` 的视图，往视图里 put 一个 key 为 30 的元素，程序抛 `IllegalArgumentException`。
- **排查**：subMap/headMap/tailMap/descendingMap 都是活视图，不是拷贝，改视图影响原 map，反之亦然；但视图写入有区间准入限制——向视图里 put 区间外的 key 抛 `IllegalArgumentException`（原文第 2 节）。边界本身也容易算错：`subMap(10, 25)` 默认左闭右开，取的是 [10, 25)，25 本身不在区间里；想含 25 得写四参数版 `subMap(10, true, 25, true)`（引自原文小技巧节）。所以 30 不在 [10, 25) 内，25 同样不在，put 两者都会被视图挡住。
- **结论**：往视图里写之前先确认 key 落在区间内，越界的写操作改走原 map；区间边界含不含先把四个布尔参数想清楚，别靠“试一次看结果”定边界（引自原文小技巧节）。视图的正确用法是区间统计、批量删除这类“在区间里动”的操作，越界的写操作改走原 map。

## 小技巧与冷知识

【小技巧】多级排序用 `Comparator.comparing(...).thenComparing(...)` 链起来，别只比一个字段：只比高位字段（比如只比分数）时，分数相同的不同 key 比较结果是 0，会被当成同一个 key 覆盖掉。链式比较器先比主字段、再比次字段（分数相同比学号），比较结果为 0 才真正意味着“同一个 key”；比较器写几级，取决于“几个字段合起来才能唯一区分一个 key”。

【小技巧】比较浮点数别用减法，用 `Double.compare`：`a - b` 在 double 上会丢精度、还可能溢出成无穷大，NaN 参与减法结果还是 NaN，比较直接乱掉。`Double.compare` 对 NaN 有明确定义——NaN 比任何数都大、两个 NaN 视为相等（比较结果为 0，即同一 key）；比较器里遇到浮点字段，先问一句“NaN 该排哪”，别让它悄悄混进树里。

【小技巧】`floorKey` / `ceilingKey` 查不到时返回 null，不是抛异常：按分值查档位、按时间查最近一次配置时，查不到就是“没有更小/更大的 key”，返回 null 是正常结果。拿到返回值先判 null 再用，别直接解包或调方法；“找不到”在导航方法里是返回值语义，不像 `firstKey` 那样抛异常，两类方法的空处理方式不一样。

【小技巧】取 Top N 别全表排序，用 `descendingMap` 迭代取前 N 个：排行榜取前 10 名时，`map.descendingMap().entrySet()` 从最大往下走，数够 10 个就停，复杂度是 O(N log n) 级别而不是全表遍历加排序。反过来从最小取前 N 个直接正序迭代就行；“取一端的前几名”是 TreeMap 的主场，全表遍历过滤是把它当 HashMap 用。

【小技巧】`subMap(from, to)` 默认左闭右开，右端点想含进来要用四参数版：`subMap(10, 25)` 取的是 [10, 25)，25 本身不在区间里；想含 25 得写 `subMap(10, true, 25, true)`。区间边界含不含是范围查询最常见的差一错误，写视图时先把四个布尔参数想清楚——`headMap(to, true)`、`tailMap(from, false)` 同理，别靠“试一次看结果”定边界。

【小技巧】遍历 TreeMap 时别在循环里调 `map.put` / `remove`，要用迭代器的 `remove()`：增强 for 内部就是迭代器，循环体里直接改 map 会触发 fail-fast 抛 `ConcurrentModificationException`，视图遍历也一样。需要边遍历边删时显式拿 `Iterator`、调 `it.remove()`；需要边遍历边加时先收集到临时集合，遍历结束再统一 put——“遍历中改结构”是所有集合的通病，TreeMap 也不例外。

【小技巧】自定义 key 的 `compareTo` 要和 `equals` 保持一致，且比较字段要不可变：比较结果为 0 但 `equals` 为 false 时，`containsKey` 和 `containsValue` 会给出互相矛盾的答案，序列化后重建的 map 也可能“丢”数据。比较字段用 `final` 修饰、put 之后不再改；字段一改，节点在树里的位置就错了，get 按新值找旧节点必然失败——这条和原文比较器坑是同一根子，落点在“字段本身就不能变”。

【小技巧】想支持 null key 时用 `Comparator.nullsFirst` / `nullsLast` 包装：自然顺序下 null key 无法比较直接抛 NPE，但自定义比较器可以显式处理 null——`new TreeMap<>(Comparator.nullsFirst(Comparator.naturalOrder()))` 让 null 排在最前，`nullsLast` 让它排最后。null 的位置是比较器说了算，不是“放不放得进”的问题；不包装就别放 null，别等线上 NPE 再想起这条。

【小技巧】`descendingMap().descendingMap()` 回到的是原 map，不用拷全表建逆序副本：`descendingMap` 返回的是逆序活视图，对它再调一次 `descendingMap`，拿到的就是原顺序的视图本身。想在“正序处理”和“逆序处理”之间来回切时，直接在两个视图间切换；新建一个 `new TreeMap<>(Comparator.reverseOrder())` 再 putAll 全表，是白白多一次 O(n log n) 的拷贝。

【小技巧】多线程下用 TreeMap 要么包 `Collections.synchronizedMap`、要么换 `ConcurrentSkipListMap`：`synchronizedMap` 只锁单个方法调用，遍历时仍需手动 `synchronized (map)` 包住整个循环，否则遍历中途被改照样抛异常。读多写少且要范围查询的有序并发场景，直接用跳表实现的 `ConcurrentSkipListMap`，它和 TreeMap 一样实现 `NavigableMap`，导航方法基本能平替。

【小技巧】空 map 上调 `firstKey` / `lastKey` 抛 `NoSuchElementException`，先判空或用 `firstEntry`：`firstKey` 在没有元素时没有“返回 null”这个选项，只能抛异常；`firstEntry` / `lastEntry` 在空 map 上返回 null。取两端元素前要么先 `isEmpty()`，要么用返回 null 的 Entry 版——“取不到”在 TreeMap 里有抛异常和返回 null 两种风格，用错了就是一次不必要的崩溃。

【冷知识】红黑树最早不叫红黑树：Rudolf Bayer 在 1972 年发明时叫它“对称二叉 B 树”（symmetric binary B-tree），Leonidas Guibas 和 Robert Sedgewick 在 1978 年的论文里把它改名成 red-black tree，红黑只是给节点涂的两种颜色，名字本身没有更深的含义。

【冷知识】`TreeSet` 内部就是一个 `TreeMap`：和 `HashSet` 内部包一个 `HashMap` 一模一样，`TreeSet` 的每个元素在内部 map 里对应一个 value 为固定占位对象 `PRESENT` 的键值对。理解了这层关系就知道 `TreeSet` 的排序、范围查询、比较器坑和 `TreeMap` 是同一套——它只是把 value 藏起来的 TreeMap。

【冷知识】Linux 内核的完全公平调度器（CFS）也用红黑树：内核按每个进程的虚拟运行时间（vruntime）把可运行进程排进一棵红黑树，调度时取最左边的节点（vruntime 最小者）运行。红黑树在这里的价值和 TreeMap 一样——有序、增删查 O(log n)、不需要严格平衡；操作系统调度器和 Java 集合用的是同一种数据结构。

## 10. 面试与自测

- 红黑树五条性质是什么？为什么树高是 O(log n)？
- 为什么通用有序容器选红黑树而不是 AVL 树？
- TreeMap 判断 key 相同看什么？与 equals 不一致会出什么事？
- subMap/headMap 是视图还是拷贝？视图写入有什么限制？
- 自然顺序下为什么不能放 null key？
- 自测：用「按长度比较」的比较器复现 key 被覆盖，再改成长度+字典序两级比较修复。

### 参考答案

1. 五条性质：节点非红即黑；根节点黑色；叶子（NIL 空节点）黑色；红节点的两个子节点都是黑（红不能相邻）；任一节点到其所有叶子路径的黑节点数相同。树高 O(log n)：由红不相邻 + 黑高相同推出最长路径不超过最短路径的 2 倍，树高 ≤ 2·log(n+1)，增删查稳定 O(log n)，不会退化成链表。
2. 红黑树是近似平衡而非严格平衡：比 AVL 树旋转次数少，插入删除更便宜，适合写多读多的通用容器；AVL 严格平衡、读更快但写旋转更多。HashMap 冲突树化、各类语言有序容器普遍选红黑树，都是这个权衡。
3. TreeMap 判断 key 相同只看比较结果是否为 0，不看 equals。不一致的事故：按字符串长度比较时，“ab”与“cd”长度相同即视为同一 key，后 put 的覆盖前一个，且 key 仍是“ab”；另两个坑：比较字段可变会破坏树有序性，比较器不满足传递性会悄悄插乱树结构且不报错。
4. subMap/headMap/tailMap/descendingMap 都是活视图，不是拷贝：改视图影响原 map，反之亦然。视图写入限制：向视图里 put 区间外的 key 抛 IllegalArgumentException。
5. 自然顺序下 null key 无法比较：没有 Comparator 时靠 key 的 Comparable，自然顺序比较 null 会抛 NullPointerException；所以自然顺序下不允许 null key（自定义 Comparator 对 null 有处理时另说）。
6. 自测思路：用“按长度比较”的比较器 put “ab” 再 put “cd”，复现 key 被覆盖（size 仍为 1，key 仍是“ab”）；改成长度 + 字典序两级比较修复。验证要点：修复后“ab”与“cd”共存、size 为 2；同时确认比较器满足传递性，整数比较用 Integer.compare、不要写 a - b。

## 11. 关联知识

### 前置知识

- [HashMap](开发语言/Java/集合/HashMap.md)：无序 O(1) 的对照组，原文第 1 节用它衬出 TreeMap 的 O(log n) 与顺序能力；原文第 4 节指出 HashMap 树化用的 TreeNode 只是同为红黑树思想、与 TreeMap 的 Entry 是另一套独立实现，读前先分清两者。
- [LinkedHashMap与LRU](开发语言/Java/集合/LinkedHashMap与LRU.md)：同样“有序”，一个按 key 的值排序、一个按插入/访问排序，原文第 5 节选型对比以它为界；原文第 4 节指出 HashMap 的 TreeNode 正是继承自 LinkedHashMap.Entry，读前先知道这层继承关系。
- [Queue与Deque](开发语言/Java/集合/Queue与Deque.md)：PriorityQueue 是堆实现的有序队列，与 TreeMap 的全序维护成本不同，原文第 11 节已将其列为关联知识；读前先分清“队头有序”与“全表有序”。

- [HashMap](开发语言/Java/集合/HashMap.md)：无序 O(1) 的对照组；树化思想同源但实现独立。
- [LinkedHashMap与LRU](开发语言/Java/集合/LinkedHashMap与LRU.md)：同样「有序」，一个按值排序，一个按插入/访问排序。
- [Queue与Deque](开发语言/Java/集合/Queue与Deque.md)：`PriorityQueue` 是堆实现的有序队列，与 TreeMap 的全序维护成本不同。

## 深化补充一（2026-12-22）

### 基础知识补充

本节算红黑树的高度账：平衡的代价与收益。生活案例逐步算：100 万个键存 TreeMap，红黑树高度至多约 2 乘 log2 100 万，log2 100 万约 20，高度上界约 40。查找至多比较 40 次。完全平衡的 AVL 高度约 20，查找快一倍量级，但插入删除旋转更频繁。红黑树用高度放宽一倍换插入删除至多常数次旋转，是读多写也多的通用折中。

```mermaid
flowchart TD
    A[有序映射选型] --> B{读写比例}
    B -->|读极多写极少| C[AVL更矮查找快]
    B -->|读写均衡| D[红黑树旋转少]
    D --> E[TreeMap采用]
```

### 深化知识

**账一：高度上界的来历。** 红黑性质保证最长路径至多最短路径两倍，黑高至少 log2 n 加 1 量级，故总高至多 2 倍。100 万键实际高度通常远低于 40 的上界，上界是保险丝不是日常值。

**账二：旋转次数账。** 红黑树插入至多 2 次旋转、删除至多 3 次旋转，变色可沿路径传播但总量对数级。AVL 删除可能沿路径连环旋转。写密集场景红黑树的常数更稳。

**反例边界：** 只需按键查找不需有序时 HashMap 更快；TreeMap 的价值在有序遍历、范围查询与取相邻键，需求没有有序性就别付对数代价。

复算代码（标准库 only）：

```python
import math
n = 1000000
print('log2 n约', round(math.log2(n), 1), '红黑高度上界约', round(2 * math.log2(n + 1)))
print('AVL高度量级约', round(math.log2(n)))
```

### 延伸知识

- 与[集合框架总览](开发语言/Java/集合/集合框架总览.md)衔接：有序与无序集合的选型全景。
- 与[HashMap](开发语言/Java/集合/HashMap.md)衔接：不需要有序时的更快选择。

### 小技巧与冷知识

- 要范围查询才用 TreeMap，只要查找用 HashMap。
- 红黑树高度上界是 2 倍对数，实际通常更矮。

### 面试与自测（新增1问）

1. TreeMap 为什么用红黑树而不是 AVL 树？

参考答案：红黑树平衡要求宽松，插入删除旋转次数少且有常数上界，读写均衡场景综合性能更稳；AVL 更矮但维护成本高。

## 深化补充二（2026-12-22）

### 基础知识补充

本节切入红黑树高度界：最长路径不超过最短路径2倍。类比天平不许太歪：红节点不能相邻，黑高处处相等，于是树高被锁在对数级。概念补齐：五条性质保证任一路径黑节点数相同，红节点只作点缀插入；查找、插入、删除都沿一条根到叶路径加常数次旋转。

```mermaid
flowchart TD
    A[根为黑] --> B[红不相邻]
    B --> C[黑高相等]
    C --> D[高度对数级]
    D --> E[查找稳定]
    E --> F[旋转修复]
```

### 深化知识

**定量账：** n等于1000000时红黑树高至多约2乘log2(n加1)约40，实际常更低；普通二叉搜索树退化成链高1000000，查找差25000倍。**边界反例：** 只需查找不要有序时HashMap常数更快，TreeMap贵在维护顺序；键的比较器与equals不一致会出现查不到的幽灵键。

复算代码（标准库 only）：

```python
import math
n=1000000
print('红黑树高上界约',round(2*math.log2(n+1)))
print('退化链高',n)
print('倍数约',round(n/(2*math.log2(n+1))))
```

### 延伸知识

- 与[B树与B+树](计算机基础/算法/B树与B+树.md)衔接：内存平衡二叉、磁盘多路平衡。
- 与[集合框架总览](开发语言/Java/集合/集合框架总览.md)衔接：有序Map在集合体系的位置。

### 小技巧与冷知识

- TreeMap的subMap是视图，改视图影响原表。
- 旋转只改常数个指针，是平衡修复的手术刀。

### 面试与自测（新增1问）

1. 红黑树为什么能保证对数高度？

参考答案：黑高相等且红不相邻，最长路径至多最短2倍，节点数随高度指数增长。

## 深化补充三（2026-12-22）

### 基础知识补充

本节补 TreeMap 的范围视图与导航。生活案例像按页码排好的档案柜，抽看第 30 到 70 页之前的一段。逐步算：键为 10 到 100 步长 10，subMap(30, 70) 含 30、40、50、60，不含 70，左闭右开；floor(35) 是不超过 35 的最大键 30，ceiling(35) 是不小于 35 的最小键 40。视图是活的：往视图里放 45，原 Map 也多出 45；往视图放范围外的 80 会抛异常。

```mermaid
flowchart LR
    A[有序档案柜] --> B[抽看一段] --> C[左闭右开] --> D[视图是活的]
```

### 深化知识

定量账：定位范围起点是树查找 O(log n)，遍历 k 个键是 O(k)，总成本 O(log n 加 k)；100 万键时 log2 约 20 步定位，取 10 个键约 30 步，而全表扫描是 100 万步。边界条件：视图范围在创建时定死，原 Map 后续增删范围外键不影响视图；迭代中改结构同样触发 fail-fast。易错点：把 subMap 右端当闭区间多算一个；以为视图是拷贝，改视图意外污染原 Map。反例：HashMap 无序，范围查询只能全扫描，这正是选 TreeMap 的理由。

```python
import bisect
keys = list(range(10, 101, 10))
lo = bisect.bisect_left(keys, 30)
hi = bisect.bisect_left(keys, 70)
print("subMap 30 to 70", keys[lo:hi])
print("floor 35", keys[bisect.bisect_right(keys, 35) - 1])
print("ceiling 35", keys[bisect.bisect_left(keys, 35)])
import math
print("locate steps for 1e6", round(math.log2(1000000), 1))
```

### 延伸知识

- [集合框架总览](开发语言/Java/集合/集合框架总览.md)：有序与无序选型。
- [二分查找深篇](计算机基础/算法/二分查找深篇.md)：定位边界的同类逻辑。

### 小技巧与冷知识

- subMap 左闭右开，与 substring、subList 口径一致。
- 视图是活窗口不是拷贝，改动双向可见。

### 面试与自测

问题：TreeMap 范围查询为什么比 HashMap 快？

**参考答案：** 键按序存放在平衡树里，定位起点只需 log n 步，再顺序遍历区间内 k 个键；HashMap 无序，只能全表扫描。
