---
name: restart-recycle-kubelet-backoff-analysis
description: Restart 回收策略下连续重启被 kubelet 指数退避拖慢的机制、量化影响与对策
type: project
---

# Restart 回收下连续重启被 kubelet 指数退避：上游事实、量化影响与对策

> **调研问题**：`recycleStrategy: Restart`（池回收时 pod exec `kill 1`，容器退出后由 kubelet 按 `restartPolicy: Always` 拉起）在**同一 Pod 被连续回收**时，会不会被 kubelet 的 CrashLoopBackOff 指数退避拖慢、甚至拖到回收失败？
>
> **结论**：会，而且是结构性的。上游 OpenSandbox 的回收状态机**完全不感知** kubelet 退避：同一 Pod 每被回收一次就多吃一级退避，等待按 `0 → 10 → 20 → 40 → 80 → 160 → 300s(+jitter)` 增长；默认回收预算（30s 间隔 × 3 次）只够撑到**第 5 次左右**，**第 6 次起 `NeedDelete` 兜底删 Pod —— 空转约 90s 后回到 Delete 路径并重建 Pod**，Restart 想省的 churn 一点没省，还赔了 90s 与 exec/patch 开销。
>
> **依据**：`kubernetes/internal/controller/recycle/**`（与 `opensandbox-group/OpenSandbox@main` 内容一致，`git diff --stat HEAD upstream/main -- kubernetes/` 为空；仅行尾差异）、Kubernetes `master` 与 `release-1.30` kubelet 源码、`test/e2e_node/container_restart_test.go`、k3s 节点只读取证。日期：2026-11-06。

## 一、上游事实：回收路径对 kubelet 退避零感知

### 1. 分发与状态机

| 环节 | 事实 | 位置 |
|---|---|---|
| 策略分发 | Pool 无 `recycleStrategy` → Delete；`Restart` → `newRestartRecycler(NewDefaultRestartHandler(...))` | `kubernetes/internal/controller/recycle/recycle_factory.go:29-46` |
| 回收动作 | pod exec 执行 `DefaultRestartCommand = ["kill","1"]`（SPDY），单次 exec 超时 10s | `recycle/restart/restart_default.go:46,56` |
| 重试预算 | `DefaultRetryInterval = 30s`、`DefaultMaxRetries = 3`、`DefaultExecTimeout = 10s` | `restart_default.go:52/54/56` |
| 预算来源 | 可由 Pool 注解 `sandbox.opensandbox.io/restart-config` 覆盖（`retryInterval`/`maxRetries`/`blacklist`/`restartCommand`） | `recycle/restart/interface.go:59` |
| 完成判定 | `evalState`：所有非黑名单容器的 `ContainerID` 变化**且** `State.Running != nil` → Succeeded | 调用 `restart_default.go:209`，实现 `:300-316` |
| 失败兜底 | `RetryCount >= maxRetries` → `StateFailed` → `NeedDelete=true` → Pod 被删 | `restart_default.go:219-227`、`recycle/restart.go`、`pool_controller.go:857` |

三个关键细节：

1. **等待中判不出完成**。退避期间容器状态是 `Waiting: CrashLoopBackOff`，`State.Running == nil` → `evalState` 一直返回 `StateRestarting`，回收只能干等。
2. **`evalState` 在 `maxRetries` 检查之前**（`restart_default.go:209` 先于 `:219`）。所以成功与否取决于"预算耗尽时容器是否已重新 Running"，而不是"退避有没有发生"。这是第 5 次能勉强成功、第 6 次必失败的分界线。
3. **重试打在 Waiting 容器上**。退避窗口内再 exec `kill 1` 只会失败（容器不在 Running），代码只记日志不阻断（`doRetry` 注释与实现 `:279-286`），所以"多打几次"不会加速重启，只是把 `RetryCount` 用掉。

### 2. 覆盖缺口与文档口径

- 递归搜索整个 `recycle/`：**没有**任何 `restartCount`/backoff/等待窗对齐逻辑；重试节奏纯粹由自家 30s 定时决定。
- e2e 只跑**一次**回收周期（`tests/python/tests/test_execd_k8s_restart_recycle_e2e.py:144-201`），断言"restartCount 递增 + Pod 回来 Running"；单测 `restart_default_test.go`（6 个用例）无 restartCount/退避场景。⇒ **连续回收的退避累积既无测试也无文档**。
- 上游公开文档措辞（`docs/architecture/control-plane/operator.md:75`）："`Restart` — containers restart in place: cheaper than a full pod churn"，未提退避代价。
- 上游 issue/PR 检索（`gh search issues`/`gh search prs`：`restart recycle`、`CrashLoopBackOff`、`recycleStrategy`、`restartRecycler`）只有**功能本身**的记录，没有任何讨论触及 kubelet 退避：需求来自上游 issue [#452](https://github.com/opensandbox-group/OpenSandbox/issues/452)（"support pod disposal policy for pooled BatchSandbox deletion"，语义即 `Restart`=回池、`Delete`=默认删），原生实现由本仓 history 里的 `30b0b69a feat(k8s): add recycle handler;refactor allocator` 一次性带入（含 `kubebuilder:default=Delete`）；外部同向 PR [#557](https://github.com/opensandbox-group/OpenSandbox/pull/557) 被"已由 main 覆盖"关闭。
- 本仓 `kubernetes/` 树与 `upstream/main` 一致（`git diff --stat HEAD upstream/main -- kubernetes/` 为空）。⇒ **上游既没修过、也没记过这个问题。**

## 二、kubelet 侧机制（为什么必然被拖慢）

| 项 | 事实 | 依据 |
|---|---|---|
| 初始间隔 | 10s | `pkg/kubelet/kubelet.go:174` |
| 上限 | 300s（默认） | `kubelet.go:167` + `pkg/kubelet/apis/config/v1beta1/defaults.go:45` |
| 增长方式 | ×2，到上限封顶 | `staging/src/k8s.io/client-go/util/flowcontrol/backoff.go:96`（`Next`） |
| 触发点 | 容器 `ContainerStateExited` 后再次重启 | `pkg/kubelet/kuberuntime/kuberuntime_manager.go:1845`（调用）、`:2104-2136`（`doBackOff`） |
| 是否看退出码 | **不看**：`doBackOff` 只匹配"已退出"状态；`restartPolicy: Always` 下 `ShouldContainerBeRestarted` 无条件重启 | `kuberuntime/helpers.go:123`（状态映射）＋`pkg/kubelet/container/helpers.go:90-126` ⇒ `kill 1` 即使 PID 1 **干净退出（code 0）同样计入退避** |
| 生效窗口 | `IsInBackOffSince(key, FinishedAt)`：距上次容器退出不足当前退避窗则**不重启**，返回 `CrashLoopBackOff` 错误与到期时刻 | `backoff.go:119`、`kuberuntime_manager.go:2123-2131` |
| 到点重排 | pod worker 按 `MinBackoffExpiration` 精确排到到期时刻，并加 **≤50% jitter** | `pkg/kubelet/pod_workers.go:1549-1557`、`:339` `workerBackOffPeriodJitterFactor = 0.5` |
| 计数器复位 | 需容器**连续运行 > 600s（10 分钟）**，否则单调增长 | `kubelet.go:1111-1114`（`HasExpiredFunc` 硬编码 600s） |
| 计数键 | hash(Pod 名, ns, **Pod UID**, 容器名, 镜像, resources) → 换 Pod（新 UID）即清零 | `kuberuntime/helpers.go:193-210` |

**强制等待序列**（上游 e2e 断言，默认配置）：

```
0s, 0s, 10s, 30s, 70s, 150s, 310s   ← 累计"重启发生"时刻，test/e2e_node/container_restart_test.go:60
⇒ 第 n 次重启前的等待 = 0, 0, 10, 20, 40, 80, 160, 300(封顶) + ≤50% jitter
```

同文件另三组配置（正是可用的缓解手段，均有实测断言）：`maxContainerRestartPeriod=30s` → `0,0,10,30,60,90…`（等待恒 ≤30s，`:85`）；`ReduceDefaultCrashLoopBackOffDecay` → 同曲线、上限 60s（`:109`）；`maxContainerRestartPeriod=1s` → `0,0,1,2,3,4…`，5 分钟 298 次重启（`:135`）。

**配置面与版本门槛**：

| 开关 | 版本状态 | 作用 |
|---|---|---|
| `KubeletCrashLoopBackOffMax` gate | 1.32 alpha（默认关）→ **1.35 beta（默认开）**：`pkg/features/kube_features.go:1625-1628` | 允许设置 `crashLoopBackOff.maxContainerRestartPeriod`，取值校验 **[1s, 300s]**（`apis/config/validation/validation.go:265`）⇒ 可以把上限**调小** |
| `ReduceDefaultCrashLoopBackOffDecay` gate | 1.33 alpha，默认关：`kube_features.go:1867-1869` | 初始 1s、上限 60s（`kubelet.go:171/178`） |
| **我们的 k3s v1.30.5** | 两个 gate 均不存在；`kubeletconfig` 无 `crashLoopBackOff` 字段（该分支 grep 计数 0） | `klet.backOff = flowcontrol.NewBackOff(10s, 300s)`（release-1.30 `kubelet.go:192/:856`），`SyncPod(..., kl.backOff)`（`:1982`）⇒ **本集群只能吃默认 10s→300s，没有任何旋钮** |

**现场旁证**（本次只读取证，node 103 / k3s v1.30.5）：`apisix-ingress-controller` 容器 `ATTEMPT=531`，最新容器 17 秒前启动、上一个容器 **7 分钟前**退出 —— 即该 Pod 已进入 300s 上限稳态（300s + ≤50% jitter ⇒ 300–450s），与上表推导吻合。

## 三、叠加回收状态机：单 Pod 回收能力上限 ≈ 5 次

同一 Pod 首次分配后连续释放回收，默认 30s / 3 次预算（重试节点 t≈0、30、60，判定节点 t≈0/30/60/90…）：

| 第 n 次回收 | kubelet 强制等待 | 回收实际耗时 | 结局 |
|---|---|---|---|
| 1 | ~0s | 秒级 | Succeeded（= 上游 e2e 覆盖的那一种） |
| 2 | 10s | ~10–15s | Succeeded |
| 3 | 20s | ~20–25s | Succeeded |
| 4 | 40s | ~40–45s（t=30 的重试打在 Waiting 容器上，只记日志） | Succeeded |
| 5 | 80s | ~80–90s，**贴着预算**：t=90 判定时 `evalState` 先看到容器已 Running | Succeeded（临界） |
| 6 | 160s | t=0/30/60 三次预算耗尽；t≈90 时容器仍 Waiting ⇒ `RetryCount(3)>=3` → `StateFailed` | **NeedDelete → Pod 被删**：空转 ~90s 后回到 Delete 路径 + 重建 Pod |
| 7+ | 300s(+≤150s jitter) | 同上 | 同上 |

由此得到三点：

1. **Restart 的收益随 Pod 年龄衰减**：同一 Pod 约 5 次后必然退化为 Delete，甚至更差（多赔 ~90s 空转与 exec/annotation 开销）。判据是"单 Pod 生命周期内被回收几次"，而不是"池里 Pod 数量"。
2. **高 churn 短任务池必然踩天花板**：计数器复位需容器连续运行 >10 分钟，而回收就是杀容器；单 Pod 周期间隔远小于 10 分钟时永远吃不到复位。这正好落在我们"短任务为主"的主路径上。
3. **池水位账要用新口径**：退避期间该 Pod 的 `alloc-release` 记录未完成（`allocator.go:104` 过滤已释放 Pod），既不可再分配、也不计可用容量；占用窗口是 0/10/20/40/80s，而不是 `issues/2026-09-10-recycle-strategy-comparison.md` 里写的"容器重启约 1-3s"（那只成立于第一次回收）。

## 四、对策

| 方案 | 适用 | 代价 / 限制 |
|---|---|---|
| **A. 调小 kubelet 上限**：≥1.35 直接设 `crashLoopBackOff.maxContainerRestartPeriod: 30s`；1.32–1.34 需另开 `KubeletCrashLoopBackOffMax` gate | 唯一能把等待压回回收预算内的办法（等待 ≤30s vs 重试间隔 30s，e2e 实测 `0,0,10,30,60,90…`） | 节点级参数（同节点所有 Pod 生效）；**v1.30.5 集群不可用，需先升级 k8s/k3s** |
| **B. 开 `ReduceDefaultCrashLoopBackOffDecay`**（1.33+ alpha：初始 1s、上限 60s） | 不想改上限数字，想缩短整体曲线 | 60s 上限仍超过 30s 间隔 ⇒ 要同时放宽池注解预算；且本集群同样不可用 |
| **C. 放宽回收预算**：Pool 注解 `sandbox.opensandbox.io/restart-config` → `retryInterval: 60s, maxRetries: 6`（要完全避开封顶删除需覆盖 300s+jitter） | 不想动 kubelet | 只治"被迫删 Pod"，不治等待：Pod 占用窗口依旧是 0→300s，池容量账不会变好 |
| **D. 高 churn 短任务池继续用默认 `Delete`** | 与我们既定选型一致 | 放弃 Restart 的解耦收益；churn 问题的正解仍在池侧（`issues/2026-09-10-pool-pending-scalein-churn.md`） |
| **E. fork 侧改回收语义**（未实施，需设计）：① `evalState` 把"restartCount 已递增 + `Waiting(CrashLoopBackOff)`"视为回收已提交，余下交给 kubelet 到点拉起；② `restartCommand` 改为"在容器内换掉 PID 1 承载的工作负载"（supervisor 重拉），从根上绕过 kubelet 退避 | 想让 Restart 在无 kubelet 旋钮的集群上真正可用 | ① 会把"容器尚未 Running"的 Pod 交回池子，需要分配侧的等待/校验语义；② 需模板内进程管理改造，且与 execd-as-init（OSEP-0018）拓扑冲突，属于单独设计 |

## 五、未验证项与实测配方

本次会话**无法取集群实测**：103（k3s agent）无 kubeconfig（`kubectl` 报 `an error on the server ("unknown")`），105（k3s server）`sudo` 需要交互密码；为避免在共享集群上做未授权变更，未做落地实测。上文 kubelet 序列来自上游 e2e 断言 + 源码，并叠加了 103 上 531 次重启的旁证。

待实测（同一 k3s 上约 10 分钟，建议先确认没有其它压测在跑）：

1. 建 `Restart` 池（`recycleStrategy.type: Restart`，`poolMin=poolMax=bufferMin=bufferMax=1`），Pod 固定到 worker 103；模板镜像用节点上已有的 `busybox`，PID 1 捕获 SIGTERM 后 exit 0：`sh -c 'trap "exit 0" TERM; while :; do sleep 1; done'`。
2. 循环 8 次：`kubectl exec … -- kill 1` 后记录 `status.containerStatuses[0].lastState.terminated.finishedAt` 与下一次 `state.running.startedAt`，差值即 kubelet 强制等待；同时记录 `restartCount` 与 `state.waiting.reason`。
3. 期望值：等待依次 ≈ 0/10/20/40/80/160；第 6 次前后控制器日志出现 `max retries (3) exceeded` 且 Pod 被删除。若实测序列表现早于/晚于预期，按实测修正 §三 的表。
4. 旁证工具：`crictl ps -a` 的 `ATTEMPT` 列直接反映同一 Pod 内某容器的历史重启次数（本次即用它核对 103 上的 531 次重启）。

## 关联

- `issues/2026-09-10-recycle-strategy-comparison.md` —— 回收三策略对比；本文修正其"容器重启约 1-3s"的延迟口径（仅第一次回收成立）
- `wiki/opensandbox-pool-mode-volumes-and-storage-practice.md`、`wiki/opensandbox-pool-deploy-mode-config-reference.md`（§六）—— Restart 可调参数与数据残留坑
- `wiki/opensandbox-execd-init-rollout-guide.md` —— execd-as-init 与 `kill 1` 契约
- 上游代码/文档：`docs/architecture/control-plane/operator.md`、`kubernetes/test/e2e/testdata/pool-with-recycle.yaml`
- k8s 上游：`test/e2e_node/container_restart_test.go`、`pkg/kubelet/kuberuntime/kuberuntime_manager.go`、`pkg/kubelet/pod_workers.go`、`staging/src/k8s.io/client-go/util/flowcontrol/backoff.go`
