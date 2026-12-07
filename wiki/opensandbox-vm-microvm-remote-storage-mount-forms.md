---
name: vm-microvm-remote-storage-mount-forms
description: KVM 虚拟机/microVM 沙箱的远程存储挂载形态选型（启动盘平面 vs 工件平面、四种形态对比、按 guest OS 分叉的建议）
type: project
---

# KVM 虚拟机 / microVM 沙箱：远程存储应该以什么形式挂载

> 调研日期：2026-10-15
> 背景：我们要引入 KVM 虚机或 microVM 沙箱（Firecracker / `dockur/windows`），需要确定 S3 兼容对象存储、共享文件存储这类**远程存储**以什么形式呈现给 guest。结论先说：**先把"启动盘"和"用户工件"两个平面拆开，它们的正确答案相反**——启动盘绝不远程挂载，工件平面才是要做选型的地方，而这一层目前在任何后端都**没有实现**。

## 一、两个平面必须拆开

| 平面 | 内容 | 特征需求 | 正确形态 |
|---|---|---|---|
| **平面一：启动盘 / golden image / 检查点** | rootfs、guest 内存快照、VM 状态 | 秒级供给、低读延迟、可预热、故障域隔离 | **本地 CoW 块设备**，远端只做制品库 |
| **平面二：用户工件 / 工作区读写数据** | 用户上传、agent 产物、共享数据集 | 跨节点可见、按用户隔离、容量无上限 | 才是"挂载形态"选型问题 |

把二者混为一谈（"用 NFS 挂远端目录当 VM 系统盘"）是这个题目最常见的错误。

## 二、平面一：已有解，且是验证过的，不要动

OpenSandbox 的 fast-sandbox（Firecracker microVM）后端已经把启动盘平面做成了唯一形态（[docs/architecture/fast-sandbox/storage.md](../docs/architecture/fast-sandbox/storage.md)、[docs/architecture/fast-sandbox/firecracker.md](../docs/architecture/fast-sandbox/firecracker.md)）：

```text
S3 兼容对象库（内容寻址制品，按 manifest digest 引用，不可变）
   └─ DART 节点本地守护：4 MiB 块，cache → peer → origin，每块全集群只回源一次
        └─ 节点私有 XFS-reflink 状态根（/var/lib/fast-sandbox/...）
             └─ per-sandbox rootfs = reflink CoW 拷贝（瞬间供给，不复制字节）
                  └─ virtio-block 交给 VM
```

要点与依据：

- **状态根刻意不跨节点共享**："a fastlet's instant starts come from node-local artifacts, and cross-node state sharing would turn every node into part of every other node's failure domain"（storage.md:19）。→ 远程存储直连启动盘会把远端延迟变成每个沙箱的故障域。
- **reflink 是硬前置**：XFS `reflink=1`，探测失败则 setup 直接拒绝而非降级；缺 reflink 会退化成整份 rootfs 拷贝（firecracker.md:46、storage.md:115）。
- **`overlaybd` 已是契约级默认编码，不是设想**：模板/快照的 `format` 枚举为 `native | overlaybd`，**默认 `overlaybd`**，贯穿 spec（[specs/sandbox-lifecycle.yml:2424-2427](../specs/sandbox-lifecycle.yml#L2424)）、server（[api/schema.py:1322-1323](../server/opensandbox_server/api/schema.py#L1322)）、SQLite/PostgreSQL 建表默认值（`repositories/templates/{sqlite,postgresql}.py`）、CRD（`manifests/charts/base/files/fast-sandbox-crds.yaml:1509`）与 CLI（`--format`）。overlaybd 即 DADI 式**远程块懒加载**：远端对象库直接映射成虚拟块设备，读到的块才落盘。→ **本本上"远程块设备"这条路在启动盘平面已经是一等实现且是默认，不需要再论证可行性。**
- **检查点同理**：pause 产出 `rootfs + vmstate + memory + SHA256SUMS` 制品集，digest-first 落库，恢复可在**另一台** Fastlet——"the artifact store, not node locality, is what makes resume portable"（[checkpoints.md:36](../docs/architecture/fast-sandbox/checkpoints.md#L36)）。
- **明文写下的设计立场**："Storage for sandboxes is an act of the lifecycle, **not a background sync**"（storage.md:26），沙箱运行期写入只活在自己的 slice，仅在显式 checkpoint/snapshot 时才被抓走。

**Windows（`dockur/windows`）VM 的启动盘走同一逻辑**：应使用本地盘（Docker 后端可 bind 宿主目录到 `/storage`，见 [docs/guides/windows-sandbox.md:146](../docs/guides/windows-sandbox.md#L146)；K8s profile 目前把 `/storage` 固定成 **emptyDir**，[services/k8s/windows_profile.py:158](../server/opensandbox_server/services/k8s/windows_profile.py#L158)，需要持久得自己改）。64G 下限（[windows_common.py:40](../server/opensandbox_server/services/windows_common.py#L40)）叠加"每 VM 一块系统盘"，是密度上最疼的地方——优先考虑 overlaybd 懒加载而非预分配整盘。

## 三、平面二：现状是全空的

我核对了所有后端，**guest 内的远程文件系统一个都没实现**：

| 机制 | 挂载发生在哪 | 后端 | OS 限制 | Windows/VM 可用 |
|---|---|---|---|---|
| `Host` bind | 宿主 → 容器 | Docker/K8s | POSIX 路径（`X:\` 也允许） | 仅作为 VM 本地盘目录 |
| `PVC` | K8s CSI | K8s | 默认 `accessModes: [ReadWriteOnce]` | 需 CSI 能出块/FS |
| `OSSFS` | **宿主侧 FUSE** 再 bind 进容器 | **Docker only** | `os.name == "nt"` 直接 400："requires a Linux host with FUSE support"（[ossfs_mixin.py:468-478](../server/opensandbox_server/services/docker/ossfs_mixin.py#L468)） | ❌ |
| 池化 S3 同步中间件 | **宿主侧 task-executor 容器内**跑 `aws s3 sync`/rclone + `postStop` 回写 | K8s BatchSandbox only | 需 Linux 容器 + S3 CLI + IRSA/Secret | ❌（不在 guest 内） |
| fast-sandbox 附加存储 | 无 | microVM | **`create_mapping.py:303-305` 直接拒绝 `volumes`**："Fastlet child containers cannot receive dynamic mounts" | ❌ |

契约层面的天花板：`Volume` 只允许 `host | pvc | ossfs` **三选一**（[api/schema.py:509-517](../server/opensandbox_server/api/schema.py#L509)），K8s 运行时 `volume_helper.py:121` 硬拒 pvc/host 之外的一切（"Supported backends: pvc, host"）。OSEP-0003 把 `nfs` 列为**非 MVP/未来**后端。全仓无 `s3fs/rclone/nfs/ceph` 卷类型。

> ⚠️ 也就是说：我们的既定决策 D-5「产物走 S3 中间层」（[MEMORY.md:36](../MEMORY.md#L36)）之所以成立，正是因为**池化模式拒绝 volumes**；引入常驻挂载等于修订 D-5，见第六节。

## 四、四种挂载形态对比（平面二）

| 形态 | Linux guest | Windows guest | Firecracker | QEMU | 池化预热 | 一致性 |
|---|---|---|---|---|---|---|
| **A. guest 内网络客户端**（S3 SDK / rclone / SMB 映射 / NFS） | ✅ | ✅ SMB 原生 | ✅ 只需 virtio-net | ✅ | ✅ 零 provisioning | 最终一致 |
| **B. 宿主远程块 → virtio-blk**（RBD / NBD / iSCSI / ublk+overlaybd 懒加载） | ✅ | ✅ 需 guest 内格式化 NTFS | ⚠️ FC 只吃本地 file/device，必须先经 ublk/dm 转本地节点 | ✅ 原生 `nbd:`/`rbd:` | ✅ overlaybd 懒加载已验证 | 强（完整 POSIX） |
| **C. virtio-fs**（宿主目录/NFS/CephFS → guest 文件系统，可用 DAX） | ✅ 最优 | ❌ 无生产可用内核驱动（WinFsp 派生属实验） | ❌ 不支持 vhost-user-fs | ✅ | ✅ 免块 provisioning | 由宿主后端决定 |
| **D. virtio-9p** | ⚠️ 能用 | ❌ 驱动不成熟 | ❌ | ✅ | ✅ | 弱 |

补充事实标注（**属本仓库外的通用知识，本次未在集群实测**）：Firecracker 只提供 virtio-block/net/vsock，无 virtio-fs；virtio-fs 需要 QEMU+virtiofsd 或 Cloud Hypervisor；Windows 侧 virtio-fs 无内核驱动。若 runtime 固定为 Firecracker，形态 C/D 直接出局。

旁证：execd 已经**容忍**运行在 virtio-fs/9pfs 之上（对弱一致文件系统做了 best-effort 处理，[filesystem_upload.go:202,216](../components/execd/pkg/web/controller/filesystem_upload.go#L202)）——说明 guest 用虚拟 FS 是被预期过的场景，但**没有任何代码去挂它**。

## 五、建议：按 guest OS 分叉，不要找通用形态

1. **Linux guest（容器/microVM 之外的 VM 路径）**
   首选 **C：virtio-fs over 宿主侧 NAS/CephFS PVC(RWX)**。只读共享数据（模型/解释器）挂 `ro`，正好对齐 D-6「共享只读数据静态预置 Pool 模板」；可写工作区用 per-user 子目录 + DAX。改动最小、密度最好、免块 provisioning。
   若 runtime 锁死 Firecracker → C 不可用，退回 **A**。
   ⚠️ **选 C 前必读的互斥约束**（来自 smolvm/libkrun 实测核对，[opensandbox-smolvm-libkrun-runtime-feasibility.md](opensandbox-smolvm-libkrun-runtime-feasibility.md)）：① checkpoint 捕获**拒绝存在活跃 virtiofs DAX 映射**的机器——"挂大模型 + 要 pause/分叉"两个需求必须按机器类型二选一；② virtio-fs 类运行时**只支持目录挂载、不支持单文件挂载**，而现有 volume 层存在 `subPath` 与 hostPath 用法（[volume_helper.py:83-117](../server/opensandbox_server/services/k8s/volume_helper.py#L83)）；③ DAX 是 host↔guest 页共享，对元数据密集的遍历无明显加速。我们「共享只读数据静态预挂 Pool 模板」（D-6）在换成 per-VM 后，若不用 DAX，N 个 guest 会把同一份模型拉进各自 guest RAM——这正是 C 的核心价值，但代价是与快照/分叉能力互斥。

2. **Windows guest（`dockur/windows`）** → **只有 A 可行**，两条子路：
   - **内网有 AD/Samba 文件服务器 → 走 SMB**。`dockur/windows` 上游有 `/share` + SMB 的约定，RDP 体验也最好。**但当前 profile 完全没透传**：Windows profile 只驱动 `USER_PORTS/RAM_SIZE/CPU_CORES/DISK_SIZE` 四个 env（[windows_common.py:33-36](../server/opensandbox_server/services/windows_common.py#L33)），没有 `DISK/BOOT_DRIVE`，没有 `/share`，也没有 SMB 凭据通道；`install.bat` 只做防火墙放行 + 拉起 `execd.exe`。需要新增：`/share` 卷装配 + 凭据注入（建议走 egress Credential Vault 而非 guest env）。
   - **只有 S3 → 把同步 agent 放进 guest**。execd 已有 Windows 构建产物（[execd/Dockerfile:69-74,152](../components/execd/Dockerfile#L69)），可扩展一个 sync 子命令，复用现有 alloc-restore / `postStop` write-back 语义。注意 **不能用 session API 起后台进程**：Windows 下 bash/PTY 会话不支持（[bash_session_windows.go:25](../components/execd/pkg/runtime/bash_session_windows.go#L25)、[pty_session_windows.go:53](../components/execd/pkg/runtime/pty_session_windows.go#L53)），得走 `install.bat` + `Start-Process` 的服务化路径。

3. **B（远程块/云盘）只在真有强需求时用**——guest 内跑数据库、需要完整 POSIX 语义与高 IOPS、要求强一致。代价最大：K8s 需要 CSI 出**块**设备（`volumeMode: Block`）交给 QEMU，现有 `PVC` 模型默认 RWO 需扩；Firecracker 侧必须先 ublk/device-mapper 转本地节点；Windows 侧还要处理磁盘在线识别与 NTFS 初始化；叠加 64G/VM 下限，对容量水位不友好。
   **例外**：如果需求是"启动盘/模板"，B 已经是默认且落地（`format: overlaybd`），不必再论证——那是第二节的既有能力。

4. **D（9p）不建议纳入**，仅作开发期兜底。

## 六、决策冲突与前置阻塞（需要先拍板再动手）

选 B 或 C 会撞上两条已记录的立场，按 AGENTS.md 约定要**先改 `MEMORY.md` 再同步 `AGENTS.md`**：

| 冲突 | 既定立场 | 影响 |
|---|---|---|
| **D-5**「产物走 S3 中间层（静默恢复/回写）」 | 理由就是"池化模式 API 拒绝 volumes" | 引入常驻挂载 = 前提消失，需要重写 D-5 或明确适用范围 |
| fast-sandbox「Storage for sandboxes is an act of the lifecycle, not a background sync」 | 运行期写入只在显式 checkpoint 被抓走 | 常驻可写挂载（B/C）本质是 background sync，直接对立 |
| **D-4**「任务型负载不走 pause/resume/快照，重建优于快照」 | 快照是净开销 | 若工件平面走"挂载"，则不需要快照承载数据；这条反而更稳 |

**前置阻塞（无论选哪种形态都要先解）**：microVM 池化路径目前**根本不接受 volumes**（`create_mapping.py:303`）。建议不要把它做成"动态挂载"——那与该设计意图正面对抗——而是做成 **Fastlet 预留存储槽 + 分配时绑定**：预热时就把 N 个块/FS 槽准备在 Fastlet 内，分配沙箱时把某个槽绑给某个用户目录。这与既有的「分配时点动态注入」路线（`wiki/opensandbox-pool-allocation-time-injection.md`）和 `shardTaskPatches` 方向一致，可复用同一批注入时机。

## 七、落地顺序建议

1. 先明确需求落在哪个平面（启动盘 vs 工件）。绝大多数争论来自混谈。
2. 启动盘平面：沿用现方案，Windows 侧补 `/storage` 持久化（K8s emptyDir 覆盖问题）。
3. 工件平面先做 **A（不改 hypervisor，Linux/Windows 通吃）**，把同步语义对齐现有 `[session_sync]` 中间件的 alloc-restore / postStop-writeback；Windows 走 guest 内 execd sync 或 SMB。
4. 只有在 A 的延迟/一致性无法满足具体业务后，再引入 C（Linux 且非 FC）或 B（需 CSI Block + ublk 前置工程）。
5. 引入 B/C 之前，先在 `MEMORY.md` 修订 D-5 与 fsb 的 background-sync 立场。

## 关联

- Windows 运行时支持现状（含 guest 侧能力缺口）→ [opensandbox-windows-runtime-support-survey.md](opensandbox-windows-runtime-support-survey.md)
- 池化卷限制与残留坑 → [opensandbox-pool-mode-volumes-and-storage-practice.md](opensandbox-pool-mode-volumes-and-storage-practice.md)
- S3 同步中间件实施细节 → [opensandbox-pooled-session-s3-sync-middleware.md](opensandbox-pooled-session-s3-sync-middleware.md)
- 分配时注入路径（存储槽可复用）→ [opensandbox-pool-allocation-time-injection.md](opensandbox-pool-allocation-time-injection.md)
- 只读共享数据与镜像瘦身 → [opensandbox-shared-storage-interpreter-minimal-image.md](opensandbox-shared-storage-interpreter-minimal-image.md)
- 另一条 microVM 后端（smolvm/libkrun）的 virtio-fs/DAX 实测口径与互斥约束 → [opensandbox-smolvm-libkrun-runtime-feasibility.md](opensandbox-smolvm-libkrun-runtime-feasibility.md)
