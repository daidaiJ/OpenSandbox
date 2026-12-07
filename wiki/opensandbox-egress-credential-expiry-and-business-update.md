---
name: egress-credential-expiry-and-business-update
description: 非边车共享 egress 网关下，限时凭证（OAuth/STS/App token/短期身份令牌等）的核心理论、开源沙箱边界守卫对照、过期提醒与等待业务更新的协议设计，以及 OpenSandbox 的 P0–P2 落点
type: project
---

# 限时凭证的网关治理：开源沙箱核心理论、边界守卫与 OpenSandbox 设计

> 调研日期：2026-11-26
> 范围：非边车模式（每节点/每 Fastlet Pod 一个共享 egress 网关，N 个 subject 按源 IP 分派）；不讨论 per-sandbox sidecar 的默认形态。
> 本仓依据：`dev` @ `53f29b1f2`；`MEMORY.md` D-3/D-7；OSEP-0012/0022/0023；`components/egress/`；`specs/egress-api.yaml`。
> 外部依据：NVIDIA OpenShell 文档、OpenKruise Agents 文档与提案、E2B Secrets/Workload Identity、CubeSandbox 文档、agentgateway 文档与博客。**均为公开资料阅读，未做部署联调**，文末列出未核实项。

---

## 0. 结论

1. **“哪些出口能访问”和“哪些出口要注入真实凭证”是两条独立授权**；引入时效后出现第三条：**凭证在本次请求/本次操作时是否仍然可用**。三者必须同时满足才注入，不能把“网络放行”当成“凭证可用”，也不能把“凭证存在”当成“可以放行”。
2. **有时效的凭证远不止 OAuth access token**：OAuth refresh token、GitHub App installation token（约 1h）、AWS STS（15m–12h）、GCP/Azure OIDC token（约 1h）、K8s projected SA token（约 1h）、SPIFFE JWT-SVID（分钟级）、MCP OAuth token、预签名 URL（分钟–小时）都有明确寿命；静态 API key/PAT/basic 没有内在寿命，但必须允许业务**声明** `expiresAt`，否则网关只能当“未知”，不能当“永久”。
3. **开源方案里只有 OpenShell 把“过期”做成了完整生命周期**：`refresh_before`/`max_lifetime`、`credential-expires-at`、过期凭证不注入、运行中沙箱拒绝过期代、`retry|reauthorize|fix_configuration|investigate` 恢复动作、`withheld` 就绪态。OpenKruise Agents 有最完整的**控制面 refresh controller**（提前刷新、旧 token 保留到过期、失败告警、状态注解），但其默认 Credential Injection 的 Secret 路径仍是按请求读 K8s Secret，不感知 TTL；其独立的 agentio EPE credential provider 已把 OAuth2 状态/过期缓存建模进去。E2B/CubeSandbox 只有“轮换即时生效”，没有过期模型；agentgateway 用 token exchange + 401 兜底。
4. **没有一家把“下次操作沙箱时提醒业务更新，或等待业务更新”做成端到端协议**。最接近的是 OpenShell 的恢复动作 + readiness，和 OpenKruise 的 refresh controller + 告警；OpenSandbox 需要自己补这一层：**控制面账本 + 数据面逐请求硬门 + 操作级前置门 + 业务提醒/等待 API**。
5. 本仓当前有一个关键前提：OSEP-0023 明确“已安装快照没有数据 TTL，直到被显式替换”；`ActiveSnapshotIfChanged` 的 `304` 缓存也只按内容标签判断。**过期检查必须下沉到每次请求**，快照里带绝对 `expiresAt`，否则推送之后过期的凭证会被继续注入。
6. 建议分阶段：P0 只做“显式 `expiresAt` + 数据面 fail-closed + 状态/事件”；P1 做“操作级阻断/等待 + 业务提醒 + 更新确认”；P2 再做 OAuth/STS/App token 的网关自动刷新与永久失败恢复。不要一上来做全自动刷新，否则错误语义和审计先失控。

---

## 1. 问题定义：三个集合、三道门

### 1.1 三个集合

对一次出站请求 `(subject, scheme, host, port, method, path)`：

```text
R = 网络策略允许的目标集合（DNS/nft，default-deny）
B = 凭证绑定匹配的目标集合（binding.match，且 host 被 R 显式覆盖）
V = 凭证当前可用的集合（存在值、未过期、未进入 reauth/withheld）

注入真实凭证 ⇔ target ∈ R ∩ B ∩ V
```

三种关键组合：

| 组合 | 含义 | 正确行为 |
|---|---|---|
| `R ∧ ¬B` | 允许访问，但不需要凭证 | 普通放行，不改写请求 |
| `R ∧ B ∧ V` | 允许且绑定匹配，凭证有效 | 按 binding 注入，逐请求检查代与端点 |
| `R ∧ B ∧ ¬V` | 绑定匹配，但凭证缺失/过期/需重新授权 | **本地拒绝，不转发上游**；返回结构化原因，通知业务；除非 binding 显式声明 `optional` |
| `¬R ∧ B` | 绑定目标不在网络策略内 | 配置错误；vault 创建/更新时拒绝（现有 `explicitAllowCoversHost` 已这样做） |

> 现有实现已经在 vault 创建/更新时校验 `binding.host` 必须被策略显式 allow（`components/egress/pkg/credentialvault/vault.go` 的 `explicitAllowCoversHost`），这条要保留。时效门是第三道门，不能替代它。

### 1.2 三道门

| 门 | 位置 | 回答的问题 | 时机 | 能否等待 |
|---|---|---|---|---|
| **G1 请求门** | 共享 egress 网关 / MITM addon | 这次 HTTP(S) 请求能不能带凭证发出去 | 每请求、首次上游写之前 | 不等待（毫秒级失败） |
| **G2 操作门** | server / 业务 API 前置 | 这次 `create/allocate/resume/exec/file/port` 操作是否允许开始 | 操作开始前 | 可等待，受超时约束 |
| **G3 分配门** | 池化分配器 | 这个 warm Pod 是否应该交给业务 | 分配时 | 可短等待；超时释放槽位 |

**关键裁决：数据面不等待业务更新。** 让一个 HTTP 请求挂起等待人工更新，会占住连接、掩盖过期、放大故障。等待只发生在控制面操作边界（G2/G3），并由业务显式选择 `wait` 模式或短超时。

### 1.3 八条核心不变量

这八条是后文所有方案和边界守卫的判据；任何实现取舍都应能回答“违反了哪一条、为什么可接受”。

| # | 不变量 | 含义 | 违反后的典型故障 |
|---|---|---|---|
| T1 | **凭证是带范围与有效期的时间性能力** | 一个凭证单元是 `(value, subject, endpoint_scope, not_before, expires_at, generation)`；值、端点、时间必须一起判定 | 只校验值不校验时间；凭证被发到错误 host |
| T2 | **决策与交付分离** | 决定“能不能用”的组件不持有明文；持有明文的组件不单独扩大授权 | 网关被攻破即可自批自用；审计无法归因 |
| T3 | **在最后责任时刻检查** | 过期/端点/代检查放在首次上游写之前，而不是只在推送/安装时 | 快照缓存 304 后仍注入过期值；TOCTOU |
| T4 | **凭证无效即 fail closed，除非显式 optional** | 绑定匹配但凭证缺失/过期/需重授权时不转发；无凭证不等于匿名放行 | 过期后被静默降级为无凭证请求；上游 401 变成业务错误 |
| T5 | **刷新是状态机，不是重试循环** | 区分临时/永久/不确定；single-flight；永久失败停泊；旧值可用到过期 | token endpoint 风暴；`invalid_grant` 被无限重试 |
| T6 | **所有状态转换要 fencing 与原子提交** | `(subject_generation, credential_generation, revision)`；mint 与写入原子；旧代结果丢弃 | 池化复用把旧凭证交给新沙箱；并发刷新互相覆盖 |
| T7 | **业务更新是一等协议，等待只在操作边界** | 状态/事件/更新/等待/唤醒都有明确契约；数据面毫秒级拒绝 | 连接挂死；业务不知道要更新；重复执行副作用 |
| T8 | **可观测但不泄密** | 状态、key 名、过期时间、决策、host 可审计；值/占位符/body 永不记录 | 错误消息/日志泄露；无法定位是哪条绑定过期 |

> 容错性不是“多试几次”，而是对四类失败分别处理：**临时**（退避重试 + 旧值）、**永久**（停泊 + 通知业务）、**不确定**（不盲目重试 + 调查）、**崩溃/丢失**（deny 直到重建 + 可重推）。后文的边界表按这四类展开。

---

## 2. 哪些凭证有时效

### 2.1 分类

| 凭证类型 | 典型寿命 | 过期信息从哪里来 | 网关能否自动续 | 过期/失效后的业务动作 |
|---|---|---|---|---|
| OAuth2 access token | 约 1h（Google/Azure/GitHub 等不同） | token 响应 `expires_in`、JWT `exp` | 可以（refresh token / client credentials） | 自动续；`invalid_grant` 时重新授权 |
| OAuth2 refresh token | 长期，可能每次刷新轮换 |  issuer 响应/文档 | 网关只保存、不主动“续”自己 | 轮换失败或撤销时业务重新授权 |
| GitHub App installation token | 约 1h | 响应 `expires_at` | 可以（App JWT 换 installation token） | 自动续；私钥/安装变更时修配置 |
| GitHub App user-to-server token | 约 8h（开启 expiring tokens 时） | 响应 `expires_in` | 可以（refresh token） | refresh token 失效时重新授权 |
| AWS STS 临时凭证 | 15m–12h | 响应 `Expiration` | 可以（AssumeRole） | 自动续；角色/信任策略变更时修配置 |
| GCP/Azure OIDC access token | 约 1h | 响应 `expires_in` / JWT `exp` | 可以（SA JWT / client credentials） | 自动续；权限/租户变更时修配置 |
| K8s ServiceAccount projected token | 约 1h，kubelet 自动轮换 | JWT `exp` / projected volume | 通常由 kubelet 续，不是 egress 网关 | 不要把“文件里的 token”当长期凭证；如经网关注入，按其 `exp` 处理 |
| SPIFFE JWT-SVID / mTLS SVID | 分钟级 | JWT `exp` / 证书 `NotAfter` | 工作负载身份组件自动轮换 | 轮换失败时重建身份；不要缓存到过期后 |
| MCP / 第三方 OAuth token | 厂商差异大 | 响应/JWT | 视 issuer 是否支持 refresh | 重新授权或换 token |
| 预签名 URL / 短期下载 URL | 分钟–小时 | URL 参数/签发响应 | **不能刷新**，只能重签 | 业务重新生成 URL，不能靠网关“续” |
| 静态 API key / PAT / basic password | 无内在寿命 | 业务声明 `expiresAt` | 不能 | 业务轮换；网关按声明时间提醒/阻断 |
| 网关自身 traffic/access token | 例如 24h（OpenKruise 提案默认） | 控制器签发响应 | 控制面 refresh controller | 续签失败告警；过期后数据面拒绝 |
| mTLS 客户端证书 | 小时–天 | 证书 `NotAfter` | 依赖证书签发方 | 轮换证书；过期后握手失败 |

### 2.2 过期信息的优先级

```text
issuer 返回的 expires_at / expires_in
  > JWT exp / 证书 NotAfter
  > provider profile 声明的 max_lifetime
  > 业务手填 expiresAt
  > 未知（unmanaged）
```

**“未知”不等于“永久”。** 对敏感 binding，应要求业务显式给出 `expiresAt` 或选择 `expiryPolicy: require_declared`；否则只能进入 `unmanaged` 状态并在状态/审计里明确标注，不能声称“已管理过期”。

### 2.3 有内在过期 vs 无内在过期：两类凭证的统一模型

这是本设计最重要的分叉：**不要把“没有 expire 字段”当成“不需要治理”**，也不要把所有凭证都强行要求 TTL。

| 维度 | 有内在过期（issuer-owned） | 无内在过期（business-owned） |
|---|---|---|
| 典型凭证 | OAuth access token、AWS STS、GitHub App installation token、SPIFFE JWT-SVID、预签名 URL | 静态 API key、PAT、basic password、长期 service token |
| 时间来源 | issuer 响应/JWT/证书，网关可验证 | 业务声明，网关只能信任并审计 |
| 硬门 | `expiresAt` 到期即拒绝 | 有 `expiresAt` 才硬拒绝；没有则不做时间门 |
| 软门 | `refresh_before` 触发自动刷新 | `reviewAt` 触发轮换提醒（不阻断） |
| 自动续 | 可以（网关或控制面 worker） | 不能；只能业务轮换 |
| 默认状态 | `fresh`/`expiring`/`expired` | `unmanaged`（无声明）或 `fresh`（有声明） |
| 业务提醒 | 过期前 + 过期时 | `reviewAt` 前 + 轮换后确认 |
| 风险 | 过期瞬间 401；刷新失败 | 永远不“过期”，但可能被上游撤销；过期时间不可知 |

建议的数据字段（都只描述元数据，不含值）：

```text
expiryMode        issuer | declared | none
expiresAt         绝对 UTC；issuer 优先；declared 由业务填写；none 为空
reviewAt          软提醒时间；仅对 declared/none 有意义，不触发数据面拒绝
refresh           可选；issuer/手动配置的刷新策略
expiryPolicy      required | optional
```

行为规则：

1. **有 `expiresAt` 就一律走硬门**，不管它来自 issuer 还是业务声明；数据面只认绝对时间。
2. **没有 `expiresAt` 但 `expiryMode=declared`**：说明业务知道它该轮换，只是当前值没有内在 TTL；用 `reviewAt` 提醒，数据面不做时间拒绝。
3. **没有 `expiresAt` 且 `expiryMode=none`**：`unmanaged`；数据面正常注入，状态/审计明确标“未管理”；`expiryPolicy=required` 的 binding 在 vault 创建/更新时直接拒绝。
4. **同一沙箱可以同时存在两类**：G2 只对“本次操作声明为必需”的凭证集合做硬门；一个无关的 `unmanaged` 凭证不应阻断操作，也不应被当成已治理。
5. **没有任何过期信息的 opaque token**：不要猜 TTL；按 `unmanaged` 处理；可选观测上游 401 并产生 `credential.rejected_upstream` 事件，但不自动删除/重建。

> 软门与硬门必须分开：`reviewAt` 到了只发提醒、仍注入；`expiresAt` 到了必须拒绝。把两者混成一个字段，最终一定会有人把“提醒”当成“还能用”。

### 2.4 为什么“下次访问时提醒”是合理落点

- 凭证过期往往发生在两次业务操作之间；网关没有业务会话上下文，无法像人一样“提前通知”。
- 数据面是唯一确定“这次请求真的要用它”的地方；控制面是唯一能安全通知业务、等待人工动作的地方。
- 因此：**数据面负责“这次不行”**，控制面负责“为什么不行、怎么修、要不要等”。两者通过事件/状态账本连接。

---

## 3. 开源方案的核心理论与边界处理

### 3.1 OpenShell（NVIDIA）

**核心理论：凭证是 provider profile 绑定的能力，网关拥有刷新，supervisor 逐请求执行。**

- Provider profile 把 credentials、endpoints、binaries、policy、refresh 元数据绑成一个可审阅单元；凭证只能到达 profile 声明的 host/port/path，网络策略与凭证绑定是两条独立边界，凭证绑定不能扩大网络策略。
- 静态凭证按端点绑定解析；没有端点绑定的 provider 会被 **withheld**，而不是猜一个目标注入。
- `refresh_before` 控制提前刷新，`max_lifetime` 控制最长寿命；issuer 返回的过期时间优先；对 refresh-managed 凭证，网关**拒绝清除过期时间或把它延长到签发寿命之外**。
- 过期凭证在构建 sandbox provider environment 时被跳过；运行中的 sandbox 在占位符解析时也会拒绝**已过期的保留代**，所以不是“推送时检查一次”。
- refresh 失败区分恢复动作：
  - `retry`：网络/限流/临时 issuer 故障，自动重试；
  - `reauthorize`：`invalid_grant` 等用户授权失效，停止自动重试，等业务重新授权；
  - `fix_configuration`：client/scope/grant/管理员策略错误，按小时低频重试，避免打爆 token endpoint；
  - `investigate`：未知 issuer 响应或中断的 mint，不盲目重试。
- 明确的失败语义：`reauthorize`/`fix_configuration` 会被“停泊”（park），当前 access token 只在记录的过期时间前可用，之后解析 **fail closed**。
- readiness 有 `withheld` 状态；变更用 receipt + `pending/ready/failed/revoked/superseded` 表达，客户端可等待，但不会把“已保存”当成“已生效”。
- 稳定占位符 + generation/epoch：刷新只替换 resolver 值，不要求进程重启；重新配置 refresh 会撤销旧占位符，避免旧进程继续用旧代。

**边界守卫值得直接借：**

| 守卫 | OpenShell 做法 | 对本仓的含义 |
|---|---|---|
| 过期后不注入 | 跳过 expired，运行中拒绝过期代 | 快照必须带 `expiresAt`，逐请求检查 |
| 永久失败不风暴 | park `reauthorize`/`fix_configuration` | 不要把 `invalid_grant` 放进 1s 重试 |
| 中断 mint 不重试 | `investigate`，不自动重试不确定结果 | 刷新 token 轮换场景尤其重要 |
| 旧值用到过期 | 当前 token 保留到记录过期，之后 fail closed | 不要提前丢弃可用旧值，也不要在过期后“尽力放行” |
| 绑定不扩大策略 | credential binding cannot widen network policy | 更新凭证时继续校验 host 覆盖 |
| 变更可等待 | receipt/readiness，`withheld` 可见 | 业务更新后等待 ack，而不是立即假定生效 |

**它没有覆盖的：** 没有“业务下一次操作时提醒/等待”的 API；readiness 是 operator/CLI 视角，不是业务租户的凭证更新协议；数据面也不接受“等人工更新”的长等待。

### 3.2 OpenKruise Agents

**核心理论：控制面控制器拥有 token 生命周期，数据面按请求解析；凭证注入本身尽量无状态。**

两套机制要分开看：

1. **Traffic JWT access token rotation（控制面 token 生命周期）**
   - 提案默认 token 寿命 24h，控制器在过期前刷新；刷新失败保留旧 token 到过期，并记录告警；过期后继续尝试，直到 Sandbox 释放。
   - 覆盖 claim、hibernation resume、checkpoint clone、容器重启恢复；恢复/重启后剩余寿命 < 50% 立即刷新。
   - 状态写在 Sandbox annotation（`agents.kruise.io/token-status`），只记录过期时间；过期时间不再前进就说明刷新失败。
   - 客户端在每次 envd/Jupyter 请求前读最新 token，并在过期前刷新；同一 Sandbox 的并发刷新合并为一次签发。
   - 这是**最接近“提醒业务/自动等待”的控制面模型**，但它服务的是网关访问 token，不是上游业务凭证。

2. **Credential Injection / EPE credential provider（上游凭证注入）**
   - 每个匹配请求从 Kubernetes Secret 读取凭证并渲染 header；轮换 Secret 不需要重启 Sandbox；`failStrategy` 默认 `Block`，Secret 解析失败拒绝请求，绝不无凭证转发。
   - 凭证不写入 Pod spec、env、metadata；按 `domains/paths/methods/schemes/ports/headers/queryParams` 做 per-sandbox 匹配。
   - `agentio` 的 EPE credential provider API 暴露 OAuth2 状态：`Ready/Authorized/InProgress/Failed/Denied/Expired/RecoveryRequired/NotAuthorized/InsufficientScope`，并用 token 自身过期时间做缓存；STS 缓存也按 `Expiration`；支持本地缓存失效。这说明它已经把“过期/需恢复”建模进 provider，而不是只返回字符串。
   - 但公开的 SecurityProfile 文档没有给出 `expiresAt` 字段或业务提醒/等待协议；Secret 轮换仍是“外部改，网关下次请求读”。

**边界守卫值得借：**

| 守卫 | OpenKruise 做法 | 对本仓的含义 |
|---|---|---|
| 控制面提前刷新 | 过期前刷新；失败保留旧值 | 刷新 worker 与请求路径解耦 |
| 恢复场景 | resume/clone/restart 立即检查剩余寿命 | 池化 resume / 重建必须过 G2/G3 |
| 刷新失败告警 | 事件/告警 + annotation 过期时间 | 状态账本 + 事件，而不是只看日志 |
| 并发刷新合并 | 同一 Sandbox 合并为一次签发 | per-(subject, credential) single-flight |
| 注入失败即拒绝 | `failStrategy: Block` | 过期/缺失不得降级为无凭证转发 |
| 注入不落工作负载 | Secret 只在代理侧读 | 与本仓 vault 内存态一致 |

**它没有覆盖的：** 上游凭证没有统一的 TTL/刷新模型；SecurityProfile 的 Secret 是静态的；业务更新和等待仍靠外部改 Secret + 重试。

### 3.3 E2B

**核心理论：Secret 是只写引用，真实值在沙箱外由 egress proxy 注入；轮换是值替换，不是沙箱生命周期事件。**

- `Secret.fill('name')` 只把名字放进沙箱配置；值加密存储，管理 API 只写不读。
- 轮换一次，后续匹配请求用新值；**不重启 sandbox**；暂停中的 sandbox 恢复后取当前值；已经解析出旧值的在途请求可以用旧值跑完。
- 公开文档描述的是**轮换**，没有描述 `expiresAt`、自动刷新、过期状态或业务提醒。也就是说：静态 secret 的“过期”由上游返回 401 暴露，网关不做时间门。
- Workload Identity 是另一条线：网关为每次 sandbox execution/audience 签发短期 JWT-SVID，带 `exp`/`aud`，按 `(sandbox execution, audience)` 缓存到过期；接收方校验签名、issuer、audience、exp。它解决“沙箱向你的服务证明自己是谁”，不解决“上游 OAuth token 过期后谁续”。

**可借：** 轮换不重启、暂停恢复取当前值、在途旧值可完成；**不可借：** 没有 TTL 模型，不能拿它当“过期治理”的完整参考。

### 3.4 CubeSandbox

**核心理论：静态规则在宿主机代理侧持有 secret，按 host/method/path 注入；secret 永不进入 sandbox。**

- 规则里的 `inject[].secret` 是操作者侧静态值；创建 sandbox 时下发到节点代理；没有 TTL、刷新、状态或恢复动作。
- 文档只描述“匹配 → allow/deny → inject”，默认拒绝，HTTPS 优先。
- 本仓此前的源码拆解（`wiki/opensandbox-egress-steering-to-node-proxy.md`）记录：注入前有几道门（HTTPS、SNI、Host、上游证书、策略），任一失败只放弃注入、请求继续，属于**凭证 fail-open、网络 fail-closed**。这次没有重新核对 CubeEgress Lua 源码，引用时按“上一轮源码拆解”标注。
- 对本需求的含义：**静态 secret + fail-open 注入**与“过期后必须阻断”直接冲突；不能照搬。

### 3.5 agentgateway

**核心理论：网关在请求时做 token exchange，agent 永远看不到后端 token；身份决定策略，资源决定凭证。**

- `oauthTokenExchange` 在请求时用入站 token 换后端 token；如果入站 JWT `exp` 已过，网关直接 `401`，不调用 token endpoint，并带 `WWW-Authenticate: Bearer error="invalid_token"`，MCP 客户端可据此刷新重试。
- 交换本身不校验签名，签名由路由级 JWT 认证做；没有 clock-skew leeway 是它的已知严格点。
- 其博客把 refresh token 从热路径拆到独立 refresher：access token 在控制器/网关，refresh token 与 client secret 只在 refresher；access token 过期才走低频刷新；TTL 下限由上游决定。
- 没有 sandbox 操作门、业务提醒或等待语义；它是通用 agent 网关，不是沙箱生命周期组件。

**可借：** 过期入站 token 的 `401 + WWW-Authenticate` 形态；refresh token 与 access token 分离；TTL 由 issuer 决定，不由网关臆造。**不可借：** 把 401 当唯一过期治理；沙箱场景需要控制面提醒/等待。

### 3.6 对照矩阵

| 项目 | 过期元数据 | 自动刷新 | 永久失败恢复 | 业务提醒 | 操作等待/阻断 | 非边车形态 | 过期后失败语义 |
|---|---|---|---|---|---|---|---|
| **OpenShell** | ✅ `expires_at` + `refresh_before`/`max_lifetime` | ✅ OAuth2/SA JWT/STS/GitHub App | ✅ `reauthorize`/`fix_configuration`/`investigate` + park | ⚠️ 仅 CLI/readiness/日志，无租户级通知 | ⚠️ 变更 receipt/readiness，可 wait；非凭证过期等待 | ❌ 每沙箱 supervisor（非边车的对照价值在语义，不在拓扑） | 过期不解析，fail closed |
| **OpenKruise Agents** | ⚠️ token 过期时间在响应/annotation；上游 Secret 无 TTL | ⚠️ traffic token 自动刷新；上游凭证靠 Secret 轮换 | ⚠️ 刷新失败告警；credential provider 有 `RecoveryRequired` | ⚠️ 事件/告警/annotation | ❌ 无业务等待协议 | ⚠️ 侧车/网关（traffic-proxy + egress gateway） | 注入失败 `Block` |
| **E2B** | ❌ 公开文档无 TTL | ❌（轮换是手动/外部更新） | ❌ | ❌ | ❌ | ✅ 托管/共享代理 | 未匹配不注入；过期靠上游 401 |
| **CubeSandbox** | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ 节点共享 CubeEgress | 注入失败可 fail-open（上轮源码拆解） |
| **agentgateway** | ✅ 入站 JWT `exp` 检查 | ✅ token exchange / refresh（按配置） | ⚠️ 401 让客户端重试；refresh token 设计 | ❌ | ❌ | ✅ 网关 | 401，不调用 token endpoint |
| **Google Managed Agents**（非开源，二手来源） | ⚠️ OAuth2 刷新 | ⚠️ 代理持有 refresh token | 未公开 | ❌ | ❌ | ✅ 托管代理 | 未公开 |

> 说明：OpenShell 的 supervisor 是每沙箱进程，列 ❌ 表示它不能直接当“非边车共享数据面”的拓扑参考；它的价值在**过期治理语义**，不在部署形态。OpenKruise/E2B/CubeSandbox 的拓扑也不完全相同，表中“非边车形态”只表示存在共享数据面，不代表与 OpenSandbox 同构。

再把它们的设计理论对应到 §1.3 的不变量：

| 项目 | 它真正守住的不变量 | 它没守住/主动放弃的 |
|---|---|---|
| **OpenShell** | T1（端点+时间+代）、T3（逐请求解析）、T4（过期 fail closed）、T5（恢复动作分级）、T6（stable placeholder + epoch） | T7 只做到 readiness/receipt，没有业务级“提醒/等待更新” |
| **OpenKruise Agents** | T2（Secret 在代理侧）、T5/T6（控制面 refresh controller + fencing）、T4（`failStrategy: Block`） | 上游凭证没有统一 TTL；T7 只有告警/annotation，没有等待协议 |
| **E2B** | T2（只写引用）、T6 的“轮换不重启/暂停恢复取当前值” | T1/T3/T4：没有 TTL/过期门；过期靠上游 401 |
| **CubeSandbox** | T2（静态 secret 不进 sandbox） | T4：注入失败可 fail-open；T1/T3/T5/T6/T7 均无 |
| **agentgateway** | T2（token exchange，agent 不见后端 token）、T3 的入站 `exp` 预检 | T4/T7：401 交给客户端；没有沙箱操作门/业务更新协议 |
| **Google Managed Agents**（二手） | T2（代理持有 refresh token） | 其他不公开 |

### 3.7 共性结论

1. **行业默认是“静态替换 + 轮换”，不是“TTL 治理”**。E2B/CubeSandbox 是主流形态；OpenShell 是少数把 TTL 做全的。
2. **过期检查必须在数据面逐请求做**。OpenShell 明确运行中沙箱会拒绝过期代；只靠控制面推送/定时器会漏。
3. **刷新失败要分级**。临时错误重试，永久错误停泊并等业务；否则 token endpoint 会被打爆，且错误会被日志淹没。
4. **业务提醒/等待是缺口**。OpenShell 的 recovery action 和 OpenKruise 的 refresh controller 提供了“状态”，但没有“下一次业务操作时阻断/等待/提醒”的协议；这正是 OpenSandbox 应该补的差异化能力。
5. **fail-open 注入不可接受**。CubeSandbox 的 fail-open 形态适合“静态 secret 可有可无”的场景；一旦凭证有时效，过期后继续无凭证转发会把 401 变成业务错误，而不是可解释的网关拒绝。

### 3.8 参考选型与吸收判断

这一节回答“为什么是这几家、各自算什么证据、吸收哪一层”。选型按证据强度分三类：**有实现可核**、**只有方案/提案**、**辅助或反例**。许可证于 2026-11-26 用 GitHub API 与仓库 LICENSE 文本核对；标注“未核”的条目只作旁证，不作为设计依据。

#### 有实现可核的核心选型

| 来源 | 类型与证据 | 许可证 | 对本题的贡献 | 吸收判断 |
|---|---|---|---|---|
| **NVIDIA OpenShell** | 开源实现；官方文档 + 源码 commit `1358941`（上一轮拆解） | Apache-2.0（已核） | `credential-expires-at`、`refresh_before`/`max_lifetime`、过期不解析、运行中拒绝过期代、`retry`/`reauthorize`/`fix_configuration`/`investigate`、`withheld` | **核心语义参考**：§2 过期优先级、§4 T1–T5、§5.1 状态机、§5.3 逐请求硬门；不吸收每沙箱 supervisor 拓扑与 CLI 级提醒 |
| **OpenKruise Agents** | 开源实现 + 仓库内提案；官方文档 | Apache-2.0（已核） | 控制面 refresh controller（提前刷新、旧 token 保留到过期、失败告警、`token-status` 注解）；`failStrategy: Block`；Secret 注入 | **刷新控制面参考**：§4.2、§5.4 事件、§5.7 下发；默认 Secret 路径无 TTL，需补逐请求硬门；不吸收侧车拓扑 |
| **E2B** | 开源仓库 + 托管产品文档 | Apache-2.0（已核） | Secrets 轮换不重启；暂停恢复取当前值；Workload Identity 的短期 JWT-SVID 方向 | **轮换 UX 参考**：§4.3、§5.7；公开文档没有 TTL/过期 API，不能当作过期治理实现 |
| **CubeSandbox（腾讯云）** | 开源实现；源码级拆解（上一轮） | Apache-2.0（LICENSE 含第三方组件例外，已核） | 节点共享 CubeEgress 的非边车形态；静态 secret 注入；注入失败可 fail-open 的反例 | **拓扑参考 + 反例**：§5.7 共享网关、§4.5 fail-closed；不吸收 fail-open 与无 TTL 模型 |
| **agentgateway** | 开源实现；官方文档 + 工程博客 | Apache-2.0（已核） | token exchange；入站 JWT `exp` 预检；过期 401 + `WWW-Authenticate`；refresh token 分离 | **交换与 401 语义参考**：§4.1、§5.3 错误契约；没有沙箱操作门/业务等待，不承担 G2 |

#### 只有方案/提案的来源

| 来源 | 类型 | 许可证/可得性 | 可吸收的设计 | 判断 |
|---|---|---|---|---|
| **IETF `draft-hartman-credential-broker-4-agents-00`（CB4A）** | 个人草案（2026-03） | 公开 IETF 文档 | 决策点与交付点分离；三种中介模型；SPIFFE 工作负载身份；集中凭证的供应链风险 | **吸收架构原则**（控制面判决/数据面交付）；**不吸收 Model B 作主路径**（第三方 SaaS 普遍不支持短令牌/发送方约束） |
| **OpenKruise `SecurityIdentityProvider` 提案** | 仓库内提案（2026-04） | Apache-2.0 仓库 | 24h token 默认值、refresh controller 的刷新窗口/状态/失败处理 | **吸收刷新节奏与状态设计**；默认值按 provider 重核，不写进契约 |
| **agentgateway《Credential Injection Patterns for AI Agents》** | 工程博客/模式文章 | 公开博客 | 网关持有、token exchange、refresh token 分离等模式分类 | **吸收术语与模式对照**；不作为实现证据 |
| **E2B Workload Identity 公告** | 产品设计公告 | 公开博客 | 每沙箱短期身份、JWT-SVID、身份不可直接调用后端 | **吸收“短期身份 + 网关交换”方向**（P2）；无 TTL API 证据 |
| **Google Managed Agents** | 专有产品；二手转述 | 公开文档 + WorkOS 对比文章 | 代理持有 refresh token、沙箱零凭证 | **仅旁证**；不进入开源对照矩阵的强结论 |

#### 辅助来源与明确不吸收项

| 来源 | 类型与许可证 | 判断 |
|---|---|---|
| **OpenKruise `agentio` EPE credential provider** | 开源 Go 模块，Apache-2.0（已核） | 吸收 OAuth2 状态建模（`Expired`/`RecoveryRequired`）与过期缓存；是否并入默认安装未确认 |
| **Nango** | 开源集成平台，Elastic-2.0（GitHub API 标 `NOASSERTION`，商用前需复核） | 部分吸收 OAuth refresh/reauth UX；不吸收平台集中持有大量三方 token 的形态 |
| **Infisical Agent Vault** | 产品/研究预览（实现未核） | 观察；不作为设计依据 |
| **CyberArk Secretless Broker** | 开源连接代理，Apache-2.0（已核） | 不吸收：无客户端认证、依赖网络隔离，与本仓 fail-closed 前提冲突 |
| **SPIFFE/SPIRE** | 开源身份标准/实现，Apache-2.0 | P2 工作负载身份与短期 SVID 的机制参考；不当作 egress 网关 |
| **Agent Router / LiteLLM / Portkey** | AI/LLM 网关，许可证各异 | 不吸收：LLM 虚拟 key/路由语义，不是沙箱出口凭证生命周期 |

**选型结论**：

1. **主参考两家**：OpenShell 给“过期语义”，OpenKruise 给“刷新控制面”。其余三家分别补非边车拓扑（CubeSandbox）、轮换 UX（E2B）、交换/401 语义（agentgateway）。
2. **方案型来源只补原则和节奏**：CB4A 的“决策/交付分离”、SecurityIdentityProvider 的刷新窗口、E2B 的短期身份。它们不替代实现证据，落地前按 provider 重核。
3. **明确不吸收**：fail-open 注入、平台集中持有三方 token、无客户端认证的连接代理、LLM 虚拟 key 模型。
4. **仍待核实**：E2B 是否有 TTL/过期 API、`agentio` 是否默认安装、OpenKruise 24h 默认值是否仍有效、Google 的二手描述。

> 选型边界：本文只保留与“凭证过期/业务更新”直接相关的来源；更广的产业方案目录（Agent Router、Secretless Broker、Nango、Infisical）见 [`opensandbox-credential-gateway-industry-designs.md`](opensandbox-credential-gateway-industry-designs.md)。

---

## 4. 边界 case 目录与守卫设计

先按失败类别定容错策略，再落到具体 case：

| 失败类别 | 例子 | 默认容错 | 禁止 |
|---|---|---|---|
| **临时** | token endpoint 5xx、连接超时、429 | 指数退避 + jitter；旧值继续用到过期；记录 `refresh_failed` | 每请求同步重试；把 5xx 当永久失败删凭证 |
| **永久** | `invalid_grant`、`invalid_client`、scope 不足、凭证被撤销 | 停泊（park）；旧值用到过期；通知业务 `reauthorize`/`fix_configuration` | 高频无效重试；静默删除仍可用的旧值 |
| **不确定** | mint 成功但响应丢失、refresh token 已轮换、提交中断 | 标 `investigate`；不盲目重试；人工/业务确认 | 自动重放可能已消费的 refresh token |
| **丢失/崩溃** | 网关重启、快照丢失、控制面重启 | deny 直到重建；控制面重推；状态账本恢复 | 用空 vault 继续服务；`unknown=allow` |
| **局部** | 某个 subject/credential 过期 | 只影响该 subject 的绑定 flow；其他 subject 不受影响 | 全节点 fail-open 或全局阻断无关流量 |

下面按“时间、刷新、快照/故障、业务更新/等待、安全”五组整理。每行给出触发条件、风险、守卫和参考落点。

### 4.1 时间边界

| # | 边界 case | 风险 | 守卫 |
|---|---|---|---|
| T1 | `now == expiresAt` / 控制面与数据面时钟偏差 | 一边认为有效、一边认为过期，出现“有时注入有时不注入” | 所有时间用 UTC 绝对时间；签发/下发带 `issuedAt`/`expiresAt`；允许 30s 时钟偏差只用于**刷新调度**，使用门按 `now >= expiresAt` 拒绝；必要时用 `expiresAt - skew` 作为硬门 |
| T2 | 请求处理中凭证过期 | 请求前半段有效、后半段把过期值发往上游 | 在**首次上游写之前**再检查一次；流式/长 body 在发送前检查，过期则本地终止；不重试到上游 |
| T3 | HTTP keep-alive / 连接复用跨过过期点 | 连接建立时有效，后续请求复用旧连接继续注入 | 每请求重新检查；连接空闲超过 `expiresAt` 强制关闭；不把“连接已准入”当凭证有效 |
| T4 | WebSocket / 长连接跨过过期点 | 101 之后无法再发 HTTP 错误；凭证过期后帧仍在跑 | 在升级前检查；过期时以 1008/policy violation 关闭；二进制/不可检视帧按不可注入处理 |
| T5 | 凭证寿命短于一次操作/一次沙箱会话 | 操作开始后必然中途 401；池化 Pod 交付即坏 | G2/G3 预检剩余寿命；支持 `minRemainingTTL`/`credentialWait`；低于阈值时拒绝或等待，不“带病交付” |
| T6 | 业务只更新 `expiresAt` 不换值 | 通过改时间绕过过期门 | 仅允许 `source=external` 的显式续期，要求 `reason` + 审计；不得把 `expiresAt` 改到 issuer 已知寿命之外；refresh-managed 凭证不接受手改 |
| T7 | 凭证没有 `expiresAt` | 被当成永久有效，过期后静默 401 | 状态标 `unmanaged`；敏感 binding 要求 `expiryPolicy: require_declared`；没有声明时至少告警，不声称已治理 |

### 4.2 刷新与提交

| # | 边界 case | 风险 | 守卫 |
|---|---|---|---|
| R1 | 并发请求同时触发刷新 | thundering herd 打爆 token endpoint；多个新 token 互相覆盖 | per-`(subject, credential)` single-flight；并发调用等待同一个结果；刷新结果带 generation，旧结果丢弃 |
| R2 | refresh token 轮换（每次使用后旧值失效） | 崩溃/并发导致 refresh token 丢失，只能重新授权 | 新 refresh token 与 access token 原子提交；提交前不对外使用新值；中断的 mint 标 `investigate`，不盲目重试 |
| R3 | 临时错误 vs 永久错误 | `invalid_grant` 被 1s 重试风暴；或临时 5xx 被误判为永久 | 映射 OAuth 错误：`5xx/timeout/429` → `retry` + 指数退避 + jitter；`invalid_grant` → `reauthorize`；`invalid_client/insufficient_scope` → `fix_configuration`；未知/中断 → `investigate` + park |
| R4 | 刷新成功但写入失败/崩溃 | 新 token 已签发但网关没保存，旧 token 继续用；或新 token 被部分使用 | 写入成功后才切换 generation；失败保留旧值到过期；不把未提交值放进快照 |
| R5 | issuer 返回的寿命比预期短/无 `expires_in` | 按本地 TTL 算错，提前或延后过期 | 以 issuer 返回为准；无返回时用 `refresh_before` 保守调度，不假设无限；`max_lifetime` 封顶 |
| R6 | 刷新完成时凭证已被删除/rebind | 旧 subject 的新 token 被写到新 subject | `(subject_generation, credential_generation, revision)` fencing；迟到结果丢弃 |
| R7 | 上游提前撤销/轮换，`expiresAt` 还没到 | 网关仍注入已失效值，持续 401 | 允许业务/运维显式 `invalidate`；可选把上游 401 映射为 `credential_rejected` 事件（不自动无限重试）；不要仅凭 401 自动删除凭证 |

### 4.3 快照、控制面与故障

| # | 边界 case | 风险 | 守卫 |
|---|---|---|---|
| S1 | 数据面缓存了旧快照，`304` 复用 | 过期凭证被继续注入（当前 OSEP-0023 明确快照无数据 TTL） | 快照携带绝对 `expiresAt`；**每请求检查**，不能只在拉取/安装时检查；`304` 只表示内容未变，不表示凭证仍有效 |
| S2 | 控制面不可达 | 无法刷新/更新，数据面是否继续放行 | 使用 last-known-good 快照；已过期凭证仍然拒绝；超过 `snapshot_ttl` 后保守收敛；绝不 `unknown=allow` |
| S3 | 数据面/mitmproxy 重启，快照丢失 | 启动后空窗；或恢复旧快照 | 未安装快照前 deny（bootstrapping deny）；健康检查未就绪不接流量；重启后由控制面重装当前 revision |
| S4 | 控制面重启，账本丢失 | 不知道哪些凭证过期、无法提醒 | 过期元数据（不是明文值）持久化到控制面账本；值仍按 OSEP-0012 内存态/加密存储；重启后先恢复状态，再让业务补值 |
| S5 | 策略与凭证快照不同步 | 策略已收紧，凭证仍指向旧 host；或反之 | 策略+凭证同一快照/同一 revision 原子安装；安装前校验 binding host 仍被策略覆盖；失败保留旧快照并标 stale |
| S6 | subject rebind / 池化 Pod 复用 | 旧 subject 的凭证被新 sandbox 使用 | generation/attachment fence；rebind 丢弃旧 vault；源 IP 复用必须伴随 subject generation 变化 |
| S7 | 源 IP 伪造 / 多租户串用 | 攻击者用别人的 subject 触发凭证注入 | anti-spoof：sandbox 无 `NET_ADMIN/NET_RAW`、rp_filter、CNI/IPAM 校验；共享网关只信平台注入的源 IP；发现不一致 fail closed |
| S8 | 审计/日志里出现凭证 | 过期错误消息带值、header、body | 统一 redaction；错误只带 key 名、状态、`expiresAt`、host；不记录占位符和 body；`Debug` 脱敏 |

### 4.4 业务更新与操作等待

| # | 边界 case | 风险 | 守卫 |
|---|---|---|---|
| B1 | 过期发生在两次业务操作之间 | 业务不知道，下一次 exec 才 401 | G2/G3 预检；“下一次操作”返回结构化 `CREDENTIAL_UPDATE_REQUIRED`，同时发事件/通知 |
| B2 | 数据面请求等待人工更新 | 连接挂死、线程/槽位耗尽、掩盖故障 | 数据面**不等待**；立即 424/403 + `Retry-After`；等待只在 G2/G3 |
| B3 | 等待超时 | 业务一直不更新，占住分配槽位/Pod | `credentialWait` 有上限（建议 ≤300s）；超时释放槽位；返回 `retryAfterSeconds`；不自动重放有副作用的操作 |
| B4 | 更新与在途请求竞争 | 旧请求用旧值完成，新请求用新值；或半新半旧 | revision cutover：更新 ack 后新请求用新值；旧请求允许完成到首次写之前；需要时可配置 drain/强制断开；记录 `credential_generation` |
| B5 | 更新后 pending 操作自动重放 | 重复创建/重复执行副作用 | **只唤醒等待者，不自动重放**；业务用幂等键重试；server 可返回原操作结果 |
| B6 | 业务更新把 binding 指向未授权 host | 借更新扩大出口/凭证可达面 | 更新时重新校验 `explicitAllowCoversHost`；任何 scope 扩大拒绝并告警；凭证更新不能改 binding 的授权语义，除非显式走策略变更 |
| B7 | 业务删除凭证/绑定，仍有等待者 | 等待者永远挂起 | 删除将状态置 `unconfigured`/`revoked`，唤醒所有等待者并返回明确错误；不自动重建 |
| B8 | 通知风暴/重复提醒 | 大量 sandbox × credential 同时过期，业务被刷屏 | 按 `(tenant, credential, state, expiresAt)` 去重；批量摘要；at-least-once + 拉取状态兜底；webhook 失败重试但不阻塞数据面 |
| B9 | 池化 warm Pod 等待业务更新 | 占住 Pool 容量，影响其他租户 | 等待只针对已分配/已锁定的 sandbox；超时释放；Pool 侧设置等待配额；不要把 warm Pod 长期挂起 |

### 4.5 安全与审计

| # | 边界 case | 风险 | 守卫 |
|---|---|---|---|
| A1 | 过期后客户端自带 `Authorization` | 客户端用旧/伪造凭证绕过网关 | 绑定匹配时由网关接管该 header；过期则拒绝，不 passthrough；只有显式 `optional` binding 才允许无凭证转发 |
| A2 | 把过期状态暴露给 sandbox | 枚举凭证/辅助攻击 | 数据面错误只返回最小信息（状态、`expiresAt`、recovery），不返回值/scope 细节；业务侧状态 API 可返回 key 名 |
| A3 | audit 模式放宽过期门 | 以为 `enforcement: audit` 可以继续跑 | **过期不是策略灰度项**；audit 只放宽网络/L7 规则，不放宽凭证有效期；过期始终 fail closed |
| A4 | 刷新 worker 成为新攻击面 | 集中持有 refresh token，被打穿等于全租户失守 | refresh token/client secret 与 access token 分离；worker 不暴露数据面入口；最小权限；审计每次 mint |
| A5 | SigV4/DPoP 等签名类凭证 | 只替换 header 无法完成签名；STS 过期后签名失败 | 签名类走独立“重签”路径；TTL 同时作用于 signing key 与 session token；不要把签名类塞进 header 替换 |
| A6 | mTLS 证书过期 | 握手失败被误判为网络故障 | 证书 `NotAfter` 纳入同一状态机；轮换失败产生独立事件；不要用 header 注入语义处理 |

---

## 5. OpenSandbox 设计

### 5.1 状态机

每个 `(subject, credential name)` 维护一个状态；状态与值分开，状态可持久化，值仍按 OSEP-0012 内存态/加密存储。

```mermaid
stateDiagram-v2
    [*] --> unconfigured
    unconfigured --> fresh: create / 恢复值
    unconfigured --> withheld: 端点绑定缺失/能力不满足
    withheld --> fresh: 绑定补齐并 ack
    fresh --> expiring: 进入刷新窗口
    fresh --> review_due: 到达 reviewAt
    review_due --> fresh: 业务复核/轮换并 ack
    expiring --> refreshing: 启动刷新
    expiring --> expired: 时间到
    refreshing --> fresh: 成功并原子提交
    refreshing --> refresh_failed: 临时错误
    refreshing --> reauth_required: 永久错误
    refresh_failed --> refreshing: 退避重试
    refresh_failed --> expired: 旧值过期
    reauth_required --> fresh: 业务重新授权/更新
    expired --> fresh: 业务更新
    fresh --> revoked: 删除
    expiring --> revoked: 删除
    refreshing --> revoked: 删除
    refresh_failed --> revoked: 删除
    reauth_required --> revoked: 删除
    expired --> revoked: 删除
    revoked --> [*]
```

| 转换 | 条件 | 动作 |
|---|---|---|
| `fresh → expiring` | `now >= expiresAt - lead` | 发 `credential.expiring`；有 refresh 配置则启动刷新 |
| `fresh → review_due` | `reviewAt` 到达，且无 `expiresAt` 或 `expiresAt` 仍远 | 发 `credential.review_due`；仍注入，不阻断 |
| `review_due → fresh` | 业务复核/轮换并 ack | 更新 `reviewAt`/值；可继续按期提醒 |
| `expiring → refreshing` | 刷新开始 | single-flight；保留旧值 |
| `expiring → expired` | `now >= expiresAt` 且刷新未成功 | 拒绝；发 `credential.expired` |
| `refreshing → fresh` | 新值 + 新 `expiresAt` 原子提交 | 发 `credential.updated`；唤醒等待者 |
| `refreshing → refresh_failed` | 临时错误（5xx/timeout/429） | 旧值可用到过期；退避重试 |
| `refreshing → reauth_required` | 永久错误（`invalid_grant`/撤销/scope 不足） | 停泊；旧值可用到过期；通知业务 |
| `refresh_failed → refreshing` | 退避到期 | 重试；仍失败则保持 |
| `refresh_failed → expired` | 旧值到期且无新值 | 拒绝 |
| `reauth_required → fresh` | 业务重新授权/更新并 ack | 新 revision；唤醒等待者 |
| `expired → fresh` | 业务更新并 ack | 同上 |
| `unmanaged → fresh` | 业务补 `expiresAt`/新值并 ack | 开始受时间门管理 |
| 任意 → `revoked` | 显式删除/撤销 | 立即拒绝；唤醒等待者 |
| 任意 → `unconfigured` | 值丢失/rebind/重启未重推 | 拒绝；要求业务重建 |

| 状态 | 含义 | 数据面行为 | 进入条件 |
|---|---|---|---|
| `unconfigured` | binding 引用的 credential 不存在 | 拒绝（fail closed） | 创建/删除/重启丢值 |
| `fresh` | 有值且 `now < expiresAt - lead` | 注入 | 创建/更新/刷新成功 |
| `expiring` | 在刷新窗口内，仍有效 | 注入；触发刷新/提醒 | `now >= expiresAt - lead` |
| `review_due` | 软提醒时间到，无硬过期或硬过期仍远 | 注入；发复核提醒 | `now >= reviewAt` 且不满足 `expiring`/`expired` |
| `refreshing` | 刷新中，旧值仍有效（若有） | 注入旧值；超过 `expiresAt` 则拒绝 | 刷新开始 |
| `refresh_failed` | 刷新失败，旧值可能仍有效 | 旧值有效则注入；过期则拒绝；重试按错误类型 | 临时错误 |
| `reauth_required` | 永久失败，需业务重新授权/更新 | 旧值未过期则继续注入；已过期则拒绝 | `invalid_grant`/`invalid_client`/撤销 |
| `expired` | `now >= expiresAt` | 拒绝 | 时间到/刷新未成功 |
| `withheld` | 端点绑定缺失/能力不满足 | 拒绝 | 安装快照时校验失败 |
| `unmanaged` | 没有 `expiresAt`，寿命未知 | 注入，但状态/审计标“未管理”；`expiryPolicy=required` 的 binding 拒绝 | 存量 vault / 业务未声明 |
| `revoked` | 业务显式删除/撤销 | 拒绝 | DELETE |

**`reauth_required` 与旧值：** 如果旧 access token 仍未过期，可以继续用到 `expiresAt`（OpenShell 同款），但状态标 `reauth_required` 并立即通知业务；不要在永久失败时立刻丢弃仍可用的旧值，否则可用性白白损失。若旧值已过期，则 `expired`。

**刷新窗口：**

```text
lead = min(max(ttl * 20%, 1m), 15m)   # 可被 refresh.before 覆盖
next_refresh = expiresAt - lead
```

- 没有 `expiresAt` 的凭证：状态 `unmanaged`，不自动刷新，不声称已治理；敏感 binding 可要求 `require_declared`。
- `expiresAt` 缺失但 issuer 返回 `expires_in`：立即换算成绝对 UTC 时间。
- 所有状态转换带 `(subject_generation, credential_generation, revision)`；旧代结果丢弃。

### 5.2 三道门的默认策略

| 操作 | 默认 | 可配置 | 返回 |
|---|---|---|---|
| 数据面 HTTP(S) 请求 | `block` | `block` / `optional_passthrough`（仅显式 optional binding） | 424 `CREDENTIAL_UPDATE_REQUIRED` 或 403 `CREDENTIAL_EXPIRED`（见 §5.3） |
| `create` / `allocate` | `block` | `block` / `wait`（≤300s） | 424 + `credentials[]` + `retryAfterSeconds`；等待期间不交付 Pod |
| `resume` | `block` | `block` / `wait` | 同上；resume 前必须确认 vault 已重推 |
| `exec` / `command` | `block`（若任务声明需要 egress 凭证） | `warn` / `block` / `wait` | 424；`warn` 只记录不阻断，仍不注入过期值 |
| `file` / `port` / `endpoint` | 继承 sandbox 级策略 | `warn` / `block` | 424 |
| `get/list/status` | 永不阻断 | — | 返回状态，便于业务排查 |

> `warn` 的语义是“放行操作，但过期凭证不会被注入”；它不能变成“用过期值继续跑”。如果业务需要匿名访问，应显式把 binding 标为 `optional` 或移除 binding。
>
> **混合凭证集合**：G2 只对本次操作声明为 `required` 的凭证集合做硬门。一个 sandbox 同时绑定了有 TTL 的 OAuth token 和没有 TTL 的静态 key 时：OAuth 过期会阻断依赖它的操作；静态 key 的 `unmanaged` 状态不会阻断无关操作，除非 binding 配了 `expiryPolicy=required`。

### 5.3 数据面判定与响应

判定顺序（从外到内）：

```text
1. 网络策略是否允许 target？否 -> 本地 403（不解析凭证）
2. 是否有 binding 匹配？否 -> 原样转发
3. 凭证是否存在且未过期？否 -> 本地 424/403（不转发）
4. 绑定是否端点匹配、无歧义？否 -> 本地 403（不转发）
5. 注入前 generation/expiry 再检查 -> 注入 -> 上游
```

建议错误形态：

```http
HTTP/1.1 424 Failed Dependency
Content-Type: application/json
Retry-After: 30

{
  "code": "CREDENTIAL_UPDATE_REQUIRED",
  "message": "credential GITHUB_TOKEN expired; update the vault and retry",
  "credentials": [
    {
      "name": "GITHUB_TOKEN",
      "state": "expired",
      "expiresAt": "2026-11-26T12:00:00Z",
      "recovery": "update_credential"
    }
  ],
  "updatePath": "/v1/sandboxes/{sandboxId}/egress/credential-vault"
}
```

- 用 `424` 表示“请求依赖的前置条件失败”，与上游 `401` 区分；如果团队更习惯 `403`，至少保持 `code` + `X-OpenSandbox-Credential-State` 稳定，SDK 按 `code` 判断而不是按状态码猜。
- 不在数据面返回 credential 的真实值、scope 细节或 body；key 名是 sandbox 环境里已有的占位符名，可返回。
- `Retry-After` 只在 `wait` 模式/可恢复场景出现；永久 `reauth_required` 用 `recovery: reauthorize`，不要给虚假重试。
- 过期检查在**首次上游写之前**；流式请求在发送前检查，过期直接终止连接，不把过期值发出去。

### 5.4 业务提醒协议

**事件（push）**，至少覆盖：

| 事件 | 触发 | 负载（不含值） |
|---|---|---|
| `credential.expiring` | 进入刷新窗口 | tenant、sandbox、credential name、expiresAt、recovery |
| `credential.review_due` | `reviewAt` 到达（无硬过期/软提醒） | tenant、sandbox、credential name、reviewAt、lastRotatedAt |
| `credential.expired` | `now >= expiresAt` 且无可用值 | 同上 + 首次观测时间 |
| `credential.refresh_failed` | 刷新临时失败 | 同上 + errorClass、nextRetryAt |
| `credential.reauth_required` | 永久失败 | 同上 + recovery=`reauthorize`/`fix_configuration` |
| `credential.updated` | 业务更新并 ack | revision、expiresAt、source |
| `credential.rejected_upstream` | 可选：上游 401 且确认绑定命中 | host、status、不记录响应体 |

- 去重键：`(tenant, subject, credential, state, expiresAt, revision)`；同一状态只发一次，进入新状态再发。
- webhook 至少一次；失败退避；业务可用 `GET .../credential-status` 拉取兜底。
- 事件不阻塞请求路径；发送失败只影响通知，不影响数据面判定。
- 对池化/多租户，按 tenant 聚合摘要，避免每 sandbox 一条风暴。

**状态（pull）**：

```http
GET /v1/sandboxes/{sandboxId}/credential-status
```

```json
{
  "revision": 42,
  "credentials": [
    {
      "name": "GITHUB_TOKEN",
      "state": "expired",
      "expiresAt": "2026-11-26T12:00:00Z",
      "lastRefreshAt": "2026-11-26T10:55:00Z",
      "recovery": "update_credential",
      "boundHosts": ["api.github.com"]
    }
  ]
}
```

- 只返回 key 名、状态、时间、绑定 host、revision；不返回值。
- `revision` 用于业务更新时做乐观并发；更新成功后 revision 前进，等待者被唤醒。

### 5.5 等待业务更新的协议

**原则：等待只发生在 G2/G3，且必须有上限；数据面不等待。**

请求参数（示例）：

```json
{
  "credentialWaitSeconds": 30,
  "credentialPolicy": "block"
}
```

- `0`：立即返回 424。
- `>0`：服务端注册 waiter，最多等 N 秒（上限 300s）；期间如果 revision 更新且所有必需凭证变为可用，返回 `202` + `waitId` 或直接继续原操作（取决于操作类型）。
- 超时：返回 `424` + `credentials[]` + `retryAfterSeconds`；不执行原操作。
- `waitId` 可查询：`GET /v1/credential-waits/{waitId}` → `pending|satisfied|timed_out|cancelled`。
- 只唤醒，不自动重放：业务用幂等键重新发起；server 对 create/allocate 可保留原意图，但必须显式确认。

**池化分配门：**

- 分配时检查该 sandbox 所需凭证集合；`block` 直接失败，`wait` 在 Pool 侧持有已锁定槽位，超时释放。
- 不要把一个“凭证待更新”的 warm Pod 标记为 Ready 交给业务；这会把故障推迟到第一次 exec。
- 若 sandbox TTL 明显长于凭证剩余寿命，G3 可以给出 `credential_ttl_short` 警告或按策略拒绝；不要默认把短 token 塞进长会话。

### 5.6 更新协议

```http
PATCH /v1/sandboxes/{sandboxId}/egress/credential-vault
{
  "expectedRevision": 42,
  "credentials": {
    "replace": [{
      "name": "GITHUB_TOKEN",
      "source": {"type": "inline", "value": "..."},
      "expiryMode": "declared",
      "expiresAt": "2026-11-26T13:00:00Z",
      "reviewAt": "2026-11-26T12:30:00Z"
    }]
  }
}
```

守卫：

1. `expectedRevision` 不匹配 → `409`，不部分应用。
2. 新 `expiresAt` 必须大于 `now + skew`；除非显式 `source=external` 且带 `reason`，不允许只改时间。
3. refresh-managed 凭证不接受直接改值；走 `reauthorize` / `refresh configure` 语义（OpenShell 同款）。
4. 更新后重新校验 binding host 仍被网络策略覆盖；scope 扩大 → 拒绝。
5. 先写控制面账本，再下发数据面；数据面 ack 后才把状态置 `fresh` 并唤醒 waiter；ack 失败保持旧 revision，返回可重试错误。
6. 更新成功事件带 `revision` 和 `expiresAt`；等待中的业务操作不被自动重放。

### 5.7 非边车/池化拓扑落点

| 关注点 | 设计 |
|---|---|
| 权威位置 | 控制面（server）持有过期元数据、刷新策略、通知账本；数据面（共享 egress）持有明文值与逐请求判定 |
| 下发 | `SubjectSnapshot` 增加 `credentials[].expiresAt/state/generation`；值仍按 OSEP-0012 内存态，快照不落盘 |
| 数据面缓存 | `ActiveSnapshotIfChanged` 的 304 只表示内容未变；每次请求用快照里的绝对 `expiresAt` 判定；过期立即拒绝，不依赖下一次推送 |
| 共享 MITM | 按源 IP 选 subject；凭证过期状态按 subject 隔离；一个 subject 的过期不阻断其他 subject 的无关 flow |
| subject 重绑定 | `runtimeInstanceId/attachmentId` fencing；旧 vault 丢弃；过期状态一起丢弃 |
| 网关重启 | 快照丢失 → deny，直到控制面重装；控制面也要能重推当前 revision；不要把“空 vault”当“无凭证要求” |
| 池化 resume | 新 egress 进程空 vault；resume 前必须重推；G2 检查；当前 `docs/guides/credential-vault.md` 已说明 pause/resume 需重建 vault，设计要把“重建”变成可检查的前置条件 |
| 控制面不可达 | LKG 快照 + 过期硬门；超过 `snapshot_ttl` 后未知目标拒绝；所有分支发 `policy_stale`/`credential_expired` 事件 |
| 持久化 | 过期元数据/状态/绑定可持久化；明文值不落盘（或按加密存储策略）；重启后先恢复状态再要求业务补值 |

### 5.8 兼容与灰度

- `expiresAt` 是**新增可选字段**。旧 vault 没有该字段 → `unmanaged`，保持现有注入行为，避免破坏存量。
- 新部署可配 `credentialExpiryEnforcement: off|warn|enforce`；`warn` 只记录“本应过期”，仍注入（仅迁移期使用，并明确风险）；`enforce` 才阻断。
- `specs/egress-api.yaml` 只做加法：新增 `expiresAt`、`refresh`、`status` 字段/端点；不改变现有 create/patch 语义。
- SDK 生成新类型；各语言适配器增加 `credentialStatus()`/`waitForCredentials()` 可选方法，不强制所有语言一次到位。
- 文档先行：`docs/guides/credential-vault.md` 增加“过期与业务更新”章节，再改实现。

---

## 6. 验收用例

| # | 场景 | 期望 |
|---|---|---|
| V1 | `expiresAt` 已过，请求命中 binding | 本地 424/403，无上游连接；事件 `credential.expired`；日志无值 |
| V2 | `expiresAt` 未来，刷新窗口内 | 请求成功注入；事件 `credential.expiring`；刷新只触发一次（并发 100 请求） |
| V3 | 刷新返回 500 | 旧值继续可用；`refresh_failed`；退避重试；不每请求打 token endpoint |
| V4 | 刷新返回 `invalid_grant` | 状态 `reauth_required`；停止自动重试；旧值用到过期；事件带 `reauthorize` |
| V5 | 刷新成功但数据面 ack 超时 | 不切换 generation；旧值保留到过期；可重试；无半新半旧 |
| V6 | 快照缓存命中 `304` 后凭证过期 | 下一次请求仍被拒绝（证明逐请求检查，不依赖拉取） |
| V7 | 控制面断开 10 分钟 | 未过期凭证继续可用；过期凭证拒绝；`policy_stale` 事件；不直连外网 |
| V8 | 共享网关重启 | 未重装快照前 deny；重装后恢复；过期凭证仍拒绝；其他 subject 不受影响 |
| V9 | 池化分配时凭证过期，`wait=30s` | 不交付 Pod；30s 内更新则交付；超时释放槽位并返回 424 |
| V10 | `exec` 时凭证过期，`warn` 模式 | 操作放行但不注入过期值；事件记录；不把过期值发上游 |
| V11 | 业务更新把 binding host 改到策略外 | 409/400；不改变数据面；scope 扩大事件 |
| V12 | 更新后 pending 操作 | 只唤醒，不自动重放；业务用幂等键重试成功 |
| V13 | 两个 subject 同 host、不同凭证 | A 过期不影响 B；无跨 subject 缓存/状态串用 |
| V14 | 源 IP 伪造 | 请求被拒绝/归属错误即 fail closed；不注入他人凭证 |
| V15 | 签名类（SigV4）凭证过期 | 走重签路径失败并本地拒绝；不把过期签名发上游 |
| V16 | 静态 key 无 `expiresAt`、有 `reviewAt` | `review_due` 事件；仍注入；不阻断；复核后恢复 `fresh` |
| V17 | 同一 sandbox 中 OAuth token 过期 + 静态 key `unmanaged` | 依赖 OAuth 的操作被 424；无关操作不受静态 key 影响；状态分别展示 |

---

## 7. 实施落点

| 层 | 改动 | 备注 |
|---|---|---|
| `specs/egress-api.yaml` | `Credential` 增加 `expiryMode`/`expiresAt`/`reviewAt`/`issuedAt`/`refresh`/`expiryPolicy`；新增 `CredentialStatus`/`CredentialState`；新增 status 端点 | 加法；旧客户端不受影响 |
| `components/egress/pkg/credentialvault` | 记录 `expiresAt`、状态机、刷新窗口、generation；`ActiveSnapshot` 带绝对过期；`ActiveSnapshotIfChanged` 仍只做内容比较 | 逐请求判定在 addon，不在 Store |
| `components/egress/mitmscripts/system.py` | 注入前检查 `now < expiresAt`；过期本地响应；keep-alive/WS 处理；错误只带 key 名/状态 | 与现有 `_select_binding`、redaction 集成 |
| `components/egress/pkg/credentialvault/*`（refresh） | P2：refresh worker、single-flight、错误分级、park、原子提交 | 先 OAuth2 client_credentials/refresh_token，再 GitHub App/STS |
| `server/opensandbox_server` | 凭证状态账本、G2 操作门、wait API、事件/ webhook（P1） | 对 fsb 走 proxy route；对 sidecar 走 18080 |
| SDKs | `expiresAt` 类型、`credentialStatus()`、`waitForCredentials()` | 各语言按生成器更新 |
| `docs/guides/credential-vault.md` | 过期、提醒、等待、错误码、暂停恢复前置 | 文档先行 |
| fast-sandbox profile | subject snapshot 带过期；重启/重绑定 fencing；pool 分配门 | 复用现有 subject registry 与 vault 推送 |

---

## 8. 未验证与边界

- **未实现、未联调**：本文所有设计均为方案；没有改动任何代码，也没有在 k3s/Fastlet 上跑过。
- OpenShell 行为来自 NVIDIA 公开文档（`docs.nvidia.com/openshell/dev/...`）与上一轮本地源码拆解（commit `1358941`）；文档版本可能继续变化。`refresh_before`/`max_lifetime` 的具体默认值、`withheld` 的完整判定条件未逐项实测。
- OpenKruise 的 24h token 默认值来自 2026-04 的 `SecurityIdentityProvider` 提案，当前版本可能已调整；`agentio` EPE credential provider 是独立模块，未确认是否已并入 OpenKruise Agents v0.6 的默认安装。
- E2B Secrets 的公开文档只描述轮换，未找到 TTL/过期 API；`Workload Identity` 的 token 具体寿命未公开。
- CubeSandbox 的 fail-open 注入结论来自上一轮源码拆解；本次只核对了公开文档，未重新读 `CubeEgress/lua/access_phase.lua`。
- agentgateway 的 401/`WWW-Authenticate` 行为来自文档；refresh token 分离是博客设计建议，不确认是否已全部产品化。
- Google Managed Agents 的 OAuth2 刷新描述来自 WorkOS 对比文章的二手转述，未核对 Google 官方文档；只作为“代理持有 refresh token”的旁证，不作为矩阵中的强结论。
- 各 issuer 的具体 token 寿命、刷新错误码、轮换语义需在接入时按 provider 核对；表中“约 1h”等仅为量级。
- 时钟偏差、等待上限、刷新窗口比例、通知去重窗口等数值均为建议值，需按生产负载/业务 SLA 调参。
- 共享网关的吞吐、刷新 worker 的 QPS、每节点 subject 数、池化分配等待对容量的影响，均未压测。

---

## 9. 参考

- NVIDIA OpenShell：`docs.nvidia.com/openshell/dev/how-it-works/providers/profiles`、`.../sandboxes/manage-providers`；源码 `github.com/ai-openshell/openshell`（Apache-2.0）
- OpenKruise Agents：`openkruise.io/kruiseagents/user-manuals/security/credential-injection`、`.../traffic-access-token`、`.../traffic-access-control`；`docs/proposals/20260427-security-identity-provider.md`；源码 `github.com/openkruise/agents`（Apache-2.0）
- OpenKruise `agentio` EPE credential package：`pkg.go.dev/github.com/openkruise/agentio/extensions/epe/pkg/credential`；源码 `github.com/openkruise/agentio`（Apache-2.0）
- E2B：`Introducing E2B Secrets`、`Introducing E2B Workload Identity`、`docs.e2b.dev/secrets`；源码 `github.com/e2b-dev/E2B`（Apache-2.0）
- CubeSandbox：`docs/guide/security-proxy.md`；源码 `github.com/TencentCloud/CubeSandbox`（Apache-2.0，LICENSE 含第三方组件例外）
- agentgateway：`docs/.../backend-authn/token-exchange`、博客 `Credential Injection Patterns for AI Agents` Part 2.5；源码 `github.com/agentgateway/agentgateway`（Apache-2.0）
- 方案型来源：IETF `draft-hartman-credential-broker-4-agents-00`（CB4A，2026-03）；OpenKruise `SecurityIdentityProvider` 提案；E2B Workload Identity 公告
- 辅助/对照：Nango（Elastic-2.0，GitHub API 标 `NOASSERTION`）、Infisical Agent Vault（研究预览，实现未核）、CyberArk Secretless Broker（Apache-2.0）、SPIFFE/SPIRE、Agent Router / LiteLLM / Portkey
- 本仓：`wiki/opensandbox-external-egress-control-plane-and-credentials.md`、`wiki/opensandbox-credential-gateway-industry-designs.md`、`wiki/opensandbox-egress-steering-to-node-proxy.md`、`oseps/0012-credential-vault.md`、`oseps/0022-multi-sandbox-egress-control-plane.md`、`oseps/0023-credential-bound-tls-interception.md`、`docs/guides/credential-vault.md`、`components/egress/docs/policy-traffic-vault-flow.md`
