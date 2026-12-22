---
知识点: LangGraph
层级: 进阶
适用版本: LangGraph 1.x（Python）
更新日期: 2026-12-22
关联:
  - Agent
  - Tool-Calling
  - MCP
标签:
  - AI
  - Agent
  - 实践
---

# LangGraph

> 状态图式 Agent 编排框架：把 Agent 的循环控制从「一个 while 循环」升级成「可持久化、可分支、可回滚的状态机」。适合有流程引擎背景的人——心智模型和 Flowable 几乎一一对应。

## 1. 核心概念

LangGraph 用一张**有向图**描述 Agent 的执行流程，核心只有四个概念（源自 Agent 篇「LangGraph（状态机式 Agent 框架）」一节）：

- **State**：全图共享的状态对象，在节点之间传递（类似 Flowable 的流程变量）。
- **Node**：一个处理步骤——调 LLM、调工具、写库、做校验，都是节点（类似服务任务节点）。
- **Edge**：节点之间的流转，支持条件分支（类似顺序流 / 排他网关）。
- **Checkpointer**：状态持久化层，每一步执行后把 State 存下来，支持断点续跑和「回到某一步重来」——这是 LangGraph 相对裸写循环最大的工程价值（类似流程实例持久化）。

什么时候用它、什么时候不用：

- 流程里有**循环**（重试、自检、反思）、**分支**（按结果走不同路径）、**并行**（多个子任务同时跑）、**中途等人**（人工确认）时，用图比手写循环清晰。
- 只是一次「拼 prompt → 调模型 → 解析 JSON」的直线调用，不要上框架，普通函数就够。

## 2. 基础知识

最小可运行示例：一个带工具调用的 ReAct 图。

最小 ReAct 图是 agent 与 tools 之间的往复环：

```mermaid
flowchart TD
    S[START] --> A[agent 调模型]
    A --> B{tools_condition}
    B -->|发起 tool_calls| T[tools 执行工具]
    T --> A
    B -->|无工具调用| E[END]
```

```python
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.checkpoint.sqlite import SqliteSaver
import sqlite3

class State(TypedDict):
    # add_messages 是 reducer：节点返回新消息时追加而不是覆盖
    messages: Annotated[list, add_messages]
    retry_count: int

def call_model(state: State):
    # 这里换成你的模型调用（Ollama / OpenAI 兼容接口都行）
    response = model.invoke(state["messages"])
    return {"messages": [response]}

builder = StateGraph(State)
builder.add_node("agent", call_model)
builder.add_node("tools", ToolNode([query_timeline, check_contradiction]))
builder.add_edge(START, "agent")
# tools_condition：模型发起了 tool_calls 就去 tools 节点，否则结束
builder.add_conditional_edges("agent", tools_condition, {"tools": "tools", END: END})
builder.add_edge("tools", "agent")

conn = sqlite3.connect("agent_state.db", check_same_thread=False)
app = builder.compile(checkpointer=SqliteSaver(conn))

# thread_id 隔离一次任务的全部状态，相当于流程实例 ID
config = {"configurable": {"thread_id": "chapter-101-analysis"}}
result = app.invoke({"messages": [{"role": "user", "content": "分析第 101 章"}],
                     "retry_count": 0}, config)
```

要点：

- 节点是普通 Python 函数：**入参是 State，返回值是要更新的字段字典**，不要原地改 State。
- State 字段默认「覆盖」语义；要追加（如消息列表）必须用 `Annotated[..., reducer]` 声明合并方式，这是新手最常踩的坑。
- `compile()` 时不传 checkpointer 也能跑，但状态只在内存里，进程一退全丢——只要任务超过一次调用，就该挂 checkpointer。

## 3. 进阶知识

**条件边与循环**：路由函数只读 State、返回下一个节点名，不做实际工作。ReAct 的「调工具→回模型」就是一条指回上游的边构成的环。环必须有退出条件（步数、重试次数或明确的完成标志），并配合 `recursion_limit` 兜底：

```python
app.invoke(state, {**config, "recursion_limit": 25})  # 默认 25 步，超限直接抛错
```

**人机回路（interrupt）**：节点里调用 `interrupt()` 可以把图暂停，把待确认内容抛给外部，拿到回复后用 `Command(resume=...)` 从断点继续——状态已在 checkpointer 里，不用重跑前面的步骤。小说引擎的「章节生成后人工确认再落库」就适合这个模式：

```python
from langgraph.types import interrupt, Command

def publish_gate(state: State):
    decision = interrupt({"action": "发布本章", "draft": state["draft"][:200]})
    return {"approved": decision == "yes"}

# 外部恢复：
app.invoke(Command(resume="yes"), config)
```

**子图与多 Agent**：一张编译好的图可以作为另一张图的节点。Supervisor 模式就是主图负责分发、每个子图是一个专职 Agent（抽取、矛盾检测、文风检查），对应 Agent 篇里的 Multi-Agent 模式。子图可以共享父图 State，也可以定义自己的 State 再做映射——后者隔离更好，调试成本更高。

**流式输出**：`app.stream(..., stream_mode="updates")` 按节点产出增量结果，长任务（如多章批处理）可以用它做进度展示和早期失败发现。

**Send 动态扇出：运行时才知道要并行几路**：静态边只能表达编译时就确定的分支；章节数、检索命中数这类「运行前不知道有几份」的并行，靠路由函数返回一串 `Send` 对象——每个 `Send("worker", {...})` 启动一次目标节点，各自带一份私有输入，跑完由 reducer 收结果、再由汇总节点合并（即 Map-Reduce）。小说引擎批量章节分析就是这个形态：

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send

class Overall(TypedDict):
    chapter_ids: list[int]
    findings: Annotated[list[dict], operator.add]  # 追加型 reducer,收各 worker 结果
    report: str

class Worker(TypedDict):  # worker 的输入 State 可以与图 State 不同
    chapter_id: int

def fan_out(state: Overall):
    return [Send("analyse", {"chapter_id": cid}) for cid in state["chapter_ids"]]

def analyse(state: Worker) -> dict:  # 每章一个并行副本:抽取 + 矛盾候选
    return {"findings": [{"chapter_id": state["chapter_id"], "...": "..."}]}

def combine(state: Overall) -> dict:
    return {"report": f"共 {len(state['findings'])} 条候选"}

b = StateGraph(Overall)
b.add_node("analyse", analyse)
b.add_node("combine", combine)
b.add_conditional_edges(START, fan_out, ["analyse"])
b.add_edge("analyse", "combine")
b.add_edge("combine", END)
app = b.compile()
```

四条边界，写之前先记牢：

- **并行写同一字段必须配 reducer**：没有追加型 reducer，同一轮超步里多个 worker 写 `findings` 会直接报 `INVALID_CONCURRENT_GRAPH_UPDATE`，而不是悄悄覆盖（见「冷知识」一节）。各 worker 也可以写各自的字段，再由汇总节点合并。
- **节流在调用配置里**：框架本身没有硬性扇出上限，瓶颈在宿主资源与模型供应商限流——600 章全量扇出会同时打 600 次模型调用。调用时在配置里设 `max_concurrency` 限并发（LangChain 论坛并行节点最佳实践口径），本地 Ollama 场景先按显存/内存能并行的路数设，再按需放开。
- **超步预算要留足**：fan-out 占一轮超步、汇总再占一轮；深层嵌套扇出（汇总节点里再扇出）会快速吃掉 `recursion_limit` 默认 25 步的预算，层数一多就要显式调高。
- **不要在节点里循环调用子图**：一个节点内多次命令式调用子图会碰到子图命名与命名空间限制（`MULTIPLE_SUBGRAPHS`），`Send` 才是为这种形态准备的写法；子图复用走 `Send` 扇出，检查点与恢复语义才完整。

来源：LangChain 官方文档 Graph API 概览（Send / Command 节）与 LangChain 论坛并行节点最佳实践，核验日期 2026-11-04。

## 4. 原理剖析

- **执行模型是超步（super-step）**：借鉴 Pregel/BSP 模型，一轮里所有「被激活」的节点并行执行，轮末统一把更新合并进 State 再进入下一轮。没有被边指向的节点不会跑；同一字段在同一轮被多个节点写、又没有 reducer，会直接报错而不是悄悄覆盖。
- **Channel 与 reducer**：State 的每个字段背后是一个 channel，节点返回值先写入 channel，再由 reducer 决定合并方式（覆盖、追加、自定义函数）。理解这一层，才能解释「为什么我返回了值却没生效/被追加了两份」类问题。
- **检查点存什么**：每个超步结束后存一份完整 State 快照 + 下一步计划，按 `thread_id` 组织成一条时间线。因此「回滚到第 N 步」本质是加载旧快照重新往前跑；`get_state_history()` 能列出全部历史检查点。
- **Checkpointer 实现**：内存版（`InMemorySaver`，仅调试）、SQLite 版（`SqliteSaver`，单机够用，和小说引擎同栈）、Postgres 版（多进程/生产）。三者接口一致，换实现不动图代码。

## 5. 实战应用

落到小说引擎（承接 Agent 篇「落到你的项目」）：

- **章节分析图**：节点 = 上下文组装（ChapterContextService）→ LLM 抽取 → JSON 校验 → 矛盾检测 → 落库。校验失败走条件边回到抽取节点重试（带 `retry_count`，上限 2 次），而不是整条流水线重跑。

章节分析图是抽取与校验之间的往复环，不是整条流水线重跑：

```mermaid
flowchart TD
    A[上下文组装] --> B[LLM 抽取]
    B --> C[JSON 校验]
    C -->|通过| D[矛盾检测]
    C -->|失败 retry_count 上限 2 次| B
    D --> E[落库]
```
- **沙盒推演**：同一初始 State 分出多个 `thread_id` 并行跑不同分支（苏雨存活/死亡/逃脱），最后用对比节点汇总三条时间线的检查点差异——分支和回滚都是 checkpointer 的原生能力，不用自己维护快照表。
- **终裁分层**：图里可以混用两个模型——常驻小模型节点做高频抽取，条件边只在「检测到疑似矛盾」时才路由到大模型节点做终裁，对应二层架构。
- 落库类节点必须**幂等**：检查点恢复会重跑当前步，写库前先按业务键查重（章节 ID + 版本），避免恢复一次多一份数据。

## 6. 疑难杂症

- **图跑到一半状态丢了**：多半是 invoke 时没传同一个 `thread_id`，或每次都新建 checkpointer 连接。先打印 `app.get_state(config)` 确认快照在不在。
- **节点返回了值但 State 没更新**：字段名拼错（多写/少写一个字母）时框架不会报错，只会多出一个没人读的新字段——State 用 TypedDict 时开启类型检查能提前发现。
- **无限循环烧 token**：条件边永远指回同一节点且没有计数器。所有环都要有显式计数（重试次数、步数）+ `recursion_limit` 双保险。
- **SqliteSaver 报错 `check_same_thread`**：sqlite3 连接要显式 `check_same_thread=False` 再传给 `SqliteSaver`，官方示例就是这么写的。
- **interrupt 后恢复不生效**：恢复时必须用同一个 `config`（同一个 thread_id），且传 `Command(resume=...)` 而不是重新 invoke 一份初始 State，后者会开一条新时间线。

## 7. 常见误区

- 把所有逻辑塞进一个节点：节点拆得越细，检查点、重试、观测的粒度越细；一个「大节点」等于把框架退化成普通函数调用。
- 在节点里直接改 State 对象：框架靠「返回值」收集更新，原地修改可能被 channel 合并逻辑吞掉，也让轨迹无法复盘。
- 以为 checkpointer 是业务数据库：它存的是执行状态快照，会越积越大，需要定期清理旧 thread；业务数据（章节、实体）还是进自己的表。
- 图画得越复杂越好：图只是编排层。校验、计算、权限这类确定性逻辑写普通函数被节点调用，别为了「图化」把简单流程画成迷宫。

## 8. 性能优化

- State 要瘦：只放流程推进必需的数据。大文本（整章正文、长上下文）放外部存储，State 里只留 ID 和摘要，否则每个检查点都要序列化一份全量副本，步骤一多就爆。
- 并行节点真并行：无依赖的节点（如同时查时间线和查人物关系）挂在同一超步里并行执行，比串行边省一整轮模型/IO 等待。
- 模型调用是主要成本：给每个节点单独选模型（抽取用小模型、终裁用大模型），并在节点内做结果缓存——同一输入不要因为上游重跑就再调一次模型。
- 检查点保留策略：只保留最近 N 个 thread 的快照，批处理任务跑完即归档，避免 SQLite 文件无限膨胀拖慢读写。

## 9. 版本差异

- LangGraph 已发布 1.x，API 基本稳定：`StateGraph` / `add_messages` / `ToolNode` / `tools_condition` / `interrupt` + `Command(resume=...)` 是当前推荐写法；早期教程里的 `MessageGraph`、`interrupt_before` 硬编码暂停等方式已不推荐，照旧教程抄代码容易踩空。
- 预制 Agent（如 `create_react_agent`）在新版本中逐步迁往 LangChain 的 agent 抽象下维护，自己拼图（StateGraph 手动连边）不受影响，且更利于理解原理，建议以手拼为主。
- 来源：LangGraph 官方文档与 API 参考（StateGraph、checkpoint、interrupt 章节），2026-10 核对。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：章节分析图校验失败后在抽取与校验之间往复

现象：章节分析图在 LLM 抽取后 JSON 校验不通过，走条件边回到抽取节点重试；重试仍不通过时，图在抽取与校验之间往复，抽取节点被反复调用。

排查：先看 State 里的 `retry_count` 是否随重试递增、条件边是否按该计数值分流；再看调用配置里的 `recursion_limit`，原文给出其默认值为 25 步，超限直接抛错（出处：原文 §3 进阶知识）。同时对照原文 §6 疑难杂症：条件边永远指回同一节点且没有计数器，就会无限循环烧 token。

结论：按原文，章节分析图的校验失败重试带 `retry_count`，上限 2 次，而不是整条流水线重跑（出处：原文 §5 实战应用）；`recursion_limit` 默认 25 步是最后兜底，超限直接抛错（出处：原文 §3 进阶知识）。原文未展开：2 次耗尽后具体走向（例如结束、转人工处理或直接报错）原文未展开，不作定论；原文也未给出重试间隔或每次重试的 token 消耗数字，不作定论。

### 案例二：批量章节分析用 Send 扇出时并发与合并同时出问题

现象：批量章节分析按原文 `Send` 写法扇出后，模型调用量随章节数放大；同时并行 worker 写同一字段时图直接报错，不继续向下汇总。

排查：先看扇出规模，原文明确写道，600 章全量扇出会同时打 600 次模型调用（出处：原文 §3 进阶知识）；调用时在配置里设 `max_concurrency` 限并发，本地 Ollama 场景先按显存与内存能并行的路数设，再按需放开（出处：原文 §3 进阶知识）。再查 `findings` 字段是否配了追加型 reducer，原文写法为 `Annotated[list[dict], operator.add]`；没有追加型 reducer，同一轮超步里多个 worker 写 `findings` 会直接报 `INVALID_CONCURRENT_GRAPH_UPDATE`，而不是悄悄覆盖（出处：原文 §3 进阶知识）。最后看超步预算，fan-out 与汇总都要消耗超步预算，`recursion_limit` 默认 25 步，层数一多就要显式调高（出处：原文 §3 进阶知识）。

结论：节流靠调用配置里的 `max_concurrency`，不要在节点里循环调用子图，`Send` 才是为这种形态准备的写法（出处：原文 §3 进阶知识）；并行写同一字段必须配追加型 reducer，或者让各分支写各自的字段，再由下游汇总节点合并（出处：原文 §3 进阶知识、原文小技巧与冷知识）。原文未展开：600 章以外规模下合适的 `max_concurrency` 取值、以及深层嵌套扇出时应把 `recursion_limit` 调高到多少，原文未展开，不作定论；原文也未给出扇出后的实际耗时数字，不作定论。

## 小技巧与冷知识

【小技巧】路由判断和状态更新是同一段逻辑时，让节点直接返回 `Command(update={...}, goto="下一节点")`，把“改状态”和“选路”合在一次返回里，不用再单写一个只读 State 的路由函数。但要注意分工：`Command(update=...)` 和 `Command(goto=...)` 是给节点返回值用的，不能当作 `invoke()` 的入参传进去；从外部恢复或继续对话时，入参只认 `Command(resume=...)`，其他写法传进去不会按预期工作。

【小技巧】子任务数量运行前才知道时，用 `Send` 做动态扇出：路由节点返回 `[Send("worker", {...}), ...]`，有多少个子任务就生成多少个并行副本，再用 `Annotated[list, operator.add]` 这类追加型字段收结果，最后由汇总节点合并。不要在节点里用循环多次调用子图，那样容易碰到子图命名与命名空间的限制；`Send` 才是为这种 map-reduce 形态准备的写法。

【小技巧】图卡住了先读 `app.get_state(config).next`，不要先猜原因：`next` 里就是图下一步打算跑的节点名，`next` 为空但任务又没完成，说明已经走到 END 或者路由指向了不存在的节点；再翻 `get_state_history()`，看哪个字段在某一步之后停涨了，停涨的字段往往就是缺 reducer、更新被覆盖掉的那个字段。

【冷知识】`interrupt()` 恢复时，整个节点会从头重跑，`interrupt()` 之前那几行代码会再执行一次。所以 interrupt 之前不要放写库、发请求、追加列表这类不可重复的操作，副作用要放在恢复之后做；原文只说了恢复要用同一个 `thread_id` 和 `Command(resume=...)`，没提“节点从头重跑”这一点，第一次做人工确认很容易在这里重复落库或重复发请求。

【冷知识】并行分支同时写同一个字段、又没有给这个字段配 reducer，框架不会悄悄覆盖，而是直接报错 `INVALID_CONCURRENT_GRAPH_UPDATE`。这是超步合并规则的硬性约束：同一轮里多个节点写同一字段，必须事先声明怎么合并。解决办法是给该字段配追加型 reducer，或者让各分支写各自的字段，再由下游汇总节点合并。

【冷知识】`stream_mode` 除了原文提到的 `"updates"`，还有 `"debug"`：它会把每一步最详细的执行事件都流出来，比只给状态快照的 `"values"`、只给增量的 `"updates"` 看得更细。定位卡住或路由异常时，可以把 `"debug"` 和 `"updates"` 一起开，看完就关掉；生产上别长期开着 debug，它输出量大，只适合临时排查。

【小技巧】估算检查点总量先用步数平方口径：步数翻一倍，总量约翻四倍（等差数列求和），所以批处理任务开跑之前，先按预计步数把总量算一遍再定保留几个检查点；不要等 SQLite 文件涨到几十 MiB 才发现——到那时删旧检查点也只能省空间，省不回已经花掉的写盘时间。

## 10. 面试与自测

1. LangGraph 的 State、Node、Edge、Checkpointer 分别解决什么问题？用流程引擎的概念怎么类比？
2. 为什么消息列表字段要写 `Annotated[list, add_messages]`？不写会发生什么？
3. 图里出现环时，你靠哪三层机制保证它一定停得下来？
4. 检查点恢复时节点会被重跑，这个事实对节点实现提出了什么要求？（答：幂等）
5. 子图共享 State 和独立 State 两种接法，各适合什么场景？
6. 静态边不够用时，Send 解决什么问题？并行 worker 写同一字段时必须满足什么条件？
7. 一个跑 200 步、每步一存的图，检查点总量大约是最终 State 体积的多少倍？为什么不是 200 倍，也不是 1 倍？

### 参考答案

1. State 解决全图状态的共享与传递，类比 Flowable 的流程变量；Node 解决步骤拆分，每个节点是一个处理步骤（调模型、调工具、写库、校验），类比服务任务节点；Edge 解决节点间流转与条件分支，类比顺序流/排他网关；Checkpointer 解决状态持久化，每步后存 State 快照，支持断点续跑和回到某一步重来，类比流程实例持久化。

2. State 字段默认是覆盖语义，节点返回值会整体替换旧值。消息列表不写 Annotated[list, add_messages]，每轮返回的新消息会覆盖整个历史，之前对话全部丢失；写了之后 add_messages 作为 reducer 把新消息追加到旧列表后，历史才得以保留。这是新手最常踩的坑。

3. 三层：①环本身要有显式退出条件（步数、重试次数或明确的完成标志）；②显式计数器（如 retry_count，章节分析图里校验失败重试上限 2 次），条件边永远指回同一节点且没有计数器就会无限循环烧 token；③recursion_limit 兜底（默认 25 步，超限直接抛错）。前两层是业务层面的刹车，最后一层是框架层面的熔断。

4. 节点必须幂等：恢复时会重跑当前步，写库类节点若不做去重，恢复一次就会多写一份数据。做法是写前按业务键查重，如章节 ID + 版本，同一版本已落库就不再重复写入。

5. 共享 State：子图直接读写父图 State，简单直观，适合规模小、耦合紧的子任务；独立 State：子图定义自己的 State 再做映射，隔离更好，适合 Supervisor 模式下多个专职 Agent（抽取、矛盾检测、文风检查）并行分工，代价是调试成本更高。

6. 静态边只能表达编译时确定的分支；Send 解决「运行前不知道要并行几路」的问题——路由函数返回一串 `Send("worker", {...})`，每份输入启动一次目标节点并行跑，跑完由 reducer 收结果、汇总节点合并（Map-Reduce）。并行 worker 写同一字段时，该字段必须配追加型 reducer（如 `Annotated[list, operator.add]`），否则报 `INVALID_CONCURRENT_GRAPH_UPDATE`；worker 的输入 State 可以与图 State 不同 schema；节流靠调用配置里的 `max_concurrency`，不要在节点里循环调用子图。

7. 约 100.5 倍。最终 State 是 200 轮 × 4000 字节 = 800,000 字节 ≈ 0.76 MiB；检查点总量是每步全量快照之和，即 4000 × (1+2+…+200) = 4000 × 200 × 201 / 2 = 80,400,000 字节 ≈ 76.68 MiB；两者相除约 100.5 倍。不是 200 倍，因为早期的快照还很小（第 1 步只有 4000 字节），不是每份都是最终体积；不是 1 倍，因为每步都多存了一份历史快照。只留最近 5 个检查点时，200 步总量可从 76.68 MiB 降到 3.78 MiB，节省 95.1%。

## 11. 定量：状态体积、检查点增长与扇出延迟的账

本节只算三笔账，不重复原文已有内容：Send 扇出写法、检查点概念、`max_concurrency` 节流、`recursion_limit` 默认 25 步，均见原文 §3、§4、§8 与实战案例二，此处只引用结论、不再展开。

### 口径（先定好，再算账）

- 每条消息平均 500 token【假设】；1 token 约 4 字节（英文约 4 字符/token 的经验换算）【假设】；中文消息 1 token 约 1–1.5 个汉字，同样 token 数对应的字节数会更大，所以本节数字是按下限口径估的，中文长对话只会比表里更大。
- 每轮对话新增 2 条消息（1 问 1 答）【假设】；每步新增 1 轮对话，即每步 State 增量约 4000 字节。
- JSON 序列化开销（字段名、消息 id、时间戳等元数据）忽略不计，算的是量级不是精确值【假设】。

### 账①：状态体积——消息越多，State 越胖，但单次运行本身不可怕

每轮新增：2 条 × 500 token × 4 字节 = 4000 字节 ≈ 3.91 KiB。

| 对话轮数 | 消息数 | 状态 JSON 体积（约） |
| --- | --- | --- |
| 10 轮 | 20 条 | 40,000 字节 ≈ 39.1 KiB ≈ 0.04 MiB |
| 50 轮 | 100 条 | 200,000 字节 ≈ 195.3 KiB ≈ 0.19 MiB |
| 200 轮 | 400 条 | 800,000 字节 ≈ 781.2 KiB ≈ 0.76 MiB |

结论：消息追加型 State 随轮数线性增长；200 轮才 0.76 MiB，单次运行的 State 本身并不可怕。真正让体积失控的是把大文本塞进 State（例如整章正文每章几万字，体积会比上表大 1–2 个量级），这正是原文 §8「State 要瘦，只放 ID 和摘要」的算术依据。

### 账②：检查点增长——State 线性长，检查点总量按步数平方长

每步一存、每份检查点存全量快照时，第 k 步的快照约 k × 4000 字节；n 步跑完，检查点总量是等差数列求和：4000 × n(n+1)/2 字节。

| 步数 | 检查点数 | 累计字节 |
| --- | --- | --- |
| 10 步 | 10 个 | 220,000 字节 ≈ 214.8 KiB ≈ 0.21 MiB |
| 50 步 | 50 个 | 5,100,000 字节 ≈ 4.86 MiB |
| 100 步 | 100 个 | 20,200,000 字节 ≈ 19.26 MiB |
| 200 步 | 200 个 | 80,400,000 字节 ≈ 76.68 MiB |

关键结论：200 步时检查点总量 76.68 MiB，是最终 State 体积（0.76 MiB）的 100.5 倍——State 只线性长了一份，检查点却把历史上每一份快照都留了一份，总量按 n² 长。步数翻一倍，总量约翻四倍；这就是原文 §7「checkpointer 不是业务数据库，会越积越大」的算术依据。

清理策略：只留最近 5 个检查点（代价是丢掉回滚到更早检查点的能力，换体积）：

| 步数 | 全留 | 只留最近 5 个 | 省多少 |
| --- | --- | --- | --- |
| 50 步 | 4.86 MiB | 0.92 MiB | 3.95 MiB，节省 81.2% |
| 200 步 | 76.68 MiB | 3.78 MiB | 72.90 MiB，节省 95.1% |

注意：SqliteSaver 是否提供按数量自动清理旧检查点的内置 API，本草稿未核实【待验证】，不要凭印象写调用方法；清理策略的取舍（保留数量 vs 可回滚深度）见原文 §8「检查点保留策略」。

### 账③：Send 扇出——并行省的是 worker 时间，合并省不掉

口径：N = 20 个子任务，单任务耗时 30 秒【假设】（一次章节 LLM 分析的耗时量级）；并发上限 C = 5【假设】；汇总节点合并每条 findings 耗时 0.5 秒【假设】，合并是单节点内串行执行。

| 方式 | 算式 | 耗时 |
| --- | --- | --- |
| 串行 | 20 × 30 秒 | 600 秒 = 10.0 分钟 |
| 并行（C=5） | ceil(20/5) = 4 批 × 30 秒 | 120 秒 = 2.0 分钟 |
| 合并（串行） | 20 × 0.5 秒 | 10 秒 |
| 含合并总计 | 串行 610 秒 / 并行 130 秒 | 加速比 4.69 倍 |

三点结论：

1. 理论加速上限是并发数 C = 5 倍，实测 4.69 倍，差额就是串行合并吃的 10 秒（占并行总耗时的 7.7%）。
2. 合并是串行瓶颈：合并耗时随 N 线性涨（N = 600 时按 0.5 秒/条口径要 300 秒 = 5.0 分钟），并行部分却只随批数涨；N 越大，合并在总耗时里的占比越高，加速比越贴不近 C。
3. 扇出本身占 1 轮超步、汇总再占 1 轮，超步预算与 600 章全量扇出同时打 600 次模型调用的约束见原文 §3 与实战案例二；C 的取值受模型供应商限流与本地 Ollama 显存/内存约束，原文已写，此处不重复。

### 复算口径

```python
# 复算口径：本节全部数字由此脚本算出，可直接运行
# 口径：每条消息平均 500 token【假设】；1 token 约 4 字节【假设】；
# 每轮新增 2 条消息（1 问 1 答）【假设】；每步新增 1 轮对话
import math

TOK_PER_MSG = 500
BYTES_PER_TOKEN = 4
MSGS_PER_ROUND = 2
BYTES_PER_ROUND = MSGS_PER_ROUND * TOK_PER_MSG * BYTES_PER_TOKEN  # 4000

print("== 账① 状态体积 ==")
print(f"每轮新增: {BYTES_PER_ROUND} 字节 = {BYTES_PER_ROUND/1024:.2f} KiB")
for rounds in (10, 50, 200):
    msgs = rounds * MSGS_PER_ROUND
    b = msgs * TOK_PER_MSG * BYTES_PER_TOKEN
    print(f"{rounds} 轮: {msgs} 条消息, {b} 字节 = {b/1024:.1f} KiB = {b/1024/1024:.2f} MiB")

print("== 账② 检查点增长（每步一存，全量快照）==")
for n in (10, 50, 100, 200):
    total = sum(k * BYTES_PER_ROUND for k in range(1, n + 1))
    print(f"{n} 步: 检查点 {n} 个, 总计 {total} 字节 = {total/1024:.1f} KiB = {total/1024/1024:.2f} MiB")
print("-- 只留最近 5 个 --")
for n in (50, 200):
    total_all = sum(k * BYTES_PER_ROUND for k in range(1, n + 1))
    keep = sum(k * BYTES_PER_ROUND for k in range(n - 4, n + 1))
    saved = total_all - keep
    print(f"{n} 步: 保留 {keep} 字节 = {keep/1024:.1f} KiB = {keep/1024/1024:.2f} MiB, "
          f"省 {saved} 字节 = {saved/1024/1024:.2f} MiB, 节省 {saved/total_all*100:.1f}%")

print("== 账③ Send 扇出（N=20, C=5, 单任务 30 秒）==")
N, C, T = 20, 5, 30
serial = N * T
batches = math.ceil(N / C)
parallel = batches * T
merge_each = 0.5
merge = N * merge_each
print(f"串行: {N}x{T} = {serial} 秒 = {serial/60:.1f} 分钟")
print(f"并行: ceil({N}/{C})={batches} 批 x {T} = {parallel} 秒 = {parallel/60:.1f} 分钟")
print(f"合并(串行): {N}x{merge_each} = {merge:.0f} 秒")
print(f"含合并总计: 串行 {serial+merge:.0f} 秒, 并行 {parallel+merge:.0f} 秒, 加速比 {(serial+merge)/(parallel+merge):.2f} 倍")
print(f"不含合并加速比: {serial/parallel:.1f} 倍; 合并占比(并行): {merge/(parallel+merge)*100:.1f}%")
```

## 12. 关联知识

### 前置知识

- [Agent](AI与大模型/Agent/Agent.md)：先会裸写 ReAct 循环再学图，否则容易只会连线不懂循环为什么存在（引用原文 §11 关联知识）。
- [Tool-Calling](AI与大模型/Agent/Tool-Calling.md)：ToolNode 本质是把工具调用循环标准化，工具本身的定义规范见该篇（引用原文 §11 关联知识）。
- [MCP](AI与大模型/Agent/MCP.md)：图里的节点可以是 MCP 客户端，通过 MCP 发现的工具同样能挂进 ToolNode，协议细节见该篇（引用原文 §11 关联知识）。

- Agent：LangGraph 是 Agent 四种设计模式（ReAct、Plan-and-Execute、Reflection、Multi-Agent）的工程化载体。
- Tool-Calling：ToolNode 本质是把工具调用循环标准化，工具本身的定义规范见 Tool-Calling 篇。
- MCP：图里的节点可以是 MCP 客户端——通过 MCP 发现的工具同样能挂进 ToolNode，协议细节见 MCP 篇。
- 前置知识：先会裸写 ReAct 循环（Agent 篇），再学图，否则容易只会连线不懂循环为什么存在。

## 深化补充（2026-12-22）

前文已讲状态与检查点账，本节换角度：状态归约器 reducer——并行节点写同一字段时怎么合并。

### 基础知识补充

生活案例：多人同时编辑一份共享清单，有人覆盖全表、有人只追加一行，合并规则不定就会互相踩。LangGraph 状态每个字段可配 reducer 定义合并方式：默认覆盖，消息列表用追加，计数用相加。逐步看：两个并行节点都往 messages 追加，若用覆盖语义后写者冲掉先写者，消息丢失；配追加 reducer 则两条都保留。扇出并行加汇聚的图，reducer 是正确性地基而非可选配置。

```mermaid
flowchart TD
    A[并行节点各自产出更新] --> B[按字段reducer合并]
    B --> C[覆盖型取最新]
    B --> D[追加型合并列表]
    B --> E[累加型求和]
    C --> F[新状态进入下一轮]
    D --> F
    E --> F
```

### 深化知识

**账一：冲突语义账。** 覆盖型字段并行写是竞态，结果取决于完成顺序，不可复现；设计时要么避免并行写同一覆盖字段，要么改追加或累加语义。消息、日志、候选结果天然追加；当前步骤、最终答案天然覆盖。字段语义先分类再配 reducer。

**账二：状态体积账。** 追加型字段只增不减，长对话消息列表越滚越长，每轮检查点全量保存成本随轮次平方增长。截断策略（保留最近 K 条加摘要）要在 reducer 或节点逻辑里显式做；检查点存储按状态体积乘步数估算，提前算账防爆盘。

**反例边界：** reducer 必须是纯函数且满足结合性预期：合并顺序在并行下不确定，依赖顺序的合并逻辑会产生不稳定结果，顺序敏感的字段改串行节点。

复算代码（标准库 only）：

```python
# reducer合并演示
def merge(state, updates):
    out = dict(state)
    for k, v in updates.items():
        if k == 'messages':
            out[k] = out.get(k, []) + v
        elif k == 'count':
            out[k] = out.get(k, 0) + v
        else:
            out[k] = v
    return out
s = {'messages': ['a'], 'count': 1, 'step': 'start'}
s = merge(s, {'messages': ['b'], 'count': 2, 'step': 'mid'})
print(s)
```

### 延伸知识

- 与[RAG基础](AI与大模型/RAG/RAG基础.md)衔接：检索结果追加进状态供生成节点消费，是典型追加字段。
- 事件溯源的投影合并与 reducer 同构，状态由事件折叠而成。
- 人工介入节点靠检查点暂停恢复，状态设计要可序列化。

### 小技巧与冷知识

- 状态字段命名带语义后缀，如 messages 追加、final_answer 覆盖，一眼可辨。
- 并行扇出前检查各分支写字段集合有无覆盖冲突。

### 面试与自测（新增1问）

1. LangGraph 为什么需要 reducer？覆盖型字段并行写有什么问题？

参考答案：并行节点同时更新状态需定义合并规则，追加与累加保信息不丢。覆盖型并行写是竞态，结果随完成顺序变、不可复现，应避免或改语义。
