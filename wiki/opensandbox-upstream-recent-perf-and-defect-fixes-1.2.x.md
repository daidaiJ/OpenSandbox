---
name: upstream-recent-perf-and-defect-fixes-1.2.x
description: 上游 1.2.0 / 1.2.1-rc.1 窗口内性能与缺陷修复盘点，以及 fork 跟版优先级
type: project
---

# 上游近期性能问题与缺陷修复调研（1.2.0 / 1.2.1-rc.1 窗口）

| 项 | 内容 |
|---|---|
| 背景 | 本 fork 的上游基线停在 2026-10-14，此后上游连发 1.2.0（2026-10-27）与 1.2.1-rc.1（2026-11-04），含大量性能修复与缺陷修复。本文盘点窗口内上游到底修了什么、哪些已在 fork、哪些必须跟版 |
| 窗口 | 2026-09-26 ～ 2026-11-06（merged PR 400 条，`gh` 单次上限）；重点为 **2026-10-14 之后**的 261 条 |
| 结论 | 与我们直接相关的两处 **P0**：① server 的 informer 写操作整表失效（每次续约即触发，读全部打 apiserver → 429，上游 11-05 才修）；② BatchSandbox pod 默认 `restartPolicy` 缺失导致「主容器崩溃被报成 Succeed」（上游 10-15 修）。另有 10 余项 P1/P2 性能与排障修复未进 fork（见 §四） |
| 依据 | 上游 release notes `docs/releases/1.2.0.md`、`1.2.1-rc.1.md`；PR 正文/文件清单（`gh pr view`）；**本地 fork 代码逐行核对**（行号见正文）；`git rev-list --count HEAD..upstream/main` = 0 ⇒ fork 的上游基线 = `d87a5c9c`(2026-10-14) |
| 日期 | 2026-11-06 |

## 一、口径与统计

- **fork 侧现状**：`HEAD` = 上游 `main@d87a5c9c`（2026-10-14，≈1.2.0-rc.1 前后）+ 17 个 fork 自有提交（wiki/docs）；helm chart 版本仍是 **1.1.1**。上游 `main` 现为 `588515c5`（2026-11-06）。
- **"在不在 fork"的判定**：`upstream/main` 是 HEAD 的祖先（`git rev-list --count HEAD..upstream/main` = 0），所以**merge 日期晚于 2026-10-14 的 PR 一律不在 fork**；关键项再用本地代码核对机制确认（见各条 `fork 核对`）。
- **选取方法**：窗口内带 `perf` 标签或标题的 PR 只有 **3** 个（#2310 / #2327 / #2360），性能类修复绝大多数藏在 `fix(...)` 里 —— 因此按**机制**（延迟/吞吐/内存/阻塞/缓存/连接池/OOM）判定，而不是看标签。上游两条 release notes 提供了根因与影响面的权威表述，本文以其为骨架，补 PR 级细节与 fork 核对。
- 窗口内体量分布（10-14 之后）：component/server 53、egress 38、execd 35、ingress 9、k8s 9，其余为五个 SDK。

## 二、性能类修复

| PR | 组件 | 现象 / 根因 | 修复与实测数据 | 在 fork？ |
|---|---|---|---|---|
| [#2599](https://github.com/opensandbox-group/OpenSandbox/pull/2599) | server（k8s 运行时） | 每次写成功都调 `informer.invalidate()` 让**整表**缓存失效；watch 循环只在下一轮开头检查该标志，所以要等当前 watch 流结束（默认 `informer_watch_timeout_seconds=60s`）才重 LIST；`_full_resync` 又会在期中有新写时把 LIST 结果丢弃 ⇒ 写入稳定（**续约就够**）时几乎每次 `get`/`list` 都打到 apiserver，最终 429 | 按对象（name+resourceVersion）记录 pending write，其余对象继续走缓存；写入后该对象的读才对穿 | **否**；**fork 核对**：`client.py:206/313/371/395` 四个写入口都调 `invalidate()`；`informer.py:163-172` 置 `_has_synced=False`；`_run` 在 `:179` 检查、`:204` 阻塞在 watch；`_full_resync` 在 `:251-252` 因 generation 变化丢弃快照；续约路径 `update_expiration` → `patch_custom_object`（`batchsandbox_provider.py:685`）⇒ **该缺陷在本 fork 完整存在** |
| [#2571](https://github.com/opensandbox-group/OpenSandbox/pull/2571)（fixes [#2567](https://github.com/opensandbox-group/OpenSandbox/issues/2567)） | controller | 大共享集群（数百 namespace）控制面启动即 OOMKilled：Pod/Job 全集群 watch，`WaitForCacheSync` LIST 全量且反序列化副本常驻；chart 默认 **128Mi** 限制 ⇒ CrashLoop 永不 Ready | 新增 `--namespaces`（逗号分隔，空=全集群）接到 `cache.Options.DefaultNamespaces`；chart 值 `controller.namespaces` | **否**；**fork 核对**：`kubernetes/` 与 `manifests/` 无 `cache-namespaces`/`--namespaces` 痕迹；`manifests/charts/controller/values.yaml:36-38` 仍是 `memory: 128Mi` |
| [#2360](https://github.com/opensandbox-group/OpenSandbox/pull/2360) | Python SDK | 同 `ConnectionConfig` 反复建沙箱时每次重建 transport 并**同步重载 CA 证书**，在 asyncio 并发下阻塞事件循环 | 按 config 缓存已校验 SSL context；上游 release notes 记 **并发下 create P50 改善约 18–28%**（受控 K8s warm-create 对比：同 client Pod、5 Fastlet×4 slot、100 次计时） | 否（若我们压测/业务用 Python SDK，**不升版会系统性高估 create 延迟**） |
| [#2268](https://github.com/opensandbox-group/OpenSandbox/pull/2268) + [#2366](https://github.com/opensandbox-group/OpenSandbox/pull/2366) | server（Docker 运行时） | 代理 endpoint 查询、网络存在性校验、每 PVC `inspect`/`create` 都在 async handler 里**同步**调用 Docker；慢 Docker（如大镜像拉取）会冻住所有请求，包括代理流量 | 移到工作线程并保留租户上下文；卷校验失败仍清理自动创建的卷 | 否（Docker 路径；我们 K8s 主路径为旁路，但 server 同时管 Docker 时会中招） |
| [#2326](https://github.com/opensandbox-group/OpenSandbox/pull/2326) | server（K8s） | 每次 create-gate 检查都同步 CR 读模板 | 模板读改信任 DB 投影 | 否 |
| [#2559](https://github.com/opensandbox-group/OpenSandbox/pull/2559) | server（K8s） | sandbox list 的 metadata 等值过滤在**服务端内存里做**，大 namespace 下先物化全部 workload | 下推到 K8s label selector | 否 |
| [#2519](https://github.com/opensandbox-group/OpenSandbox/pull/2519) | server（代理） | 代理连接池耗尽时先干等 **180s** 再返回 500 | 立即 `503 PROXY_POOL_EXHAUSTED` | 否 |
| [#2310](https://github.com/opensandbox-group/OpenSandbox/pull/2310) | execd | 共享 trust store 下每个 JDK 重复导入 MITM CA | 去重：**4 个 JDK 6.2s → 0.6s** | 否 |
| [#2327](https://github.com/opensandbox-group/OpenSandbox/pull/2327) | egress / fast-sandbox | 建连策略引导链路有冗余 fsync，缺分阶段延迟观测 | 去掉 fsync + 建连分阶段埋点；warm delivery 实测 **<100ms**（fsb 稳态 16–17ms） | 否（我们按既定决策不上 egress sidecar / fsb ⇒ 仅记录） |
| [#2600](https://github.com/opensandbox-group/OpenSandbox/pull/2600) | ingress | 常规路由 + wake 双开时两次 `ParseAndGetRESTConfigOrDie()` 重复注册全局 flag ⇒ 启动 panic `flag redefined: cluster` | K8s config 在 main 初始化一次并传入 | 否（我们不用 wake/fsb 路由） |
| [#2200](https://github.com/opensandbox-group/OpenSandbox/pull/2200) + [#2191](https://github.com/opensandbox-group/OpenSandbox/pull/2191) | execd | `/metrics` 读的是容器内宿主 `/proc`，面板显示的是**宿主机**数值；OOM 无指标 | 有 limit 时改读沙箱自身 cgroup，5s 轮询内核 OOM kill 计数导出 `execd.system.oom.kills` | **是**（10-12 合入）；fork 核对：`components/execd/pkg/cgroupfs/cgroupfs.go` 注释即记「resource metrics 与 OOM watcher 共用一套 cgroup 解析」 |
| [#2199](https://github.com/opensandbox-group/OpenSandbox/pull/2199)（配合 issue [#2197](https://github.com/opensandbox-group/OpenSandbox/issues/2197)） | SDK Go/Python/JS | 客户端池 warmup 的 create 混进 `sandbox.create` 指标，短时长样本与用户创建无法区分 | 抑制 warmup create 的指标 | **是**（10-12 合入，早于基线 10-14） |

## 三、缺陷类修复

### 3.1 K8s 池化 / 控制器（与我们的主路径最相关）

| PR | 现象 | 根因 / 修复 | 在 fork？ |
|---|---|---|---|
| [#2128](https://github.com/opensandbox-group/OpenSandbox/pull/2128) | 池内 BatchSandbox 主容器崩溃后：kubelet 原地重启**抹掉可写层与内存**，而 API 一直报 `Succeed`（issue [#1450](https://github.com/opensandbox-group/OpenSandbox/issues/1450)） | 模板模式 BatchSandbox 默认 `restartPolicy: Never`（模板显式值优先；模板选 `Always`/`OnFailure` 时 provider 启动打警告）。同时使控制器的终态判失败路径可达 | **否**；**fork 核对**：fork 的 `server/.../services/k8s/batchsandbox_provider.py` **不写** `restartPolicy`（仅 `windows_profile.py:180` 设 `Always`）⇒ pod 默认 `Always`；而 `kubernetes/internal/controller/batchsandbox_status.go:185` 的 `terminatedMainContainerFailure` 要求 `pod.Spec.RestartPolicy == Never`，否则直接 `return false` ⇒ **在 fork 上主容器非 0 退出不会判失败，sandbox 被报成功** |
| [#2154](https://github.com/opensandbox-group/OpenSandbox/pull/2154) | 已删除的 sandbox 从生命周期 API 消失（GET 404）时其 pod 仍在跑，替换 sandbox 可能写入同一持久目录 | 删除改前台级联（foreground cascading deletion）+ finalizer：清理期间报 `Stopping`，pod 真消失后才 404 | 否 |
| [#2270](https://github.com/opensandbox-group/OpenSandbox/pull/2270) | shim 写 exit 文件被中途杀掉时，**空 exit 文件被当成 exit 0**，失败/被打断的任务报 `Succeeded` | 空文件不再等价成功 | **否**（10-18 合入，晚于基线 10-14） |
| [#2434](https://github.com/opensandbox-group/OpenSandbox/pull/2434) | K8s create 超时只给一个笼统错误，`ImagePullBackOff`/不可调度无从判断 | 超时信息追加 pod 启动失败原因（含 warning events）后回滚 | 否 |
| [#2238](https://github.com/opensandbox-group/OpenSandbox/pull/2238) | 过了 `spec.expireTime` 但 pod 仍 Ready 的 BatchSandbox 报 `Running` | 改报 `Terminated` / `SANDBOX_EXPIRED`（**行为变更**：把 `Running` 当存活的调用方要改判） | 否 |
| [#2482](https://github.com/opensandbox-group/OpenSandbox/pull/2482) | rootfs 快照 commit 结果缺 digest 时 pause 仍报成功并删 pod，之后每次 resume 永久失败 | 缺 digest 直接判 `CommitResultUnavailable`/`CommitResultIncomplete` + `PauseFailed` 且保留 pod | 否 |
| [#1956](https://github.com/opensandbox-group/OpenSandbox/issues/1956)（已关 2026-09-29） | ImagePullBackOff 等中间失败态 pod 不被替换，池卡死 | 自动替换机制（`pod_recovery.go` 的 admission-reason 判定） | **是**（fork 已有 `kubernetes/internal/controller/pod_recovery.go`） |

### 3.2 server 运行时（Docker 为主，记录备查）

并发正确性族：[#2267](https://github.com/opensandbox-group/OpenSandbox/pull/2267)/[#2281](https://github.com/opensandbox-group/OpenSandbox/pull/2281) 并发 metadata PATCH 报 500 且丢写（issue [#2266](https://github.com/opensandbox-group/OpenSandbox/issues/2266)）、[#2065](https://github.com/opensandbox-group/OpenSandbox/pull/2065) PATCH 复活已删 key、[#2387](https://github.com/opensandbox-group/OpenSandbox/pull/2387) 并发 delete/pause/resume 返回 500（应 404/409）、[#2405](https://github.com/opensandbox-group/OpenSandbox/pull/2405) `createdAt` 变化与 `lastTransitionAt` 陈旧。
状态与数据安全：[#2353](https://github.com/opensandbox-group/OpenSandbox/pull/2353) 镜像被 `docker rmi -f` 后 `GET /sandboxes` 500、[#2403](https://github.com/opensandbox-group/OpenSandbox/pull/2403)（ingress）`//`/`.`/`..` 路径被 301 清洗导致 POST 变 GET、[#2241](https://github.com/opensandbox-group/OpenSandbox/pull/2241) gVisor 快照可能静默丢写改 fail-closed、[#2361](https://github.com/opensandbox-group/OpenSandbox/pull/2361) fsb 快照回复丢失导致产物悬空、[#2363](https://github.com/opensandbox-group/OpenSandbox/pull/2363)/[#2269](https://github.com/opensandbox-group/OpenSandbox/pull/2269) 镜像继承 label 被当成沙箱状态（极端情况重启后 TTL 沙箱被当过期删除）。

### 3.3 execd（沙箱内执行面）

- 会话/PTY 存活：[#2351](https://github.com/opensandbox-group/OpenSandbox/pull/2351) 前台 run 被取消/断连不再连带 SIGINT 整个进程组（会话不再死）、[#2275](https://github.com/opensandbox-group/OpenSandbox/pull/2275) 单行 >16MiB 不再卡死到 24h 超时、[#2399](https://github.com/opensandbox-group/OpenSandbox/pull/2399) 边写脚本边读输出避免管道死锁、[#2362](https://github.com/opensandbox-group/OpenSandbox/pull/2362) shell 退出时保留尾屏输出、[#2376](https://github.com/opensandbox-group/OpenSandbox/pull/2376)/[#2378](https://github.com/opensandbox-group/OpenSandbox/pull/2378) PTY takeover 必发 4001 close frame。
- 大输入/磁盘：[#2400](https://github.com/opensandbox-group/OpenSandbox/pull/2400) 后台代码 >128KiB（Linux 单参数上限）改走 stdin、[#2295](https://github.com/opensandbox-group/OpenSandbox/pull/2295) 输出文件先截断再 unlink（守护进程持 fd 时磁盘隐形增长）、[#2469](https://github.com/opensandbox-group/OpenSandbox/pull/2469) overlay 已删条目不再可见。
- Jupyter：[#2486](https://github.com/opensandbox-group/OpenSandbox/pull/2486) 启动等待从 ~11s 恢复到 ~5 分钟（backoff `Cap` 交互把冷镜像启动判死）、[#2401](https://github.com/opensandbox-group/OpenSandbox/pull/2401) 内核死/断连时结束执行（此前永久挂着靠 SSE ping 续命）。
- 1.2.1-rc.1 追加：[#2433](https://github.com/opensandbox-group/OpenSandbox/pull/2433) 上传原子化（临时文件 + rename，失败不毁原文件；注意配套代价：写不动目录里的可写文件被拒、bind-mount 目标 EBUSY、峰值磁盘 ~3×）。

### 3.4 egress / ingress（记录，多数不适用）

[#2358](https://github.com/opensandbox-group/OpenSandbox/pull/2358) DNS 客户端用 TCP 时上游响应截断（SPF/DKIM TXT）改走 TCP、[#2427](https://github.com/opensandbox-group/OpenSandbox/pull/2427) 最后一个 subject 释放时误删共享 gateway DNS 表、issue [#2221](https://github.com/opensandbox-group/OpenSandbox/issues/2221) vault 在全局可路由 Pod 网络上每请求被重置、[#2513](https://github.com/opensandbox-group/OpenSandbox/pull/2513)/[#2511](https://github.com/opensandbox-group/OpenSandbox/pull/2511) wake 排队预算与启动校验。按我们「池化不用 egress sidecar / 不用 wake」的决策，这一族**不跟**。

## 四、对我们的映射与建议动作

| 优先级 | 修复 | 为什么与我们相关 | 动作 |
|---|---|---|---|
| **P0** | [#2599](https://github.com/opensandbox-group/OpenSandbox/pull/2599) informer 按对象失效 | fork 每次写（**含每次续约**）整表失效；watch 流未结束前缓存不可用（默认 60s），持续写入下 LIST 被反复丢弃 ⇒ 全部读打 apiserver ⇒ 429。我们的续约是常规行为（见 OSEP-0009 落地），必然命中 | 跟版或挑拣该 PR（`k8s/client.py` + `k8s/informer.py`）；短期可先用 `informer_watch_timeout_seconds` 与读限流做缓解 |
| **P0** | [#2128](https://github.com/opensandbox-group/OpenSandbox/pull/2128) `restartPolicy` 默认 Never | fork 上主容器崩溃会被报 `Succeed`（`batchsandbox_status.go:185` 要求 `Never` 才判失败），我们据此做业务成功判定时是错的；且 kubelet 重启会抹可写层。与 [Restart 回收退避调研](opensandbox-restart-recycle-kubelet-backoff-analysis.md) 直接联动 | 跟版；若暂不跟版，至少在池模板显式声明 `restartPolicy` 并让业务按容器退出码判失败 |
| P1 | [#2571](https://github.com/opensandbox-group/OpenSandbox/pull/2571)/[#2567](https://github.com/opensandbox-group/OpenSandbox/issues/2567) controller 缓存作用域 | 我们模型是多部门多 namespace 共享集群；fork chart 仍 128Mi 且无 `--namespaces` ⇒ 大集群启动 OOMKilled 风险 | 跟版；当下至少抬 `controller.resources.limits.memory` 并做启动观测 |
| P1 | [#2434](https://github.com/opensandbox-group/OpenSandbox/pull/2434) + [#2238](https://github.com/opensandbox-group/OpenSandbox/pull/2238) | create 超时排障信息、过期状态语义（过期仍报 Running 会污染我们的水位与 TTL 账） | 跟版；业务侧按新语义调整「Running=存活」判断 |
| P1 | [#2559](https://github.com/opensandbox-group/OpenSandbox/pull/2559) list 过滤下推、[#2519](https://github.com/opensandbox-group/OpenSandbox/pull/2519) 代理池耗尽快速失败 | 大 namespace 下列表放大；代理打满时 180s 挂死会拖垮业务超时预算 | 跟版 |
| P2 | [#2326](https://github.com/opensandbox-group/OpenSandbox/pull/2326)、[#2268](https://github.com/opensandbox-group/OpenSandbox/pull/2268)/[#2366](https://github.com/opensandbox-group/OpenSandbox/pull/2366)、[#2154](https://github.com/opensandbox-group/OpenSandbox/pull/2154)、[#2270](https://github.com/opensandbox-group/OpenSandbox/pull/2270)、[#2482](https://github.com/opensandbox-group/OpenSandbox/pull/2482) | create 路径开销、事件循环阻塞、删除期目录互写、任务假成功、快照不可恢复 | 跟版（一件一批，附回归） |
| P2 | [#2200](https://github.com/opensandbox-group/OpenSandbox/pull/2200)/[#2191](https://github.com/opensandbox-group/OpenSandbox/pull/2191)、[#2199](https://github.com/opensandbox-group/OpenSandbox/pull/2199)、[#2360](https://github.com/opensandbox-group/OpenSandbox/pull/2360) | 指标可信度与口径（沙箱级 CPU/内存而非宿主、warmup 不再污染 create 指标、Python SDK create P50 高估 18–28%）⇒ 直接影响我们的容量画像与压测结论 | 三者中仅 **#2360 需要跟版**；#2200/#2191/#2199 已在 fork（10-12 合入），只需在压测口径里确认它们确实生效 |
| — | egress 侧全部、fsb/wake（OSEP-0024）、gVisor 快照、Kotlin/C#/JS SDK | 我们不上 egress sidecar、不用 fsb/wake、不走 gVisor 快照 | 记录不跟 |

**升级前必读的行为变更**（上游 `1.2.0` Upgrade & Compatibility）：`#2128` restartPolicy 默认改 `Never`（依赖隐式 `Always` 重启的部署必须显式声明）；`#2238` 过期即 `Terminated`；Go SDK 写请求默认不再重试（27 个 POST/PATCH 调用点）；bash session 的 stdout 事件开始携带原始换行（消费方需按 run 拼接）；execd 上传原子化带来的磁盘峰值与 `EBUSY` 边界；Python SSE 静默流 30s 抛 `SandboxTimeoutException`。

## 五、既有清单的状态漂移（顺手刷新）

| 项 | 我们 wiki 里的旧记录 | 现状（2026-11-06 核对） |
|---|---|---|
| [#1730](https://github.com/opensandbox-group/OpenSandbox/pull/1730) 池 pod 刚分配时 execd 未就绪 | `opensandbox-pr1425-k3s-bisect-burst-plan.md` 记「未合」 | **已合**（2026-09-06 关闭） |
| [#1956](https://github.com/opensandbox-group/OpenSandbox/issues/1956) 中间失败态 pod 自动替换 | 未记录 | 已关（2026-09-29），机制在 fork 的 `pod_recovery.go` |
| [#1773](https://github.com/opensandbox-group/OpenSandbox/issues/1773) `upper_max_bytes` 仅分配时检查 | 仍 open | **仍 open**（不变） |
| [#1547](https://github.com/opensandbox-group/OpenSandbox/issues/1547) 调用方幂等 execution create | 仍 open | **仍 open**（不变） |
| [#1423](https://github.com/opensandbox-group/OpenSandbox/issues/1423) / [#1425](https://github.com/opensandbox-group/OpenSandbox/pull/1425) 池缩放振荡 | 已合 | 已合（不变） |

## 六、未验证项与快速复现建议

- 本文的性能/缺陷结论来自上游 release notes + PR 正文 + **fork 代码静态核对**；**未做 fork 侧 A/B 实测**，也没有跑出 #2599 所述的 429 现场。
- 上游 PR 列表受 `gh` 400 条上限截断（窗口起点实际为 2026-09-26），更早的修复未纳入；`gh search issues` 也只在标题粒度筛选，可能漏掉标题不含关键词的缺陷。
- 建议三条低成本复现（均可在 ubuntu k3s 上做，注意不要打到现网服务）：
  1. **#2599**：对同一 sandbox 以 1 次/秒续约 + 并发 list/get，观测 server 到 apiserver 的请求量与 429；预期 fork 上缓存长期不可用（`informer_watch_timeout_seconds` 默认 60）。
  2. **#2128**：建一个主容器 `exit 1` 的 BatchSandbox（不显式写 `restartPolicy`），看 `status` 是否报 `Succeed`；预期 fork 上复现（`terminatedMainContainerFailure` 因 `RestartPolicy != Never` 直接返回 false）。
  3. **#2571**：在 namespace 数较多的集群上按 chart 默认 128Mi 起 controller，观察启动期是否 OOMKilled。

## 关联

- [Restart 回收下连续重启被 kubelet 指数退避](opensandbox-restart-recycle-kubelet-backoff-analysis.md) —— #2128 与 Restart 回收的 `kill 1` 依赖同一套 kubelet 重启语义
- [池 scale-in 自噬触发条件证据链](opensandbox-pool-scalein-trigger-evidence-chain.md)、[PR #1425 A/B 对照验证报告](opensandbox-pr1425-k3s-ab-verification.md)、[PR #1425 二分复现方案](opensandbox-pr1425-k3s-bisect-burst-plan.md)（§5 上游清单需按 §五 刷新）
- [池化模式容量规划与压测 SOP](opensandbox-capacity-planning-and-loadtest-sop.md) —— #2199/#2360/#2200 影响其中延迟与指标口径
- 上游：`docs/releases/1.2.0.md`、`docs/releases/1.2.1-rc.1.md`（原文含全部 PR 链接与实测数字）
