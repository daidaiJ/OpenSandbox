# 沙箱设计路线与核心组件参考：五个项目对 OpenSandbox 的启示

> 调研对象：[sandstorm](https://github.com/deeplethe/sandstorm)、[drumsd](https://github.com/Drums-Labs/drumsd)、[ankacloud](https://github.com/tao12345666333/ankacloud)、[agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)、[ferrule-os](https://github.com/edwardwc/ferrule-os)。
>
> 分析时间：2026-11-29。结论基于各仓库当时的 README、ADR、核心源码和 OpenSandbox 当前 `specs/`、`oseps/`、`server/` 实现；这是一份设计参考，不是对项目成熟度或生产可用性的背书。

## 结论

1. **五个项目指向同一个方向：沙箱正在从“一次性容器”变成可快照、可分支、可唤醒、可回收、可审计的状态对象。** 生命周期不再只有 running/stopped，而是按“保留什么、释放什么、恢复多快、花多少钱”分层。
2. **sandstorm 最值得学集群生命周期与调度。** 四级 tier、期望态/观测态分离、节点自保护、流量触发唤醒、snapshot tag/fork，几乎逐项对应 OpenSandbox 的 server、ingress、operator 和 Fast Sandbox。
3. **drumsd 最值得学快照/分支与“恢复后是否可信”。** template server + CRIU restore + CoW overlay 决定恢复速度，validity gates 决定这个环境能不能用于训练或评测。
4. **ankacloud 最值得学 Agent 会话层与运行时能力协商。** thread/session、provider capability catalogue、SSE 事件流、记忆与凭据隔离，补的是 OpenSandbox 当前较薄的使用面。
5. **agent-desktop-fleet 和 ferrule-os 分别补两个极端：** 前者是本地桌面沙箱、MCP computer-use 和人机接管的完整参考；后者是能力模型、原子策略快照和安全数据面的设计参考，不适合作为 runtime 替换。
6. **落地顺序应当是“先加法、再换挡、最后拆产品”。** 先做能力发现、事件审计、fork/reset、准入和 Console；再把生命周期升级为分层模型；高密度 checkpoint runtime、本地桌面 runtime、评估 gates 和形式化策略核心放到独立 backend 或独立服务，避免把 CRIU、单租户、桌面镜像等假设写进 OpenSandbox 核心。

| 项目 | 定位 | 最值得借鉴的设计 | 建议落点 |
|---|---|---|---|
| **sandstorm** | gVisor/Firecracker 多节点沙箱集群 | 四级生命周期、期望态/观测态分离、流量触发唤醒、快照 tag 与 fork、节点自保护 | server 生命周期、ingress、Kubernetes operator、Fast Sandbox |
| **drumsd** | 单机高密度桌面环境，CRIU 快照/分支，面向 RL | checkpoint template server、fork/reset、有效性 gates、租约、journal 与崩溃恢复 | 新的快照型 runtime backend、评估模式、状态服务 |
| **ankacloud** | 单用户 coding agent 控制面 | provider 能力目录、thread/session、SSE 事件、记忆与凭据隔离 | SDK/server 能力发现、可选 session 层、事件与审计 |
| **agent-desktop-fleet** | 单机多桌面 microVM fleet | 运行中模板分支、MCP computer-use 工具、实时控制台与接管 | 本地轻量 runtime、桌面 MCP、Developer Console |
| **ferrule-os** | 能力导向的 x86-64 微内核 | CNode 能力衰减、原子防火墙快照、零拷贝有向数据面、形式化验证 | 安全模型、egress 策略引擎、端点能力令牌 |

---

## 1. sandstorm：分层生命周期 + 期望态控制面

### 1.1 定位与核心组件

sandstorm 是一个用 Rust 写的多节点沙箱集群：master 保存期望态并做放置，node 运行 gVisor 或 Firecracker 沙箱，并为每个沙箱提供本地网关。

- `crates/sandstorm-core/src/master/`：期望态存储、放置、空闲降级、E2B 兼容层、指标与控制台历史。
- `crates/sandstorm-core/src/node/`：节点运行时、gVisor/Firecracker 后端、每沙箱网关、唤醒、热页回收。
- `state.rs`：SQLite WAL，只保存“想要什么”，不保存“观测到什么”。
- `tier.rs`：`hot / frozen / snapshot / detached` 四层及其成本模型。
- `proto.rs`：master 与 node 的协议，支持 node 主动拨出和 master 反向驱动两种模式。

### 1.2 四级生命周期

| 层级 | 状态 | 内存 | 本地磁盘 | 回到 hot |
|---|---|---|---|---|
| `hot` | 运行中 | 占用 | 有 | — |
| `frozen` | `cgroup.freeze=1` | 保留 | 有 | 约 0.1 秒 |
| `snapshot` | `runsc checkpoint` 到本地盘 | 释放 | 保留可写层 | 约 0.2 秒 |
| `detached` | 只剩 volume | 释放 | 释放 | 冷启动 |

降级每次只走一层，由空闲时间驱动；升级直接回到 `hot`，由请求触发。这个设计的价值在于：**同样叫“暂停”，不同层释放的资源不同，成本和恢复时间也不同**。OpenSandbox 当前 `Paused` 在 Docker 上是容器冻结（内存保留），在 Kubernetes 上是 rootfs 提交（进程状态丢失），在 Fast Sandbox 上是内存 + 磁盘检查点；三者语义和成本差异很大，因此 API 和文档必须显式表达“保留了什么”。

### 1.3 期望态 / 观测态分离，重启只收养不杀

master 的 SQLite 只保存期望态；node 每次上报实际持有的沙箱。master 做 diff 后下发 `Create / SetTier / SetEgress / Destroy` 等命令。控制面重启时，运行中的沙箱作为独立 systemd scope 存活，master 重新收养，而不是按缓存“清理孤儿”。

这个原则解决了“控制器重启杀死全部沙箱”的经典问题，也让 node 成为资源事实的来源。实现上不必照搬 SQLite：Kubernetes 可以用 CRD 的 spec/status 表达同样的分离，Docker 本地运行时可以用 journal + adoption 表。

### 1.4 流量触发唤醒，唤醒不经过 master

每个暴露端口由沙箱所在节点的 gateway 监听，校验每沙箱 128-bit token。冷沙箱直接拒绝连接，gateway 把 `connection refused` 当作冷信号，在本地唤醒后重试；请求只看到稍慢的响应，不需要知道 tier 的存在。节点把流量回报给 master，master 再更新空闲时钟和期望态。

唤醒路径有几个很实用的约束：

- 单次唤醒预算约 2 秒，超时返回 503 + `Retry-After`，恢复继续在后台进行。
- 并发唤醒用 singleflight 合并，restore permit 限制同时恢复数。
- 内存不足时“让位”：按需求衰减值选择最久没被请求的沙箱写到磁盘，最多一次驱逐 4 个；正在处理请求的沙箱受保护。
- 需求值按 `e` 每 30 秒衰减，避免“刚被访问过一次”和“高频访问”被同等对待。
- 节点把“拒绝服务”作为正常控制流，而不是错误堆积：快速失败，让上游重试或换节点。

### 1.5 节点自保护优先于中心调度

master 用最后一次上报的内存和 PSI 做放置，但最终准入由 node 自己决定：低于空闲内存下限或高于 PSI 上限就拒绝新工作。这样即使 master 的视图过期，也不会把节点打到 SSH 不可达。拒绝是快速失败，返回 503/`Retry-After`，而不是无限排队。

对 OpenSandbox 的启示是：Kubernetes 调度器、Pool 控制器、node agent 和 Docker runtime 都需要一个“节点自己是否还能工作”的最终判断。中心视图用于优化放置，节点视图用于保命。

### 1.6 快照 tag 与 fork

`POST /sandboxes/{id}/branch` 把运行中的沙箱 checkpoint 成命名 tag；创建时用 `snapshot_tag` 从 tag fork，一次最多 256 个。tag 记录来源节点、host fingerprint、端口和镜像大小；fork 优先放在同 fingerprint 的节点，镜像可以从来源节点拉取。删除 tag 时如果有子沙箱仍在使用，返回 409。

这给出了一个比“客户端循环创建”更完整的 fork 模型：**快照是命名对象，子沙箱有父子关系，删除有引用保护，放置考虑 fingerprint 亲和性。**

### 1.7 后端抽象与 Firecracker 快照一致性

gVisor 和 Firecracker 通过 `Backend` trait 统一到同一套 cgroup、netns、tier 语义。Firecracker 的快照把 `vmstate`、内存文件和 `rootfs.ext4` 作为一组原子产物；恢复时先 `snapshot/load`，重定向磁盘，再 resume。内存和磁盘必须来自同一时刻，否则文件系统会损坏。差量快照通过 dirty page tracking、reflink 和 diff chain 实现。

### 1.8 E2B 兼容前门

`master/e2b.rs` 把 E2B 的路径、字段、`X-API-Key`、错误体翻译到原生 handler。`hot/frozen` 映射为 E2B 的 `running`，`snapshot/detached` 映射为 `paused`；不支持的能力返回 501 并说明对应原生能力。适配层很薄，但能显著降低迁移成本。

### 1.9 对 OpenSandbox 的落点

- **把 `Paused` 拆成语义明确的层。** 建议在 API/文档中用 `preserve` 或 `snapshotKind` 显式表达，并增加 `Frozen`、`Detached` 两个可选状态；`Paused` 保留兼容含义。
- **在 ingress 层做唤醒。** OSEP-0024 已经为 Fast Sandbox 设计了自动暂停和唤醒；sandstorm 可以补充 frozen tier、2 秒唤醒预算、singleflight、停车队列、按需求驱逐和“唤醒时让位”。
- **把“期望态/观测态分离、重启收养”作为 Docker runtime 和 node agent 的硬原则。**
- **增加 fork/tag 的一等 API。** 现在 `POST /sandboxes/{id}/snapshots` + 多次 `POST /sandboxes {snapshotId}` 可以在客户端拼出 fork，但缺少原子配额、父子关系、租约和删除保护。
- **把 E2B 兼容层作为可选前门。** 原生 API 保持唯一真源，适配层只做翻译。

### 1.10 边界

sandstorm 是 alpha 项目，单 master + SQLite 没有 HA，API token 没有租户/scope，网关只支持 HTTP，节点是 host-level 信任边界。适合借鉴机制，不适合直接替换 OpenSandbox 的多租户/Kubernetes 控制面。

---

## 2. drumsd：快照/分支 + 有效性门禁

### 2.1 定位与核心组件

drumsd 是一个 host daemon，用 CRIU checkpoint 恢复出高密度桌面环境，面向 RL 训练和评测。它把“启动一个桌面”变成“从 checkpoint 恢复一个进程树”。

- `crates/drumsd-core/`：slot 状态机、gates、journal、lease、admission、quiescence、metrics、verifier。
- `crates/drumsd-linux/`：cgroup、namespace、overlayfs、每环境 uid range、netns forwarder、CRIU restore/hook、crash watch、activity、retention。
- `crates/drumsd/`：axum API + Manager，负责 slot 生命周期、episode、template server、恢复与对账。
- `crates/drums-pool/`：多台 drumsd 主机组成一个兼容 API 的池，负责 warm slot、按余量放置、FIFO 排队、租约和 failover。
- `crates/drumsd-os/`：Android/Windows VM 池，复用同一 API 形状。

### 2.2 从 checkpoint 恢复，而不是重新 boot

安装时启动一次 OSWorld 桌面并 checkpoint；每个 checkpoint 有一个长期存活的 **template server**，持有该 checkpoint 的页面。创建一个环境就是对该 server 做一次 `criu restore`，恢复的是页映射而不是重新 boot。每个环境有自己的 CoW overlay upper、pid/mount/net/ipc/uts/user namespace、cgroup 和 host uid range。

这个模型的密度来自“共享只读页 + 每环境 CoW 写层”，速度来自“跳过应用启动”。对 OpenSandbox 的 Pool 是叠加关系：Pool 解决“调度/启动 pod”的延迟，checkpoint template server 解决“应用启动/桌面 boot”的延迟。

### 2.3 reset 是“换一个叶子”

reset 时先 `cgroup.freeze` + `cgroup.kill` 旧进程树，后台准备好的 spare upper layer 直接换上，恢复进入 slot 的另一个 leaf cgroup，旧树异步回收。CRIU hook 在 pre-resume 阶段把 `lo` 拉起、恢复 CPU 限额、清理 soft-dirty。这样 reset 的临界路径很短。

### 2.4 capture 先等静止，再验证 dump 与样本一致

capture 前要求进程树在窗口内没有任务开始/退出；dump 后把 CRIU seize 的树与静止样本比较，并检查是否有进程在 dump 后立刻退出；不一致就重试，最终失败返回 `not_quiescent`，不保存半成品。默认增量 dump，只写自上次 base 以来修改的页面，父链硬链接进新 checkpoint，超过深度再做全量。

### 2.5 fork 与 prefork

`branch` = capture + N 个 restore 子环境；每个子环境有自己的 uid range、overlay 和 episode。`prefork` 在后台提前做 capture 和子环境恢复，真正的 fork 调用到来时直接领取；领取前会检查父环境自 prefork 以来没有输入、没有任务开始/退出、所有子环境仍 ready 且 valid、父环境 state hash 仍一致。

### 2.6 有效性 gates 与 quarantine

每次 create/reset/fork 子环境都会生成 `GateReport`，包括：

- `lock_applied` / `lock_pre_resume`：文件锁恢复一致；
- `cgroup`：进程在正确 cgroup，限额生效；
- `init_identity`：只有一个 init，pid 1，属于自己的 pid namespace；
- `mount_table` / `netns`：挂载表和网络命名空间与 checkpoint 一致；
- `guest_ready` / `state_hash`：桌面服务可用，桌面状态哈希一致；
- `isolation`：与 host 和其他环境命名空间隔离；
- `alive_after_resume`：恢复的进程在 5 秒后仍存活；
- `no_oom_kill` / `no_app_crash` / `not_quarantined`：只作为失败追加，失败即 invalid。

`valid` 只在所有必需 gate 通过时成立；`pending` 永远不算 valid；失败会 quarantine，后续 step/reset 被拒绝。

**“恢复成功”不等于“环境可信”。** 这是 drumsd 对 OpenSandbox 最有价值的一句话，尤其当沙箱用于 RL、评测或自动评分时。

### 2.7 reward audit

`verify` 返回的 reward 带 `audit`：checker 耗时/错误分类、二次运行、可选冗余 checker、文件 scope 的 sha256 manifest 对比；`trusted` 只在 valid + 有分数 + 无审计 flag 时为真。它不是安全边界，而是给训练器决定是否丢弃/降权 reward 的信号。

### 2.8 租约、保留与崩溃恢复

env 和 saved state 都有 idle/TTL 租约；saved state 的 idle 从“最后一个使用它的 env 关闭”开始算；fork 的 `keep_state=False` 在最后一个子环境关闭时删除 state。记录用 write + fsync + rename + fsync dir 持久化，事件日志单独 append；重启时 transient 状态清理、ready 但进程不在的标记 down、仍在运行的收养、checkpoint 丢失标记 stale。`forgotten_dir` 保留失败环境的完整归档和成功环境的摘要。

### 2.9 准入控制

create/capture/fork 前检查：当前 `MemAvailable` 减去 in-flight 预留再减去本次需求，必须高于 `max(8% RAM, 4 GiB)`；内存 PSI `some avg10` 不得超过阈值；state tmpfs 必须保留足够空间。拒绝返回 429 `overloaded`，不启动任何工作。

### 2.10 对 OpenSandbox 的落点

- **把“快照”做成有语义的生命周期，而不是一个二元 API。** 建议区分：
  - `filesystem` 快照：当前 K8s/Docker rootfs 镜像，可移植，进程状态丢失；
  - `memory` 检查点：Fast Sandbox/QEMU/CRIU，恢复快，但有节点/fingerprint 亲和性；
  - `fork tree`：从检查点派生 N 个独立子沙箱，带租约和引用计数。
- **增加 `fork`、`reset`、`snapshot children` 语义。** 这些是 RL/评测/分支工作流的核心；仅靠客户端循环调用 create 会丢失原子性和清理保证。
- **为内存快照增加可选的 restore validity 报告。** 不需要把全部 gates 强加给所有 runtime；可以在 capability matrix 中声明某 runtime 支持哪些检查，评估模式再启用完整 gates。
- **借鉴 template server + CoW overlay + 增量 dump。** 如果 OpenSandbox 要认真做高密度桌面/RL，这一层比“每次从镜像启动 pod”更能决定恢复速度和内存密度。
- **借鉴 journal + adoption + lease。** 这些机制对 Docker runtime、快照元数据、池分配都适用，且不依赖 CRIU。
- **把 reward audit 放到可选评估层。** 这是评测产品的差异化能力，适合作为独立服务，而不是通用生命周期 API 的必选字段。

### 2.11 边界

drumsd 是 host root 守护进程，强依赖 Linux/cgroup v2/CRIU/overlayfs/用户命名空间，并且明确“一台主机一个租户”。直接把它塞进 OpenSandbox server 会破坏现有分层和安全边界。更合适的形态是：**作为一个独立的快照型 runtime backend，或一个独立的“sandbox state service”，通过 OpenSandbox 的 runtime 接口接入。**

---

## 3. ankacloud：Agent 会话层 + 能力协商

### 3.1 定位与核心组件

ankacloud 是一个单用户 coding agent 控制面：一个 thread 对应一个 sandbox，agent 进程跑在 sandbox 内的 `anka serve`，control plane 负责会话、沙箱生命周期、消息中继、事件分发和记忆持久化。

- `ankacloud/threads.py`：thread/turn 状态机，负责消息、取消、恢复、归档。
- `ankacloud/runner.py`：sandbox 包装，负责创建/恢复/暂停/销毁、session 备份、profile 注入。
- `ankacloud/reconciler.py`：每分钟维护 sandbox 生命周期，十分钟扫孤儿。
- `ankacloud/sandbox/catalog.py` + `base.py`：provider 能力目录与统一接口。
- `ankacloud/events.py`：SSE 事件总线，序号、重放、合并、背压。
- `ankacloud/memory/`：全局记忆、线程笔记、persona、dreamer 合并。
- `ankacloud/home/`：无 sandbox 的 home agent，只做问答、检索、派发。
- `ankacloud/github/`：GitHub App token、凭据代理、commit trailer。

### 3.2 sandbox 是可丢弃的，session 才是稳定身份

session id 就是 thread id；sandbox 丢失时从 control plane 的 session 备份恢复，而不是把 sandbox 当成有状态宠物。每个 turn 结束后把 sandbox 内的 `sessions/<id>.json` 复制回 SQLite；sandbox 重建时如果本地 session 缺失或备份更新，就写回备份，再让 agent 恢复。`.agents/setup` 和 `.agents/resume` 提供项目级初始化和恢复钩子。

这个模式让“暂停/杀死/重建”对用户透明，也说明 OpenSandbox 可以把 sandbox ID 与会话 ID 解耦：会话是稳定标识，执行槽可以换节点、换规格、换隔离方式。

### 3.3 provider 能力目录，而不是假设 E2B

`catalog.py` 为每个 provider 声明能力：

`pause`、`files`、`fs_home`、`ports`、`shell_sudo`、`exec_env`、`resize`、`sizing`、`templates`、`network_rules`。

调用方按能力选择路径：不能 pause 的 provider 在 idle 时直接 kill，下次消息重建并从 session 备份恢复；不能注入 network rules 的 provider 退化为环境变量传 secret。这个设计非常适合 OpenSandbox 这种多 runtime 平台。

### 3.4 reconciler 的五条主线

- turn 正在跑：延长 sandbox 超时，避免长任务被回收；
- idle：超过阈值就 pause；provider 不支持 pause 就 kill；
- paused：超过保留时间就 kill，因为暂停快照仍可能计费；
- lost：从 session 备份重建；
- 孤儿：每十分钟扫一次“没有任何 thread 指向的 sandbox”，带最小年龄保护，避免误杀正在创建、尚未落库的 sandbox。

### 3.5 事件总线：序号、重放、合并、背压

每个 thread 的事件有单调 seq；SSE 客户端用 `Last-Event-ID` 重放。`chunk` 这类 token 级事件只走 live，不落库；`reasoning` 按 4 KiB 或 250 ms 合并成一行，避免每个 token 一次写放大；慢订阅者队列满时丢弃最旧事件，保证生产端不被拖死；持久事件作为排序屏障，避免答案跑到推理前面。

### 3.6 记忆与凭据隔离

全局 `MEMORY.md` 和 facts 由 control plane 维护；每个 thread 有自己的 notes；sandbox 通过 HTTP memory API 读写，token 是 `HMAC(secret, thread_id)`，只能打开自己的命名空间；archived thread 的 token 立即失效；sandbox 只能读 persona，不能改。GitHub token 通过 provider 的 egress proxy 注入，sandbox 只看到 placeholder；token 定期轮换；commit 由 control plane 写入 `.gitconfig` 和 `prepare-commit-msg` hook，附带 `Ankacloud-Thread` trailer。home agent 住在 control plane，只读记忆、查 thread 状态、派发任务，不能执行 shell；需要 shell 的工作必须进入 sandbox thread。

### 3.7 对 OpenSandbox 的落点

- **增加运行时能力发现。** 在 server 暴露每个 runtime 的能力矩阵，SDK/CLI/Console 据此选择路径，避免“调用后才发现 501”。这比按 runtime 类型硬编码更可扩展。
- **把 session 层作为可选服务。** OpenSandbox 核心保持无状态沙箱 API；在其上提供 `thread/session` 抽象，负责会话备份、persona/skills 注入、记忆 API、事件流。这样既能服务 coding agent，又不会把产品偏好写进内核。
- **借鉴事件流设计做审计。** seq + replay + 合并 + 背压，正好对应“agent in-sandbox audit trail”。execd、server、ingress 都可以成为事件生产者。
- **借鉴 reconciler 的“活跃延长、空闲暂停、暂停回收、丢失重建、孤儿清扫”。** OpenSandbox 目前更多依赖绝对 TTL 和 renew-intent；可以增加一个可选的会话级 reconciler。
- **把 scoped token 做成通用能力。** ankacloud 的 HMAC thread token 和 sandstorm 的 per-sandbox token 都说明：全局 API key 之外，需要按资源、按会话、可撤销的短期凭据。

### 3.8 边界

ankacloud 是单用户、单进程、SQLite、强 opinionated 的 coding agent 产品；它的记忆/persona 模型不适合直接变成 OpenSandbox 核心 API。适合作为独立 companion service 或 SDK 层能力。

---

## 4. agent-desktop-fleet：本地桌面 + MCP 工具面

### 4.1 定位与核心组件

agent-desktop-fleet（adf）是一个 Go CLI/MCP/Console 服务，用 smolvm microVM 管理多个可分支的 Linux 桌面，面向 computer-use Agent。

- `cmd/adf/`：CLI、MCP server、Web console、CUA 兼容 server、skill 安装。
- `internal/fleet/`：模板与桌面生命周期、容量准入、空闲暂停。
- `internal/smolvm/`：microVM 的 create/start/branch/pause/resume/stats CLI 封装。
- `internal/computer/`：基于 xdotool 的鼠标、键盘、拖拽、滚动、截图。
- `internal/mcpserver/`：MCP 工具、进度通知、动作后截图、给 Agent 的使用说明。
- `internal/console/`：实时桌面墙、按需取帧、指标采样、输入接管、活动流。
- `internal/cuaserver/`：Cua Cloud 兼容的 `/v1/vms` 与命令 API。
- `internal/activity/`：跨进程共享的 JSONL 活动日志。

### 4.2 运行中模板 + copy-on-write 分支

先启动一个 branchable 的 desktop template（Xvfb + openbox + Firefox，1280×800），每个桌面从运行中的模板 branch 出来，共享未修改的内存页，创建约 1 秒。桌面的文件系统是 CoW 子层，删除子桌面不影响模板。

### 4.3 暂停保存内存，恢复保留窗口

`smolvm pause` 把运行中的内存和磁盘保存后停止，`resume` 从原处继续；暂停的桌面不占内存。空闲 10 分钟自动暂停，下一次动作自动唤醒。某些平台不支持 pause 时退化为 stop，文件保留但窗口关闭。

### 4.4 容量准入暴露给 Agent

默认给 host 保留 2 GiB，每个桌面预算 512 MiB，可设置最大运行数。`fleet_status` 返回 host 内存/CPU、运行/暂停/停止数量、还能放多少个；创建或唤醒前检查容量，拒绝时给出可执行的建议（停止/删除哪个桌面）。这让 Agent 自己能做资源规划。

### 4.5 MCP 工具面

工具包括 `create_desktop`、`list_desktops`、`delete_desktop`、`start/pause`、`fleet_status`、`screenshot`、`click`、`move_mouse`、`drag`、`scroll`、`type_text`、`press_key`、`cursor_position`、`run_command`。动作默认返回截图；长操作通过 MCP progress notification + 10 秒心跳保活；错误消息会告诉 Agent 下一步该调用什么。server 还会给客户端一段 instructions，教它拆分任务、并行使用多个桌面、遇到登录/支付时请人接管、结束时清理。

### 4.6 实时控制台

控制台把每个桌面当作一个“监视器”，显示实时画面、CPU/内存、最近动作；有人打开页面时才采样指标，隐藏标签页/屏幕外/暂停的桌面停止拉帧，桌面多时降低缩略图刷新率。点击桌面可以聚焦、看活动流、直接接管鼠标键盘。活动日志是多个进程共享的 JSONL，控制台按字节游标增量读取。

### 4.7 Cua 兼容层

`adf cua-server` 提供 Cua Cloud 的 `/v1/vms` 和命令 API，让现有 Cua 客户端改环境变量即可接入；不支持的能力明确列出。这是“用兼容层换生态”的典型案例。

### 4.8 对 OpenSandbox 的落点

- **本地轻量 runtime 是 OpenSandbox roadmap 的明确方向。** adf 给出了一个可工作的形态：microVM + 桌面模板 + 分支 + 暂停 + 容量准入 + MCP + 控制台。
- **GUI Agent 需要不同于 exec/files 的工具面。** 如果 OpenSandbox 要服务 computer-use，建议增加桌面 runtime 和 MCP computer-use 工具，动作默认返回截图，长操作有进度心跳，错误消息可操作。
- **Developer Console 可以借鉴“注意力优先”的设计。** 实时画面是内容，状态用颜色 + 文字表达，指标只在有人看时采样，支持人机接管。OSEP-0006 可以直接吸收这些交互原则。
- **容量信息应该暴露给 Agent，而不仅是运维。** `fleet_status` 这类工具能让 Agent 自己避免把 host 打爆。
- **兼容层是低成本生态入口。** CUA/E2B 兼容 server 可以作为可选 front door。

### 4.9 边界

adf 面向单机 macOS/Linux KVM，依赖 smolvm、X11、xdotool，桌面分辨率固定，租户边界是 microVM 而不是 Kubernetes 多租户。适合做 `opensandbox-local`，不适合直接作为集群 runtime。

---

## 5. ferrule-os：能力模型 + 策略数据面

### 5.1 定位与核心组件

ferrule-os 是一个 `no_std` 的 x86-64 微内核，用能力（capability）而不是全局权限来做资源授权。

- `kernel/`：Ring 0 微内核，GDT/TSS IOPB、IDT、LAPIC、VT-d IOMMU、分页、ELF loader、能力系统调用、调度。
- `kernel_model/`：`#![forbid(unsafe_code)]` 的纯状态机，包含 CNode 能力表、W^X/空间校验、DMA 校验、frame allocator、memory quota、CPU budget、Kani harness。
- `shared/`：PacketPool、SPSC ring、FlowKey、AtomicFirewall、syscall ABI。
- `user/nic_driver`、`user/conntrack`、`user/posix_sandbox`、`user/fault_probe`：Ring 3 服务与对抗测试。

### 5.2 CNode 能力：mint / grant / revoke + 单调衰减

每个进程有固定槽位的能力表，能力包含对象类型和 rights：`R/W/X/GRANT/DMA/IO/CONSOLE`。`grant` 只能授予自己持有 rights 的子集，不能提权；可以撤销；进程退出清空。纯模型在 host 上做穷举、随机 fuzz 和 Kani 证明。

### 5.3 Ring 0 只做硬件保护与能力账本

驱动、连接跟踪、POSIX 兼容层都在 Ring 3 独立 CR3 中运行；Ring 0 约 1,920 行，没有 POSIX/VFS/网络栈/堆分配器/全局锁。W^X、SMEP/SMAP、KPTI、IOPL=0 + TSS IOPB、VT-d IOMMU 把故障和 DMA 限制在最小 TCB 内。

### 5.4 零拷贝、无锁的有向无环网络数据面

PacketPool 是同一块物理内存，在 NIC/conntrack/POSIX 三个 Ring 3 服务中双映射到不同虚拟地址；包所有权沿 `NIC -> conntrack -> POSIX -> NIC` 的 SPSC ring 单向移动，全程不拷贝 payload。5 元组做规范化后对称哈希，双向流落到同一个单写者 conntrack shard，避免跨核锁竞争。

### 5.5 原子防火墙快照

`RuleSet` 是编译后的不可变规则集，`AtomicFirewall` 用双缓冲 + `Release` 发布 + `Acquire` 读取，读者一次原子加载就能拿到完整规则和 generation，不会看到撕裂状态；默认拒绝。规则按 5 元组、协议、端口范围、连接状态匹配。

### 5.6 IOMMU DMA 隔离与故障遏制

VT-d 二级页表把设备 DMA 限制在授权缓冲区，禁止映射 Ring 0 物理内存；Ring 3 的 `#PF/#GP` 只杀死违规进程并回收地址空间，不影响其他服务。

### 5.7 对 OpenSandbox 的落点

- **把安全策略从机制中抽出来，做成纯函数模型。** OpenSandbox 的 egress 规则、credential binding、endpoint scope、tenant scope 都可以有一个 `policy-core` 包：输入主体、资源、动作、上下文，输出 allow/deny + 原因 + generation；用表驱动测试、属性测试和 fuzz 验证。
- **用“不可变规则快照 + 原子替换 + generation”做策略热更新。** 在 Go 里可以用 `atomic.Pointer[RuleSet]` 实现；读路径无锁，写路径编译新规则后一次替换；日志带 generation，便于审计和回滚。
- **能力令牌可以统一 endpoint/credential/egress 的授权。** 例如给每个 sandbox 签发一组可衰减、可撤销的 capability：`exec`、`files.read:/workspace`、`port:8080`、`egress:api.github.com`、`snapshot`、`fork`，带过期时间和签发者。
- **原子防火墙和单写者 shard 适合高吞吐 egress 数据面。** OpenSandbox 当前 egress 用 DNS + nftables + mitmproxy，瓶颈通常不在规则匹配；但“编译规则、无锁读、按 flow 分片”仍然值得借鉴，尤其是多沙箱共享 egress 进程时。
- **形式化验证不必从微内核开始。** 先对策略决策、能力衰减、令牌作用域做属性测试和模型检查，收益更直接。

### 5.8 边界

ferrule 是 x86-64/QEMU 的研究型微内核，没有 Linux 兼容性、完整 POSIX/VFS/网络栈，也不支持容器生态。它的价值在安全模型和数据结构，**不适合作为 OpenSandbox 的 runtime 替换方案**。直接移植需要重写驱动、文件系统、网络栈和生态，属于多年研究项目。

---

## 6. 横向归纳：六组机制

| 机制 | 主要来源 | 在 OpenSandbox 的落点 | 价值 |
|---|---|---|---|
| **分层生命周期** | sandstorm、drumsd | server 状态机、operator、Fast Sandbox | 把“暂停”变成可解释的成本/恢复时间模型 |
| **快照/分支/重置** | drumsd、sandstorm | lifecycle API、snapshot controller、新 runtime | 支撑 RL、评测、分支工作流、秒级恢复 |
| **期望态协调 + 节点自保护** | sandstorm、drumsd | Docker runtime、K8s node agent、pool | 防重启误杀、防中心调度打爆节点 |
| **资源租约与准入** | drumsd、sandstorm、adf | server、pool、local runtime | 防泄漏、防 OOM、给 Agent 可操作反馈 |
| **Agent 会话与事件流** | ankacloud、adf | SDK/server 可选 session 层、Console、审计 | 会话连续性、可观测、人机接管 |
| **能力/策略模型** | ferrule、sandstorm、ankacloud | egress、secure access、credential vault | 细粒度、可撤销、可验证的授权 |

### 6.1 建议的参考分层

```text
SDK / CLI / Console / MCP / 兼容前门（E2B、CUA）
        │
        ├── 可选 Session 层：thread、turn、事件流、记忆、persona
        │
        └── OpenSandbox 核心 API：sandbox、snapshot、fork、lease、capability
                │
                ├── 控制面：期望态 reconciler、配额、放置、审计
                │       ├── Kubernetes CRD / operator
                │       └── Docker / local runtime
                │
                └── 数据面：node agent、ingress、egress、execd
                        ├── 准入：MemAvailable / PSI / disk
                        ├── 网关：per-sandbox token、唤醒、singleflight
                        └── runtime backend：
                            container / gVisor / Firecracker / CRIU checkpoint / desktop
```

核心对象可以用“期望态 + 观测态”表达：

```text
Sandbox
  spec:
    runtimeClass, image/snapshotRef, resources
    tier: hot | frozen | snapshot | detached
    lease: {idleTimeout, ttl, keepState}
    capabilities: [exec, files, port, fork, snapshot.memory, ...]
    policyGeneration
  status:
    tier, node, hostFingerprint
    observedAt, lastActivityAt
    snapshot: {kind, artifact, children, valid}
    conditions: [Ready, Paused, Quarantined, ...]
```

### 6.2 快照语义矩阵

| 快照类型 | 保留文件系统 | 保留进程/内存 | 保留网络连接 | 可跨节点 | 典型来源 |
|---|---|---|---|---|---|
| `filesystem`（OCI/rootfs） | 是 | 否 | 否 | 是 | OpenSandbox 当前 K8s pause、Docker commit |
| `memory`（gVisor/CRIU/Firecracker） | 是 | 是 | 部分/否 | 通常需 fingerprint 亲和 | sandstorm snapshot、drumsd checkpoint、Fast Sandbox |
| `fork tree` | 是 | 从快照恢复 | 重新建立 | 取决于底层快照 | sandstorm branch、drumsd branch/prefork |
| `volume`（detached） | 仅 volume | 否 | 否 | 是 | sandstorm detached、OpenSandbox volume |

API 和文档必须逐项回答：文件系统、进程内存、打开的网络连接、凭据、volume 是否保留；恢复后 IP/端口/主机名是否变化；快照是否可跨节点、跨内核、跨 CPU 特性。

### 6.3 事件与审计的最小模型

```text
SandboxEvent {
  seq: uint64            // 每 sandbox 单调递增
  time: timestamp
  source: agent | user | system | runtime
  action: create | start | pause | resume | snapshot | fork | reset | exec | file | egress | destroy
  result: ok | error | denied | timeout
  durationMs: uint32
  errorCode?: string
  metadata?: object      // 不含 secret
}
```

- SSE 支持 `Last-Event-ID` 重放；高频输出事件只走 live，持久事件作为排序屏障。
- 慢订阅者有界队列 + 丢弃最旧事件，保证生产端不被拖死。
- 审计日志与运行时日志分开：前者是可查询的事实，后者是调试材料。

### 6.4 能力令牌的最小模型

```text
Capability {
  subject: sandbox:<id> | session:<id> | node:<id>
  resource: sandbox:<id> | snapshot:<id> | endpoint:<id> | egress:<host>
  rights: [read, write, exec, fork, snapshot, grant]
  expiresAt
  issuer
  generation
}
```

约束：子能力只能是父能力的子集；fork 出的子沙箱重新签发凭据和网络身份，不继承父令牌；撤销按资源或按代际生效；每次策略变更递增 generation，决策日志记录 generation。

---

## 7. 对 OpenSandbox 的落地建议

### 7.1 P0：先做加法，不改公开契约

| 项 | 做什么 | 验收标准 | 参考 |
|---|---|---|---|
| **运行时能力发现** | 增加只读 runtime capability 矩阵，或在 sandbox 信息中返回 `capabilities` | SDK/CLI/Console 能按能力选择路径；不支持的能力在调用前可见；矩阵有测试覆盖 | `ankacloud/sandbox/catalog.py` |
| **生命周期事件与审计流** | 为每个 sandbox 增加 append-only 事件流，SSE 支持 `Last-Event-ID` | create/exec/pause/resume/destroy 都有事件；重放不丢序；慢订阅者不阻塞生产端 | `adf/internal/activity`、`ankacloud/events.py` |
| **`fork` / `reset` / `snapshot children`** | 在现有 snapshot API 上增加原子 fork、原地 reset、子沙箱计数与删除保护 | fork 有父子关系和配额；删除仍被引用的快照返回 409；reset 保持 sandbox ID | sandstorm `branch`、drumsd `branch`/`capture` |
| **准入控制与背压** | Docker/local runtime 和 pool 增加基于 `MemAvailable`、PSI、state 磁盘余量的准入 | 拒绝返回 429/503 + `Retry-After` 和原因；不启动任何工作；有并发测试 | drumsd `admission.rs`、sandstorm node admission |
| **Developer Console MVP** | 按 OSEP-0006 做 sandbox 列表/详情、状态与 tier、创建/续期/删除、endpoint、事件流、资源余量 | 能完成日常运维闭环；指标按需采样；状态有文字说明 | adf console、sandstorm tier/headroom 视图 |

能力矩阵建议至少包含：

```text
pause, snapshot.filesystem, snapshot.memory, fork, reset,
files, ports, exec, networkPolicy, resize, templates, desktop
```

API 形状仅为示意，落地以 `specs/` 为准：

```text
GET  /sandboxes/{id}/events
POST /sandboxes/{id}/fork      { count, snapshotId?, lease? }
POST /sandboxes/{id}/reset     { snapshotId? }
GET  /snapshots/{id}           -> { children, kind, portable, valid }
```

### 7.2 P1：中期能力，建议走 OSEP

1. **分层生命周期与唤醒**
   - 增加 `Frozen`、`Snapshot`、`Detached` 的显式语义；空闲逐级降级，请求直接升级到 hot。
   - 在 ingress 做 singleflight + 停车队列 + 唤醒预算；OSEP-0024 已覆盖 Fast Sandbox 的自动暂停/唤醒，可扩展 frozen tier、按需求驱逐、2 秒预算和 pod backend。
   - 明确 `Paused` 在不同 runtime 下保留什么：内存、进程、文件系统、volume，避免用户误解。

2. **高密度 checkpoint runtime**
   - 把 drumsd 的 template server + CoW overlay + 增量 capture 作为独立 runtime backend，服务桌面/RL/评测场景。
   - 与现有 Kubernetes Pool 分层：Pool 解决“调度/启动 pod”的延迟，checkpoint template server 解决“应用启动/桌面 boot”的延迟；两者是叠加关系。
   - 定义快照产物的可移植性等级：OCI rootfs 可跨节点；CRIU/内存快照绑定 host fingerprint 或节点亲和。

3. **可选评估模式**
   - 增加 `episode`、`validity`、`gates`、`audit` 等可选字段，只在评估 runtime/评估 profile 中启用。
   - 先做关键 gates：cgroup 限额、命名空间隔离、进程存活、state hash、OOM/crash 检测；再逐步增加 lock/mount/netns 等 CRIU 专项检查。
   - reward audit 的 recheck、冗余 checker、scope manifest 可以作为评估服务的能力，不进入通用生命周期。

4. **Agent Session 层**
   - 在 server 之上提供可选的 thread/session 服务：会话备份、恢复、persona/skills 注入、记忆 API、事件流。
   - 保持 OpenSandbox 核心的 sandbox API 无状态；session 层可以独立部署，也可以作为 SDK 的高层封装。
   - 参考 ankacloud 的 thread/runner/reconciler/memory，但去掉单用户和特定 agent 的绑定。

5. **细粒度凭据与端点令牌**
   - 为每个 sandbox/端口签发短期、可撤销的 capability token；fork 出的子沙箱重新签发，不继承父令牌。
   - 节点控制通道用 mTLS + 可撤销节点身份；参考 sandstorm 的 CA/注册 token/revocation。
   - 与现有 secure access、credential vault 对齐，避免多套鉴权模型。

6. **egress 策略引擎加固**
   - 把策略编译成不可变快照，读路径无锁，写路径原子替换并递增 generation；决策日志带 generation。
   - 保持 fail-closed，尤其是策略尚未下发、DNS 解析失败、sidecar 未就绪时。
   - 参考 ferrule 的 `AtomicFirewall`，但用 Go 的 `atomic.Pointer` 实现即可；不需要零拷贝包池。

### 7.3 P2：长期/研究型

1. **本地桌面 runtime（`opensandbox-local`）**
   - 参考 adf：microVM + 桌面模板 + 分支 + 暂停 + 容量准入 + MCP computer-use + 控制台接管。
   - 适合 roadmap 的“local lightweight sandbox”，也适合作为 GUI Agent 的本地开发/评测环境。

2. **跨节点内存快照可移植性**
   - 参考 sandstorm 的 fingerprint/affinity + 镜像拉取，Fast Sandbox 的 artifact store。
   - 需要解决 checkpoint 兼容性、artifact 大小、恢复节点选择、secret 不随快照复制等问题。

3. **形式化策略核心**
   - 参考 ferrule 的 `kernel_model`：把策略决策、能力衰减、令牌作用域做成纯函数包，做穷举/属性/fuzz/模型检查。
   - 这是安全平台的长期差异化能力，不需要重写微内核。

4. **兼容前门**
   - E2B 兼容 API（参考 sandstorm `master/e2b.rs`）和 CUA 兼容 API（参考 adf `internal/cuaserver`）。
   - 适配层只做翻译，原生 API 保持唯一真源；不支持的能力返回明确错误和替代路径。

### 7.4 与现有 OSEP 的关系

- **OSEP-0024（Fast Sandbox 自动暂停与唤醒）**：已经覆盖 ingress 活动跟踪、idle sweeper、请求停车、singleflight、Redis 活动键、唤醒预算和 paused 路由。sandstorm 可以补 frozen tier、按需求驱逐、节点本地唤醒和 pod backend 的推广。
- **OSEP-0015（Pod snapshot/pause-resume）**：`spec.operatingMode` 已有 `Running`、`Freeze`、`KeepFS`、`Hibernate`；`KeepFS` 已实现，`Hibernate` 属于未来。建议明确每个模式保留的资源和可移植性，并与 `snapshotKind` 对齐。
- **OSEP-0006（Developer Console）**：可以吸收 adf 的“注意力优先”交互和 sandstorm 的 tier/headroom/history 视图，把“接管”作为 GUI 沙箱的差异化能力。

---

## 8. 风险与边界

- **快照语义必须显式定义。** 文件系统、进程内存、打开的网络连接、凭据、volume 各自是否保留，要在 API 和文档中写清楚。内存快照还会带来节点亲和、artifact 体积、恢复兼容性和 secret 泄漏风险。
- **fork 要有父子关系和配额。** 子沙箱继承父状态时，凭据、网络身份、审计上下文都要重新签发；快照删除、租约、quota 要按树管理。
- **CRIU/root daemon 不适合直接进核心。** drumsd 的一台主机一个租户、root 权限、Linux 强依赖，适合作为独立 runtime/服务，通过接口接入。
- **单 master SQLite 不适合作为 OpenSandbox 的 HA 控制面。** 借鉴 sandstorm 的“期望态/观测态分离、重启收养”原则，实现上继续用 Kubernetes CRD 或现有数据库。
- **评估 gates 有成本。** 进程扫描、crash watch、state hash 都会增加创建/恢复延迟；只在评估 profile 或高风险 runtime 中默认开启。
- **兼容层不是第二套真源。** E2B/CUA 适配器只做翻译；新能力先进入原生 API 和 `specs/`，再决定是否暴露到兼容层。
- **许可证**：agent-desktop-fleet、drumsd、ankacloud、sandstorm 是 Apache-2.0，ferrule-os 是 0BSD。设计借鉴没有障碍；如果直接复用代码，Apache-2.0 项目需要保留 NOTICE/版权声明。

---

## 9. 最终建议

OpenSandbox 的演进顺序可以是：

1. **先把“能力发现 + 事件审计 + fork/reset + 准入 + Console”做成加法能力**，这些不破坏现有契约，能立刻提升 Agent 体验和运维质量。
2. **再把生命周期升级为分层模型**，把 frozen/snapshot/detached、唤醒、驱逐、租约做成统一的资源经济学；OSEP-0024/0015 是现成起点。
3. **最后把高密度 checkpoint runtime、本地桌面 runtime、评估 gates 和形式化策略核心作为独立产品或独立 backend**，避免把 CRIU、单租户、桌面镜像等特定假设写进 OpenSandbox 核心。

一句话：**学 sandstorm 的生命周期与调度，学 drumsd 的快照/分支与有效性，学 ankacloud 的会话/能力协商，学 adf 的本地桌面与 MCP 工具面，学 ferrule 的安全模型与策略数据面；落到 OpenSandbox 时，优先做可加法的生命周期原语和 Agent 使用面，把重资产能力放在独立 runtime/服务里。**

---

## 10. 证据来源

### 10.1 五个参考项目

- sandstorm：`crates/sandstorm-core/src/tier.rs`、`state.rs`、`proto.rs`；`master/api.rs`、`demote.rs`、`drive.rs`、`e2b.rs`；`node/wake.rs`、`gateway.rs`、`reclaim.rs`、`runtime.rs`、`firecracker.rs`；`docs/adr/0003-four-tiers.md`、`0004-master-and-node.md`、`0007-wake-on-traffic.md`、`0008-nodes-protect-themselves.md`、`0009-wake-makes-room.md`、`0011-firecracker-backend.md`。
- drumsd：`crates/drumsd/src/manager.rs`；`crates/drumsd-core/src/state.rs`、`gates.rs`、`admission.rs`、`journal.rs`、`lease.rs`；`crates/drumsd-linux/src/template.rs`、`restore.rs`；`docs/architecture.md`、`docs/validity.md`、`docs/reward-audit.md`；`crates/drums-pool/README.md`。
- ankacloud：`ankacloud/threads.py`、`runner.py`、`reconciler.py`、`events.py`；`ankacloud/sandbox/base.py`、`catalog.py`、`e2b.py`；`ankacloud/memory/api.py`、`profile.py`；`docs/architecture.md`。
- agent-desktop-fleet：`internal/fleet/fleet.go`、`internal/smolvm/client.go`、`internal/mcpserver/server.go`、`lifecycle.go`、`actions.go`、`internal/console/console.go`、`internal/activity/activity.go`、`internal/cuaserver/*`、`README.md`。
- ferrule-os：`kernel_model/src/lib.rs`、`shared/src/firewall.rs`、`shared/src/packet.rs`、`kernel/src/syscall.rs`、`kernel/src/iommu.rs`、`user/conntrack/src/main.rs`、`README.md`。

### 10.2 OpenSandbox 侧

- `oseps/0024-auto-pause-and-wake-on-access-for-fast-sandbox.md`
- `oseps/0015-pod-snapshot.md`
- `oseps/0006-developer-console.md`
- `specs/sandbox-lifecycle.yml`
- `server/opensandbox_server/services/sandbox_service.py`
- `server/opensandbox_server/services/docker/docker_service.py`
- `server/opensandbox_server/services/k8s/kubernetes_service.py`
- `server/opensandbox_server/services/fast_sandbox/service.py`
- `components/ingress/`、`components/egress/`

### 10.3 阅读局限

- 五个项目都在快速演进；本文按 2026-11-29 的代码和文档快照归纳，具体字段、阈值和 API 可能已变化。
- 未对五个项目做性能压测或生产故障复现；文中的启动时间、唤醒预算、内存阈值来自源码常量、ADR 或项目自述，应视为量级参考。
- 未评估各项目的合规、SLA、长期维护状态；采用前应按自身场景做 POC。
