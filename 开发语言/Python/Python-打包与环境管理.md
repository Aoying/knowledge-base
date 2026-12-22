---
知识点: Python 打包与环境管理
层级: 基础
适用版本: Python 3.x（工具用法以官方文档为准）
更新日期: 2026-12-22
关联:
  - Python
  - pytest
标签:
  - Python
  - 实践
  - 速查
---

# Python 打包与环境管理

## 1. 核心概念

Java 有 Maven 管依赖与构建、JDK 版本自成体系；Python 的对应面是三件事分开的：**解释器版本、虚拟环境、依赖清单**。环境出问题十有八九是这三层混在了一起：全局 Python 装了一堆包、项目之间互相污染、换台机器装不回来。管理目标就一条：**每个项目的依赖可声明、可重建、可隔离**。

下图是环境管理的三层分工：解释器版本、虚拟环境、依赖清单各管各的。

```mermaid
flowchart TD
    A[三层分开] --> B[解释器版本 用什么 Python 跑]
    A --> C[虚拟环境 包隔离装在哪]
    A --> D[依赖清单 装哪些包 哪个版本]
    B --> E[每个项目依赖可声明 可重建 可隔离]
    C --> E
    D --> E
```

小说引擎的现行口径：项目独立 venv（`townChat/.venv`），依赖以清单文件为准，全局环境不装业务包。本文把这套口径写清，工具细节（命令参数、pyproject 字段）以各工具官方文档为准，不在此写死版本结论。

## 2. 虚拟环境 venv

venv 是官方内置的隔离机制：一个目录里放一份解释器链接 + 独立的 `site-packages`，激活后 `python` / `pip` 指向这份隔离环境。

```bat
:: Windows（引擎本机口径）
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
deactivate
```

- **建环境用 `python -m venv`**，别用裸 `venv` 命令或第三方工具混着来；选哪个解释器建，环境里就是哪个版本——建之前先 `python --version` 确认自己用的是哪个 Python（本机多版本共存时这是头号事故源）。
- 用 `python -m pip` 而不是裸 `pip`：保证 pip 和当前解释器是同一家，裸 `pip` 指向另一个 Python 是经典环境串味。
- `.venv` 不进版本库（进 `.gitignore`），它可由清单随时重建；进库的是清单，不是环境本身。
- IDE（PyCharm/VS Code）要手动把解释器指到项目 `.venv`，否则编辑器里不报红、命令行跑起来缺包，两边各说各话。

## 3. pip 与 requirements

```bash
python -m pip install sqlalchemy pydantic
python -m pip freeze > requirements.txt     # 导出当前环境的精确版本
python -m pip install -r requirements.txt    # 按清单重建
```

- `pip freeze` 导出的是**全量精确锁定**（含间接依赖），适合"把本机能跑的状态原样搬走"；手写 requirements 只列直接依赖并给版本范围，适合长期维护的项目声明。两种口径别混用一份文件：引擎这种个人长期项目，建议直接依赖手写维护 + 定期 freeze 出一份锁定备份。

下图是声明与锁定的分工：手写 requirements 是项目声明，pip freeze 是锁定备份。

```mermaid
flowchart TD
    A[把本机状态原样搬走] --> B[pip freeze 全量精确锁定 含间接依赖]
    C[长期维护项目声明] --> D[手写 requirements 只列直接依赖并给版本范围]
    B --> E[定期 freeze 出一份锁定备份]
    D --> E
    D --> F[版本约束 锁死 下限 兼容版本锁大版本放开小版本]
```
- 版本约束写法：`a == b` 锁死、`>=` 下限、`~=` 兼容版本（`~=2.0` 表示 `>=2.0, <3.0`）。关键依赖（SQLAlchemy、pydantic 这类大版本间 API 有差异的）建议锁大版本范围，别裸名不带约束——某天重建环境装到新大版本，代码在无人值守时悄悄失效。
- 装不上先查三件事：是不是在 venv 里、pip 对应的解释器版本对不对、是不是拿了没激活的环境在装。

## 4. pyproject.toml

`pyproject.toml` 是现在的统一项目元数据文件（构建、依赖、工具配置都往里收），逐步取代 `setup.py` + 多个散配置文件：

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[project]
name = "novel-tool"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "sqlalchemy>=2.0,<3.0",
    "pydantic>=2.0,<3.0",
]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- 对引擎这种**应用型项目**（不发布到 PyPI），pyproject 的主要价值是把依赖声明和各工具配置（pytest、ruff 等）收进一个文件、给编辑器和后续工具一个统一入口；不必为了"正规"硬套打包发布流程。
- `dependencies` 是给打包工具看的声明，与 requirements.txt 的分工：pyproject 写"项目需要什么"，锁定文件写"这次到底装了哪一版"。用 uv/pip-tools 这类工具时由工具从 pyproject 生成锁定，别手工维护两份还让它们打架。

## 5. uv 简介

uv 是近年来主流的 Rust 编写的 Python 包与项目管理工具，一个二进制覆盖建环境、装依赖、锁定、跑脚本，还能管理 Python 解释器版本本身；速度是它的主要卖点。对引擎的定位建议：

- **值得试，不必急着迁移**：新项目可以直接用 uv 起（`uv init` / `uv add sqlalchemy` / `uv run`），工作流比 pip + venv 更顺。
- 已稳定的 `townChat/.venv` + requirements 口径不要为了换工具推翻——迁移的收益是速度和锁定文件，成本是全队（虽然就一个人）习惯与脚本改动。真要迁，先在一个小脚本项目上验证 `uv run` 与现有 IDE 配置是否顺手，再动引擎。
- uv 的具体命令与配置以官方文档为准，工具迭代快，本文不写死命令清单。

## 6. 常见误区

- **往全局 Python 装业务依赖**：短期省事，长期串味；判断标准是——这个包换个项目还用吗，不用就只配装进项目 venv。
- **只装不记**：手敲 `pip install` 装上了却没写进任何清单，环境即成一次性用品。养成"装完立刻更新清单"的习惯，或用会自动改清单的工具（如 `uv add`）。
- **拿 freeze 的产物当项目声明长期维护**：里面混着一堆间接依赖与本机偶然装的包，别人（或未来的自己）看不出哪些是真需要的；定期回看、给直接依赖补注释分组。
- **多个项目共用一个 venv**：省磁盘，赔隔离；升级一个项目的依赖打坏另一个，是迟早的事。
- **`.venv` 整个拷给另一台机器**：路径与解释器链接写死在里面，拷过去多半是坏的；搬运永远走"清单 + 重建"。

下图是搬运环境的正确走法：不拷 venv，走清单加 rebuild。

```mermaid
flowchart TD
    A[搬运环境] --> B[整个拷 venv 路径与解释器链接写死 拷过去多半是坏的]
    A --> C[清单加 rebuild]
    C --> D[新机器建 venv]
    D --> E[按清单重建安装依赖]
    E --> F[可重建 环境不进版本库 清单进版本库]
```

## 原理剖析

本节只把原文已有章节给出的结论拆开讲清机制：不引入新命令/参数，不补新数字，数字一律复用原文已核验的定量表述；凡原文没展开的点，文中明确标注，不作定论。

### 1. 三层分离：解释器版本、虚拟环境、依赖清单

原文第 1 节把 Python 的环境管理拆成三件分开的事：解释器版本、虚拟环境、依赖清单；环境出问题十有八九是这三层混在了一起——全局 Python 装了一堆包、项目之间互相污染、换台机器装不回来。管理目标就一条：每个项目的依赖可声明、可重建、可隔离。三层各管各的：解释器版本决定“用什么 Python 跑”，虚拟环境决定“包隔离装在哪”，依赖清单决定“装哪些包、哪个版本”。混在一起的典型症状是“本机能跑、换台机器装不回来”：包是全局装的，清单里没有，换机器时没有任何记录能重建出同一套环境。小说引擎的现行口径就是三层分开的落地：项目独立 venv（`townChat/.venv`），依赖以清单文件为准，全局环境不装业务包（原文第 1 节）。

### 2. venv 的隔离机制：解释器链接加独立 site-packages

venv 是官方内置的隔离机制：一个目录里放一份解释器链接 + 独立的 `site-packages`，激活后 `python` / `pip` 指向这份隔离环境（原文第 2 节）。“链接”二字是关键：.venv 里不是复制了一份 Python，而是指向建环境时选定的那个解释器——选哪个解释器建，环境里就是哪个版本，建之前先 `python --version` 确认自己用的是哪个 Python（原文第 2 节）。隔离的边界是 `site-packages`：装进项目 venv 的包只活在这个目录里，全局 Python 看不到，别的项目也看不到。用 `python -m pip` 而不是裸 `pip`，是为了保证 pip 和当前解释器是同一家——裸 `pip` 指向另一个 Python 是经典环境串味（原文第 2 节）。IDE 要手动把解释器指到项目 `.venv`，否则编辑器里不报红、命令行跑起来缺包，两边各说各话（原文第 2 节）。原文未展开：激活脚本具体改了哪些环境变量，文中不作定论。

### 3. 声明与锁定：pyproject 写“需要什么”，锁定文件写“装了哪一版”

原文第 4 节的分工是：`dependencies` 是给打包工具看的声明，与 requirements.txt 的分工是 pyproject 写“项目需要什么”，锁定文件写“这次到底装了哪一版”。用 uv/pip-tools 这类工具时由工具从 pyproject 生成锁定，别手工维护两份还让它们打架（原文第 4 节）。`pip freeze` 导出的是全量精确锁定（含间接依赖），适合“把本机能跑的状态原样搬走”；手写 requirements 只列直接依赖并给版本范围，适合长期维护的项目声明（原文第 3 节）。两种口径别混用一份文件：引擎这种个人长期项目，建议直接依赖手写维护 + 定期 freeze 出一份锁定备份（原文第 3 节）。锁文件要进版本库，`.venv` 不进：锁文件不提交，清单就只是“建议”，重建时装到哪个版本全看当天 PyPI 上有什么（引自原文小技巧节）。原文未展开：uv.lock 与 requirements.txt 两种锁定格式之间的具体转换细节，文中不作定论。

### 4. 版本约束的语义：`a == b`、>=、~=

原文第 3 节给出三种约束写法：`a == b` 锁死、`>=` 下限、`~=` 兼容版本（`~=2.0` 表示 `>=2.0, <3.0`）。语义差别在“允许变的范围”：`a == b` 不允许变，`>=` 只设下限、上不封顶，`~=` 锁住大版本、放开小版本。原文第 4 节的 pyproject 示例正是 `~=` 的落地：`"sqlalchemy>=2.0,<3.0"` 与 `"pydantic>=2.0,<3.0"`，即大版本锁在 2.x，小版本随行。关键依赖（SQLAlchemy、pydantic 这类大版本间 API 有差异的）建议锁大版本范围，别裸名不带约束——某天重建环境装到新大版本，代码在无人值守时悄悄失效（原文第 3 节）。版本约束写进清单才算数：只装不记，手敲 `pip install` 装上了却没写进任何清单，环境即成一次性用品（原文第 6 节）。

## 实战案例

### 案例一：裸 pip 装上了包，python 一 import 却报找不到

- **现象**：命令行 `pip install sqlalchemy` 显示装上了，`python -c "import sqlalchemy"` 却报 ModuleNotFoundError；编辑器里不报红，命令行跑起来缺包。
- **排查**：先看是不是拿了没激活的环境在装（原文第 3 节“装不上先查三件事”：是不是在 venv 里、pip 对应的解释器版本对不对、是不是拿了没激活的环境在装）。根子在原文第 2 节：用 `python -m pip` 而不是裸 `pip`，保证 pip 和当前解释器是同一家，裸 `pip` 指向另一个 Python 是经典环境串味。定位手法是看解释器路径，不看提示符：`python -c "import sys; print(sys.executable)"` 直接告诉你现在用的解释器路径，Shell 提示符前的 `(.venv)` 可以被 `--prompt` 自定义、也可能被 IDE 隐藏，提示符说在环境里、解释器路径说不在时，以解释器路径为准（引自原文小技巧节）。
- **结论**：建环境之前先 `python --version` 确认自己用的是哪个 Python（原文第 2 节、原文参考答案第 1 条的口径）；装包永远用 `python -m pip`，装完立刻更新清单（原文第 6 节）。IDE 也要手动把解释器指到项目 `.venv`，否则编辑器和命令行各说各话（原文第 2 节）。

### 案例二：.venv 整个拷给另一台机器，拷过去是坏的

- **现象**：把 `townChat/.venv` 整个目录拷到另一台机器，激活后 python 指向的还是旧机器的路径，import 全部失败。
- **排查**：`.venv` 里路径与解释器链接是写死的，拷过去多半是坏的（原文第 6 节）。venv 的隔离机制决定了这一点：目录里放的是解释器链接 + 独立的 `site-packages`（原文第 2 节），链接指向的是建环境那台机器上的解释器路径，换机器后路径不存在，环境自然是坏的。搬运永远走“清单 + 重建”：.venv 不进版本库（进 .gitignore），进库的是清单，不是环境本身（原文第 6 节、原文参考答案第 3 条的口径）。
- **结论**：新机器上按清单重建：`python -m venv .venv`，激活后 `python -m pip install -r requirements.txt`（原文第 2 节的命令口径）；或用 `uv sync` 按 `uv.lock` 精确同步（引自原文小技巧节）。重建后先跑 `pip check` 验已装包之间的依赖是否自洽，再跑测试（引自原文小技巧节）。锁文件进版本库，别人 clone 后就能一键重建出同样的环境（引自原文小技巧节）。

## 小技巧与冷知识

【小技巧】装包之前先空跑一遍：`pip install --dry-run -r requirements.txt` 只算依赖、不真装，能提前看到会装哪些包、哪些版本冲突；装完再跑 `pip check`，它会验已装包之间的依赖是否自洽。重建环境后先 `pip check` 再跑测试，依赖冲突早发现比测试跑一半报 ImportError 省事得多。

【小技巧】对来源有要求时用哈希锁定：`pip install --require-hashes -r requirements.txt` 要求清单里每行都带 `--hash=sha256:...`，下载的包哈希对不上就拒绝安装，防中间人篡改。哈希可以用 `pip-compile --generate-hashes`（pip-tools）自动生成；内网可信源没必要上这套，公网拉包、或要给别人交付可复现环境时再上。

【小技巧】换镜像源写进配置，别每次命令后贴 `-i`：`pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple`，或设环境变量 `PIP_INDEX_URL`，本地和 CI 用同一份配置。命令行临时加 `-i` 只适合一次性的试装，长期靠它等于把源地址散在每个人的 shell 历史里，换源时没人记得全。

【小技巧】系统 Python 报 `externally-managed-environment` 时别加 `--break-system-packages` 绕过去：Debian 12、Ubuntu 23.04 之后的系统 Python 归 apt 管，pip 直接往里装包会和系统包打架，PEP 668 才加了这道锁。正确的反应是建个 venv 再装，`--break-system-packages` 是"我知道风险"的开关，不是"修好了"的开关。

【小技巧】新建 venv 时顺手把 pip 升到最新：`python -m venv --upgrade-deps .venv` 会在建环境时就把 pip 和 setuptools 升到最新版；旧 pip 可能认不出新格式的 wheel、或解析新版依赖元数据失败。装包报错先看 pip 版本，比先怀疑包本身更划算，`python -m pip install -U pip` 是环境出问题时的第一步排查。

【小技巧】判断当前在哪个环境看 `sys.executable`，别只看提示符：`python -c "import sys; print(sys.executable)"` 直接告诉你现在用的解释器路径，`echo $VIRTUAL_ENV` 看激活的是哪个 venv。Shell 提示符前的 `(.venv)` 可以被 `--prompt` 自定义、也可能被 IDE 隐藏，提示符说在环境里、解释器路径说不在时，以解释器路径为准。

【小技巧】requirements 文件可以拆分：基础依赖放 `requirements.txt`，开发依赖放 `requirements-dev.txt`，开头用 `-r requirements.txt` 包含基础；再用 `-c constraints.txt` 统一钉间接依赖的版本上限，`-c` 只约束版本、不装新包。拆分后"生产装什么、开发多装什么"一目了然，比一个文件里混着 dev 包、还靠注释分组干净得多。

【小技巧】本地开发自己的包用可编辑安装：`pip install -e .` 把项目以"指向源码目录"的方式装进环境，改代码不用重新安装，import 的就是正在写的源码。配合 pyproject 里 `[project] name` 的声明，测试和脚本都能直接 import 项目包；不发布到 PyPI 的应用型项目同样能用这招，不必等"打包发布"才用。

【小技巧】开发依赖用 extras 分组，别塞进主 dependencies：pyproject 里 `[project.optional-dependencies]` 写 `dev = ["pytest", "ruff"]`，装时 `pip install ".[dev]"` 一次装齐。生产环境只装主依赖、开发环境再加 `[dev]`，同一份声明、两套安装组合；把 pytest 写进主依赖等于让生产环境也背上测试工具。

【小技巧】锁文件要进版本库，`.venv` 不进：`requirements.txt` 或 `uv.lock` 提交上去，别人 clone 后 `pip install -r requirements.txt` 或 `uv sync` 就能一键重建出同样的环境。锁文件不提交，清单就只是"建议"，重建时装到哪个版本全看当天 PyPI 上有什么；进库的是"这次到底装了哪一版"的证据，不是环境目录本身。

【小技巧】`uv sync` 是精确同步，会删多余的包：它按 `uv.lock` 把环境调成和锁文件完全一致，锁文件里没有的包会被删掉；只想追加、不想删包时用 `uv pip install`。刚从 pip 切到 uv 的人最容易在这里翻车——`uv sync` 之后发现之前手装的包不见了，那不是 bug，是"同步"这个词的本意。

【小技巧】解释器版本也要钉，别只钉包版本：项目根目录放一个 `.python-version` 文件写 `3.12`，uv 和 pyenv 会自动按它选用解释器建环境。requirements 只管包的版本，Python 小版本一换（比如 3.11 升 3.12），某些包的 wheel、语法支持都会跟着变；包和解释器两个版本都钉死，重建才真的可复现。

【小技巧】装包失败先怀疑缓存：`pip cache purge` 清掉本地 wheel 缓存，或加 `--no-cache-dir` 不用缓存重装一次。缓存里的 wheel 损坏、或源换了但缓存还留着旧包时，报错信息往往和真实原因对不上；清缓存是"装不上"排查里成本最低的一步，比换源、升级 pip 都便宜。

【小技巧】升级依赖一次只升一个，升完跑测试：`pip list --outdated` 先看哪些包落后了，再一个一个 `pip install -U 包名` 升级，每升一个跑一遍测试。`pip install -U` 后面不带包名会把所有包全升上去，某个大版本一变、测试全红，根本定位不到是谁干的；升级是改动，改动就要一次只改一处。

【冷知识】venv 是 PEP 405，Python 3.3 才进标准库：在此之前隔离环境靠第三方 virtualenv（2007 年就有了）；pip 也是 PEP 453（Python 3.4）靠 ensurepip 才随解释器自带。也就是说 Python 的"官方环境管理"满打满算只有十多年历史，Java 的 Maven 2004 年就发布了，Python 的包管理是后补的课。

【冷知识】pyproject.toml 是两步定下来的：PEP 518（2016 年）只定了"用 pyproject.toml 这个文件放构建配置"，项目元数据（名字、版本、依赖）是 PEP 621（2020 年）才放进 `[project]` 表的。在此之前一个项目要散着 setup.py、setup.cfg、requirements.txt、MANIFEST.in 四五个文件，pyproject 是把它们收拢成一个文件的第二次尝试。

【冷知识】uv 是 2024 年 2 月发布的，由 Astral 公司（ruff 的作者 Charlie Marsh 创办）用 Rust 编写：它一个二进制覆盖了建环境、装依赖、锁定、跑脚本，还能管理解释器版本本身。uv 出现之前，Python 生态是 pip、venv、pip-tools、virtualenv、pyenv 各管一摊，uv 的卖点之一就是把这几件工具收进一个命令。

【冷知识】pip 的名字是个递归缩写："pip installs packages"，和 GNU 的"GNU's Not Unix"一个套路。wheel 格式则是 PEP 427（2012 年）才定下来的，在此之前分发只有源码包（sdist，tar.gz），装包时要在本机现场编译 C 扩展，没编译器就装不上；wheel 让"下载即用"成为默认，编译只在打包方做一次。

【冷知识】requirements.txt 这个文件名没有任何标准规定：它只是社区约定俗成的名字，pip 本身只认 `-r` 后面给的文件名，叫它 deps.txt、prod.txt 也一样能用。真正被标准化的反而是 pyproject.toml（PEP 518/621），requirements.txt 至今仍是"大家都这么叫"的约定，不是规范。

## 面试与自测

1. 建 venv 之前为什么要先确认 python --version？装包为什么要用 python -m pip 而不用裸 pip？
2. pip freeze 的产物和手写 requirements 各适合什么场景？为什么不能混用一份文件？
3. .venv 为什么不能整个拷给另一台机器？正确的搬运方式是什么？

### 参考答案

1. 因为选哪个解释器建，环境里就是哪个版本；本机多版本共存时，建之前不确认自己用的是哪个 Python 是头号事故源。用 python -m pip 而不是裸 pip，是为了保证 pip 和当前解释器是同一家——裸 pip 指向另一个 Python 是经典环境串味。
2. pip freeze 导出的是全量精确锁定（含间接依赖），适合“把本机能跑的状态原样搬走”；手写 requirements 只列直接依赖并给版本范围，适合长期维护的项目声明。两种口径别混用一份文件；引擎这种个人长期项目，建议直接依赖手写维护 + 定期 freeze 出一份锁定备份。
3. 因为 .venv 里路径与解释器链接是写死的，拷过去多半是坏的。搬运永远走“清单 + 重建”：.venv 不进版本库（进 .gitignore），进库的是清单，不是环境本身。

## 7. 关联知识

- [Python](开发语言/Python/Python.md)：语言基础与总索引
- [pytest 实战](开发语言/Python/pytest.md)：测试环境同样跑在这套 venv 与清单之上
- [SQLAlchemy](开发语言/Python/SQLAlchemy.md)、[pydantic 数据校验](开发语言/Python/pydantic.md)：清单里最该锁大版本的两个依赖

## 8. 一句话总结

环境管理就三句话：项目独占一个 venv、依赖只认清单文件、换机器永远重建不拷贝；uv 让这套流程更快，但纪律比工具重要。

## 深化补充一（2026-12-22）

### 基础知识补充

本节讲依赖锁定与传递依赖。生活案例：装修清单只写了买沙发，没写沙发要配的脚垫品牌，换家店配的脚垫尺寸就变了。逐步看：直接依赖 5 个，每个平均带 4 个传递依赖，实际安装约 25 个包；只锁直接依赖版本，传递依赖随上游发布漂移，今天能装明天可能装出不兼容组合。锁文件把整棵依赖树版本与哈希钉死，复现才可靠。

```mermaid
flowchart TD
    A[声明直接依赖] --> B[解析传递依赖树]
    B --> C[生成锁文件钉版本与哈希]
    C --> D[任意机器同装一份]
```

### 深化知识

**定量账：** 依赖树深度常达 4 到 6 层，节点数十到数百；任一节点发新版都可能改变解析结果。锁文件加哈希校验还能防包被篡改：哈希对不上直接拒绝安装。虚拟环境隔离成本是每项目一份解释器与包目录，磁盘几百 MB 级，换来的是项目间版本互不打架，这笔账在多项目时稳赚。

**反例边界：** 锁死全部版本后安全补丁也不会自动进来，锁文件需要定期主动更新并跑回归；只锁不用等于把漏洞也锁住。

复算代码（标准库 only）：

```python
tree={f'直接依赖{i}':[f'传递{j}' for j in range(4)] for i in range(5)}
direct=len(tree)
transitive=sum(len(v) for v in tree.values())
print('直接依赖',direct,'传递依赖',transitive,'总安装',direct+transitive)
```

### 延伸知识

- 环境隔离与容器化衔接见[Docker](工程实践/运维/Docker.md)。依赖声明的工程规范对照[Maven与依赖管理](工程实践/Maven与依赖管理.md)。

### 小技巧与冷知识

- 锁文件提交进仓库，虚拟环境目录不提交。
- 区分运行依赖与开发依赖，生产镜像只装运行依赖瘦身。

### 面试与自测（新增1问）

1. 只锁直接依赖为什么仍不可复现？

参考答案：传递依赖未钉版本会随上游发布漂移，解析结果随时间变化；须用锁文件钉整棵依赖树版本与哈希。

## 深化补充二（2026-12-22）

### 基础知识补充

本节从传递依赖切入，你装的远不止你写的那几个。生活案例逐步算：项目直接依赖5个包，每个平均带出约9个传递依赖。第一步传递依赖约45个，第二步加上直接依赖共约50个包，第三步任何一个传递依赖发新版都可能改变行为，所以锁文件要把全部版本钉死。

```mermaid
flowchart TD
    A[直接依赖5个] --> B[每包带9个]
    B[每包带9个] --> C[传递约45个]
    C[传递约45个] --> D[共约50个包]
    D[共约50个包] --> E[锁文件钉版本]
```

### 深化知识

**定量账：** 锁文件记录的是整棵依赖树的精确版本与哈希，复现环境靠它而非只靠直接依赖清单。**边界：** 锁文件跨平台可能装不上带二进制轮子的包，团队多平台时要在各平台各生成一份或用通用解析。

复算代码（标准库 only）：

```python
direct=5
trans=direct*9
print('传递依赖',trans,'总包数',direct+trans)
```

### 延伸知识

- 与[Python](开发语言/Python/Python.md)衔接：环境隔离是Python工程化的基本盘。
- 与[pytest](开发语言/Python/pytest.md)衔接：锁版本后测试结果才可复现可对比。

### 小技巧与冷知识

- 直接依赖写范围、锁文件钉精确版，分工明确。
- 升级依赖一次只动一个，出问题好定位。

### 面试与自测（新增1问）

1. 直接依赖5个、每个带9个传递依赖，共多少包？

参考答案：5加45等于50个包。

## 深化补充三（2026-12-22）
### 基础知识补充
本节分清 wheel 与 sdist：一个是预制菜，一个是生鲜食材。生活案例像买家具，wheel 是组装好的成品，sdist 是板材加图纸要自己装。逐步算 10 台机器装一个含 C 扩展的包：第一步 sdist 每台现场编译约 120 秒，总耗时 1200 秒，还可能因缺编译器失败；第二步 wheel 每台解压安装约 5 秒，总耗时 50 秒；第三步差距 24 倍。wheel 文件名里的平台与 Python 版本标签，就是成品的适用规格，规格不对装不上。
```mermaid
flowchart TD
    A[源码包需现场编译] --> B[wheel 预先编译好]
    B[wheel 预先编译好] --> C[标签标明适用平台]
    C[标签标明适用平台] --> D[匹配才可安装]
    D[匹配才可安装] --> E[部署速度差数量级]
```
### 深化知识
定量账：纯 Python 包两者差别不大，含编译扩展时 wheel 省时且可复现；发包时同时提供两者，wheel 覆盖主流平台，sdist 兜底冷门平台。边界：wheel 标签如 cp311 与 cp312 不通用，升级 Python 大版本要等新 wheel；反例是本地能装、服务器装不上，多半是平台标签不匹配退回 sdist 编译又缺工具链。易错点：把 wheel 当源码改，改完不重打包等于没改；私有包用内部索引托管 wheel 才能享受加速。
```python
machines = 10
sdist_total = machines * 120
wheel_total = machines * 5
print(sdist_total, wheel_total)
```
复算输出 1200 50，与手算一致。
### 延伸知识
- [Python](开发语言/Python/Python.md)：包管理与环境的基础。
- [工程实践/Shell/生产级Shell脚本](工程实践/Shell/生产级Shell脚本.md)：部署脚本的可靠性要求。
### 小技巧与冷知识
- 部署慢先看是不是在现场编译，换 wheel 立竿见影。
- 锁定文件里记录 wheel 哈希，防供应链替换。
### 面试与自测
问题：wheel 与 sdist 的根本区别是什么？
**参考答案**：wheel 是预编译的二进制分发包，标签标明适用的 Python 版本与平台，安装只是解压；sdist 是源码包，安装时要在目标机现场构建，慢且依赖编译工具链。
