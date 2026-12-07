---
name: pool-deploy-mode-config-reference
description: 按池部署模式整理真正可用的配置：五类配置载体矩阵、四类池（短任务共享/部门专属/长会话/敏感）配置骨架、不可用项清单与验收
type: project
---

# 池部署模式配置清单（真正可用版）

> 整理日期：2026-09-11，基线 `upstream/main`。"真正可用" = 上游已实现且经文档/实测确认的配置路径；标注 ⚠️ 的为易错项，标注 ❌ 的为不可用项。
> 全链路机制见[池模式调谐与运行时优化指导](opensandbox-pool-tuning-and-assign-guide.md)；完整池模板见[池部署核心配置](opensandbox-pool-deploy-core-config-guide.md)与[边车组件指导](opensandbox-pool-sandbox-sidecar-components-guide.md)。

## 一、五类配置载体（先分清"什么在哪配"）

| 载体 | 能配什么 | 不能配什么 |
|---|---|---|
| ① server pool API（`POST/PATCH /pools`） | create：`name` + `template` + `capacitySpec` 四参数；update：**仅 `capacitySpec`**（`pool_service.py:232` 实测只 patch 这四字段） | ❌ `recycleStrategy`/`scaleStrategy`/`updateStrategy`/Pool labels——API 不透出；❌ **模板不可经 update 更新**（只能 CR 或重建） |
| ② Pool CR 直写（kubectl/流水线） | ①的全部 + `recycleStrategy.type`、`scaleStrategy.maxUnavailable`、`updateStrategy.maxUnavailable`、`metadata.labels`（路由/netpol 匹配面）、Restart 注解（见 §二） | ❌ 不能改分配算法（在载体③） |
| ③ 控制器 ConfigMap `pool-assign-profiles`（**控制器自身 namespace**，即 `POD_NAMESPACE`） | 分配 Profile：谓词列表、打分器与策略（LeastAllocated/MostAllocated）、pluginConf；informer 热加载 | ❌ 多 profile 无选择入口，`poolRef="*"` 恒用 `default` |
| ④ server 运行时配置 | `runtime.execd_run_as_init`、`[docker] sandbox_env`（TOML 注入）、`batchsandbox_template_file`（K8s 模板 extras：挂载/ConfigMap） | ❌ 分配策略、池策略（属②③） |
| ⑤ 业务申请字段（create sandbox） | `extensions.poolRef`（池名/"*"）、`labels`（路由+netpol 匹配面）、`entrypoint`/`env`（taskTemplate 分配时注入）、`expires_at` | ❌ `volumes`/`networkPolicy`/`platform`（池模式直接报错）；❌ image/resource/nodeSelector（不参与谓词比对，spec.template 为空） |

**总原则：容量找①，策略找②，分配找③，安全基线找④，路由与注入找⑤。**

## 二、模式 A：主力短任务共享池（默认形态）

> 目标：多业务共用、用完即焚、Delete 回收、netpol 基线隔离。

**建池（载体①，可全部走 API）**：

```yaml
# POST /pools
name: shared-short-task
template: <完整池 pod 模板，见 pool-deploy-core-config-guide：main + task-executor + 2 个 installer initContainer>
capacitySpec: {bufferMin: 5, bufferMax: 15, poolMin: 5, poolMax: 40}
```

**配套**：

- 回收策略不配 = 默认 `Delete`（推荐，状态归零）。
- netpol 隔离：模板打 `sandbox.opensandbox.io/pool-name` 类 label（controller 也会自动注入池名 label），策略按 `Exists` 圈定——见[netpol 验证报告](opensandbox-egress-netpol-vault-verification.md)的可复用 YAML。
- 业务侧统一 `extensions.poolRef: "*"`，不感知池名。
- 分配不动 Profile（默认 = 4 谓词 + LeastAllocated）。

**验收**：池水位监控接入（[SOP](opensandbox-pool-monitoring-alerting-sop.md)）；`Available` 长期贴 bufferMin → 调参。

## 三、模式 B：部门专属池（多池 + 语义路由）

> 目标：按部门/会话类型分池，配额独立，业务用 label 路由。

**第一步：启用 labelselector 谓词（载体③，一次性）**——改控制器 namespace 的 `pool-assign-profiles`：

> **谓词列表的角色区分（勿删）**：`image`/`resource`/`nodeselector` 三个谓词在 server 池模式申请上因 spec.template 为空而直通，但它们是**防错路由的安全网**——任何带完整 `spec.template` + `poolRef: "*"` 的 BatchSandbox CR（平台编排/手写 CR 场景）会被它们逐条拦截错配。保持默认启用、零成本，**需要新配的只有 `labelselector`（路由开关）**；不要为了"精简配置"把安全网谓词删掉。

```yaml
data:
  profiles: |-
    [{
      "name": "default",
      "plugins": {
        "predicate": ["capacity", "image", "resource", "nodeselector", "labelselector"],
        "score": [{"name": "resbalance", "weight": 100}]
      },
      "pluginConf": [
        {"name": "resbalance", "args": {"strategy": "LeastAllocated"}},
        {"name": "labelselector", "args": {"keys": ["opensandbox.io/pool-tier"]}}
      ]
    }]
```

**第二步：建部门池并打同 key label（载体②，CR 直写）**：

```yaml
apiVersion: sandbox.opensandbox.io/v1alpha1
kind: Pool
metadata:
  name: dept-a-pool
  labels: {opensandbox.io/pool-tier: dept-a}        # ← 路由匹配面，也是 netpol 选择器
spec:
  template: <部门模板：镜像/资源/预置挂载按部门>
  capacitySpec: {bufferMin: 3, bufferMax: 10, poolMin: 3, poolMax: 25}
  # 以下策略字段 API 不透出，必须 CR：
  recycleStrategy: {type: Delete}
  scaleStrategy: {maxUnavailable: 2}                 # 小池用绝对数，不用百分比
```

**第三步：业务申请（载体⑤）**：`extensions.poolRef: "*"` + `labels: {opensandbox.io/pool-tier: dept-a}`。

**验收**：同 tier 池间 `Allocated/Total` 偏差；`NoEligiblePoolError` 事件归零（label 不匹配会在事件里逐池给原因）。

## 四、模式 C：长会话池（execd init / PID 1）

> 目标：信号屏蔽、优雅停机、全容器收割。**只对长会话池做**，短任务池明确不做。

**载体④（server 配置）**：

```toml
[runtime]
execd_run_as_init = true          # 全局开关：Docker/Batch 路径注入 EXECD_INIT=1
```

```toml
# isolation TOML（经 ConfigMap 挂载或 sandbox_env 注入 EXECD_ISOLATION_CONFIG）
[hardening]
enabled = true
[landlock]
enabled = true                     # 内核 ≥5.13 才加
```

**载体②（长会话池的 Pool CR 模板，拿满 PID 1）**：

```yaml
spec:
  template:
    spec:
      containers:
        - name: main
          command: ["/bin/sh", "-c", "bootstrap.sh <keepalive/入口>"]
          env:
            - {name: EXECD_INIT, value: "1"}
            - {name: EXECD, value: "/execd"}
```

保留 Restart 回收策略（`kill 1` → execd 转发退出 → kubelet 重启容器的契约上游 e2e 已验证）。

**验收**：capabilities 端点 `hardening.init_mode: pid1`（本模式）/ `subreaper`（server 开关但模板未改的池）；`/code`、PTY、egress MITM CA 回归。

## 五、模式 D：敏感池（网络审查 + 可选 eBPF）

> 目标：FQDN 白名单、内容级审计。成本最高，数量必须最少。

- **egress sidecar**：池模板预置（SOP-D 已实测 S1–S9，见[netpol+vault SOP](opensandbox-egress-netpol-vault-sop.md)），注意 sidecar 加入 `restart-config` 的 `blacklist`（Restart 池）或直接用 Delete 池。
- **netpol**：沿用模式 A 基线 + 更严出站白名单。
- **eBPF（可选）**：模板 env `EXECD=/execd-ebpf` + 容器 `CAP_BPF`+`CAP_PERFMON` + TOML `[ebpf] enabled`——⚠️ 提权与本模式安全目标相悖，仅在取证需求 > 提权顾虑时启用。

## 六、Restart 回收的可调参数（走 Pool 注解，不走 API/CRD 字段）

```yaml
metadata:
  annotations:
    sandbox.opensandbox.io/restart-config: |
      {"blacklist": ["task-executor"], "retryInterval": "30s", "maxRetries": 3}
```

（`restart_default.go`：默认 `kill 1`、30s 间隔、3 次重试、exec 超时 10s；blacklist 排除不需重启的 sidecar。⚠️ 池化 egress sidecar 场景务必把它加进 blacklist，否则回收时 sidecar 被误杀。）

## 七、❌ 不可用/别踩清单

1. ❌ server pool API 配置回收/伸缩/更新策略——不透出，必须 CR。
2. ❌ pool API 的 update 改模板——只 patch capacitySpec；改模板走 CR 或重建（蓝绿）。
3. ❌ 自定义分配 profile 被业务请求选择——`"*"` 恒用 default profile。
4. ❌ 业务请求带 image/resource/nodeSelector "选池"——server 池模式不生成 spec.template，三谓词直通（详见调谐指导 §二）。
5. ❌ ConfigMap 建在沙箱业务 namespace——必须在控制器 `POD_NAMESPACE`。
6. ❌ profile 里写未注册的插件名——静默跳过，改完看控制器日志确认加载。
7. ❌ 池模式请求带 volumes/networkPolicy/platform——server 直接报错。

## 八、分模式验收速查

| 模式 | 关键验收项 |
|---|---|
| A 短任务共享 | 池水位监控、netpol 隔离用例（同 ns 沙箱互拒）、Delete 回收后无残留 |
| B 部门专属 | label 路由命中目标池、跨部门配额互不影响、`NoEligiblePoolError` 归零 |
| C 长会话 | capabilities 端点 `init_mode: pid1`、SIGTERM 优雅停机、`/code`/PTY/MITM CA 回归 |
| D 敏感 | egress FQDN 白名单生效、MITM 内容审计、（若启用）eBPF JSONL 事件落盘外送 |
