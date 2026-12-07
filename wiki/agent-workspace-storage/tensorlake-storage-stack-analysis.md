---
name: tensorlake-sandbox-storage-stack-analysis
description: TensorLake 公开存储栈（块存储、Artifact Storage、TLFS）优化拆解，与 agent 工作区存储 Sidecar 方案的逐项对比，以及 OpenSandbox 池化路径的 P0–P2 吸收建议
type: project
---

# TensorLake 沙箱存储栈拆解与工作区 Sidecar 方案对比

> 日期：2026-12-07
> 对比对象：
> - TensorLake 公开仓库，commit `f12f05fce8374159af9db172b13b5b8f4f0e18e2`（2026-12-07 拉取）
> - 远程分支 `docs/agent-workspace-storage-sidecar-research`，commit `175596f32`（已合入 dev 的本专题）
>
> 证据边界：TensorLake 的块存储、调度器、快照引擎和 Artifact Storage 服务端在闭源侧；公开仓库只覆盖 SDK/CLI、Artifact Storage 客户端 wire 类型、TLFS 挂载的公开接口。本文把 **README/PR 宣称** 与 **源码/接口事实** 分开标注，未做性能复现。远程分支方案是未实施的设计，本文把它当作设计对照，不当作已验证实现。
>
> 维护：2026-12-07 初稿；同日复核 TensorLake 文件/PR 链接与站内相对链接，修正 1 处指向未入库文档的引用。

## 0. 结论先行

1. **TensorLake 的存储栈是“VM 块设备 + 内容寻址制品库 + 挂载守护进程”三层**：执行层用块存储承诺近 SSD 的文件系统性能；持久层把文件、快照、工作区都收敛为内容寻址对象；挂载层用 TLFS 把远端制品按需映射进沙箱。公开仓库能核对的是后两层的数据面与控制面协议，块存储本身只能引用官方宣称。
2. **最值得吸收的是数据面效率，而不是“也去做块存储”**：FastCDC 分块 + SHA-256 内容寻址、直接传对象存储（预签名 URL，64 MiB 分片）、读计划分页 + 范围读 + 完整性校验、元数据操作单请求快路。这些都能落在现有 S3 中间件上，不需要改 hypervisor。
3. **第二值得吸收的是提交语义**：TensorLake 把“本地可写层/WAL 检查点/永久快照/分支提交”分成不同层级，并用 `request-id + mount-id` 做幂等重放；状态接口明确声明“不是同步屏障”。远程分支方案已经有 journal、manifest、租约和 fencing token，但缺少同样明确的快照边界与重放身份。
4. **远程分支方案在通用性上更强**：默认无特权同步 Sidecar、支持 Pod 创建后绑定、后端可插拔、无后端目录配额时的“本地硬限 + 控制面预留 + 提交闸门”。这些是 TensorLake 的平台内建模型替代不了的。
5. **不建议为池化短任务引入块级快照/整机迁移**：这与 D-4“任务型负载不走 pause/resume/快照”冲突，也超出普通 K8s 集群的控制面能力。块存储/整机快照只作为长会话 microVM 路径的战略参考。
6. **落地顺序**：P0 把池化 S3 中间件从“整树 `aws s3 sync`”升级为“manifest + 分块去重 + 直传/直读 + 原子提交”；P1 给长会话加本地 overlay upper、writer lease/fencing、WAL 重放；P2 再评估节点级只读缓存与 FUSE 挂载。

## 1. TensorLake 存储栈分层

### 1.1 执行层：块存储与 VM 级状态

TensorLake 的 Sandbox API 创建 microVM，README 对存储给出四条能力声明：

| 能力 | README 原文要点 | 证据 |
|---|---|---|
| 近 SSD 文件系统 | 块存储，在 VM 内达到近 SSD 速度；SQLite 基准 2c/4G 下 2.45s | [README.md:27](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/README.md#L27) |
| 快照与克隆 | 任意点快照，保留内存 + 文件系统；运行中沙箱可跨机器瞬时克隆 | [README.md:29](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/README.md#L29) |
| 自动挂起/恢复 | 空闲挂起，恢复 <1s，不丢内存和文件系统状态 | [README.md:30](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/README.md#L30) |
| 在线迁移 | 机器更新时自动迁移，暂停数秒 | [README.md:31](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/README.md#L31) |

这些是平台级能力，公开仓库没有块设备、快照引擎和迁移控制面的实现。可确认的是它们与上层 Artifact Storage/TLFS 的接口配合：沙箱快照可以作为后续挂载的显式版本，运行中写入只在显式 checkpoint/snapshot 时被抓走。对我们而言，这一层回答的是“如果 microVM 成为主路径，存储应该长什么样”，不是池化容器路径的近期改造项。

### 1.2 持久层：Artifact Storage

公开的 `artifact_storage` 客户端把持久层抽象成“按项目/仓库寻址的内容寻址对象库”，核心事实：

| 机制 | 公开源码/接口 |
|---|---|
| FastCDC 分块 + SHA-256 | `chunk_source` 用 `fastcdc::v2020::StreamCDC`，每块算 SHA-256；同时算 git blob oid，兼容 git 对象模型 | [ingest.rs:687](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/ingest.rs#L687) |
| 分块去重 | `elect_tokened` 按“缺失字节占比 ≥ 50%”决定走 tokened 上传还是去重路径；`dedup_needed_chunks` 只上传服务端缺失的块 | [ingest.rs:874](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/ingest.rs#L874) |
| 追加写快路 | `StablePrefix` 保留上一轮的块边界，只读新增字节；FastCDC 在每个边界重启滚动状态，保证续传块与全量分块一致 | [ingest.rs:696](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/ingest.rs#L696) |
| 上传租约 + 直接目标 | 租约返回 `max_blob_bytes`、`max_targets_per_request`、`max_parts_per_file` 和每个 blob 的预签名目标；`already_present` 让客户端跳过已存在块 | [models.rs:219](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/models.rs#L219) |
| 读计划 | 分页返回 `parts`、`next_offset`、`content_id`、`hash_algorithm`；每 part 带范围、压缩、SHA-256 和预签名 URL | [models.rs:197](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/models.rs#L197) |
| 原子发布 | `NativeDirectPublishRequest` 带 `operation_id`、`expected_version_id`、`lease_id`、上传回执和变更集，`retain_as_snapshot` 决定是否保留为永久快照 | [models.rs:286](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/models.rs#L286) |
| 快照元数据 | `NativeFilesystemSnapshot` 带 `snapshot_id`、`snapshot_class`、`permanence_epoch` | [models.rs:318](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/models.rs#L318) |

数据面优化的工程细节集中在三个 PR：

- **直传对象存储**：写入不再经过 Artifact Storage 代理，客户端拿预签名 URL 直接 PUT，64 MiB 分片，并行去重/上传，CAS 推进 head，operation-id 重试 fencing；读取同样拿签名 URL 直接下载，校验 SHA-256/BLAKE3，签名 URL 不可用时回退代理。[#868](https://github.com/tensorlakeai/tensorlake/pull/868)、[#871](https://github.com/tensorlakeai/tensorlake/pull/871)
- **租约合并**：把 blob 目标声明折进上传租约请求，删掉一次独立的目标协商往返；容量 503 按 `Retry-After` 重试。[#909](https://github.com/tensorlakeai/tensorlake/pull/909)
- **元数据快路**：delete/move/copy 批处理走单次 `POST .../fs/mutations`，不再为无 payload 的操作付 head、租约、发布三次往返；服务端限制 128 个 mutation/批。[#870](https://github.com/tensorlakeai/tensorlake/pull/870)

### 1.3 挂载层：TLFS

TLFS 是 TensorLake 的挂载守护进程，Linux 用 FUSE，macOS 用 FSKit（无内核扩展、无 macFUSE、无 sudo），公开文档描述了这些语义：

- **懒读**：挂载仓库不 clone，进程打开哪个对象才取哪个对象。[git-mount.md:3](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L3)
- **本地 overlay 写 + WAL**：写先进入本地 crash-safe journal，持续准备并上传，记录有序、幂等的 WAL 检查点；检查点保证可恢复，但不是仓库 commit。[git-mount.md:3](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L3)
- **显式快照/提交**：`snapshot` 把当前 WAL 物化为私有线上的不可变 commit；`promote` 才真正落到分支；`sync` 携带未快照 WAL 前进；有快照后换 base 必须显式 `rebase`，服务端重放快照和 WAL 尾部。[git-mount.md:139](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L139)
- **单写者租约**：一个可写 workspace 同时只有一个 live mount owner；mount 用随机本地 id 声明，健康时续租，干净卸载时释放；旧 mount 的延迟卸载不能清掉新 claim。[git-mount.md:86](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L86)
- **元数据预热与读前推**：冷目录访问按有界批次预热邻近元数据，mount daemon 在并发请求间共享元数据缓存，并随应用访问恢复读前推；`tl fs prefetch` 可显式下载并校验子树内容。[git-mount.md:174](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L174)、[#1064](https://github.com/tensorlakeai/tensorlake/pull/1064)
- **本地缓存是派生的**：新写入的完整文件在发布后保留在已验证的本地缓存；sparse edit 增量；缓存不跨 fork 继承。[git-mount.md:177](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/git-mount.md#L177)
- **快照 API 的诚实语义**：`snapshot_start` 需要 `mount_id + request_id`；`snapshot_status` 的 `phase=completed` 且有 `snapshot_id` 才算成功；`failed` 终止、`retryable` 重试；`status` 不是同步原语，内核 flush 不 flush 应用缓冲区；丢失响应后用原 `request-id + mount-id` 重放同一棵树。[mount-snapshots.md:45](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/docs/mount-snapshots.md#L45)

### 1.4 控制面与安全边界

- **Workspace 与 mount presence**：workspace 有租赁到期时间、`mounted_on`、快照计数；mount heartbeat 原子续租并更新 fleet 可见的挂载位置。[workspaces.rs:820](https://github.com/tensorlakeai/tensorlake/blob/f12f05fce8374159af9db172b13b5b8f4f0e18e2/crates/cloud-sdk/src/artifact_storage/workspaces.rs#L820)
- **Guest 零平台令牌**：独立 TLFS mount daemon 不接收 Platform API token，不调用 `api.tensorlake.dev`；只通过 root-owned Unix socket 访问宿主代理，宿主代理把不透明 mount capability 换成短期、精确到文件系统的凭证。[#897](https://github.com/tensorlakeai/tensorlake/pull/897)
- **快照钉住的只读挂载**：`snapshot_id` 与只读绑定，创建、pool claim、runtime attach 三个入口都本地校验，避免一次无谓的 400 往返。[#917](https://github.com/tensorlakeai/tensorlake/pull/917)
- **子树挂载**：`source_path` 选择文件系统内目录，省略即 `/`；CLI 在提交前拒绝非规范或重复路径。[#1044](https://github.com/tensorlakeai/tensorlake/pull/1044)
- **池磁盘预算**：pool create/update 支持 `disk_mb`，不传则由镜像推导。[#974](https://github.com/tensorlakeai/tensorlake/pull/974)

## 2. 八项可提炼的优化

| # | 优化 | 机制 | 收益 | 代价/边界 |
|---|---|---|---|---|
| 1 | CDC 分块 + 内容寻址 | FastCDC 边界稳定；块 SHA-256 作为 blob id；整文件小对象走单块快路 | 只传变更块；追加写只读尾部；跨文件去重 | 分块 CPU；跨租户去重有侧信道风险 |
| 2 | 直传/直读对象存储 | 预签名 URL；64 MiB 分片；并行 dedup/upload；读计划 + 范围读 | 数据面不经过控制面，带宽/连接可扩展；降低服务端内存与出口 | 需要对象存储支持预签名；凭证/URL 生命周期要严控 |
| 3 | 合并租约与目标协商 | 一次租约请求带回所有 blob 目标 | 少一次往返；大批量发布更明显 | 旧服务端兼容要保留回退 |
| 4 | 元数据操作单请求 | 128 个 mutation/批的 `fs/mutations` | 删除/移动/复制不再付 payload 流程 | 超过上限要拆批；同批路径不能重叠 |
| 5 | 读计划分页 + 完整性校验 | 分页 `next_offset`；每 part 带逻辑/存储长度、压缩、SHA-256；并发/分配/解压都有上限 | 大文件范围读可控；端到端校验；坏 URL 回退代理 | 客户端实现复杂；需要限制 part 总数 |
| 6 | WAL 检查点 + 显式快照 | 本地 journal → 幂等检查点 → `snapshot` 物化 commit | 崩溃可恢复、跨机器续写；快照是明确事务边界 | 需要服务端重放/合并；语义比“sync 完就算持久”复杂 |
| 7 | 单写者租约 + 重放身份 | mount claim/heartbeat；`mount_id + request_id` | 防止回收后双写；丢失响应可安全重试 | 需要控制面持久化 claim；租约过期策略要调 |
| 8 | 元数据预热 + 已验证缓存 | 有界批次预热、共享元数据缓存、读前推、本地缓存不跨 fork | 冷启动 `ls/find` 快；重复读命中本地 | 缓存容量/淘汰；缓存不能当持久化 |

### 2.1 这些优化解决的是哪类瓶颈

Agent 工作区的典型 IO 不是大文件顺序读，而是 **git/npm/pytest/rg 产生的海量小文件元数据 + 随机写 + 临时文件**。TensorLake 的组合分别打三个点：

- **恢复慢**：块级/对象级懒加载 + 元数据预热，避免启动时整树下载。
- **提交慢**：CDC 去重 + 直传 + 合并租约，避免每次全量上传和多次控制面往返。
- **语义弱**：WAL + 显式快照 + 单写者，避免“后台同步到一半被删”的不可解释状态。

这三点与远程分支方案 §4.9/§4.10 列出的性能/一致性问题是同一组，只是 TensorLake 在平台内把数据面做得更深。

## 3. 与远程分支方案的逐项对比

远程分支方案的核心契约：默认同步 Sidecar（无特权）、本地 `emptyDir`/local PV 做热路径、NFS/S3 做持久化、控制面负责 binding/租约/配额、Mount Sidecar 和 Node Agent 作为性能/规模升级项（[research.md §3–§4](research.md)）。

| 维度 | TensorLake | 远程分支方案 | 判断 |
|---|---|---|---|
| **执行面存储** | VM 块设备，近 SSD；快照保留内存 + 文件系统 | Pod 本地 `emptyDir`/local PV；远端 NFS/S3 | TensorLake 延迟/快照更强；分支可移植、无需改 hypervisor |
| **持久化抽象** | 内容寻址 Artifact Storage；文件/快照/工作区统一为 repo + snapshot | S3 前缀/NFS 子目录 + `manifest.json` | TensorLake 版本/去重更强；分支后端更通用 |
| **数据面** | 预签名直传/直读，64 MiB 分片，CDC 去重，读计划 | Sidecar 同步；支持 manifest 差分、multipart、tar 打包 | TensorLake 更省控制面带宽；分支把复杂度留在 Sidecar |
| **元数据/提交** | WAL 检查点、显式 snapshot、`operation_id`、CAS head | journal（intent→upload→manifest→done）、manifest 最后写 | 两者同构；TensorLake 的版本/重放身份更完整 |
| **快照/分叉** | 块/内存快照 + 文件系统快照 + fork + git 式 promote/rebase | quiesce/commit 后生成 manifest 或后端快照；clone 依赖后端 | 长会话/分支实验 TensorLake 更强；短任务分支足够 |
| **一致性** | 单写者 claim + fencing；快照是显式边界；状态不是屏障 | 单写者租约 + fencing token；last-write-wins；RPO 30s–5min | 分支的 RPO 语义更诚实；可吸收 TensorLake 的 mount-id/request-id |
| **绑定时机** | 平台内 create/attach；mount 能力由宿主代理下发 | 控制面 binding，支持 Pod 创建后绑定 | 池化预热场景分支更强；TensorLake 的 attach 幂等可借鉴 |
| **配额** | pool `disk_mb` + 平台配额（服务端闭源） | 本地硬限 + 控制面预留 + 提交闸门 | 无后端目录配额时分支更强；`disk_mb` 可作为池模板预算参考 |
| **安全** | guest 无平台 token；root-owned socket；短期 repo-scoped 凭证 | Sidecar 持 IRSA/Secret；应用无凭证；路径/租约校验 | 分支方向正确；建议补“宿主代理换短期凭证”这一层 |
| **规模/密度** | 平台管理块存储，宣称单项目 500 万沙箱 | 每 Pod Sidecar；大规模退 Node Agent | 分支 Node Agent 更贴普通 K8s；TensorLake 依赖自建存储 |
| **可移植/运维** | 低：绑定 TensorLake 运行时与存储 | 高：K8s/Docker/Nomad/裸机，后端可插拔 | 分支明显更强 |
| **复杂度** | 高：自建块存储、快照、迁移、制品服务 | 中：Sidecar + 控制面 + 后端适配 | 分支更适合内部平台渐进落地 |

### 3.1 关键差异：数据面归属

远程分支把“本地缓存 + 异步同步”放在 Sidecar，数据面经过 Sidecar 进程；TensorLake 把数据面直接下放到客户端到对象存储的预签名 URL，控制面只发租约/读计划。前者实现简单、后端无关；后者在大文件/多文件/高并发下更省中间层带宽和内存，但要求对象存储支持预签名与分片，且客户端要承担校验、重试、并发限制。

对我们的池化路径，**不需要二选一**：保留 Sidecar/中间层做生命周期与 manifest，数据面可以改成直传/直读。这样既保留 D-5 的“S3 权限由中间层控制”，又拿到 TensorLake 的数据面效率。

### 3.2 关键差异：快照语义

分支的 `commit` 是“把本地工作区同步到远端并写 manifest”，RPO 由周期决定；TensorLake 的 `snapshot` 是“把当前 WAL 物化为不可变版本”，并且明确 `status` 不是屏障、内核 flush 不覆盖应用缓冲区。两者的共同点是：**必须先完成应用层多文件事务，再请求快照**。差别是 TensorLake 把版本 ID、重放 ID、保留策略做成了协议的一部分；分支目前只有 manifest 和 binding journal。

对长会话，建议吸收 TensorLake 的三件事：永久快照 ID、`request-id + mount-id` 重放、`snapshot_class/permanence` 保留语义。对短任务，保留“退出 commit + manifest”即可。

### 3.3 分支比 TensorLake 更适合我们的地方

- **后绑定**：池化 Pod 先创建、后分配工作区；TensorLake 的挂载发生在沙箱 create/attach 语义内，不能直接套到预热 Pod。
- **无特权默认**：TensorLake 的 TLFS 需要 FUSE/FSKit 挂载；分支默认同步 Sidecar 不需要特权，密度和攻击面更友好。
- **无后端配额**：分支的“本地硬限 + 控制面预留 + 提交闸门”不依赖 NFS/S3 目录配额；TensorLake 的配额在平台侧，公开接口只有 pool `disk_mb`。
- **后端可插拔**：分支可接 NFS/JuiceFS/Curvine/local PV；TensorLake 与自有 Artifact Storage 强绑定。

## 4. 对 OpenSandbox 的落地建议

### P0：池化短任务，升级现有 S3 中间件

现状是 lifecycle server 在 create 后 `exec` 跑 `aws s3 sync` 恢复、postStop 回写整树（[S3 中间件 §2.10](research.md)、[wiki](../opensandbox-pooled-session-s3-sync-middleware.md)）。这条路径可行，但每次全树扫描/传输，缺少块级去重、原子提交和可观测性。

建议按 TensorLake 的数据面改造，保持 D-5 不变：

1. **manifest 化**：每个用户前缀维护 `manifest.json`（路径、大小、mtime、内容 ID、块列表）；恢复只拉 manifest 和缺失块，提交先写临时 manifest 再原子 rename/CAS。
2. **FastCDC + SHA-256 分块**：大于阈值（例如 1 MiB）的文件走 CDC，小于阈值整文件单块；块按租户/前缀隔离存储，避免跨租户去重侧信道。
3. **直传/直读**：如果内网对象存储支持预签名，恢复/回写走预签名 URL，中间层只发租约和 manifest；不支持时保留 Sidecar/中间层代理回退。
4. **合并租约**：一次请求返回所有缺失块的目标，减少 S3/控制面往返；容量 503 按 `Retry-After` 重试。
5. **显式提交**：delete 前必须完成一次 commit 并写 manifest；postStop 失败要可观测、可重试，不能把“sync 命令退出”当作持久化成功。
6. **幂等**：commit 带 `operation_id`；丢失响应后用同一 ID 重放；manifest 带版本号，旧版本写入被拒绝。

### P1：长会话/编码 Agent，补本地 overlay 与写者租约

1. **本地 overlay upper + diff/commit**：沿用 OSEP-0013 隔离会话的 bwrap overlay；diff 输出标准 tar.gz + whiteout，commit 用 FD 钉住的纯 Go 原子合并，禁止 symlink 逃逸（与上游 PR #3416 的安全模型一致）。TensorLake 的 overlay/WAL 语义可作为行为参考，但不要引入它的 git 式分支模型。
2. **单写者租约/fencing**：工作区绑定带单调 fencing token；旧 Pod 的 commit 被拒绝；租约过期后才能被新 Pod 接管。分支 §4.7 已有协议，补上“mount-id/request-id”重放身份即可。
3. **WAL 检查点**：本地写先落 journal，周期上传为幂等检查点；崩溃后从最后一个检查点重放。不要把检查点当 commit，commit 必须显式。
4. **懒恢复**：先拉元数据/manifest，文件内容按需读；热子树可 `prefetch`。TensorLake 的“元数据预热 + 读前推 + 已验证缓存”是同一思路。

### P2：规模化与只读数据

1. **节点级共享缓存**：对镜像层、模型、数据集这类不可变、跨用户重复读的内容，用 DART/JuiceFS/Curvine 类节点缓存；对 per-user 可变工作区不要做全局 P2P 缓存（Dragonfly 评估已给出“per-user 工件不回本 + 跨租户暴露”的结论，[wiki](../opensandbox-dragonfly-s3-cache-acceleration-assessment.md)）。
2. **FUSE 挂载 Sidecar**：只有在“大工作区、按需读、完整 POSIX”成为硬需求时才启用；需要 privileged、挂载传播、gVisor/Kata 兼容性验证，默认路径保持无特权同步。
3. **凭证代理**：把长期 AK/SK 从沙箱里拿掉；由宿主代理/中间层换短期预签名 URL 或短期凭证，沙箱只拿最小权限。TensorLake 的 root-owned Unix socket + 短期 exact-filesystem credential 是参考实现（[#897](https://github.com/tensorlakeai/tensorlake/pull/897)）。

### 不建议吸收

| 项 | 原因 |
|---|---|
| 块级 VM 快照 / 整机迁移 | 与 D-4 冲突；普通 K8s 无控制面；池化短任务重建更便宜 |
| 默认 FUSE 挂载 | 每 Pod 特权 Sidecar，密度/攻击面成本高；同步 Sidecar 已覆盖大多数场景 |
| git 式三方合并 / promote/rebase | 短任务不需要；长会话也先用“快照 + 覆盖提交”，避免把版本控制语义引入存储层 |
| 跨租户全局去重 | 内容哈希会泄漏“某内容是否存在”；必须按租户/项目隔离，或使用租户密钥加密 |
| 把后台 sync 当快照 | 与 TensorLake 的“status 不是屏障”相反；必须显式 commit + manifest |

## 5. 验收指标与验证方法

| 指标 | 目标/口径 | 验证方法 |
|---|---|---|
| 恢复延迟 | 100MB / 1GB 工作区 p50/p95；元数据-only 恢复 < 1s | 固定数据集，冷缓存，重复 10 次 |
| 恢复流量 | 实际下载字节 / 逻辑大小；重复恢复接近 0 | S3 访问日志 + manifest 统计 |
| 提交延迟 | 100MB 增量 p50/p95；去重率 | 固定增量集，记录上传块数/字节 |
| S3 请求数 | 每 1000 文件恢复/提交的 GET/PUT/LIST 次数 | 对象存储访问日志 |
| RPO | 周期 commit 间隔；崩溃后丢失窗口 | kill Sidecar / 断网 / 节点 drain |
| 幂等 | 同 `operation_id` 重放不产生新版本 | 注入超时/丢响应 |
| 隔离 | 跨租户不可读、不可探测内容是否存在 | 构造同内容/不同租户用例 |
| 规模 | 单节点 1000 工作区 bind/unbind 无泄漏 | 压测 + 前缀 GC 审计 |
| 安全 | 应用容器无 S3 凭证；预签名 TTL/路径最小化 | 检查 env/secret/进程；URL 作用域测试 |
| 兼容 | gVisor/Kata/普通 runc 下的挂载/同步行为 | 三种 runtime 的 smoke |

## 6. 风险与未验证项

1. **TensorLake 块存储/快照/迁移是闭源能力**：README 的 2.45s SQLite、<1s resume、500 万沙箱都是官方宣称，未在本仓环境复现；本文只把它们当作路线参考。
2. **预签名 URL 的内网兼容性**：MinIO/Ceph RGW/OSS 兼容模式对预签名 PUT、分片、校验头的支持需要逐项验证；不支持时保留中间层代理回退。
3. **小文件放大**：CDC 对大量小文件可能增加 CPU 和请求数；应设置整文件阈值，并优先打包/批量提交。
4. **去重与租户隔离**：内容哈希跨租户可见性是真实风险；按租户前缀隔离，或对块加密后再寻址。
5. **Sidecar 生命周期**：普通 Sidecar 与应用同时收到 SIGTERM，可能提前 commit；优先 native sidecar（K8s 1.29+）或应用 preStop + Sidecar 等待标记；`terminationGracePeriodSeconds` 要覆盖提交时间。
6. **FUSE/Overlay 兼容性**：gVisor/Kata、内核版本、挂载传播、whiteout 提交都需要单独验证；默认路径不要依赖。
7. **许可证**：JuiceFS/Curvine 为 Apache-2.0，但商业落地前仍需核对版本、第三方依赖和支持条款。
8. **决策同步**：如果采用常驻挂载或改变“产物走 S3 中间层”的边界，按 AGENTS.md 先更新 `MEMORY.md` 的 D-5/D-6，再同步 `AGENTS.md` 与 exporter 文档。

## 7. 关联文档

- 本专题主研究：[research.md](research.md)（Sidecar 模式、绑定协议、配额、可靠性、落地路线）
- 原型与许可证清单：[prototypes.md](prototypes.md)
- 远程分支方案参考：[references/sandbox-storage-design-optimization.md](references/sandbox-storage-design-optimization.md)、[references/agent-scenario-fuse-projects.md](references/agent-scenario-fuse-projects.md)
- 现有 S3 中间件：[opensandbox-pooled-session-s3-sync-middleware.md](../opensandbox-pooled-session-s3-sync-middleware.md)、[changes/pooled-session-s3-sync.md](../../changes/pooled-session-s3-sync.md)
- Fast Sandbox 内容寻址制品库与 DART：[docs/architecture/fast-sandbox/storage.md](../../docs/architecture/fast-sandbox/storage.md)
- 节点本地卷暂停/恢复与 S3 归档：[opensandbox-nonpool-node-local-volume-pause-resume.md](../opensandbox-nonpool-node-local-volume-pause-resume.md)
- Dragonfly 对 per-user 工件的判定：[opensandbox-dragonfly-s3-cache-acceleration-assessment.md](../opensandbox-dragonfly-s3-cache-acceleration-assessment.md)
- 业务决策 D-4/D-5/D-6：[MEMORY.md](../../MEMORY.md)
