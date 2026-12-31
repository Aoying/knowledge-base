---
知识点: Windows 常用命令
层级: 基础
适用版本: 通用
更新日期: 2026-12-31
关联:
  - 工程实践知识点地图
  - Linux与Shell
标签:
  - 运维
  - 速查
---

# Windows 常用命令

> 每晚 20:30 自动补充完善。PowerShell 优先，cmd 备注差异。

## 文件与目录

```powershell
dir / ls                 # 列目录（PS 用 ls/ dir 都是 Get-ChildItem 别名）
cd ~                     # 回用户目录
mkdir newdir             # 新建目录
del file.txt / rm        # 删文件；rmdir /s /q dir  删目录树
copy a b / cp            # 复制；move / mv  移动/重命名
type file.txt / cat      # 看文件内容
findstr "关键字" *.log   # 文件内搜索（PS 可用 Select-String）
tree /f                  # 树形列目录
```

## 网络

```powershell
ipconfig /all            # IP 配置
ping -n 4 host           # ping 4 次
tracert host             # 路由跟踪
netstat -ano | findstr 8080   # 查占用 8080 的进程 PID
nslookup domain          # DNS 查询
```

## 进程与服务

```powershell
tasklist | findstr java        # 进程列表过滤
taskkill /F /PID 1234         # 强杀进程；taskkill /F /IM java.exe
Get-Process java | Stop-Process -Force   # PS 写法
sc query state= all           # 服务列表
net start / net stop 服务名   # 启停服务
```

## 系统信息

```powershell
systeminfo                    # 系统概要（cmd/PS 通用）
winver                        # 弹窗看版本
echo %USERNAME% / $env:USERNAME
set                           # 环境变量列表（cmd）；PS 用 Get-ChildItem Env:
where python                  # 找可执行文件路径
```

## 包管理 winget

```powershell
winget search ollama
winget install Ollama.Ollama
winget upgrade --all          # 全部升级
winget list                   # 已安装列表
```

## 实用组合

```powershell
# 查端口占用并杀掉
$pid=(Get-NetTCPConnection -LocalPort 8080).OwningProcess; Stop-Process -Id $pid -Force
# 批量重命名
Dir *.txt | Rename-Item -NewName { $_.Name -replace '.txt','.md' }
# 看大文件尾部（日志）
Get-Content app.log -Tail 50 -Wait
```

## 常见坑

1. **中文乱码**：cmd 默认 GBK。`chcp 65001` 切 UTF-8；PowerShell 7 默认 UTF-8 无此问题。
2. **PowerShell 执行策略**：脚本跑不起来先 `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`。
3. **路径空格**：`"C:\Program Files\xxx"` 加引号；`&` 调用带空格路径的可执行文件。
4. **换行符 CRLF**：跨平台脚本注意 `\r`，Git 仓库设 `core.autocrlf=true`（Windows 推荐）。
5. **管理员权限**：改 hosts、看系统进程等需要管理员终端（右键以管理员身份运行）。

## 疑难杂症

### 1. WSL2 里连不上 Windows 上的服务
- **现象**：Windows 上起了个服务（localhost:8080），WSL2 里 curl 不通。
- **原因**：WSL2 是独立虚拟网卡，和 Windows 不在同一个 localhost。
- **解决**：WSL2 里用 `$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')` 拿 Windows 宿主机 IP；或在 Windows 防火墙给 WSL 网段放行。

### 2. winget 安装卡住或找不到包
- **现象**：`winget install` 一直转圈，或提示找不到包。
- **原因**：默认源在国外，网络差；或包名不对。
- **解决**：先 `winget search` 确认包名/Id；换源或挂代理；急用直接去 GitHub Releases 下安装包。

## PowerShell 进阶

```powershell
# 找最吃内存的 5 个进程
Get-Process | Sort-Object WS -Descending | Select-Object -First 5 Name, WS

# 递归找大文件（>100MB）
Get-ChildItem -Recurse -File | Where-Object Length -gt 100MB | Sort-Object Length -Descending

# 并行执行（PS7+，多核跑批处理）
1..10 | ForEach-Object -Parallel { Invoke-RestMethod "https://api/api/$_" } -ThrottleLimit 5

# 查端口占用并杀掉
Get-NetTCPConnection -LocalPort 8080 | Select-Object OwningProcess
Stop-Process -Id <pid> -Force

# 环境变量（当前会话 / 永久）
$env:PATH += ";D:\tools"
[Environment]::SetEnvironmentVariable("FOO","bar","User")
```

- `Where-Object`、`Sort-Object`、`Select-Object` 是三件套，管道思维和 Linux 的 `grep|sort|head` 对应。
- PS5.1 和 PS7 语法有差（`-Parallel` 只有 7+ 有），写脚本前先 `$PSVersionTable`。

## 定时任务 schtasks

```cmd
:: 每天 7:30 跑脚本
schtasks /create /tn "MorningReport" /tr "D:\scripts\report.bat" /sc daily /st 07:30
:: 开机自启
schtasks /create /tn "OllamaServer" /tr "ollama serve" /sc onstart /ru SYSTEM
:: 查 / 删 / 立即跑一次
schtasks /query /tn "MorningReport"
schtasks /delete /tn "MorningReport" /f
schtasks /run /tn "MorningReport"
```

- 图形界面是 `taskschd.msc`，命令行适合写进部署脚本。
- 批处理里注意：`%date%` 格式随系统区域变，写日志文件名用 PowerShell 的 `Get-Date -Format yyyyMMdd` 更稳。

## WSL2 进阶

```bash
# systemd（新版 WSL 默认开，可跑 docker）
sudo systemctl status docker
# 和 Windows 互访文件
/mnt/c/Users/ao/Documents        # WSL 看 Windows
\\wsl$\Ubuntu\home\ao          # Windows 看 WSL
# 内存限制（%USERPROFILE%\.wslconfig）
[wsl2]
memory=16GB
processors=8
```

- `.wslconfig` 改完 `wsl --shutdown` 重启生效。
- 代码放 WSL 文件系统里（`~/code`），别放 `/mnt/c`（跨文件系统慢 10 倍，见 Docker 疑难杂症）。

## 基础知识补强

### 核心概念与术语

- 先分清三个东西：终端（窗口程序，如 Windows Terminal）、Shell（解释命令的程序，如 PowerShell、cmd）、命令（真正干活的程序或内置命令）。
- cmd 是老式命令提示符，语法来自 DOS 年代；PowerShell 是现代 Shell，处理的是 .NET 对象而不是纯文本。
- 对象管道是 PowerShell 的核心模型：命令输出的对象带属性，后一个命令直接按属性名取值，不用切字符串。
- 命令的两种来源：内部命令（Shell 自带，如 `cd`、`dir`）和外部程序（如 `git.exe`、`ping.exe`），后者在 PATH 里找。
- PATH：系统找可执行文件的目录清单，一个目录找不到就试下一个，全找不到才报「不是内部或外部命令」。
- 环境变量：Shell 和子进程继承的键值对配置，如 `PATH`、`TEMP`、`USERNAME`；分用户级和系统级两层，系统级要管理员才能改。
- 当前目录：相对路径的参照点，提示符里显示的就是它；每个盘符在 cmd 里还有自己记的当前目录。
- 相对路径与绝对路径：`.\` 是当前目录，`..` 是上级目录，`\` 开头是当前盘根目录，`C:\` 是写死盘符的绝对路径。
- 重定向：把命令的输出送到文件或别处；错误输出是单独的一条通道（stderr），可以单独重定向。
- 退出码（exit code）：命令结束时给出的数字，0 表示成功，非 0 表示失败，脚本靠它判断成败。
- 批处理（.bat/.cmd）是给 cmd 的脚本，PowerShell 脚本是 .ps1，两者语法不通用，别混写。
- 管理员与普通权限是两种令牌：同一条命令在管理员终端能过、普通终端报拒绝访问，通常是权限问题而不是命令错误。

### 基础语法与用法

先认识提示符和最基础的日常操作：

```powershell
# 看自己在哪、目录里有什么
pwd                       # 显示当前目录（Get-Location）
Get-ChildItem             # 列目录，dir / ls 都是它的别名
Get-ChildItem -Force      # 连隐藏文件一起列
cd D:\work                # 切目录；PowerShell 跨盘不用加参数
cd ..                     # 回上级；cd ~ 回用户目录

# 看文件内容与清屏退出
Get-Content a.txt         # 看全文，cat / type 是别名或 cmd 等价物
Get-Content a.txt -TotalCount 20   # 只看前 20 行
cls                       # 清屏
exit                      # 关闭当前 Shell
```

cmd 与 PowerShell 的路径差异（最常踩）：

```cmd
:: cmd 写法
cd /d D:\work             :: cmd 切盘必须加 /d，否则只切了目录没换盘
D:                        :: 单独一行盘符加冒号 = 换盘
echo %PATH%               :: cmd 用 %变量名% 读环境变量
set FOO=bar               :: cmd 设置变量（仅当前窗口有效）
```

```powershell
# PowerShell 写法
$env:PATH                 # PS 读环境变量用 $env: 前缀
$env:FOO = "bar"          # PS 设置变量（仅当前会话有效）
Get-Command git           # 看命令来自哪个文件（等价 where git）
Get-Help Get-Process      # 查命令自带帮助，-Examples 只看例子
Get-History               # 本会话执行过的命令
```

重定向与管道（两种 Shell 通用部分）：

```powershell
dir > list.txt            # 标准输出写进文件（覆盖）
dir >> list.txt           # 追加到文件末尾
ping host > out.txt 2>&1  # cmd 写法：错误输出也并进同一个文件
Get-Process | Where-Object CPU -gt 100 | Select-Object Name, CPU
Get-Process | Measure-Object   # 统计管道里对象的个数
notepad (Get-Command git).Source   # 把上条命令的结果当参数用
```

通配符与引号规则：

```powershell
Get-ChildItem *.log             # * 任意多个字符
Get-ChildItem app?.log          # ? 任意单个字符
Copy-Item "C:\Program Files\a.txt" .   # 路径带空格必须加引号
.\run.ps1                       # 当前目录的脚本要写 .\ 前缀，PS 不自动找当前目录
& "C:\Program Files\app\app.exe"   # & 是调用运算符，执行引号里的程序路径
```

退出码的读法：

```powershell
git status
$LASTEXITCODE             # PS 里外部程序的退出码；成功为 0
$?                        # 上一条命令是否成功（True/False）
```

```cmd
git status
echo %ERRORLEVEL%         :: cmd 里的等价物
```

查信息的基础命令补齐：

```powershell
Get-Service | Where-Object Status -eq Running   # 正在跑的服务
Get-ComputerInfo OsName, OsVersion              # 系统与版本信息
Test-Path D:\work\a.txt                          # 路径是否存在，返回 True/False
Resolve-DnsName example.com                      # DNS 解析（nslookup 的 PS 版）
Test-NetConnection host -Port 3306               # 测某端口通不通（替代 telnet 探活）
```

### 关键机制速览

- PowerShell 管道传对象：`Get-Process` 输出的每一项都有 Name、Id、CPU 等属性，所以能直接 `Sort-Object CPU`；Linux 管道传的是文本，要靠切分字段，这是两者最大的思维差异。
- 别名是双刃剑：`ls`、`cp`、`mv`、`cat` 在 PowerShell 里都是长命令的别名，交互时好用，写脚本时要用全名，否则换台机器别名对不上。
- 变量作用域：`$env:` 改的是进程环境变量，关掉窗口就没了；想永久生效要写用户/系统环境变量（见原文永久设置写法），写完必须新开终端才读得到。
- 执行策略只管 .ps1 脚本文件，不管交互命令；它防的是误双击运行脚本，不是安全边界。
- cmd 的变量展开在整行解析时就完成，所以在 `if` 和括号代码块里改变量再读取会拿到旧值，这是 cmd 脚本最有名的坑。
- 当前目录不进搜索范围：PowerShell 出于安全不在当前目录找程序，必须写 `.\xxx`；cmd 则会找当前目录，两边行为相反。
- 长路径与编码是 Windows 两大历史包袱：路径超过 260 字符、文件名带中文或空格，是各种工具报错的高频源头。

### 新手易错点

- 在 PowerShell 里写 `%PATH%` 读变量：那是 cmd 语法，PS 里要用 `$env:PATH`，写错只会得到一串原样文本。
- 删文件前不确认路径：`Remove-Item -Recurse` 和 cmd 的 `rd /s` 都是不可恢复的递归删除（风险提示：先去掉 -Recurse 或先用 -WhatIf 演练一遍，确认目标目录无误再执行，回收站不会有）。
- 用 `setx` 拼 PATH：`setx` 会截断过长的值且不展开已有变量（风险提示：改 PATH 先备份原值，用图形界面或 .NET 方法按条目追加，别整体覆盖）。
- 把 `.bat` 和 `.ps1` 混着写：`$` 开头的变量、管道对象语法在 cmd 里全不认，反过来 `%VAR%` 在 PS 里也不认。
- 脚本双击闪退就以为没报错：双击运行出错即关窗口，先在终端里手动跑一遍看完整报错和退出码。
- 管理员终端里映射的网络盘符在普通终端看不到：盘符映射按权限令牌隔离，同一路径换终端要重新映射。
- 复制命令时带了中文标点：中文逗号、中文引号粘进终端多半直接语法错误，粘贴后先检查引号和括号是半角。
- `cd` 切了目录却还在原盘：在 cmd 里忘了 `/d` 是最常见的一个，切完用 `cd` 单独回车看当前路径确认。

## 小技巧与冷知识

【小技巧】`where python` 在 cmd 里没问题，在 PowerShell 里直接粘贴会报错：PS 里 `where` 是 `Where-Object` 的别名，不是找程序的命令，`where python` 会被当成过滤条件解析。PS 里找可执行文件用 `Get-Command python` 或 `where.exe python`，原文系统信息一节的 `where python` 只在 cmd 里成立，跨 Shell 复制命令先认清它在哪个 Shell 下。

【小技巧】普通终端里想提权跑一条命令，不用关掉重开管理员终端：`Start-Process powershell -Verb RunAs` 另开一个管理员窗口；只想提权跑单个程序就 `Start-Process notepad -Verb RunAs`。弹出的 UAC 确认点一次即可，比“右键以管理员身份运行”再切回原目录省事，尤其当前目录已经 cd 到深层路径时。

【小技巧】排障时想把整个会话原样留档，用 `Start-Transcript`：`Start-Transcript -Path .\session.log` 之后，输入的每条命令和输出都会写进日志，跑完 `Stop-Transcript` 结束。比事后凭记忆复述“刚才那条命令到底报了什么”可靠，远程协助时把日志文件一发，对方就不用再问你敲了什么。

【小技巧】重装系统后批量装回软件，别一个个 `winget install`：先 `winget export -o apps.json` 把已装软件导出成清单，新系统上 `winget import -i apps.json` 一键装回。原文只讲了 search/install/upgrade 单机操作，export/import 是换机、重装时的成套用法，清单文件本身也可以进版本库留档。

【小技巧】`$PROFILE` 是 PowerShell 的启动配置文件：`notepad $PROFILE` 打开它，里面放常用别名、函数、提示符定制，每次开终端自动加载。文件不存在时先 `New-Item -Type File -Path $PROFILE -Force` 创建；改完新开一个终端即生效，配一次、以后每个终端都带着你的配置走。

【小技巧】Tab 补全不够用时按 `Ctrl+Space`：PSReadLine 会弹出可选补全列表，用方向键挑，比反复按 Tab 猜下一个候选快得多；`Ctrl+R` 是反向搜索历史命令，敲几个关键字就能找回上周跑过的那条长命令。原文只讲了 `Get-History` 看历史，Ctrl+R 是“找历史”比“看历史”更快的入口。

【冷知识】PowerShell 最初的代号叫 Monad，2006 年 11 月才以 Windows PowerShell 1.0 的名字发布。它的管道传对象而不是文本，就是 Monad 时期的设计：命令输出的对象自带属性，后一个命令按属性名取值，不用切字符串。理解这点就明白，为什么 PS 里 `Sort-Object CPU` 不用像 Linux 那样先切字段——两种 Shell 的管道从根上就不是一回事。

【冷知识】`con`、`prn`、`nul`、`aux` 这些名字在 Windows 里建不了文件：它们是 DOS 时代留下的保留设备名，`echo hi > con.txt` 会直接报错。命令行里遇到“文件名看着合法却写不进去”，先看是不是撞了保留名；同样，新建文件夹叫 `con` 在资源管理器里也会被拒绝，这不是权限问题，是名字本身被系统占了。

## 面试与自测

1. 在 PowerShell 里读环境变量为什么不能写 `%PATH%`？cmd 和 PowerShell 设置变量的作用范围各是什么？
2. 在 cmd 里执行 `cd D:\work` 后却还在原盘，为什么？怎么确认切盘成功？
3. WSL2 里连不上 Windows 上起的 localhost:8080 服务，原因是什么？有哪两种解法？

### 参考答案

1. `%PATH%` 是 cmd 语法，PowerShell 里读环境变量要用 `$env:PATH`，写错只会得到一串原样文本。作用范围上，cmd 的 `set FOO=bar` 仅当前窗口有效，PowerShell 的 `$env:FOO = "bar"` 仅当前会话有效；想永久生效要用 `[Environment]::SetEnvironmentVariable("FOO","bar","User")`，写完必须新开终端才读得到。
2. 因为 cmd 切盘必须加 `/d`，不加只切了目录没换盘；单独一行盘符加冒号（如 `D:`）才是换盘，而 PowerShell 跨盘不用加参数。切完用 `cd` 单独回车看当前路径确认，这是最常见的一个坑。
3. 因为 WSL2 是独立虚拟网卡，和 Windows 不在同一个 localhost 上。两种解法：WSL2 里用 `$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}')` 拿 Windows 宿主机 IP 来访问；或在 Windows 防火墙给 WSL 网段放行。

## 深化补充（2026-12-21）

前文已讲环境变量、切盘与 WSL2 连通，本节换角度：退出码与管道——脚本里判断命令成败靠什么。

### 基础知识补充

- 每个命令结束都留一个退出码：0 表示成功，非 0 表示某种失败。cmd 里用 %ERRORLEVEL% 读，PowerShell 里用 $LASTEXITCODE 读原生程序退出码，$? 是布尔成功标志。
- 批处理里判断成败不要解析输出文字，文字随语言版本变；退出码是稳定契约。
- 管道把前一个命令的标准输出喂给后一个，但退出码默认只反映管道最后一个命令，中间失败会被吞掉，脚本里要逐段检查或开启严格模式。

```mermaid
flowchart LR
    A[运行命令] --> B[读退出码]
    B -->|0| C[继续下一步]
    B -->|非0| D[记录并中止]
```

### 深化知识

**账一：robocopy 退出码是位掩码。** 明示口径：robocopy 退出码 0 到 7 都算成功类（1 表示有文件被复制、2 表示有额外文件、4 表示有不匹配，可叠加），8 及以上才是失败。脚本若按「非 0 即失败」写，正常复制完也会误报失败、触发告警，这是经典坑。判断应写成退出码大于等于 8 才失败。

**账二：反例边界。** 有些老命令失败也返回 0（如部分 findstr 场景要实测），关键脚本应同时校验产物：文件是否存在、大小是否合理、行数是否达标。退出码加产物校验双保险，成本只是几行判断。

复算代码（标准库 only，位掩码拆解）：

```python
def robocopy_ok(code):
    return code < 8
for code in (0, 1, 3, 7, 8, 16):
    bits = [b for b in (1, 2, 4, 8, 16) if code & b]
    print('退出码', code, '位', bits, '成功类' if robocopy_ok(code) else '失败')
```

### 延伸知识

- 与 [生产级Shell脚本](工程实践/Shell/生产级Shell脚本.md) 对照：Linux 侧 set -o pipefail 解决管道吞失败，Windows 侧要手动逐段查。
- 定时任务失败排查先看历史记录里的退出码，再看日志文字。

### 小技巧与冷知识

- PowerShell 调原生程序后立刻保存 $LASTEXITCODE，下一个命令会覆盖它。
- robocopy 脚本判断写大于等于 8，别写不等于 0。

### 面试与自测（新增1问）

1. 为什么脚本判断命令成败应看退出码而不是输出文字？robocopy 有什么特殊之处？

参考答案：输出文字随语言和版本变化，退出码是稳定契约。robocopy 退出码是位掩码，0 到 7 都是成功类，8 及以上才是失败。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从端口占用排查的命令链切入。生活类比像查谁占了停车位：先看车位号，再查车牌，最后找车主。概念补齐：netstat看监听端口与进程号，tasklist按进程号查程序名，taskkill按进程号结束进程；PowerShell里可用Get-NetTCPConnection加Get-Process组合。排查顺序固定成链，比乱试命令快；结束进程前先确认不是系统关键进程。

```mermaid
flowchart TD
    A[查端口监听] --> B[拿到进程号]
    B --> C[查进程名称]
    C --> D[确认可结束]
    D --> E[结束并复查端口]
```

### 深化知识

**定量账：排查步数。** 固定链3条命令定位占用者：第一条筛端口、第二条查进程、第三条处理；无章法试错常在图形界面里翻十几分钟。把常用链存成脚本或别名，复用成本降为1次调用。**边界反例：** 进程号会复用，查到后隔久再杀可能误杀新进程，杀前复查一次名称与启动时间。

复算代码（标准库 only）：

```python
steps=['netstat查端口','tasklist查进程','taskkill结束']
print('固定排查链步数',len(steps))
for i,s in enumerate(steps,1): print(i,s)
```

### 延伸知识

- 与[快捷键速查](工程实践/快捷键速查.md)衔接：键盘与命令是效率双翼。
- 与[Flowable-历史与部署](工程实践/Flowable/Flowable-历史与部署.md)衔接：部署排查常从端口占用开始。

### 小技巧与冷知识

- 命令后加问号参数可看自带帮助。
- 管道加findstr过滤输出，少翻屏。

### 面试与自测（新增1问）

1. 端口被占用如何定位进程？

参考答案：netstat查监听端口拿到进程号，tasklist查进程名，确认后再结束并复查。

## 深化补充二（2026-12-22）
### 基础知识补充
本节从 PATH 查找顺序切入：敲一个命令名，系统按 PATH 里的目录顺序逐个找，找到第一个就执行。生活类比像按通讯录顺序打电话找人，第一个接通的就办事，后面同名的不再打。逐步算：PATH 里依次有目录甲、乙、丙，甲和丙都有同名程序，执行的是甲里那个；想确认到底跑的是哪个，用 where 命令列出全部命中，第一个就是实际执行的。装了两个版本却总跑旧版，多半是旧目录排在前面。
```mermaid
flowchart TD
    A[输入命令名] --> B[按顺序查目录]
    B --> C[第一个命中执行]
    C --> D[同名后续被遮蔽]
    D --> E[用 where 查全部]
```
### 深化知识
定量账：PATH 里塞 50 个目录时，每次敲命令最坏要查 50 个目录；把常用工具目录提前，平均查找步数可从几十降到个位数。边界条件：当前目录在 Windows 下优先于 PATH 查找，这既方便也危险，下载目录里放个同名程序就可能被误执行。反例：改了环境变量却在旧终端里试，新值不生效，以为没改对。易错点是用户变量与系统变量都改了，实际生效的是两者拼接，顺序以系统在前。
```python
path_dirs = ["tools_old", "system32", "tools_new"]
installed = {"tools_old": "v1", "tools_new": "v2"}
for d in path_dirs:
    if d in installed:
        print(d, installed[d])
        break
print(len(path_dirs))
```
输出 tools_old v1，说明排前面的旧版被执行，与正文一致。
### 延伸知识
- [快捷键速查](工程实践/快捷键速查.md)：终端操作的提速组合。
- [Linux与Shell](工程实践/Shell/Linux与Shell.md)：类 Unix 系统的 PATH 机制对比。
### 小技巧与冷知识
- where 命令加命令名能列出所有同名程序路径，排查版本问题第一招。
- 环境变量改完要开新终端，旧终端拿的是启动时的快照。
### 面试与自测
问题：装了新版工具却总运行旧版，先查什么？
**参考答案：** 先用 where 命令看同名程序的全部路径及顺序，系统执行 PATH 中第一个命中的目录里的版本；旧目录排在新目录前面就会遮蔽新版，调整 PATH 顺序或删掉旧目录即可。

## 深化补充三（2026-12-31）
### 基础知识补充

本节从给照片文件夹做增量备份切入，看 robocopy。生活类比像搬家公司只搬动过的箱子：源目录 2000 个文件共 4000 MB，昨天备份后只改了 12 个文件共 30 MB。逐步算：整目录重拷要传 4000 MB，按 100 MB 每秒约 40 秒；robocopy 默认按文件大小和修改时间比对，相同文件直接跳过，只传改动的 30 MB，约 0.3 秒，传输量省了 99.25%。常用命令是 robocopy 源 目标 /E /MT:8 /R:1 /W:1，/E 含空子目录，/MT:8 开 8 线程，/R:1 和 /W:1 把失败重试压到 1 次等 1 秒，避免一个被占用的文件卡住整批。先加 /L 只列清单不真拷，确认范围再去掉 /L 执行。

```mermaid
flowchart TD
    A[比对大小时间]
    B[跳过相同文件]
    C[只拷改动文件]
    D[多线程传输]
    E[看退出码]
    A --> B
    B --> C
    C --> D
    D --> E
```

### 深化知识

定量账与边界：robocopy 退出码是位掩码，0 无文件需拷、1 成功拷了文件、2 目标有额外文件、4 有不匹配、8 有失败、16 致命错误；小于 8 都算基本成功，脚本里若按等于 0 才成功判断，会把正常增量备份误报失败。最危险的是 /MIR 镜像模式，它会删除目标中源里没有的文件，源路径写错一位就可能把备份删空，日常增量用 /E 即可，要镜像先 /L 预演并核对目标路径。另一个易错点是时间戳精度：不同文件系统时间粒度不同，文件没变却被反复重拷时可加 /FFT 容忍 2 秒时间差。比对扫描本身仍要遍历 2000 个文件的元数据，文件数到百万级时扫描成本会超过传输节省。

```python
total_mb, changed_mb = 4000, 30
saved = 1 - changed_mb / total_mb
print(f"saved={saved*100:.2f}% full_s={total_mb/100:.1f} incr_s={changed_mb/100:.1f}")
```
复算输出 `saved=99.25% full_s=40.0 incr_s=0.3`，与手算一致。

### 延伸知识

- [快捷键速查](工程实践/快捷键速查.md)：命令行与快捷键配合的日常效率账。
- [Obsidian本体入门](效率工具/Obsidian本体入门.md)：笔记库文件夹同样适合用增量方式备份。

### 小技巧与冷知识

- robocopy 退出码 1 表示成功拷了文件，批处理里要用 if errorlevel 8 判断失败，别用等于 0。
- /XO 表示跳过比目标旧的源文件，适合只进不退的归档场景。

### 面试与自测

问题：robocopy 增量备份后退出码是 1，脚本该判成功还是失败？
**参考答案**：成功。退出码是位掩码，1 表示成功复制了文件，小于 8 都算基本成功；8 及以上才是有文件复制失败。
