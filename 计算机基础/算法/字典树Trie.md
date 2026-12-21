---
知识点: 字典树Trie
层级: 进阶
适用版本: 通用
更新日期: 2026-12-21
关联:
  - 数据结构与算法
  - 字符串算法
标签:
  - 计算机基础
  - 原理
  - 实践
---

# 字典树Trie

以 Trie（字典树、前缀树）为主的深篇。主篇 [数据结构与算法](计算机基础/算法/数据结构与算法.md) 只给了提纲（前缀搜索、敏感词过滤）；字符串匹配的另一路 KMP 见 [字符串算法](计算机基础/算法/字符串算法.md)，本篇不重复。

### 前置知识

- [数据结构与算法](计算机基础/算法/数据结构与算法.md)：总纲只给了 Trie 的提纲（前缀搜索、敏感词过滤），本篇是该总纲下的展开，读前先定位 Trie 在数据结构中的位置（引言）。
- [复杂度分析基础](计算机基础/算法/复杂度分析基础.md)：读懂本篇 O(L)、O(L + 结果规模) 等结论所必需（`## 复杂度与代价：和哈希、排序数组比`）。
- [DFS与BFS搜索](计算机基础/算法/DFS与BFS搜索.md)：原文 `autocomplete` 用 DFS 枚举子树里的 is_end 路径，读懂这段代码需要先会 DFS 递归遍历（`## 插入、查询、前缀统计`、`## 自动补全与词频场景`）。

## Trie 是什么

Trie 是一棵字符树：从根到某个节点的路径拼出来的就是一个前缀；节点只存“有没有这个孩子”和“是不是词尾”。

Trie 是一棵字符树，从根到某个节点的路径拼出来的就是一个前缀，公共前缀只存一份：

```mermaid
flowchart TD
    R[根 不存字符 代表空前缀] --> A1[a]
    A1 --> P1[p]
    P1 --> P2[p 词尾 app]
    P2 --> L[l]
    L --> E[e 词尾 apple]
    P1 --> R2[r]
    R2 --> I[i]
    I --> C[c]
    C --> O[o]
    O --> T[t 词尾 apricot]
    R --> B[b]
    B --> A2[a]
    A2 --> N1[n]
    N1 --> A3[a]
    A3 --> N2[n]
    N2 --> A4[a 词尾 banana]
```

- 根节点不存字符，代表空前缀。
- 每个节点两个信息：孩子指针（字符 → 子节点）、is_end（到这里是否正好是一个词）。
- 公共前缀只存一份：apple、app、apricot 前两个字符 a、p 共享同一条链，这是 Trie 省空间的全部来源。

## 插入、查询、前缀统计

插入：沿字符逐层走，没有孩子就新建；走完把最后一个节点标 is_end。查询：沿字符走，走到头且 is_end 才算命中。加一个 count 字段（经过该节点的词数），前缀统计就不用枚举子树，直接读节点 count。

插入、查询、前缀统计都沿字符逐层走，差别只在走到头之后做什么：

```mermaid
flowchart TD
    A[插入 沿字符逐层走 没有孩子就新建] --> A1[走完把最后一个节点标 is_end]
    B[查询 沿字符走] --> B1{走到头且 is_end}
    B1 -->|是| B2[命中]
    B1 -->|否| B3[没命中]
    C[前缀统计 读节点 count 字段] --> C1[经过该节点的词数 不用枚举子树]
    C1 --> C2[例 search ap 是 False ap 只是前缀不是词]
    C2 --> C3[例 count_prefix ap 是 3 count_prefix app 是 2]
```

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.count = 0  # 经过该节点的词数

class Trie:
    def __init__(self):
        self.root = TrieNode()
    def insert(self, word):
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
            node.count += 1
        node.is_end = True
    def search(self, word):
        node = self._walk(word)
        return node is not None and node.is_end
    def starts_with(self, prefix):
        return self._walk(prefix) is not None
    def count_prefix(self, prefix):
        node = self._walk(prefix)
        return node.count if node else 0
    def _walk(self, s):
        node = self.root
        for ch in s:
            node = node.children.get(ch)
            if node is None:
                return None
        return node
    def autocomplete(self, prefix):
        node = self._walk(prefix)
        if node is None:
            return []
        out = []
        def dfs(n, path):
            if n.is_end:
                out.append(path)
            for ch, child in n.children.items():
                dfs(child, path + ch)
        dfs(node, prefix)
        return out

t = Trie()
for w in ["apple", "app", "apricot", "banana"]:
    t.insert(w)
print(t.search("app"))          # True
print(t.search("ap"))           # False
print(t.starts_with("ap"))      # True
print(t.count_prefix("ap"))     # 3
print(t.count_prefix("app"))    # 2
print(t.autocomplete("ap"))     # ['app', 'apple', 'apricot']
print(t.autocomplete("ba"))     # ['banana']
```

### worked 例

词库 `apple、app、apricot、banana`：

- `search("app")` 是 True（app 本身是词），`search("ap")` 是 False（ap 只是前缀，不是词）——is_end 就是干这个的。
- `count_prefix("ap")` 是 3（apple、app、apricot 都经过 ap 节点），`count_prefix("app")` 是 2（只有 apple、app 经过 app 节点，apricot 在第二个 p 后走了 r 分支）。
- `autocomplete("ap")` 从 ap 节点往下枚举所有带 is_end 的路径，得 `['app', 'apple', 'apricot']`。

## 自动补全与词频场景

- 自动补全：定位到前缀节点，DFS 枚举子树里所有 is_end 路径；实际产品里一般截断取前 N 个（按词频排序），不要全量返回。
- 词频统计：count 字段天然就是“以该前缀开头的词数”；要“某个词出现几次”，再给 is_end 节点加一个 end_count，插入重复词时累加。
- 敏感词过滤：把敏感词全插进 Trie，扫描文本时每个位置沿 Trie 走一步，走到 is_end 即命中。一次扫描 O(文本长)，比对每个敏感词各做一次 str.find 快得多；这也是总纲里“敏感词过滤”一行对应的实现。
- 联想输入、IP 路由（按比特前缀匹配）、拼写纠错的候选生成，都是同一套“前缀定位 + 子树枚举”。

## 复杂度与代价：和哈希、排序数组比

| 操作 | Trie | 哈希表 | 排序数组 + 二分 |
| --- | --- | --- | --- |
| 精确查询 | O(L) | 平均 O(1) | O(log N × L) |
| 前缀判断 | O(L) | 不支持 | O(log N × L) |
| 前缀统计 / 补全 | O(L + 结果规模) | 不支持 | O(log N × L + 结果规模) |
| 插入 | O(L) | 平均 O(1) | O(N)（要挪位置） |

L 是词长，N 是词库规模。Trie 的查询代价与词库规模无关，只与词长有关——词库从一万涨到一千万，查一个词还是走 L 步。

代价在空间：最坏每个词独占一条链，节点数 = 所有词长之和；公共前缀越多省得越多。字母表很小（如只 26 个小写字母）时孩子可用定长数组存，下标即字符，查找更快但空节点多；通用字符（中文、Unicode）用字典存孩子，省空间。

## 易错点

- 孩子用字典还是数组：字母表固定且小用数组，通用字符用字典；选错要么浪费空间，要么写起来啰嗦。
- 删除词不能只把 is_end 改 False 就完事：还要沿路清理不再被任何词共享的孤链，否则删掉的词的前缀节点一直残留（空间泄漏）；偷懒的做法是只改 is_end，接受残留。
- 空串：约定空串是否算一个词，插入和查询要一致，否则 search("") 的结果全看实现心情。
- 前缀统计的 count 语义：是“经过该节点的词数”还是“以该节点为词尾的词数”，写代码前先定死；上面代码用的是前者。

## 实战案例

### 案例一：`search("ap")` 是 False，`count_prefix("ap")` 却是 3

现象：词库只有 4 个词：`apple、app、apricot、banana`（原文 worked 例），词长分别为 5、3、7、6，总字符数 5 + 3 + 7 + 6 = 21。`ap` 明明是其中 3 个词的前缀，为什么 `search("ap")` 返回 False，而 `count_prefix("ap")` 返回 3？

排查：本地运行原文 `## 插入、查询、前缀统计` 的代码，写法与原文完全一致：

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.count = 0  # 经过该节点的词数

class Trie:
    def __init__(self):
        self.root = TrieNode()
    def insert(self, word):
        node = self.root
        for ch in word:
            node = node.children.setdefault(ch, TrieNode())
            node.count += 1
        node.is_end = True
    def search(self, word):
        node = self._walk(word)
        return node is not None and node.is_end
    def starts_with(self, prefix):
        return self._walk(prefix) is not None
    def count_prefix(self, prefix):
        node = self._walk(prefix)
        return node.count if node else 0
    def _walk(self, s):
        node = self.root
        for ch in s:
            node = node.children.get(ch)
            if node is None:
                return None
        return node

t = Trie()
for w in ["apple", "app", "apricot", "banana"]:
    t.insert(w)
print(t.search("app"))          # True
print(t.search("ap"))           # False
print(t.starts_with("ap"))      # True
print(t.count_prefix("ap"))     # 3
print(t.count_prefix("app"))    # 2
print(t.count_prefix("ba"))     # 1
print(t.count_prefix(""))       # 0
```

本地实测输出与原文一致：`search("app")` 是 True，`search("ap")` 是 False，`starts_with("ap")` 是 True，`count_prefix("ap")` 是 3，`count_prefix("app")` 是 2。派生数（本地实测复算）：`count_prefix("ba")` 是 1（只有 banana 经过 ba 节点，1 = 词库中以 ba 开头的词数）；`count_prefix("")` 是 0，与原文 `## 小技巧与冷知识` 指出的坑一致（根节点 count 从未累加）；节点数（不含根）是 16，总字符数是 21，21 - 16 = 5，即公共前缀共享省下 5 个节点，与原文 `## Trie 是什么`“公共前缀只存一份”的说法一致。

结论：`search` 看的是终点节点的 `is_end`，`ap` 只是前缀、不是词，所以是 False；`count_prefix` 看的是前缀节点的 `count`（经过该节点的词数），apple、app、apricot 都经过 ap 节点，所以是 3，apricot 在第二个 p 后走了 r 分支、不经过 app 节点，所以 `count_prefix("app")` 是 2。原文未展开：删除词后沿路 count 如何变化、孤链清理的具体代码，原文 `## 易错点` 只说了“要沿路清理孤链”，未给代码与 worked 例，此处不作定论。

### 案例二：`autocomplete("ap")` 返回 3 个词，顺序从哪来

现象：同一词库，`autocomplete("ap")` 得到 `['app', 'apple', 'apricot']`，共 3 个；`autocomplete("ba")` 得到 `['banana']`，共 1 个。3 + 1 = 4，正好是词库词数。为什么补全结果恰好是这 3 个，顺序又能不能保证是字典序？

排查：复用案例一的 Trie 与原文 `autocomplete` 代码（`## 插入、查询、前缀统计`，定位到前缀节点后 DFS 枚举子树里所有带 `is_end` 的路径），本地实测：`autocomplete("ap")` 返回 `['app', 'apple', 'apricot']`，`len(...)` 是 3；`autocomplete("ba")` 返回 `['banana']`，`len(...)` 是 1；`autocomplete("app")` 返回 `['app', 'apple']`，`len(...)` 是 2；`autocomplete("xyz")` 返回 `[]`（前缀不存在，`_walk` 返回 None）。核对：`count_prefix("ap")` 是 3，`len(autocomplete("ap"))` 是 3，两者相等是因为两者数的都是同一组词（以 ap 开头的词）；`count_prefix("app")` 是 2，`len(autocomplete("app"))` 是 2，同理。

结论：自动补全就是“前缀定位 + 子树 DFS 枚举 is_end 路径”，与原文 `## 自动补全与词频场景` 的说法一致；返回顺序在本例中是 `['app', 'apple', 'apricot']`，但原文 `## 小技巧与冷知识` 已指出这只是因为插入顺序恰好是字典序，Python 字典按插入顺序迭代，想稳定按字典序返回要在 DFS 时对 `children` 的键排序。原文未展开：按词频排序截断取前 N 个的具体实现，原文只说“截断取前 N 个（按词频排序）”，未给排序代码与 worked 例；词频统计的 `end_count` 也是原文只提思路（“再给 is_end 节点加一个 end_count，插入重复词时累加”），未给代码与 worked 例，两处均不作定论。

## 小技巧与冷知识

【小技巧】原文代码有个容易忽略的坑：`count_prefix("")` 返回 0 而不是 4，因为 `insert` 只给经过的子节点累加 count，根节点的 count 从来没动过。想让空前缀返回词库总量，要么在 `insert` 里顺手给根节点也加 1，要么单独维护一个总数；写前缀统计前先确认“空前缀”在你的语义里算什么，别等上线才发现计数对不上。

【小技巧】删词时别只把 `is_end` 改 False，顺手把沿路的 count 也减 1：count 减到 0 的节点就是“再也没有词经过这里”，可以放心剪掉整条孤链。原文只说了“要清理孤链”，而 count 字段正是判断“能不能剪”的现成依据——有 count 就不用再写一套“子树里还有没有词”的递归检查。

【小技巧】自动补全想按字典序返回，不能直接遍历 `children` 字典：Python 字典按插入顺序迭代，原文例子里 `autocomplete("ap")` 得到 `['app', 'apple', 'apricot']` 只是因为插入顺序恰好是字典序。DFS 时对 `children` 的键排个序再遍历，返回顺序才稳定；同理，按词频排序时要让 `is_end` 节点带上词频，遍历完再按词频排，别指望遍历顺序自带优先级。

【小技巧】Trie 只能查前缀，想查后缀要反过来建树：把每个词倒序插进另一棵 Trie，查后缀 "ple" 就变成查前缀 "elp"。域名后缀匹配、文件后缀归类这类“以后缀定类别”的场景都用这招；一棵 Trie 管前缀、一棵倒序 Trie 管后缀，别在一棵树上硬套。

【小技巧】大小写和 Unicode 归一化要在插入和查询两边同时做：`insert("Apple")` 再 `search("apple")` 是查不到的，因为 'A' 和 'a' 走了不同的分支。中文场景还有一层坑：`café` 的 é 可以是单个码点，也可以是 e 加组合重音，两者肉眼一样、字节不一样，不经过 `unicodedata.normalize("NFC", s)` 归一化就会被当成两个不同的词；插入和查询必须用同一套归一化，缺一边就等于白做。

【小技巧】自动补全只取前 N 个时，别先全量枚举再切片：子树很大时全量 DFS 再取前 10 是浪费，边遍历边用一个大小为 N 的小顶堆留住当前最优的 N 个，或者在每个节点上直接存“该子树里最热的 N 个词”。原文只提醒了“截断取前 N 个”，没说怎么截——全量枚举再截断在词库大时就是性能坑。

【小技巧】通配符查询（如 `.` 匹配任意一个字符）不要在 Trie 外面拆成多个前缀查：在 `.` 所在的那一层对所有孩子分支都递归下去，命中 is_end 再收结果。写成“枚举所有可能字符再逐个查前缀”等于把 Trie 退化成暴力，分支递归才是 Trie 该有的写法；通配符一多要再加剪枝，否则分支数会炸。

【小技巧】Python 里节点类加 `__slots__` 能省不少内存：每个 `TrieNode` 默认带一个 `__dict__`，词库上百万时光是节点对象的字典开销就很可观；`__slots__ = ("children", "is_end", "count")` 之后每个节点只剩三个字段的槽位。字母表很小时还可以把 `children` 换成定长列表或数组，26 个小写字母直接按下标记位置，查找从哈希变成下标。

【小技巧】敏感词过滤时别在每个位置都从根重新走一遍还顺带回溯：文本扫描的正确姿势是“每个位置沿 Trie 往下走，走到 is_end 即命中、走不动就换下一个起始位置”。更进一步的优化是 Aho-Corasick：给 Trie 加失败指针，文本只扫一遍、失配时顺着失败边跳转，不用回退起始位置；原文的“一次扫描 O(文本长)”是理想情况，朴素实现里每个位置都可能重复走前缀，Aho-Corasick 才是把它落到实处的结构。

【小技巧】前缀统计的 count 要分清“插入次数”和“去重词数”：同一个词插两遍，count 会加两次，`count_prefix` 统计的是“词条出现次数”而不是“不同词的个数”。词频场景要的就是前者，自动补全去重时要的是后者；需求不一样，insert 里累加的字段就要分开记，别拿一个 count 两头用。

【冷知识】Trie 的名字来自 retrieval（检索），发明者 Edward Fredkin 在 1960 年的论文里提出，读音按词源读 "try" 而不是 "tree"。它也常被叫前缀树（prefix tree），但 Trie 这个名字本身就藏着它的用途——为检索而生的树。

【冷知识】压缩版的 Trie 叫基数树（radix tree，也叫 Patricia trie）：把只有一个孩子的链压缩成一条边，`apple` 和 `apricot` 共享的 `ap` 不再是两个节点，而是一条标着 "ap" 的边。节点数大幅减少，代价是插入和删除时要处理边的分裂与合并，Linux 内核、Redis 的某些结构、IP 路由表用的都是这类压缩变体。

【冷知识】Trie 还能再压缩成双数组（double-array trie）：用两个并行数组 base 和 check 代替指针和字典，把整棵树压成两个整数数组，内存占用和缓存友好度都更好。日文分词工具 MeCab、很多输入法的词库用的就是双数组 Trie，它是“空间换时间”的反面——结构紧凑到可以整体 mmap 进内存直接用。

【冷知识】IP 路由查表用的是二叉 Trie，查的不是“是不是这个词”而是“最长前缀匹配”：路由表里的每条规则是一段比特前缀，查一个 IP 地址要找到能匹配的最长那条，而不是精确命中。原文只提了一句“IP 路由按比特前缀匹配”，背后的关键点是“最长”二字——前缀越长、路由越具体，优先级越高。

【冷知识】Trie 和 DAWG（有向无环词图）是“亲戚”：DAWG 把 Trie 里结构相同的后缀也合并起来，`apple` 和 `apply` 的尾部可以共享，词库占用的节点比 Trie 更少。代价是 DAWG 基本是只读结构，建好之后很难再插入新词，适合词库固定不变的场景（如拼写检查的词典），Trie 则适合要频繁增删的场景。

【冷知识】自动补全的鼻祖之一是 1970 年代的 Emacs 动态缩写（dabbrev）：它没有 Trie，只是扫描缓冲区里出现过的词做补全；真正把 Trie 做成产品级补全的是搜索引擎的查询建议。补全的体验差距往往不在 Trie 本身，而在“节点上存不存词频、排不排序”这些原文没展开的工程细节上。

## 深化：节点存储定量账——孩子怎么存，差一个数量级（2026-12-19）

### ①基础知识补充：每个节点要存什么，孩子有四种存法

原文的节点有三个字段：`children`（孩子表）、`is_end`、`count`。真正吃内存的是 `children`，常见四种存法：定长数组（字母表多大就开多长，下标即字符，查找最快）、哈希表（只存真实存在的孩子，Python dict / Java HashMap）、有序列表（二分查找，省内存但查找多一步 log）、双数组（base/check 两个整数数组，冷知识里提过）。选哪种，本质是拿「为不存在的孩子预付多少空间」换查找速度。

### ②深化知识：10 万词的定量账与边界条件

假设（明示，非实测）：词库 10 万词、平均词长 8、公共前缀共享省掉 30% 字符。

| 项 | 算式 | 结果 |
|---|---|---|
| 节点数（不含根，约） | 100,000 × 8 × 0.7 | 560,000 |
| 定长数组指针占用 | 560,000 × 26 × 8 字节 | 约 116.5 MB |
| 只存真实边占用（每边粗估 16 字节） | 559,999 × 16 字节 | 约 9.0 MB |
| 每节点平均真实孩子数 | 559,999 / 560,000 | 约 1.0 个 |

三条边界：第一，平均孩子约 1 个意味着定长数组 26 个槽里约 25 个是空的，浪费率约 96%——Trie 越「瘦长」（长词、少分叉），定长数组越亏。第二，字母表一放大定长数组直接出局：中文常用字按 3,500 个算，每节点光指针槽就是 3,500 × 8 = 28,000 字节，任何词库都扛不住，中文 Trie 必须用哈希表或有序列表存孩子。第三，哈希表也不是免费的：每条边有哈希条目开销、查找要算哈希，词库小（几千词）时这点开销无所谓，词库上百万且只读时，双数组或基数树压缩才划算——先按上表估节点数，再决定存法，不要凭感觉。

自动补全还有一笔枚举账：定位到前缀节点后要 DFS 枚举子树，若该前缀下有 5,000 个词、平均剩余长度 4，访问节点量级是万级，一次按键触发一次还行；若前缀只打了 1 个字母、子树里有几万词，全量枚举再截断取前 10 就是浪费，节点上预存热门词或边遍历边用小顶堆截断（小技巧里提过）才是正解。

### ③延伸知识：压缩变体与同类结构对比

| 结构 | 压了什么 | 代价 | 适用 |
|---|---|---|---|
| 基数树 / Patricia | 单孩子链压成一条边 | 插入删除要分裂合并边 | IP 路由、长键集合 |
| 双数组 Trie | 指针压成两个整数数组 | 构建复杂、基本只读 | 输入法词库、分词词典 |
| DAWG | 相同后缀也合并 | 只读，难增删 | 拼写检查词典 |
| FST（有限状态转换器） | 前缀后缀都合并还带权重 | 构建需有序输入 | Lucene 词典、倒排索引 |

延伸方向：敏感词多模式匹配在 Trie 上加失败指针就是 Aho-Corasick，见 [字符串算法](计算机基础/算法/字符串算法.md)；倒排索引的词典层为什么用 FST 而不用哈希表，答案也在上表——要支持前缀遍历和范围扫描，哈希表做不到。

- 【小技巧】估 Trie 内存先数节点再乘单节点：节点数约等于「总字符数 ×（1 − 共享率）」，共享率拿真实词库抽样插一遍数节点就能测；单节点成本按孩子存法查上表。两个数一乘，内存量级在写代码前就知道了。

### 复算代码

```python
# 复算：Trie 节点存储账（假设见正文，标准库 only）
nodes = int(100000 * 8 * 0.7)
print('节点数', nodes)
print('定长数组 MB', round(nodes * 26 * 8 / 1e6, 1))
print('只存真实边 MB', round((nodes - 1) * 16 / 1e6, 1))
print('平均孩子数', round((nodes - 1) / nodes, 3))
print('中文定长数组每节点字节', 3500 * 8)
```

来源与核验（2026-12-19）：节点/边计数为树结构算术推导；词库规模、共享率、每边 16 字节均为明示假设，非实测，真实开销随语言运行时而异。

## 面试与自测

1. Trie 查询一个词为什么是 O(L) 而与词库规模无关？插入时 count 字段起什么作用？
2. 前缀 "ap" 下有 apple、app、apricot 三个词，count_prefix("app") 为什么是 2 不是 3？
3. 什么场景用 Trie 而不用哈希表？什么场景反而别用 Trie？
4. 词库 10 万词、平均词长 8，孩子用 26 元定长数组存，为什么光指针就上百 MB？换成只存真实边为什么立刻降一个数量级？

### 参考答案

1. 查询沿字符逐层走，每层一次孩子查找，步数只等于词长 L，与词库词数 N 无关。count 记录经过该节点的词数，前缀统计直接读节点 count，不用枚举整棵子树。
2. count_prefix 读的是 "app" 对应节点的 count：只有 apple 和 app 经过该节点，apricot 在第二个 p 后走了 r 分支，不经过 app 节点，所以是 2；"ap" 节点的 count 才是 3。
3. 需要前缀判断、前缀统计、自动补全、敏感词扫描时用 Trie，哈希表做不了前缀操作。只需要精确查找、且内存紧张时用哈希表：Trie 每个字符一个节点，空间开销大。
4. 节点数先算：10 万词 × 平均长 8 = 80 万字符，假设公共前缀共享省掉 30%，节点约 56 万。定长数组每节点预留 26 个指针槽 × 8 字节 = 208 字节，56 万 × 208 ≈ 116.5 MB，这还没算节点本身其他字段，且绝大多数槽是空的（每节点平均真实孩子约 1 个）。只存真实边时，边数 = 节点数 − 1 ≈ 56 万条，按每条边「字符 + 指针」粗估 16 字节，约 9.0 MB。差距来自「为不存在的孩子预付空间」：字母表越大、分支越稀疏，定长数组越浪费；中文词表字母表是几千汉字，定长数组直接不可行。

## 深化补充（2026-12-21）

前文讲了节点存储账，本节换角度：前缀查询的成本不在走到前缀节点，而在把子树里的词全部捞出来，自动补全的选型就卡在这里。

### 基础知识补充

Trie 查「以 ap 开头的所有词」分两段：先沿 a、p 走到前缀节点，成本是前缀长度；再遍历该节点的整棵子树收集词，成本是子树节点数。生活类比是图书馆按拼音排的卡片柜：找到「ap」抽屉很快，但把抽屉里所有卡片抄一遍，时间取决于卡片张数。只问「有没有以 ap 开头的词」或「有几个」，节点上预存子树词数即可常数时间回答；要列出全部词，输出本身有多大就至少花多大成本，这是下界、不是实现不佳。

```mermaid
flowchart LR
    A[沿前缀走 成本等于前缀长度] --> B[到达前缀节点]
    B --> C[只问个数 读预存计数]
    B --> D[列出全部词 遍历整棵子树]
    D --> E[成本随子树大小涨]
```

### 深化知识

**账一：子树遍历 vs 预存 TopK。** 明示假设词表 10 万词、某热门前缀下有 5000 个词。每次补全遍历子树至少访问 5000 个词节点；若每个节点预存热度最高的 10 个词，查询只读 10 条，但更新一个词的热度要沿路径更新每一层节点的预存列表，路径长约词长。用空间和写成本换读成本，只对热门前缀划算；冷门前缀预存纯属浪费，可只给子树词数超过阈值的节点预存。

**账二：删除与计数维护。** 删除一个词不能直接砍节点，可能还有别的词共享前缀；做法是沿路径把子树计数减 1，计数归零的节点才回收。漏减计数会让前缀统计虚高、节点永不回收。反例边界：长公共前缀的词表（如 URL、文件路径）会形成长链，每节点只有一个孩子，Trie 退化成链表，此时基数树压缩单链才划算，前文延伸已提。

复算代码（标准库 only，规模为明示假设）：

```python
words, hot_prefix_words, topk = 100000, 5000, 10
print('遍历子树每次至少访问词节点', hot_prefix_words)
print('预存TopK每次读', topk, '条 读成本降为', topk / hot_prefix_words)
print('字母表26深度3子树节点上限', 26**3)
```

### 延伸知识

- 排序数组加二分也能做前缀查询：定位区间是 log n，列出全部词同样要扫区间；Trie 的优势在增量更新与按字符走。
- 搜索引擎的词项字典常用 FST 压缩，原理仍是共享前缀，见[ES-倒排索引与查询](数据库/ES/ES-倒排索引与查询.md)。
- 前缀计数预存与[前缀和与差分](计算机基础/算法/前缀和与差分.md)同源：把查询时要算的量提前存好。

### 小技巧与冷知识

- 补全接口先定返回上限：只要 TopK 就别遍历整棵子树。
- 节点存子树词数，删除、计数、判空三件事一起解决。

### 面试与自测（新增1问）

1. Trie 前缀查询为什么说「走到前缀节点」只是成本的一小部分？自动补全怎么优化？

参考答案：定位前缀节点的成本是前缀长度，但列出全部匹配词要遍历整棵子树，成本随匹配词数涨，且输出大小本身是下界。优化是每个节点预存 TopK 热词，查询只读 K 条，代价是更新热度要沿路径维护各层预存列表，适合热门前缀。
