---
知识点: pydantic 数据校验
层级: 基础
适用版本: pydantic v2
更新日期: 2026-12-22
关联:
  - Python
  - Agent
  - asyncio
标签:
  - Python
  - 实践
---

# pydantic 数据校验

## 1. 核心概念

pydantic 是基于类型注解的**运行时**数据校验库：定义一个继承 `BaseModel` 的类，传入数据时它按注解做类型转换与校验，不合格直接抛 `ValidationError` 并给出结构化的错误清单（哪个字段、什么错、输入是什么）。这补上了 typing 的短板——注解只给 IDE 看，pydantic 真的在运行时拦。

定位：**系统边界的守门员**。一切不可信输入——LLM 输出的 JSON、HTTP 入参、配置文件、外部 API 返回——进系统前先过一遍 pydantic；进了系统内部之后，换 dataclass 传递（见关联知识）。

下图是 pydantic 的守门员定位：一切不可信输入先进系统前先过校验，合格后换 dataclass 传递。

```mermaid
flowchart TD
    A[不可信输入 LLM 输出 JSON HTTP 入参 配置文件 外部 API 返回] --> B[pydantic 按注解类型转换与校验]
    B --> C[合格进系统内部 换 dataclass 传递]
    B --> D[不合格抛 ValidationError 结构化错误清单 哪个字段 什么错 输入是什么]
```

## 2. 基础知识

```python
from pydantic import BaseModel, Field, ValidationError

class EntityChange(BaseModel):
    name: str = Field(min_length=1)
    type: str = Field(pattern="^(人物|地点|物品|组织)$")
    change: str
    chapter: int = Field(ge=1)

raw = {"name": "林溯", "type": "人物", "change": "得知身世", "chapter": 12}
try:
    ec = EntityChange(**raw)   # LLM 吐的 JSON 先过这一层
except ValidationError as e:
    print("打回重抽:", e.errors()[0])
```

- 小说引擎 ChapterAnalysisService 的 JSON 落库前必须过 pydantic，LLM 偶尔吐 `chapter: "第十二章"` 这种，直接进 SQLite 就是脏数据。校验失败的正确姿势是把 `e.errors()` 拼回提示词让模型重抽（retry with error feedback），而不是吞掉或硬存。

下图是校验失败回喂重抽的闭环：落库前过 pydantic，失败把 errors 拼回提示词重抽。

```mermaid
flowchart TD
    A[LLM 吐 JSON] --> B[ChapterAnalysisService 落库前过 pydantic]
    B --> C{校验通过}
    C -->|通过| D[进 SQLite]
    C -->|失败| E[errors 拼回提示词让模型重抽]
    E --> A
    B --> F[不要吞掉或硬存 直接进 SQLite 就是脏数据]
```
- v2 用 `model_validate` / `model_validate_json`，别再用 v1 的 `parse_obj` / `parse_raw`（v1 已停止维护）。
- `Field` 约束：数值 `ge/gt/le/lt`、字符串 `min_length/max_length/pattern`、集合 `min_length` 等；`Field(default=...)`、`Field(default_factory=...)` 设默认值，规则与 dataclass 一致（可变默认用工厂）。

## 3. 类型转换与严格模式

pydantic 默认是"宽容模式"（lax）：能转就转——字符串 `"12"` 转成 int 12、"true" 转成 bool。这在对接 LLM 时其实是优点（模型常把数字带引号），但要心里有数：

- `chapter: "第十二章"` 转不动 → 报错，正是我们要拦的；

下图是宽容模式与严格模式的区别：带引号的数字会被静默转换，转不动的才报错，严格模式连静默转换也拦。

```mermaid
flowchart TD
    A[宽容模式 能转就转] --> B[带引号的 12 静默转成 12 不报错]
    A --> C[第十二章 转不动 报错 正是要拦的]
    D[严格模式 字段级或模型级 strict] --> E[拦住带引号数字的静默转换]
```
- `chapter: "12"` 会被静默转成 12 → 不报错，想拦这种就开严格模式：字段级 `Field(strict=True)` 或模型级 `model_config = ConfigDict(strict=True)`。
- 枚举字段优先用 `Enum`/`Literal` 而非正则 `pattern`：`type: Literal["人物", "地点", "物品", "组织"]`，报错信息直接列出合法取值，拼回重抽提示时模型更容易改对。

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict

class RelationChange(BaseModel):
    model_config = ConfigDict(extra="forbid")   # 多余字段直接报错，防止模型自创字段
    source: str
    target: str
    kind: Literal["亲属", "同盟", "敌对", "师徒", "恋人"]
    delta: int  # 关系强度变化
```

`extra` 三档：`"ignore"`（默认，丢弃多余字段）、`"allow"`（保留）、`"forbid"`（报错）。LLM 输出场景建议 `forbid`：模型自创的字段往往意味着它没按 schema 理解任务，早暴露早重抽。

## 4. 进阶用法

- **嵌套模型与列表**：分析结果是一整个结构（entities / relations / events / facts），定义顶层 `ChapterAnalysis` 内嵌子模型列表，一次 `model_validate` 全量校验，错误定位精确到 `entities.2.chapter` 这样的路径。
- **字段/模型校验器**：`@field_validator` 做单字段后处理（如把全角数字转半角、strip 空格）；`@model_validator(mode="after")` 做跨字段校验（如"死亡事件的人物不能同时出现在存活名单"这类矛盾的前置拦截，完整的矛盾检测仍归 ContradictionService）。
- **别名**：`Field(alias="entityName")` 对接驼峰命名的外部 JSON；`model_dump(by_alias=True)` 按别名导出。LLM 的 schema 里用哪种命名，先在提示词与模型定义之间统一，别两边各写一套。
- **导出**：`model_dump()` 转 dict、`model_dump_json()` 转 JSON 字符串，落库与写日志都用它，不要手动拼。
- **JSON Schema 生成**：`ChapterAnalysis.model_json_schema()` 直接产出 JSON Schema——这正是给 LLM 做结构化输出（Ollama / OpenAI 兼容接口的 `response_format` 传 schema）与 Tool Calling 定义参数的原料，模型定义一份、校验与提示共用，不再手写两套。

```python
schema = ChapterAnalysis.model_json_schema()
# 传给 Ollama: options/response_format 里塞 schema，模型被约束按结构输出
# 返回后: ChapterAnalysis.model_validate_json(resp_text)  # 双保险，仍要校验
```

注意：结构化输出只是"大概率合规"，不是保证。温度、模型能力、上下文长度都会影响，**校验环节永远不能省**。

## 5. settings 与配置管理

`pydantic-settings`（v2 已拆为独立包）的 `BaseSettings` 专门管配置：从环境变量、`.env` 读值并校验类型。小说引擎的 Ollama 地址、模型名、并发数用它管，配置错启动时立刻报错：

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    ollama_base: str = "http://127.0.0.1:11434/v1"
    chat_model: str = "qwen3:14b"
    embed_model: str = "embeddinggemma-2:270m"
    max_concurrency: int = 4
```

## 6. 性能与取舍

- v2 核心用 Rust 重写（pydantic-core），比 v1 快一个量级，批量抽取场景下校验不会成为瓶颈。
- 不要给内部每个小结构都套 BaseModel：校验有成本，内部可信数据用 dataclass，BaseModel 只守边界。

## 7. 常见误区

- **拿 `e.errors()` 直接抛给用户/日志了事**：LLM 场景里错误清单是重抽提示的输入，要结构化回喂。
- **在模型里写业务逻辑**：validator 里查数据库、调服务会让校验变成隐形业务层，测试和复用都痛苦；跨实体的规则放 Service 层（如矛盾检测），模型只管"形状与单实体规则"。
- **v1/v2 混写**：v2 里 `parse_obj`、class 内部 `class Config` 都是旧写法（多半还能跑但已废弃），新代码统一 `model_validate` + `ConfigDict`。
- **默认值可变对象**：`tags: list[str] = []` 在 pydantic 里其实是安全的（它会深拷贝默认值），但和 dataclass 的规则不一样，跨两个库写代码时容易记混——统一都写 `default_factory` 最稳。

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新概念，不补新数字，数字一律复用 §X 已核验的定量算例；凡原文没展开的点，文中明确标注，不作定论。

### 宽容模式为什么“能转就转”，严格模式又在拦什么

原文 §3 给出的机制是：pydantic 默认是“宽容模式”（lax），能转就转——字符串 `"12"` 转成 int 12、"true" 转成 bool。`chapter: "第十二章"` 转不动 → 报错，正是我们要拦的；`chapter: "12"` 会被静默转成 12 → 不报错，想拦这种就开严格模式：字段级 `Field(strict=True)` 或模型级 `model_config = ConfigDict(strict=True)`。机制在于宽容模式的转换规则是“类型能对上就转”：`"12"` 是合法的数字字面量，转 int 12 不丢信息；`"第十二章"` 不是数字字面量，转不动就报错。宽容模式在对接 LLM 时其实是优点（模型常把数字带引号），但要心里有数：静默转换把“模型没按 schema 输出”这件事藏起来了，想拦住 `"12"` 这种静默转换，就开严格模式。原文 §7 参考答案第 2 条的结论是：`"12"` 能转就转，会被静默转成 12，不报错；`"第十二章"` 转不动，直接报错，正是要拦的。

### extra 为什么在 LLM 场景下建议用 forbid

原文 §3 给出的三档是：`"ignore"`（默认，丢弃多余字段）、`"allow"`（保留）、`"forbid"`（报错）。LLM 输出场景建议 `forbid`：模型自创的字段往往意味着它没按 schema 理解任务，早暴露早重抽。机制在于多余字段是“模型理解偏差”的信号：模型按 schema 输出时不会多出字段，多出来的字段说明它理解的任务形状和 schema 不一样——可能是把别的字段名拼错了、可能是自创了一个不存在的字段。`ignore` 把这个信号悄悄丢掉，数据进了库才发现字段对不上；`forbid` 让多余字段直接报错，错误定位精确到字段，拼回重抽提示时模型更容易改对。原文 §7 参考答案第 3 条的结论是：默认 `ignore` 会丢弃多余字段，模型自创的字段就被悄悄吞掉了；`forbid` 让多余字段直接报错。原文冷知识节补了一条折中路：`extra="allow"` 时多余字段不会丢，它们存在 `model_extra` 这个字典属性里，`model_dump()` 也会把它们带上；确实想“先收下模型多给的字段、事后人工复核”，`allow` + 定期检查 `model_extra` 就是一条可行的折中。

### 校验失败为什么要回喂重抽，而不是吞掉或硬存

原文 §2 给出的机制是：小说引擎 ChapterAnalysisService 的 JSON 落库前必须过 pydantic，LLM 偶尔吐 `chapter: "第十二章"` 这种，直接进 SQLite 就是脏数据；校验失败的正确姿势是把 `e.errors()` 拼回提示词让模型重抽（retry with error feedback），而不是吞掉或硬存。机制在于 `ValidationError` 给出的是结构化的错误清单（哪个字段、什么错、输入是什么），模型拿到这份清单就知道错在哪、该怎么改；吞掉等于把错误信号丢了，硬存等于把脏数据写进库——两种做法都让错误在下游才暴露，定位成本更高。原文小技巧节补了一句操作方法：回喂 LLM 重抽时，别直接把 `ValidationError` 的字符串拼进提示词，先调 `e.errors(include_url=False)`；默认报错里每条都带一个指向文档的 `url`，拼进提示词既占 token 又干扰模型；关掉后只剩 `loc`（出错路径）、`type`、`msg`、`input` 四个关键字段，模型一眼就能定位到是哪个字段、错在哪、原值是什么，重抽成功率更高。嵌套模型与列表的校验一次 `model_validate` 全量校验，错误定位精确到 `entities.2.chapter` 这样的路径（原文 §4）。

### 模型里为什么不能写业务逻辑

原文 §7 的误区给出的结论是：在模型里写业务逻辑，validator 里查数据库、调服务会让校验变成隐形业务层，测试和复用都痛苦；跨实体的规则放 Service 层（如矛盾检测），模型只管“形状与单实体规则”。机制在于校验器的职责边界：模型管的是“这份数据的形状对不对、单个字段的值合不合法”，业务规则管的是“这份数据在当前业务状态下能不能成立”。validator 里查库、调服务，等于把业务依赖埋进了数据模型：单测模型时要先起数据库，复用模型时要连带搬走业务依赖，校验失败的原因也分不清是“形状错了”还是“业务状态不对”。原文 §4 给出的分工是：`@field_validator` 做单字段后处理（如把全角数字转半角、strip 空格）；`@model_validator(mode="after")` 做跨字段校验（如“死亡事件的人物不能同时出现在存活名单”这类矛盾的前置拦截，完整的矛盾检测仍归 ContradictionService）。校验器里可以拿到调用方传进来的上下文：`@field_validator` 的第二个参数是 `ValidationInfo`，它的 `context` 属性就是 `model_validate(obj, context={...})` 传进去的字典（原文冷知识节）——需要外部状态的校验，把状态放进 `context` 传进去，而不是把状态偷偷塞进全局变量或 validator 里查库。

## 实战案例

### 案例一：chapter: "第十二章" 没过校验就进了 SQLite，整章成了脏数据

- **现象**：章节分析结果落库后，`chapter` 字段里混进了 `"第十二章"` 这种字符串，下游按章节号排序、按章节查事实全乱了；脏数据进了库才发现，清理要逐章核对。
- **排查**：小说引擎 ChapterAnalysisService 的 JSON 落库前必须过 pydantic，LLM 偶尔吐 `chapter: "第十二章"` 这种，直接进 SQLite 就是脏数据（原文 §2）。对照本篇 §2 的 Demo：`EntityChange` 的 `chapter: int = Field(ge=1)`，`{"name": "林溯", "type": "人物", "change": "得知身世", "chapter": 12}` 是合法输入；`"第十二章"` 转不动，校验直接报错。事故的根子在落库前没过校验：JSON 形状上仍是合法 JSON，业务上却不能落库，SQLite 不拦类型，脏数据就悄悄进去了。
- **结论**：校验失败的正确姿势是把 `e.errors()` 拼回提示词让模型重抽（retry with error feedback），而不是吞掉或硬存（原文 §2）。回喂时先调 `e.errors(include_url=False)`，只剩 `loc`、`type`、`msg`、`input` 四个关键字段，模型一眼就能定位到是哪个字段、错在哪、原值是什么（原文小技巧节）。结构化输出只是“大概率合规”，不是保证；温度、模型能力、上下文长度都会影响，校验环节永远不能省（原文 §4）。

### 案例二：extra 默认 ignore 吞掉了模型自创的字段，schema 理解错了也没人知道

- **现象**：模型输出里多了一个 schema 之外的字段，`ignore` 把它悄悄丢了，校验全绿；事后复核才发现模型根本没按 schema 理解任务，同一批里还有更多字段对不上。
- **排查**：`extra` 三档里 `"ignore"` 是默认，丢弃多余字段（原文 §3）。对照本篇 §3 的 Demo：`RelationChange` 的 `model_config = ConfigDict(extra="forbid")`，多余字段直接报错，防止模型自创字段；`kind: Literal["亲属", "同盟", "敌对", "师徒", "恋人"]`，报错信息直接列出合法取值，拼回重抽提示时模型更容易改对。事故的根子在 `ignore` 把“模型理解偏差”的信号丢了：模型自创字段往往意味着它没按 schema 理解任务，早暴露才能早重抽。
- **结论**：LLM 输出场景建议 `forbid`：模型自创的字段往往意味着它没按 schema 理解任务，早暴露早重抽（原文 §3）。枚举字段优先用 `Enum`/`Literal` 而非正则 `pattern`：报错信息直接列出合法取值，拼回重抽提示时模型更容易改对（原文 §3）。`model_json_schema()` 直接产出 JSON Schema——模型定义一份、校验与提示共用，不再手写两套（原文 §4）。

## 小技巧与冷知识

【小技巧】回喂 LLM 重抽时，别直接把 `ValidationError` 的字符串拼进提示词，先调 `e.errors(include_url=False)`。默认报错里每条都带一个指向文档的 `url`，拼进提示词既占 token 又干扰模型；关掉后只剩 `loc`（出错路径）、`type`、`msg`、`input` 四个关键字段，模型一眼就能定位到是哪个字段、错在哪、原值是什么，重抽成功率更高。

【小技巧】只想校验一个列表或字典、不想为它专门建一个模型时，用 `TypeAdapter`。比如 `TypeAdapter(list[EntityChange]).validate_python(raw_list)` 可以直接校验整个列表，报错路径精确到 `2.chapter` 这样的下标；它同样支持 `validate_json`，适合“LLM 一次吐回一个数组”的批量抽取场景，比先建一个只包一层列表的顶层模型省事。

【小技巧】给函数入口加校验不用在函数体里手写一堆 `if`，用 `@validate_call` 装饰器。装饰后调用方的实参会按注解自动校验和转换，传错类型直接抛 `ValidationError`；它对 Agent 里“工具函数收 LLM 传来的参数”特别有用，等于把 pydantic 的守门员从模型入口延伸到了函数入口。

【小技巧】需要“改一个字段、其余不变地复制一份”时，别先 `model_dump()` 再重新构造，用 `model_copy(update={...})`。它返回一个新实例，只替换你指定的字段，嵌套模型默认仍是浅拷贝；想让嵌套对象也一起深拷贝再改，就加 `deep=True`。这比手写“dump → 改 dict → 重新 validate”少一次完整校验，也不会丢掉原始实例。

【小技巧】导出给外部系统时，用 `model_dump(mode="json")` 而不是默认的 `model_dump()`。默认模式会保留 Python 对象（比如 `datetime`、`UUID`、`Decimal`），直接 `json.dumps` 会报错；`mode="json"` 会先把它们转成 JSON 友好的表示（日期变 ISO 字符串等），再 `json.dumps` 就不会炸。需要同时按别名导出时，再叠加 `by_alias=True`。

【小技巧】模型里有些字段只在导出时才需要、校验时并不存在，可以用 `computed_field`。比如在模型上定义一个 `@computed_field` 修饰的 `@property`，算出派生值（如 `full_name`、统计口径的汇总值），它会自动出现在 `model_dump()` 和 JSON Schema 里，但构造模型时不用传、校验时也不会要求它，适合“原始字段进、派生字段出”的场景。

【小技巧】想让模型不可变、防止下游代码顺手改掉已校验的数据，在 `model_config` 里加 `ConfigDict(frozen=True)`。冻结后任何字段赋值都会抛错，实例也因此变得可哈希，可以放进 `set` 或当字典键；这对“校验完就当事实快照用、谁也不许改”的章节分析结果很合适。注意冻结是模型级的，改一个字段就要走 `model_copy(update=...)`。

【小技巧】对接多形态的 LLM 输出（比如事件可能是“死亡事件”也可能是“结盟事件”，字段结构各不相同），用带判别字段的联合类型：`Field(discriminator="kind")` 配合 `Union[DeathEvent, AllianceEvent]`。pydantic 会先看 `kind` 的值再决定按哪个子模型校验，报错信息也会直接说“kind 对不上哪个分支”，比不加判别器时逐个分支试错、报错堆成一团要清晰得多。

【冷知识】`ValidationError` 是 `ValueError` 的子类，所以 `except ValueError` 也能接住它。写通用异常处理时要注意顺序：如果先写了 `except ValueError`，后面专门的 `except ValidationError` 永远走不到；想区分“校验失败”和“其他值错误”，必须把 `ValidationError` 的分支写在前面。

【冷知识】模型定义本身就是可 introspect 的数据：`EntityChange.model_fields` 是一个类属性字典，键是字段名，值是 `FieldInfo`，里面有注解、默认值、约束条件。写通用工具（比如自动生成字段说明表、检查哪些字段没给默认值）时可以直接读它，不用解析源码或手写映射表。

【冷知识】pydantic 的 `BaseModel` 实例默认是不可哈希的，`hash(obj)` 会直接报错，根源是模型默认可变、Python 不给可变对象配默认哈希。上面提到的 `frozen=True` 不只是“防改”，它同时让实例获得哈希能力；反过来也可以理解：凡是需要把模型实例放进集合或当键的场景，先问一句“它冻结了吗”。

【冷知识】`extra="allow"` 时多余字段不会丢，它们存在 `model_extra` 这个字典属性里，`model_dump()` 也会把它们带上。原文建议 LLM 场景用 `forbid` 是对的，但如果你确实想“先收下模型多给的字段、事后人工复核”，`allow` + 定期检查 `model_extra` 就是一条可行的折中路：既不丢信息，又能发现模型在偷偷加什么。

【冷知识】pydantic 也有自己的 dataclass：`pydantic.dataclasses.dataclass` 装饰的 dataclass 会在构造时做校验，而标准库 `dataclasses.dataclass` 只管生成 `__init__`、不管值对不对。原文的分工是“边界用 BaseModel、内部用 dataclass”，如果某个内部结构也想顺带校验（比如配置对象），用 pydantic 的 dataclass 是个中间选项，不用把整个结构升级成 BaseModel。

【冷知识】校验器里可以拿到调用方传进来的上下文：`@field_validator` 的第二个参数是 `ValidationInfo`，它的 `context` 属性就是 `model_validate(obj, context={...})` 传进去的字典。比如“同一批章节里人物名是否已出现”这种需要外部状态的校验，可以把已有人物集合放进 `context` 传进去，而不是把状态偷偷塞进全局变量或 validator 里查库。

【冷知识】`Field` 的别名其实分两边：`alias` 管输入（校验时认哪个键），`serialization_alias` 管输出（`model_dump(by_alias=True)` 时用什么键）。对接外部系统时常遇到“输入是驼峰、输出也要驼峰，但内部字段是蛇形”的情况，两个别名分开设就能各管各的；只设 `alias` 时输出默认也跟着它走，容易在“导出给另一方”时踩坑。

【冷知识】v2 里 `model_json_schema()` 生成的 schema 对可选字段用的是 `anyOf` 结构（比如 `str | None` 会展开成 `{"anyOf": [{"type": "string"}, {"type": "null"}]}`），而不是 v1 时代常见的单一 `type`。把 schema 直接喂给对 JSON Schema 支持有限的模型或工具时，先看一眼展开后的结构，别假设它还是你手写的那种简洁形态；必要时用 `mode="serialization"` 生成另一份更贴近导出形态的 schema 对照一下。

## 面试与自测

1. 本篇把 pydantic 定位为“系统边界的守门员”，是什么意思？进了系统内部之后换什么传递？
2. 宽容模式（lax）下，`chapter: "12"` 和 `chapter: "第十二章"` 分别会怎样？想拦住 `"12"` 这种静默转换怎么开严格模式？
3. LLM 输出场景下，`extra` 为什么建议用 `forbid` 而不是默认的 `ignore`？

### 参考答案

1. 一切不可信输入——LLM 输出的 JSON、HTTP 入参、配置文件、外部 API 返回——进系统前先过一遍 pydantic，按注解做类型转换与校验，不合格直接抛 `ValidationError` 并给出结构化错误清单。进了系统内部之后换 dataclass 传递，BaseModel 只守边界。
2. `"12"` 能转就转，会被静默转成 12，不报错；对接 LLM 时这其实是优点，因为模型常把数字带引号。`"第十二章"` 转不动，直接报错，正是要拦的。想拦住 `"12"` 这类静默转换，就开严格模式：字段级 `Field(strict=True)` 或模型级 `model_config = ConfigDict(strict=True)`。
3. 默认 `ignore` 会丢弃多余字段，模型自创的字段就被悄悄吞掉了；`forbid` 让多余字段直接报错。LLM 场景建议 `forbid`，因为模型自创字段往往意味着它没按 schema 理解任务，早暴露才能早重抽。

## 8. 关联知识

- [dataclass 与 typing](开发语言/Python/dataclass与typing.md)：内部分工的一侧，边界校验通过后转 dataclass 传递
- [asyncio](开发语言/Python/asyncio.md)：批量抽取管道里，校验失败→回喂重抽是每章任务的标准收尾
- [Tool-Calling](AI与大模型/Agent/Tool-Calling.md)：工具参数 schema 与本篇的 JSON Schema 生成是同一套机制

## 9. 一句话总结

pydantic 是不可信数据的海关：LLM 输出先报关（校验 + 结构化报错 + 回喂重抽），过了关再进内部分发。

## 深化补充一（2026-12-22）

### 基础知识补充

本节补 pydantic 的定位：用类型标注声明数据模型，运行时校验并转换。生活类比：快递面单模板，收件人必须是字符串、重量必须是正数，填错当场退回而不是送到一半才发现。接口层用它校验请求体，配置层用它读环境变量，错误信息结构化可直接返回前端。

```mermaid
flowchart TD
    A[声明模型字段] --> B[传入原始数据]
    B[传入原始数据] --> C[类型校验与转换]
    C[类型校验与转换] --> D[失败报结构化错误]
    D[失败报结构化错误] --> E[成功得到对象]
```

### 深化知识

**账一：校验成本账。** 每请求校验 20 个字段，单次约微秒到十微秒量级；每秒 1 万请求时约占 0.1 秒 CPU 每秒，可接受，但热路径大批量导入 100 万行时校验成瓶颈，应分批或降级为抽查。**账二：转换的双刃账。** 字符串 123 自动转整数 123 省事，但布尔字段收到字符串 false 也可能被转成真值语义混乱，必须明确严格模式边界。**反例边界：** pydantic 校验的是形状与类型，不校验业务规则如余额是否足够，那仍是领域层职责。

复算代码（标准库 only）：

```python
print('每秒校验CPU秒约',10000*10/1000000)
print('字段数',20)
```

### 延伸知识

与[Python](开发语言/Python/Python.md)衔接：类型标注的运行时用法。与[asyncio](开发语言/Python/asyncio.md)衔接：异步接口的请求校验。

### 小技巧与冷知识

- 模型分请求与响应两套，别把内部字段漏出去。
- 校验错误原样返回前先脱敏，避免泄露结构。

### 面试与自测（新增1问）

1. pydantic 与 dataclass 的区别是什么？

参考答案：dataclass 只生成构造与表示等样板代码，不做运行时校验；pydantic 按标注校验并转换，失败抛结构化错误。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从校验失败的定位切入：接口收到年龄为负数、邮箱缺失两处错误，pydantic 一次收集全部错误而非逐个抛。逐步算：模型有 name、age、email 三字段，输入只给 name 且 age 为负，错误共 2 条，分别指出 age 不满足约束、email 必填缺失。像安检一次列出所有违禁品，而不是查一件放行重排队。

```mermaid
flowchart TD
    A[收到输入] --> B[逐字段校验]
    B --> C[收集全部错误]
    C --> D[定位字段路径]
    D --> E[一次返回]
```

### 深化知识

**定量账：** 逐个抛错时修好一处再报下一处，k 处错误要往返 k 次；一次收集只需 1 次往返。**边界：** 嵌套模型错误路径带层级，定位要看 loc 字段全路径。**反例：** 把校验写在业务代码里手动 if，字段一多必漏，且错误格式不统一。**模式：** 严格模式拒绝字符串转数字，宽松模式自动转换，接口边界宜严、内部宜宽。

复算代码（标准库 only）：

```python
errors=[('age','不满足约束'),('email','必填缺失')]
print('错误数',len(errors),'往返次数 一次收集',1,'逐个抛',len(errors))
```

### 延伸知识

- 与[dataclass与typing](开发语言/Python/dataclass与typing.md)衔接：dataclass 只存数据不做运行时校验，对比在该篇。
- 与[FastAPI](开发语言/Python/FastAPI.md)衔接：请求体校验正是 pydantic 的主战场。

### 小技巧与冷知识

- 看错误先看 loc 路径再看消息。
- 边界严格、内部宽松，分层设模式。

### 面试与自测（新增1问）

1. pydantic 一次报全部错误比逐个抛好在哪？

参考答案：调用方一次修完所有问题，往返从 k 次降为 1 次，且错误格式统一可编程处理。

## 深化补充三（2026-12-22）
### 基础知识补充
本节从字段别名与嵌套模型切入。生活类比像快递面单与仓库系统字段名不同：对外叫 userName，对内叫 user_name，靠别名映射对齐。逐步走一笔输入：第一步，接口收到驼峰命名的 JSON 与嵌套的地址对象；第二步，模型按别名认领字段并递归校验嵌套层；第三步，校验通过后内部统一用蛇形命名；第四步，输出时可按别名再转回驼峰。错误定位带路径，如地址层邮编缺失会报到具体嵌套位置。
```mermaid
flowchart TD
    A[对外别名认领] --> B[嵌套递归校验]
    B[嵌套递归校验] --> C[内部统一命名]
    C[内部统一命名] --> D[输出按别名转回]
```
### 深化知识
边界：默认只认别名不认字段名，内部构造对象时要开 populate_by_name 才双认；反例是别名与字段名混用一半，报错位置看似随机。易错点：序列化默认用字段名，忘了 by_alias 会把蛇形命名漏给前端。定量账：嵌套层级越深，错误路径越重要，没有路径的报错在 5 层结构里等于没报。模型声明一次，校验、文档、序列化三处共用，是它省代码的根源。
```python
raw={'userName':'ao','address':{'city':'Shenzhen','zipCode':'518000'}}
alias={'userName':'user_name','zipCode':'zip_code'}
def convert(d):
    return {alias.get(k,k):(convert(v) if isinstance(v,dict) else v) for k,v in d.items()}
print(convert(raw))
```
复算输出 {'user_name': 'ao', 'address': {'city': 'Shenzhen', 'zip_code': '518000'}}，与手算一致。
### 延伸知识
- [FastAPI](开发语言/Python/FastAPI.md)：别名在接口层的实际用法。
- [dataclass与typing](开发语言/Python/dataclass与typing.md)：只声明不校验的对照组。
### 小技巧与冷知识
- 别名生成器可自动把蛇形转驼峰，字段多时省去逐个手写。
### 面试与自测
问题：pydantic 别名默认行为的坑是什么？
**参考答案**：默认只认别名不认字段名，内部用字段名构造会报错；需开启 populate_by_name 才能两者都认。
