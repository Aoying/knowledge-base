---
知识点: LinkedHashMap与LRU
层级: 进阶
适用版本: JDK 8+
更新日期: 2026-12-22
关联:
  - HashMap
  - TreeMap与红黑树
  - ArrayList与扩容
标签:
  - Java
  - 集合
  - 缓存
---

# LinkedHashMap与LRU

## 1. 核心概念

- `LinkedHashMap` 继承 [HashMap](开发语言/Java/集合/HashMap.md)，在哈希表之上再维护一条双向链表，记录节点的先后关系。
- 两种顺序模式，由构造参数 `accessOrder` 决定：
  - `false`（默认）：插入顺序，先 put 的在前；重复 put 已有 key 不改变位置。
  - `true`：访问顺序，最近被 `get` / `put` 的挪到链尾，链头就是最久未访问的——LRU 的基础。
- 性能与 HashMap 基本一致，代价是每个节点多两个引用、增删时多维护链表。非线程安全。

## 2. 基础知识

```java
// 插入顺序：输出 a, b, c
Map<String, Integer> ins = new LinkedHashMap<>();
ins.put("a", 1); ins.put("b", 2); ins.put("c", 3);
ins.keySet().forEach(System.out::println);

// 访问顺序：get("a") 后 a 挪到链尾，输出 b, c, a
Map<String, Integer> acc = new LinkedHashMap<>(16, 0.75f, true);
acc.put("a", 1); acc.put("b", 2); acc.put("c", 3);
acc.get("a");
```

下图是访问顺序的移位：get 到 a 后，a 挪到链尾，链头就变成最久未访问的 b。

```mermaid
flowchart LR
    A[put a b c 插入顺序 a b c] --> B[get a]
    B --> C[a 挪到链尾 顺序变 b c a]
    C --> D[链头 b 最久未访问 链尾 a 最新]
```
```java
acc.keySet().forEach(System.out::println);
```

- 需要「按插入顺序遍历」时用它替代 HashMap，成本极低：配置项顺序、表单字段顺序、按添加次序输出的报表都适合。

## 3. 进阶知识

### 钩子方法：HashMap 预留的回调

`HashMap` 的增删流程里埋了三个空方法，`LinkedHashMap` 重写它们维护链表：

| 回调 | 触发时机 | LinkedHashMap 的动作 |
|---|---|---|
| `afterNodeAccess(e)` | get 命中、put 更新已有 key 后 | 访问顺序模式下把节点移到链尾 |
| `afterNodeInsertion(evict)` | 插入新节点后 | 调用 `removeEldestEntry`，返回 true 就删链头 |
| `afterNodeRemoval(e)` | 删除节点后 | 把节点从双向链表摘除 |

- 插入顺序模式下更新已有 key 不触发移位，所以顺序稳定；访问顺序模式下连 `get` 都算结构性修改（见第 6 节坑）。

### 手写 LRU 缓存

```java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LruCache(int capacity) {
        super(16, 0.75f, true); // accessOrder = true
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity; // 超容就淘汰链头（最久未访问）
    }
}
```

- `removeEldestEntry` 只在插入新节点后被调用一次，所以一次 put 最多淘汰一个，逻辑简单可靠。
- 这正是 Redis 的 `allkeys-lru` 想达到的效果，只是 Redis 用采样近似 LRU 换性能，单机版是精确 LRU（Redis 策略详见缓存相关笔记，此处不展开）。

## 4. 原理剖析

- 节点类型 `LinkedHashMap.Entry` 继承 `HashMap.Node`，多 `before`、`after` 两个引用；全表节点串成一条双向链表，`head` 是最旧端，`tail` 是最新端。

下图是双向链表的顺序链：每个节点多 before 和 after 两个引用，head 是最旧端，tail 是最新端。

```mermaid
flowchart LR
    H[head 最旧端] --> A[节点 a]
    A --> B[节点 b]
    B --> C[节点 c]
    C --> T[tail 最新端]
    C --> B
    B --> A
```
- 哈希表部分（桶数组、扰动、扩容、树化）完全复用 HashMap；扩容只搬桶数组，不影响链表顺序。
- 一个细节：`HashMap.TreeNode` 正是继承自 `LinkedHashMap.Entry`，因为树化节点也要能挂进这条顺序链。

## 5. 实战应用

- 本地小缓存：数据量小、单机、无过期时间要求时，LRU 版 LinkedHashMap 是零依赖方案。
- 线程安全处理：本身不安全，多线程下用 `Collections.synchronizedMap` 包一层（粗粒度锁）；并发量大或需要过期、统计、异步刷新，直接上 Caffeine，不要硬扛。
- 防御性使用：作为缓存必须给容量上限；无淘汰策略的 LinkedHashMap 当缓存用等于内存泄漏。

## 6. 疑难杂症

### 场景 1：访问顺序模式下遍历时 get，抛 ConcurrentModificationException

- 原因：accessOrder=true 时 `get` 会把节点移到链尾，属于结构性修改，`modCount` 递增，正在进行的迭代器校验失败。插入顺序模式下 get 则安全。
- 修复：遍历期间不要 get；需要边遍历边查时先复制一份 key 列表。

### 场景 2：LRU 不淘汰，内存一直涨

- 排查顺序：`accessOrder` 是否传了 true（传 false 也能「淘汰」，但淘汰的是最先插入的 FIFO，不是 LRU）；`removeEldestEntry` 是否重写且返回条件正确；是否只 put 不经过插入路径（如批量 putAll 的淘汰按每个新节点逐个判断，没有问题）。

## 7. 常见误区

- 误区：LinkedHashMap 默认就是 LRU。默认是插入顺序，LRU 要构造时第三参传 true 且重写淘汰方法。
- 误区：覆盖已有 key 会刷新它在插入顺序里的位置。不会，只有访问顺序模式才移位。
- 误区：手写 LRU 可以平替专业缓存。它没有过期、并发、统计、穿透保护，只适合简单场景。

## 8. 性能优化

- 链表维护是常数级开销，热点路径上与 HashMap 差距可忽略；真在意时先 profile，不要预先优化。
- 初始容量按预计元素量给，减少扩容，公式与 HashMap 相同：（预计数 / 0.75）+ 1。

## 9. 版本差异

- 机制自 JDK 1.4 引入后基本稳定，无显著版本差异；JDK 8 起可直接用 HashMap 的函数式 API（`computeIfAbsent` 等），访问顺序模式下它们同样触发节点移位。

## 实战案例

### 案例一：访问顺序下遍历时 get，抛 ConcurrentModificationException

- **现象**：一张 accessOrder=true 的 LinkedHashMap，正在遍历它时顺手调了一次 get，迭代器立刻抛 ConcurrentModificationException。
- **排查**：访问顺序模式下 get 会把节点移到链尾，属于结构性修改，modCount 递增，正在进行的迭代器校验失败（原文第 6 节场景 1）。插入顺序模式下 get 不移位，遍历时 get 安全（原文同节），所以同样的代码在默认构造的表上跑得好好的，一换成访问顺序就炸。根子在“读也是写”：访问顺序下只有 get() 会把节点挪到链尾，containsKey 和 getOrDefault 内部直接调 getNode、不经过刷新顺序的钩子，查了等于没查（引自原文小技巧节）；get 命中会改链表、递增 modCount（引自原文小技巧节）。
- **结论**：遍历期间不要 get；需要边遍历边查时先复制一份 key 列表（原文第 6 节场景 1）。想“摸一下”某个 key 让它变新就用 get，想“判断有没有”就用 containsKey，两个意图别用同一个方法混着办（引自原文小技巧节）。取“最久未访问的那一项”时直接取迭代器的第一个元素，别用 map.get(key)——后者会把这个刚要淘汰的节点又挪到链尾，查一次就把它“救活”了（引自原文小技巧节）。

### 案例二：LRU 不淘汰，内存一直涨

- **现象**：按原文第 3 节手写了一个 LRU 缓存，容量设了 3，跑了一阵发现内存一直涨，最久未访问的元素始终没有被淘汰。
- **排查**：排查顺序是 accessOrder 是否传了 true、removeEldestEntry 是否重写且返回条件正确、是否只 put 不经过插入路径（原文第 6 节场景 2）。最常见的错是第一步：默认是插入顺序，LRU 要构造时第三参传 true 且重写淘汰方法（原文第 7 节）；传 false 也能“淘汰”，但淘汰的是最先插入的 FIFO，不是 LRU（原文第 6 节场景 2）。淘汰只在插入新 key 时触发，更新已有 key 不会淘汰：removeEldestEntry 只在 afterNodeInsertion 里被调用，put 已有 key、哪怕 size 早已超容，也不会触发任何淘汰（引自原文小技巧节）。
- **结论**：对照原文第 10 节第 4 题的手推验证修完后的行为：容量 3，put 1、2、3 → 顺序 [1, 2, 3]；get 1 → 1 挪到链尾 → [2, 3, 1]；put 4 → 超容，淘汰链头 2 → 最终内容 [3, 1, 4]，链头 3 最久未访问、链尾 4 最新。手推的三步都对上，才算 LRU 真的在工作。另有两条同根的规矩：作为缓存必须给容量上限，无淘汰策略的 LinkedHashMap 当缓存用等于内存泄漏（原文第 5 节）；手写 LRU 没有过期、并发、统计、穿透保护，只适合简单场景，并发量大或需要过期直接上 Caffeine（原文第 5 节、第 7 节）。

## 小技巧与冷知识

【小技巧】想“摸一下”某个 key 让它变新，别用 `containsKey` 或 `getOrDefault`：访问顺序下只有 `get()` 会把节点挪到链尾，`containsKey` 和 `getOrDefault` 内部直接调 `getNode`、不经过刷新顺序的钩子，查了等于没查。判断“有没有”用 `containsKey`、想“刷新访问时间”用 `get`，两个意图别用同一个方法混着办，缓存里“查一下在不在”顺手把热度刷掉是最常见的误用。

【小技巧】`put` 已有 key 也算一次访问：访问顺序模式下更新已有 key 的值，节点同样会被挪到链尾——`putVal` 里找到旧节点后会调刷新顺序的钩子。想显式“touch”某个 key 又不想读它的值时，`put(key, 同样的值)` 就能把它变新；反过来，别以为“只改值不算访问”，覆盖写一样会打乱淘汰顺序。

【小技巧】淘汰只在插入新 key 时触发，更新已有 key 不会淘汰：`removeEldestEntry` 只在 `afterNodeInsertion` 里被调用，`put` 已有 key、哪怕 size 早已超容，也不会触发任何淘汰。超容状态只能由“插入一个新 key”终结——一次插入最多淘汰一个，所以批量 `putAll` 插 10 个新 key 可能连续淘汰 10 个，别指望一次 put 把账算清。

【小技巧】想拿“最久未访问的那一项”，直接取迭代器的第一个元素：访问顺序下链头就是最久未访问的，`map.entrySet().iterator().next()` 拿到的就是它，不用自己再维护时间戳。取的时候用 `entry.getValue()` 读值，别用 `map.get(key)`——后者会把这个刚要淘汰的节点又挪到链尾，查一次就把它“救活”了。

【小技巧】`removeEldestEntry` 里可以顺手做淘汰的收尾工作：参数 `eldest` 就是即将被删的那个节点，需要关连接、记淘汰日志、回写脏数据时，在返回 true 之前用它把事办了，别等事后去日志里反推“刚才删了谁”。但别在里面再 `put`/`get` 同一个 map——淘汰钩子正跑在插入流程中间，重入会把链表和 `modCount` 搅乱。

【小技巧】容量为 0 的 LRU 缓存永远是空的：`removeEldestEntry` 的判断是 `size() > capacity`，capacity 传 0 时每插入一个新节点、size 变成 1 就立即触发淘汰，刚插进去的那个就是链头、马上被删掉。容量至少从 1 开始才有意义；想表达“禁用缓存”就直接别建这个对象，别拿 capacity=0 当开关。

【小技巧】给 LRU 加过期时间时，从链头开始扫最便宜：访问顺序下链头是最旧的，过期项一定集中在链头一侧。定时清理时从 `iterator().next()` 开始往后删，遇到第一个未过期的就停——不用全表扫描。`removeEldestEntry` 只看 size 不看时间，过期逻辑要自己补，这条“从最旧端扫、见新即停”是手写过期缓存最省的写法。

【小技巧】`accessOrder` 只能在构造时定，之后改不了：构造参数第三个 `true/false` 一旦传进去，这张表的顺序模式就定死了，没有 setter 能切换。想把一张插入顺序的表改成 LRU，只能新建一张访问顺序的表再 `putAll` 拷过去；建表之前先问一句“以后要不要按访问时间淘汰”，省得上线后再返工。

【小技巧】`get` 返回 null 时分不清“键不存在”还是“值就是 null”：LinkedHashMap 允许 null 值，缓存里 `get` 到 null 可能是没命中、也可能是命中了一个 null 值。区分要用 `containsKey`，但注意它不刷新访问顺序——“先 containsKey 判存在、再 get 取值”会查两次桶，热 key 上这点开销可以接受，别为了省一次查找把 null 值和缺失混成一回事。

【小技巧】访问顺序模式下 `get` 是写操作，别把它当纯读用：`get` 命中会改链表、递增 `modCount`，`Collections.synchronizedMap` 包一层后，读多写少的场景锁竞争比 HashMap 更重。并发量一上来就别硬扛手写 LRU，直接上 Caffeine；单机小缓存也要注意，遍历时同样要手动加同步块，包装器只锁单个方法调用。

【冷知识】Android 的 `LruCache` 就是基于 LinkedHashMap 实现的：`android.util.LruCache` 内部用 `LinkedHashMap(0, 0.75f, true)`，重写 `removeEldestEntry`、按 `sizeOf()` 统计的字节数而不是条数来淘汰。手机端图片缓存这套写法用了十几年——手写 LRU 不是玩具，Android 官方缓存就是这么搭出来的。

【冷知识】Guava Cache、Caffeine 的淘汰是近似 LRU，不是精确 LRU：它们用采样加访问频率加权来挑淘汰对象，换取高并发下的性能；手写 LinkedHashMap 的淘汰是精确的——链头一定是全局最久未访问的那一个。数据量小、单机、要求淘汰结果可预测时，精确 LRU 反而更简单可控；上了规模再换近似算法，是“先精确后近似”，不是“手写不如库”。

【冷知识】LinkedHashMap 是 JDK 里唯一内置“访问即重排”的 Map：HashMap、TreeMap、EnumMap、ConcurrentHashMap 都没有 accessOrder 这个概念，顺序要么是哈希桶顺序、要么是 key 的值排序、要么干脆无序。想用标准库实现“最近最少使用”，LinkedHashMap 是唯一不用自己维护链表的选择——这也是它在 JDK 集合里不可替代的一点。

## 10. 面试与自测

- LinkedHashMap 怎么实现顺序？两种顺序模式的区别？
- `removeEldestEntry` 在什么时候被调用？为什么一次 put 最多淘汰一个？
- 访问顺序模式下 get 为什么算结构性修改？会引发什么异常？
- 手写一个容量 3 的 LRU，依次 put 1、2、3、get 1、put 4，手推最终内容与顺序。
- 它和 [TreeMap](开发语言/Java/集合/TreeMap与红黑树.md) 都能「有序」，排序依据有什么本质区别？

### 参考答案

1. 顺序实现：节点 LinkedHashMap.Entry 继承 HashMap.Node，多 before、after 两个引用，全表节点串成一条双向链表（head 最旧端、tail 最新端）；哈希表部分完全复用 HashMap。两种模式由 accessOrder 决定：false（默认）插入顺序，重复 put 已有 key 不改变位置；true 访问顺序，最近被 get/put 的挪到链尾，链头就是最久未访问的。
2. removeEldestEntry 在插入新节点后被调用（afterNodeInsertion 回调），且一次插入只调用一次，所以一次 put 最多淘汰一个；返回 true 就删链头。LRU 写法：accessOrder = true + 重写该方法为 size() > capacity。
3. 访问顺序模式下 get 会把节点移到链尾，属于结构性修改，modCount 递增；正在进行的迭代器校验失败，抛 ConcurrentModificationException。插入顺序模式下 get 不移位，遍历时 get 安全。修复：遍历期间不要 get，需要边遍历边查时先复制一份 key 列表。
4. 手推：容量 3，put 1、2、3 → 顺序 [1, 2, 3]；get 1 → 1 挪到链尾 → [2, 3, 1]；put 4 → 超容，淘汰链头 2 → 最终内容 [3, 1, 4]，链头 3 最久未访问、链尾 4 最新。

下图是容量 3 的 LRU 手推全过程：先插满，再摸 1 变新，最后插 4 淘汰链头 2。

```mermaid
flowchart TD
    A[put 1 2 3 顺序 1 2 3] --> B[get 1 挪到链尾]
    B --> C[顺序变 2 3 1]
    C --> D[put 4 超容]
    D --> E[淘汰链头 2]
    E --> F[最终内容 3 1 4]
```
5. 本质区别：TreeMap 按 key 的值排序（自然顺序 Comparable 或构造时 Comparator），顺序与插入/访问无关；LinkedHashMap 按插入顺序或访问顺序排列，与 key 本身的大小无关。只要顺序不要范围查询用 LinkedHashMap；需要按值排序、范围查询用 TreeMap。

## 11. 关联知识

### 前置知识

- [HashMap](开发语言/Java/集合/HashMap.md)：父类，桶结构、扩容、树化都看它，原文第 4 节指出哈希表部分完全复用 HashMap；原文第 3 节的三个钩子方法正是 HashMap 增删流程里预留的回调，读前先知道回调埋在哪里。
- [TreeMap与红黑树](开发语言/Java/集合/TreeMap与红黑树.md)：按 key 的值排序的有序 Map，与按访问/插入顺序是两种思路，原文第 10 节第 5 题以此设问；读前先分清“按值排序”与“按访问排序”。
- [ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)：fail-fast 的 modCount 机制同源，原文第 6 节场景 1 的 ConcurrentModificationException 正是这套机制在起作用；读前先知道迭代器校验的原理。

- [HashMap](开发语言/Java/集合/HashMap.md)：父类，桶结构、扩容、树化都看它。
- [TreeMap与红黑树](开发语言/Java/集合/TreeMap与红黑树.md)：按 key 值排序的有序 Map，与按访问/插入顺序是两种思路。
- [ArrayList与扩容](开发语言/Java/集合/ArrayList与扩容.md)：fail-fast 的 modCount 机制同源。

## 深化补充（2026-12-21）

前文讲了访问顺序、淘汰钩子与手写 LRU，本节补命中率账：精确 LRU 在顺序扫描面前会整表失效，失效方式可以算出来。

### 基础知识补充

LRU 的假设是最近用过的还会再用。顺序扫描恰好反着来：一批只用一次的数据依次流过缓存，每个都把最久未访问的热数据挤出去，扫完一轮热数据全没了，这叫扫描污染。

- 热数据是反复访问的少数键，扫描数据是只访问一次的大量键，如全表导出、批量对账。
- 容量固定时，扫描长度只要超过容量，缓存内容就被扫描数据完全接管。
- 更隐蔽的是循环访问：工作集略大于容量时按固定顺序反复访问，每次访问的恰好是刚被淘汰的那个，命中率直接归零。

### 深化知识

用确定性访问序列实测。容量 100，热键 50 个每轮按顺序访问一遍，轮间插入 60 个只访问一次的扫描键，共 10 轮；对照组只有热键访问。程序实数结果：

| 访问模式 | 总访问 | 命中 | 命中率 |
|---|---:|---:|---:|
| 只有热键 | 500 | 450 | 90% |
| 热键加扫描 | 1100 | 0 | 0% |

只有热键时首轮 50 次未命中是冷启动，之后全命中。加入扫描后命中率归零的原因是双重的：60 个扫描键先挤掉 10 个最旧热键，下一轮顺序访问热键时，第一个未命中插入又挤掉下一个正要访问的热键，整轮连锁未命中。这就是循环访问略超容量时的经典抖动。反例与易错点：访问顺序随机时 LRU 表现好得多，归零是顺序访问加工作集超容的极端情形；但批量任务、报表导出恰恰是顺序访问，ao 的 Java 服务里缓存被批处理冲掉、批处理后接口延迟尖刺，根源常在这里。

复算代码（标准库 only，访问序列为明示构造，命中数为程序实数）：

```python
from collections import OrderedDict

def lru_hits(trace, cap):
    cache = OrderedDict()
    hits = 0
    for key in trace:
        if key in cache:
            hits += 1
            cache.move_to_end(key)
        else:
            cache[key] = 1
            if len(cache) > cap:
                cache.popitem(last=False)
    return hits, len(trace)

hot_only = [k for _ in range(10) for k in range(50)]
with_scan = []
for r in range(10):
    with_scan += list(range(50))
    with_scan += list(range(10000 + r * 60, 10000 + (r + 1) * 60))
print('只有热键', lru_hits(hot_only, 100))
print('热键加扫描', lru_hits(with_scan, 100))
```

### 延伸知识

治扫描污染有三条路线。一是准入策略：新键先不直接进主缓存，第二次被访问才准入，只访问一次的扫描键永远进不来，Caffeine 的频率草图准入就是这个思路。二是分段 LRU：缓存切成试用段和保护段，新键只在试用段里淘汰，熬过试用才进保护段，扫描最多冲掉试用段。三是业务隔离：批处理走独立缓存或干脆不走缓存，别让一次性数据和在线热数据抢容量。并发与过期需求上来后直接用 Caffeine 的判断不变，见前文；底层桶结构见 [HashMap](开发语言/Java/集合/HashMap.md)。

### 小技巧与冷知识

- 小技巧：缓存命中率在批处理时段规律性塌陷，先查是不是扫描污染，再查容量够不够，两者的修法完全不同。
- 冷知识：循环访问工作集只要比容量多一个，LRU 命中率就能归零，而随机淘汰在这种模式下反而有可观命中，精确不等于最优。
- 小技巧：给手写 LRU 加最简准入只需一个小幽灵队列记最近被淘汰的键，再次访问到幽灵键才正式入缓存，几十行代码挡住大部分扫描。

### 面试与自测（新增1问配答案）

问：容量 100 的 LRU，50 个热键反复顺序访问命中率 90%，每轮插入 60 个只访问一次的扫描键后命中率为什么归零？怎么治？

答：扫描键挤掉最旧热键后，下一轮顺序访问时每次未命中插入又挤掉下一个正要访问的热键，连锁未命中，10 轮 1100 次访问 0 命中。治法是准入策略或分段 LRU 让一次性数据进不了主缓存，或批处理与在线缓存隔离。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从书桌切入：桌上只放3本书，拿哪本就把哪本挪到手边，新书来时把最久没碰的塞回书架，这就是LRU淘汰。LinkedHashMap用双向链表记访问顺序，哈希表管查找。类比逐步走容量3：放A、B、C，访问A后顺序变B、C、A，再放D淘汰最久未用的B。查找与挪位都是常数时间。

```mermaid
flowchart TD
    A[容量3放ABC] --> B[访问A挪到尾部]
    B[访问A挪到尾部] --> C[顺序变为BCA]
    C[顺序变为BCA] --> D[新放D]
    D[新放D] --> E[淘汰最久未用B]
```

### 深化知识

**定量账：** 容量1000的LRU每操作常数时间，内存约每条目几十字节链表指针开销，换来命中率提升；工作集2000而容量1000时命中率可能崩到接近0，容量要覆盖工作集。**边界：** 扫描型访问会冲垮LRU，一次全表扫描把热数据全挤出，可用分段或LFU缓解。**反例：** 只按插入顺序淘汰是FIFO不是LRU，访问不更新顺序就答错。**易错：** Java中需开启accessOrder并重写removeEldestEntry才成LRU。

复算代码（标准库 only）：

```python
from collections import OrderedDict
c=OrderedDict()
for k in 'ABC': c[k]=1
c.move_to_end('A')
c['D']=1; c.popitem(last=False)
print(list(c.keys()))
```

### 延伸知识

- 与[对象池](开发语言/Java/设计模式/对象池.md)衔接：缓存与池都管容量与淘汰。
- 与[字典树Trie](计算机基础/算法/字典树Trie.md)衔接：同为空间换时间的结构。

### 小技巧与冷知识

- accessOrder不打开，LinkedHashMap只是插入序。
- 容量先估工作集，装不下命中率会雪崩。

### 面试与自测（新增1问）

1. LRU与FIFO淘汰区别是什么？

参考答案：LRU按最近访问时间淘汰，访问会刷新顺序；FIFO只按插入顺序，访问不影响。

## 深化补充二（2026-12-22）
### 基础知识补充
本节分清过期与淘汰两条删除线。生活案例像冰箱管理：牛奶放久了要扔是过期，冰箱塞满了要腾地方是淘汰，两条规则同时生效。逐步算容量 3 的缓存依次放 A、B、C：第一步 A 设置 10 秒过期，10 秒后即使容量没满 A 也被删；第二步容量满时放 D，淘汰最久未访问的条目，哪怕它离过期还远；第三步访问会刷新 LRU 顺序但不刷新过期时间，除非显式续期。把两条线混为一谈，就会出现热数据被过期误删、冷数据占位不走的怪象。
```mermaid
flowchart TD
    A[条目带过期时间]
    B[容量满触发淘汰]
    C[访问刷新淘汰顺序]
    D[过期不因访问续命]
    A --> B
    B --> C
    C --> D
```
### 深化知识
定量账：容量 1000、每条过期 60 秒、写入速率每秒 100 条时，稳态条目数约 6000 远超容量，淘汰先于过期触发，过期设置形同虚设；写入每秒 10 条时稳态约 600 条，过期先触发。边界：惰性删除只在访问时检查过期，冷数据过期后仍占容量直到被淘汰或被扫到。反例易错点：以为设了过期就不用管容量，或以为 LRU 会自动清掉过期条目，两条线要分别监控命中率与过期率。
```python
for rate in (100, 10):
    print(rate, rate * 60)
```
复算输出 写入每秒 100 条稳态 6000 条，每秒 10 条稳态 600 条，与手算一致。
### 延伸知识
- [Redis-持久化与淘汰策略](数据库/Redis/Redis-持久化与淘汰策略.md)：过期与淘汰在 Redis 里是两套机制。
- [集合框架总览](开发语言/Java/集合/集合框架总览.md)：LinkedHashMap 在集合家族中的位置。
### 小技巧与冷知识
- 估缓存容量先算写入速率乘过期时间，再与容量比大小。
- 热数据被误删先查过期设置，冷数据占位先查淘汰策略。
### 面试与自测
问题：缓存的过期与淘汰有什么区别？
**参考答案：** 过期按时间删除，与容量无关；淘汰在容量满时按策略如 LRU 删条目，与时间无关。访问刷新 LRU 顺序但不自动续期，两条线要分别设计与监控。
