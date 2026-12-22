---
知识点: 结构化输出与JSON约束
层级: 进阶
适用版本: 通用（Ollama / OpenAI 兼容接口）
更新日期: 2026-12-22
关联:
  - Tool-Calling
  - Prompt-工程
  - Agent
标签:
  - AI
  - 大模型
  - 结构化输出
  - 实践
---

# 结构化输出与 JSON 约束

> 只要输出要进程序，目标就不是「模型大概会给 JSON」，而是「给不出合规 JSON 就当场失败、可重试、可定位」。约束分三层：提示层（求它给）→ 解码层（逼它给）→ 程序层（验它给的）。三层都上，才叫工程方案。提示怎么写见 [Prompt-工程](AI与大模型/Prompt-工程.md)，本篇讲约束与兜底。

约束分三层，三层都上才叫工程方案：

```mermaid
flowchart TD
    A[提示层求它给] --> B[解码层逼它给]
    B --> C[程序层验它给的]
```

## 1. 核心概念

- **JSON Mode**：接口级开关（如 OpenAI 兼容接口的 `response_format: {"type": "json_object"}`、Ollama 的 `format: "json"`）。作用是保证输出**语法**是合法 JSON，仅此而已——字段缺没缺、类型对不对，它不管。
- **Schema 约束输出**：把 JSON Schema 直接给到接口（Ollama 原生接口支持在 `format` 里传 schema），解码时按 schema 限制可选 token，能保证字段与类型结构合规。这是目前本地链路里最强的一层约束，支持程度因接口而异，接入前实测。
- **程序侧校验**：拿到输出后用 schema / pydantic 再验一遍。解码层保证的是「形状」，业务规则（如「引用的实体必须存在」）只能在这一层查。
- 与 [Tool-Calling](AI与大模型/Agent/Tool-Calling.md) 的关系：tool_calls 的参数就是一次结构化输出，约束思想完全相通；能用工具调用承载的结构化任务，优先用工具调用，白拿一层框架校验。

## 2. 基础知识：一条可靠的解析管线

```text
请求（低温度 + JSON mode / schema）
```

一条可靠的解析管线是这样走的：

```mermaid
flowchart TD
    A[请求低温度加 JSON mode 或 schema] --> B[提取 JSON 主体]
    B --> C[json.loads 解析]
    C --> D[Schema 或 pydantic 校验]
    D --> E[业务校验]
    E -->|任一环节失败| F[带着错误信息重试]
    E -->|通过| G[输出]
```
```
  → 提取（剥掉代码块围栏、前后闲话，只取 JSON 主体）
  → json.loads 解析
  → Schema / pydantic 校验字段与类型
  → 业务校验（枚举值、外键存在性、数值范围）
  → 任一环节失败：带着错误信息重试（见第 3 节）
```

提取环节的现实主义：即使开了 JSON mode，也要防模型偶尔包一层 ```json 围栏或加一句「好的，结果如下：」。提取逻辑（找第一个 `{` 到最后一个 `}` 做兜底切片）要写，但要清楚这是兜底，不是正道——正道是解码层约束 + 低温度。

Schema 设计的三条经验：

- **字段宁少勿多**：每个字段都是模型要分心填的东西，非必要不加；能由程序推导的字段（如序号、时间戳）不要让模型填。
- **枚举收口**：状态、类型这类字段一律 `enum` 列死候选值，自由文本是最常见的口径漂移来源。
- **给「不知道」留合法出口**：允许 `null` 或空数组，并明确语义；没有出口，模型会用编造来填满必填字段。

## 3. 进阶知识：解析失败的重试策略

重试不是把同一请求再发一遍，那只是碰运气。有效的重试是**把错误喂回去**：

```python
for attempt in range(MAX_RETRY):  # 上限一般 2–3 次
    raw = llm_call(messages)
    try:
        data = parse_and_validate(raw)   # 解析 + schema + 业务校验
        return data
    except ValidationError as e:
        messages.append({"role": "assistant", "content": raw})
        messages.append({"role": "user",
            "content": f"上面的输出不符合要求：{e}。只修正格式问题，重新输出完整 JSON，不要解释。"})
raise StructuredOutputError(...)  # 超限：落盘原始输出 + 报错，人工介入
```

要点：

- **错误信息要具体**：哪个字段、什么问题、期望什么。把校验器的原始报错给模型，比「格式不对，请重试」有效得多。
- **只修格式不改内容**：重试提示要防止模型借重试之机把内容也重写一遍——对抽取类任务，这等于二次幻觉。
- **超限必须硬失败**：重试耗尽就抛错并保存原始输出供排查，绝不允许「解析失败就当空结果继续跑」。静默吞掉坏输出，下游会出现无源之水的数据，这在长链路里是最难查的污染。
- 温度：重试时保持低温度；靠升温度「换个运气」对格式问题基本无效。

## 4. 实战应用

小说引擎的章节分析链路就是这条管线的使用方（项目全貌见 [小说创作引擎](项目沉淀/小说创作引擎.md)）：LLM 分析一章后输出 entities / entity_changes / relations / events / facts / rules 六类结构，直接回写 SQLite。这类「输出即入库」的场景里，业务校验尤其关键——比如 entity_changes 引用的实体必须已在 Entity 表中存在、relations 两端必须可解析，查不过就不许落库，宁可整章分析失败重跑，不让半份脏数据进去。长篇是几百章累积的，一章的脏数据会在几十章后才以矛盾形式爆出来。

## 5. 约束的上限：schema 保证不了什么

第 1 节说 schema 约束是本地链路最强的一层，但“最强”不等于“万能”。这一节划清它的边界——边界之外的事，只能由程序层接手，写 schema 时就要留好接口。

### 5.1 形状合规 ≠ 内容正确

- Schema 保证的是字段、类型、枚举这些**形状**，不保证值对不对。OpenAI 官方文档原话是 "Structured Outputs can still contain mistakes"：模型会为了凑满 schema 而编造值，尤其当输入与 schema 根本对不上时，必填字段反而成了编造的邀请函。
- **数值对错、跨字段一致性、引用存在性，一律不在 schema 的保证范围内**：`end` 是否大于 `start`、行项目求和是否等于总计、引用的实体是否真实存在，这些只能在程序层校验（第 2 节管线里的“业务校验”就是这一层）。小说引擎的章节分析链路里，entity_changes 引用的实体必须已在 Entity 表中存在，就是这个道理（第 4 节）。
- 与第 2 节“给『不知道』留合法出口”呼应：允许 `null` 或空数组，是为了让模型在不知道时有合法的路可走，而不是被必填字段逼着编一个合规但错误的值。

### 5.2 值级约束：strict 模式也执行不了的部分

- OpenAI Structured Outputs 的 strict 模式不支持 `minLength`、`maxLength`、`pattern` 这类值级约束——token 级的执行机制只能拦“下一个 token 合不合法”，查不了“整个字符串有多长、长什么样”；这类约束要靠客户端的 pydantic `field_validator` 在程序层补。
- 本地链路同理：llama.cpp 把 schema 转成 GBNF 文法时只支持 JSON Schema 的一个子集，不支持的关键字会被静默跳过（小技巧节已有提醒）。写 schema 前先看转文法的支持清单，尤其 `pattern`、`format` 这类关键字别指望它生效。
- 落地口径：schema 里只写形状级约束（字段、类型、必填、枚举）；长度、格式、范围这类值级约束写进程序层校验，别写进 schema 里自我安慰。

### 5.3 截断与拒答：保证不了“有始有终”

- Schema 约束保证不了输出的完整性：`max_tokens` 中途截断、内容过滤拦截、模型拒答，都会产出“合规开头、没有结尾”的半截 JSON，或根本没有输出。
- 对策有三件，都是程序层的事：`max_tokens` 按最坏情况留足余量（长对象 + 兜底重试的空间）；每次都查 `finish_reason`，截断的输出不进解析管线，直接走重试；给拒答留合法通道（例如允许输出 `{"refused": true}` 这类显式拒答结构），别让模型在“拒答”和“编造”之间二选一。
- 这三件与第 3 节的重试环是互补关系：重试解决“格式错了”，这里解决“根本没给完”；两者都缺，管线仍会在长输出上静默丢数据。

### 5.4 降级阶梯：每降一档都要留痕

- 约束分三档，强度递减：schema 约束 → JSON mode（只保语法）→ 自由文本 + 容错修复（如 json-repair 类解析）。降级本身不可耻，某些接口不支持 schema 时只能降级；可耻的是**无声降级**——调用方以为拿到了 schema 级保证，实际只拿到了 JSON mode。
- 落地口径：每次调用记录实际生效的约束档位，降级原因写进日志；下游按档位决定信任程度——JSON mode 档的输出，业务校验要比 schema 档更严，而不是更松。

> 来源与核验日期：OpenAI Structured Outputs 官方文档（"Structured Outputs can still contain mistakes"、strict 模式不支持 minLength/maxLength/pattern），2026-11-03 核验；llama.cpp GBNF 子集限制见本文小技巧节。

## 6. 常见误区

- **开了 JSON mode 就以为万事大吉**：它只管语法，不管字段。
- **用正则从自然语言里「抠」数据**：能约束输出就别事后抠，抠取逻辑会随模型措辞漂移不断打补丁。
- **校验失败静默返回空**：把失败伪装成「没有数据」，是长链路里最贵的 bug 形态。
- **Schema 写得比业务还复杂**：嵌套过深、字段过多会反噬模型准确率；先拆任务，再简化 schema。

## 实战案例

### 案例一

**现象：** 小说引擎章节分析链路的输出要直接回写 SQLite，输出包含 entities、entity_changes、relations、events、facts、rules 六类结构（原文「实战应用」一节）。其中 entity_changes 引用的实体在 Entity 表中查不到，relations 两端无法解析，输出形状上仍是合法 JSON，业务上却不能落库。

**排查：** 按原文「基础知识：一条可靠的解析管线」一节的顺序排查：提取 JSON 主体后经 `json.loads` 解析，再走 Schema / pydantic 校验字段与类型，最后走业务校验，查枚举值、外键存在性与数值范围。本案例在前两步没有报错，是业务校验一环拦住了它——entity_changes 引用的实体必须已在 Entity 表中存在、relations 两端必须可解析，查不过就不许落库。排查时不把责任推给提取逻辑或语法：原文「实战应用」一节已说明，这类「输出即入库」场景里业务校验尤其关键，宁可整章分析失败重跑，不让半份脏数据进去。至于具体是哪一章的分析、引用的实体名是什么、重试后是否成功，原文未展开，不作定论。

**结论：** 按原文「进阶知识：解析失败的重试策略」一节处理：把校验器的原始报错喂回去，只修正格式问题，重新输出完整 JSON，不要解释；重试上限一般 2–3 次（原文「进阶知识：解析失败的重试策略」一节），重试时保持低温度。重试耗尽必须硬失败：抛错并保存原始输出供排查，绝不允许「解析失败就当空结果继续跑」。本案例中重试要修的是引用不存在的问题，而不是把失败伪装成没有数据——原文「常见误区」一节指出，校验失败静默返回空是长链路里最贵的 bug 形态。

### 案例二

**现象：** 接口开了 JSON Mode，输出语法上是合法 JSON，但字段缺失、类型不对，下游仍无法使用。排查前容易误以为「开了 JSON Mode 就万事大吉」，原文「常见误区」一节已点明这是误区。

**排查：** 按原文「核心概念」一节区分档位：JSON Mode 是接口级开关，如 OpenAI 兼容接口的 `response_format: {"type": "json_object"}`、Ollama 的 `format: "json"`，作用是保证输出语法是合法 JSON，仅此而已，字段缺没缺、类型对不对，它不管。字段与类型结构合规要靠 Schema 约束输出：把 JSON Schema 直接给到接口，解码时按 schema 限制可选 token。原文「小技巧与冷知识」一节还区分了两者的发布时间与写法：OpenAI 在 2024 年 8 月 6 日推出 Structured Outputs，`response_format` 用 `{"type": "json_schema", ...}` 加 `strict: true`，保证输出按 schema 来；原来的 `json_object` 只保证语法合法，不管字段。本地链路里 Ollama 的 `format` 传 schema 走的是 Structured Outputs 同类思路。排查时还要确认接口是否支持该档约束：原文「核心概念」一节指出 Schema 约束支持程度因接口而异，接入前实测。至于具体是哪个接口、哪个模型版本在本次排查中表现如何，原文未展开，不作定论。

**结论：** 不要把 JSON Mode 当作字段与类型合规的保证；需要字段与类型合规时，改用 Schema 约束输出，并在程序侧再用 schema / pydantic 验一遍。程序侧校验仍不可少：原文「核心概念」一节指出，解码层保证的是「形状」，业务规则只能在程序层查。代码只复用原文已出现的写法，不引入新的调用方式：

```python
for attempt in range(MAX_RETRY):  # 上限一般 2–3 次
    raw = llm_call(messages)
    try:
        data = parse_and_validate(raw)   # 解析 + schema + 业务校验
        return data
    except ValidationError as e:
        messages.append({"role": "assistant", "content": raw})
        messages.append({"role": "user",
            "content": f"上面的输出不符合要求：{e}。只修正格式问题，重新输出完整 JSON，不要解释。"})
raise StructuredOutputError(...)  # 超限：落盘原始输出 + 报错，人工介入
```

## 7. 定量：约束的 token 账与重试成本
前面几节讲了“约束分三层、失败要重试”，本节把这两件事换算成 token 账：schema 到底贵不贵、重试到底烧多少、
什么情况下约束解码反而更划算。先划一条线：本节只算 token 账，不算内容对错——约束解码保的是语法合规，
不是内容正确（与第 5.1 节口径一致，见 7.2 节末尾）。

### 7.1 Schema 的 token 开销：固定成本
先看一个具体例子。小说引擎章节分析回写（第 4 节）的 schema，五类结构、约 15 个字段（示例只列其中五类，原文第 4 节的 entities 一类略去、结构同理）：

```json
{
  "type": "object",
  "properties": {
    "entity_changes": {"type": "array", "items": {"type": "object", "properties": {
      "entity_id": {"type": "string", "description": "Entity 表中已有的实体 id"},
      "change_type": {"type": "string", "enum": ["新增", "修改", "删除"]},
      "field": {"type": "string", "description": "变化的字段名"},
      "old_value": {"type": "string"}, "new_value": {"type": "string"}},
      "required": ["entity_id", "change_type"]}},
    "relations": {"type": "array", "items": {"type": "object", "properties": {
      "from_id": {"type": "string"}, "to_id": {"type": "string"},
      "relation_type": {"type": "string", "enum": ["亲属", "敌对", "合作", "从属"]}}}},
    "events": {"type": "array", "items": {"type": "object", "properties": {
      "event_id": {"type": "string"}, "chapter": {"type": "integer"},
      "description": {"type": "string", "description": "一句话概括事件"}}}},
    "facts": {"type": "array", "items": {"type": "object", "properties": {"fact": {"type": "string"}, "confidence": {"type": "number", "description": "0 到 1 之间"}}}},
    "rules": {"type": "array", "items": {"type": "object", "properties": {"rule": {"type": "string"}, "scope": {"type": "string", "description": "规则适用范围"}}}}
  },
  "required": ["entity_changes", "relations", "events", "facts", "rules"],
  "additionalProperties": false
}
```

估算口径：这份 schema 文本约 1000–1400 字符，按英文约 4 字符/token、中文约 1.5–2 字符/token 的经验换算 【假设】，
schema 本身约 250–400 token，取中值 300 token 参与下文计算。换算口径是经验值，不同 tokenizer 的实际数字会有出入（见 7.4 节第 1 条）。
占比口径：schema / (schema + 输出)，即 schema 在“一次结构化输出总 token”里的份额 【假设】：

| 单次输出 JSON | schema 250 token | schema 300 token（中值） | schema 400 token |
| --- | --- | --- | --- |
| 约 400 token | 38.5% | 42.9% | 50.0% |
| 约 1500 token | 14.3% | 16.7% | 21.1% |

结论：schema 是固定成本，输出越长占比越低。短输出（约 400 token）时 schema 占约 40%–50%，几乎等于又发了一份输出；
长输出（约 1500 token）时只占约 15%–25%，相对就不贵了。所以“schema 太贵”不能只看绝对值，要看输出长度：
输出越短，越要精简 schema（第 2 节“字段宁少勿多”在这里直接变成钱）；输出越长，schema 的固定成本越可以忽略。

### 7.2 重试成本期望：自由生成 vs 约束解码
设自由生成单次 JSON 解析成功率为 p，取 p = 0.9 / 0.7 / 0.5 三档，均为 【假设】，不是实测值——
不同模型、不同任务的真实 p 差别很大，代入自己的实测 p 重新算才有意义。每次失败重试消耗一次完整输出 token；
单次输出取 500 token，schema 取 300 token。期望尝试次数为 1/p，期望总 token 为单次输出 token 除以 p：

| p（单次解析成功率）【假设】 | 期望尝试次数 1/p | 自由生成期望总 token | 约束解码总 token（schema 300 + 输出 500） |
| --- | --- | --- | --- |
| 0.9 | 1.111 次 | 555.6（多耗 55.6） | 800 |
| 0.7 | 1.429 次 | 714.3（多耗 214.3） | 800 |
| 0.5 | 2.000 次 | 1000.0（多耗 500.0） | 800 |

读法：p = 0.9 时自由生成期望只多烧 55.6 token，远低于 schema 的 300 token 固定成本，自由生成更便宜；
p = 0.5 时自由生成期望多烧 500 token，已经贵过 schema，约束解码更便宜。p = 0.7 时两者接近（714.3 vs 800），
自由生成仍略便宜，但一次运气不好就反超。
注意：约束解码一栏按“解析成功率 100%”计，但这只是语法层面的 100%——解码层拦得住非法 token，
拦不住合规但错误的内容（第 5.1 节）【已验证事实】。内容错了照样要靠程序层业务校验拦、靠重试修，
本节的账里不含这部分，见 7.4 节第 5 条。

### 7.3 盈亏平衡点
简式：当自由生成的期望重试 token 超过 schema 的固定 token 成本时，约束解码更划算。
期望重试 token = 单次输出 token × (1/p − 1)，令它等于 schema token，解出临界成功率：

```text
p* = T_输出 / (T_输出 + T_schema) = 500 / (500 + 300) = 0.625
```

即单次输出 500 token、schema 300 token 时，自由生成单次解析成功率低于 0.625，约束解码在期望上更划算；
高于 0.625，自由生成在期望上更便宜：

| p 【假设】 | 期望重试 token | 与 schema 300 token 比较 | 期望上更划算的一方 |
| --- | --- | --- | --- |
| 0.9 | 55.6 | 远低于 schema | 自由生成 |
| 0.7 | 214.3 | 低于 schema，但已接近 | 自由生成（优势很小） |
| 0.5 | 500.0 | 高于 schema | 约束解码 |

这条线会随参数移动：输出越长、schema 越小，临界 p* 越低，自由生成越容易赢；输出越短、schema 越大，
临界 p* 越高，约束解码越容易赢。代入自己的数字重算即可，不要把 0.625 当成通用结论。

### 7.4 边界条件
1. token 换算口径是经验值，不同 tokenizer 有差异：英文约 4 字符/token、中文约 1.5–2 字符/token 只是粗估 【假设】；
   中文字段名、长 description、枚举值多的 schema，实际 token 可能高于估算。关键数字上生产前，先用目标模型的 tokenizer 实测一次。
2. 约束解码本身有延迟与实现成本：schema 要先编译成文法（如 llama.cpp 的 GBNF，见小技巧节），首 token 延迟会上升；
   部分接口按 schema 复杂度收费或限长。token 账省了，不等于总成本省了。
3. 重试不只烧 token，还烧时间与上下文：第 3 节的重试环会把失败输出和错误信息追加进历史消息，失败输出仍占上下文窗口；
   连续失败两次后，历史里堆的尽是错误输出，模型越修越偏的风险也在涨。只算 token 会低估重试的真实代价。
4. schema 越大固定成本越高、嵌套越深约束收益越大：字段多、嵌套深的 schema 本身更贵，但也正是这种 schema 下
   自由生成的单次成功率 p 更低、重试更烧钱；两边同时变，盈亏点要重算，不能只凭“schema 大所以别用约束”或“嵌套深所以必须用约束”下结论。
5. 内容正确性不在本节账内：数值对错、跨字段一致性、引用存在性都不在 schema 的保证范围内（第 5.1 节）【已验证事实】；
   约束解码把“格式重试”省掉了，但“内容重试”还在，程序层业务校验的成本一分都不能省。

### 7.5 复算代码
以下代码用 Python 标准库逐项重算 7.1–7.3 节的数字，可直接运行：

```python
# 复算：第 7 节定量数字（标准库 only；输入均为算术假设）
schema_lo, schema_hi, schema_mid = 250, 400, 300
t_out = 500
print("== 7.1 schema 占比 ==  口径：schema / (schema + 输出)")
for out in (400, 1500):
    lo, hi = 100*schema_lo/(schema_lo+out), 100*schema_hi/(schema_hi+out)
    mid = 100*schema_mid/(schema_mid+out)
    print(f"输出 {out} token：占比 {lo:.1f}%~{hi:.1f}%，中值(schema 300) {mid:.1f}%")
print("== 7.2 重试成本期望 ==  自由生成期望总 token = 500 / p；约束解码 800 token")
for p in (0.9, 0.7, 0.5):
    print(f"p={p}：期望尝试 {1/p:.3f} 次，自由生成期望 {t_out/p:.1f} token"
          f"（多耗 {t_out*(1/p-1):.1f}），约束解码 800 token")
print("== 7.3 盈亏平衡点 ==  临界 p* = 500 / (500 + 300) = 0.625")
print("自由生成期望重试 token = 500 * (1/p - 1)，超过 schema 300 时约束解码更划算")
for p in (0.9, 0.7, 0.5):
    extra = t_out*(1/p-1)
    v = "约束解码更划算" if extra > schema_mid else "自由生成更划算"
    print(f"p={p}：期望重试 {extra:.1f} token vs schema 300 token -> {v}")
```

复算输出（2026-12-04 实跑，与上文表格一致）【已验证事实】：

```text
== 7.1 schema 占比 ==  口径：schema / (schema + 输出)
输出 400 token：占比 38.5%~50.0%，中值(schema 300) 42.9%
输出 1500 token：占比 14.3%~21.1%，中值(schema 300) 16.7%
== 7.2 重试成本期望 ==  自由生成期望总 token = 500 / p；约束解码 800 token
p=0.9：期望尝试 1.111 次，自由生成期望 555.6 token（多耗 55.6），约束解码 800 token
p=0.7：期望尝试 1.429 次，自由生成期望 714.3 token（多耗 214.3），约束解码 800 token
p=0.5：期望尝试 2.000 次，自由生成期望 1000.0 token（多耗 500.0），约束解码 800 token
== 7.3 盈亏平衡点 ==  临界 p* = 500 / (500 + 300) = 0.625
自由生成期望重试 token = 500 * (1/p - 1)，超过 schema 300 时约束解码更划算
p=0.9：期望重试 55.6 token vs schema 300 token -> 自由生成更划算
p=0.7：期望重试 214.3 token vs schema 300 token -> 自由生成更划算
p=0.5：期望重试 500.0 token vs schema 300 token -> 约束解码更划算
```

## 小技巧与冷知识

【小技巧】`additionalProperties: false` 要显式写在每个对象上：OpenAI 的 Structured Outputs 强制要求每个对象都加这一项，否则请求会被拒；llama.cpp 把 schema 转文法时默认也是 false。它的作用是堵住“模型多吐一个没定义的字段”——不写的话，解码层拦不住多余字段，只能靠程序层事后剔除，等于白白浪费一层约束。

【冷知识】JSON mode 和 Structured Outputs 不是一回事：OpenAI 在 2024 年 8 月 6 日推出 Structured Outputs，`response_format` 用 `{"type": "json_schema", ...}` 加 `strict: true`，保证输出按 schema 来；原来的 `json_object` 只保证语法合法，不管字段。原文只提了 json_object 这一档，本地链路里 Ollama 的 `format` 传 schema 走的是 Structured Outputs 同类思路，选接口时要分清自己要的是“合法 JSON”还是“合规 JSON”。

【冷知识】本地链路的 schema 约束底层是文法：llama.cpp 会把 JSON Schema 先转成 GBNF 文法，再在采样时逐个 token 限流，不合规的 token 根本进不了输出。但它只支持 JSON Schema 的一个子集，不支持的关键字会被静默跳过——写 schema 前先看转文法的支持清单，别以为 schema 里写了什么就一定生效了。

【小技巧】schema 里的 `description` 是写给模型的字段说明，不是给人看的注释：每个字段写清“从原文抄原词、不要改写”“只填章节里出现过的实体”，格式和内容能同时收住。description 空着等于白白浪费一次免费的约束机会，模型填字段时只能靠字段名猜口径，猜错的概率比有说明时高得多。

【小技巧】Python 的 `json.loads` 默认会悄悄吞掉 NaN：严格 JSON 里 NaN、Infinity、尾逗号都不合法，但 `json.loads('{"a": NaN}')` 默认不报错、直接解析成 `float('nan')`。入库前要么关掉宽容解析，要么在校验层拒掉 NaN，否则一个非法值就这么进了 SQLite，后面查出来时已经不知道是哪一章的输出了。

【小技巧】校验层要开 strict，别让类型“宽容”过去：字符串 `"123"` 填进 int 字段，宽松校验会悄悄转成 123，类型漂移就是从这种小事开始的。pydantic 严格模式下 `"123"` 填 int 字段会直接报错，宁可触发一次重试，也不要让一次悄悄转换把脏类型带进库。

【小技巧】重试时只带最后一次的错误，别把历次错误全堆进去：原文说把错误喂回去，但错误越堆上下文越乱，模型越容易修偏——前一次的错和这一次的错可能根本不是同一个字段。每次重试只给最新一次的字段、问题、期望，历史错误只留在日志里供人查，不进提示词。

【冷知识】模型常犯的错，都是 JSON 语法本来就不允许的东西：JSON 没有注释、没有尾逗号、key 必须用双引号，单引号、`NaN`、尾逗号全是非法语法。`json.loads` 报错会直接报出行列号，排障先看报错位置再决定是修提取逻辑还是重试，别一上来就怀疑模型“又幻觉了”——很多时候只是语法层面的小毛病。

【小技巧】 先算一笔 token 账再决定上不上 schema 约束：短输出配大 schema 时，schema 本身可能占到总 token 的四五成（第 7 节），这时先精简字段比直接上约束更划算；只有当自由生成的单次解析成功率低于临界值（单次输出 500 token、schema 300 token 时约 0.625）时，约束解码在期望上才更便宜。别凭感觉上约束，也别凭感觉省约束。

## 面试与自测

1. JSON mode 保证什么、不保证什么？原文说本地链路里最强的一层约束是什么？
2. 原文说有效的重试不是把同一请求再发一遍，那是什么？重试耗尽后必须怎么做？
3. Schema 设计的三条经验是什么？为什么要给“不知道”留合法出口？

4. Schema 约束保证得了字段与类型，那数值对错与跨字段一致性（如 end 大于 start）该在哪一层查？ strict 模式下 minLength、pattern 这类约束为什么指望不上？

5. 单次输出 500 token、schema 300 token 时，自由生成 JSON 的单次解析成功率低于多少，约束解码在期望 token 上更划算？这个临界值会随哪些参数移动？

### 参考答案

1. JSON mode 是接口级开关（如 OpenAI 兼容接口的 `response_format: {"type": "json_object"}`、Ollama 的 `format: "json"`），作用是保证输出语法是合法 JSON，仅此而已——字段缺没缺、类型对不对，它不管。本地链路里最强的一层约束是 Schema 约束输出：把 JSON Schema 直接给到接口（Ollama 原生接口支持在 `format` 里传 schema），解码时按 schema 限制可选 token，能保证字段与类型结构合规，但支持程度因接口而异，接入前要实测。
2. 有效的重试是把错误喂回去：解析 + schema + 业务校验任一环节失败后，把校验器的原始报错（哪个字段、什么问题、期望什么）附在重试提示里发回去，只修正格式问题、重新输出完整 JSON，不要解释；重试上限一般 2–3 次，且重试时保持低温度，靠升温度“换个运气”对格式问题基本无效。重试耗尽必须硬失败：抛错并保存原始输出供排查，绝不允许“解析失败就当空结果继续跑”，静默吞掉坏输出会在长链路里造成无源之水的数据污染。
3. 一是字段宁少勿多：每个字段都是模型要分心填的东西，非必要不加，能由程序推导的字段（如序号、时间戳）不要让模型填；二是枚举收口：状态、类型这类字段一律用 `enum` 列死候选值，自由文本是最常见的口径漂移来源；三是给“不知道”留合法出口：允许 `null` 或空数组并明确语义，没有出口，模型会用编造来填满必填字段。

4. 只能在程序层查。Schema 保证的是形状，不保证内容正确——OpenAI 官方文档原话是 "Structured Outputs can still contain mistakes"，模型会为了凑满 schema 而编造值；数值对错、跨字段一致性（end 是否大于 start、行项目求和是否等于总计）、引用存在性，都只能由程序层的业务校验来查。minLength、maxLength、pattern 是值级约束，token 级的执行机制只能拦“下一个 token 合不合法”，查不了“整个字符串有多长、长什么样”，OpenAI strict 模式明确不支持这类约束，要靠客户端 pydantic field_validator 在程序层补；本地 llama.cpp 的 GBNF 同理只支持 JSON Schema 子集，不支持的关键字会被静默跳过。

5. 临界成功率 p* = 500 / (500 + 300) = 0.625。推导：自由生成的期望重试 token 是 500 × (1/p − 1)，令它等于 schema 的 300 token 固定成本，解得 p = 0.625；p 低于 0.625 时约束解码更划算，高于时自由生成更便宜。临界值随参数移动：输出越长或 schema 越小，p* 越低，自由生成越容易赢；输出越短或 schema 越大，p* 越高，约束解码越容易赢。注意这只是 token 账：约束解码只保语法不保内容正确，内容校验与重试的成本不在这笔账里。

## 8. 关联知识

- [Prompt-工程](AI与大模型/Prompt-工程.md)：约束的提示层——格式要求、兜底条款、few-shot 锚定
- [Tool-Calling](AI与大模型/Agent/Tool-Calling.md)：工具参数是结构化输出的特例，校验与重试逻辑可互参
- [LangGraph](AI与大模型/Agent/LangGraph.md)：把「校验失败重试」做成图里的条件边

## 深化补充（2026-12-22）

前文已讲解析管线与重试成本，本节换角度：schema 版本演进——字段增删如何不打挂下游。

### 基础知识补充

生活案例：快递面单改版，加了新字段没问题，删了旧字段分拣系统就报错。结构化输出的 schema 同理：新增可选字段是兼容变更；删除字段、改类型、把可选变必填是破坏性变更。逐步演进：第一版只有标题与摘要；第二版加可选标签数组，下游忽略未知字段即可；第三版若要把摘要改名，先双写新旧两字段一个版本周期，再下线旧字段。版本号写进输出本身，下游按版本分支解析。

```mermaid
flowchart TD
    A[schema变更] --> B{变更类型}
    B -->|加可选字段| C[直接发布]
    B -->|删字段改类型| D[双写过渡一周期]
    D --> E[下游迁移后下线旧版]
    C --> F[版本号随输出携带]
```

### 深化知识

**账一：校验分层账。** 语法层保证是合法 JSON，结构层保证字段类型，语义层保证取值合理（如日期不早于今天）。约束解码只管前两层，语义校验必须在代码里做并触发重试或降级。

**账二：未知字段账。** 解析端默认忽略未知字段是演进自由的前提；严格模式拒绝未知字段会让任何新增都变破坏性变更。

**反例边界：** 枚举加新值对旧下游可能是破坏性的，老代码遇到不认识的枚举要走默认分支而非崩溃。

复算代码（标准库 only）：

```python
import json
old = '{"title": "a", "summary": "b"}'
new = '{"title": "a", "summary": "b", "tags": ["x"], "v": 2}'
for s in (old, new):
    d = json.loads(s)
    print(d['title'], d.get('tags', []), d.get('v', 1))
```

### 延伸知识

- 与[RAG-评测与分块策略](AI与大模型/RAG/RAG-评测与分块策略.md)衔接：评测输出同样要版本化才可比。
- 接口兼容性规则与 protobuf 字段编号哲学一致。
- 契约测试能在发布前拦住破坏性变更。

### 小技巧与冷知识

- 字段只增不删、类型只宽不窄是演进铁律。
- 输出带版本号，排查问题先看版本再看内容。

### 面试与自测（新增1问）

1. 结构化输出 schema 哪些变更是破坏性的？

参考答案：删字段、改类型、可选变必填、枚举语义变更；加可选字段通常兼容，前提是解析端忽略未知字段。
