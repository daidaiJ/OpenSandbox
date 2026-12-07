---
name: hardened-container-vs-microvm-memory-density
description: 多租户场景下 all-in-one 加固容器与微虚机的内存账本、利用率与超卖上限对比，附本仓落点与待实测清单
type: project
---

# All-in-one 加固容器 vs 微虚机：多租户内存利用率与超卖上限

> 调研日期：2026-10-20
> 背景：OpenSandbox 部署在节点资源有限的内网 K8s 集群，池化短任务为主，目标是"服务更多用户"优先于单会话时长。引入 KVM/微虚机后端时，需要判断它在多租户密度上相对现有加固容器的真实代价。本文只讨论内存，CPU、IO、启动延迟不在范围内。
> 数值口径：除注明"本仓代码"外，均为公开资料与机制推导，**未在本仓集群实测**；实测项见第七节。

## 一、口径定义

- **all-in-one 加固容器**：单镜像包含 execd + 业务运行时；加固靠非 root、drop caps、seccomp、no-new-privs（必要时 bwrap 隔离会话），不引入 per-sandbox 常驻边车。与宿主共享内核。
- **微虚机**：Firecracker / Kata-QEMU / Kata-Firecracker，每沙箱一个 guest 内核，K8s 侧经 RuntimeClass 落到 pod。
- **内存利用率的两个口径**：①配置内存里实际用到的比例（allocation efficiency）；②单节点能承载的租户数（density）。超卖上限是 ② 的政策表达。
- gVisor 属于"共享宿主内核 + 用户态内核"的中间档，per-sandbox sentry 进程有独立开销，本文不展开。

## 二、每租户内存账本

| 账本项 | all-in-one 加固容器 | 微虚机 | 说明 |
|---|---|---|---|
| 进程固定开销 | 约 20–50 MB（execd + 业务进程），经验值 | Firecracker VMM ≤5 MiB；Kata-QEMU 还有 QEMU 进程与 virtiofsd；guest 内核与 init 数 MB 到几十 MB | Firecracker 标称值只含 VMM 线程，不含 guest |
| 实测总开销（128 MB 容器，Kata） | 无此项（同进程树内） | Kata-Firecracker 约 94 MB，Kata-QEMU 约 168 MB | USENIX ATC'22 RunD 论文 |
| K8s 记账惯例 | limits 与 requests 相等，或 requests 取 limits 的 60–70% | RuntimeClass `overhead` 常见按 130Mi 配置；本仓 Windows QEMU profile 固定加 2 GiB | 本仓 `windows_profile.py:35`、`:237` |
| 内核内存 | 全节点一份 slab / 页表 / 网络栈，按租户摊薄 | 每个 guest 一份，租户数线性叠加 | guest 内核内存不可 balloon |
| 镜像与二进制页缓存 | 同 inode 全节点共享一份，可回收 | guest 页缓存私有，N 份 | |
| 共享只读模型/数据集 | host page cache 一份，N 租户约等于 1 份 | 普通 virtiofs 会拷进各 guest RAM，N 份；只有 virtiofs-DAX 共享 host 页缓存，且该机器不能 checkpoint | Firecracker 不提供 virtio-fs |
| 弹性回收 | cgroup 直接回收 page cache；无 swap 时 anon 不可回收 | balloon / free page reporting，需 guest 驱动配合，粒度粗、有延迟 | |
| 预热池成本 | N 个预热 pod 只占进程 RSS | N 个预热实例各占配置 RAM（snapshot + UFFD 懒加载除外） | 池化模式下这是容量墙 |

## 三、利用率差在哪

1. **固定开销占比随负载变小而放大**：256 MiB 工作负载下，容器约 300 MB/租户，Kata-QEMU 约 390 MB/租户，同节点租户数差约 30%。短小任务为主的场景，这一档损失最明显。
2. **相同镜像的页缓存共享**：短任务反复跑同一镜像，容器只热一份页缓存；微虚机每个 guest 各自缓存，N 份。
3. **共享只读大模型是分水岭**：4 GiB 模型，容器全节点只占 1 份；微虚机没有 DAX 就是每租户 4 GiB，直接决定节点能装几个租户。
4. **分配 vs 实用**：微虚机启动即按配置占住 guest RAM，balloon 有回收延迟；容器按需 RSS，分配值即上限。
5. **池化预热的隐性占用**：fsb 预热的是完整实例，每个都占 guest RAM；容器预热只占进程常驻内存。

## 四、超卖上限

安全超卖比近似为：

```
R_safe = 节点可分配内存 × (1 − 系统预留) / Σ(每租户不可回收内存)
```

分子两边相同，分母构成不同。容器里可回收的是宿主 page cache（镜像层、共享模型、文件读写），回收代价是 IO 延迟；微虚机里可回收的只有 guest 空闲页和 guest page cache，且必须有 balloon 驱动配合。

| 维度 | all-in-one 加固容器 | 微虚机 |
|---|---|---|
| 结构性上限（无 swap、无 balloon） | 约 1.0（anon 不可回收） | 1.0（guest RAM 全额计入） |
| 存在可回收内存时 | 1.2–1.5× | balloon / free page reporting 下 1.2–1.5×；snapshot + UFFD 冷池可更高，但热起来即回落 |
| 调度器口径 | requests < limits 即超卖（Burstable），按 requests 装箱 | 同样只能靠写低 requests；RuntimeClass overhead 必须计入，且为静态值 |
| 回收触发 | cgroup `memory.high` 节流、`memory.max` OOM、kubelet 驱逐 | balloon 目标值、host OOM killer |
| 穿帮后果 | cgroup OOM 杀沙箱内进程；节点压力下驱逐 Burstable pod | host OOM 杀 VMM 进程，整台 VM 报废；fsb 一个 Fastlet pod 内多 runtime，整个 pod 的租户一起失效 |
| 不可回收的放大项 | 每沙箱进程 RSS | 每 VM guest 内核 + VMM + 共享数据副本 |

### 4.1 算例

64 GiB 节点，系统预留 8 GiB，可分配 56 GiB，每租户配置 512 MiB：

- **容器**：requests 取 70% = 358Mi，按 requests 可装 ~160 个；平均使用 60%（307Mi）时实际可跑 ~185 个，超卖约 1.35×。继续加密度就要压 page cache，表现为 IO 抖动。
- **微虚机无 balloon**：512Mi + 约 30 MB 开销 = 542Mi，可装 ~105 个，超卖 1.0×。
- **微虚机有 balloon（假设实测回收 40%）**：等效 337Mi，可装 ~170 个。但 balloon 回收的是 guest 缓存，任务真用满时只剩 host OOM 一条路，且杀的是整台 VM。
- **共享 4 GiB 模型**：容器在 56 GiB 里固定占 4 GiB，余量仍可跑 100+ 小租户；微虚机无 DAX 时每租户 +4 GiB，最多约 12 个租户，密度断崖式下跌。

### 4.2 微虚机在 K8s 下更难超卖的原因

- 调度器只认 requests；低报等于用主机 OOM 兜底，缺少 cgroup 级别"只杀这个租户"的手段。
- RuntimeClass overhead 是静态值，不随 balloon 回收动态下调。
- 本仓 fsb 后端直接拒绝 `resourceRequests`（`create_mapping.py:292`），资源由 `SandboxPool.spec.sandboxResources` 固定，该路径的上限就是 1.0。
- 本仓 Windows QEMU profile 已经采用"guest 内存 + 2 GiB 固定开销"再上报 K8s 的做法（`windows_profile.py:35`、`:237`），Linux 微虚机同理，只是开销数值不同。

## 五、本仓落点

1. **默认零超卖**：`provider_common.py:180-191` 在未传 `resourceRequests` 时把 requests 设为 limits。超卖的唯一开关是创建参数的 `resourceRequests`，spec 已明确其 Burstable 语义（`specs/sandbox-lifecycle.yml:1899-1905`）。
2. **加固容器仍是主路**：execd-init 的 caps/seccomp 地板是零常驻内存开销（见 [execd init 实施指导](opensandbox-execd-init-rollout-guide.md)）；同时避免 per-sandbox 边车，egress 边车每沙箱多一份内存占用（见 [NetworkPolicy vs egress 边车](opensandbox-k8s-networkpolicy-vs-egress-sidecar.md)）。
3. **微虚机只用于强隔离池**：容量按 1.0 排期，RuntimeClass overhead 或池模板资源显式加固定开销；有共享模型/数据集的租户留在容器池，或给微虚机池配 DAX。
4. **预热池按"实例数 × 固定开销"算墙**：这与 Pool 容量四参数是两套账，规划时不能只按 poolMax × 单沙箱内存算。

## 六、建议

| 场景 | 选择 | 理由 |
|---|---|---|
| 短任务、小负载、追求每节点用户数 | 加固容器 | 固定开销低，页缓存全节点共享 |
| 共享大模型/数据集的批量任务 | 容器池 | 一份页缓存；微虚机需 DAX 且牺牲 checkpoint |
| 不可信代码、强隔离/合规租户 | 微虚机 | 接受 1.0 基线与每 VM 固定开销 |
| 长会话、需要 pause/resume | Kata/VM | 容器不具备快照语义 |

参数建议：

- 容器池 requests 取 limits 的 60–70%，按 1.3–1.5× 规划；`memory.high` 设在 limits 附近做节流，配合节点内存水位告警。
- 微虚机池 requests = limits；balloon 仅在 M4 实测出回收率后启用，且只把回收量当缓冲，不当承诺容量。
- 两类池都留出系统预留，不要把 kube/system reserved 算进可分配内存。

## 七、待实测

沿用 [smolvm 可行性分析](opensandbox-smolvm-libkrun-runtime-feasibility.md) 的 M4/M5 口径，补充两项：

| 编号 | 验证项 | 产出 |
|---|---|---|
| M5 | 单 VM 空载 RSS + 1 GiB 分配的边际成本（Firecracker、Kata-QEMU 各一组） | 每 VM 固定开销 |
| M4 | balloon 在目标内核上的实际回收率与延迟；requests=limits 与 requests<limits 两种记账下的净密度 | 可用的超卖系数 |
| C1 | 同镜像 100 沙箱并发时，容器 vs 微虚机的宿主 RSS 曲线（含 page cache） | 页缓存共享收益 |
| C2 | 4 GiB 只读模型 × 20 租户，容器 / virtiofs / virtiofs-DAX 三种形态的宿主内存与吞吐 | 共享数据的放大系数 |

## 参考

- Firecracker SPECIFICATION：VMM 线程内存开销 ≤5 MiB（<https://github.com/firecracker-microvm/firecracker/blob/main/SPECIFICATION.md>）
- RunD（USENIX ATC'22）：Kata-Firecracker / Kata-QEMU 对 128 MB 容器的内存开销 94 MB / 168 MB
- Kata Containers virtio-fs how-to：每 pod 一个 `/dev/shm` 后备内存对象
- Kubernetes RuntimeClass `overhead`：常见按 130Mi 计入 Kata pod
- 本仓：[smolvm 可行性分析](opensandbox-smolvm-libkrun-runtime-feasibility.md)、[KVM/microVM 远程存储挂载形态选型](opensandbox-vm-microvm-remote-storage-mount-forms.md)、[execd init 实施指导](opensandbox-execd-init-rollout-guide.md)、[容量规划与压测 SOP](opensandbox-capacity-planning-and-loadtest-sop.md)
