---
name: smolvm-libkrun-runtime-feasibility
description: smolvm（libkrun microVM）接入 OpenSandbox 的可行性分析：接入点、网络/execd 断点、内存共享机制拆解、与 fsb/Kata/gVisor 选型对照、spike 清单
type: project
---

# smolvm（libkrun）作为 OpenSandbox 沙箱运行时的可行性分析

> 调研日期：2026-10-15
> 背景：评估 [smol-machines/smolvm](https://github.com/smol-machines/smolvm)（基于 libkrun 的 microVM 运行时）能否作为 OpenSandbox 的一类沙箱运行时，以及接入成本、密度收益与阻塞点。
> 数据源：smolvm `main` 分支 README + `docs/`（kubernetes.md、branching.md、limitations.md、pause-resume.md、incremental-checkpoints.md、smolfile.md、security-model.md、mac-to-linux.md）；OpenSandbox 仓库源码逐行核对。
> **本文所有结论中，凡标注「待实测」的均为机制存在性判断，不含性能数字，不得直接引用官网口径做容量决策。**

## 一、结论速览

1. **可以支持，且存在低成本路径**：smolvm 官方发布物自带 **containerd shim v2 + `RuntimeClass`**，与 Kata 完全同一个接入点。OpenSandbox 的 `[secure_runtime]` 翻译层已经具备「类型 → RuntimeClass 名 → 注入 pod」的完整链路，L1 接入只需加一个枚举 + 一条映射 + 文档，**不改控制面架构**。
2. **Docker runtime 路径走不通**：containerd shim v2 不是 OCI CLI 运行时，`docker --runtime` 用不了。smolvm 只能落在 `runtime.type = "kubernetes"`，与 firecracker 现状一致（已有 config 校验先例）。
3. **真正的工程量不在"接进来"，而在三个断点**：① CNI/netns（VM 是否接进 pod 网络命名空间，决定整条数据面是否可用，**是/否级问题**）；② execd 注入（initContainer emptyDir → virtiofs 目录挂载，smolvm 不支持单文件挂载）；③ egress 语义冲突（smolvm 自带 host allowlist，与 OpenSandbox egress/NetworkPolicy 必须二选一做真源）。
4. **内存共享确实存在，但只有一种是跨 VM 共享 RAM**：live branch 的 **copy-on-write 页共享**（官方明确"a deep tree of branches pays for its changes, not for a copy of RAM at every level"）。此外 virtiofs **DAX** 是 host↔guest 页共享，**balloon** 是弹性回收（不是共享），checkpoint store 是磁盘态压缩块去重。**没有 KSM，没有 UFFD 惰性装载证据。**
5. **balloon 的密度收益会被 K8s 调度器吃掉**：本仓池化路径在缺省 `resource_requests` 时**用 limits 当 requests**，K8s 按 requests 记账绑核，因此"超卖几乎不付费"在标准调度下收益归零——要吃到必须先动 requests/limits 策略，属容量治理决策而非 runtime 决策。
6. **branch 与共享只读数据（DAX）互斥**：checkpoint 捕获**拒绝存在活跃 virtiofs DAX 映射**的机器。"挂大模型 + 要 pause/分叉"两个需求必须按机器类型二选一。
7. **总体判断**：机制层面对我们有真实增量价值（活体 CoW 扇出 + 免 golden image 构建 + 原生 pause/resume），但**上游依赖不成熟、单点维护、内网需自主 fork 分发**。建议先做两天 spike，(a) 为是/否级门禁；不成立则要走 fsb 同构的新 `SandboxService` 后端（OSEP 立项级工作量），不建议直接投入。

## 二、smolvm 事实基线

| 维度 | 事实 | 出处 |
|---|---|---|
| 定位 | "Branchable microVMs for AI agents"，可嵌入的 microVM 管理器 | README |
| VMM / guest kernel | **libkrun** 作 VMM，**libkrunfw** 提供 guest kernel | README「How It Works」 |
| 镜像 | **OCI 格式直接引导，无需转换**；支持 Docker Hub/ghcr/本地 `docker save \| --image -` | README |
| 形态 | **无 daemon**；CLI + library + Node/Python/Rust SDK；另有本地 HTTP API（`smolvm serve`） | README / docs/local-api |
| 启动 | <200ms（Kata ~500ms、Firecracker <125ms、容器 ~100ms） | README 对比表 |
| 默认资源 | 4 vCPU / 8 GiB，`--cpus` / `--mem` 覆盖；内存经 **virtio-balloon 弹性**，空闲 vCPU 在 hypervisor 侧睡眠 | README / smolfile |
| 网络 | **默认关闭**；`--net` 开启；`--allow-host` / `--allow-host-pattern` / `--allow-cidr` 白名单，且**运行中可 `machine update` 改**；`block_private` / `allow_private` | README / smolfile |
| 网络后端 | 默认后端（TSI）**不带网卡仿真：guest 内无 `eth0`、`ping` 报 Network unreachable**；需 `--net-backend virtio-net` 才有真实接口、独立地址、ICMP | docs/limitations.md |
| 分叉 | `machine start --branchable` → `machine branch`（活体 CoW 子 VM）、`--count/--parallel` 批量、`--freeze-source`、`smolvm-branch-ready`/`smolvm-worker-ready` 握手 | docs/branching.md |
| 快照 | `machine checkpoint`（捕获 RAM+CPU+磁盘）、增量 store、checkpoint-log 历史、跨代 rewind；`machine pause/resume`；node API `POST /api/v1/machines/{name}/pause` | docs/incremental-checkpoints.md、pause-resume.md |
| 平台 | Linux x86_64/aarch64 需 `/dev/kvm`；macOS 需 HVF entitlements；Windows 需 WHP | README 平台表 |
| 产物 | `.smolmachine` / `pack create/push`（可推 OCI registry）、自包含可执行文件 | README |
| 许可 / 成熟度 | Apache-2.0，单一核心作者（@Binsquare），无 release 签名与 provenance 认证，install.sh 在校验文件下载不到时**放行安装** | LICENSE / docs/security-model.md |

### 已知限制（引自 docs/limitations.md，直接影响我们的设计）

- 网络默认后端不仿真网卡，guest 无 `eth0`、ICMP 不可用。
- **卷挂载只支持目录，不支持单文件**。
- virtio-net 每台机器默认**最多 512 条并发 TCP relay 连接**（`SMOLVM_TCP_RELAY_CAPACITY` 可调 1–4096，受 host relay 线程数约束）；TSI 不走该表。
- checkpoint 捕获**拒绝存在活跃 virtiofs DAX 映射**的机器。
- portable checkpoint 约束：≤16 vCPU、无 GPU、无 host mount，**不能跨 CPU 架构**。
- 无 GPU 以外的能力差异；Windows 分支需 `--freeze-source`。

## 三、OpenSandbox 侧接入点

### 3.1 现有 runtime 抽象（决定了只有两种正确接法）

| 位置 | 作用 |
|---|---|
| [services/sandbox_service.py:42](../server/opensandbox_server/services/sandbox_service.py#L42) | `SandboxService` ABC：生命周期/端点/诊断契约，pause/resume 在 [:171-194](../server/opensandbox_server/services/sandbox_service.py#L171) |
| [services/factory.py:59-77](../server/opensandbox_server/services/factory.py#L59) | runtime 注册表（docker/kubernetes）；K8s 时组合 fsb |
| [services/composite_service.py:41-52](../server/opensandbox_server/services/composite_service.py#L41) | 按 sandbox ID 前缀分派后端的组合层 |
| [services/runtime_resolver.py:50-127](../server/opensandbox_server/services/runtime_resolver.py#L50) | `SecureRuntimeResolver`：gvisor/kata/firecracker → Docker OCI runtime 名 / K8s RuntimeClass 名 |
| [services/runtime_resolver.py:130-253](../server/opensandbox_server/services/runtime_resolver.py#L130) | 启动期 fail-fast 校验 runtime/RuntimeClass 是否存在（`read_runtime_class` 见 [client.py:543](../server/opensandbox_server/services/k8s/client.py#L543)） |
| [config.py:1232-1282](../server/opensandbox_server/config.py#L1232) | `SecureRuntimeConfig`，`type` 是**闭合 Literal**：`"" | gvisor | kata | firecracker` |
| [config.py:1599-1600](../server/opensandbox_server/config.py#L1599) | firecracker 与 `runtime.type=docker` 互斥的既有校验先例 |
| [services/k8s/batchsandbox_provider.py:257-258](../server/opensandbox_server/services/k8s/batchsandbox_provider.py#L257) | 把 RuntimeClass 写进 pod（agent-sandbox 侧同逻辑 [:352-353](../server/opensandbox_server/services/k8s/agent_sandbox_provider.py#L352)） |

### 3.2 L1 — RuntimeClass 复用（改动最小）

smolvm 官方 K8s 接入方式（docs/kubernetes.md）：每个需要跑 microVM pod 的节点执行 `./kubernetes/install-k8s-runtime.sh` → 重启 containerd → `kubectl label node <n> smolvm-runtime=true` → apply `runtimeclass.yaml`，之后任意 pod 用 `runtimeClassName: smolvm` 即跑成独立 microVM（`kubectl logs` 能看到 guest 自己的内核，证明确实是 VM）。

对应到 OpenSandbox 只需：

1. `SecureRuntimeConfig.type` 增加 `"smolvm"`（或 `"krun"`）枚举 —— [config.py:1233](../server/opensandbox_server/config.py#L1233)；
2. `DEFAULT_K8S_RUNTIME_CLASSES` 增加映射 —— [runtime_resolver.py:56-60](../server/opensandbox_server/services/runtime_resolver.py#L56)；
3. 加一条与 docker 模式互斥的校验（照 firecracker 抄）—— [config.py:1599](../server/opensandbox_server/config.py#L1599)；
4. `docs/guides/secure-container.md` 增加一节 + Helm values 样例。

**代码量级：不到 20 行。** 但前提是 §3.3 的三个断点成立，否则 L1 只是"pod 起得来、平台用不了"。

### 3.3 L2 — 三个必须验证的断点

#### 断点 ①：CNI / netns（是/否级，决定 L1 还是 L3）

OpenSandbox 的整条数据面建立在「pod 有 CNI 分配的 IP，流量经过 pod netns」之上：

- ingress gateway 以 pod IP + 端口解析端点（`get_endpoint`，[sandbox_service.py:350-375](../server/opensandbox_server/services/sandbox_service.py#L350)）；
- egress sidecar 与沙箱共享 netns，靠 iptables NAT 做 DNS 重定向与 FQDN 白名单；
- 池化模式选 K8s NetworkPolicy 而非 egress sidecar 的既有决策（见 `opensandbox-k8s-networkpolicy-vs-egress-sidecar.md`）也依赖 pod 级 IP 身份。

smolvm 默认 TSI 后端**连 `eth0` 都没有**。Kata 之所以能无缝接进 K8s，是因为它的 shim 会把 VM 的 virtio-net **tap 设备接进 pod netns**，CNI 规则照样生效。smolvm 的 shim 是否做同样的事，`docs/kubernetes.md` 只字未提网络语义。

**验证方法（半小时内可出结论）**：跑一个 `runtimeClassName: smolvm` 的 pod，在 guest 内 `ip a` 看是否拿到 CNI 分配的 PodCIDR 地址；在 host 上对该 pod netns 抓包；再让另一 pod 直接访问该 IP 验证入站。
**若不成立** → L1 废，NetworkPolicy/egress/ingress 三者同时失效，只能走 L3 自研后端。

#### 断点 ②：execd 注入与卷语义

现有 K8s 路径靠 initContainer 把 execd 写进 `opensandbox-bin` 卷、主容器挂到 `/opt/opensandbox`：

- initContainer 构建：[provider_common.py:150-163](../server/opensandbox_server/services/k8s/provider_common.py#L150)
- 主容器挂载与环境变量 `EXECD=/opt/opensandbox/execd`：[provider_common.py:178, 193-198](../server/opensandbox_server/services/k8s/provider_common.py#L193)

进 VM 后该 emptyDir 需经 virtiofs/9p 呈现。风险点：

- smolvm **只支持目录挂载，不支持单文件挂载**，而 volume 层存在 `subPath` 与 hostPath 用法 —— [volume_helper.py:83-117](../server/opensandbox_server/services/k8s/volume_helper.py#L83)
- `hostPath` 路径白名单校验（[kubernetes_service.py:1081](../server/opensandbox_server/services/k8s/kubernetes_service.py#L1081)）在 VM 语义下是否仍按 host 路径解释。
- 隔离会话（bwrap）需要 `SYS_ADMIN`（[provider_common.py:205-209](../server/opensandbox_server/services/k8s/provider_common.py#L205)）——在 guest 内核里是否可给。
- 池化模式 task-executor 与 execd 的目录约定同批验证。

**验证方法**：一个最小 pod 同时挂 emptyDir + hostPath + subPath 单文件，确认哪些能进 guest。**隔离会话（bwrap）在 microVM 下预期不可用**（guest 内核非宿主内核，capability 语义不同），需明确降级路径。

#### 断点 ③：egress 语义真源

smolvm 自带 per-VM host allowlist 且可运行时修改；OpenSandbox 也有 `network_policy` + policy proxy。**两套策略同时生效等于双真源**，必须二选一：

- **方案 A（推荐，改动小）**：关掉 smolvm 的 allowlist（`--net` 不带 `--allow-host`），完全交给 K8s NetworkPolicy / egress sidecar。前提是断点 ① 成立。
- **方案 B（有诱惑力但耦合深）**：把 `NetworkPolicy` 映射到 `machine update --allow-host/--allow-cidr`，policy proxy 的 PATCH/DELETE 语义（[oseps/0007:340-358](../oseps/0007-fast-sandbox-runtime-support.md#L340)）天然对得上 smolvm 的运行时增删白名单。**代价**：这要求控制面能直达 per-VM API，即走 L3；且 smolvm 的 FQDN 语义（`--allow-host` 含子域、pattern 仅子域、learned address 回收）与 [egress 的 DNS 代理语义] 不保证一致，`defaultAction`/deny-first 也无法直接映射。
- 无论 A/B，都要照 gVisor 的先例加一条启动期不兼容告警 —— [runtime_resolver.py:255-262](../server/opensandbox_server/services/runtime_resolver.py#L255)。

### 3.4 L3 — smolvm 原生后端（fsb 同构，OSEP 立项级）

若断点 ① 不成立，唯一出路是像 `FastSandboxService` 那样新增一个 `SandboxService` 实现、在 composite 层按 ID 前缀分派（[factory.py:59-77](../server/opensandbox_server/services/factory.py#L59)、[composite_service.py:41-52](../server/opensandbox_server/services/composite_service.py#L41)）。OSEP-0007 已论证过 `WorkloadProvider` ABC 装不下独立控制面，只能新增 `SandboxService`（[oseps/0007:97](../oseps/0007-fast-sandbox-runtime-support.md#L97)、[:84](../oseps/0007-fast-sandbox-runtime-support.md#L84)）。

这条路的形态大致是：per-node `smolvm serve`（或自研 node agent）+ server 直连其 HTTP API + 我们自己的 rootfs/镜像分发。它能解锁 RuntimeClass 路径拿不到的东西：

- `pause`/`resume` 直接对上 [sandbox_service.py:171-194](../server/opensandbox_server/services/sandbox_service.py#L171)（fsb 明确把 pause/resume/snapshot 列为 non-goal，[oseps/0007:75](../oseps/0007-fast-sandbox-runtime-support.md#L75)）；
- checkpoint 对上 `SnapshotRuntime` 协议；
- **活体 CoW 扇出**对上我们的 pooled 主路与 shardTaskPatches 异构分发；
- 一个 pod 内容纳 N 个 microVM（对齐 fsb「一个 Fastlet pod 内多 runtime」的密度思路，绕开 per-sandbox 调度开销）。

工作量与当初接 fast-sandbox 同量级（FastPath 客户端、状态映射、分页、租户命名空间、endpoint 惰性解析、policy proxy），**不是配置项，是一个季度级的立项**。

## 四、内存共享机制拆解

smolvm 有 4 种"共享"，性质完全不同，混用会得出错误结论。

| 机制 | 共享对象 | 开关 | 硬约束 |
|---|---|---|---|
| **live branch CoW** | **跨 VM 的 guest RAM 页** | `machine start --branchable` + `machine branch` | 分支 lineage 与 QCOW2 backing chain 各限 **32 级深度**（是深度限制，不是 sibling 数量限制） |
| **virtiofs DAX** | host page cache ↔ guest 直读（零拷贝、不占 guest 私有内存） | `SMOLVM_MOUNT_DAX=1`（**host 进程级**，served machine 设在 `smolvm serve` 上；已存在的机器要 stop/start 才生效） | 每挂载 2 GiB 窗口；**与 checkpoint 捕获互斥**；对元数据密集遍历无明显加速；guest 内 `grep virtiofs /proc/mounts` 应见 `dax=always` |
| **virtio-balloon** | 不是共享，是**弹性回收**：host 只提交 guest 实际用量 | 默认开启（smolfile `memory = N` 注 MiB，"elastic via balloon"） | K8s 调度器按 requests 记账，看不到回收（见 §5.2） |
| **incremental checkpoint store** | 跨代 **RAM/磁盘压缩块的硬链接去重**（磁盘态，非运行时 RAM） | `machine checkpoint --store` | 明确写了「这是增量**存储**，不是脏页捕获：每次仍读全部 RAM，只是未变块不再压缩重写」；store 与 output 必须同文件系统；产物是目录不是单文件 |

**不存在的能力（不要假设）**：KSM/kernel samepage merging、UFFD 惰性内存装载、跨 VM 共享内存后端。docs 与 issue 检索均无相关证据。（`containers/libkrun` 上游是否有 UFFD 支持**待核实**，即便有也不代表 smolvm 主线暴露。）

### 4.1 branch CoW 为什么对我们有吸引力

官方原话（docs/branching.md）：

> A branchable child costs the same as a leaf: **both share the source's memory pages**, and branching the child later copies only the pages it has written since, so **a deep tree of branches pays for its changes, not for a copy of RAM at every level**.

即 N 个子机器的 RAM 成本 ≈ 一份基页（物理共享）+ 各自写时复制的差量。配套的批量语义几乎是为我们的池化任务分发写的：

```bash
# 源机器：装完依赖、起好服务，停在"从这里分叉，子机器跑这个"的点上
smolvm machine start --name source --branchable
smolvm machine branch --from source --count 8 --name-prefix worker --parallel 8 \
                      --wait-worker-ready
```

每个子机器拿到 `SMOLVM_BRANCH_NAME` / `SMOLVM_BRANCH_INDEX` / `SMOLVM_BRANCH_BATCH_ID` / `SMOLVM_BRANCH_BATCH_SIZE`，与 wiki 里 `opensandbox-shardtaskpatches-mechanism-and-examples.md` 的异构任务分发同构；`smolvm-worker-ready` + `--worker-ready-timeout`（默认 5m）提供了"真正可用时刻"的上报，比 fsb 的 aggregate READY 更贴任务语义。

且**不需要 golden image 构建**：fsb 走 `SandboxTemplate` 把 OCI 镜像转成 rootfs + `vmstate.snap`/`memory.snap` 再推 S3，一次构建几十秒（[oseps/0007:451](../oseps/0007-fast-sandbox-runtime-support.md#L451)）；smolvm 直接引导任意 OCI 镜像，热态用 `--branchable` 现场制造。

### 4.2 与 Firecracker snapshot-restore 的差异（**待实测**）

初看容易得出"smolvm 独享内存共享、fc 每个恢复实例内存私有"的结论，**这个结论不严谨**：Firecracker 从 snapshot 恢复时，guest 内存通常以 `MAP_PRIVATE` 文件映射（或 UFFD 懒加载）从同一个 `memory.snap` 读出，未写页在多实例间可经 host page cache 天然共享。

因此 smolvm branch 的真实差异化不在"能否共享 RAM"，而在：

1. **活体分叉**：分叉点是运行到一半的进程状态（含已加载模型、已 bind 的端口），fc 需要显式做一次 snapshot；
2. **树状/多代**：branch 可递归（`--branchable` 的子机器再分叉），深度上限 32；
3. **per-branch 环境变量注入 + worker-ready 握手**，适合任务分发；
4. **磁盘 backing chain（QCOW2）与内存 lineage 同步演进**，而 fc 侧是 rootfs 快照 + OverlayBD。

**必须实测**：同一 4 GiB 热源分叉 N 子机器、各自跑不同任务后的 host RSS 增长曲线，并与「N 个 fc 实例从同一 snapshot 恢复」对照。这条数据决定 smolvm 相对 fsb 到底是密度优势，还是只是运维复杂度差异。

### 4.3 DAX 是共享只读数据的正解

我们「共享只读数据（模型/数据集）静态预挂在 Pool 模板里」这条架构决策，在容器/gVisor 下各沙箱共享同一份 host page cache（同一内核）；换成 per-VM 后，普通 virtiofs 挂载会让每个 guest 各自把数据拉进自己的 guest RAM（ balloons 记账），N 份模型 = N 份内存。

DAX 是唯一能让 N 个 microVM **只占一份 host 页缓存**读同一份大模型的机制。代价是 §4 表里的互斥项——**挂 DAX 的机器不能 checkpoint**，所以「大模型只读共享」与「pause/resume/分叉」不能在同一台机器上同时要。落地时必须把 Pool 模板分成两类机器：`dax-model-ro`（不分叉）与 `branchable-task`（不挂 DAX）。

> 平面拆分口径见 [opensandbox-vm-microvm-remote-storage-mount-forms.md](opensandbox-vm-microvm-remote-storage-mount-forms.md)：**启动盘平面**（rootfs/内存快照，本地 CoW 块设备，远端只做制品库）与**工件平面**（跨节点可见的用户数据）答案相反。smolvm 免 golden image 构建这一条只改变了启动盘平面的**供给方式**（现场 `--branchable` 造热态），并不放松"启动盘绝不远程挂载"这条约束；DAX 属于工件平面。

## 五、与业务硬约束的匹配度

对照根目录 `AGENTS.md` 的业务前提逐条判：

### 5.1 匹配的部分

| 约束 | smolvm 能力 | 判定 |
|---|---|---|
| 敏感企业数据需强隔离 + 审计 | 每负载独立 VM 与独立 guest kernel；网络默认关闭；硬件级边界 | ✅ 优于 runc/gVisor，与 Kata/fcb 同级 |
| 内网离线部署（私有 registry、无公网） | OCI 镜像直接引导；`pack push` 可推内网 registry；shim 与 manifest 随 release 分发 | ⚠️ 机制可行，但 libkrunfw guest kernel、smolvm 二进制、shim 配置需全部镜像到内网，且**上游无签名/provenance**，需自主 fork 校验 |
| 短任务为主、少量长会话 | `stop_on_exit` 用完即焚；`pause/resume` + checkpoint 服务长会话 | ✅ 两种形态一套运行时同时覆盖（fsb 做不到，[oseps/0007:75](../oseps/0007-fast-sandbox-runtime-support.md#L75)） |
| pooled 主路 + 异构任务分发 | `machine branch --count N --parallel` + 分支身份 env + worker-ready | ✅ 高度同构，且免模板构建 |

### 5.2 不匹配 / 需要治理的部分

1. **节点资源有限这条收益要打折**：balloon 的弹性回收在 K8s 下**被 requests 记账抵消**——本仓池化路径缺省把 limits 当 requests（[provider_common.py:180-191](../server/opensandbox_server/services/k8s/provider_common.py#L180)）。要吃到超卖必须在业务层显式让 requests < limits 或引入基于真实用量的重调度，这是容量治理决策，**不能拿 balloon 当密度卖点写进方案**。
2. **/dev/kvm 前提**：需要裸金属或开启嵌套虚拟化的节点 + KVM 设备暴露。由于本仓已支持 kata/firecracker，这不是新增阻塞，但 Pool/Pool 模板要加 nodeSelector/toleration 与 KVM 设备探测，属于运维必做项。
3. **热父机器不能持续服务**：活体分叉要求源 `--branchable`，`--freeze-source` 模式下源保持 paused（期间不能 `machine exec`）；`smolvm-branch-ready` 模式则把源永久停在那个点。**"一个热父长期对外分叉" 的模型不成立**，只能"一批一批重起父机器"，与我们 Pool 常驻复用的直觉不同。
4. **32 级深度墙**：反复单分子分叉会不断给磁盘 backing chain 加层（即使结果是 sibling），到限必须 `pack` 成新 root 再继续。这需要一个明确的"世代重置"运维动作，否则线上会撞到难排查的拒绝。
5. **512 条 TCP relay/机器**：多服务沙箱 + ingress 并发会顶到默认上限，需在 host 进程级设 `SMOLVM_TCP_RELAY_CAPACITY`，又是节点级配置而非 per-sandbox。
6. **隔离会话（bwrap）预期失效**：guest 内核非宿主内核，`SYS_ADMIN` 语义与 seccomp/Landlock 组合需重新评估，OSEP-0018 execd-init 相关能力矩阵要重画（参见 `opensandbox-execd-init-rollout-guide.md`）。
7. **上游成熟度**：Apache-2.0、单一核心作者、无 GA 承诺、release 不签名、installer 在校验缺失时放行。内网长期依赖意味着我们要自己 fork 并保持可复现构建。

## 六、选型对照

| 维度 | 容器（现状主路） | gVisor | Kata | fsb（Firecracker） | **smolvm** |
|---|---|---|---|---|---|
| 隔离边界 | namespace | 用户态内核 | VM | VM | VM |
| 接入成本（本仓） | 现状 | 已支持（枚举+映射） | 已支持 | 已支持（新 SandboxService） | **L1 已支持路径存在 / L2 待验证 / L3 需新后端** |
| 镜像处理 | 原生 | 原生 | 原生 | **需 golden image 构建，数十秒** | **原生，无需转换** |
| pause/resume | 支持 | 部分 | 支持（本仓有 QEMU vmstate 通道） | **明确 non-goal** | **原生支持，且可跨 host** |
| 活体分叉 | ✗ | ✗ | ✗ | ✗（快照恢复非分叉树） | **✓ CoW 页共享，32 级** |
| 内存弹性 | cgroup | — | 有 balloon | 静态 | **balloon + 空闲 vCPU 睡眠** |
| CNI/netns | ✓ | ✓ | ✓ | **✗**（Fastlet pod 内共享 SNAT，故 K8s NetworkPolicy 不适用，见 [oseps/0007:460](../oseps/0007-fast-sandbox-runtime-support.md#L460)） | **待验证（断点 ①）** |
| 内网可离线度 | 高 | 高 | 高 | 中 | 低（无签名、单点维护） |

**定位判断**：smolvm 不是 fsb 的替代，而是**第三种密度/隔离组合**——若断点 ① 成立，它是"保留 K8s/CNI/卷/调度语义 + 每 pod 独立内核 + 免模板构建"的那一档，最适合"高敏感但需要复用现有 K8s 生态"的部门；若断点 ① 不成立，它的价值就退化成"必须走 L3 自研控制面"，此时相对 fsb 的增量只有活体分叉与 pause/resume，性价比要重估。

## 七、Spike 验证清单

### 门禁级（任一不过，停止后续投入）

| # | 验证项 | 方法 | 判定 |
|---|---|---|---|
| G1 | **shim 是否把 VM 接进 pod netns** | `runtimeClassName: smolvm` 跑 pod；guest 内 `ip a` / `curl` 自身 PodIP；host 对该 netns 抓包；另一 pod 入站访问 | guest 必须拿到 CNI 分配的 PodCIDR 地址且入站可达 |
| G2 | **execd 通路** | initContainer emptyDir 挂载 → `/opt/opensandbox/execd` 可执行 → `get_endpoint(44772)` → execd `/ping` | 端到端可用，含 `EXECD_INIT` 与非 init 两种拓扑 |
| G3 | **egress/NetworkPolicy 生效性** | 开/关 smolvm allowlist 各跑一遍现有 netpol 用例（参见 `opensandbox-egress-netpol-vault-verification.md`） | 单一真源、无绕过 |

### 程度级（决定收益大小，不决定可行性）

| # | 验证项 | 需要产出的数字 |
|---|---|---|
| M1 | **branch CoW 密度** | 同一 4 GiB 热源分叉 N（8/16/32）子机器、各跑不同任务后 host RSS 曲线；与 N 个 fc 实例从同一 snapshot 恢复对照 |
| M2 | **DAX vs 普通挂载 vs 容器 hostPath** | 同一份 4 GiB 只读模型、N 个沙箱并发读时的 host 内存占用与吞吐 |
| M3 | **分叉延迟** | `machine branch --count N --parallel` 到 `worker-ready` 的 p50/p95，对比 fsb「SDK create 起 → Running + execd 可用」同口径（照 [oseps/0007:444](../oseps/0007-fast-sandbox-runtime-support.md#L444) 方法论记录 commit/env/cache/concurrency/percentile） |
| M4 | **balloon 回收量** | guest 空闲时 host 实际提交/分配比，以及 K8s requests 记账下的净收益（预期 ≈0，需实证） |
| M5 | **单 VM 固定开销** | 空载 microVM 的 RSS 与 1 GiB 分配下的边际成本，决定与 gVisor 的密度差 |

### 待核实的文档空白

- `docs/kubernetes.md` 未说明 `--net` / net-backend / 端口在 shim 路径下如何暴露——G1 的直接依据缺失。
- `docs/limitations.md` 提到的 `smolvm serve`（served machines）是否是集群形态的推荐入口、其权限模型如何（security-model.md 明确"standalone local use"的端点按调用者作用域隔离，集群多租户需自行加固）。
- `containers/libkrun` 上游是否提供 UFFD/内存后端可插拔，用于判断跨 VM 内存共享是否可自研补齐。
- smolvm 的 seccomp/capability/uid 映射语义与 OpenSandbox `user`/`securityContext` 字段的对应关系。

## 八、若推进，建议的分期

| 期 | 内容 | 产出 |
|---|---|---|
| P0（2 天） | G1–G3 spike | 可行性判定 + 本 wiki 补一节实测结论；不成立则归档终止 |
| P1（1 周） | L1 代码落地：`secure_runtime.type="smolvm"` 枚举 + 映射 + 互斥校验 + 启动校验 + 不兼容告警 + `docs/guides/secure-container.md` 章节 + Helm values 样例 | 可在测试集群跑通"创建 → exec → 端点 → 删除"，作为**隔离等级选项**而非密度方案 |
| P2（1 周） | M1–M5 压测 + 容量画像（复用 `opensandbox-capacity-planning-and-loadtest-sop.md` 方法论） | 密度/延迟账；判定是否值得作为 Pool 的一类模板 |
| P3（可选） | 若活体分叉/pause 被验证为核心价值 → 起草 OSEP，按 fsb 同构立项 smolvm 原生 `SandboxService` | 新后端，季度级 |

> 注：按根 `AGENTS.md` 分支约定，本调研文档落 `dev`；P1 起的代码改动走 `feat/*` 分支，评审通过后才合回 `dev`。`SecureRuntimeConfig.type` 属用户可见配置项，若最终落地需按「Ask first」清单确认迁移叙述。

## 九、参考来源

**外部**

- smolvm README：<https://github.com/smol-machines/smolvm>
- Kubernetes 接入：<https://github.com/smol-machines/smolvm/blob/main/docs/kubernetes.md>
- 已知限制：<https://github.com/smol-machines/smolvm/blob/main/docs/limitations.md>
- 分支与 CoW 内存语义：<https://github.com/smol-machines/smolvm/blob/main/docs/branching.md>
- 增量 checkpoint：<https://github.com/smol-machines/smolvm/blob/main/docs/incremental-checkpoints.md>
- pause/resume：<https://github.com/smol-machines/smolvm/blob/main/docs/pause-resume.md>
- Smolfile 资源与网络键：<https://github.com/smol-machines/smolvm/blob/main/docs/smolfile.md>
- 安全模型（TCB/共享责任）：<https://github.com/smol-machines/smolvm/blob/main/docs/security-model.md>
- libkrun（VMM）：<https://github.com/containers/libkrun>

**仓库内**

- [OSEP-0007 Fast Sandbox Runtime Integration](../oseps/0007-fast-sandbox-runtime-support.md) — microVM 后端接入范式、`WorkloadProvider` 不适用的论证、pause/resume non-goal
- [docs/guides/secure-container.md](../docs/guides/secure-container.md) — 现有 gVisor/Kata/Firecracker 配置与 Helm 落地形态
- [opensandbox-k8s-networkpolicy-vs-egress-sidecar.md](opensandbox-k8s-networkpolicy-vs-egress-sidecar.md) — 网络隔离选型前提（断点 ①/③ 的依据）
- [opensandbox-shardtaskpatches-mechanism-and-examples.md](opensandbox-shardtaskpatches-mechanism-and-examples.md) — 异构任务分发（与 batch branch 同构）
- [opensandbox-pool-mode-volumes-and-storage-practice.md](opensandbox-pool-mode-volumes-and-storage-practice.md) — 卷类型矩阵（断点 ② 基线）
- [opensandbox-vm-microvm-remote-storage-mount-forms.md](opensandbox-vm-microvm-remote-storage-mount-forms.md) — 启动盘平面 vs 工件平面（§4.3 DAX 归属）
- [opensandbox-capacity-planning-and-loadtest-sop.md](opensandbox-capacity-planning-and-loadtest-sop.md) — M1–M5 压测方法论
- [opensandbox-execd-init-rollout-guide.md](opensandbox-execd-init-rollout-guide.md) — execd-init/隔离会话能力矩阵（microVM 下需重画）
