---
知识点: 生产级Shell脚本
层级: 进阶
适用版本: Bash 4+
更新日期: 2026-12-22
关联:
  - Linux与Shell
  - Shell脚本编程
标签:
  - 运维
  - 实践
---

# 生产级 Shell 脚本

> 基础命令、权限、管道、systemd、SSH 见 [工程实践/Shell/Linux与Shell.md](工程实践/Shell/Linux与Shell.md)，本篇不重复。本篇只讲一件事：脚本从“能跑”到“敢放进生产定时任务”还差的写法——严格模式、参数与配置、日志、重试、清理、锁、幂等、安全删除、静态检查。

## 1. 严格模式与退出码

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- `set -e`：任一命令失败立即退出；`set -u`：未定义变量即报错；`set -o pipefail`：管道中任一段失败，整个管道算失败。
- 例外要显式处理：`if ! cmd; then ... fi`、`cmd || true`、条件判断里的命令不受 `set -e` 影响。
- 退出码约定：0 成功，1 通用失败，2 用法错误，业务自定义从 10 起；`exit` 时带上码，不要裸 `exit`。

## 2. 参数解析与配置管理

短参数用 `getopts`，长参数手写 `case` 循环先转成短参数，再统一进 `getopts`：

```bash
usage() { echo "用法: $0 [-c 配置文件] [-e 环境] [-f]"; }

args=()
while [[ $# -gt 0 ]]; do
  case "$1" in
    --config)  args+=(-c "$2"); shift 2 ;;
    --config=*) args+=(-c "${1#*=}"); shift ;;
    --env)     args+=(-e "$2"); shift 2 ;;
    --force)   args+=(-f); shift ;;
    --help)    usage; exit 0 ;;
    --)        shift; args+=(-- "$@"); break ;;
    *)         args+=("$1"); shift ;;
  esac
done
set -- ${args[@]+"${args[@]}"}

CONFIG="" ENV="prod" FORCE=0
while getopts ":c:e:fh" opt; do
  case "$opt" in
    c) CONFIG="$OPTARG" ;;
    e) ENV="$OPTARG" ;;
    f) FORCE=1 ;;
    h) usage; exit 0 ;;
    *) usage; exit 2 ;;
  esac
done
```

配置加载优先级：命令行参数 > 环境变量 > 配置文件 > 默认值。实现顺序反过来写——先默认值，再 `source` 配置文件，再用环境变量覆盖，最后命令行参数覆盖：

```bash
ENV="prod"                       # 默认值
[[ -n "$CONFIG" && -f "$CONFIG" ]] && set -a && source "$CONFIG" && set +a
ENV="${APP_ENV:-$ENV}"           # 环境变量覆盖配置文件
```

- 配置文件只加载受信任的路径；`set -a` 让文件里的变量自动 export，加载完记得 `set +a`。
- 敏感值（密码、Token）只走环境变量或密钥管理，不写进配置文件、不进脚本正文。

## 3. 日志：分级、时间戳、双写

```bash
LOG_FILE="/var/log/myapp/deploy.log"

log() {
  local level="$1"; shift
  printf '%s [%s] %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$level" "$*" | tee -a "$LOG_FILE"
}
log_info()  { log "INFO"  "$@"; }
log_warn()  { log "WARN"  "$@" >&2; }
log_error() { log "ERROR" "$@" >&2; }
```

- INFO 走 stdout，WARN/ERROR 走 stderr，文件里三级全留；`tee -a` 追加不覆盖。
- 日志里不打敏感值；需要脱敏的字段先替换再输出。
- 归档与轮转交给 logrotate 或定时任务（见第 10 节骨架外的运维动作），脚本自己不负责删日志。

## 4. 异常处理与重试：指数退避 + 上限

重试是指数退避加双上限：次数上限防无限重试，总超时上限防拖垮定时任务窗口。

```mermaid
flowchart TD
    A[执行命令] --> B{成功}
    B --> C[返回 0]
    B --> D{达到最大次数 或 超过总超时 300 秒}
    D --> E[记录重试耗尽 返回最后退出码]
    D --> F[等待 delay 秒后重试 delay 翻倍 上限 30 秒]
```

```bash
# retry <最大次数> <命令...>
retry() {
  local max_attempts="$1"; shift
  local delay=1 elapsed=0 max_elapsed=300 attempt=1 rc=0
  while true; do
    # 注意：不要写成 if "$@"; then return 0; fi 再取 $?——无 else 的 if 失败时返回 0，取不到命令的退出码
    "$@" && return 0
    rc=$?
    if (( attempt >= max_attempts )) || (( elapsed >= max_elapsed )); then
      log_error "重试耗尽（${attempt} 次，耗时 ${elapsed}s），最后退出码 ${rc}"
      return "$rc"
    fi
    log_warn "第 ${attempt} 次失败（退出码 ${rc}），${delay}s 后重试"
    sleep "$delay"
    elapsed=$((elapsed + delay))
    delay=$((delay * 2))
    (( delay > 30 )) && delay=30
    attempt=$((attempt + 1))
  done
}

retry 5 curl -fsS --max-time 30 "https://example.com/health"
```

- 两个上限缺一不可：次数上限防无限重试，总超时上限防单次雪崩时拖垮定时任务窗口。
- `if "$@"` 包住命令，`set -e` 下失败也不会直接退出脚本。
- 只对瞬时故障重试（网络抖动、服务重启中）；参数错误、配置错误、权限错误重试无用，直接失败告警。

## 5. 临时文件与资源清理：mktemp + trap

```bash
WORKDIR="$(mktemp -d)"
trap 'rm -rf "$WORKDIR"' EXIT
trap 'log_error "脚本在行 ${LINENO} 异常退出"' ERR
```

- 临时目录、临时文件一律 `mktemp` 生成，不自己拼 `/tmp/xxx.$$`（可预测路径有劫持风险）。
- 清理只挂 `EXIT`，正常退出和异常退出都会跑；`ERR` 只做记录，不做清理，避免重复清理。
- `trap` 里引用的变量要加引号，且清理命令本身要对空值安全（见第 8 节）。

## 6. 文件锁与并发执行控制：flock

```bash
LOCK_FILE="/var/lock/myapp-deploy.lock"
exec 200>"$LOCK_FILE"
if ! flock -w 60 200; then
  log_error "60s 内未拿到锁，可能有旧实例在跑，退出"
  exit 1
fi
```

- `flock` 保证同一时刻只有一个实例；锁随文件描述符持有，脚本退出自动释放，不用手动解锁。
- `-w 60` 是拿锁超时，不是任务超时；拿不到锁就退出，不要静默排队（定时任务下排队等于堆积）。
- 锁文件放 `/var/lock`，不要放进临时目录（临时目录被清理后锁就没了）。

## 7. 幂等性：重复执行结果一致

- 目录创建用 `mkdir -p`，软链用 `ln -sfn`，不要 `mkdir` 裸奔、不要先 `rm` 再 `ln`。
- 文件写入用“写临时文件 + `mv` 原子替换”，不要直接重定向覆盖正在被读的文件。
- 部署类脚本先判断目标状态：已是目标版本直接跳过并返回成功，不要重复发布。
- 幂等不是“失败了重跑能好”，而是“成功了重跑也没副作用”——先写这条，再写重试。

## 8. 安全删除与权限最小化

```bash
# 安全删除：空值拒绝、根目录拒绝、-- 防 - 开头文件名、默认进备份目录
safe_rm() {
  local target="${1:?target required}"
  if [[ -z "$target" || "$target" == "/" ]]; then
    log_error "拒绝删除：目标为空或根目录"
    return 1
  fi
  local trash="/var/backups/trash/$(date +%Y%m%d)"
  mkdir -p "$trash"
  mv -- "$target" "$trash/$(basename "$target").$(date +%s)"
}
```

- 变量为空保护：`${TARGET:?变量为空}`，空值时直接报错退出，不走到 `rm`。
- `rm` 必须带 `--`：`rm -rf -- "$dir"`，防止 `$dir` 以 `-` 开头被当成选项。
- 能 mv 进备份目录就不直接 `rm -rf`；真要删，先 `ls` 同一路径确认一遍（[工程实践/Shell/Linux与Shell.md](工程实践/Shell/Linux与Shell.md) 的补强节有同一条血泪规则）。
- 权限最小化：脚本用专用账号跑，只对需要的命令配 sudo（visudo 里写具体命令，不写 `ALL`）；不要 `chmod 777` 兜底，不要整脚本 `sudo bash`。

## 9. ShellCheck 静态检查与自动化测试

```bash
# 安装（二选一）
sudo apt install shellcheck   # Debian/Ubuntu
brew install shellcheck       # macOS

shellcheck -S warning deploy.sh
```

- SC2086：变量未加引号——`rm -rf $dir` 改成 `rm -rf "$dir"`。
- SC2046：`for f in $(ls)` 这类未引用的命令替换——改成 glob 或 `while read`。
- SC2162：`read` 没加 `-r`——`read -r line`，反斜杠才不会被吃掉。
- 把 `shellcheck` 放进提交检查或 CI 门禁，警告清零再合入；不要用 `# shellcheck disable=` 批量屏蔽。

bats 入门一例（bats-core，测试上面第 4 节的 `retry`）：

```bats
#!/usr/bin/env bats

setup() {
  source ./lib.sh   # retry 函数所在文件
}

@test "retry 成功时只跑一次" {
  run retry 3 true
  [ "$status" -eq 0 ]
}

@test "retry 耗尽后返回原退出码" {
  run retry 2 false
  [ "$status" -eq 1 ]
}
```

```bash
bats test_retry.bats
```

## 10. 生产级脚本骨架：把上面串起来

生产级脚本骨架把前面的机制串起来：严格模式、日志、锁、重试、清理各就其位。

```mermaid
flowchart TD
    A[set -euo pipefail 严格模式] --> B[参数解析与配置管理]
    B --> C[日志 分级 时间戳 双写]
    C --> D[flock 文件锁 同一时刻只有一个实例]
    D --> E[retry 指数退避重试]
    E --> F[mktemp 加 trap EXIT 清理]
```

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_NAME="$(basename "$0")"
LOG_FILE="/var/log/myapp/${SCRIPT_NAME%.sh}.log"
LOCK_FILE="/var/lock/${SCRIPT_NAME%.sh}.lock"

log() {
  local level="$1"; shift
  printf '%s [%s] %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$level" "$*" | tee -a "$LOG_FILE"
}
log_info()  { log "INFO"  "$@"; }
log_warn()  { log "WARN"  "$@" >&2; }
log_error() { log "ERROR" "$@" >&2; }

usage() { echo "用法: $0 [-c 配置文件] [-e 环境]"; }

main() {
  # 锁：单实例
  exec 200>"$LOCK_FILE"
  flock -w 60 200 || { log_error "未拿到锁，退出"; exit 1; }

  # 临时目录：EXIT 时清理（必须用全局变量，trap 在 main 返回后执行，看不到 local）
  WORKDIR="$(mktemp -d)"
  trap 'rm -rf "$WORKDIR"' EXIT

  # 参数与配置（完整版解析见第 2 节，这里是简化版）
  local config="" env="prod"
  while [[ $# -gt 0 ]]; do
    case "$1" in
      --config) config="$2"; shift 2 ;;
      --env)    env="$2";    shift 2 ;;
      --help)   usage; exit 0 ;;
      *)        usage; exit 2 ;;
    esac
  done
  [[ -n "$config" && -f "$config" ]] && set -a && source "$config" && set +a
  env="${APP_ENV:-$env}"

  # 业务步骤：幂等 + 重试
  log_info "开始执行，环境=${env}"
  retry 5 curl -fsS --max-time 30 "https://example.com/health"
  log_info "执行完成"
}

# retry 函数与第 4 节相同
retry() {
  local max_attempts="$1"; shift
  local delay=1 elapsed=0 max_elapsed=300 attempt=1 rc=0
  while true; do
    # 注意：不要写成 if "$@"; then return 0; fi 再取 $?——无 else 的 if 失败时返回 0，取不到命令的退出码
    "$@" && return 0
    rc=$?
    if (( attempt >= max_attempts )) || (( elapsed >= max_elapsed )); then
      log_error "重试耗尽（${attempt} 次，耗时 ${elapsed}s），最后退出码 ${rc}"
      return "$rc"
    fi
    log_warn "第 ${attempt} 次失败（退出码 ${rc}），${delay}s 后重试"
    sleep "$delay"
    elapsed=$((elapsed + delay))
    delay=$((delay * 2))
    (( delay > 30 )) && delay=30
    attempt=$((attempt + 1))
  done
}

main "$@"
```

- 骨架使用方式：把业务步骤换成自己的，把 `retry` 函数（第 4 节）贴到 `main` 之前；`flock`、`trap`、`log` 三件套不要删。
- 部署、重启、健康检查、日志归档、巡检、备份这些实战脚本，都是这个骨架换业务步骤，不用每个重写一套。

## 常见坑

- `set -e` 下 `cmd1 && cmd2 || fallback` 的 `fallback` 会在 `cmd1` 成功但 `cmd2` 失败时也跑——复杂逻辑拆成 `if` 写。
- 管道末尾用 `while read` 会跑在子 shell 里，循环里改的变量外面看不到——用 `while read -r line < <(cmd)` 进程替换。
- `trap` 清理里用 `rm -rf "$WORKDIR"`，`WORKDIR` 一定要在 `trap` 挂上之前赋值，且赋值失败时 `set -e` 会先退出导致没挂上清理——`mktemp` 失败要单独判。
- 锁文件描述符不要复用：`exec 200>` 只开一次，脚本里别再拿 200 做别的。
- 取退出码的坑：`if cmd; then ...; fi` 之后 `$?` 是 if 语句本身的状态（无 else 时恒为 0），不是 cmd 的退出码；要取退出码用 `cmd && return 0; rc=$?`（`&&` 链中非末尾命令失败不会触发 `set -e`）。

### 前置知识

- [Linux与Shell](工程实践/Shell/Linux与Shell.md)：基础命令、权限、管道、systemd、SSH，生产级写法的前提（原文开篇）。
- [Shell脚本编程](工程实践/Shell/Shell脚本编程.md)：变量、字符串、函数、trap、调试这些脚本编程本身，生产级写法是在它上面加严格模式与工程化（原文关联列表）。

## 实战案例

以下两则只用原文已给出的写法与数字，不引入原文之外的事实。

### 案例一：重试耗尽了，还不知道最后错在哪

现象：`retry 5` 跑完脚本退出了，日志里却看不到最后一次失败的退出码，不知道到底怎么失败的。

排查：不要写成 `if "$@"; then return 0; fi` 再取 `$?`——无 else 的 if 失败时返回 0，取不到命令的退出码。正确写法是先 `"$@" && return 0`，再 `rc=$?`，失败时把退出码存进变量再继续，既不让 `set -e` 退出，又保留了失败原因。

结论：两个上限缺一不可——次数上限防无限重试，总超时上限 300 秒防单次重试链拖垮定时任务窗口。只对瞬时故障重试（网络抖动、服务重启中）；参数错误、配置错误、权限错误重试无用，直接失败告警。

### 案例二：定时任务自己和自己抢资源

现象：某次任务耗时变长，下一轮定时任务又启动了，两个实例同时写同一批文件，排查时很难发现是并发在作怪。

排查：没加单实例锁。`flock` 靠打开的文件描述符持有（`exec 200>锁文件` 后 `flock 200`），脚本退出时描述符关闭、锁自动释放，所以异常退出也不会死锁。`-w 60` 是拿锁超时，不是任务超时；拿不到锁就退出，不要静默排队，定时任务下排队等于堆积。

结论：锁文件放 `/var/lock`，不要放进临时目录（临时目录被清理后锁就没了）。锁文件描述符不要复用，`exec 200>` 只开一次，脚本里别再拿 200 做别的。

## 小技巧与冷知识

【小技巧】`set -e` 下想“失败也继续、但要留住退出码”，别写 `cmd || true`：`|| true` 把退出码抹成 0，后面想按码分流就没了依据。改成 `cmd || rc=$?`，失败时把退出码存进变量再继续，既不让 `set -e` 退出，又保留了“到底怎么失败的”；原文第 4 节的重试函数就是先 `"$@" && return 0` 再 `rc=$?`，同一招。

【小技巧】trap 的命令串要用单引号：`trap 'rm -rf "$WORKDIR"' EXIT` 里变量在触发清理时才展开；写成双引号 `trap "rm -rf $WORKDIR" EXIT`，变量在挂 trap 的那一刻就展开定格——那时 WORKDIR 还没赋值，清理命令就变成 `rm -rf ""`，等于没清。原文骨架用的是单引号写法，抄模板时别顺手改成双引号。

【小技巧】日志里的时间戳别每次都 `$(date ...)`：命令替换要派生一个子进程，高频打日志时积少成多。Bash 4.2+ 可以用内置的 `printf '%(%Y-%m-%d %H:%M:%S)T' -1` 直接格式化当前时间，不派生进程；原文第 3 节的 log 函数把 `$(date ...)` 换成它，输出格式一模一样，压测场景下更省。

【小技巧】curl 没加 `-f` 时，HTTP 500 也返回退出码 0：curl 默认只关心“请求发出去没有”，服务端报 500 它照样算成功，重试函数永远发现不了失败。原文第 4 节的例子用的是 `curl -fsS`，其中 `-f`（失败时返回非零码）才是让重试生效的关键；只写 `curl -sS` 的健康检查，挂了也不会重试。

【小技巧】一个脚本里第二次用 getopts 要先复位：`OPTIND=1`，否则第二次解析会从上次停下的位置继续，直接判定“没有参数”。函数里复用 getopts 解析子命令参数、或者 main 里分两轮解析时最容易踩；getopts 不像普通变量那样每次调用自动归零，OPTIND 是全局的解析游标。

【小技巧】重试的等待时间加点随机抖动：固定退避（1、2、4、8……）在多个实例同时失败时会让它们在同一秒一起重试，等于把雪崩再演一遍。`sleep $((delay + RANDOM % 5))` 在退避基础上加 0–4 秒随机量，把重试错峰摊开；`$RANDOM` 是 Bash 内置变量，不用再调外部命令取随机数。

【小技巧】简单场景别自己包 retry，直接用 curl 内置重试：`curl --retry 3 --retry-delay 2 --retry-all-errors` 就能对网络抖动自动重试，省掉一层函数包装。但要注意默认只重试部分瞬时错误，连接被拒这类错误要加 `--retry-all-errors` 才进重试；原文的 retry 函数适合“重试任意命令”的通用场景，单 curl 调用时内置重试更省事。

【小技巧】`mktemp -d` 默认落在 `/tmp`，生产机上别默认：`/tmp` 可能被定时清理、也可能挂载了 noexec 或空间很小。临时目录有大小或存活要求时，显式指定位置 `mktemp -d /var/tmp/deploy.XXXXXX`，或统一设环境变量 `TMPDIR=/var/tmp` 再跑脚本；`mktemp` 会优先用 TMPDIR，改一处就全改了。

【冷知识】`flock` 的锁是“建议锁”，不是强制锁：它只对同样用 flock 抢锁的进程生效，不配合 flock 的进程照样能读写锁文件、甚至删掉它。原文第 6 节的单实例保证，前提是所有可能并发的入口都走同一把 flock；锁文件本身没有任何内核强制力，别把它当成文件系统的互斥量。

【冷知识】`pipefail` 不是 POSIX 标准，是 Bash 3.0（2004 年）才加入的选项：写 `#!/bin/sh` 的脚本里用 `set -o pipefail`，在 dash 这类 POSIX shell 下会直接报错。原文第 1 节的严格模式头三行只在 Bash 下成立，换解释器要先确认选项支不支持；同理 `set -u` 在老式 sh 里行为也不一样，跨解释器抄模板先核对。

## 面试与自测

1. `set -euo pipefail` 三个选项各防什么？`set -e` 在什么情况下不会让脚本退出？
2. 配置优先级“命令行 > 环境变量 > 配置文件 > 默认值”在代码里按什么顺序实现？为什么是反过来写？
3. 重试函数为什么必须同时有次数上限和总超时上限？只给次数上限会出什么问题？
4. `flock` 的锁是靠什么持有的？脚本异常退出后锁会怎样？
5. `rm -rf $dir` 在 `$dir` 为空时会发生什么？生产脚本里至少要加哪三道防护？

### 参考答案

1. `-e` 任一命令失败即退出，`-u` 未定义变量即报错，`-o pipefail` 管道任一段失败即算失败。`set -e` 不生效的情况：条件判断（`if`/`while` 的测试命令）、`&&`/`||` 链中除最后一段外、函数返回值被测试时；所以重试函数里用 `if "$@"` 包住命令。
2. 按默认值 → 配置文件 → 环境变量 → 命令行参数的顺序依次覆盖写，后写的覆盖先写的，最终效果就是命令行优先级最高。反过来写是因为每一层都只覆盖已有的值，不用写一堆“如果没设置才赋值”的判断。
3. 次数上限防无限重试，总超时上限防单次重试链拖垮定时任务窗口；只给次数上限时，指数退避的等待时间会越拖越长（如 1+2+4+8+16+30…），一次任务可能占住几十分钟，拖垮后续调度。
4. 靠打开的文件描述符持有（`exec 200>锁文件` 后 `flock 200`）；脚本退出时描述符关闭，锁自动释放，所以异常退出也不会死锁，但拿不到锁时要主动退出，不要静默排队。
5. `$dir` 为空时 `rm -rf $dir` 的词拆分结果可能让 `rm -rf` 作用到当前目录或根目录（取决于展开结果），是删库级事故。三道防护：变量为空保护 `${dir:?}`、删除命令加 `--`、默认 mv 进备份目录而不是直接 `rm -rf`，真删之前先 `ls` 确认。

## 深化补充（2026-12-21）

### 基础知识补充

前文把严格模式、重试、锁与清理串成了骨架，本节补两个生产事故高频点：文件写到一半被读到，以及进程被终止时没收尾。核心招数是原子发布与信号处理。

- **原子发布**：先把新内容写到同目录的临时文件，写完校验后再用 mv 改名覆盖目标。改名在同一文件系统内是原子操作，读者要么看到旧版、要么看到新版，永远看不到写一半的版本。
- **同文件系统前提**：临时文件必须与目标同目录或同文件系统；跨文件系统时 mv 退化为复制加删除，原子性消失，窗口重新打开。
- **信号处理**：定时任务与容器停止时进程收到 SIGTERM。脚本应捕获它，停止接受新工作、等当前步骤收尾或回滚、清理临时资源后以非零码退出，而不是被直接杀掉留半成品。
- **超时兜底**：外部命令可能挂死，用 timeout 给单步命令设上限；超时退出码为 124，可据此与普通失败分开告警。

### 深化知识

定量账一，原子发布消除的暴露窗口。假设生成一个 2GB 的数据文件、写入速度 500MB 每秒，直接写目标文件时读者有约 4 秒可能读到不完整内容；写临时文件加改名时，暴露窗口缩到改名本身的毫秒量级，且内容要么旧要么新。文件越大、读者越频繁，这笔账越值钱。

定量账二，退避加抖动的等待预算。重试等待依次为 1、2、4、8、16、30 秒，合计 61 秒；每步再加 0 到 4 秒随机抖动，期望每步多 2 秒，总期望约 73 秒。规划定时任务窗口时按含抖动的期望加单步执行时间算总预算，只按 61 秒算会低估、挤占下一轮调度。

信号处理的结构要点：

- trap 捕获 TERM 与 INT，处理函数里只做收尾：记录日志、终止子进程、清理临时文件、退出。处理函数里再跑重活会拖住停止流程，容器宽限期一过就被强杀。
- 子进程要显式管理：后台启动的命令记下进程号，收尾时先发 TERM、等待、超时再强杀；只杀主脚本不杀子进程，会留下孤儿进程继续写文件。
- 退出码契约：正常完成 0、业务失败与超时和被终止各用不同非零码，调度系统才能按码决定是否重试、是否告警。

边界与反例：

- 改名原子性不保证落盘：机器断电时新文件可能没刷到磁盘。关键数据改名后还要对目录做同步，普通配置与报表文件一般不必。
- 读者若已打开旧文件，改名后它读的仍是旧内容直到重新打开；长驻进程要靠重读信号或版本检查感知更新，原子发布只解决读到半成品，不解决读到旧版。
- trap 处理函数里调用的命令若也失败，清理会中断；收尾步骤应逐个容错，保证每一步都尝试执行。

```python
# 复算：暴露窗口与退避抖动预算（标准库 only；文件大小与速度为明示假设）
import random, statistics
print('2GB文件500MB/s直接写暴露窗口约', 2000 / 500, '秒')
delays = [min(30, 2 ** i) for i in range(6)]
print('退避序列', delays, '合计', sum(delays), '秒')
print('每步加0到4秒抖动 期望总等待约', sum(delays) + 2 * len(delays), '秒')
random.seed(1)
sim = statistics.mean(sum(d + random.randint(0, 4) for d in delays) for _ in range(10000))
print('模拟10000次平均总等待', round(sim, 2), '秒')
```

### 延伸知识

- **配置热更新**：配置中心下发新配置时写临时文件加改名，应用监听改名事件重读，避免读到写一半的配置导致解析失败或半新半旧。
- **报表与数据文件交付**：下游按文件名取数时，原子发布保证取到的要么是上一版完整文件、要么是新版完整文件；配合版本号命名还能保留回滚点。
- 与 [Linux与Shell](工程实践/Shell/Linux与Shell.md) 衔接：信号、进程与文件系统的基础在那篇，本节是把它们组装成生产脚本的收尾纪律。
- 与 [Shell脚本编程](工程实践/Shell/Shell脚本编程.md) 衔接：trap 与函数写法在那篇，本节补信号语义与原子发布的应用层判断。

### 小技巧与冷知识

- 临时文件命名带进程号后缀，多实例并发写同一目标时互不踩踏，最后改名者胜出且内容完整。
- 发布前先校验临时文件：大小、校验和、格式解析过一遍再改名，坏文件永远不要覆盖好文件。
- 停止脚本先发 TERM 等几秒再强杀，给收尾留时间；直接强杀等于放弃清理与回滚。
- 冷知识：mv 同目录改名只改目录项、不搬数据，所以 2GB 文件改名也是毫秒级；跨目录若跨文件系统则要整份复制，慢且不原子。

### 面试与自测（新增1问配答案）

1. 脚本每分钟生成 2GB 数据文件供下游读取，直接覆盖目标文件有什么风险？原子发布怎么做，前提是什么？

参考答案：直接覆盖时写入约需 4 秒（按 500MB 每秒），下游在这段窗口内可能读到不完整文件，轻则解析失败、重则按半成品数据做决策。原子发布是先写同目录临时文件、校验通过后用 mv 改名覆盖目标，改名是原子操作，读者只会看到旧版或新版完整内容。前提是临时文件与目标在同一文件系统，否则 mv 退化为复制加删除、原子性消失；另外已打开旧文件的长驻进程仍读旧内容，需要重读机制配合。

## 深化补充一（2026-12-22）

### 基础知识补充

本节从重试退避切入，失败后别立刻猛敲。生活案例逐步算：调用接口失败后按1、2、4、8秒间隔重试。第一步四次等待共15秒，第二步给下游留出恢复时间，第三步比固定1秒重试少打扰且总等待可控。类比敲门没人应，间隔拉长再敲。

```mermaid
flowchart TD
    A[调用失败] --> B[等待1秒]
    B[等待1秒] --> C[等待2秒]
    C[等待2秒] --> D[等待4秒8秒]
    D[等待4秒8秒] --> E[共15秒]
```

### 深化知识

**定量账：** 指数退避下重试次数每加1，总等待约翻倍，要设上限次数与总时长双保险。**边界：** 非幂等操作如扣款不能盲目重试，重试前要确认上次是否已生效，配合幂等键才安全。

复算代码（标准库 only）：

```python
waits=[1,2,4,8]
print('总等待',sum(waits),'次数',len(waits))
```

### 延伸知识

- 与[Shell脚本编程](工程实践/Shell/Shell脚本编程.md)衔接：退出码判断是重试逻辑的前提。
- 与[幂等设计与接口防重](开发语言/Java/幂等设计与接口防重.md)衔接：重试安全靠幂等键兜底。

### 小技巧与冷知识

- 脚本开头开严格模式，失败早暴露。
- 重试加随机抖动，防多实例同时猛敲。

### 面试与自测（新增1问）

1. 退避间隔1、2、4、8秒，四次共等多久？

参考答案：1加2加4加8等于15秒。
