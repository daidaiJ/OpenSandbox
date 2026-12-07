# Agent 场景文件持久化优化：通用工作区存储 Sidecar 专题研究

> 日期：2026-12-06
> 定位：跨编排平台、跨 Agent 框架的通用方案研究；OpenSandbox、just-bash 仅作为集成样例，不作为方案前提。
> 目标：提炼一个可落地的标准组件：本地存储做缓存、NFS PVC 或 S3 端点做持久化、支持 Pod 创建后绑定映射、通过 Sidecar 实现应用透明。
> 结论先行：默认采用“共享本地卷 + 同步 Sidecar”的无特权方案；需要 POSIX 懒加载或更强本地性能时，升级为“特权挂载 Sidecar + Overlay”；规模很大时可退化为 Node Agent，但控制面协议保持一致。

**阅读路径**：快速结论看 §0、§3、§4.17；原型对比看 §2；组件设计看 §4；落地路线看 §4.15；风险清单看 §4.16。

---

## 0. 摘要

Agent 工作区存储不是一个单纯的“挂一个卷”问题。它同时包含四件事：

1. **工作区生命周期**：创建、绑定、恢复、提交、回收、快照。
2. **本地性能**：大量小文件、git、npm、grep、编译，不能每一步都走远端。
3. **持久化与隔离**：NFS PVC 或 S3 端点保存结果，租户/会话之间不能串数据。
4. **绑定时机**：池化 Pod 是先创建后分配的，卷必须在 Pod 创建后才能映射进去。

调研的 prototypes 各自只覆盖其中一部分：

- just-bash 提供的是 **进程内 VFS**，能路由文件操作，但不提供节点缓存、配额、持久化和绑定控制面。
- JuiceFS、Curvine、Mountpoint S3 CSI、Fluid/Alluxio 提供的是 **文件系统或缓存数据面**，不负责“Pod 后绑定”和“Agent 工作区生命周期”。
- AgentFS/afs 提供 **控制面 + FUSE** 的思路，但性能和规模化不是它们的重点。
- OpenOrange 是 Workers 运行时，和 Agent 工作区文件系统不在一个层面。
- OpenSandbox 现有的 S3 同步中间件已经证明“本地目录 + 异步同步”可行，但它是平台内的一次性实现，不是通用组件。

因此，标准组件应该把“**绑定协议 + 生命周期 + 本地缓存/Overlay + 异步持久化 + 配额与观测**”抽出来，底层存储做成可插拔后端。Sidecar 是默认的透明接入形态：应用容器只看到 `/workspace`，Sidecar 负责远端挂载、恢复、同步和提交。

配额控制不依赖 PVC 子目录 quota：硬限放在本地可写层（项目配额、emptyDir、FUSE 或扫描兜底），租户总量由控制面预留约束，commit 前再做一次提交闸门。这样即使 NFS/S3 只提供普通读写，也能给出可解释的工作区和租户上限。

---

## 1. 问题定义与需求

### 1.1 Agent 工作负载特征

| 特征 | 对存储的含义 |
|---|---|
| 大量小文件 | 元数据操作多，远端 POSIX 延迟会被放大 |
| git / npm / pip / 编译 | 随机写、rename、硬链接、临时文件多 |
| 多轮会话 | 工作区需要跨请求保留，支持恢复和继续 |
| 产物与日志 | 需要持久化，但可以和临时文件区分策略 |
| 并行尝试 / 分支 | 需要快照或 CoW 克隆 |
| 池化 / 弹性 | Pod 先创建，工作区后分配，不能依赖 Pod 创建时挂卷 |
| 多租户 | 配额、凭证隔离、回收必须可靠 |

### 1.2 功能需求

| 编号 | 需求 | 说明 |
|---|---|---|
| F1 | 每会话独立工作区 | 目录级隔离，应用看到普通 POSIX 路径 |
| F2 | 应用透明 | 不改 Agent 镜像、不改业务代码，最多改启动参数 |
| F3 | 本地写性能 | 写入落本地磁盘，不经过远端网络 |
| F4 | NFS/S3 持久化 | 支持 NFS PVC 和 S3 兼容端点，后端可插拔 |
| F5 | Pod 创建后绑定 | 池化 Pod 分配后再映射到具体工作区，不重建 Pod |
| F6 | 恢复与提交 | 启动恢复、周期提交、退出提交，支持崩溃恢复 |
| F7 | 配额与隔离 | 容量、inode、缓存上限；租户/会话不能互相访问 |
| F8 | 快照与克隆 | 支持回滚、分支实验、并行尝试 |
| F9 | 可观测 | 绑定、恢复、同步、提交、配额、错误可观测 |
| F10 | 可回收 | 释放后清理本地和远端，避免数据泄漏 |

### 1.3 非功能需求

| 编号 | 需求 | 说明 |
|---|---|---|
| N1 | 可移植 | Kubernetes、Docker、Nomad、裸机都能用同一套协议 |
| N2 | 默认无特权 | 业务 Pod 和 Sidecar 默认不需要 privileged |
| N3 | 故障可解释 | 明确 RPO/RTO，失败可重试、可降级、可人工恢复 |
| N4 | 后端可替换 | S3、NFS、JuiceFS、Curvine、本地 PV 可切换 |
| N5 | 可规模化 | 单节点支持大量工作区，不受 CSI attach 数量限制 |
| N6 | 许可证可控 | 商业落地前完成依赖许可证评估 |

### 1.4 非目标

- 通用分布式文件系统。
- 多 Pod 同时写同一工作区的强一致文件锁。
- 块存储、数据库存储、备份容灾系统。
- 替代 just-bash 的 VFS；VFS 是客户端，不是持久化层。
- 替代 CSI；CSI/共享文件系统是可选后端。

---

## 2. 原型调研

### 2.1 总览

| 项目 | 层次 | 存储模型 | 本地缓存 | Pod 后绑定 | 可复用点 |
|---|---|---|---|---|---|
| just-bash | Shell / VFS | 内存、真实目录、Overlay、可挂载命名空间 | 内存 CoW | 依赖 PVC subPath，静态 | VFS 接口、`ReadWriteFs`、`MountableFs` |
| JuiceFS | 分布式文件系统 | S3、NFS、file、HDFS、MinIO 等 | 本地磁盘缓存、LRU | 预挂载根 + 子目录/克隆 | 缓存、配额、clone、共享挂载 |
| Curvine | 分布式缓存文件系统 | S3、GCS、Azure、OSS、HDFS | 内存/SSD/HDD 多级 | 预挂载根 + 子目录 | S3-native、多级缓存 |
| Mountpoint S3 CSI | CSI 驱动 | S3 | emptyDir/本地缓存 | Pod 启动时挂载 | 只读/顺序读场景 |
| Fluid + Alluxio | 数据集编排 | S3、NFS、PVC | 多级缓存 | Pod 启动时注入 | 数据集抽象、缓存编排 |
| Nydus / EROFS | 镜像/只读底座 | 镜像仓库、共享存储 | 内核 fscache/page cache | 只读 lower | 只读底座、懒加载 |
| AgentFS / afs | SDK / 控制面 | SQLite、本地、NFS | 有限 | 控制器 + FUSE | 生命周期、控制面思路 |
| OpenOrange | Workers 运行时 | S3 上的 Durable Object SQLite | 无工作区缓存 | 不支持 | 控制面状态存储思路 |
| OpenSandbox S3 同步中间件 | 平台中间件 | S3 + emptyDir | 本地目录 | exec 触发，非声明式 | 同步生命周期、回收策略 |
| Tigris Agent Shell | 进程内 VFS + 对象存储 | S3 | 内存写回 | 无 | 写回缓存 + flush 语义 |

### 2.2 just-bash

just-bash 的 VFS 是 `IFileSystem` 抽象，内置四种实现：

- `InMemoryFs`：纯内存，进程退出即丢。
- `OverlayFs`：只读真实目录 + 内存 CoW，写入不落盘。
- `ReadWriteFs`：直接透传真实目录，构造时给 `root`，所有虚拟路径拼到 root 下，通过 Node.js `fs` 读写。
- `MountableFs`：按路径前缀把多个 `IFileSystem` 拼成一个命名空间。

它能做到“PVC 子路径持久化”的方式，不是 VFS 自己挂 PVC，而是：

1. Kubernetes 先把 PVC 的 `subPath` 挂进容器。
2. `ReadWriteFs({ root: "/workspace" })` 把虚拟根指向这个挂载点。
3. 每次写入通过 Node.js `fs` 直接落到 PVC。

局限：

- `subPath` 在 Pod 创建时固定，运行中不能换；池化场景需要“整卷挂载 + 按会话切 root”。
- `OverlayFs` 不提供回写，不能当持久化层。
- 没有配额、没有提交日志、没有跨节点绑定协议。
- 它是进程内模拟 bash，不是安全边界；不可信代码仍要放在容器/VM 里。

**可复用点**：VFS 接口设计、`ReadWriteFs` 的 root 语义、`MountableFs` 的路径路由。标准组件可以作为它的“后端提供者”，而不是把 VFS 当存储层。

### 2.3 JuiceFS

JuiceFS 是调研项目里最接近“本地缓存 + 对象存储/NFS 持久化”的现成数据面：

- 数据后端支持 S3、MinIO、NFS、file、HDFS、Ceph 等。
- 客户端有本地磁盘缓存（`--cache-dir`、`--cache-size`、LRU），元数据也有缓存。
- 支持目录配额、快照/克隆（clone 是元数据级 CoW）。
- CSI 支持共享 Mount Pod，多个 Pod 复用一个挂载，缓解单节点 attach 上限。
- 当前仓库许可证是 Apache-2.0；商业落地仍建议核对具体版本、第三方依赖和支持条款。

局限：

- CSI 挂载发生在 Pod 启动时，不能把卷“后绑定”到已经运行的 Pod。
- 写入仍然经过 FUSE，虽然有缓存，但不等同于本地 Overlay upper。
- 工作区生命周期、会话绑定、回收策略需要平台自己实现。

**可复用点**：作为 `LowerProvider` / `CommitProvider`，提供共享只读底座、缓存、配额和 clone。

### 2.4 Curvine

Curvine 是 Rust 实现的分布式缓存文件系统，S3-native，支持内存、SSD、HDD 多级缓存，CSI 卷本质是挂载点下的目录。

适合：

- 已经是 S3 标准、希望统一缓存层。
- 需要比 JuiceFS 更轻的 S3 访问路径。

风险：

- 项目较新，生产案例和生态需要验证。
- 不支持 NFS 后端；如果业务标准是 NFS PVC，需要额外适配。
- 同样不解决“Pod 后绑定”和“工作区生命周期”。

**可复用点**：S3 后端的共享缓存数据面，可作为 JuiceFS 的替代实现。

### 2.5 Mountpoint S3 CSI

Mountpoint for S3 的重点是高性能 S3 只读/顺序读，CSI 驱动支持 emptyDir/本地缓存、缓存大小限制。

适合：

- 模型权重、数据集、只读产物。
- 顺序读、大文件、吞吐型负载。

不适合：

- git/npm 这种随机小文件写。
- 需要 POSIX rename、硬链接、追加写的场景。
- 作为 Agent 的可写工作区。

**可复用点**：只读数据集挂载；缓存配置和 S3 端点适配经验。

### 2.6 Fluid + Alluxio

Fluid 提供 Kubernetes 原生的数据集抽象和缓存编排，Alluxio 提供多级缓存。能力完整，但组件重、运维复杂，更适合大数据/AI 训练数据集，而不是每会话一个的小工作区。

**可复用点**：数据集抽象、缓存预热、缓存扩缩容、可观测性设计。

### 2.7 Nydus / EROFS

Nydus 和 EROFS 解决的是“只读底座”的懒加载和镜像分层：

- Nydus 通过用户态/内核态按需加载镜像层。
- EROFS 是内核原生只读文件系统，适合做模板底座。
- 两者都不负责可写层和持久化。

**可复用点**：作为 Overlay 的只读 lower，减少模板拷贝、加快冷启动。

### 2.8 AgentFS / afs

AgentFS 用 SQLite 做文件系统元数据/内容存储，提供 FUSE 挂载和控制器；afs 是更轻的 Kubernetes 控制器 + FUSE 方案。

可借鉴：

- 工作区作为控制面对象管理。
- FUSE 作为透明挂载点。
- 生命周期和回收。

不足：

- 没有面向高并发 Agent 的本地缓存/Overlay 数据面。
- 规模和性能需要大量验证。

### 2.9 OpenOrange

OpenOrange 是 Cloudflare Workers / Durable Objects 的自托管运行时。Durable Object 的 SQLite 状态由 Rivet 管理，最终落在 S3；本地有 SQLite 页缓存，但这是运行时状态缓存，不是 Agent 工作区文件系统。

它和本专题的关系：

- 可以作为控制面/会话状态的存储参考。
- 不能作为工作区 POSIX 存储。
- 它的 “bindings” 是服务绑定，不是 Pod 卷绑定。

### 2.10 OpenSandbox S3 同步中间件

现有实现是在池化沙箱里通过 `exec` 调 `aws s3 sync`：

- create 后把 S3 用户目录同步到本地。
- delete 前把本地目录同步回 S3。
- 依赖 `execd`、`kubectl exec`、`aws s3 sync` 和 S3 凭证。

可借鉴：

- “本地目录 + 异步同步”的可行性。
- 回收策略和清理顺序。
- 池化模式下每会话目录的布局。

不足：

- 不是声明式组件，失败恢复和观测弱。
- 每次 exec 同步，缺少持续同步、配额、提交日志。
- 与 OpenSandbox 绑定，不能直接复用到其他框架。

### 2.11 调研结论

1. **VFS 不是持久化层**。just-bash、Tigris Agent Shell 证明的是“客户端抽象 + 写回缓存”可行，但真正的持久化、配额、绑定必须在更下层。
2. **CSI 解决不了后绑定**。CSI 的 `NodePublishVolume` 发生在 Pod 启动阶段，卷在 Pod 生命周期内固定；池化场景需要 Pod 内代理或节点代理。
3. **共享挂载是规模化的关键**。每节点一个 NFS/JuiceFS/Curvine 挂载 + 工作区子目录，比每 Pod 一个 PVC 更稳。
4. **Sidecar 是最通用的透明接入形态**。共享本地卷 + 同步 Sidecar 不需要特权，能覆盖大多数 Agent 工作区；FUSE/Overlay Sidecar 是性能升级项。
5. **没有单一项目覆盖全链路**。标准组件的价值在于组合：JuiceFS/Curvine 做数据面，NFS/S3 做持久化，Sidecar 做透明接入，控制面做绑定和生命周期。

---

## 3. 设计空间

| 模式 | 应用透明 | 特权 | Pod 后绑定 | 本地缓存 | 可移植性 | 适用场景 |
|---|---|---|---|---|---|---|
| 进程内 VFS | 高（库级） | 无 | 不涉及 | 内存 | 语言绑定 | 嵌入式 Shell、轻量沙箱 |
| CSI 卷 | 高 | 无 | 否 | FUSE/客户端缓存 | Kubernetes | 静态工作区、共享数据集 |
| FUSE 挂载 Sidecar | 高 | 需要 | 是 | FUSE + 本地 upper | 中 | 大工作区、懒加载、POSIX |
| 同步 Sidecar | 高 | 无 | 是 | 本地 emptyDir/PV | 高 | 默认方案，S3/NFS 均可 |
| Node Agent | 高 | 节点级 | 是 | 本地 Overlay | 低（平台相关） | 大规模池化、性能优先 |

### 3.1 为什么默认选同步 Sidecar

同步 Sidecar 的透明性来自一个简单事实：**同一个 Pod 里的容器可以共享一个卷**。

- 应用容器挂 `/workspace`。
- Sidecar 挂同一个 `/workspace`。
- Sidecar 另外挂 NFS PVC 到 `/remote`，或者直接用 S3 SDK。
- 应用只看到本地目录，所有远端操作由 Sidecar 完成。

它不需要：

- 特权容器。
- 挂载传播。
- FUSE。
- 修改应用镜像。
- 修改 Pod 的卷结构（只需在模板里加 Sidecar 和 emptyDir）。

它适合大多数 Coding Agent、数据分析 Agent、文档 Agent：工作区通常几十 MB 到几 GB，启动时恢复、运行时本地写、退出/周期同步，已经足够。

### 3.2 什么时候需要 Mount Sidecar

同步 Sidecar 的短板是：

- 启动要先把数据拉到本地，大工作区恢复慢。
- 本地卷容量受节点限制。
- 不能按需读取远端大文件。
- 删除/重命名语义依赖同步算法，不能做到远端实时 POSIX。

Mount Sidecar 用 FUSE + Overlay 解决：

- lower 是远端只读数据，按需读取。
- upper 是本地可写层，写入本地。
- Sidecar 把合并后的挂载通过共享卷 + `Bidirectional` 传播给应用。
- 应用看到完整 POSIX 语义，读远端懒加载，写本地。

代价：

- Sidecar 需要 privileged（`Bidirectional` 挂载传播和 mount 系统调用）。
- 需要验证 gVisor/Kata、内核版本、FUSE 兼容性。
- 每个 Pod 一个特权 Sidecar，安全面比同步 Sidecar 大。
- 仍然需要 commit 逻辑处理 Overlay whiteout。

### 3.3 什么时候退化为 Node Agent

当单节点工作区数量很大、每 Pod 一个 Sidecar 的资源开销不可接受时，可以把数据面下沉到 DaemonSet：

- 每节点一个共享 NFS/JuiceFS/Curvine 挂载。
- 每工作区一个 Overlay，挂到 Pod 预留的 hostPath 槽位。
- Pod 通过 `HostToContainer` 看到挂载。
- 控制面协议与 Sidecar 模式保持一致。

Node Agent 性能最好、挂载密度最高，但平台相关性强，需要特权 DaemonSet 和 hostPath 槽位。它适合作为同步 Sidecar / Mount Sidecar 之后的规模化演进，而不是第一版。

---

## 4. 推荐标准组件：工作区存储 Sidecar

### 4.1 设计原则

1. **Local-first**：应用写入本地卷，远端只做恢复和提交。
2. **Remote-durable**：NFS PVC 或 S3 端点保存最终状态，定义 RPO。
3. **App-transparent**：应用只看到 `/workspace`，不感知后端。
4. **Sidecar-as-adapter**：Sidecar 负责绑定、恢复、同步、提交、配额、观测。
5. **Control-plane-owns-binding**：绑定决策在控制面，Sidecar 只执行。
6. **Unprivileged by default**：同步模式不需要特权；挂载模式显式开启。
7. **Backend-pluggable**：S3、NFS、JuiceFS、Curvine、本地 PV 可替换。
8. **Idempotent**：bind/commit/unbind 可重试，崩溃后可恢复。

### 4.2 总体架构

```text
控制面
  Workspace Service
    - 工作区元数据（DB）
    - 绑定/租约/fencing
    - 配额、快照、回收策略
    - Sidecar 状态聚合
          ▲ watch / API
          │
业务 Pod
  ┌──────────────────────────────────────────────┐
  │ app container                                │
  │   /workspace  ← 共享 emptyDir / local PV     │
  │                                              │
  │ storage sidecar                              │
  │   /workspace  ← 同一个共享卷                 │
  │   /remote     ← NFS PVC / JuiceFS（可选）    │
  │   S3 SDK      ← 对象存储（可选）             │
  └──────────────────────────────────────────────┘
          │
          ▼
持久化后端
  S3 / NFS / JuiceFS / Curvine / 本地 PV
```

控制面负责“绑定哪个工作区”，Sidecar 负责“把工作区放到 Pod 里”。应用只看到本地目录。

### 4.3 三种运行模式

#### 模式 A：同步 Sidecar（默认）

```yaml
volumes:
  - name: workspace
    emptyDir:
      sizeLimit: 20Gi
  - name: remote
    persistentVolumeClaim:
      claimName: agent-workspace-nfs   # 可选，NFS RWX
containers:
  - name: app
    volumeMounts:
      - name: workspace
        mountPath: /workspace
  - name: storage-sidecar
    image: example/workspace-storage-sidecar:latest
    volumeMounts:
      - name: workspace
        mountPath: /workspace
      - name: remote
        mountPath: /remote
        readOnly: false
```

流程：

1. Sidecar 启动，向控制面注册，等待绑定。
2. 控制面创建 binding，Sidecar 获取工作区 ID、租约、后端配置。
3. Sidecar 从 S3 前缀或 NFS 子目录恢复到 `/workspace`。
4. Sidecar 写 ready 标记，应用/任务执行器开始工作。
5. 应用写本地；Sidecar 周期增量同步到远端。
6. 释放时 Sidecar 执行 commit，清理 `/workspace`，上报 unbound。

特点：

- 无特权、无 FUSE、无挂载传播。
- NFS PVC 由 kubelet 挂到 Sidecar，应用看不到远端。
- S3 通过 Sidecar 的 SDK 访问，应用没有凭证。
- 适合通用 Kubernetes、Docker Compose、Nomad。

#### 模式 B：挂载 Sidecar（性能升级）

```yaml
containers:
  - name: app
    volumeMounts:
      - name: workspace
        mountPath: /workspace
        mountPropagation: HostToContainer
  - name: storage-sidecar
    securityContext:
      privileged: true
    volumeMounts:
      - name: workspace
        mountPath: /workspace
        mountPropagation: Bidirectional
```

流程：

1. Sidecar 挂载远端 lower（NFS/JuiceFS/S3 FUSE）到只读目录。
2. Sidecar 准备本地 upper/work，组装 Overlay。
3. Sidecar 把 Overlay 挂到 `/workspace`，通过 `Bidirectional` 传播给应用。
4. 应用看到完整 POSIX 合并视图；读 lower 懒加载，写 local upper。
5. Sidecar 周期/退出时扫描 upper + whiteout，提交到远端。
6. 释放时卸载、清理、上报。

特点：

- 支持懒加载、大工作区、远端只读数据。
- 写入本地，读远端有缓存。
- 需要 privileged Sidecar；需要验证挂载传播、FUSE、gVisor/Kata。
- 适合对启动时间和工作区大小敏感的场景。

#### 模式 C：Node Agent（规模化）

- DaemonSet 特权代理，每节点一个共享挂载。
- Pod 预留 hostPath 槽位，`mountPropagation: HostToContainer`。
- Agent 在 Pod 分配后把 Overlay 挂到槽位。
- 控制面协议与 A/B 模式一致。
- 适合单节点大量工作区、对 Sidecar 资源开销敏感的平台。

### 4.4 Sidecar 模块

| 模块 | 职责 |
|---|---|
| Binder | 向控制面注册、获取 binding、维护租约和 fencing token |
| Restorer | 从 S3/NFS 恢复工作区；支持全量/增量/懒加载 |
| Syncer | 周期同步、排除规则、并发控制、带宽限制 |
| Committer | 退出/手动提交，manifest 原子写，失败重试 |
| Quota | 本地容量、远端容量、inode、缓存上限 |
| Health | ready 标记、HTTP/gRPC 健康检查、状态文件 |
| Cleaner | 释放后清理本地卷、临时文件、旧 manifest |
| Metrics | Prometheus 指标、结构化日志、事件 |
| Backend Adapter | S3、NFS、JuiceFS、Curvine、本地 PV 的统一接口 |

### 4.5 数据布局

```text
/workspace/                  # 应用可见的本地工作区
  .workspace/                # 保留目录
    status.json              # Sidecar 状态
    manifest.json            # 当前提交清单
    ready                    # ready 标记
  ...用户文件...

/remote/                     # 可选：NFS/JuiceFS 挂载点，仅 Sidecar 可见
  tenants/<tenant>/workspaces/<workspace-id>/
```

约定：

- `.workspace/` 是保留目录，应用不应写入；Sidecar 负责维护。
- `workspace/` 是可写工作区；`datasets/` 是只读数据集，单独挂载，不参与同步。
- 远端前缀按租户/工作区分层，便于配额、清理和审计。
- 本地卷优先使用 emptyDir；需要跨 Pod 重启保留时使用 local PV。
- 本地卷大小通过 `emptyDir.sizeLimit` 或 local PV 容量控制；严格配额需要项目配额或 FUSE。

### 4.6 生命周期与状态机

```text
Pending → Binding → Restoring → Ready → Active → Committing → Unbound → Deleted
              │          │                    │
              └──────────┴────── Error ───────┘
```

| 阶段 | 触发 | 动作 | 输出 |
|---|---|---|---|
| Pending | Pod 启动 | Sidecar 注册、等待绑定 | `status= pending` |
| Binding | 控制面分配工作区 | 获取租约、后端配置、fencing token | `binding-id` |
| Restoring | 绑定成功 | 从 S3/NFS 恢复；或挂载 lower | 文件就绪 |
| Ready | 恢复完成 | 写 ready 标记/健康检查 | 应用可开始 |
| Active | 应用运行 | 周期同步、配额检查、指标上报 | 持续状态 |
| Committing | 释放/手动 | 增量提交、manifest 原子写 | 远端一致 |
| Unbound | 提交完成 | 释放租约、清理本地 | 可重新绑定 |
| Error | 任意阶段失败 | 重试/降级/告警 | 状态和错误码 |

关键时序：

- **静态绑定**：Pod 创建时已知道工作区 ID；init container 先恢复，应用再启动。
- **动态绑定**：池化 Pod 先创建；控制面分配后创建 binding；Sidecar 监听/轮询并恢复；任务执行器等待 ready 后再取任务。
- **释放**：应用停止 → Sidecar commit → 清理 → 控制面标记 unbound → 按策略删除或保留 Pod。

两个容易忽略的顺序问题：

- **应用先于恢复启动**：普通 Sidecar 和应用容器同时启动，应用可能在 restore 完成前就看到空 `/workspace`。静态绑定用 init container 恢复；动态绑定让任务执行器等待 ready 文件/接口；Kubernetes 1.29+ 可用 native sidecar 的 startup probe 延迟应用启动。
- **Sidecar 先于应用退出**：普通 Sidecar 和应用容器同时收到 SIGTERM，Sidecar 可能在应用还在写时就开始 commit。优先使用 native sidecar（应用先退出、Sidecar 后收尾）；旧版本由应用 `preStop` 写 done 标记，Sidecar 等到标记或超时后再 commit；`terminationGracePeriodSeconds` 必须覆盖同步时间。

### 4.7 绑定协议

#### 控制面 API

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/v1/workspaces` | 创建工作区元数据 |
| `POST` | `/v1/bindings` | 绑定工作区到 Pod/节点 |
| `GET` | `/v1/bindings/{id}` | 查询绑定状态 |
| `POST` | `/v1/bindings/{id}/commit` | 手动提交 |
| `DELETE` | `/v1/bindings/{id}` | 提交并解绑 |
| `POST` | `/v1/workspaces/{id}/snapshots` | 创建快照 |
| `POST` | `/v1/snapshots/{id}/clone` | 克隆工作区 |
| `PUT` | `/v1/workspaces/{id}/quota` | 设置配额 |
| `GET` | `/v1/workspaces/{id}/usage` | 查询用量 |

绑定请求：

```json
{
  "workspaceId": "ws-01J...",
  "podUid": "8f3c...",
  "nodeName": "node-12",
  "mode": "sync",
  "backend": {
    "type": "s3",
    "endpoint": "https://s3.example.com",
    "bucket": "agent-workspaces",
    "prefix": "tenants/t1/workspaces/ws-01J..."
  },
  "lease": {
    "ttlSeconds": 60,
    "fencingToken": 42
  }
}
```

绑定响应：

```json
{
  "bindingId": "bind-...",
  "workspaceId": "ws-01J...",
  "mode": "sync",
  "local": {
    "path": "/workspace",
    "capacity": "20Gi"
  },
  "remote": {
    "type": "s3",
    "prefix": "tenants/t1/workspaces/ws-01J..."
  },
  "readyFile": "/workspace/.workspace/ready"
}
```

#### Sidecar 本地 API

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/healthz` | 进程健康 |
| `GET` | `/readyz` | 工作区是否 ready |
| `GET` | `/status` | 当前状态、用量、错误 |
| `POST` | `/commit` | 触发提交 |
| `POST` | `/snapshot` | 触发快照（可选） |
| `POST` | `/unbind` | 提交并释放 |

应用/任务执行器只需要：

- 等待 `/workspace/.workspace/ready` 存在，或轮询 `/readyz`。
- 不需要知道 S3/NFS 凭证。
- 不需要调用 commit；正常退出即可，Sidecar 负责收尾。

#### 租约与幂等

- 一个工作区同时只有一个活跃 binding。
- `fencingToken` 单调递增；旧 Sidecar 的 commit 被拒绝。
- `POST /v1/bindings` 和 `DELETE /v1/bindings/{id}` 幂等。
- Sidecar 重启后按 binding ID 恢复；已 unbound 的 binding 不再恢复。
- commit 使用 journal：`intent → upload → manifest → done`；崩溃后从 intent 继续。

### 4.8 后端适配

#### S3 端点

- 统一 S3 兼容接口；支持 AWS S3、MinIO、Ceph RGW、OSS S3 兼容模式等。
- 每工作区一个前缀：`s3://<bucket>/tenants/<tenant>/workspaces/<workspace-id>/`。
- 恢复：读取 `manifest.json`，并行下载变更文件；支持断点续传。
- 提交：扫描本地工作区，生成 manifest，上传新增/变更，删除远端多余对象，最后原子写 manifest。
- 大文件用 multipart；小文件可打包成 tar/zip 减少请求数。
- 凭证：Sidecar 使用 IRSA/Workload Identity 或独立 Secret；应用容器不挂凭证。
- 一致性：S3 现代实现通常强一致；仍以 manifest 作为提交点，避免依赖列表一致性。
- 可选：版本控制、对象锁、生命周期规则、SSE。

#### NFS PVC

- 推荐 RWX NFSv4.1/4.2；一个共享 PVC 挂到多个 Pod，Sidecar 使用工作区子目录。
- 应用容器只挂本地卷；NFS 卷只挂 Sidecar，避免应用直接承受 NFS 延迟。
- 恢复：`rsync` 或 manifest 对比；提交：`rsync -a --delete` 到远端子目录，或写临时目录后 rename。
- 锁：单写者租约；不要依赖 NFS 文件锁做跨会话互斥。
- 配额：NFS 服务端项目配额；如果服务端不支持，使用 §4.11 的本地硬配额 + 控制面预留 + 提交闸门。
- 性能：NFS 属性缓存、`rsize/wsize`、`nconnect`、本地 Sidecar 顺序同步；大量小文件仍可能慢，适合作为持久化而不是热路径。

#### JuiceFS / Curvine

- 作为 Sidecar 的 `/remote` POSIX 挂载，或作为 lower 数据面。
- 复用它们的缓存、配额、clone；Sidecar 只负责绑定、生命周期和提交编排。
- JuiceFS 当前仓库是 Apache-2.0，Curvine 也是 Apache-2.0；商业落地前仍建议核对版本、第三方依赖和支持条款。
- 适合“已经有共享文件系统，不想自己实现 S3 同步”的团队。

#### 本地 PV

- 需要工作区在 Pod 重启后仍保留时，用 local PV 替代 emptyDir。
- local PV 节点绑定；调度需要亲和性；不适合跨节点迁移。
- 持久化仍建议异步提交到 NFS/S3，local PV 只是本地缓存层。

#### EROFS / Nydus

- 只读底座/数据集，不参与工作区写入。
- 作为 Mount Sidecar 的 lower，减少模板拷贝和冷启动。
- 与同步 Sidecar 组合时，可作为独立的只读卷挂到应用。

### 4.9 性能设计

| 优化点 | 做法 |
|---|---|
| 本地写 | emptyDir/local PV，避免远端 POSIX 热路径 |
| 初始恢复 | 并行下载、按需文件、压缩包、manifest 差分 |
| 周期同步 | 只同步变更文件；批量；并发上传；带宽限制 |
| 小文件 | 打包 tar/zip 或内容寻址块，减少 S3 请求 |
| 大文件 | multipart、断点续传、分块校验 |
| 排除规则 | `node_modules`、`.git/objects`、`__pycache__`、`.cache` 等可配置 |
| 读缓存 | NFS 属性缓存、JuiceFS/Curvine 本地缓存、内核 page cache |
| 懒加载 | Mount Sidecar 的只读 lower，按需读取 |
| Overlay | 本地 upper，copy-up 只影响被修改文件 |
| 观测 | 恢复耗时、同步吞吐、commit 延迟、缓存命中率 |

基准建议：

- `git status` / `git diff` / `git checkout`。
- `npm install` / `pnpm install`。
- `rg` 全仓搜索。
- 1GB 工作区恢复时间。
- 100MB 增量 commit 时间。
- 1000 个工作区同节点绑定/回收。
- 节点宕机后的 RPO。

### 4.10 一致性与可靠性

| 问题 | 设计 |
|---|---|
| 单写者 | 控制面租约 + fencing token；旧绑定拒绝写入 |
| 会话内一致性 | 本地文件系统，read-your-writes |
| 跨会话 | last-write-wins；不提供分布式文件锁 |
| 提交原子性 | manifest 最后写；临时对象/临时目录 + rename |
| 崩溃恢复 | journal + 重试；Sidecar 重启后恢复未完成 commit |
| 节点故障 | 最后一次 commit 后的本地写入丢失；定义 RPO |
| 后端故障 | 本地继续写；同步积压；背压和告警 |
| Pod 驱逐 | 新 Pod 绑定后从最近 commit 恢复 |
| 孤儿数据 | 按 binding/租约 TTL 清理；定期 GC |
| 快照一致性 | 先 quiesce 或 commit，再生成 manifest/快照 |

RPO/RTO 建议：

- 默认异步 commit，RPO 可配置（例如 30s～5min）。
- 关键工作区支持手动/退出同步 commit。
- 节点故障后，新 Pod 绑定并恢复的 RTO 取决于工作区大小和网络。
- 不承诺零丢失，除非使用同步 commit 或远端 POSIX 直写。

### 4.11 配额与安全

#### 配额：无后端目录配额时的控制

目标：**远端没有 per-subdir quota 时，仍然能限制每个工作区和每个租户的用量。** 核心做法是把硬配额放在组件能控制的本地可写层，远端只做逻辑配额和总量核算：

```text
控制面预留（tenant/workspace）
        │
        ▼
本地硬配额（每个工作区）
        │ 应用只能写本地
        ▼
提交闸门（manifest + 租户用量）
        │
        ▼
远端 NFS / S3（不依赖目录配额）
```

##### 1. 本地硬配额

应用只写本地 `/workspace`，所以本地是天然的配额执行点。

| 方式 | 粒度 | 硬/软 | 前提 | 推荐度 |
|---|---|---|---|---|
| `emptyDir.sizeLimit` | Pod 级 | 硬，但超限可能驱逐 Pod | 一个 Pod 同时只服务一个工作区 | 池化单会话场景可用 |
| XFS / Ext4 项目配额 | 目录级 | 硬，写入返回 `EDQUOT` | 节点文件系统开启 `prjquota`；需要节点 Agent 或特权 helper | **首选** |
| btrfs qgroup / ZFS dataset quota | 子卷/数据集级 | 硬 | 节点使用 btrfs/ZFS；需要节点 Agent | 节点文件系统匹配时首选 |
| local PV 容量 | 卷级 | 硬 | 静态容量，动态性差 | 固定工作区 |
| FUSE 配额层 | 文件系统级 | 硬 | Mount Sidecar，FUSE 拦截 write/create | Mount 模式 |
| 回环 ext4 镜像 + quota | 镜像级 | 硬 | 每工作区一个镜像，需要 mount 权限 | 最后手段，重 |
| 周期扫描 + 提交拒绝 | 工作区级 | 软 | 无特权、无项目配额 | 兜底，不保证硬上限 |

按部署形态选择：

| 部署形态 | 推荐本地硬限 | 控制面 | 远端 |
|---|---|---|---|
| 同步 Sidecar，单工作区/Pod | `emptyDir.sizeLimit` | 租户预留 | 提交闸门 |
| 同步 Sidecar，多工作区/Pod | 节点 XFS/Ext4 项目配额 | 租户预留 | 提交闸门 |
| 挂载 Sidecar | FUSE 配额或项目配额 | 租户预留 | 提交闸门/后端配额 |
| Node Agent | 节点项目配额 | 租户预留 | 提交闸门/后端配额 |

落地建议：

- **一个 Pod 一个工作区**：`emptyDir.sizeLimit` 就是事实上的工作区硬上限。它由 kubelet 执行，超限可能触发 Pod 驱逐；Sidecar 要在 80%/90% 预警，但应用不一定收到 `EDQUOT`，严格场景仍建议用项目配额。
- **一个 Pod 多个工作区 / 池化复用**：使用节点本地 XFS/Ext4 项目配额。Sidecar 向节点 Agent 申请 project ID，Agent 设置 `bhard`/`ihard`；应用写入超限时收到 `EDQUOT`，不会驱逐节点。这是没有远端目录配额时最稳的硬控制。
- **节点文件系统不支持项目配额**：优先换 XFS/Ext4 数据盘；不能换时，用 btrfs/ZFS 配额，或 Mount Sidecar 的 FUSE 配额层；都没有就只能做软配额。
- **完全无特权、无项目配额**：只能做“扫描 + 提交闸门 + 告警”的软配额。文档要明确：这种模式不能保证应用在本地写满前被硬阻断。

项目配额的关键点：

- 每个工作区一个 project ID；目录树归属该 ID。
- 设置 block hard limit 和 inode hard limit，分别对应容量和文件数。
- 配额在节点本地文件系统上执行，与 NFS/S3 无关。
- 工作区释放时删除目录、释放 project ID；GC 要清理孤儿 project ID。
- 配额按“逻辑字节”还是“磁盘块”要对用户说清楚；项目配额按块，S3 按对象字节，控制面需要统一换算。

##### 2. 控制面预留

远端没有目录配额时，控制面用“预留”给租户总量兜底：

```text
tenant_usage = tenant_committed_bytes
             + other_active_reserved_bytes
             + snapshot_bytes

bind 允许条件：
  tenant_usage + workspace_quota <= tenant_quota
```

- 每个工作区在 bind 时预留 `workspace_quota`；unbind 后释放。
- 本地硬配额等于 `workspace_quota`，所以单个工作区不可能超过预留。
- 如果所有活跃预留之和不超过租户配额，远端总量就有上限，即使 NFS/S3 不支持目录配额。
- 预留是逻辑上限，不要求实际用满；这会牺牲一些利用率，换取硬边界。需要提高利用率时可以配置 overcommit，但那就退回软配额。
- 工作区删除、快照删除、过期回收都要释放预留；后台 reconciler 定期对账，修正漂移。
- 同一租户多个工作区并发写不同 NFS 子目录时，控制面预留是租户总量的唯一硬边界；NFS 服务端没有配额也能成立。
- 这里的“总量”指逻辑字节/对象数，不含后端副本、版本和元数据开销；需要把这些开销纳入配额时，在换算系数里体现。
- bind/restore 前先读远端 manifest；如果已有数据超过工作区配额，拒绝绑定或进入只读模式，允许扩容/清理后重试。
- 这个保证的前提是工作区写入都经过 Sidecar/Agent；绕过组件的直接 NFS/S3 写入需要后端配额或额外审计。

##### 3. 提交闸门

commit 前做一次逻辑检查，避免把超配额数据写到远端：

- 读取本地 manifest，计算字节数和对象/inode 数。
- 用“替换”而不是“相加”计算新用量：`tenant_committed - workspace_committed + new_manifest`，再加上其他活跃预留和快照，判断是否超过租户配额。
- 超过则返回 `QUOTA_COMMIT_REJECTED`，保留本地数据，不删除、不截断。
- 工作区标记为 `Exceeded`/只读提示；允许用户删除文件、提高配额或导出后重试。
- S3 分片上传的临时对象要计入 staging 配额，失败/超时清理。
- NFS 先写临时目录或版本目录，检查通过后再切换指针；避免半写和超配额数据留在正式目录。
- 快照/克隆要计入租户配额。CoW 克隆按逻辑字节计费，物理块复用作为后端优化，不改变用户配额。

##### 4. 配额模式

```yaml
quota:
  mode: hard-local          # hard-local | hard-end-to-end | soft
  workspace:
    bytes: 10Gi
    inodes: 200000
  tenant:
    bytes: 1Ti
    objects: 1000000
  overcommit: 1.0           # 1.0 = 不超卖；>1 仅用于 soft 模式
  enforcement:
    local: project-quota    # project-quota | emptyDir | fuse | scan
    remote: reservation     # reservation | backend-quota | none
```

| 模式 | 本地 | 远端 | 保证 |
|---|---|---|---|
| `hard-local` | 项目配额/emptyDir/FUSE | 预留 + 提交闸门 | 单工作区硬上限；租户总量由预留约束 |
| `hard-end-to-end` | 项目配额/FUSE | 后端目录配额/桶配额 | 本地和远端都硬 |
| `soft` | 扫描告警 | 提交闸门 | 只保证最终不提交超限数据，不保证本地写不超 |

##### 5. 配额状态与错误

| 状态/错误 | 含义 | 行为 |
|---|---|---|
| `QUOTA_RESERVATION_FAILED` | bind 时租户预留不足 | 拒绝绑定，提示扩容/清理 |
| `QUOTA_EXCEEDED` | 本地写入超过工作区配额 | 返回 `EDQUOT`/`ENOSPC`；应用处理 |
| `QUOTA_COMMIT_REJECTED` | 提交会超过租户/工作区配额 | 保留本地数据，标记超限，允许删除/扩容后重试 |
| `QUOTA_RECONCILE_REQUIRED` | 本地/远端/账本不一致 | 告警并触发对账；不自动删除数据 |
| `Warning` | 用量 ≥ 80% | 事件/指标；Sidecar 可写状态文件 |
| `Exceeded` | 用量 ≥ 100% | 本地硬阻断或只读提示；禁止继续增长 |

原则：配额失败只阻断“继续增长”，不丢已有数据；删除、导出、扩容后可以恢复。

##### 6. 对账与回收

- 每次 bind/commit 更新账本；周期扫描本地和远端 manifest 做对账。
- 对账差异超过阈值（例如 5%）触发事件，人工或自动修正。
- 删除工作区：先删远端数据/快照，再释放预留和 project ID，最后清本地。
- 孤儿工作区：按租约 TTL、最后访问时间、标签清理；清理前确认没有活跃 binding。
- 快照/克隆：单独记账，避免“工作区删了但快照还占配额”。
- 配额变更：扩容立即生效；缩容到当前用量以下时进入 `Shrinking`，阻止新写入，直到用量降到新上限以下。

##### 7. 监控与验证

指标：

- `workspace_quota_limit_bytes`、`workspace_quota_used_bytes`、`workspace_quota_limit_inodes`、`workspace_quota_used_inodes`
- `tenant_quota_limit_bytes`、`tenant_quota_reserved_bytes`、`tenant_quota_committed_bytes`
- `quota_reservation_failures_total`、`quota_commit_rejections_total`
- `quota_reconcile_drift_bytes`、`quota_scan_duration_seconds`

验证用例：

- 本地写满工作区配额，应用收到 `EDQUOT`/`ENOSPC`。
- 远端 NFS/S3 没有目录配额时，租户预留仍能阻止超量绑定。
- commit 超过租户配额被拒绝，本地数据保留。
- 删除文件/工作区后，预留和配额正确释放。
- 多工作区并发写、节点重启、Sidecar 崩溃后对账正确。
- 快照/克隆计入配额，删除后释放。
- 无特权、无项目配额时，软配额能阻止超量提交并明确告警。

#### 安全基线

- 同步 Sidecar 默认无特权；应用容器无特权。
- 凭证只在 Sidecar；应用容器不挂 S3 Secret。
- NFS 卷只挂 Sidecar；应用只看到本地卷。
- 应用和 Sidecar 共享卷时统一 UID/GID（`fsGroup` 或 init container），避免权限不一致。
- Sidecar 本地 API 使用 Unix socket 或 localhost + token；不暴露到 Pod 外。
- 路径校验：只允许工作区根下的路径；禁止 `..`、符号链接逃逸、硬链接跨租户。
- 清理：unbind 后删除本地工作区；远端按保留策略删除或归档。
- 审计：记录 bind/unbind/commit/delete 的操作者、工作区、结果。
- Mount Sidecar 特权模式：限制镜像、RBAC、seccomp、capabilities；只挂载工作区所需路径；优先在可信平台使用。
- gVisor/Kata：验证挂载传播、FUSE、emptyDir、NFS 兼容性；不支持时退回同步 Sidecar。

### 4.12 可观测性与 SLO

指标：

- `workspace_bind_total`、`workspace_bind_duration_seconds`、`workspace_bind_errors_total`
- `workspace_restore_bytes_total`、`workspace_restore_duration_seconds`
- `workspace_sync_bytes_total`、`workspace_sync_duration_seconds`、`workspace_sync_errors_total`
- `workspace_commit_bytes_total`、`workspace_commit_duration_seconds`、`workspace_commit_errors_total`
- `workspace_local_usage_bytes`、`workspace_remote_usage_bytes`、`workspace_inode_usage`
- `workspace_ready_duration_seconds`、`workspace_dirty_bytes`
- `workspace_gc_total`、`workspace_orphan_total`

日志/事件：

- 结构化日志，带 `workspace_id`、`binding_id`、`tenant`、`backend`。
- Kubernetes Event：BindFailed、RestoreFailed、CommitFailed、QuotaExceeded、Unbound。

SLO 示例（需按业务实测校准）：

- 热绑定 p99 < 1s；冷绑定 p99 < 5s。
- 100MB 工作区恢复 < 10s（取决于网络）。
- 异步 commit RPO ≤ 30s。
- commit 成功率 > 99.9%。
- 单节点 1000+ 工作区（同步模式取决于本地卷和 Sidecar 资源）。
- 释放后跨会话数据残留为 0。

### 4.13 标准配置

Sidecar 配置示例：

```yaml
apiVersion: storage.agents.io/v1alpha1
kind: WorkspaceStorageConfig
metadata:
  name: default
spec:
  mode: sync                 # sync | mount
  backend:
    type: s3                 # s3 | nfs | juicefs | curvine | local-pv
    endpoint: https://s3.example.com
    bucket: agent-workspaces
  local:
    path: /workspace
    capacity: 20Gi
    volumeType: emptyDir     # emptyDir | local-pv
  sync:
    interval: 30s
    exclude:
      - node_modules
      - .git/objects
      - __pycache__
      - .cache
    concurrency: 8
    bandwidthLimit: 200Mi
  commit:
    onUnbind: true
    mode: async              # async | sync
  quota:
    mode: hard-local          # hard-local | hard-end-to-end | soft
    workspace:
      bytes: 10Gi
      inodes: 200000
    tenant:
      bytes: 1Ti
    enforcement:
      local: project-quota    # project-quota | emptyDir | fuse | scan
      remote: reservation     # reservation | backend-quota | none
```

Pod 注解：

```yaml
metadata:
  annotations:
    workspace.storage.io/inject: "true"
    workspace.storage.io/workspace-id: "ws-01J..."
    workspace.storage.io/mode: "sync"
    workspace.storage.io/ready-file: "/workspace/.workspace/ready"
```

状态示例：

```json
{
  "workspaceId": "ws-01J...",
  "bindingId": "bind-...",
  "state": "Ready",
  "mode": "sync",
  "local": { "path": "/workspace", "usedBytes": 104857600 },
  "remote": { "type": "s3", "prefix": "tenants/t1/workspaces/ws-01J..." },
  "lastCommit": "2026-12-06T10:00:00Z",
  "lastError": null
}
```

错误码：

- `WORKSPACE_NOT_FOUND`
- `BIND_CONFLICT`
- `LEASE_EXPIRED`
- `RESTORE_FAILED`
- `COMMIT_FAILED`
- `QUOTA_EXCEEDED`
- `BACKEND_UNAVAILABLE`
- `NOT_READY`
- `CLEANUP_FAILED`

### 4.14 部署与集成

#### Kubernetes

- **注入方式**：
  - Mutating webhook 根据注解注入 Sidecar 和共享卷。
  - 或在平台模板/Helm chart 中显式声明 Sidecar。
  - 或在 Pool/Deployment 模板中统一加 Sidecar。
- **注入边界**：
  - 采用 opt-in 注解，避免影响已有 `/workspace` 挂载或不需要持久化的 Pod。
  - 如果应用已经定义 `/workspace`，注入器应跳过并报事件，不能静默覆盖。
  - 共享卷的 UID/GID 用 `fsGroup` 或 init container 统一，避免应用写权限失败。
- **启动顺序**：
  - 静态绑定：init container `restore` 完成后，应用启动；普通 Sidecar 做周期同步。
  - 动态绑定：Sidecar 先启动并等待 binding；任务执行器等待 ready；应用容器可以启动，但不取任务。
  - Kubernetes 1.29+ 可用 native sidecar（`restartPolicy: Always` 的 init container）配合 startup probe；旧版本用 init + sidecar 更稳。
- **卷**：
  - `workspace`：emptyDir 或 local PV。
  - `remote`：NFS RWX PVC（仅 Sidecar 挂载）或 JuiceFS/Curvine PVC。
- **回收**：
  - Pod 删除前 `preStop` 调用 commit；设置足够的 `terminationGracePeriodSeconds`。
  - 池化 `Restart/Noop` 策略下，必须显式 unbind 和清空本地卷，不能依赖容器重启。

#### Docker / Compose

- 两个容器共享 named volume 或 bind mount。
- Sidecar 读取环境变量/配置文件，调用控制面或本地后端。
- 应用只挂 `/workspace`。
- 适合本地开发、单机 Agent。

#### Nomad

- 一个 task group 内两个 task 共享 `emptyDir`/host volume。
- Sidecar 使用同样的配置和 API。
- 生命周期 hook 调用 commit。

#### 裸机 / 进程模式

- Sidecar 作为独立进程，应用和 Sidecar 共享本地目录。
- 控制面通过本地 socket 或 HTTP 调用。
- 适合边缘、单机 Agent、CI Runner。

#### OpenSandbox 示例

- Pool 模板加入 Sidecar 和 `workspace` emptyDir。
- 池化 create 分配 Pod 后，Lifecycle Server 创建 binding；Sidecar 恢复并写 ready。
- Sandbox 内的 task executor 等待 ready 后执行命令。
- delete 时调用 unbind，Sidecar commit；替代或补充现有 `aws s3 sync`。
- 需要验证 `execd` 与 Sidecar 的启动顺序、回收策略和凭证注入。

#### just-bash 示例

```ts
const fs = new ReadWriteFs({ root: "/workspace" });
const bash = new Bash({ fs, cwd: "/workspace" });
```

- just-bash 只负责 Shell/VFS，持久化由 Sidecar 完成。
- 需要多个视图时用 `MountableFs`：`/workspace` 可写，`/datasets` 只读。
- 如果 just-bash 跑在 Sidecar 外，确保 `/workspace` 已 ready。

#### 其他 Agent 框架

- OpenHands、LangChain、AutoGen、SWE-agent 等只需要一个可写 `/workspace`。
- 通过环境变量 `WORKSPACE=/workspace` 或配置项指向即可。
- 不需要 SDK 侵入；需要等待 ready 的执行器加一个文件/HTTP 检查。

### 4.15 落地路线

#### Phase 1：同步 Sidecar + S3（MVP）

- 共享 emptyDir + Sidecar + S3 前缀。
- 静态绑定：init container 恢复；Sidecar 周期同步 + 退出 commit。
- 动态绑定：Sidecar 轮询 binding；应用等待 ready。
- 配额：emptyDir sizeLimit + Sidecar 软配额告警。
- 指标：bind/restore/sync/commit/错误。
- 验证：Coding Agent 的 git/npm/rg；节点故障 RPO；回收无残留。

#### Phase 2：NFS + 配额 + 快照

- NFS RWX PVC 挂 Sidecar；本地 emptyDir 热路径。
- 本地 PV + 项目配额；严格容量限制。
- 快照/克隆：S3 版本前缀或 NFS 快照；JuiceFS clone。
- 多租户凭证和审计。
- 池化动态绑定和任务执行器 ready 协议。

#### Phase 3：Mount Sidecar + Overlay

- 特权 Sidecar；FUSE/Overlay；`Bidirectional` 挂载传播。
- 懒加载只读 lower；本地 upper；whiteout commit。
- EROFS/Nydus 底座。
- 验证 gVisor/Kata；安全加固。

#### Phase 4：Node Agent（可选）

- 每节点共享挂载；hostPath 槽位；Overlay 管理。
- 控制面协议不变；Sidecar 可退化为轻量客户端。
- 适合大规模池化和高密度工作区。

#### 验收标准

- 应用镜像零修改，最多改启动参数。
- 绑定/恢复/提交全链路幂等，可重试。
- 节点宕机后 RPO 符合配置，恢复流程可演练。
- 配额生效，超限不拖垮节点。
- 释放后本地和远端无跨会话残留。
- 关键指标可观测，告警可定位。
- 许可证和依赖完成评审。

### 4.16 风险与开放问题

| 风险 | 说明 | 应对 |
|---|---|---|
| Sidecar 挂载传播 | `Bidirectional` 需要特权；gVisor/Kata 可能不支持 | 默认同步模式；Mount 模式做兼容性矩阵 |
| 本地卷 RPO | 节点宕机丢失最后一次 commit 后的写入 | 周期 commit、关键工作区同步 commit、local PV |
| S3 小文件性能 | 大量小文件上传慢 | 打包、并发、manifest 差分、内容寻址 |
| NFS 延迟/锁 | 远端 POSIX 不适合热路径 | 本地写 + 异步同步；不依赖 NFS 锁 |
| 配额 | 远端无目录配额；`emptyDir` 超限会驱逐 Pod | 本地项目配额/FUSE 硬限 + 控制面预留 + 提交闸门；软配额模式明确告警 |
| 许可证 | 组件多为 Apache-2.0，但版本和第三方依赖需逐一核对 | 商业落地前完成许可证清单和法务评审 |
| 元数据规模 | 百万级工作区不能都放 CRD/etcd | 工作区记录放 DB；CRD 只承载活跃 binding |
| 多写者 | 同一工作区被两个 Pod 绑定 | 租约 + fencing token；控制面拒绝 |
| 快照一致性 | 运行中快照可能半写 | quiesce/commit 后快照；或文件系统快照 |
| 回收泄漏 | Restart/Noop 策略残留 | 强制 unbind、清本地卷、审计 |
| Sidecar 资源开销 | 每 Pod 一个 Sidecar | 限制资源；大规模用 Node Agent |
| 数据加密 | 本地/远端敏感数据 | 磁盘加密、S3 SSE、NFS 安全导出、清理策略 |

### 4.17 结论

标准组件可以定义为：

> 一个以 Sidecar 为默认接入形态的工作区存储层：应用只看到本地 `/workspace`；Sidecar 负责从 NFS PVC 或 S3 端点恢复、周期同步、退出提交；控制面负责工作区元数据、租约、绑定和配额；同一套协议支持同步 Sidecar、挂载 Sidecar 和 Node Agent 三种数据面。

它的关键在于把以下契约固定下来，JuiceFS、S3、NFS 只是后端实现选择：

1. 工作区是目录级隔离，卷按节点/租户共享。
2. 绑定是控制面协议，支持 Pod 创建后映射。
3. 本地卷是热路径，远端是持久化，二者解耦。
4. Sidecar 是透明适配层，默认无特权。
5. 后端可插拔，S3/NFS/JuiceFS/Curvine 都能接入。
6. 生命周期、配额、回收、观测是组件的一部分，不是附属脚本。
7. 配额不依赖后端目录配额：本地硬限 + 控制面预留 + 提交闸门，后端只有普通 NFS/S3 读写也能成立。

按这个边界落地，组件可以服务 OpenSandbox、just-bash，也可以服务其他 Agent 框架和编排平台，而不绑定任何一个原型。

---

## 5. 参考资料

- just-bash README 与 `ReadWriteFs` / `MountableFs` 源码：<https://github.com/vercel-labs/just-bash>
- just-bash OpenFS 适配：<https://github.com/jeffchuber/just-bash-openfs>
- Tigris Agent Shell（写回缓存 + flush）：<https://www.tigrisdata.com/docs/ai/agent-shell/>
- JuiceFS 文档（缓存、NFS 后端、配额、clone、CSI 共享挂载）：<https://juicefs.com/docs/community/>
- JuiceFS CSI Driver：<https://juicefs.com/docs/csi/>
- Curvine：<https://github.com/CurvineIO/curvine>
- Mountpoint for Amazon S3：<https://github.com/awslabs/mountpoint-s3>
- Mountpoint S3 CSI Driver：<https://github.com/awslabs/mountpoint-s3-csi-driver>
- Fluid：<https://github.com/fluid-cloudnative/fluid>
- Nydus：<https://github.com/dragonflyoss/nydus>
- EROFS：<https://erofs.docs.kernel.org/>
- AgentFS：<https://github.com/tursodatabase/agentfs>
- afs：<https://github.com/neutree-ai/afs>
- OpenOrange：<https://github.com/rivet-dev/open-orange>
- Kubernetes Volumes / subPath / mount propagation：<https://kubernetes.io/docs/concepts/storage/volumes/>
- 本仓库相关研究：
  - `wiki/opensandbox-pool-mode-volumes-and-storage-practice.md`
  - `wiki/opensandbox-pooled-session-s3-sync-middleware.md`
  - `wiki/opensandbox-dragonfly-s3-cache-acceleration-assessment.md`
  - `wiki/opensandbox-shared-storage-interpreter-minimal-image.md`
- 本专题随附材料：
  - [原型与提交清单](prototypes.md)
  - [Agent 场景 FUSE 开源项目推荐](references/agent-scenario-fuse-projects.md)
  - [沙箱存储设计优化](references/sandbox-storage-design-optimization.md)
  - [TensorLake 沙箱存储栈拆解与 Sidecar 方案对比](tensorlake-storage-stack-analysis.md)
