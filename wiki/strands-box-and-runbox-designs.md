---
name: strands-box-and-runbox-designs
description: Strands Box（AWS Strands Agents 的 OS containment 运行时）与 Runbox（xy200303/runbox，单容器多身份 agent 沙箱）的架构、隔离、策略/凭据、生命周期、API、性能与实现核对；含与 OpenSandbox 的取舍和证据边界
type: project
---

# Strands Box 与 Runbox：两种 Agent 沙箱的设计与实现拆解

> 调研日期：2026-11-26
> 对象识别：**"aws box" = Strands Box**（`strands-agents/box`，AWS Strands Agents 组织下的开源项目，main 提交 `15248506`）；**"runbox" = `xy200303/runbox`**（Go 单二进制、单容器、多身份的 agent 沙箱，v0.2.5，main 提交 `828c5b7`）。
> 目的：为 OpenSandbox 的 agent 沙箱形态提供横向参考，重点看隔离边界、策略与凭据、生命周期、文件/工件接口与单机密度。
> 证据分级：Box 为「设计文档 + 源码路径可核对」；Runbox 为「官方文档 + 源码 + 验证脚本可核对，性能数字为厂商自测」，两者都未在本机复跑。

---

## 0. 结论

1. **两者处在不同层。** Strands Box 是单操作者、单任务的本地 containment 运行时：把 agent 放进 OS 沙箱，用策略中介 shell、网络与 MCP，保护开发机与凭据。Runbox 是单机执行/文件后端：一个长期容器里用 per-identity UID 与私有工作区承载多个身份，给上层应用提供 HTTP 执行与文件接口。OpenSandbox 的对照物是控制面 + 池化容器，三者不能按同一列 feature 直接打分。
2. **隔离边界不同。** Box 的边界是内核强制：macOS Seatbelt、Linux namespaces + seccomp，启动失败即拒绝，没有降级运行。Runbox 把容器当外层边界，容器内靠 UID、文件模式与路径解析做隔离，配额做资源约束；共享内核是明确代价，hostile tenant 要升级到 gVisor 或 microVM。
3. **策略与凭据是 Box 的强项，Runbox 没有对应层。** Box 有 Dogwood（Cedar 超集 + temporal）、phantom 凭据、TLS MITM、响应脱敏、SigV4 与 MCP 两段授权。Runbox 只有部署级单 API key，身份由调用方断言，出口/凭据/策略都留给网关或平台。
4. **生命周期与持久化取向相反。** Box 没有 pause/resume/snapshot，进程结束即 box 结束；Runbox 的工作区跨调用持久，UID 映射落 SQLite，空闲 7 天清理，进程与内存不保留，长期工件由调用方负责。
5. **Runbox 的核心价值是单机密度与工程约束。** 一个二进制、一个容器、一个卷、SQLite，无调度器/外部数据库；厂商验证给出 `exec true` p50 8.5 ms、16 身份并行 667 exec/s（该数字的统计口径见 §6）。Box 的核心价值是把 agent 运行时安全做成可审计的契约。
6. **两者的安全边界都要如实标注。** Box 不做 CPU/磁盘/进程数限制，也不做跨租户隔离；Runbox 的配额是执行前软检查，没有 per-identity cgroups、出口过滤、自定义 seccomp，跨身份 `/proc/<pid>/cmdline` 可见，后台进程可能残留，项目仍很年轻（v0.2.5、1 star、6 open issues、未独立审计）。
7. **对 OpenSandbox 的取舍。** Runbox 适合作为「半可信、轻任务、单命名空间」的轻量执行后端/参考实现：吸收其路径安全、全量限额、快速失败、janitor 与对抗验证；Box 适合作为策略/凭据契约的参考。K8s 池化 container-per-sandbox 仍是不可信代码与强隔离的主路径，Runbox 不能替代。

---

## 1. 定位与证据强度

### 1.1 一张表看清两者的层次

| 维度 | Strands Box | Runbox |
|---|---|---|
| 一句话 | 给 coding agent 用的本机 containment 运行时 | 单机单容器、多身份的执行/文件后端 |
| 仓库/许可 | `strands-agents/box`，Rust，Apache-2.0，developer preview | `xy200303/runbox`，Go 1.26，MIT，v0.2.5 |
| 谁在用 | 开发者在自己的 Mac/Linux 上跑 Claude Code、Codex、Kiro、pi | 应用/Agent 平台通过 HTTP/SDK 调执行与文件 |
| 执行单元 | agent 进程 + 每个 tool/本地 MCP 一个 leaf 沙箱 | 一个容器内 `/bin/sh -c`，per-identity UID |
| 租户模型 | 单操作者；跨租户隔离明确列为 non-goal | 多身份；半可信租户；hostile tenant 需 gVisor/microVM |
| 生命周期 | 一次 `box run` 一个 box；无 pause/resume/snapshot | 工作区跨调用；空闲 7 天清理；进程/内存不保留 |
| 持久化 | 策略历史（redb）、profile storage | 工作区 + SQLite（身份/UID）；调用方负责长期保存 |
| 策略 | Dogwood（Cedar 超集 + temporal），默认拒绝 | 无策略引擎；单 API key；调用方断言身份 |
| 凭据 | phantom + 网关注入 + 响应脱敏 + SigV4 | 无 broker；环境 allowlist，不能按请求注入 secret |
| 资源限制 | 明确不做 CPU/磁盘/进程数限制 | 上传/命令/stdout/输出/配额/超时/并发/保留全有上限；配额是软限制 |
| 出口 | egress gateway + TLS MITM + 策略 | 不过滤；靠容器网络策略/代理 |
| 部署 | 本机；云端嵌 AgentCore Runtime / Lambda MicroVM | Docker 单容器 + 卷；无调度器/外部 DB |
| 成熟度 | 设计完整，性能目标未 benchmark | 140 项对抗验证；项目新，未独立审计 |

### 1.2 为什么不能直接做 feature-by-feature 对比

Box 的威胁模型是「**agent 可能被提示注入攻陷**，但不能碰操作者的其他文件、凭据和内网服务」。它假设一台机器一个操作者，平台负责租户隔离。Runbox 的威胁模型是「**命令与上传文件不可信，持 key 的调用方半可信**」，保护的是同一容器内其他身份的工作区、API key 与宿主机；容器是外层边界，容器内的 UID 与文件权限是第二层。

因此两者的取舍是刻意不同的：Box 用「不做配额/不做多租户」换取单机运行时的安全契约完整；Runbox 用「不做策略/不做强隔离」换取单机部署密度与文件隔离层的完整。把这些 non-goal 当成遗漏，会得出错误的对比结论。

OpenSandbox 处在另一层：控制面负责生命周期、池化与调度，沙箱容器负责执行，execd 负责容器内命令与文件，出口与 S3 工件各有中间件。把 Box 或 Runbox 当成 OpenSandbox 的竞品会错位；有意义的是比较「边界放在哪、谁来授权、状态落在哪、失败如何表现」。

### 1.3 证据清单与边界

| 来源 | 能证明什么 | 不能证明什么 |
|---|---|---|
| `github.com/xy200303/runbox`（仓库元数据、README、`docs/*`、`CHANGELOG.md`、源码、`validation/*`、`docker-compose.yml`） | 架构、默认配置、身份/UID/路径/执行/配额/保留的实现、API 语义、容器加固、厂商验证方法与数字 | 真实 K8s/生产负载下的行为；内核漏洞抵抗；独立复现的性能 |
| `runbox.xyun.dev` | 产品定位、验证图表、部署叙事 | 独立第三方结论；宣传数字的统计口径 |
| 本机源码阅读（`internal/runner`、`internal/server`、`internal/store`、`internal/config`、`sdk/go`、`cmd/runboxd`） | 关键代码路径与边界条件 | 全量审计、模糊测试、CVE 扫描 |
| `github.com/strands-agents/box`（API 元数据、README、`docs/design/*`、`crates/*/README.md`、`Cargo.toml`） | 架构、隔离机制、策略语义、凭据路径、部署 profile、明确的 non-goal | 实际性能；未在本机跑过 |
| AWS Open Source Blog（2026-10） | 产品定位与 preview 状态 | 实现细节；性能 |

Runbox 仓库创建于 2026-10-31，v0.2.5 发布于 2026-11-05，调研时 1 star、6 open issues。这个阶段的项目，文档与源码的漂移、未覆盖的边界条件都比成熟项目更常见；本文按「文档声明 + 源码核对」标注，不把厂商自测当成独立结论。

---

## 2. Strands Box

### 2.1 设计目标与信任模型

Box 的七条 tenets 把立场写得很直接：

- **假设 agent 已被攻陷**。强制必须在 agent 够不到的地方执行，失败关闭；边界内的控制只能加限制，不能建立边界。
- **agent 永远不持有 secret**。凭据在边界处注入并按目的地限定；授权同时检查「谁发」和「发往哪」。
- **默认安全且默认可用**。主流 harness 不改代码即可运行；便利性不能成为 fail-open 的理由。
- **记录每个决策及理由**，并说明记录的局限。
- **定义可移植，平台保证要声明**。同一 agent 定义可跑在笔记本、容器、MicroVM；平台能力不同要披露，不能静默降级。
- **后端可替换，策略引擎固定**。
- **性能是约束**：策略决策目标 <1ms，进程沙箱冷启动 <50ms，可信进程内存 <20MB（均为目标，文档明确说尚未 benchmark）。

明确的 non-goal：**跨租户隔离**（由宿主平台如 Nitro/KVM 负责）、企业零信任网络产品、内核漏洞抵抗。

AWS Open Source Blog 的发布文（2026-10，developer preview）把 Box 概括为 **containment + policy** 两层：OS isolation 建立硬边界，Dogwood Local Engine 在边界内治理动作；所有 enforcement point 用同一套 action 语义（`fs:read`、`http:request` 等）并共享历史。这与仓库内的设计文档一致。

### 2.2 组件与请求路径

一个 box 由三部分组成：agent 的沙箱、每个 tool/本地 MCP server 各自的沙箱、以及跑在所有沙箱之外的 **trusted process**。

| 组件 | 运行位置 | 生命周期 | 作用 |
|---|---|---|---|
| trusted process（`strands-box run` 或库调用方） | 所有沙箱之外 | 整个 run | 持有策略引擎、解释器、网关、CA、secret |
| policy engine | trusted process 内 | 整个 run；历史跨 run 持久 | 授权所有中介请求 |
| broker | trusted process 内，独立线程 | 整个 run | 只路由，不做授权 |
| Strands Shell | trusted process 内 | 单条命令 | 解释 shell；对 `shell:exec`/`shell:spawn` 与 `fs:*` 请求决策 |
| Monty | trusted process 内 | 单个脚本 | 解释 Python 子集；每个文件操作暂停并请求决策 |
| egress gateway | trusted process 内 | 整个 run | `net:connect`、`http:request`、`websocket:connect`、远端 MCP |
| MCP broker | trusted process 内 | 整个 run | 启动本地 stdio server；`mcp:call` |
| collector | trusted process 内 | run 前后 | 记录决策，防伪造/防抑制 |
| trampoline | 沙箱之外 | 到 exec 成目标程序为止 | 先给自己套上 OS 沙箱，再变成目标程序 |
| alias | agent 沙箱内 | 单条命令/单次 MCP 连接 | 把 `zsh`/`bash`/`sh`/`python3`/`python` 的调用转发给 broker |

只有 **agent 沙箱** 拥有 alias 和 `run/box.sock` 的访问权；tool 与本地 MCP server 的沙箱没有 broker socket，因此它们不能请求 Box 代做操作。

```mermaid
flowchart TD
    subgraph agentbox["agent 沙箱"]
        agent["agent / harness"]
        alias["alias：zsh、bash、sh、python3、python"]
    end
    subgraph trusted["trusted process（沙箱之外）"]
        broker["broker"]
        shell["Strands Shell"]
        monty["Monty"]
        mcp["MCP broker"]
        gateway["egress gateway"]
        policy["Dogwood 策略引擎"]
        collector["collector"]
    end
    agent --> alias
    alias -->|"run/box.sock"| broker
    broker --> shell
    broker --> monty
    broker --> mcp
    agent -->|"所有出站请求"| gateway
    shell --> policy
    monty --> policy
    mcp --> policy
    gateway --> policy
    shell -.->|"决策记录"| collector
    gateway -.->|"决策记录"| collector
```

启动时 Box 读 `box.toml`，把进程配置翻译成一组沙箱 grant，再加上运行所需的最小系统路径，然后由 trampoline 应用沙箱并启动 workload。grant 在启动前固定，运行期间不再变化；`box.toml` 与 `policy.dw` 是由 profile/packs 生成的，profile 的 storage 在多次 run 之间保留，但两个 profile 互相不可见。

### 2.3 macOS：Seatbelt

- 用 Sandbox Profile Language（SBPL）生成 profile，`(deny default)` 起手，再加允许规则；通过 `sandbox_init()` 应用到 trampoline 自身。
- profile 由 `box.toml` + 运行最小路径生成；agent 与 tool/MCP 使用不同的 profile：tool 可以 `process-exec*`、可加载自己构建的代码、可看 home 下路径是否存在；agent 只有逐条 `exec` 字面量。
- 子进程继承限制，`exec` 替换程序也不丢失；应用失败则拒绝启动，不存在「没套上但继续跑」的分支。
- 已知边界：写文件夹里的文件时间戳可能无法保留（`file-attributes` 可恢复，但会放宽 `setattrlist` 的风险）；旧版 libomp 因 POSIX shared memory 被拒而启动失败。
- 网络：Seatbelt 只允许连到 Box 本地网关端口；目的地是否放行由网关问策略。`contain_egress = false` 的 tool/MCP 可以绕过网关，这是操作者显式声明的「leaf escape」。

### 2.4 Linux：namespaces + seccomp

- 用 user/mount/process/network/IPC 等 namespace 构造受限视图：user namespace 把外层身份映射成 workload 身份；mount namespace 提供 bind mount 的根；PID namespace 给新的 `/proc`；network namespace 默认无外部路由。
- PID 1 是 namespace reaper，先设 `PR_SET_DUMPABLE=0`，防止 workload 通过 `/proc/1/mem` 读 reaper 内存；`/proc` 只读，阻止通过 process-memory 文件写可执行页。
- 安装静态 seccomp filter：允许 `clone`/`clone3`/`unshare` 创建嵌套 namespace，拒绝 `mount`/`fsopen`；允许 JIT 需要的 `mprotect(PROT_EXEC)`，拒绝 `pkey_mprotect`；拒绝终端注入类 ioctl（`TIOCSTI` 等）；只允许 Unix 与 IPv4 socket，拒绝 IPv6 等其他 family。
- 启动用的 capability 全部清空；嵌套 user namespace 里重新获得的 capability 不能作用于父 namespace。
- **默认不用 Landlock**。可选的 native filesystem policy 走 seccomp notification + BPF LSM：trusted process 用 `CAP_BPF`/`CAP_PERFMON` 装载身份守卫后立刻丢弃，workload 通过 launcher 传监听器和文件系统根，broker 解析路径、查同一策略引擎，只转移已批准的 fd；需要特定内核与 feature build。
- 平台差异会直接拒绝配置：Linux 不能做 write-only（可写 mount 同时可读）、不能只列目录不读内容、不能拒绝尚不存在的路径、metadata-only 树会被省略；IPv6 不可用。

| 能力 | macOS | Linux |
|---|---|---|
| 只读内容 | Seatbelt 拒绝写 | 只读 mount |
| 只写内容 | 支持（读写分离） | 拒绝，要求显式 read 覆盖 |
| 只列目录 | 支持 `list` | 拒绝 |
| 拒绝不存在的路径 | 可按名字拒绝 | 要求路径存在 |
| 可执行内存 | 无额外过滤 | 允许 `mprotect(PROT_EXEC)`，拒绝 `pkey_mprotect` |
| 原生文件策略 | 实验特性 | 实验特性，需 seccomp notify + BPF LSM |

### 2.5 策略：Dogwood

Dogwood 是 **Cedar 的超集**，在 Cedar 的 `permit`/`forbid` 之上加了 `when temporal { … }` 的时间规则，可以读取一个时间窗口内的历史事件。

- **单一 principal**：`Box::Agent::"self"`。规则靠 **action** 区分边界，而不是靠 principal。
- **action 表**：

| 调用方 | action |
|---|---|
| Strands Shell | `shell:exec` / `shell:spawn`；每个文件操作 `fs:read`/`fs:write`/`fs:delete`/`fs:move` |
| Monty | 每个 `os` 调用同上 |
| egress gateway | `net:connect`、`http:request`、`websocket:connect`；远端 MCP 加 `mcp:call` |
| MCP broker | `mcp:call`，以及 `<server>::Action::"<tool>"` 的工具级细化 |

- **deny-overrides，且没有编译内置规则**：空策略 = 全部拒绝；`forbid` 覆盖 `permit`；未匹配 = 拒绝。要限流/限额只能用 `forbid`。
- **每 box 一个引擎**：一个进程一个引擎、一个历史，规则可以把「通过 Shell 读过的文件」和「之后的网络请求」关联起来；多个引擎会导致同一条规则在两边都装上、却都不匹配。
- **可达路径检查在策略之后、只拒绝**：拒绝 box 目录、本次加载的 `box.toml`/policy、操作者 home/agent home/workspace 之外的路径；策略 permit 不能覆盖它。它**不保护** home 里的凭据目录（`~/.ssh`、`~/.aws`），所以 `fs:*` 规则必须写路径条件。
- **历史**：redb 持久化，跨 run 保留；只记录到达策略引擎的事件，agent 自己 syscall 读文件不会进历史；策略历史不是完整审计，不能证明未被篡改。
- **log-only 模式**：可记录 `would_deny` 而不实际拒绝，用于灰度规则。
- **无人工审批**：决策只有 allow/deny，规则不能暂停等人工批准。

### 2.6 凭据与出口

这是 Box 最值得借鉴的部分。

- **route**：`[egress.<name>]` 声明目的地与凭据来源，来源可以是 `env://NAME`、`file:///path`、`op://vault/item/field`、`aws://profile`、`credsd://credential`，或声明的 secret-source 程序。
- **phantom**：启动时给 workload 注入一个非 secret 的占位 token；真值只留在 trusted process。workload 能读到 phantom，但拿它去外部认证没有用。
- **注入位置**：公开的 `InjectMode` 有 `header`、`basic_auth`、`url_path`、`query_param` 四种构造器，不含 body。`header`/`url_path` 必须恰好一个 `{}` 占位，header 名按 RFC 7230 校验，query 名只允许 ASCII 安全字符。
- **TLS 终止**：gateway 自己终止连接，用每 box 的 CA 做 MITM，检查请求内容；对绑定目的地，若请求是明文 HTTP，直接 403，不附加 secret。凭据请求拒绝压缩响应，因为无法扫描。
- **响应脱敏**：把响应里出现的 secret 字面量替换成 `[REDACTED]`，流式响应保留一个小于 secret 长度的尾窗口，处理跨 chunk 匹配。
- **签名类**：`aws://profile` 用 SigV4 在多个 header 上重签，不产生 phantom；`credsd://` 支持短期 credential，签名路线每请求取一次。
- **两段决策**：`net:connect` 在域名解析前问一次、每个解析后的 IP 再问一次；`http:request` 在请求序列化后问一次；`websocket:connect` 单独 action。Box 没有内置的云元数据黑名单，必须由策略 `forbid` 掉 `169.254.*` 等地址。
- **共享边界**：一个 box 内所有进程共用同一组 route；gateway 分不清请求来自 agent、tool 还是 MCP server，所以不能把某个凭据只给某一个进程。这是 Box 明确承认的模型限制。
- **native egress 例外**：tool/MCP 可声明 `contain_egress = false` 绕过网关，代价是绕过策略、凭据注入与流量记录；agent 本身不允许。

### 2.7 MCP 与解释器

- **本地 stdio MCP**：每个 server 在自己的 leaf 沙箱里跑，只有 `shell:spawn` 被允许且参数匹配时才启动；server 的命令来自配置表。`mcp:call` 是服务器级 permit，工具级 action 可以再收窄（两段门）。
- **远端 MCP**：请求走 egress gateway，gateway 对声明的 host/IP 做 `mcp:call` 决策。Box 明确提示：同一应用如果有未声明的别名地址可达，工具限制可能被绕过；需要把网络/HTTP 规则也限制到同一组目的地。
- **Strands Shell**：Rust 实现，跑在 trusted process，替代宿主 shell；实现常用命令（`cat`、`grep`、`curl` 等），每个文件操作先决策再执行；不实现的程序走 `shell:spawn`，在 **自己的 leaf 沙箱** 里跑，继承 tool 的 grant，没有 broker socket。
- **Monty**：Pydantic 的 Rust Python 子集解释器，跑在 trusted process；每个 `open()`/`Path.read_text()`/`os.listdir()` 都暂停解释器，交给 Box 决策并执行；只暴露 `fetch()` 一个网络函数；`import subprocess` 直接失败；不支持 PyPI 包；脚本之间不保留状态。`python3`/`python` 默认就是 Monty，除非 `monty = false`。
- **后果**：agent 沙箱里没有真正的 CPython、不能 `pip install`、不能跑任意二进制；需要原生工具链时，必须声明为 tool，让它在自己的 leaf 沙箱里跑。这对 coding agent 的兼容性靠 alias + 预置 packs 解决。

### 2.8 生命周期、部署与限制

- 每次 `box run` 一个 box，一个 box ID（`b-…`），一个 box 目录，目录上有排他锁；第二次 run 同一目录会失败。`--box-id` 可复用同一 box，让按时间计数的规则继续累计。
- **没有 pause/resume/snapshot**：box 的生命周期等于进程；进程结束，box 结束。可持久的是策略历史与 profile storage，不是运行中的进程/内存。
- 云端部署 profile：**Amazon Bedrock AgentCore Runtime**（托管代码或客户容器，ARM64，端口 8080，`GET /ping` + `POST /invocations`）、**Lambda MicroVM**（生命周期 hook：ready/validate/run/resume/suspend/terminate）。这些平台负责内核与租户隔离，Box 负责 box 内的 containment。
- 性能目标（文档明确「asserted but not yet benchmarked」）：策略 <1ms/决策；进程沙箱冷启动 <50ms；MicroVM 约 125ms；trusted process <20MB RSS。
- 明确不做：CPU/磁盘/进程数限制；跨租户隔离；内核漏洞抵抗；对远端 MCP 服务的行为负责；对 agent 写出的、在别处执行的代码负责。
- 审计边界：记录每个决策，但记录不签名、不链式、可被能写记录文件的人修改，也可能丢失；策略历史只覆盖到达引擎的请求。

### 2.9 评价

**强项**：

- 目前公开资料里最完整的「agent 运行时安全」设计：OS 强制 + 策略中介 + 凭据边界 + 决策记录，四层职责清楚。
- fail-closed 写进产品契约：应用失败就拒绝启动，没有静默降级。
- 策略动作按边界划分，能把文件读、shell、网络、MCP 串成时间规则；这是 OpenSandbox 目前最缺的一层。
- 凭据 phantom + TLS 终止 + 响应脱敏 + SigV4，覆盖了「agent 不持真值」的完整链路。
- MCP 本地/远端两条路径都有明确授权点。

**代价**：

- 单机/单任务模型，没有调度、池化、配额、多租户；云端要靠 AgentCore/Lambda 提供隔离。
- 没有 pause/resume/snapshot，不适合长会话或需要保留进程现场的场景。
- 解释器跑在所有沙箱之外（trusted process 内），策略之下没有凭据地板：宽 `fs:*` permit 能读到 `~/.ssh`、`~/.aws`，文档自己把这称为「产品最宽的暴露面」。
- Linux 有较多能力缺口（write-only、list、absent deny、IPv6、metadata-only），跨平台行为不一致。
- 性能数字是目标值，未 benchmark；实际内核/文件系统差异需要逐环境验收。
- 不是「沙箱即服务」：没有 REST 控制面、没有镜像/池、没有 S3/卷编排。

---

## 3. Runbox

### 3.1 设计目标与不做什么

Runbox 的 goals 写得很克制：

- 给 agent 一个跨多次调用可编辑的 Linux 工作区；
- 单机可跑，不需要集群或调度器；
- 在同一台机器上，对**互不敌对**的用户提供足够的执行隔离；
- 部署单元尽量小：一个二进制、一个容器、嵌入式 SQLite；
- 线协议能被任何语言使用。

对应的 non-goals 同样明确：

- 不做 hostile tenant 之间的强隔离；这需要 gVisor、microVM 或每租户一个容器；
- 不做分布式调度；一个 runner 只拥有本地工作区；
- 不做跨副本的共享存储或身份路由；负载均衡的 sticky routing 是运维责任；
- 不做文件系统级磁盘配额与 per-command 出口过滤；runner 只做执行前的软检查；
- 不托管 agent 或模型循环；它只执行命令、存文件。

核心设计是 **one box, many identities**，也就是 dify-sandbox 的形态：一个长期容器，多个身份；每个身份一个稳定 UID、一个私有工作区，一个进程服务所有身份。Runbox 在这个形态上加了文件隔离层：per-identity 工作区、配额、符号链接安全的路径解析、有界输出。持久化由调用方负责。

官方对代价的表述很直接：

> The choice optimizes single-machine deployment and resource use, not hostile-tenant isolation. The shared kernel is the trade-off; gVisor or one container per trust domain is the upgrade path, and neither changes the HTTP contract.

以及：

> The container itself is the outer boundary. Runbox hardens the inside; it does not replace the container runtime.

这两句话决定了它的适用面：半可信内部用户、单机、轻到中等负载；不适合把共享内核当成 microVM 边界。

### 3.2 组件与数据布局

```mermaid
flowchart LR
    C["SDK / 应用"] -->|"HTTP + Bearer + X-Runbox-*"| S["runboxd"]
    S --> H["internal/server（Gin）"]
    S --> CFG["internal/config（RUNBOX_*）"]
    S --> R["internal/runner"]
    R -->|"fork/exec + setuid"| SH["/bin/sh -c"]
    R --> DB[("state/runbox.db（SQLite）")]
    R --> WS[("workspaces/<key>")]
```

| 包 | 作用 |
|---|---|
| `sdk/go/` | 公开 Go SDK：线协议类型、路径/身份校验、HTTP 客户端；不 import `internal/` |
| `internal/config/` | 环境变量解析与校验 |
| `internal/runner/` | 工作区、UID 分配、执行、输出收集、janitor |
| `internal/store/` | SQLite（GORM）身份、UID 映射与元数据 |
| `internal/server/` | Gin 路由、认证、身份解析、body 限制、流式上传/下载 |
| `cmd/runboxd/` | 装配、日志、信号、优雅关闭 |
| `sdk/python/`、`sdk/node/` | Python/Node 客户端，接口与 Go SDK 对齐 |
| `website/` | 静态产品站，部署在 GitHub Pages |

服务端依赖具体的 `*runner.Runner`；编译期断言保证它满足 `sandbox.Backend`。SDK 不依赖服务端。这个分层很小，读起来成本低，也是它“可审计”的一部分。

文件布局：

```text
<root>/
├── workspaces/
│   └── <key>/                       0750，owner 为该身份的 UID
│       ├── files/                   上传输入
│       ├── out/                     返回给调用方的工件
│       ├── .tmp/                    TMPDIR、TEMP、TMP
│       ├── .cache/  .config/        XDG 目录
│       ├── .local/                  pip --user、XDG data
│       ├── .npm-global/             npm global prefix
│       └── .npm-cache/
└── state/
    ├── runbox.db                    SQLite：身份、UID、元数据
    ├── runbox.db-wal                运行时的 WAL
    └── runbox.db-shm                运行时的共享内存索引
```

`<root>` 在镜像里是 `/workspace`，从源码直接跑时默认 `.runbox`。SQLite 使用 `glebarez/sqlite`（纯 Go），开启 WAL、`synchronous=NORMAL`、`busy_timeout=5000`、`foreign_keys=ON`、`MaxOpenConns(1)`；数据库、WAL、SHM 都 chmod `0600`。`identities` 表的主键是 64 字符的 canonical key，另有 mode、namespace、principal、唯一 UID、创建/最近访问时间。SQLite 只存身份与 UID，不跟踪单个文件；工作区就是普通目录。

### 3.3 身份与 UID 模型

身份必须恰好是两种形式之一：

| 形式 | 请求头 | 规则 | 持久化 |
|---|---|---|---|
| 单 token | `X-Runbox-Identity` | 1–256 个可见 ASCII，不含空格 | 原始 token 不落盘 |
| scoped | `X-Runbox-Namespace` + `X-Runbox-Principal` | 各 1–128 个 `[A-Za-z0-9._-]` | namespace/principal 落 SQLite |

同时给两种形式、只给 scoped 的一半、空值、非法字符、重复 header 都返回 `400 bad_request`。两种形式都归一化成 SHA-256 canonical key；目录、UID 分配、锁都用 key，而不是原始值。scoped 的 namespace/principal 会存进 `identities` 表，给未来的租户级操作留元数据；token 不持久化。这个设计避免了 token 泄漏到磁盘，但也意味着 token 一旦变化就是新身份、新工作区。

Linux 上如果 runner 以 root 启动，每个身份从 `[RUNBOX_UID_MIN, RUNBOX_UID_MAX)` 拿一个 UID，默认 `20000..62000`，即 42,000 个身份。分配写入 SQLite，重启后同一身份保持同一 UID，已有文件的 owner 不会错位。池是有限的；耗尽返回 `409 uid_exhausted`，不会隐式复用或推导 UID。命令通过 `syscall.Credential` 切到该 UID，GID 等于 UID，补充组被清空。

关键目录模式：

| 对象 | 模式 | 作用 |
|---|---|---|
| `<root>` | `0755` | 可进入 |
| `workspaces/` | `0711` | 其他 UID 能按路径到达自己的工作区，但不能枚举别人的 key |
| `workspaces/<key>/` | `0750` | owner 为该身份 UID；其他 UID 不能进入 |
| `.tmp/`、`.cache/`、`.config/`、`.local/`、`.npm-global/`、`.npm-cache/` | `0700` | 身份私有 |
| `files/`、`out/` | `0750` | 身份私有 |
| 上传文件 | `0640` | owner 为该身份 UID |
| `state/` | `0700` | 只有 runner 可读 |
| `runbox.db`、`-wal`、`-shm` | `0600` | 身份表不可被 sandbox 读取 |

`workspaces/` 目录必须保持 `0711`：如果“加固”成 `0700`，sandbox UID 连自己的工作区都进不去，所有 `exec` 会以 `fork/exec /bin/sh: permission denied` 失败。这一点文档专门警告过，属于实现约束而不是可调项。

UID 释放发生在 `DELETE /v1/workspace` 和保留期过期时。释放前先 `killUIDProcesses` 扫描 `/proc/*/status`，把该 UID 的所有进程 `SIGKILL` 掉；只有清干净才删身份行、把 UID 放回池。源码里有一个值得注意的边界：如果 2 秒内仍有进程杀不掉，`releaseIdentity` 会保留映射并记录 warning，但 `DELETE /v1/workspace` 仍向调用方返回成功。结果是工作区被删了，UID 仍被占着。`Sweep` 只遍历仍然存在的 `workspaces/<key>` 目录，所以这个映射不会自动过期；只有同一身份再次 `DELETE /v1/workspace`，或再次调用重建工作区后由 sweep 过期，才会再尝试释放。对 UID 池是慢性占用，运维要监控 `uid_exhausted` 与残留进程。

如果 runner 不是 root（Linux 本地开发）或平台不是 Linux（测试），命令以当前用户运行，UID 隔离关闭；HTTP 与文件行为不变，但不要把这套模式当成生产隔离。

工作区 owner 检查是廉价的：每次执行前只看 workspace、`files/`、`out/` 三个点的 owner；任一不匹配就 `chownTreeIfNeeded` 递归 `Lchown` 整棵树。把数据从别处搬进来、或改了 UID 范围时会触发；大树会有一次性成本。

### 3.4 隔离与路径安全

容器是外层边界；容器内是 per-identity UID + 文件模式。一个身份即使猜到别人的 `<key>` 路径，也不能 `chmod`、覆盖或读取别人的文件；`workspaces/` 的 `0711` 让它无法枚举 key；`state/` 的 `0700` 与 DB 的 `0600` 让身份表不可读。

路径处理是 Runbox 最值得逐行看的实现：

```text
NormalizeRel
  ├─ 反斜杠转 /
  ├─ 去掉 ./ 前缀
  ├─ 拒绝绝对路径、盘符、控制字符、空段、..
  └─ 只保留工作区相对路径
        │
        ▼
secureJoin
  ├─ 词法 join + 第一次 containment 检查
  ├─ EvalSymlinks(root)
  ├─ EvalSymlinks(target)
  └─ 第二次 containment 检查
        │
        ▼
open / read / list / delete
```

第二次检查是关键：命令可以在自己的工作区里创建 `out/link -> /etc/shadow`，而 runner 以 root 运行；如果只做词法检查，下载这个路径就会以 root 身份读到 sandbox UID 本来读不到的文件。`secureJoin` 先解析根与目标的符号链接，再确认解析后的目标仍在根内，否则 `400 path escapes the workspace` 或 `404 not found`。

`ensureSubdir` 逐段创建 `files/`、`out/` 等目录：遇到符号链接或非目录项，先 `RemoveAll` 再 `mkdir`；已存在的目录不改 mode，因为 `chmod` 会跟随符号链接，而工作区对身份可写。`OpenPath` 在打开前先 `Lstat`，只接受普通文件；FIFO 不会让请求阻塞（验证里 `mkfifo out/pipe` 约 2 ms 返回 404）。`BatchFiles` 与 `/v1/archive` 跳过符号链接；`collectOutputs` 跳过目录、符号链接、零字节文件、以及早于 `startedAt - 1s` 的文件，避免把历史文件或挂载点带进响应。

上传路径同样收紧：文件名被压平成单段，写入 `files/` 下的临时文件后 `replaceFile`；大小由 limit reader 控制，`Content-Length` 撒谎也会在读取时被截断；文件 chmod `0640` 并 chown 给身份 UID；multipart 里重复的 `command` 字段直接 400，第二个不会执行。

验证里还覆盖了硬链接走私：`ln /etc/shadow out/x` 被内核 `protected_hardlinks` 拒绝。这个缓解依赖宿主机 sysctl，不是 Runbox 自己实现的；换一台关闭该保护的机器，结论要重跑。

剩下的边界是共享内核带来的，文档写在 `docs/security.md`，不应该被“per-identity UID”掩盖：

- 所有身份共享 PID namespace，`/proc/<pid>/cmdline` 可见；`ps` 能看到别人的参数。不要把 secret 放进 argv。
- `/tmp` 是容器级 tmpfs，所有身份共享；`TMPDIR` 默认指向工作区，但硬编码 `/tmp` 的工具会落在这里。`0600` 文件别的 UID 读不到，文件名可见。
- 没有 per-identity cgroups；一个身份可以吃掉容器的大部分 CPU/内存，拖慢别人。
- 没有自定义 seccomp；用 Docker 默认 profile。
- 后台进程（`nohup`、`setsid`）可以在请求结束后继续跑；只有超时的进程组会被杀，工作区删除/过期才会按 UID 清理。
- runner 以 root 做 chown/chmod/路径解析；一个残留的恶意进程可以与 root 侧文件操作竞态。UID 权限与符号链接复查能挡住跨身份读取，但 hostile lingering process 应该用 gVisor 或每租户一个容器处理。

### 3.5 执行、并发与配额

一次 `Exec` 的顺序：

1. 校验身份与命令：非空、无 NUL、长度不超过 `RUNBOX_MAX_COMMAND_BYTES`（默认 64 KiB）。
2. 取 per-identity mutex；再非阻塞地取全局 semaphore；满了立刻 `409 busy`。
3. `ensureWorkspace`：创建/修复工作区与 XDG/home 子目录。
4. `dirSize(workspace)`；超过 `RUNBOX_QUOTA_BYTES`（默认 1 GiB）返回 `409 quota_exceeded`。
5. 如果允许降权，检查 workspace、`files/`、`out/` 的 owner；不匹配就递归 chown。
6. timeout 缺省 60s，超过 `RUNBOX_MAX_TIMEOUT`（默认 300s）则截断。
7. 启动 `/bin/sh -c <command>`：`Dir` 为工作区，新进程组（`Setpgid`），Linux 上设置身份 credential。
8. stdout/stderr 各用一个 head+tail 有界缓冲；命令结束后把 stderr 追加到 stdout。
9. 超时或客户端取消：`kill(-pid, SIGKILL)` 杀整个进程组，`WaitDelay=5s` 防止孙进程占着管道导致 goroutine 泄漏；返回 `409 timeout` 或 `408 canceled`。
10. 收集 `out/` 下本次调用期间产生的普通文件，按名称排序，受文件数/总字节上限约束；释放锁与 semaphore。

命令环境不是继承，而是从 allowlist 重建：

```text
HOME=<workspace>
PATH=<workspace>/.local/bin:<workspace>/.npm-global/bin:/usr/local/sbin:...
TMPDIR/TEMP/TMP=<workspace>/.tmp
XDG_CACHE_HOME=<workspace>/.cache
XDG_CONFIG_HOME=<workspace>/.config
XDG_DATA_HOME=<workspace>/.local/share
PIP_USER=1
PIP_INDEX_URL=<RUNBOX_PIP_INDEX>
PYTHONUSERBASE=<workspace>/.local
NPM_CONFIG_PREFIX=<workspace>/.npm-global
NPM_CONFIG_CACHE=<workspace>/.npm-cache
NPM_CONFIG_REGISTRY=<RUNBOX_NPM_REGISTRY>
GIT_TERMINAL_PROMPT=0
LANG/LC_ALL=C.UTF-8
```

关键点是 `RUNBOX_API_KEY` 不在环境里；镜像的 `ENV` 也不会自动继承，所以 pip/npm 镜像被烘进 `/etc/pip.conf` 与 `/etc/npmrc`，再由 `RUNBOX_PIP_INDEX` / `RUNBOX_NPM_REGISTRY` 覆盖。接口没有 per-request env 字段；要按用户注入 secret，必须走外部凭据网关或代理。

非零退出是正常结果：HTTP 200 + `exit_code`，stdout/stderr 仍然返回。只有超时、取消、忙、配额、UID 耗尽等才用错误状态。

默认限额：

| 限制 | 默认 | 超额行为 |
|---|---|---|
| 单文件上传 | 20 MiB | `413 too_large` |
| 整个请求 body | 200 MiB | `413` |
| 命令长度 | 64 KiB | `400` |
| multipart 附件数 | 64 | `400` |
| stdout 捕获 | 200 KiB | head+tail 截断，中间标记 |
| 单次返回文件数 | 20 | 截断列表 |
| 单次返回总字节 | 200 MiB | 截断列表 |
| batch 上传文件数 | 1000 | `400` |
| archive 文件数/总字节 | 1000 / 1 GiB | 截断/400 |
| 工作区配额 | 1 GiB | 执行前 `409 quota_exceeded` |
| 默认/最大 timeout | 60s / 300s | 截断/`409 timeout` |
| 并发命令 | 2 | `409 busy`，无队列 |
| 空闲保留 | 7 天 | janitor 删除 |
| UID 池 | 20000..62000 | `409 uid_exhausted` |

并发有两个独立机制：per-identity mutex 串行化同一身份的 `SaveFile`、`Exec`、`DeleteWorkspace`，避免 chown、上传、删除互相踩；全局 semaphore 限制同时执行的命令数，默认 2，满了非阻塞返回 409，刻意不做有界队列——排队会掩盖过载并占用 fd。读操作 `OpenPath`、`List` 不拿身份锁，可以在命令执行期间跑。janitor 用 `TryLock`，有执行在飞的工作区跳过。

配额是执行前检查，软限制：一条命令可以在检查通过后继续写，直到卷满。配额统计整个工作区，包含 pip/npm 安装、缓存与临时文件，所以 `.local/`、`.npm-global/`、`.cache/` 也计入。超过配额后连 `rm` 都跑不了，所以提供 `DELETE /v1/path?path=...` 直接删文件/目录，或 `DELETE /v1/workspace` 整仓重置。真正的磁盘上限要靠卷配额（XFS project quota、Kubernetes `ephemeral-storage`、每租户独立卷）。

保留是后台 sweep：默认每小时一次，取工作区树里最新的 mtime；空闲超过 `RUNBOX_RETENTION`（默认 7 天）且没有执行持锁，就删目录并释放 UID。下一次调用会重建工作区与标准目录。

实现代价要一并看：

- `dirSize` 在每次 exec 前遍历整个工作区；文件很多时，exec 前的固定开销会随树大小增长。
- `chownTreeIfNeeded` 在 owner 不匹配时递归整棵树；迁移数据后会触发一次。
- sweep 的 `lastModified` 也遍历整棵树；大工作区会拉长 janitor 的持锁时间。
- `releaseIdentity` 在全局 `r.mu` 下扫描 `/proc`，最多等 2 秒；一个杀不掉的进程会短暂阻塞其他身份的身份锁获取与 UID 分配。

这些都不是正确性问题，但会影响“大工作区 + 高身份数”下的尾延迟；厂商的 8.5 ms 数字来自小工作区，不能直接外推。

### 3.6 API、认证与错误语义

默认监听 `:8099`，Base URL `http://host:8099`。

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/health` | liveness、版本、uptime；匿名 |
| GET | `/ready` | 数据目录存在且 state 可写；匿名 |
| GET | `/metrics` | Prometheus 文本；需要 Bearer |
| GET | `/v1/capabilities` | 限额与启动时探测到的工具 |
| POST | `/v1/exec` | 执行命令；JSON 或 multipart |
| POST | `/v1/files` | 上传单文件，字段名 `file` |
| POST | `/v1/files/batch` | 批量上传，重复字段 `files` |
| GET | `/v1/path?path=out/x` | 按工作区相对路径下载；支持 Range/HEAD |
| DELETE | `/v1/path?path=out/x` | 删除单个路径；配额逃生的入口 |
| GET | `/v1/list?path=out` | 列一层目录 |
| GET | `/v1/archive?path=out&path=tmp/x` | 多路径/目录打 tar 流下载 |
| DELETE | `/v1/workspace` | 删除工作区并释放 UID |

认证是**部署级单一 API key**：`Authorization: Bearer <RUNBOX_API_KEY>`，常数时间比较；`/health`、`/ready` 匿名；`/metrics` 也要 key。没有 per-tenant key、没有 rate limit；`RUNBOX_ALLOW_ANONYMOUS=1` 只用于本地开发。文档把这把 key 定义为 full-admin secret：任何持有者都能用任意身份、吃满并发。

身份由调用方通过 `X-Runbox-*` 断言。生产部署要求前置网关做认证、限流、审计，并在转发前**剥离客户端自带的 `X-Runbox-*`**，再由网关写入可信的 namespace/principal。直接暴露 runner 等于让任何 key 持有者伪造任意身份。

`/v1/exec` 的 JSON 形状：

```json
{
  "command": "python3 analyze.py files/input.csv",
  "timeout_seconds": 60
}
```

multipart 额外接受重复的 `files` 字段，文件先落到 `files/`，命令用 `files/<name>` 引用；文件名被压平成单段。响应：

```json
{
  "exit_code": 0,
  "stdout": "hello\n",
  "files": [
    {"name": "report.csv", "path": "out/report.csv", "size": 1280}
  ],
  "duration_ms": 321
}
```

HTTP 200 只表示命令跑了，不表示成功；要看 `exit_code`。`stdout` 是 stdout 后接 stderr（stderr 非空时），超长时保留头尾并在中间标记截断。`files` 只包含 `out/` 下本次调用期间被触碰的普通文件；空结果是 `[]`，不是 `null`。

错误码：

| 状态 | code | 含义 |
|---|---|---|
| 400 | `bad_request` | 字段、路径、身份非法；重复 `command` 也走这里 |
| 401 | `unauthorized` | 缺失/错误 Bearer |
| 403 | `forbidden` | 文件属于另一个工作区 |
| 404 | `not_found` | 文件/目录/工作区不存在 |
| 408 | `canceled` | 客户端取消，进程组被杀 |
| 409 | `busy` | 并发满，无队列 |
| 409 | `timeout` | 命令超时，进程组被杀 |
| 409 | `quota_exceeded` | 工作区超配额 |
| 409 | `uid_exhausted` | UID 池耗尽 |
| 413 | `too_large` | 上传/请求 body 超限 |
| 415 | `unsupported_media_type` | Content-Type 不支持 |
| 500 | `internal` | 未预期失败 |

`/v1/files/batch` 不是事务：前面的文件写成功、后面的失败，已写的会留下。`/v1/archive` 是 tar 流，受文件数与总字节限制。下载支持 `Range` 与 `HEAD`；响应带 `X-Request-Id`，日志里也有同一个 ID。

`/v1/capabilities` 返回版本、OS/arch、当前限额、以及启动时 `exec.LookPath` 探测到的 python/node/npm/libreoffice/pdftotext/git。SDK 的默认值与服务端默认值对齐（例如 upload 20 MiB、stdout 200 KiB、output 20 files/200 MiB、quota 1 GiB、timeout 60/300s），但客户端仍应先读 capabilities。

API 没有版本协商：`docs/api.md` 明确说这是唯一契约，破坏性变更要求客户端与服务端一起升级。接口也没有幂等键；对会修改工作区的命令，重试语义由调用方承担，网关/SDK 不能盲目重放。

### 3.7 容器加固与部署

官方 compose 的基线：

- 只读根文件系统；
- `/tmp` 挂可执行 tmpfs（compose 为 1 GiB；README 的 `docker run` 示例为 512 MiB）；
- `cap_drop: ALL`，只加回 `CHOWN`、`FOWNER`、`SETUID`、`SETGID`、`DAC_OVERRIDE`，再加 `KILL`；
- `no-new-privileges`；
- tini 作为 PID 1，回收被杀命令树留下的僵尸；
- 内存、CPU、pids 限制（参考值 2 GiB、2 vCPU、256 pids）；
- 只挂工作区卷；
- healthcheck 打 `/ready`，`restart: unless-stopped`。

容器内以 root 运行，这是 UID 分配的前提；它在自己的 namespace 里，不是宿主 root。启动时如果进程是 root 但缺少所需 capability，直接失败关闭；`RUNBOX_ALLOW_MISSING_CAPS=1` 只用于开发。六个 capability 的用途分别是：chown 工作区（CHOWN/FOWNER）、切 UID/GID（SETUID/SETGID）、root 侧读写身份文件（DAC_OVERRIDE）、超时杀别的 UID 的进程（KILL）。不要额外加 `SYS_ADMIN`、`NET_ADMIN`、`DAC_READ_SEARCH`。

镜像三个变体，API 相同：

| 变体 | 下载大小 | 内容 | 适用 |
|---|---|---|---|
| `full` | ~600 MB | LibreOffice、CJK 字体、pandas/numpy、Node 文档库、build tools | Office/表格/数据/原生扩展 |
| `minimal` | ~170 MB | Python、Node、npm、git/curl/jq/rg/fd/bat/tree/file/sqlite3、pdftotext | 代码、文本、PDF 提取 |
| `toolbox` | ~285 MB | minimal + build-essential/headers，不含 Office | 需要编译、不需要 Office |

解包后占用约为下载大小的 3–4 倍；`minimal` 在 `docker images` 里约 700 MB。命令默认走清华 PyPI 与 npmmirror；离线/内网部署要改成内部镜像，并确认镜像内的 `/etc/pip.conf`、`/etc/npmrc` 与 `RUNBOX_PIP_INDEX`、`RUNBOX_NPM_REGISTRY` 一致。

生产前置条件（`docs/production.md`）：

- rootful 容器运行时；rootless 可能映射不了 UID 池；
- 六个 capability 齐全，启动失败关闭；
- 只读根、可执行 tmpfs、可写工作区卷、`no-new-privileges`；
- 容器级内存/CPU/pids 限制；
- 真正的卷配额；`RUNBOX_QUOTA_BYTES` 只是执行前检查；
- 出口策略/代理；runner 本身不过滤出站；
- 网关做 TLS 与调用方认证；如果网关写身份头，先剥离客户端自带的；
- 不在镜像里烘应用 secret；命令能读 world-readable 文件。

运维上还有几条硬约束：

- 工作区是缓存，`out/` 由调用方持久化；`state/runbox.db` 是身份与 UID 的唯一副本，用 SQLite 工具备份，放本地块存储，不要放 NFS/SMB。
- 多副本需要按 canonical identity key 做 sticky routing；同一个 `/workspace` 不能读写挂给两个 runner（UID 映射、janitor、SQLite 都假设单写者）。跨副本共享存储/身份路由是 non-goal。
- 建议每天 `--force-recreate` 丢弃 `/workspace` 之外的运行时状态；卷保留。
- 定期重建镜像、跑 `govulncheck`/`npm audit`/Trivy；镜像带 SBOM/provenance，签名镜像还在 roadmap。
- 监控 `/ready`、5xx、`409 busy`、timeout、磁盘、重启/OOM；`/metrics` 的 label 刻意只到状态类与错误原因，不把身份/路径做 label。

### 3.8 验证与性能

厂商的验证报告是 140 项对抗检查、0 bypass，环境是 Docker Desktop、Linux 容器、16 vCPU/24 GiB，默认并发 2、配额 1 GiB、上传 20 MB、stdout 200 KiB、附件 64，每个测试用新身份。

| 类别 | 检查数 | 结果 |
|---|---|---|
| 路径与编码 | 22 | 全部拒绝，无泄漏 |
| 身份 header | 19 | 缺失/混合/半套/非法/重复/超长均 400 |
| 容器边界 | 11 | 命令以非 root 运行（runner 本身为 root）、只读根、无 sudo、跨 UID 不可 signal、无 namespace |
| 认证 | 10 | 无有效 Bearer 均 401；只有 `/health`、`/ready` 匿名 |
| 身份隔离 | 9 | 跨租户读返回 404 或 Permission denied |
| 资源限制 | 4 | 在文档限额处 413/400/409 |
| HTTP 表面 | 3 | 错误方法被拒 |
| 深度攻击 | 36 | 硬链接、FIFO、符号链接竞态、`/proc`、内核逃逸、请求走私、UID 回收 |
| 混淆与嵌套 | 26 | base64/hex/eval、三级脚本、路径拼接、动态 `unshare`/`chroot` |
| **合计** | **140** | **0 bypass** |

深度攻击里值得记的几条：`ln /etc/shadow out/x` 被 `protected_hardlinks` 拒绝；`mkfifo out/pipe` 后请求约 2 ms 返回 404；3 个读者对 1 个符号链接交换者跑 4 秒，0 次成功读取；`/proc/1/environ` permission denied；跨身份 `/proc/<pid>/cmdline` **可见**（文档承认的边界）；`unshare -Urm`、`mount`、`chroot` 均 EPERM；`/var/run/docker.sock`、`/dev/mem` 不存在；multipart 双 `command` 400；`?path=a&path=../../etc/shadow` 取第一个值；1001 个 `path` 参数 400；删工作区后新身份拿不到旧路径。

性能（厂商自测，Docker Desktop 16 vCPU）：

| 指标 | 结果 |
|---|---|
| `exec true` | p50 8.5 ms，p95 30.9 ms，max 33 ms |
| 新身份首次 exec | p50 20.2 ms |
| `python3 -c pass` | p50 38.2 ms |
| `node -e 0` | p50 196.8 ms |
| 2/4/8/16 身份并行 | 67/367/493/667 exec/s |
| 同一身份 3 × `sleep 1` | 3.03 s（严格串行） |
| 并发 8 × `sleep 2`，上限 2 | 6 个快速 409，2 个执行 |
| 上传 1/10/19 MB | 29.9/40.8/60.4 MiB/s |
| 下载 32 MB | 66.4 MiB/s |
| 32 MB 文件 Range 读 1 MB | 46 ms，206 |
| 500 文件 list/tar | 10 ms / 60 ms |
| 一次 exec 带 20 个附件 | 30 ms |

这些数字的边界要说清楚：它们来自 Docker Desktop，不是 K8s；工作区小，没有触发 `dirSize`/`chownTree` 的树遍历成本；没有 gVisor；没有真实 LibreOffice/pandas/Node 大任务；没有独立复现。更关键的是并行吞吐的统计口径：`validation/rbtest.py` 的 `bench_concurrency` 对每个线程只调 `exec_cmd`，不检查返回状态，然后用 `workers / elapsed` 算 rate；如果请求因 `RUNBOX_MAX_CONCURRENCY` 返回 409，也会被计入“exec/s”。默认并发 2 时，16 个并行请求不可能都真正执行；667 exec/s 要么来自测试时提高了并发，要么混入了快速失败的 409。报告没有说明是哪种。所以这个数字只能当“量级参考”，不能当“默认配置下的成功执行吞吐”。

### 3.9 评价

**强项：**

- **部署单元极小。** 一个二进制、一个容器、一个卷、SQLite；没有调度器、控制面、外部数据库。对单机、边缘、内网旁路场景，运维成本远低于 K8s 池化。
- **边界写得诚实。** `docs/security.md` 把共享内核、`/proc` 可见、共享 `/tmp`、无 per-identity cgroups、软配额、无出口过滤、单 key、后台进程、无自定义 seccomp 全部列为已知边界，并给出 gVisor/每租户容器的升级路径。这种文档质量在早期项目里少见。
- **文件隔离层完整。** 身份归一化、稳定 UID、私有工作区、目录模式、符号链接双重 containment、FIFO/hardlink/路径编码防护、批量上传/下载、按路径下载、tar 归档，形成了一套可直接用的 agent 文件 API。
- **全量限额与快速失败。** 上传、命令、stdout、输出、批量、配额、超时、并发、保留都有明确默认与错误码；并发满立即 409，不排队。对“more users beats session duration”的短任务场景，这比长队列更可控。
- **验证可复跑。** 140 项对抗检查与性能脚本在仓库里，不是只给结论；路径安全、请求走私、UID 回收这些用例可以直接拿来当回归模板。
- **容器基线正确。** 只读根、cap drop、no-new-privileges、tini、pids/mem/cpu 限制、启动失败关闭，都是可复制的工程实践。

**代价与风险：**

- **共享内核。** 这是最大的安全代价；容器逃逸、内核 CVE、跨身份 `/proc` 可见、共享 `/tmp` 都不在 UID 隔离能解决的范围内。hostile tenant 必须 gVisor/microVM/每租户容器。
- **没有策略与凭据层。** 单 API key、调用方断言身份、无 per-request secret 注入、无出口策略、无决策记录。它假设网关/平台已经解决了认证、授权、审计与凭据；直接暴露会放大风险。
- **软配额与无公平性。** 一条命令可以写超配额直到卷满；没有 per-identity cgroups，一个身份可以拖慢同容器其他身份。
- **状态化 runner 与多副本冲突。** 工作区与 SQLite 都在本地卷；多副本要 sticky routing，不能共享读写卷。这与“无状态执行引擎”的部署习惯相反。
- **实现级尾延迟。** `dirSize` 每次 exec 遍历工作区、`lastModified` 每次 sweep 遍历、`releaseIdentity` 在全局锁下扫 `/proc` 最多 2 秒；大工作区/多身份下需要实测。
- **项目年轻。** v0.2.5、1 star、6 open issues、未独立审计；0.2.4 才修掉 UID 池过小（旧默认 20000..20100）、身份表可被 sandbox 读取、超配额无法删除等问题。用它承载敏感负载前，要按自己的威胁模型做验收。

**适合：**

- 单机/单命名空间、半可信内部用户、Python/Node/shell/文档处理类短任务；
- 想要一个“执行 + 文件”后端，不想引入 K8s 控制面；
- 能接受共享内核，或用 gVisor/每租户容器把信任域分开；
- 调用方自己有认证、配额、审计、S3 持久化与出口代理。

**不适合：**

- 互联网租户、互不敌对假设不成立的多租户、内核漏洞在威胁模型内；
- 需要 per-user 网络策略、per-user 硬配额、per-command secret 注入；
- 需要 pause/resume/snapshot、GPU、长会话进程现场；
- 需要多副本无 sticky 的水平扩展。

---

## 4. 横向对照

把 OpenSandbox 放进同一张表，是为了看清“边界在哪、谁负责哪一层”，而不是把三者当同类产品打分。

| 维度 | Strands Box | Runbox | OpenSandbox（参照） |
|---|---|---|---|
| 定位 | 单机 agent containment 运行时 | 单机执行/文件后端 | 控制面 + 池化沙箱 |
| 隔离边界 | OS 强制：Seatbelt / namespaces + seccomp | 容器 + per-identity UID/工作区 | 每 sandbox 容器/Pod；可选更强 runtime |
| 身份/租户 | 单 principal（`Box::Agent::self`） | token 或 namespace+principal；稳定 UID | sandbox ID + 业务层租户映射 |
| 执行环境 | Strands Shell、Monty、leaf 沙箱 | `/bin/sh -c`，Python/Node/LibreOffice 镜像 | execd 在 sandbox 内执行 |
| 文件/工件 | 策略中介的 fs action；无 S3 编排 | `files/`、`out/`、path/archive；调用方持久化 | execd 文件 API + S3 中间件/卷 |
| 策略 | Dogwood，默认拒绝，决策记录 | 无 | 无内建 agent 策略引擎；网络策略/网关 |
| 凭据 | phantom + 网关注入 + 脱敏 + SigV4 | 单 API key；无 broker | 凭证网关/OSEP-0022/0023 方向 |
| 资源限制 | 明确不做 | 全量软限额；容器级 cgroups | Pod/容器 resources、配额、池容量 |
| 生命周期 | 进程结束即 box | 工作区持久 + idle sweep；无进程快照 | create/delete；部分模式 pause/resume/snapshot；内部任务路径不用 pause |
| 并发/调度 | 单机单 run | 单机 semaphore 2；无调度 | 多节点池化调度、BatchSandbox |
| 出口 | egress gateway + TLS MITM | 不过滤；NetworkPolicy/代理外置 | 池化路径用 NetworkPolicy；其他路径有 egress sidecar |
| 部署 | 本机/嵌入式 | 单容器 + 卷 | server/controller/execd/Helm |
| 可观测/审计 | 决策记录（非完整审计） | metrics/logs/request_id；无决策记录 | server/controller metrics/logs；业务层审计 |
| 成熟度 | preview，设计完整 | v0.2.5，早期 | 活跃仓库，池化路径 |

一句话概括三者的职责：

- **Box** 回答“agent 在单机上能做什么”，把 containment 与授权做成运行时契约；
- **Runbox** 回答“单机上很多身份怎么共享一个执行环境”，把文件隔离与限额做成 HTTP 后端；
- **OpenSandbox** 回答“很多沙箱怎么在多节点上分配、隔离、回收”，把生命周期与调度做成控制面。

---

## 5. 对 OpenSandbox 的取舍

### 5.1 建议吸收（P0）

1. **路径安全契约。** 把 Runbox 的 `NormalizeRel` + 双重 containment + `ensureSubdir` + `Lstat` + 跳符号链接，落到 execd 的文件 API 与 S3 中间件。重点是“解析符号链接后再检查一次”，以及把 FIFO、hardlink、路径编码、request smuggling 做成回归用例。OpenSandbox 的 sandbox 内命令同样能创建工作区符号链接，root 侧服务读文件时的风险同构。
2. **全量限额 + capabilities。** 为 upload、command、stdout、output files/bytes、batch、timeout、concurrency、quota、retention 定义明确默认与错误码，并由一个 `/capabilities` 端点暴露；SDK 默认值对齐服务端。execd 现在有部分限制，缺的是“统一契约 + 客户端可发现”。
3. **fail-closed 启动与就绪分离。** `/health` 只做 liveness，`/ready` 检查数据目录可写；启动时缺 capability/目录不可写直接失败，不做降级运行。这个模式适合 execd、server 与 ingress 组件。
4. **快速失败而不是无限排队。** 并发满返回 409，由客户端退避；per-sandbox 串行化避免 chown/上传/删除竞态。对短任务为主的内部服务，排队会掩盖过载、拉长尾延迟、占用 fd；显式的 busy 更适合容量规划。
5. **结果语义。** “HTTP 200 = 命令跑了，不等于成功”；`exit_code` 单独看；stdout 后接 stderr；输出只收 `out/` 下本次调用触碰的普通文件；空结果 `[]`；超时/取消/忙/配额用不同错误码。把这套语义写进 OpenAPI 与 SDK，减少跨语言歧义。
6. **janitor 与资源释放。** 空闲工作区用 `TryLock` 跳过在飞任务，删除后释放 UID/配额；删除工作区时清理残留进程。OpenSandbox 的 sandbox 回收也可以借鉴 `TryLock` + 明确状态机，避免删除在飞任务。
7. **对抗验证套件。** 140 项检查的组织方式（路径/身份/容器/认证/隔离/限额/深度攻击/混淆）可以直接改成 OpenSandbox 的验收模板；尤其是符号链接竞态、FIFO、请求走私、UID 回收这几类容易漏的用例。
8. **可观测性纪律。** `X-Request-Id` 贯穿响应与日志；metrics label 只到状态类/错误原因，不把身份/路径做 label；`/ready`、`/metrics` 的鉴权边界写清楚。这些是低成本、高回报的运维契约。

### 5.2 建议吸收（P1）

- **容器加固基线**：只读根、cap drop + 最小 add、`no-new-privileges`、tini、可执行 tmpfs、pids/mem/cpu 限制、启动失败关闭。与仓库现有的 DHI/seccomp 工作可以合并成一份“sandbox 容器基线”。
- **多副本边界写清楚**：Runbox 明确“工作区本地、sticky routing 是运维责任、共享读写卷不支持”。OpenSandbox 的 server 是无状态的，但 sandbox/卷是有状态的；把“哪些状态不能跨副本共享”写成部署契约，避免误配。
- **镜像变体与离线镜像**：full/minimal/toolbox 的分层思路，以及把 pip/npm 镜像烘进配置、运行时再用环境变量覆盖，适合内网离线部署。OpenSandbox 的镜像也可以按“基础/工具/Office”分层，减少拉取与解包成本。
- **能力发现与 SDK 默认值**：`/capabilities` + 各语言 SDK 默认值对齐，减少“客户端以为能传 100 MB、服务端 20 MB 就 413”的跨语言摩擦。
- **日常重建**：Runbox 建议每天 `--force-recreate` 丢弃 `/workspace` 之外的运行时状态。对长寿命 sandbox，等效做法是定期回收/重建，避免运行时漂移。

### 5.3 不建议照搬

- **共享内核 + per-identity UID 当作 hostile tenant 边界。** OpenSandbox 的 container-per-sandbox 隔离更强；为了密度退回单容器多身份，会把内核 CVE、跨身份 `/proc`、共享 `/tmp` 重新引入。
- **单部署 API key + 调用方断言身份。** 这要求网关绝对可信；OpenSandbox 的 server 应自己拥有身份/租户映射，不能把 `X-Runbox-*` 这类头直接暴露给不可信客户端。
- **软配额。** 执行前检查挡不住一条命令写满卷；OpenSandbox 应该用 Pod ephemeral-storage、PVC 配额或卷级 project quota 做硬限制。
- **无出口过滤。** Runbox 把出口完全外置；OpenSandbox 已有 NetworkPolicy/egress 方案，不应为了简化退回“容器能到哪就能到哪”。
- **无 per-identity cgroups。** 一个身份吃满容器会拖慢同容器其他身份；池化路径的每 sandbox 资源限制不能省。
- **共享 `/tmp` 与 PID namespace。** 这是单容器多身份的结构性代价；如果业务需要强隔离，直接用每 sandbox 容器。
- **把 Runbox 作为每个 OpenSandbox sandbox 的 sidecar。** 这会在已有容器边界内再加一个 root + setuid 的 runner，扩大攻击面，且与 execd 职责重复；Runbox 应作为独立部署单元，而不是 sandbox 内组件。
- **假设 Runbox 解决凭据。** 它没有 per-request env、没有 broker、没有出口策略；需要凭据的任务仍要外置凭据网关，或继续用 Box 式的 phantom/边界注入思路。

### 5.4 与内部 K8s 约束的匹配

| 内部约束 | Runbox 的表现 | 结论/动作 |
|---|---|---|
| 节点资源有限，服务更多用户优先 | 单容器多身份，密度潜力高；官方起点 2 vCPU/2 GiB、并发 2 | 可做轻量旁路；用真实 Python/Node/LibreOffice 任务实测，不能直接套 667 exec/s |
| 租户控制在业务层 | 单 key + 调用方断言身份；无 per-user 用量记账/审计 | 网关做认证、剥离并注入身份头、配额记账、审计；runner 不直接暴露 |
| 审批制、静态、少量 namespace | 一 namespace 一 runner/卷最容易映射 | 用 StatefulSet + PVC + 每 namespace Service；不要动态创建 runner |
| Pooled 模式为主路径、短 TTL | 工作区跨调用持久，不是 use-and-burn；可缩短 retention | 作为轻量旁路/试点，不替代 pooled；短任务设短 retention，及时释放 UID |
| 任务负载不需要 pause/resume/snapshot | Runbox 也没有进程快照 | 语义一致；长会话/进程现场仍需别的方案 |
| 工件走 S3 中间件 | Runbox 把持久化交给调用方；`out/` + path/archive 可下载 | 网关执行 upload → exec → download/archive → S3 写回；没有 silent restore |
| 出口用 NetworkPolicy，避免 sidecar | Runbox 不过滤；NetworkPolicy 只能到 runner 粒度 | 一 runner 一策略域；per-user 出口做不到，除非每用户独立 runner |
| 敏感数据要求强隔离 + 审计 | 共享内核；无决策记录；日志只有请求元数据 | 不可信/敏感负载继续用 pooled 容器隔离；Runbox 只承载半可信内部任务 |
| server 无状态、可多副本 | runner 有状态（工作区 + SQLite） | sticky routing by identity；不能共享读写卷；与无状态 server 模式冲突 |
| K8s Pod Security | 需要 root 用户 + 6 个 capability | baseline 可容纳这组 cap 与 root；restricted 要求 non-root，不可行；逐项核对 PSA/PSS |
| 离线/内网镜像 | 镜像内置清华 PyPI/npmmirror；可覆盖 | 改成内部镜像源；确认镜像内配置与运行时环境变量一致 |
| 大量用户/身份 | 默认 UID 池 42,000/runner；耗尽 409 | 分片 runner、扩 UID 范围、缩短 retention；监控 uid_exhausted |

建议的接入形态：

```text
业务网关（认证、身份注入、per-user 配额、审计、S3 同步）
        │  HTTP + Bearer
        ▼
Runbox runner（每个批准 namespace 一个；StatefulSet + PVC；可选 gVisor）
        │
        └── /workspace 卷（workspaces + SQLite）
```

落地要点：

- 网关在认证后写入 `X-Runbox-Namespace`（部门）与 `X-Runbox-Principal`（用户），并剥离客户端自带的同名头；身份字符集不满足 `[A-Za-z0-9._-]` 时在网关做稳定映射。
- 输入文件先由网关写 S3，再上传到 Runbox；执行后按 `out/` 路径或 `/v1/archive` 下载并写回 S3。工作区只当缓存，retention 可以短于 7 天。
- NetworkPolicy 限制 runner 出站到内部镜像源/批准端点；一个 runner 对应一个出口策略域。需要 per-user 出口时，拆分 runner 或引入能识别身份的代理。
- 凭据不放进工作区、不放进 argv；需要外部 API 时走凭据网关/出口代理。Runbox 没有 per-request env，别指望在 `exec` 里注入。
- 需要强隔离时给 runner 加 gVisor（`--runtime=runsc`），但要接受 syscall 拦截对 Python/NumPy/LibreOffice 的成本；gVisor 的隔离域是整个 runner，不是每个身份。
- 容量从 2 vCPU/2 GiB、并发 2、pids 256、quota 1 GiB 起步；用真实任务测 p50/p95、内存、磁盘增长，再决定是否加 runner 或提并发。
- 观测：网关记 per-user 请求/字节/错误；runner 侧抓 `/metrics`（busy、timeout、quota、5xx、磁盘），日志带 `request_id`。

一句话：**Runbox 适合做“半可信、轻任务、单 namespace”的轻量执行后端或参考实现；OpenSandbox 的 K8s 池化 container-per-sandbox 仍是不可信代码与强隔离的主路径。** Box 的价值在另一条轴：把策略、凭据、决策记录做成可移植契约，补 OpenSandbox 目前最缺的 agent 运行时治理层。

---

## 6. 未核实项与后续验证

| 项 | 现状 | 建议验证 |
|---|---|---|
| Runbox 性能 | 厂商自测，Docker Desktop 16 vCPU；本机未复跑 | 在目标 K8s/节点上跑 `validation/rbtest.py perf`，用真实 Python/Node/LibreOffice 任务 |
| 并行吞吐口径 | `bench_concurrency` 不检查返回状态，409 也会计入 `workers/elapsed`；文档未说明测试时的 `RUNBOX_MAX_CONCURRENCY` | 固定并发配置，只统计 200 且 `exit_code` 有效的结果；分别报成功吞吐与 busy 率 |
| 大工作区尾延迟 | `dirSize` 每次 exec 遍历、`lastModified` 每次 sweep 遍历、`chownTree` 可能整树 chown | 构造 1k/10k/100k 文件，测 exec p50/p95、sweep 持锁时间、chown 停顿 |
| UID 回收 | `releaseIdentity` 在全局锁下扫 `/proc` 最多 2 秒；杀不掉时保留映射但 DELETE 仍返回成功；工作区已删除时 sweep 不会再扫到，UID 可能长期占用 | 构造 D 状态/不可杀进程，测 UID 池占用、后续 `uid_exhausted`、全局锁阻塞 |
| 共享内核 | 文档承认容器逃逸/内核 CVE 不在边界内 | 在 gVisor 与原 runtime 下跑同一套逃逸用例；记录性能代价 |
| 跨身份可见性 | `/proc/<pid>/cmdline` 可见、`/tmp` 共享、后台进程残留 | 用多身份并发跑 `ps`/`/proc` 扫描、`/tmp` 文件名枚举、`setsid` 残留；评估 `hidepid=2` 与每日重建 |
| 资源公平性 | 无 per-identity cgroups；容器级 mem/cpu/pids | 一个身份跑 CPU/内存压力，测其他身份 p95 与 OOM 影响 |
| 配额 | 软检查；`dirSize` 错误时跳过检查；卷满行为 | 测单命令超写、卷满、`DELETE /v1/path` 逃生、硬配额（XFS/K8s ephemeral-storage） |
| 出口 | 无内建过滤；NetworkPolicy/代理外置 | 在 K8s 上加 NetworkPolicy，测 DNS/镜像源/批准端点；验证 per-runner 策略域 |
| 多副本 | 工作区本地；sticky routing 是运维责任；共享读写卷不支持 | 用 StatefulSet + PVC + 网关 identity affinity 做两副本故障切换；测 SQLite 单写者 |
| K8s 安全策略 | 需要 rootful + 6 caps；PSS restricted 可能不满足 | 在目标集群的 PSA/PSS 下部署，逐项核对 cap/root/read-only/tmpfs |
| 镜像与供应链 | 镜像带 SBOM/provenance；签名仍在 roadmap | 核对 release tag 与 main 源码、镜像 digest、SBOM；跑 Trivy/govulncheck |
| 独立安全审计 | 无；项目 v0.2.5、1 star、6 open issues | 按威胁模型做第三方审计/渗透；重点路径遍历、符号链接竞态、UID 回收、root 侧竞态 |
| 文档/实现漂移 | 例如 README 的 tmpfs 512 MiB 与 compose 的 1 GiB；UID 库内兜底 20000..20100 与配置默认 20000..62000 | 以目标 release 的源码与 compose 为准，逐项核对文档 |
| Strands Box 性能 | 文档只给目标值，明确未 benchmark | 在 macOS 15+/Linux ARM64 上跑 `box run`，测启动、策略决策、内存 |
| Strands Box Linux 能力缺口 | 文档列出 write-only/list/absent deny/IPv6 等限制 | 用目标内核与容器权限逐项跑验收用例 |
| Strands Box native FS policy | 实验特性，需 feature build + 内核机制 | 确认生产内核支持 seccomp notify + BPF LSM |
| Strands Box 云端 profile | AgentCore/Lambda 文档描述的是配置要求，未给端到端结果 | 在 AgentCore Runtime/Lambda MicroVM 内跑 startup/cancel/timeout 用例 |
| OpenSandbox 集成 | 本文只做设计对照，未改代码、未跑联调 | 若试点，先做网关身份注入 + S3 同步 + NetworkPolicy 的最小闭环，再压测 |

---

## 7. 参考

**Runbox**

- 仓库：<https://github.com/xy200303/runbox>（v0.2.5，main `828c5b7`，2026-11-26）
- README：<https://github.com/xy200303/runbox/blob/main/README.md>
- 架构：<https://github.com/xy200303/runbox/blob/main/docs/architecture.md>
- 安全模型：<https://github.com/xy200303/runbox/blob/main/docs/security.md>
- API：<https://github.com/xy200303/runbox/blob/main/docs/api.md>
- 对比：<https://github.com/xy200303/runbox/blob/main/docs/comparison.md>
- 验证：<https://github.com/xy200303/runbox/blob/main/docs/validation.md>
- 生产清单：<https://github.com/xy200303/runbox/blob/main/docs/production.md>
- 部署：<https://github.com/xy200303/runbox/blob/main/docs/deployment.md>
- 变更记录：<https://github.com/xy200303/runbox/blob/main/CHANGELOG.md>
- 核心源码：`internal/runner/runner.go`、`internal/runner/exec.go`、`internal/runner/exec_linux.go`、`internal/runner/paths.go`、`internal/runner/capabilities.go`、`internal/store/store.go`、`internal/server/server.go`、`internal/server/handlers.go`、`internal/config/config.go`、`cmd/runboxd/main.go`、`sdk/go/sandbox.go`
- 验证脚本：`validation/rbtest.py`、`validation/deep.py`、`validation/obfuscation.py`
- 容器基线：`docker-compose.yml`
- 产品站：<https://runbox.xyun.dev>

**Strands Box**

- AWS Open Source Blog：<https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/>（2026-10，developer preview）
- 仓库：<https://github.com/strands-agents/box>（main `15248506`，2026-11-26）
- 架构：`docs/design/architecture.md`
- Containment：`docs/design/containment.md`
- Linux enforcement：`docs/design/linux-enforcement.md`
- macOS enforcement：`docs/design/macos-enforcement.md`
- 策略：`docs/design/policy.md`、`crates/policy/README.md`
- 凭据：`docs/design/credentials.md`、`crates/credentials/README.md`
- 出口：`crates/egress-gateway/README.md`
- MCP：`docs/design/mcp.md`
- 云端部署：`docs/user/cloud-deployments.md`
- Tenets/limitations：`docs/design/tenets.md`、`docs/design/limitations.md`

**OpenSandbox 内部对照**

- [池化会话 S3 同步中间件](opensandbox-pooled-session-s3-sync-middleware.md)
- [出口流量引导到节点代理](opensandbox-egress-steering-to-node-proxy.md)
- [K8s NetworkPolicy 与 egress sidecar 的取舍](opensandbox-k8s-networkpolicy-vs-egress-sidecar.md)
- [凭证网关行业设计](opensandbox-credential-gateway-industry-designs.md)
- [沙箱运行时选型核心结论](opensandbox-sandbox-runtime-selection-core-findings.md)
- [加固容器与 microVM 的内存密度](opensandbox-hardened-container-vs-microvm-memory-density.md)
- [非池化节点本地卷 pause/resume](opensandbox-nonpool-node-local-volume-pause-resume.md)
