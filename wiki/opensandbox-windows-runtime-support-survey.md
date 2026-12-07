---
name: windows-runtime-support-survey
description: OpenSandbox 是否支持 Windows 沙箱运行时的现状调研（形态、各层落地矩阵、池化路径限制、原生 Windows 容器改造点）
type: project
---

# Windows 沙箱运行时支持现状调研

> 调研日期：2026-10-15
> 背景：评估能否把 Windows 沙箱纳入 OpenSandbox 运行时。结论先说：**支持，但形态是"Linux 容器内用 QEMU/KVM 跑 Windows 虚拟机"，不是原生 Windows 容器，也不是 Windows 节点**；并且在我们的主路径（内网 K8s + 池化）上目前**不可用**。

## 一、结论速览

| 层 | 状态 | 说明 |
|---|---|---|
| `specs/` 契约 | ✅ 已支持 | `PlatformSpec.os` 枚举含 `windows`（[specs/sandbox-lifecycle.yml:1610,1629](../specs/sandbox-lifecycle.yml#L1610)） |
| SDK | ✅ 已支持 | Python/JS/Go/Kotlin/C# 均生成 `PlatformSpec(os="windows")` |
| Server / Docker 后端 | ✅ 完整支持 | Windows profile 注入设备、capability、`/oem`、`execd.exe`、端口 |
| Server / K8s 后端 | ⚠️ **仅 BatchSandbox 模板模式** | 池化模式与 agent-sandbox、fast-sandbox 全部拒绝 |
| `components/execd/` | ✅ 真实构建并分发 | `execd.exe` + `install.bat` 打进镜像，CI 在 `windows-latest` 冒烟 |
| K8s operator（CRD） | ❌ 未建模 | 无 `runAsOS`/Windows containerd 逻辑，仅靠原始 PodTemplateSpec 透传 |
| 文档与示例 | ✅ 已有 | [docs/guides/windows-sandbox.md](../docs/guides/windows-sandbox.md)、`docs/examples/windows.md`、`examples/windows/` |

## 二、支持的到底是什么形态

Windows 沙箱 = **`dockur/windows` 镜像在 Linux 容器内启动 QEMU，Windows 作为 guest**，由 OpenSandbox 控制平面管理其生命周期（创建、暴露端点、删除）。参见 [docs/guides/windows-sandbox.md:19](../docs/guides/windows-sandbox.md#L19)。

关键实现（Docker 后端，[server/opensandbox_server/services/docker/windows_profile.py](../server/opensandbox_server/services/docker/windows_profile.py)）：

- **宿主设备硬前置**：`WINDOWS_REQUIRED_DEVICES = ("/dev/kvm", "/dev/net/tun")`（:41），用 `os.path.exists` 在宿主机上校验，缺失直接 400（:73-87）。→ **宿主机必须是 Linux**。
- **刻意不做 Docker platform 钉选**：`resolve_docker_platform()` 对 windows profile 返回 `None` 而不是 `windows/amd64`（:46-54），因为镜像本身是 Linux 基座。K8s 侧同理，`apply_windows_profile_arch_selector` 只设 `kubernetes.io/arch`，源码注释明确写"intentionally avoid forcing `kubernetes.io/os=windows`"（[services/k8s/windows_profile.py:191](../server/opensandbox_server/services/k8s/windows_profile.py#L191)）。
- **capability 与卷**：强制 `cap_add NET_ADMIN,NET_RAW`、过滤掉这两项的 `cap_drop`、附加 `opensandbox-win-oem-<id>:/oem` 命名卷（:90-116）。
- **guest 内 agent 投递**：从 execd 镜像里 `get_archive` 取 `/install.bat` 和 `/execd.exe`（带进程内缓存，:119-276），再 `put_archive` 写进容器 `/oem`，由 dockur 的 OEM 机制在 Windows 首次启动时执行（:279-317）。

K8s 侧装配：容器 `privileged: true`（[windows_profile.py:141](../server/opensandbox_server/services/k8s/windows_profile.py#L141)），`/oem` 与 `/storage` 用 **emptyDir**，`/dev/kvm` 与 `/dev/net/tun` 用 `hostPath: CharDevice`（:155-172），且投递 `execd.exe` 的那步 `cp ... && chmod 0644` 跑在 **Linux init 容器**里（:85-87）。

> ⚠️ 修正一处常见误解：文档里推荐把宿主目录 bind 到 `/storage` 作为持久系统盘（[docs/guides/windows-sandbox.md:146](../docs/guides/windows-sandbox.md#L146)）只对 **Docker 后端**成立；K8s profile 把 `/storage` 固定挂成 emptyDir，沙箱删除即丢，想持久必须自己改 profile。

## 三、execd 侧确实是一等公民（不是库自带的边角代码）

- `CGO_ENABLED=0 GOOS=windows go build ... -o /build/execd.exe`（[components/execd/Dockerfile:69-74](../components/execd/Dockerfile#L69)），并把 `execd.exe` 与 `components/execd/install.bat` 一起 COPY 进镜像（:152,156,162-166）。
- `make multi-build` 交叉编译 linux/windows/darwin × amd64/arm64（[components/execd/Makefile:224-233](../components/execd/Makefile#L224)）。
- `install.bat` 是第一方代码：放行防火墙 TCP 44772、落地 `C:\OEM\execd.exe`、用 PowerShell `Start-Process` 拉起。
- 自有 Windows 实现分布在 `pkg/runtime/*_windows.go`、`pkg/lifecycle/process_windows.go`、`pkg/web/controller/{utils,filesystem}_windows.go`（9 个 `//go:build windows` 文件），CI 在 `windows-latest` 跑冒烟（`.github/workflows/execd-test.yml:120`）。

### 能力缺口（Windows guest 内）

| 缺口 | 证据 | 影响 |
|---|---|---|
| bash 会话不支持 | [bash_session_windows.go:25](../components/execd/pkg/runtime/bash_session_windows.go#L25) | 依赖 `bash` session 的业务代码在 Windows 沙箱直接报错 |
| PTY 会话不支持 | [pty_session_windows.go:53](../components/execd/pkg/runtime/pty_session_windows.go#L53) | 交互式终端/`/pty` 类能力不可用 |
| 安全加固不覆盖 Windows | OSEP-0018 把 Windows hardening 列为 non-goal（[oseps/0018-execd-as-sandbox-init.md:147](../oseps/0018-execd-as-sandbox-init.md#L147)） | Windows 沙箱没有 Landlock/eBPF 类加固路径 |
| 命令执行走 `cmd /c` | profile 默认 `entrypoint` 示例即 `cmd` | 需要 `install.bat`+Start-Process 这类服务化旁路，不能用 session API |

## 四、对我们主路径（内网 K8s + 池化）的硬限制

1. **池化模式整体不接受 `platform` 字段——不只是 Windows。** `extensions.poolRef` 存在时，只要 `platform is not None` 就抛错："platform is not supported together with extensions.poolRef yet. Pool-level platform modeling is not available in this iteration."（[batchsandbox_provider.py:157-161](../server/opensandbox_server/services/k8s/batchsandbox_provider.py#L157)）。同分支还拒绝 `volumes` 与 `networkPolicy`。→ **Windows 沙箱目前只能走 BatchSandbox 模板模式，与 D-1/D-2「池化为主路径」直接冲突。**
2. **agent-sandbox 后端显式拒绝**："agent-sandbox does not support platform.os=windows."（[agent_sandbox_provider.py:156-157](../server/opensandbox_server/services/k8s/agent_sandbox_provider.py#L156)）。
3. **节点必须暴露 KVM**：裸金属或开启嵌套虚拟化透传 `/dev/kvm`；且 profile 要求 `privileged: true`，与"敏感企业数据强隔离"下我们避免特权容器的取向相反。
4. **资源下限硬编码**：`cpu>=2 / memory>=4G / disk>=64G`（[windows_common.py:38-40](../server/opensandbox_server/services/windows_common.py#L38)）。Windows 沙箱的开销等于一个完整 VM，冷启动分钟级——在"节点资源有限、密度优先、服务人数 > 会话时长"的约束下密度收益很差。
5. **resourceLimits 只做 env 翻译，不做真实 enforcement**：映射为 `CPU_CORES/RAM_SIZE/DISK_SIZE` 交给 dockur 内部 QEMU（[windows_common.py:107-150](../server/opensandbox_server/services/windows_common.py#L107)）。配额账要自己算。
6. **egress sidecar 与该 profile 不兼容**（profile 自己占用 `NET_ADMIN/NET_RAW`），而池化路径本就用 K8s NetworkPolicy（见 [opensandbox-k8s-networkpolicy-vs-egress-sidecar.md](opensandbox-k8s-networkpolicy-vs-egress-sidecar.md)）；但 Windows 只能走模板模式，这条覆盖关系需要单独确认。

## 五、如果目标是"原生 Windows 容器运行时"

仓库里**完全没有**这条路，需要新建。可复用的接缝（seams）：

| 接缝 | 现状 | 需要做的 |
|---|---|---|
| `PlatformSpec` | 已是端到端契约（spec→SDK→server） | 无需改契约，改的是解释方式 |
| `is_windows_platform()` / 各后端 `windows_profile.py` | 已是 designated branch point | 新增"原生 Windows 容器"分支，与 VM 分支并存 |
| `workload_provider.py:346-374` | 非 profile 平台已在注入 `kubernetes.io/os: <platform.os>` | 去掉 windows profile 对 `kubernetes.io/os` 的刻意规避 |
| `secure_runtime.k8s_runtime_class`（[config.py:1249-1278](../server/opensandbox_server/config.py#L1249)） | RuntimeClass 模式已存在 | 复用为 Windows containerd RuntimeClass |
| BatchSandbox CRD | 内嵌原始 `*corev1.PodTemplateSpec` | 加 Windows 节点/OS 建模，或至少加 `runtimeClassName` 白名单 |
| bootstrap 契约 | POSIX 假设：`/opt/opensandbox`、`bootstrap.sh`、`shlex`、`entrypoint=[BOOTSTRAP_PATH]`（`runtime.py:38-46`、`container_ops.py:443`） | Windows 侧入口（`install.bat`/PowerShell）已是雏形，需正式化 |
| 网络与控制面 | `network_mode`、`MaskedPaths/ReadonlyPaths`、`/proc/sys/net/ipv6` | Windows 容器无对应原语，需能力降级矩阵 |
| egress | OSEP-0001 把 Windows 容器网络控制推到 "Phase 3+（WFP）"（[oseps/0001-fqdn-based-egress-control.md:1019-1032](../oseps/0001-fqdn-based-egress-control.md#L1019)） | 出站管控需 WFP 实现，短期只能退回 NetPolicy |

## 六、可直接使用的口径

- **能现在用**：给单个 agent 开一个 Windows 桌面/CLI 环境（RDP `3389`、Web 控制台 `8006`、`8080`、execd `44772`），按**一次性模板模式沙箱**使用，用完销毁，不复用、不入池。
- **不能现在用**：Windows 沙箱进池化预热、进 agent-sandbox、进 fast-sandbox（microVM）路径。
- **不要假设**：原生 Windows 容器、共享内核带来的秒级启动与高密度——仓库里没有。

## 七、未验证项（本文档只做了代码与文档核对，未实测）

- 未在内网 K8s 集群实跑 Windows profile；`privileged` + 嵌套虚拟化的准入/PSA 策略是否放行未知。
- 未测 Windows 沙箱实际冷启动时长与单节点可容纳数（文档口径 min 2C/4G/64G）。
- 未测 `execd.exe` 在 Windows guest 内的凭据/认证行为与 server proxy 通路。
- K8s profile 下 `/storage` 为 emptyDir 的持久性缺失，是否有业务侧绕过（自建 PVC 覆盖）未评估。

## 关联

- 存储挂载形态选型（平面二）→ [opensandbox-vm-microvm-remote-storage-mount-forms.md](opensandbox-vm-microvm-remote-storage-mount-forms.md)
- 池化卷限制背景 → [opensandbox-pool-mode-volumes-and-storage-practice.md](opensandbox-pool-mode-volumes-and-storage-practice.md)
- 网络隔离取舍 → [opensandbox-k8s-networkpolicy-vs-egress-sidecar.md](opensandbox-k8s-networkpolicy-vs-egress-sidecar.md)
- 业务决策依据 → 根目录 `MEMORY.md`（D-1/D-2 池化主路径、D-4 重建优于快照）
