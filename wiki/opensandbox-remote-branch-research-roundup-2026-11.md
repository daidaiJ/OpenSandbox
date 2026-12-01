# 远程分支近期调研整理（2026-11）

> 整理日期：2026-12-01
> 范围：`origin` 上 2026-11-14 ～ 2026-11-29 期间新增、尚未进入 `dev` 的调研分支，以及同期已进入 `dev` 的相邻调研。
> 方法：逐个分支对比 `dev...<branch>`，读取新增文档的结论、关键数据与 OpenSandbox 落点；本文是二次整理，完整证据以各分支原文为准。
> 说明：分支文档的日期、commit 与结论均按抓取时的快照记录；未对文中项目做独立复测。

---

## 1. 总览

| 主题 | 来源分支 / 提交 | 原文 | 日期 | 状态 |
|---|---|---|---|---|
| 沙箱设计路线与五个项目核心组件 | `origin/docs/sandbox-design-routes-and-core-components` @ `f008e2cbc` | `research/sandbox-design-routes-and-core-components.md`（566 行） | 2026-11-29 | 未合并 |
| MCP 身份凭证管理与 Code Mode | `origin/docs/mcp-identity-credential-code-mode-survey` @ `0e0c58133` | `research/mcp-identity-credential-and-code-mode.md`（421 行） | 2026-11-28 | 未合并 |
| AnkaCloud 高密度与文件产物持久化 | `origin/docs/ankacloud-density-persistence-survey` @ `512ee176b` | `research/ankacloud-sandbox-density-and-persistence.md`（223 行） | 2026-11-28 | 未合并 |
| gVisor 快照保真度实测 | `origin/docs/gvisor-snapshot-fidelity-benchmark` @ `b609fbb59` | `wiki/opensandbox-gvisor-snapshot-fidelity-wsl-benchmark.md`（201 行） | 2026-11-23 | 未合并 |
| just-bash 的 S3 VFS、持久化与 s3fs 对比 | `origin/dev` @ `f062df674` | `research/just-bash-s3-vfs-persistence-vs-s3fs.md`（439 行） | 2026-11-17 | 已进入 dev |
| Agent Substrate / CubeSandbox 的 K8s 密度与超卖 | `dev` @ `53565419d` | `research/agentsubstrate-cubesandbox-k8s-density.md` | 2026-11-15 | 已在 dev |
| Cloudflare / Rivet 沙箱与 S3 调研 | `dev` @ `47dbac131` | `research/cloudflare-rivet-sandbox-and-s3-survey.md` | 2026-11-14 | 已在 dev |
| 沙箱供应商路线、持久化级别与密度上限 | `dev` @ `a5e95eafc` | `research/sandbox-provider-routes-persistence-density.md` | 2026-11-15 | 已在 dev |

四个未合并分支是**堆叠关系**：`docs/ankacloud-density-persistence-survey` 包含 just-bash 与 AnkaCloud；`docs/mcp-identity-credential-code-mode-survey` 再叠加 MCP；`docs/sandbox-design-routes-and-core-components` 是当前栈顶，包含全部四篇研究文档。

---

## 2. 沙箱设计路线与五个项目（2026-11-29）

### 2.1 五个项目的定位

| 项目 | 定位 | 最值得借鉴的设计 |
|---|---|---|
| **sandstorm** | gVisor/Firecracker 多节点沙箱集群 | 四级生命周期（hot/frozen/snapshot/detached）、期望态/观测态分离、流量触发唤醒、快照 tag 与 fork、节点自保护 |
| **drumsd** | 单机高密度桌面环境，CRIU 快照/分支，面向 RL | checkpoint template server、fork/reset、有效性 gates、租约、journal 与崩溃恢复 |
| **ankacloud** | 单用户 coding agent 控制面 | provider 能力目录、thread/session、SSE 事件流、记忆与凭据隔离 |
| **agent-desktop-fleet** | 单机多桌面 microVM fleet | 运行中模板分支、MCP computer-use 工具、实时控制台与人机接管 |
| **ferrule-os** | 能力导向的 x86-64 微内核 | CNode 能力衰减、原子防火墙快照、零拷贝有向数据面、形式化验证 |

### 2.2 对 OpenSandbox 的落点

原文把建议分成三档：

- **P0：先做加法，不改公开契约**
  - 运行时能力发现：只读 capability 矩阵，或在 sandbox 信息中返回 `capabilities`。
  - 生命周期事件与审计流：append-only 事件、SSE `Last-Event-ID`、慢订阅者不阻塞生产端。
  - `fork` / `reset` / `snapshot children`：父子关系、配额、删除保护（被引用返回 409）、reset 保持 sandbox ID。
  - 准入控制与背压：基于 `MemAvailable`、PSI、state 盘余量，拒绝时返回 429/503 + `Retry-After`。
  - Developer Console MVP：列表/详情、状态与 tier、创建/续期/删除、endpoint、事件流。
- **P1：中期能力，建议走 OSEP**
  - 分层生命周期（`Frozen` / `Snapshot` / `Detached`）与 ingress 唤醒；OSEP-0024 是现成起点。
  - 高密度 checkpoint runtime：drumsd 的 template server + CoW overlay + 增量 capture 作为独立 backend。
  - 可选评估模式：`episode`、`validity`、`gates`、`audit` 字段只在评估 profile 启用。
  - 可选 Agent Session 层：thread/session、备份恢复、persona/skills、记忆 API、事件流；核心 sandbox API 保持无状态。
- **P2：长期/研究型**
  - 本地桌面 runtime（`opensandbox-local`）、跨节点内存快照可移植性、形式化策略核心、E2B/CUA 兼容前门。

原文的最终建议是：**先做能力发现、事件审计、fork/reset、准入和 Console，再把生命周期升级为分层模型，最后把 CRIU/桌面/形式化策略放进独立 runtime 或服务**，避免把特定假设写进核心。

---

## 3. MCP 身份凭证与 Code Mode（2026-11-28）

### 3.1 三条身份链路

| 链路 | 规范机制 | 网关可以承担的角色 |
|---|---|---|
| MCP Client → MCP Server | OAuth 2.1 资源服务器、PRM（RFC 9728）、AS 发现、CIMD、RFC 8707 `resource`、RFC 9207 `iss` 校验 | 资源服务器、PRM/AS metadata 代理、JWT 验签、按工具授权、限流与审计 |
| MCP Server → 第三方 SaaS | URL-mode Elicitation；MCP Server 作为第三方 OAuth Client；令牌绑定用户身份 | Connector / identity service / STS：保存每用户上游凭证，按 target 注入 |
| 企业 IdP → 资源 AS | EMA / ID-JAG；管理员预授权；用户一次 SSO 后零接触接入 | `crossAppAccess`、ID-JAG 交换、组/角色映射、集中审计 |

### 3.2 两个网关的差异

- **Solo agentgateway**：Connector 是“每用户、每 target 的上游 OAuth 凭证代理”；identity service 保存凭证并在转发时注入，Agent 与 MCP Server 都看不到真实凭证。配合 Token Exchange、OBO、ID-JAG、STS Elicitation，覆盖“用户 + Agent + 上游 SaaS”三层身份。
- **Higress（阿里云 AI 网关）**：以 Consumer 为中心，支持 API Key、JWT、HMAC，MCP 服务/工具级授权，后端 Basic/Bearer/API Key，凭证透传与 KMS 托管；强在统一入口、租户/工具级治理和配额。公开文档中，每用户上游 OAuth Connector 与 Token Exchange 的深度弱于 Solo。
- **Code Mode**：Agent 写一小段脚本调用工具，减少大工具目录下的往返与上下文开销；Search Mode 按需找工具，Composition 把多个工具合成一个业务动作。Solo 把 Code Mode 作为明确能力；Higress 的对应能力是虚拟 MCP、工具组装、语义检索与 Rerank。

### 3.3 对 OpenSandbox 的落点

按依赖关系分四阶段：

- **P0 身份前置层**：在 ingress 或独立组件增加 MCP Resource Server（PRM、AS metadata 代理、JWT 验签、`iss`/audience/scope 校验）；增加 MCP tool 级 allow/deny、限流、参数约束；Credential Vault 审计只记录 credential/grant ID，不记录 secret。
- **P1 Connector 与 Token Exchange**：每用户、每 target 的 OAuth grant；RFC 8693/7523 token exchange；URL-mode Elicitation；pause/resume 后自动 rebind，grant 元数据持久化。
- **P2 Code Mode 执行平面**：沙箱内提供 Python/JS Code Mode runtime，默认无外网、只能访问 Tool Broker；Tool Broker 做 per-tool 策略、参数校验、结果脱敏；上游凭证由 egress 注入。
- **P3 企业级身份**：EMA/ID-JAG、OBO、delegation、cross-app access；多租户 identity service、KMS、密钥轮换与撤销；与 Okta/Entra/Keycloak 集成测试。

风险清单：token passthrough、confused deputy、prompt injection、凭证缓存与撤销、多租户硬隔离、供应商锁定、Code Mode 的 span 成本。

---

## 4. AnkaCloud 高密度与文件产物持久化（2026-11-28）

### 4.1 密度模型

AnkaCloud 的“高密度”落在**控制面生命周期**，单机能放多少沙箱由 E2B/Tenki/Runta 等 provider 决定。

| 密度层次 | 实现方 | 机制 |
|---|---|---|
| 线程/控制面密度 | AnkaCloud | 单进程、SQLite、异步事件循环、按 thread 串行 turn、事件合并 |
| 计费沙箱密度 | AnkaCloud | 空闲 pause/kill、paused 超时 kill、turn 续租、孤儿清理 |
| 单机沙箱密度 | provider | microVM/VM 的隔离、快照、资源超卖与宿主调度 |

关键机制：

- 一条 thread 对应一个云沙箱，沙箱内运行 `anka serve`；控制面负责线程注册、生命周期、消息中继、事件分发与记忆持久化。
- 状态机：`none -> creating -> running -> paused -> killed`；线程的 `agent_state` 独立为 `idle | running | cancelling | error`。
- `Reconciler` 每 60 秒扫描：turn 运行中调用 `extend_timeout` 续租；空闲按策略 pause 或 kill；paused 超过 24 小时 kill；provider 自身 TTL 作为控制面失联的兜底。
- provider 显式声明 `pause`、`files`、`sizing`、`network_rules` 等能力；没有 `pause` 的 runtime 走 kill + restore。

### 4.2 持久化边界

分为四层：会话快照、记忆/人格/技能、事件日志、Git 代码产物。

- 普通工作区文件不在自动持久化范围内；随 `pause` 暂时保留，随 `kill` 丢失。
- 没有通用 artifact store：文件读取 API 只在沙箱 `running` 时读取文本，没有上传、列表、二进制或长期保留。
- 需要保留的代码产物必须 commit/push 到 Git；`session_backup` 是 threads 主表的大字段，归档 resume 与回收器启动后不重启等实现边界在原文中有记录。

### 4.3 对 OpenSandbox 的落点

1. **能力矩阵 + 回收器**：显式声明 `pause`、`files`、`sizing`、`network_rules` 等能力，回收器按能力选择 pause 或 kill，而不是假设所有 runtime 一样。
2. **会话快照与沙箱解耦**：沙箱可随时销毁，下一轮从控制面恢复 agent 会话；恢复时做 revision 比较，避免旧备份覆盖新状态。
3. **控制面持有记忆，沙箱只做读写客户端**：thread 级 token、per-thread notes、全局 facts、归档失效，形成清晰的权限边界。
4. **代码产物外部化**：Git 远端/PR 作为 durable artifact store，沙箱只负责计算。
5. **补通用文件产物层**：turn 结束时生成 workspace manifest，把新增/修改文件按内容寻址写入对象存储，并在 thread 记录中保存 manifest 引用；把 `session_backup` 从主表拆到独立 blob 表。

---

## 5. gVisor 快照保真度实测（2026-11-23）

### 5.1 实验口径

- 环境：Windows 11 + WSL2 Ubuntu 22.04，无嵌套 KVM，使用 `runsc` **ptrace** 平台；runsc `release-20261109.0`。
- 工作负载：Alpine 3.22 + 静态 Go 程序；启动时触碰 256 MiB 内存，2 秒预热后 ready，之后每 100 ms 更新 `/tmp/state.json`。
- 三种保真度：`MEMORY`（内存 + rootfs 可写层 + 卷）、`ROOTFS`（rootfs 可写层 + 卷）、`VOLUMES`（只保存卷）。
- 每种 3 次快照 + 3 次恢复，取中位数；恢复时间包含 `runsc exec` 就绪探测和 WSL 调度开销。

### 5.2 核心数据

| 模式 | 快照制作 | 快照体积 | 恢复到 ready | 相对冷启动 |
|---|---:|---:|---:|---:|
| 冷启动 | — | — | **~2.85 s**（进程启动 76 ms） | 1× |
| MEMORY | **407 ms**（347–727 ms） | **257.6 MiB** | **173 ms**（159–176 ms） | 约 **16× 更快** |
| ROOTFS | **14 ms** | **~0.1 MiB**（可写层 delta） | **2.85 s** | 约 1× |
| VOLUMES | **12 ms** | **<0.1 MiB** | **2.86 s** | 约 1× |

- MEMORY 的收益来自跳过 2 秒应用预热；对短进程，冷启动 `runsc` 只要 76 ms，MEMORY 恢复约 173 ms，快照反而更慢。
- ROOTFS/VOLUMES 的制作和文件恢复都很快（`wait -fsrestore` 约 8 ms），瓶颈是应用重新启动与预热。
- 与历史 KVM 数据对比：Firecracker 冷启动 1.10 s、512 MiB 快照制作 2.22 s、restore API 返回 19 ms；Cloud Hypervisor 冷启动 0.95 s、快照制作 0.70 s、eager restore 367 ms；gVisor 冷启动 76 ms、256 MiB 快照制作 407 ms、恢复 173 ms。

### 5.3 关键约束

1. **rootless 不能 create/checkpoint**：`runsc --rootless create` 直接报错；本次在特权驱动容器内以 root 运行。
2. **WSL 没有可用的嵌套 KVM**：`systrap` 在嵌套容器里 OOM，`ptrace` 可用；数据只代表 ptrace 平台。
3. **`fscheckpoint` 只接受可 checkpoint 的文件系统**：普通 host bind mount 会报 `no checkpointable filesystems`；需要 gVisor 共享 tmpfs 注解。
4. **ROOTFS 快照是增量**：约 0.1 MiB 是写层 delta，不是完整 rootfs。
5. **`restore -background -detach` 返回不等于页加载完成**：要 `wait -restore` / `wait -fsrestore`。
6. **网络未验证**：全部测试 `--network=none`，网络命名空间、端口和连接恢复不在 MVP 范围内。

### 5.4 对 OpenSandbox 的落点

- 在 API/文档中显式定义快照保真度：内存、进程、rootfs、volume、网络连接、凭据分别保留什么。
- MEMORY 适合“已预热的长会话/长任务”；ROOTFS/VOLUMES 适合“只保留文件状态、进程可重建”的场景。
- 不要把“快照”默认当成加速；收益取决于被跳过的预热/初始化时间。对短进程，冷启动可能更快。
- 跨节点内存快照需要节点指纹/亲和、artifact 大小、恢复兼容性和 secret 不随快照复制等约束。

---

## 6. just-bash 的 S3 VFS 与 s3fs（2026-11-17）

### 6.1 核心结论

- just-bash 核心包只定义可插拔的 `IFileSystem`，内置 `InMemoryFs`、`ReadWriteFs`、`OverlayFs`、`MountableFs`；**没有内置 S3 文件系统**。
- S3 接入有三条路线：
  1. **`s3-bun-cached-fs`（Prisma accelerated-fs）**：本地 SQLite 元数据索引 + 内容寻址 blob/pack + 远端 WAL + `heads/main.json` 条件更新做原子发布；`writeFile` 返回即 durable，多读一写，整文件替换。
  2. **Archil 适配器**：S3 作为 Archil disk 的 backing store；原生协议做路径到 inode 解析、分块读、按 offset 写、临时文件 + rename；写前需要 delegation；disk 层强一致，S3 异步同步（空闲约 15 秒后开始，最长约 10 分钟）。
  3. **s3fs 挂载 + `ReadWriteFs`**：OS 层 FUSE，任意 Linux 工具可用；POSIX 子集，随机写/append 重写整个对象，无原子 rename，无跨客户端协调。
- 持久化边界：`InMemoryFs` 进程退出即丢失；`ReadWriteFs` 写 host 盘；`OverlayFs` 写内存且不回写；`InMemoryFs` 没有内置快照/序列化 API。
- 相对 s3fs：just-bash 的优势是无挂载、无 root、可定制元数据/事务/请求合并，适合 serverless agent；劣势是非 POSIX、整文件读写、大文件和大目录不友好。s3fs 的优势是 POSIX 子集和任意程序兼容；劣势是 FUSE 依赖、元数据慢、写放大、无原子 rename 和跨客户端协调。

### 6.2 对 OpenSandbox 的落点

1. **元数据和数据分开**：本地 SQLite/内存索引负责 `stat`/`readdir`/glob，对象存储只存不可变数据，避免每次目录操作都打 LIST/HEAD。
2. **单写多读 + head CAS**：一个 writer 持有租约，读者只看到完整发布的 head；比 s3fs 的多客户端本地缓存更容易推理。
3. **小文件打包**：短任务产生的小 artifact 合并成 pack，减少 PUT/LIST；需要 GC 和重建工具。
4. **内容寻址 + 增量**：大文件按 chunk 存，重复内容去重；配合本地热缓存，冷路径只拉缺失块。
5. **写密集工作区仍应本地盘 + 增量 checkpoint**：把 S3 当写穿文件系统会放大延迟和请求成本。

这些与 OpenSandbox 现有的“本地热层 + 异步增量 checkpoint + S3 冷存储”方向一致；just-bash 提供的是“纯库级、无 FUSE”的实现参考，适合 agent 工具层，通用沙箱文件系统仍应使用 POSIX/FUSE 或本地盘。

---

## 7. 已在 dev 的相邻调研

| 主题 | 文档 | 一句话结论 |
|---|---|---|
| Agent Substrate / CubeSandbox 的 K8s 密度与超卖 | [`../research/agentsubstrate-cubesandbox-k8s-density.md`](../research/agentsubstrate-cubesandbox-k8s-density.md) | 两者都绕开 K8s 调度器串行限制：Agent Substrate 用 PG 行锁严格预占，CubeSandbox 用 quota 超卖 + 并发闸门；每沙箱唯一 IP/CIDR 是密度硬约束；与 OpenSandbox Pool（一沙箱一 Pod）逐项对照 |
| Cloudflare / Rivet 沙箱与 S3 | [`../research/cloudflare-rivet-sandbox-and-s3-survey.md`](../research/cloudflare-rivet-sandbox-and-s3-survey.md) | Sandbox SDK 1.0、Computer、CI、ArtifactFS、Kitesurf；S3Mount / DirectoryBackup / 快照 / 懒加载；S3Mount 的 FUSE 权限、CSI/PVC、池化模板限制与 S3 同步/FUSE sidecar 备选 |
| 沙箱供应商路线、持久化级别与密度上限 | [`../research/sandbox-provider-routes-persistence-density.md`](../research/sandbox-provider-routes-persistence-density.md) | 705 家供应商、142 个归一化价格；六条隔离路线；P0–P5 持久化保证级别；运行/空闲/快照成本模型；128c/512G 节点密度上限与工业界五类绕开方案 |

---

## 8. 横向结论

| 主题 | 这批调研的共同结论 | 对 OpenSandbox 的动作 |
|---|---|---|
| **密度** | 密度分三层：控制面租约/回收、K8s 调度绕行/超卖、runtime 装箱。AnkaCloud 只做第一层；Agent Substrate/CubeSandbox 做第二层；gVisor/Firecracker 决定第三层 | 把 Pool 的容量模型与“租约/回收”对齐；能力矩阵先落地；超卖按业务可信度分层 |
| **持久化** | 会话、记忆、事件、文件产物是四层，不能用同一套机制；快照要声明保真度；S3 适合作 artifact 平面，不适合作写穿文件系统 | 补 workspace manifest；快照 API 增加 fidelity 字段；OSSFS/PVC 只承担数据卷 |
| **身份与凭据** | 凭证不进沙箱是底线；下一层是每用户 OAuth Connector、Token Exchange、工具级策略；Code Mode 需要沙箱化执行平面 | Credential Vault 增加 grant/credential ID 元数据；P1 做 Connector；P2 做 Code Mode sandbox |
| **接口形态** | 能力发现、事件流、fork/reset、准入背压是低成本高收益的加法能力 | 先做 P0，不改公开契约；分层生命周期与 checkpoint runtime 走 OSEP/独立 backend |
| **运行时选型** | 短进程冷启动可能快过快照恢复；内存快照适合预热过的长会话；文件快照适合可重建进程 | 按负载选择 fidelity；不要默认“快照一定更快” |

---

## 9. 建议阅读与吸收顺序

1. **先读**：`sandbox-design-routes-and-core-components`（全局路线）、`gvisor-snapshot-fidelity`（快照数据）、`ankacloud`（会话/回收）、`mcp-identity`（身份/Code Mode）、`just-bash`（S3 artifact 设计）。
2. **P0（本季度可做）**：能力发现、生命周期事件与审计流、fork/reset、准入与背压、Developer Console MVP。
3. **P1（中期）**：分层生命周期、高密度 checkpoint runtime、MCP Connector/Token Exchange、workspace manifest。
4. **P2（长期/研究）**：本地桌面 runtime、跨节点内存快照、形式化策略核心、E2B/CUA 兼容前门。

---

## 10. 外部补充：Hemant《Sandboxes from 0 to 1》

- 来源：X Article，2026-11-30，<https://x.com/heman10x/status/2127188624735457667>；中文笔记见 [`sandboxes-from-0-to-1-hemant-notes.md`](sandboxes-from-0-to-1-hemant-notes.md)。
- 定位：作者构建 BranchVM 的实践记录，和本批调研的 gVisor 快照、运行时选型、内存密度三篇直接互补。
- 关键数据：Firecracker 冷启动 6,234 ms、快照恢复 190 ms、单分支端到端 1,848 ms、三分支 + 工作区同步 12,266 ms；10×1 GiB 克隆 cgroup RAM 620 MiB，6 GiB 宿主上的 20 个克隆三次全部失败。
- 关键机制：golden snapshot + `MAP_PRIVATE` CoW RAM + XFS reflink 磁盘 + mmap demand paging；cgroup v2 限制 `memory.max`/`cpu.max`/`pids.max`；每分支独立 netns + veth/TAP + nftables 默认拒绝；guest 只拿 dummy token，宿主 LLM 网关注入真实 key 并做 SSRF 目的校验。
- 安全教训：OpenAI 2026-07 评测中，共享 Artifactory 包缓存被 agent 当留言板并触发 SSRF，约 1,200 个 agent 交换 70,000+ 消息/文件；硬件隔离挡不住“从 VM 内可达的可变共享服务”。任何共享包缓存/artifact proxy 都需要默认拒绝、不可变与审计。
- 边界：单台 ARM64 Linux VM（约 6 GiB RAM / 4 CPU）、124 个冷缓存样本；BranchVM 以 root 运行且未启用 Firecracker jailer，仅适合本地单用户。

---

## 11. 证据边界

- 四个未合并分支的文档基于 2026-11-14 ～ 11-29 的代码/文档快照；项目仍在快速演进，字段、阈值和 API 可能已变化。
- gVisor 数据来自 WSL2 + ptrace、单 app 容器、无网络、无跨节点恢复；绝对值不代表裸金属或生产 K8s。
- just-bash 调研未跑 S3 端到端基准，性能判断来自数据路径与实现文档。
- AnkaCloud 与 MCP 调研以源码/官方文档阅读为主，未做生产故障复现或端到端压测。
- 本文只做索引与结论提炼；需要引用具体行号、命令或数据时，回到对应分支原文。
