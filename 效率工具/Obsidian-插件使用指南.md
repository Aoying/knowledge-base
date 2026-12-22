# Obsidian 插件使用指南

> 根据本仓库 `.obsidian/community-plugins.json` 生成（2026-10-26 核验：该 JSON 列出 23 个已启用插件；指南共 25 节，另含 copilot 与 minimal-settings 两节，两者已安装但未列入该 JSON）。
> 插件有增减时由夜间维护任务同步更新本指南。

## 目录

- [obsidian-git](#1-obsidian-git)：自动 Git 备份
- [excalidraw](#2-excalidraw)：手绘白板
- [templater](#3-templater)：模板引擎
- [dataview](#4-dataview)：笔记查询
- [calendar](#5-calendar)：日历与日记
- [style-settings](#6-style-settings)：主题样式微调
- [copilot](#7-copilot)：AI 助手
- [quickadd](#8-quickadd)：快速捕获
- [editing-toolbar](#9-editing-toolbar)：编辑工具栏
- [icon-folder](#10-icon-folder)：文件夹图标
- [minimal-settings](#11-minimal-settings)：Minimal 主题设置
- [table-editor-obsidian](#12-table-editor-obsidian)：表格增强（Advanced Tables）
- [tasks](#13-tasks)：任务管理
- [kanban](#14-kanban)：看板
- [omnisearch](#15-omnisearch)：全文搜索增强
- [recent-files](#16-recent-files)：最近文件
- [brat](#17-brat)：安装测试版插件
- [multi-column-markdown](#18-multi-column-markdown)：多栏布局
- [file-cleaner-redux](#19-file-cleaner-redux)：清理无用附件
- [commander](#20-commander)：自定义命令栏
- [auto-link-title](#21-auto-link-title)：粘贴链接自动取标题
- [periodic-notes](#22-periodic-notes)：周期笔记
- [obsidian-hider](#23-obsidian-hider)：隐藏界面元素，极简写作
- [zenboard](#24-zenboard)：习惯打卡仪表盘
- [homepage](#25-homepage)：启动时打开主页

---

## 1. obsidian-git

**干嘛的**：把笔记库变成 Git 仓库，自动提交 + 推送，你的 vault backup 就是它干的。

**核心用法**：
- `Ctrl/Cmd + P` 打开命令面板，搜 "Obsidian Git"：`Commit all changes`（提交）、`Push`（推送）、`Pull`（拉取）
- 设置 → 打开 `Commit on file change` / `Auto pull` / `Auto push`，设间隔（如 10 分钟），实现全自动备份
- 右上角状态栏会显示同步状态（↑待推送 / ↓待拉取 / ✓已同步）

**技巧**：`.gitignore` 里忽略 `workspace.json` 这类个人布局文件，多端同步不打架。

## 2. excalidraw

**干嘛的**：手绘风白板画图，画架构图、流程图、草图，图可以直接 `[[嵌入]]` 到笔记里。

**核心用法**：
- 新建笔记时选 Excalidraw 类型，或命令面板 `Create new Excalidraw drawing`
- 左侧图形库拖拽：矩形、箭头、文字；`-->` 输入会自动变箭头
- 选中图形按 `Ctrl/Cmd + D` 复制样式；`Alt + 拖拽` 快速复制
- 笔记里用 `![[画图.excalidraw]]` 嵌入，可指定只显示局部区域

**技巧**：画 Flowable 流程、系统架构时比截图直观，且是矢量可改。

## 3. templater

**干嘛的**：模板引擎，比 Obsidian 自带模板强大得多（支持变量、日期运算、脚本）。

**核心用法**：
- 设置里指定模板文件夹（如 `模板/`），新建笔记时用 `Templater: Insert template` 插入
- 常用语法：`<% tp.date.now("YYYY-MM-DD") %>` 插入今天日期；`<% tp.file.title %>` 插入文件名
- `<% tp.file.creation_date() %>` 自动记录创建时间

**技巧**：给日记、周报、技术笔记各做一个模板，新建自动套用，省掉重复排版。

## 4. dataview

**干嘛的**：把笔记当数据库查，自动生成索引、表格、任务列表。

**核心用法**：
- 代码块语言选 `dataview`，写查询：
  ```text
  TABLE file.mtime as 修改时间
  FROM "开发语言/Java"
  SORT file.mtime DESC
  LIMIT 10
  ```
- `LIST` 列清单，`TASK` 聚合所有未完成任务：`TASK WHERE !completed`
- `FROM` 后跟文件夹、标签（`#tag`）或双向链接（`[[笔记]]`）

**技巧**：在 MOC（地图）笔记里放几个 dataview 查询，目录自动更新，不用手工维护索引。

## 5. calendar

**干嘛的**：侧边栏日历，点击日期直接打开/创建日记。

**核心用法**：
- 设置里绑定日记文件夹和日期格式（如 `日记/YYYY-MM-DD`）
- 点日期建日记；有内容的日期会显示圆点
- 配合 Periodic Notes 可扩展周记、月记

**技巧**：每天点一下日历写 3 行今日记录，坚持下来就是个人知识的时间线。

## 6. style-settings

**干嘛的**：可视化微调主题样式（字体、行距、颜色），不用写 CSS。

**核心用法**：
- 设置 → Style Settings，按分类调：字体大小、行高、编辑区宽度、标题颜色等
- 所有修改实时预览，关掉即恢复默认

**技巧**：只在你用的主题下生效；换主题后要重新调一遍。

## 7. copilot

**干嘛的**：在 Obsidian 里直接跟 AI 聊天，可引用当前笔记做问答。

**核心用法**：
- 侧边栏打开 Copilot 聊天窗口，选中笔记文字后点"引用"再提问
- 命令面板：`Copilot: Summarize` 总结当前笔记、`Copilot: Explain` 解释选中内容
- 设置里配自己的 API key 和模型

**技巧**：读官方文档时，选中一段直接问"这段话什么意思"，比切出去查快。

## 8. quickadd

**干嘛的**：一键快速捕获想法、建笔记、执行小宏，替代"我先记下来回头整理"。

**核心用法**：
- 设置里添加 QuickAdd：选类型 `Capture`（追加到指定笔记末尾）或 `Template`（用模板建新笔记）
- 给每个 QuickAdd 绑快捷键，如 `Ctrl/Cmd + Shift + J` 速记一条灵感到 `杂记.md`
- `Macro` 类型可串多个动作：建笔记 → 套模板 → 打开

**技巧**：灵感类用 Capture 追加，项目类用 Template 建独立笔记，入口统一走快捷键。

## 9. editing-toolbar

**干嘛的**：编辑器下方常驻格式化工具栏，手机端尤其好用（不用记 Markdown 符号）。

**核心用法**：
- 加粗、标题、列表、待办、代码块、表格、链接，一键插入
- 设置里可自定义按钮顺序和分组

**技巧**：手机上写笔记的主力，配合 QuickAdd 捕获，移动端体验拉满。

## 10. icon-folder

**干嘛的**：给文件夹和笔记换图标，目录一眼可辨。

**核心用法**：
- 右键文件夹 → `Change icon`，搜图标（如 java 选 ☕）
- 图标在文件树和链接处都会显示

**技巧**：只给一级目录加图标，加多了反而乱。

## 11. minimal-settings

**干嘛的**：Minimal 主题的专属设置面板（前提是你用的是 Minimal 主题）。

**核心用法**：
- 调整 Minimal 主题的各种细节：标题样式、列表缩进、引用样式、暗色模式配色
- 和 style-settings 配合，一个管主题专属项，一个管通用项

**技巧**：如果你换了别的主题，这个插件就没用了，可以直接禁用。

---

## 12. table-editor-obsidian（Advanced Tables）

**干嘛的**：表格增强，写 Markdown 表格不再痛苦。

**核心用法**：
- 表格里按 `Tab` 跳到下一单元格、`Enter` 换行，自动对齐竖线
- 命令面板：插入/删除行列、移动行列、按列排序、行列转置
- 支持表格公式（如 = `sum(@row)`），命令 `Evaluate formulas` 计算

**技巧**：整理快捷键对照表、对比表时用它，排版一次成型。

## 13. obsidian-tasks-plugin（Tasks）

**干嘛的**：任务管理，给 `- [ ]` 待办加上日期、优先级、循环，然后跨笔记聚合查询。

**核心用法**：
- 待办写法：`- [ ] 写周报 📅 2026-10-20 ⏫`（📅 截止日期、⏫ 高优先级、🔁 循环）
- 代码块语言选 `tasks`，写查询聚合所有笔记的任务：
  ```tasks
  not done
  sort by due
  ```
- 命令面板 `Tasks: Toggle task done` 快速勾选

**技巧**：日记里随手记 `- [ ]`，再建一个"任务中心"笔记用 tasks 查询全部收拢，按截止日期排序。

## 14. obsidian-kanban

**干嘛的**：看板，拖拽卡片管理任务。

**核心用法**：
- 新建 Kanban 类型笔记，列如"待办 / 进行中 / 完成"，卡片拖拽流转
- 卡片可以是纯文本，也可以 `[[链接]]` 到某篇笔记
- 右键卡片可设日期、标签

**技巧**：适合管项目阶段（如小说引擎的"待开发/开发中/已完成"），比纯待办列表直观。

## 15. omnisearch

**干嘛的**：全文搜索增强，比 Obsidian 自带搜索更快更准。

**核心用法**：
- `Ctrl/Cmd + Shift + F` 唤起，按关键词模糊搜全文
- 支持 PDF 附件内容搜索、图片 OCR 文字搜索
- 搜索结果按相关度排序，支持排除路径

**技巧**：知识库大了以后找东西的主力入口；配合文件命名规范，基本不用翻文件夹。

## 16. recent-files-obsidian（Recent Files）

**干嘛的**：最近打开的文件列表，快速切回。

**核心用法**：
- 侧边栏或命令面板打开最近文件列表，一键跳转
- 设置里可调显示数量、是否排除某些路径

**技巧**：和 Omnisearch 配合：一个管"找得到"，一个管"回得去"。

## 17. obsidian42-brat（BRAT）

**干嘛的**：从 GitHub 直接安装测试版/未上架的插件。

**核心用法**：
- 设置 → BRAT → Add Beta plugin，填 GitHub 仓库地址（如 `作者/插件名`）
- 可一键检查所有 beta 插件的更新

**技巧**：只用来装你信任的作者的测试版；正式版出了就换回社区版，beta 版可能有 bug。

## 18. multi-column-markdown

**干嘛的**：多栏布局，并排显示内容。

**核心用法**：
- 用特定语法把内容分成左右两栏（看插件说明的 callout 写法）
- 适合做对比：左中文右英文、左方案 A 右方案 B

**技巧**：写对比类笔记（RocketMQ vs Kafka 选型）时用，比上下堆表格直观。

## 19. file-cleaner-redux（File Cleaner Redux）

**干嘛的**：扫描并清理没有被任何笔记引用的附件（图片、PDF）。

**核心用法**：
- 命令面板 `File Cleaner Redux: Clean files`，先预览列表再确认删除
- 设置里可指定附件文件夹、排除规则

**技巧**：定期跑一次，知识库附件只会越积越多；删除前看一眼预览，防止误删。

## 20. cmdr（Commander）

**干嘛的**：自定义命令栏，把常用命令放到顺手的位置。

**核心用法**：
- 设置里把任意命令添加到：左侧 ribbon 图标栏、右键菜单、手机端工具栏
- 比如把"QuickAdd 速记""Omnisearch""Git 推送"做成一键按钮

**技巧**：手机端尤其有用——配合 editing-toolbar，常用操作都不用进命令面板翻。

## 21. obsidian-auto-link-title

**干嘛的**：粘贴链接时自动抓取网页标题并补上标题文字，不用手动拼。

**核心用法**：
- 直接粘贴 URL，自动变成带标题的链接
- 抓不到标题时回退为裸链接

**技巧**：收集技术博客、论文链接时省掉复制标题的步骤；内网或反爬页面可能抓不到，属正常。

## 22. periodic-notes（Periodic Notes）

**干嘛的**：周期笔记——日记/周记/月记/季记/年记，和 calendar、templater 配套用。

**核心用法**：
- 设置里为日/周/月记各绑一个模板和存放路径
- calendar 插件点日期时自动按这里的配置建笔记
- 命令面板 `Open daily note` 等快捷命令

**技巧**：你已经有 calendar + templater 了，三个配齐：calendar 负责点日期，periodic-notes 负责建对应周期笔记，templater 负责套模板。周记模板里可以放 dataview 查询，自动汇总本周任务。

## 23. obsidian-hider（Hider）

**干嘛的**：隐藏 Obsidian 界面里的各种 UI 元素（标题栏、状态栏、ribbon 图标栏、滚动条、工具提示、标签页栏等），给你一个干净到近乎空白的写作/阅读界面。

**核心用法**：
- 设置 → Hider，按需开关：隐藏标题栏、隐藏状态栏、隐藏左侧 ribbon、隐藏滚动条、隐藏工具提示、隐藏标签页栏等
- 开关即时生效，反悔随时勾回来，不用重启

**技巧**：你刚装了 Minimal 主题，Hider + Minimal 是官方推荐的极简组合；写长文时再加全屏（F11），专注模式拉满。注意把 ribbon 藏掉后，常用命令就靠快捷键或 Commander/命令面板触发了，留一两个入口，别把自己锁死。

## 24. zenboard（ZenBoard）

**干嘛的**：简单的习惯打卡追踪器（Shadabdullah/obsidian-zenboard v1.0.0），帮你建立和保持日常习惯——比如每天读 30 分钟、写一篇笔记。

**核心用法**：
- 设置里添加习惯项（名称、频率），每天点一下打卡记录
- 仪表盘视图看日历热力图和连续打卡天数

**技巧**：这个插件只在桌面端加载（isDesktopOnly），手机端不出现；习惯别定多，3–5 个能坚持的就行，太多了就变成新的负担。打卡数据存在插件目录下，换设备时记得带走（vault backup 会自动同步）。

## 25. homepage（Homepage）

**干嘛的**：启动时自动打开指定主页的插件（novov/homepage v4.5.0）——主页可以是一篇笔记、画布、Base 或工作区，之后也能随时快速回到主页，不用在文件列表里翻。

**核心用法**：
- 设置 → Homepage，新建一个主页配置：选一篇笔记、勾上启动时打开
- 本库当前配置：主页就是仓库入口 `README.md`，启动时打开并替换所有已打开的笔记；手机端不单独设主页，两端一致
- 一个主页不够时可以建多个，分别设不同的打开方式

**技巧**：主页选入口型笔记（README/总览/MOC）最划算，别选正在写一半的日记——启动时替换掉已打开笔记会打断思路；日记入口还是走 calendar 点日期，主页只负责「启动落点」。

## 插件联动工作流（1+1>2 的组合）

单个插件是工具，组合起来才是工作流：

1. **日记流水线**：calendar（点日期）→ periodic-notes（按配置建日记）→ templater（套每日模板，自动填前后链接）→ tasks（日记里的 `- [ ]` 自动汇总）。

下图是日记流水线四个插件的衔接顺序。

```mermaid
flowchart LR
    A["calendar\n点日期"] --> B["periodic-notes\n按配置建日记"]
    B --> C["templater\n套每日模板，自动填前后链接"]
    C --> D["tasks\n日记里的待办自动汇总"]
```
2. **任务看板**：tasks（写任务）→ dataview（`看板-任务总览` 跨文件汇总未完成）→ kanban（拖拽改状态，写回 markdown）。

下图是任务看板三个插件的衔接顺序。

```mermaid
flowchart LR
    A["tasks\n写任务"] --> B["dataview\n看板-任务总览跨文件汇总未完成"]
    B --> C["kanban\n拖拽改状态，写回 markdown"]
```
3. **知识沉淀**：omnisearch（搜）→ auto-link-title（粘 URL 自动取标题）→ excalidraw（画架构图，`![[图]]` 嵌入笔记）。

下图是知识沉淀三个插件的衔接顺序。

```mermaid
flowchart LR
    A["omnisearch\n搜"] --> B["auto-link-title\n粘 URL 自动取标题"]
    B --> C["excalidraw\n画架构图，嵌入笔记"]
```
4. **定期回顾**：periodic-notes 周记模板里放 dataview 查询（本周完成任务数/新建笔记数），每周自动出一份回顾。

- 新插件先问自己：它跟现有哪个插件联动？联动不上的多半用三次就吃灰。

## dataview 高级查询（配合本库看板食用）

```text
-- 本周新建的笔记
TABLE file.ctime AS 创建时间
FROM ""
WHERE file.ctime >= date(today) - dur(7 days)
SORT file.ctime DESC
```
```text
-- 哪个文件任务最多（欠债榜）
TABLE length(file.tasks) AS 任务数,
      length(filter(file.tasks, (t) => !t.completed)) AS 未完成
FROM ""
WHERE length(file.tasks) > 0
SORT length(filter(file.tasks, (t) => !t.completed)) DESC
LIMIT 10
```

- `dataview` 是查询，`dataviewjs` 是编程；90% 需求 DQL 就够，别一上来就 js。
- `FLATTEN` 展开数组（一篇笔记多个 tag 时逐 tag 统计），`GROUP BY` 做聚合。

## 深化补充（2026-12-22）

更新日期: 2026-12-22

前文逐个介绍了 25 个插件的用途，本节换角度：插件治理——装得越多不越好，启动成本与查询成本要算账。

### 基础知识补充

本库指南共 25 节插件。治理分三步：先盘点哪些插件每天真用、哪些装了没开过；再看每个插件在启动时是否要扫全库（如 dataview 建索引、obsidian-git 查状态）；最后把低频插件设为按需启用。生活类比：工具箱里 25 件工具全挂在腰上，走路都费劲，常用 5 件挂腰上、其余放抽屉。

```mermaid
flowchart TD
    A[盘点25个插件] --> B{近一月用过}
    B -->|否| C[禁用或卸载]
    B -->|是| D{启动时扫全库}
    D -->|是| E[保留但查索引范围]
    D -->|否| F[常驻启用]
```

### 深化知识

**账一：启动成本账（假设值算量级）。** 假设每个插件启动平均花 80 毫秒初始化，25 个全开就是 2 秒；若其中 5 个还要扫全库 287 篇笔记建索引、每篇 2 毫秒，每插件约 0.57 秒，5 个合计约 2.9 秒。禁用 10 个低频插件，启动可省约 0.8 秒加其索引时间。数字为假设，方法是先量再砍：Obsidian 设置里可逐个禁用对比启动感受。

**账二：反例边界。** dataview 查询写在看板里实时执行，查询条件越宽（扫全库加多重过滤）打开看板越卡；本库看板查询不动是既定例外，但新查询应先限定文件夹再过滤。插件互相依赖时禁用一个可能连带失效，禁用前先看它是否被模板或工作流引用。

复算代码（标准库 only，假设值）：

```python
plugins=25; init_ms=80
print('全开初始化毫秒',plugins*init_ms)
print('禁用10个省毫秒',10*init_ms)
print('5个扫库插件索引秒',round(5*287*2/1000,2))
```

### 延伸知识

- 模板与工作流依赖的插件（templater、quickadd）属基础设施，治理时最后动。
- 插件清单与本指南同步维护，增减插件时先改清单再改指南节数。
- 与 [Markdown基础语法](效率工具/Markdown基础语法.md) 衔接：正文写法与插件无关时优先纯 Markdown，换工具不丢内容。

### 小技巧与冷知识

- 判断插件去留看最近使用时间，不看当初装它的理由。
- 启动慢先禁用一半插件二分定位，比逐个猜快。

### 面试与自测（新增1问）

1. Obsidian 启动越来越慢，怎么系统排查是哪个插件拖的？

参考答案：先禁用一半插件看启动是否恢复，二分缩小范围；重点查启动时扫全库建索引的插件。低频插件改为按需启用，常驻只留每天用的。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从插件的启动成本切入，插件不是装得越多越好。生活类比像手机装应用：每个开机自启的应用都拖慢启动，笔记软件同理。概念补齐：社区插件在启动时加载并注册事件，个别插件还会全库扫描索引；排查变慢的标准动作是二分禁用，先全关测基线，再逐个打开定位元凶。

```mermaid
flowchart TD
    A[启动变慢] --> B[全关插件测基线]
    B[全关插件测基线] --> C[二分逐个启用]
    C[二分逐个启用] --> D[定位拖慢插件]
    D[定位拖慢插件] --> E[评估去留]
    E[评估去留] --> F[保留高频插件]
```

### 深化知识

**定量账（示例口径）：** 假设装40个插件、平均每个启动耗时50毫秒，总耗时2秒；若其中3个全库扫描型各耗600毫秒，它们占了1.8秒，砍掉这3个比砍30个轻量插件更有效，符合二八分布。**边界反例：** 插件冲突表现为功能失效而非变慢，如两个插件抢同一快捷键，此时看耗时查不出来，要查快捷键与命令面板注册情况。

复算代码（标准库 only）：

```python
plugins=40;avg_ms=50
print('四十插件总耗时毫秒',plugins*avg_ms)
print('三个重型插件耗时',3*600,'占总耗时比',round(3*600/(plugins*avg_ms),2))
```

### 延伸知识

- 与[Obsidian本体入门](效率工具/Obsidian本体入门.md)衔接：先用好核心插件再考虑社区插件。
- 与[Markdown基础语法](效率工具/Markdown基础语法.md)衔接：插件渲染的底子仍是标准Markdown。

### 小技巧与冷知识

- 装新插件先记下日期与用途，三个月没用就卸载。
- 启动慢先开安全模式对比，一分钟分清是插件还是库本身的问题。

### 面试与自测（新增1问）

1. Obsidian启动变慢，如何快速定位是哪个插件？

参考答案：先全关测基线，再二分逐个启用，耗时跳变的那组里继续二分即可定位。
