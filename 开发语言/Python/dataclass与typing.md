---
知识点: dataclass 与 typing
层级: 基础
适用版本: Python 3.10+
更新日期: 2026-12-22
关联:
  - Python
  - pydantic
  - asyncio
标签:
  - Python
  - 实践
---

# dataclass 与 typing

## 1. 核心概念

dataclass 是标准库的类生成器：给类加上 `@dataclass`，模块会按字段声明自动生成 `__init__`、`__repr__`、`__eq__` 等样板方法。typing 则是给变量、参数、返回值标注类型的语法（`list[str]`、`Optional[X]`、`dict[str, Any]` 等）。两者配合的目的只有一个：**把"靠约定和注释维持的数据结构"变成"IDE 和类型检查器能验证的结构"**。

- 小说引擎的 Entity/Relation 传来传去全用 dict 的话，字段名拼错只有运行时才知道；dataclass + 类型注解让 IDE 直接标红。
- 类型注解在运行时默认不强制（Python 不会因为注解报错），它的价值在静态检查（IDE、mypy）和代码可读性；需要运行时校验时上 pydantic（见关联知识），轻量结构用 dataclass，零依赖。

## 2. 基础知识

```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class Chapter:
    id: int
    title: str
    summary: str = ""
    entities: list[str] = field(default_factory=list)  # 可变默认值必须用它

def get_chapter(cid: int) -> Optional[Chapter]: ...
```

要点：

- **可变默认值必须用 `field(default_factory=...)`**：直接写 `entities: list = []` 会报 `ValueError: mutable default`。原因是类属性级别的默认值会被所有实例共享——这与 Java 里静态字段被共享是同一个坑，Python 干脆在定义期就拦下来。
- **字段顺序**：无默认值字段必须排在有默认值字段之前，和函数参数规则一致。
- **`@dataclass` 常用参数**：
  - `frozen=True`：实例不可改属性（赋值抛 `FrozenInstanceError`），且自动可哈希，可当 dict 的 key 或放进 set——适合表示"值对象"，如一条不可变的剧情事实 StoryFact。

下图是本篇两个示例 dataclass 的字段：Chapter 是章节结构，StoryFact 是不可变的剧情事实。

```mermaid
classDiagram
    class Chapter {
        +id
        +title
        +summary
        +entities
    }
    class StoryFact {
        +subject
        +predicate
        +obj
        +since_chapter
    }
```
  - `eq=True`（默认）：按字段逐个比较生成 `__eq__`。
  - `slots=True`（3.10+）：用 `__slots__` 存字段，省内存、属性访问更快、且拼错属性名直接报错；大量小对象（如全量 EntityState 快照）时值得开。
  - `kw_only=True`（3.10+）：强制构造时用关键字传参，字段多时防传错位。

```python
@dataclass(frozen=True, slots=True)
class StoryFact:
    subject: str          # 林溯
    predicate: str        # 不知道
    obj: str              # 父母已死亡
    since_chapter: int    # 从第几章起成立
```

## 3. typing 常用工具

- `Optional[X]` 等价于 `X | None`（3.10+ 推荐写 `X | None`）。
- `list[str]`、`dict[str, int]`：3.9+ 内置泛型可直接用，不必再从 typing 导入 `List/Dict`。
- `Literal["planted", "developed", "paid_off"]`：把取值限定为字面量集合，伏笔台账 Hook 的状态字段用它，传错字符串 IDE 直接标红，比枚举更轻、比裸 str 安全。
- `TypedDict`：给"形状固定的 dict"标注类型，适合描述外部 JSON 的原始形态（LLM 返回的裸 JSON 先声明成 TypedDict，再转 dataclass/pydantic）。
- `Protocol`：结构化类型，"长得像就行"（鸭子类型的静态版）。定义工具接口时比继承 ABC 更松耦合，Agent 的 Tool 抽象常用：

```python
from typing import Protocol

class Tool(Protocol):
    name: str
    def run(self, args: dict) -> str: ...   # 任何有 name 和 run 的类都算 Tool
```

- `TypeAlias` / 3.12 的 `type` 语句：给复杂类型起别名，如 `EntityId = int`，让签名自解释。

## 4. 进阶：dataclass 与其他方案的取舍

| 方案 | 运行时校验 | 依赖 | 适用 |
|---|---|---|---|
| 裸 dict | 无 | 无 | 一次性脚本、透传 |
| dataclass | 无 | 标准库 | 进程内部传递的结构（主力） |
| TypedDict | 无 | 标准库 | 描述外部 dict 的形状 |
| pydantic | 有 | 第三方 | 外部输入边界：LLM 输出、API 入参 |
| namedtuple | 无 | 标准库 | 极轻量只读记录，现多被 dataclass 取代 |
| attrs | 部分 | 第三方 | dataclass 的"完全体"，新项目一般不需要 |

经验分工：**边界用 pydantic 校验，内部用 dataclass 传递**。LLM 吐的 JSON 经 pydantic 验证后转成 dataclass 对象进入业务层，业务层里就不必再到处防空指针式地 `.get()`。

下图是边界与内部的分工：LLM 的 JSON 先过 pydantic 校验，再转 dataclass 进业务层。

```mermaid
flowchart TD
    A[LLM 输出的 JSON] --> B[pydantic 验证 有校验 第三方 外部输入边界]
    B --> C[转成 dataclass 对象进入业务层]
    C --> D[业务层内部传递 不必到处防空指针式 get]
    C --> E[dataclass 无运行时校验 标准库 进程内部传递主力]
```

## 5. 实战应用

从 dict 安全地构造 dataclass：字段对不上时直接 `Chapter(**d)` 会因多余键报错。小说引擎里 JSON 来源杂，常用一个宽容的构造助手：

下图是宽容构造助手的流程：按 fields 取字段名，过滤多余键后再构造。

```mermaid
flowchart TD
    A[JSON 来源杂 data 字典] --> B[按 dataclasses fields 取字段名集合]
    B --> C[过滤掉多余键]
    C --> D[Chapter 解包构造]
    A --> E[直接 Chapter 解包会因多余键报错]
    D --> F[asdict 递归转回 dict replace 改字段产生新版本]
```

```python
import dataclasses

def from_dict(cls, data: dict):
    names = {f.name for f in dataclasses.fields(cls)}
    return cls(**{k: v for k, v in data.items() if k in names})

ch = from_dict(Chapter, {"id": 3, "title": "重逢", "junk": 1})  # 多余字段丢弃
```

序列化反方向：`dataclasses.asdict(ch)` 递归转回 dict（落 SQLite 的 JSON 列、写日志都方便）；只取字段名用 `dataclasses.fields(cls)`；复制并改一两个字段用 `dataclasses.replace(ch, summary="新摘要")`——对 frozen 类尤其有用，不可变对象靠 replace 产生新版本，正好对应 EntityState 的"状态变更生成新记录"模型。

与 SQLAlchemy 的关系：引擎里持久化实体已经有 ORM 模型，不要再拿 dataclass 重复建模同一张表；dataclass 适合的是**非持久化的中间结构**：ChapterContextService 聚合出的"世界状态上下文"、ChapterAnalysisService 的分析结果 DTO 这类算完即弃或整体序列化的数据。

## 6. 常见误区

- **`frozen=True` 不是深度不可变**：字段里装的 list/dict 本身仍可改，冻结的只是属性绑定。
- **注解 ≠ 校验**：`def f(x: int)` 传字符串照样跑；想要运行时拦截只有 pydantic 或手写检查。反过来，注解写错类型（如实际返回 None 却标 `-> Chapter`）会让 IDE 的提示变成误导，比不写更糟。
- **继承 dataclass 时的字段顺序坑**：父类带默认值的字段会把子类字段全部"传染"成必须有默认值，设计继承体系时先想清楚，或用 `kw_only=True` 化解。
- **`field(default_factory=list)` 写成 `default=list()`**：后者是定义时求值一次的共享实例，就是要避开的那个坑本身。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新概念，不补新数字，数字一律复用 §X 已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 可变默认值为什么在定义期就被拦下来

原文 §2 给出的规则是：直接写 `entities: list = []` 会报 `ValueError: mutable default`；正确写法是用 `field(default_factory=list)`，每个实例各拿一份新的列表。机制在于类属性级别的默认值会被所有实例共享——这与 Java 里静态字段被共享是同一个坑，Python 干脆在定义期就拦下来。`@dataclass` 按字段声明自动生成 `__init__`，字段的默认值直接落在类属性上；默认值是 `[]` 这种可变对象时，所有实例的 `entities` 指向的是同一个列表，`append` 改的就是同一份。`field(default_factory=list)` 把“默认值”换成“每次构造时调用一次的工厂函数”，每个实例构造时都新造一个列表，共享就断了。原文 §5 的 `from_dict` 助手也守同一条规则：字段对不上时直接 `Chapter(**d)` 会因多余键报错，助手先按 `dataclasses.fields(cls)` 过滤掉多余键再构造。

### frozen 为什么不是深度不可变、又为什么能让实例可哈希

原文 §6 的误区给出的结论是：`frozen=True` 不是深度不可变，字段里装的 list/dict 本身仍可改，冻结的只是属性绑定。机制在于冻结拦的是“属性绑定”这一步：`frozen=True` 让实例不可改属性（赋值抛 `FrozenInstanceError`），但字段值本身如果是 list/dict，改列表里的元素并不经过属性绑定，冻结拦不住。原文 §2 的附带好处是：`frozen=True` 的实例自动可哈希，可当 dict 的 key 或放进 set，适合表示“值对象”，如一条不可变的剧情事实 StoryFact。原文冷知识节补了一句：`frozen=True` 不保证对象一定可哈希，字段里只要有一个不可哈希的类型（如 list、dict），`hash()` 就会报 `TypeError`——冻结只保证“属性绑定不能改”，不保证“字段值本身可哈希”。所以把 frozen 实例当 dict 的 key 或放进 set 之前，要确认所有字段都是可哈希类型；含 list 的字段可以先转成 tuple，或者干脆不要指望它可哈希。复制并改一两个字段用 `dataclasses.replace(ch, summary="新摘要")`——对 frozen 类尤其有用，不可变对象靠 replace 产生新版本，正好对应 EntityState 的“状态变更生成新记录”模型（原文 §5）。

### 类型注解为什么不等于校验

原文 §6 的误区给出的结论是：注解 ≠ 校验，`def f(x: int)` 传字符串照样跑；想要运行时拦截只有 pydantic 或手写检查。机制在于类型注解在运行时默认不强制（Python 不会因为注解报错），它的价值在静态检查（IDE、mypy）和代码可读性（原文 §1）。注解是给工具看的声明，不是给解释器执行的检查：函数调用时解释器不看注解，只按位置传参。反过来，注解写错类型（如实际返回 None 却标 `-> Chapter`）会让 IDE 的提示变成误导，比不写更糟（原文 §6）。原文 §4 的经验分工把这条机制落到了边界上：dataclass 无运行时校验，pydantic 有；LLM 吐的 JSON 经 pydantic 验证后转成 dataclass 对象进入业务层，业务层里就不必再到处防空指针式地 `.get()`。

### 边界用 pydantic、内部用 dataclass 的分工为什么这样划

原文 §4 的表格给出的分工是：裸 dict 无校验、适合一次性脚本与透传；dataclass 无校验、标准库、进程内部传递的结构（主力）；TypedDict 无校验、描述外部 dict 的形状；pydantic 有校验、第三方、外部输入边界（LLM 输出、API 入参）；namedtuple 极轻量只读记录，现多被 dataclass 取代；attrs 部分校验、第三方，dataclass 的“完全体”，新项目一般不需要。经验分工一句话：边界用 pydantic 校验，内部用 dataclass 传递。机制在于校验有成本：pydantic 的校验在每次构造时都跑一遍，内部可信数据每传一次就校验一次是白花钱；dataclass 只在构造时按字段生成样板方法，不做运行时校验，内部传递零额外成本。原文 §4 的结论是：LLM 吐的 JSON 经 pydantic 验证后转成 dataclass 对象进入业务层，业务层里就不必再到处防空指针式地 `.get()`——dataclass + 类型注解让 IDE 直接标红拼错的字段名。

## 实战案例

### 案例一：tags: list = [] 写在 dataclass 字段上，两个实例的列表互相串

- **现象**：Chapter 实例的 `entities` 列表在两个实例之间互相串：第 3 章的实体出现在第 5 章的列表里，章节分析结果越跑越乱。
- **排查**：可变默认值（`tags: list = []`）是 dataclass 的头号坑：所有实例会共享同一份列表，必须用 `field(default_factory=list)`（原文 §4.3 引用的面向对象基础篇表述；本篇 §2 的原话是直接写 `entities: list = []` 会报 `ValueError: mutable default`）。对照本篇 §2 的 Demo：`entities: list[str] = field(default_factory=list)`，每个实例各拿一份新的列表；一旦写成 `entities: list = []`，默认值落在类属性上，所有实例的 `entities` 指向同一个列表，`append` 改的就是同一份。根子在默认值是类属性级别的：dataclass 按字段声明自动生成 `__init__`，字段默认值直接落在类属性上，可变对象一共享，实例之间就互相污染。
- **结论**：可变默认值必须用 `field(default_factory=...)`（原文 §2）。`field(default_factory=list)` 写成 `default=list()` 是后者定义时求值一次的共享实例，就是要避开的那个坑本身（原文 §6）。派生字段用 `field(init=False)` 加 `__post_init__` 来算，不要让调用方传（原文小技巧节）。

### 案例二：frozen 实例含 list 字段，当 dict key 时 hash 直接报 TypeError

- **现象**：StoryFact 设了 `frozen=True`，想把它当 dict 的 key 做去重，`hash()` 直接报 `TypeError`，之前“冻结就能当 key”的预期落了空。
- **排查**：`frozen=True` 不保证对象一定可哈希，字段里只要有一个不可哈希的类型（如 list、dict），`hash()` 就会报 `TypeError`（原文冷知识节）。对照本篇 §2 的 Demo：`@dataclass(frozen=True, slots=True)` 的 StoryFact 四个字段（subject、predicate、obj、since_chapter）全是 str 与 int，都是可哈希类型，所以它能当 key；一旦某个字段换成 list，冻结只保证“属性绑定不能改”，不保证“字段值本身可哈希”，哈希在字段值那一层就卡住了。根子在冻结与可哈希是两件事：冻结拦的是属性绑定，可哈希要求的是字段值本身可哈希。
- **结论**：把 frozen 实例当 dict 的 key 或放进 set 之前，要确认所有字段都是可哈希类型；含 list 的字段可以先转成 tuple，或者干脆不要指望它可哈希（原文冷知识节）。`frozen=True` 的实例自动可哈希、可当 dict 的 key 或放进 set，适合表示“值对象”，如一条不可变的剧情事实 StoryFact——前提是字段本身都可哈希（原文 §2）。

## 小技巧与冷知识

【小技巧】给不需要参与比较或打印的字段加 `field(compare=False, repr=False)`。比如缓存用的大段文本、最后同步时间这类字段，排除了之后 `a == b` 只比较真正决定身份的字段，`repr()` 也不会被几百字的内容淹没，日志一下子就干净了。反过来想：默认所有字段都参与 `__eq__`，一个本不该影响相等的缓存字段被改动，就会让两个“同一条事实”的对象突然不相等。

【小技巧】派生字段用 `field(init=False)` 加 `__post_init__` 来算，不要让调用方传。比如由 `title` 算出的 `slug`、由起止章节算出的 `span`，构造时只传原始字段，`__post_init__` 里统一算出来。这样构造签名保持干净，也避免调用方传了派生值却和原始字段对不上的自相矛盾。

【冷知识】类级别常量必须标 `ClassVar`，否则它会变成一个字段。写 `MAX_RETRY: int = 3` 时，dataclass 会把它当成带默认值的字段收进 `__init__`；写成 `MAX_RETRY: ClassVar[int] = 3` 才会被排除在 `dataclasses.fields()` 之外。这个坑很隐蔽：类定义看着没问题，直到有人构造时发现多了一个本不该传的参数，或者 `asdict()` 里多出一项。

【小技巧】只在构造时用、构造完不保存的参数用 `InitVar`。比如传一个原始字符串 `raw` 进来，在 `__post_init__` 里解析成结构化字段，解析完 `raw` 本身不留在实例上。它不会出现在 `fields()`、`asdict()` 和 `repr()` 里，实例上干干净净。适合“输入形态和存储形态不一样”的场景，比如 LLM 返回的原始文本先进来、解析后的字段留下来。

【冷知识】`dataclasses.asdict()` 返回的是深拷贝，不是原对象的浅视图。它内部对非 dataclass 的值用了 `copy.deepcopy`，所以改返回的 dict 里嵌套的 list，不会反过来污染原实例。利用这一点可以放心地把 `asdict()` 的结果拿去改、拿去序列化；但也意味着对超大对象频繁调用 `asdict()` 会有拷贝开销，别把它当成零成本的“只读快照”。

【冷知识】`dataclasses.replace()` 改不了 `init=False` 的字段，调用会直接报 `ValueError`。因为 `replace()` 本质是“用新参数重新走一遍 `__init__`”，而 `init=False` 的字段根本不在构造参数里。想改派生字段时要么重新构造整个对象，让 `__post_init__` 重算；要么把该字段改回 `init=True`。这个限制对 frozen 类尤其值得注意：`replace()` 本是 frozen 对象产生新版本的主力手段，派生字段却走不通这条路。

【冷知识】`frozen=True` 不保证对象一定可哈希，字段里只要有一个不可哈希的类型（如 list、dict），`hash()` 就会报 `TypeError`。冻结只保证“属性绑定不能改”，不保证“字段值本身可哈希”。所以把 frozen 实例当 dict 的 key 或放进 set 之前，要确认所有字段都是可哈希类型；含 list 的字段可以先转成 tuple，或者干脆不要指望它可哈希。

【小技巧】`Annotated` 可以在不改变类型的前提下给字段挂元数据，类型检查器会直接忽略附加信息。比如 `name: Annotated[str, "max_len=20"]`，静态检查时它就是 `str`，运行时用 `get_type_hints(Cls, include_extras=True)` 又能把 `"max_len=20"` 读出来。适合给字段贴“长度上限、单位、来源”这类备注，让校验逻辑或文档生成去读它，而不是另建一套并行的元数据表。

【小技巧】做运行时类型内省（比如按字段类型做通用 `from_dict` 转换）时，用 `get_type_hints()` 而不要直接读 `fields()[i].type`。如果文件头写了 `from __future__ import annotations`，字段的 `.type` 只是字符串 `'int'`，拿它做 `isinstance` 判断会直接失败；而 `get_type_hints()` 会把字符串注解解析回真正的类型对象。这条在写通用序列化、校验工具时最容易踩到。

【小技巧】本篇目标版本是 Python 3.10+，写泛型 dataclass 时优先用 `Generic[T]` 而不是 3.12 才引入的 `class Stack[T]:` 语法。比如 `class Box(Generic[T]): item: T` 在 3.10、3.11、3.12 上都能跑，而方括号新语法只在 3.12+ 有效。团队或部署环境版本不统一时，贪图新语法会让 3.10/3.11 的环境在 import 阶段就直接报错。

【小技巧】循环引用的类型只在注解里出现时，把 import 藏进 `if TYPE_CHECKING:`，运行时不导入，静态检查照常通过。比如 A 模块的 dataclass 字段注解引用 B 模块的类，而 B 又引用 A，顶层互相 import 会报循环导入；把其中一边的 import 移到 `TYPE_CHECKING` 分支下、注解写成字符串，dataclass 本身不求值注解，构造和运行都不受影响，IDE 和 mypy 依然能解析类型。

## 面试与自测

1. `entities: list = []` 为什么会报 `ValueError: mutable default`？正确写法是什么？
2. `frozen=True` 是不是意味着对象里的 list、dict 也不能改了？它还带来什么附带好处？
3. 按本篇的经验分工，LLM 吐的 JSON 应该先过谁、再转成谁进入业务层？这样业务层省掉了什么麻烦？

### 参考答案

1. 因为类属性级别的默认值会被所有实例共享，Python 干脆在定义期就拦下来，直接报 `ValueError: mutable default`。正确写法是用 `field(default_factory=list)`，每个实例各拿一份新的列表。
2. 不是深度不可变：冻结的只是属性绑定，字段里装的 list、dict 本身仍可改。附带好处是实例自动可哈希，可以当 dict 的 key 或放进 set，适合表示“值对象”，如一条不可变的剧情事实 StoryFact。
3. 先过 pydantic 验证，再转成 dataclass 对象进入业务层。分工是边界用 pydantic 校验、内部用 dataclass 传递：dataclass + 类型注解让 IDE 直接标红拼错的字段名，业务层里就不必再到处防空指针式地 `.get()` 了。

## 7. 关联知识

- [pydantic](开发语言/Python/pydantic.md)：运行时校验的一侧，与本篇是边界/内部分工关系
- [asyncio](开发语言/Python/asyncio.md)：异步函数的签名同样靠类型注解保持可读
- [装饰器](开发语言/Python/装饰器.md)：`@dataclass` 本身就是类装饰器

## 8. 一句话总结

dict 靠记忆，dataclass + typing 靠工具检查；项目一大，先把核心数据结构从 dict 升级成带注解的 dataclass，收益立竿见影。

## 深化补充一（2026-12-22）

### 基础知识补充

本节讲 frozen 与 slots 的取舍。生活案例：快递面单一旦打印不可改，frozen 数据类正是这种不可变记录，还自动获得哈希可作字典键。逐步看三件事：frozen 让字段赋值报错；slots 去掉实例字典省内存；可变默认值必须用字段工厂每次新建，否则所有实例共享同一列表，改一处全变。

```mermaid
flowchart TD
    A[定义数据类] --> B{是否需要不可变}
    B -->|是| C[冻结并可哈希]
    B -->|否| D[普通可变类]
    C --> E[可作字典键与集合元素]
```

### 深化知识

**定量账：** 普通实例带字典，字段多时每实例多出数百字节；slots 把字段放进固定槽位，百万级实例时内存差可达上百 MB，属性访问也更快。代价是 slots 类不能动态加新属性、多重继承组合受限。是否值得开，先数实例规模：几千个无所谓，几十万起步再开。

**反例边界：** frozen 只冻字段绑定，字段是列表时列表内部仍可改，哈希也会因列表不可哈希而失败；真不可变要连字段类型一起选元组等不可变容器。

复算代码（标准库 only）：

```python
from dataclasses import dataclass,field
@dataclass(frozen=True,slots=True)
class Point:
    x:int;y:int
@dataclass
class Bag:
    items:list=field(default_factory=list)
a,b=Bag(),Bag();a.items.append(1)
print('点可哈希',hash(Point(1,2))==hash(Point(1,2)))
print('默认列表不共享',b.items==[])
```

### 延伸知识

- 类型标注的运行时校验路线见[pydantic](开发语言/Python/pydantic.md)，与 dataclass 是校验与轻量的取舍。不可变设计在 Java 侧对照[Java](开发语言/Java/Java.md)的记录类思路。

### 小技巧与冷知识

- 可变默认值一律字段工厂，这是数据类最高频的坑。
- 需要排序时开启 order 参数，比较按字段定义顺序逐个进行。

### 面试与自测（新增1问）

1. frozen 数据类字段是列表时会有什么问题？

参考答案：冻结只禁止重新绑定字段，列表内部仍可变，且列表不可哈希会让实例哈希失败；应改用元组等不可变容器。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从填表格切入：dataclass像预印好的表格模板，字段与默认值一次定义。生活案例逐步算：第一步，定义点坐标类只需声明x与y两个字段；第二步，自动生成的初始化、相等比较与打印方法省去手写样板；第三步，开启slots后实例不再带字典，100万个实例内存明显下降；第四步，开启frozen后实例不可改且可哈希，能当字典键。类比表格印好格子，填数即可不用每次画表。

```mermaid
flowchart TD
    A[声明x与y字段] --> B[自动生成样板方法]
    B[自动生成样板方法] --> C[slots省内存]
    C[slots省内存] --> D[frozen可哈希]
    D[frozen可哈希] --> E[作字典键]
```

### 深化知识

**定量账：** 普通实例带字典约多占数十字节，百万级实例时slots可省下几十MB量级。**边界：** 可变默认值如列表必须用field工厂生成，否则所有实例共享同一列表。**反例：** 把dataclass当万能容器塞业务逻辑，会退化成贫血模型加一堆方法，职责要分清。

复算代码（标准库 only）：

```python
from dataclasses import dataclass
@dataclass(frozen=True,slots=True)
class Point:
    x:int
    y:int
p=Point(1,2)
print(p,p==Point(1,2),hash(p)==hash(Point(1,2)))
```

### 延伸知识

- 与[Python-面向对象基础](开发语言/Python/Python-面向对象基础.md)衔接：类与实例的基础机制。
- 与[pydantic](开发语言/Python/pydantic.md)衔接：需要运行时校验时的数据模型选择。

### 小技巧与冷知识

- 可变默认值用field的default_factory，别直接写空列表。
- 值对象优先frozen加slots，安全又省内存。

### 面试与自测（新增1问）

1. dataclass的frozen与slots各解决什么问题？

参考答案：frozen让实例不可变且可哈希，slots去掉实例字典省内存，两者常搭配做值对象。

## 深化补充三（2026-12-22）
### 基础知识补充
本节从可变默认值陷阱切入：字段默认值写成空列表，所有实例会共享同一份。生活类比像共用一张购物清单：一个人往上加牛奶，所有人的清单都多了牛奶。逐步看错误写法：第一步类字段 tags 默认空列表；第二步创建两个实例，往第一个的 tags 加标签；第三步第二个实例的 tags 也出现该标签，因为默认值对象只创建一次。正确写法用 field 的 default_factory 传 list，每次实例化现造新列表，互不干扰。
```mermaid
flowchart TD
    A[定义字段默认值] --> B{可变类型}
    B -->|是| C[用 default_factory]
    B -->|否| D[直接写默认值]
    C --> E[每实例独立对象]
    D --> E
```
### 深化知识
定量账：共享列表的 bug 与实例数无关，2 个实例就复现；排查成本却高，因为污染跨实例传播、时序相关。dataclass 直接禁止可变默认值并报错，把运行时坑提前到定义期。边界条件：不可变默认值如数字、字符串、元组可直接写；需要共享状态时应显式用类变量并写清意图。反例：用 None 占位再在 post_init 里赋值也可，但不如 default_factory 声明式清晰。易错点：default_factory 传的是函数本身不要加括号调用，传 list 而非 list()。
```python
from dataclasses import dataclass, field
@dataclass
class User:
    tags: list = field(default_factory=list)
a, b = User(), User()
a.tags.append('vip')
print(a.tags, b.tags)
```
复算输出 ['vip'] []，与手算一致。
### 延伸知识
- [Python-面向对象基础](开发语言/Python/Python-面向对象基础.md)：类属性与实例属性的共享语义。
- [pydantic](开发语言/Python/pydantic.md)：数据模型校验的另一条路线。
### 小技巧与冷知识
- 普通函数的可变默认参数是同一个坑，dataclass 替你拦下了。
- default_factory 还可传 lambda 定制初始值。
### 面试与自测
问题：dataclass 里列表字段为什么必须用 default_factory？
**参考答案：** 直接写空列表作默认值会让所有实例共享同一对象，一处修改处处可见。default_factory 在每次实例化时调用工厂造新对象，保证实例间独立；dataclass 对可变默认值直接报错。
