---
name: keda-multipool-capacity-scaling
description: KEDA 驱动的 OpenSandbox 多池动态容量调整方案设计（未实施）
type: project
---

# KEDA 驱动的 OpenSandbox 多池动态容量调整方案

> 日期：2026-10-23
> 状态：方案设计（未实施）
> 目标：用 KEDA 的业务事件信号动态分配各 Pool 的容量上限，并在负载活跃期间临时提高 `poolMin`。

分享 HTML 中的原始总览图已保留在仓库，作为多池容量协调的视觉素材；KEDA 接入后的控制链路与池间分配见下方示意图。

![分享 HTML 中的多池容量方案总览图](../docs/public/images/opensandbox-keda-multipool-capacity-overview.png)

## 1. 方案概述

KEDA 读取业务队列、Prometheus 指标或其他事件源，并通过 Kubernetes Horizontal Pod Autoscaler（HPA）调整一个容量目标资源。新增的 Pool 容量控制器读取该目标，把事件需求和集群资源预算换算成各 Pool 的有效 `poolMax` 与临时 `poolMin`。OpenSandbox Pool 控制器继续负责实际 Pod 的创建、分配和回收。

![KEDA 事件到需求单位的信号链](../docs/public/images/opensandbox-keda-demand-signal-chain.png)

*KEDA 读取业务事件，经 HPA 把需求换算成 `PoolAutoscalingTarget` 的副本数。*

![池间容量分配与状态闭环](../docs/public/images/opensandbox-keda-capacity-allocation-loop.png)

*容量控制器在集群预算内分配各池的 `poolMin` / `poolMax`；Pool 控制器据此创建、预热和回收 Pod，并把 Ready 水位回传给控制器。*

容量目标资源是 KEDA 与 OpenSandbox 之间的接口。它暴露 Kubernetes `/scale` 子资源，HPA 写入的副本数表示需求单位；Pool 容量控制器再将需求单位转换为池容量配置。这个副本数专用于表达容量需求，实际运行的沙箱 Pod 数量由 Pool 状态提供。

## 2. 当前能力与实现边界

OpenSandbox Pool 的 `capacitySpec` 提供四个互补的容量参数：

| 参数 | 控制对象 | 在动态方案中的用途 |
|---|---|---|
| `poolMin` | Pool 总规模下限 | 负载活跃期间临时抬高池规模底线，避免容量过早收缩 |
| `poolMax` | Pool 总规模上限 | 按池间需求与资源预算动态调整各池可扩展的上限 |
| `bufferMin` | Ready 且未分配的预热 Pod 下限 | 对启动时延敏感的场景可配合临时提高，增加即时可分配供给 |
| `bufferMax` | Ready 且未分配的预热 Pod 上限 | 控制空闲预热容量和闲时资源开销 |

`poolMin` 控制 Pool 总规模，`bufferMin` 控制空闲 Ready 缓冲。提高 `poolMin` 会让控制器补足总规模；如果业务要求请求到来后立即分配 Ready Pod，还需要结合 `bufferMin` 和实际任务分配情况设计预热策略。

当前 Pool CRD 暴露 `/status`；方案在新增的 `PoolAutoscalingTarget` CRD 上暴露 `/scale`，再由容量控制器解释 Pool 容量字段。KEDA 2.8 支持伸缩带 `/scale` 的自定义资源。仓库已有 KEDA Redis 到 Deployment 的验证记录；自定义目标和多池预算控制仍需单独实现、验证。

## 3. 控制链路

![KEDA 多池容量调整时序](../docs/public/images/opensandbox-keda-control-sequence.png)

*KEDA 发布外部指标，HPA 写入 `/scale` 需求单位，容量控制器读取 Pool 状态并在全局预算内更新各池容量，Pool 控制器执行 Pod 的创建与回收。*

### 3.1 KEDA 负责事件信号

每个池的事件源应能归属到该池，例如标准任务队列对应通用池，计算任务队列对应计算池。队列积压、任务并发数或自定义业务指标可以通过内置 Scaler 提供。若信号需要结合任务类别、池状态或租户优先级计算，可实现 KEDA External Scaler。

多个池共用一个队列时，先按任务类型或业务路由规则拆分需求。让多个池分别读取同一队列深度会重复计算扩容需求。

### 3.2 HPA 写入需求单位

KEDA 的 `ScaledObject.scaleTargetRef` 指向 `PoolAutoscalingTarget`。该资源的 `/scale` 子资源把 `.spec.replicas` 映射为需求单位。比如，Redis 队列有 80 个待处理任务、每个容量单位对应 10 个任务时，HPA 的目标需求约为 8 个单位。

控制器保留两类状态：

- `PoolAutoscalingTarget.spec.replicas`：由 HPA 管理，表示 KEDA 推导的需求单位。
- `PoolAutoscalingTarget.status.replicas`：记录已接受的需求单位，供 HPA 读取当前值。
- 其余 `PoolAutoscalingTarget.status` 字段记录各池目标值、资源预算分配结果和未满足原因。

CRD 的 `/scale` 将 `specReplicasPath` 映射到 `.spec.replicas`，将 `statusReplicasPath` 映射到 `.status.replicas`。`status.replicas` 表示已接受的需求信号，不表示实际 Pool Pod 数量。Pool 的实际规模仍从 Pool 状态读取。需求单位、容量上限和 Ready Pod 数量保持独立语义。

### 3.3 控制器分配池间容量

Pool 容量控制器按以下顺序计算：

1. 读取每个目标的需求单位、关联 Pool 状态和容量策略。
2. 为各池保留基础容量，再按优先级分配弹性资源预算。
3. 按池 Pod 的 CPU、内存等资源请求折算成本，限制集群总预算。
4. 计算每个池的有效 `poolMax`，并将其限制在配置的硬上限内。
5. 在事件活跃期间按需求临时提高 `poolMin`，并确保 `poolMin ≤ poolMax`。
6. 负载回落并经过冷却期后恢复基础 `poolMin`，再按缩容策略回收空闲容量。

池间 `poolMax` 分配控制后续扩容额度。控制器需要结合现有 `bufferMin`、`bufferMax` 和 `poolMin` 规则回收已经创建的闲置 Pod；调整 `poolMax` 本身不会立即释放节点资源。

容量分配器应同时读取 `total`、`allocated`、`available` 和启动中的 Pod 数。启动中的 Pod 不计入 Ready 缓冲；正在终止的 Pod 在删除完成前仍占用 `poolMax` 名额。

## 4. 动态调整规则

每个池保存稳定的策略边界：基础 `poolMin`、基础 `poolMax`、活动期间 `poolMin` 上限、单池硬 `poolMax` 和优先级。控制器使用 KEDA 需求和全局预算计算运行时目标。

| 状态 | `poolMax` | `poolMin` | 处理方式 |
|---|---|---|---|
| 无负载且冷却期结束 | 回到基础值或按全局预算释放弹性额度 | 回到基础值 | Pool 控制器只回收可释放的空闲 Pod |
| 有新负载 | 按目标池需求申请弹性上限 | 提升到活动期间的最低规模 | 先满足基础容量和高优先级池，再分配剩余预算 |
| 需求超过集群预算 | 不超过单池硬上限和全局预算 | 受有效 `poolMax` 限制 | 写入未满足状态并告警，等待后续预算或节点资源 |
| 队列回落 | 冷却与稳定窗口后降低上限 | 冷却期内保持活动底线，期满恢复基础值 | 分阶段减少目标，避免阈值附近抖动 |

一种初始目标计算方式如下：

```text
queuedDemand_i = KEDA 需求单位 × podsPerDemandUnit_i
requiredTotal_i = allocated_i + queuedDemand_i + warmReserve_i
candidateMax_i = max(basePoolMax_i, requiredTotal_i)
effectivePoolMax_i = 经池间预算分配后的上限，且不超过 hardPoolMax_i

activeFloor_i = min(activePoolMinMax_i, requiredTotal_i)
effectivePoolMin_i =
  负载活跃时：min(effectivePoolMax_i, max(basePoolMin_i, activeFloor_i))
  冷却期结束：basePoolMin_i
```

资源竞争时，容量控制器可以降低低优先级池的 `poolMax`，下限为其基础 `poolMin`、现有分配和已承诺补充量所需的容量。`basePoolMax` 表示常规目标上限，`hardPoolMax` 才是单池不可突破的硬上限。


`warmReserve` 是为启动延迟预留的容量。实际参数要用请求到达率、单任务占用时间、Pool Pod 就绪耗时和可接受排队时间压测校准。全局预算按资源请求核算，不能只比较不同规格 Pool 的 Pod 总数。

`poolMax` 是扩容上限。提高它会允许 Pool 控制器继续创建 Pod，实际 Ready 数仍取决于节点、配额、调度约束和 Pod 启动时间。降低它会限制后续创建；Pool 控制器按 `bufferMin`、`bufferMax` 和 `poolMin` 计算缩容目标，只删除可回收的空闲 Pod，正在分配的沙箱按原生命周期运行。需要加快池间的实际资源交接时，应配套调整空闲缓冲目标或实现明确的缩容目标，并验证删除节流和容量保护。

## 5. 配置草案

以下资源名和字段是建议新增的接口示例，当前仓库尚未定义 `PoolAutoscalingTarget`。

```yaml
apiVersion: capacity.opensandbox.io/v1alpha1
kind: PoolAutoscalingTarget
metadata:
  name: standard-a-demand
  namespace: opensandbox
spec:
  replicas: 0 # 由 KEDA 生成的 HPA 通过 /scale 更新
  poolRef: standard-a
  policy:
    basePoolMin: 10
    activePoolMinMax: 60
    basePoolMax: 100
    hardPoolMax: 300
    podsPerDemandUnit: 1
    warmReserve: 20
    priority: 100
```

KEDA 的 `ScaledObject` 可采用以下结构。实际 `PoolAutoscalingTarget` 必须有匹配的 `/scale` 子资源定义，且 `maxReplicaCount` 要与策略的需求单位一致。`maxReplicaCount` 限制需求信号范围，单池硬上限仍由 `hardPoolMax` 控制。

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: standard-a-event-scaler
  namespace: opensandbox
spec:
  scaleTargetRef:
    apiVersion: capacity.opensandbox.io/v1alpha1
    kind: PoolAutoscalingTarget
    name: standard-a-demand
  minReplicaCount: 0
  maxReplicaCount: 300
  pollingInterval: 15
  cooldownPeriod: 300
  triggers:
    - type: redis
      metadata:
        address: redis.keda.svc:6379
        listName: standard-task-queue
        listLength: "10"
```

这里 `listLength: "10"` 表示每个需求单位对应 10 个排队任务。这个值应通过实际任务并发和处理时长压测确定。KEDA `cooldownPeriod` 控制从活动态回到零的等待时间；HPA 的缩容稳定窗口控制 1 到 N 的缩容节奏，两者需要一起调试。

## 6. 多池预算与行为示例

假设集群允许用于池化沙箱的弹性预算为 1,000 个标准资源单位，通用池、计算池和隔离池的 Pod 规格不同。容量控制器先预留三个池的基础需求，再根据事件负载、优先级和每个 Pod 的资源请求分配剩余预算。

| 池 | 基础 `poolMin` | 常规 `poolMax` | 高峰分配的 `poolMax` | 活动期间 `poolMin` |
|---|---:|---:|---:|---:|
| 通用池 A | 10 | 100 | 300 | 60 |
| 计算池 B | 10 | 50 | 120 | 30 |
| 隔离池 C | 5 | 30 | 20 | 5 |

高峰期，控制器把隔离池 C 的弹性上限从 30 收到 20，为需求更高的通用池 A 和计算池 B 腾出后续扩容额度。池 C 的实际使用与已承诺补充量应能在 20 个 Pod 内收敛；活动沙箱继续运行。已有空闲 Pod 会按 Pool 的缓冲缩容规则逐步回收，因此新的弹性额度转化为实际节点资源需要等待缩容完成。表中数值只展示池间分配关系，不代表实测值。全局预算按各池 CPU、内存等资源请求折算。预算不足时，控制器按优先级收缩弹性上限，并在目标状态中记录未满足的需求。活动池的 `poolMin` 不能超过它最终获得的 `poolMax`。

## 7. 保护规则与运维边界

- **单一写入方**：动态策略由容量控制器管理。若 GitOps 管理 Pool CR，需要为动态容量字段定义明确的字段所有权或忽略规则，避免配置回写覆盖控制器目标。
- **保留硬上限**：每池设置硬 `poolMax`，全局预算按 CPU、内存、GPU 等资源请求核算，并保留系统组件和其他工作负载的资源余量。
- **保护现有任务**：负载下降时降低弹性上限，再依据缓冲目标回收空闲 Pod；需要快速交接资源时同步调整缩容目标。已分配沙箱继续按原 Pool 生命周期运行。
- **防止重复扩容**：同一业务队列只映射到一个需求目标，或先完成任务分类再拆到多个池。
- **设定回落保护**：分别配置扩容阈值、缩容稳定窗口、冷却时间和每轮容量变化上限。
- **处理目标删除**：删除 `ScaledObject` 或容量策略时，控制器应先恢复该池基础容量，再清理目标对象，避免遗留临时 `poolMin`。
- **观测实际供给**：同时监控 KEDA/HPA 目标值、Pool `total`/`allocated`/`available`、Pending 和 Terminating Pod、创建失败、队列等待时间及节点资源余量。


