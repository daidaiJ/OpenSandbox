---
name: egress-credential-identity-propagation-addendum
description: 对《限时凭证的网关治理》的增补：吸收 AWS 可信身份传播（TIP）的身份上下文模型，把出口授权从 R/B/V 三集合扩展为四集合，给出身份绑定、逐请求校验、下游传播、审计字段、缓存失效与 V18–V30 验收
type: project
---

# 限时凭证网关增补：可信身份传播（TIP）与身份上下文

> 增补对象：[限时凭证的网关治理](opensandbox-egress-credential-expiry-and-business-update.md)（`dev` @ `53f29b1f2`）；导出副本 `C:\Users\sheng1.zhang\Downloads\OpenSandbox-限时凭证网关设计-2026-11-26.md`。
> 新输入：AWS Security Blog《Know the identity behind the role: Authorize and audit with trusted identity propagation》（2026-11-24；2026-11-27 抓取）。
> 参考合集：`opensandbox-reference-design-collection-2026-11-26.zip`（主方案 v0.2、出口与凭证 5 篇、MEMORY、bwrap 隔离与执行面文档）。
> 定位：方案设计（未实施）。本文只写增量；原文的 T1–T8 不变量、T1–T7/R1–R7/S1–S8/B1–B9/A1–A6 边界、过期状态机、V1–V17 验收继续有效，合并时按 §2 的映射表回填。
> 证据边界：AWS 文章正文抓取完整；`cleanfetch` 丢失了两段 JSON 代码块（AWS 的 `div.code-toolbar` 命中 go-readability 负向 class `tool`），本文只引用其字段语义，不引用完整 JSON。IAM User Guide 未逐页核对，文末列出待核实项。

---

## 0. 结论

1. 原文回答“凭证还能不能用”，TIP 回答“这次请求代表谁”。这是相互独立的四类授权：网络放行、绑定匹配、凭证有效、身份可信，四者同时满足才注入。注入条件从 `R ∩ B ∩ V` 扩展为 `R ∩ B ∩ V ∩ I`。
2. 身份上下文是一组带范围与有效期的元数据：`(subject, subject_type, issuer, audience, assurance, claims, issued_at, expires_at, generation, source)`。它在沙箱分配/凭证签发时绑定，在同一个 identity generation 内不可变，逐请求校验。
3. 不新增第四道物理门。原文的 G1/G2/G3 各增加身份检查：G1 毫秒级拒绝，G2/G3 可以按 `wait` 模式等待身份补齐，受超时约束。
4. 身份失败默认 fail closed：缺失、过期、签发者不受信、claim 不满足、下游传播失败，都在本地拒绝，不转发。只有 binding 显式声明 `identity.required=false` 才允许无身份注入，并照常记审计。
5. 审计新增 `on_behalf_of` 与 `transaction_context`。身份 generation 进入审计主键和缓存键；日志只记签发者、主体类型、claim 名/哈希和决策，不记原始断言、token 或敏感 claim 值。
6. TIP 的 cached KMS data key 陷阱在本仓有直接对应物：快照 `304`、策略决策缓存、HTTP 连接池、token exchange 缓存。缓存键必须包含 `identity_generation` 与 `audience`，逐请求检查不能在“安装时校验一次”处省略。
7. 分阶段：P0 身份元数据 + 审计；P1 身份硬门 + claim 策略；P2 签名 JWT 下游传播；P3 工作负载身份（K8s SA / OIDC / SPIFFE）与跨集群信任。token exchange 仍按原文留在 P2/P3，不因本文提前。
8. 本文是**类比设计**，不是 IAM TIP 的移植。AWS 的上下文键、CloudTrail 字段和账号/组织传播边界只作为机制参考；OpenSandbox 需要自己的身份来源、信任域和 API。

### 0.1 相对原设计参考的新增能力与案例

原文（doc + zip）已经覆盖 `R/B/V` 判定、凭证过期、刷新/提醒/等待、池化拓扑与 V1–V17。下表只列本文新增、原文没有展开的能力和 case，作为增补范围的检查表。

| 类型 | 新增项 | 原设计参考 | 本文落点 |
|---|---|---|---|
| 能力 | 身份上下文作为第四授权维度 `I` | 只有 `R/B/V` 与源 IP subject | §3 |
| 能力 | 身份绑定、换绑、撤销与池化 fencing | 有 subject/credential generation，无 identity generation | §4.4 / §7.4 |
| 能力 | 身份感知策略（subject_type / issuer / claims） | host/path/method 绑定 | §3.4 |
| 能力 | `on_behalf_of` / `transaction_context` 审计 | 只有 sandbox_id/session_id/subject | §6.4 |
| 能力 | 下游身份 JWT 传播与信任域 | token exchange 只列 P2/P3，无协议 | §5 |
| 能力 | 身份感知缓存键（快照/策略/连接池/交换） | subject + credential + policy revision | §8 |
| 能力 | 工作负载身份来源（K8s SA / OIDC / SPIFFE） | 源 IP 主体；token exchange 未展开 | §4.2 / §11 |
| 能力 | 身份状态机（与凭证状态正交） | 只有凭证状态机 | §7 |
| 能力 | 身份失败语义与错误码 | 只有 `credential_*` 错误 | §5.7 / §6.3 |
| 能力 | 身份威胁模型（伪造/重放/claims 提权/串租户） | 只有 anti-spoof / 串租户基线 | §9 |
| Case | 身份缺失、过期、不受信、claim 拒绝、错配 | V1–V17 无身份 case | V18–V21 / V30 |
| Case | 池化复用换用户、身份续期 vs 凭证刷新 | 池化复用只 fence subject/credential | V24–V26 |
| Case | 快照 304 + 身份过期、连接池跨身份复用 | 304 只验证书 | V23 / §8 |
| Case | 下游 audience 错配、重放、传播环 | 无传播协议 | V27–V28 |
| Case | optional 身份 / `unmanaged` | 有 optional 凭证/未管理状态 | V29 |
| Case | 身份源故障、时钟偏差 | 有控制面不可达/LKG | §5.7 / §9 |

不在本文范围：原文已展开的 `R/B/V` 判定、凭证过期状态机、刷新/提醒/等待协议、池化拓扑；per-process 身份、完整 IdP/STS、第三方 SaaS 的 token exchange 协议仍按原文 P2/P3。

---

## 1. TIP 的机制拆解

### 1.1 附着点：签发时绑定，而不是请求时拼

TIP 在凭证签发时把身份上下文附到 role session：外部 SAML/OIDC IdP、IAM Identity Center、X.509（IAM Roles Anywhere）三路来源，先验证身份，再把上下文写进 session。上下文在 session 生命周期内不可变，STS AssumeRole 会把它带进新 session，forward access sessions 也会把它带到下游服务。

对本仓的直接含义：

- 身份绑定发生在 **sandbox 分配 / 凭证快照生成**，不在 MITM 请求里从 header 猜。
- 同一个 identity generation 内，身份上下文不可变；换用户、换任务、池化复用都要递增 identity generation，并撤销旧凭证。
- 下游请求的身份传播是**签发动作**（网关签名），不是把入站 header 原样透传。

### 1.2 上下文键与审计字段

AWS 用三组键表达身份上下文：

| AWS 键 | 含义 | 本仓类比 |
|---|---|---|
| `aws:OriginIdentity/Subject` | 发起请求的用户或工作负载 | `osb:OriginIdentity/Subject` |
| `aws:OriginIdentity/SubjectType` | `user` / `workload` | `subject_type` |
| `aws:OriginIdentity/Issuer` | 签发身份的来源 | `issuer` |
| `aws:OriginIdentity/FederatedProviderArn` | 验证身份的 IdP / trust anchor | `provider_ref` |
| `aws:TransactionContext/IdentityProvider/*` | IdP 的附加 claim（风险分、CI/CD 工作流名等） | `claims`（白名单） |
| `aws:IdentityCenterInstanceArn` / `aws:IdentityStoreArn` | Identity Center 实例/目录 | `tenant` / `directory_ref`（可选） |

审计落在 CloudTrail 的 `userIdentity` 里：`onBehalfOf` 记录 `aws:OriginIdentity`，`transactionContext` 记录 IdP claims。授权策略可以直接对这些键做条件判断，例如“issuer 必须是 `idp.example.com`，且 `riskScore <= 30`”。

本仓的审计字段应与这套结构同构，而不是只加一个 `user` 字符串：

```json
{
  "on_behalf_of": {
    "subject": "user:alice",
    "subject_type": "user",
    "issuer": "https://idp.example.com",
    "assurance": "sso"
  },
  "transaction_context": {
    "department": "finance",
    "task_id": "task-20261127-001",
    "risk_level": "low"
  }
}
```

### 1.3 传播边界与缓存陷阱

TIP 有三条边界处理值得直接借：

- **传播边界显式**：上下文只传播到 IdP 所在账号内的目标角色，或同一 AWS Organization 内的目标角色；跨边界不会静默延续。类比到本仓：身份 JWT 只在同一个信任域（集群/命名空间/租户）内有效，跨集群传播必须显式联邦，否则剥离并拒绝。
- **缺失键默认拒绝**：Allow 语句使用不带 `IfExists` 的操作符；`StringEqualsIfExists` 在键缺失时会为真，不能用来表达“必须有身份”。本仓的 claim 条件也要区分“缺失 = false”与“缺失 = 跳过”。
- **缓存键必须含身份**：AWS KMS 的 cached data key 以 role 为缓存键，不含 TIP 上下文；后续 session 复用缓存键时不会再发授权请求，导致新的 TIP 条件根本没被评估。本仓的快照、策略、连接池、token exchange 缓存都有同类风险。

### 1.4 与本仓的概念映射

| AWS TIP | OpenSandbox 类比 | 采用方式 |
|---|---|---|
| IAM role session | sandbox subject / session | 保留现有 subject；身份作为附加维度 |
| 凭证签发时附着身份 | 分配/快照生成时绑定 | P0 起做 |
| `aws:OriginIdentity/*` | `osb:OriginIdentity/*` | 字段结构借鉴，命名独立 |
| IdP claims | 业务层 claims | 白名单 + 类型化 |
| CloudTrail `userIdentity.onBehalfOf` | 审计 `on_behalf_of` | P0 起做 |
| STS AssumeRole 传播 | 下游凭证交换 / 角色代入 | P2/P3，交换时携带 |
| Forward access sessions | 服务间调用链 | P2，`act` 链 + 最大深度 |
| 账号/组织边界 | 命名空间/集群信任域 | P1 起做 |
| KMS cached data key | 快照/策略/连接池缓存 | P0 起改缓存键 |
| Outbound identity federation JWT | 网关签发的身份 JWT | P2 |
| IAM policy conditions | binding.identity requirements | P1 |
| 250+ 支持服务 | 下游 audience 注册表 | P2 |

### 1.5 参考合集的使用方式

| 合集文件 | 本文吸收点 |
|---|---|
| `00-主方案/...next-stage-design.md` §4.4/§4.7/§6.2 | subject 粒度、审计 schema、快照字段；本文在其上增加 identity |
| `04-出口与凭证/...external-egress-control-plane-and-credentials.md` §4/§5 | 控制面/数据面分离、快照协议；身份元数据放控制面，逐请求判定放数据面 |
| `04-出口与凭证/...credential-gateway-industry-designs.md` §1.3/§7 | 身份粒度现状（源 IP → subject）与 token exchange 的 P2/P3 定位 |
| `04-出口与凭证/...egress-steering-to-node-proxy.md` | 主体识别与原始目的还原；身份检查不替代送流/防伪 |
| `04-出口与凭证/...k8s-networkpolicy-vs-egress-sidecar.md` | 传输边界仍是 NetworkPolicy + 节点代理；身份是凭证层的第四维 |
| `01-业务背景/MEMORY.md` D-3/D-7 | 池化主路径、非边车共享网关；身份绑定必须适配池化复用 |
| `03-bwrap隔离/*` | 共享 Pod 网络下代理看不到进程身份；本文不虚构 per-process 身份 |

---

## 2. 原设计的缺口与回填位置

| 原文位置 | 现有内容 | 缺口 | 本文回填 |
|---|---|---|---|
| §1.1 三集合 | `R` 网络、`B` 绑定、`V` 有效期 | 没有“这次请求代表谁” | §3 增加 `I` 集合 |
| §1.3 T2/T3 | 决策与交付分离、最后责任时刻检查 | 身份决策没有进入“最后时刻” | §8 扩检查顺序与缓存键 |
| §4.4 主体识别 | 源 IP → subject；session 用占位符 | 只有网络主体，没有业务主体 | §4 身份模型与粒度 |
| §4.7 审计 | `sandbox_id`、`session_id`、`subject` | 没有用户/工作负载、issuer、claims | §6.4 审计 schema |
| §5.3 数据面判定 | 网络 → 绑定 → 凭证 → 端点 | 身份检查缺失 | §3.3 / §8.3 插入身份检查 |
| §5.4 业务提醒 | 凭证过期/刷新事件 | 没有身份过期/撤销事件 | §7.3 身份状态与事件 |
| §5.7 非边车拓扑 | 快照 304、连接池、subject fencing | 缓存键没有身份 generation | §8.2 缓存清单 |
| §4.4 B1–B9 | 业务更新与等待 | 等待协议只覆盖凭证 | §3.3 / §7.4 身份补齐与换绑 |
| §6 V1–V17 | 过期验收 | 没有身份 case | §10 V18–V30 |

---

## 3. 四集合与三道门

### 3.1 `I` 集合的定义

对一次出站请求：

```text
I = 身份上下文存在
    且 issuer/签名/audience 可信
    且 now < identity.expires_at
    且 subject_type/claims 满足 binding.identity 的条件
```

当 binding 显式 `identity.required=false` 且没有身份上下文时，`I=true` 但状态记 `unmanaged`，仍然写审计；身份存在且有效时照常记 `ok`。这样“身份可选”不会退化成“身份不记录”。

### 3.2 组合矩阵

| 组合 | 含义 | 行为 |
|---|---|---|
| `R ∧ B ∧ V ∧ I` | 网络、绑定、凭证、身份都满足 | 注入；审计记录 `on_behalf_of` |
| `R ∧ B ∧ V ∧ ¬I` | 身份缺失/过期/不受信/claim 不满足 | 本地 424/403；不转发；发身份事件；除非 binding 显式 optional |
| `R ∧ B ∧ ¬V ∧ I` | 身份没问题，凭证过期/缺失 | 走原文 §5.3 的凭证失败；审计仍带身份 |
| `R ∧ ¬B` | 允许访问但不需要凭证 | 透明转发；若策略要求身份，按 `I` 单独判定 |
| `¬R` | 网络策略不允许 | 本地拒绝；不解析凭证/身份 |

### 3.3 三道门各加什么

| 门 | 原检查 | 新增身份检查 | 失败语义 |
|---|---|---|---|
| **G1 请求门** | 网络、binding、凭证过期、端点 | 身份存在、签发者、audience、exp、claim 条件 | 毫秒级 424/403；不等待 |
| **G2 操作门** | create/allocate/resume/exec 的凭证前置 | 身份断言有效；敏感操作要求 `subject_type=user`；可 `wait` 等业务补身份 | 可等待，受 `identityWaitSeconds` 上限约束 |
| **G3 分配门** | warm Pod 的凭证前置 | 分配时把身份 generation 绑到 slot；不复用旧身份 | 不交付带旧身份的 Pod；超时释放槽位 |

等待仍然只发生在控制面操作边界。数据面不等待人工补身份；这一点与原文的裁决一致。

### 3.4 策略条件

binding 的身份条件建议用结构化表达，避免把表达式塞进字符串：

```yaml
identity:
  required: true
  subject_types: [user]
  issuers:
    - https://idp.example.com
  claims:
    - key: department
      op: in
      values: [finance, treasury]
    - key: risk_score
      op: lte
      value: 30
  propagation:
    mode: jwt
    audience: https://internal.example.com
```

规则：

1. **claim 必须在白名单内**；未知 claim 在策略发布时拒绝，不在运行时静默放行。
2. **缺失 claim 对 Allow 条件为 false**；需要“缺失也拒绝”的 Deny 要显式写 `missing: deny`，不能借用 `IfExists` 语义。
3. **issuer/audience 不做通配**；多签发者用列表，跨信任域用联邦，不用 `*`。
4. **策略决策缓存键**包含 `subject + identity_generation + claims_hash + action + resource + policy_revision + credential_generation`；allow 不跨身份 generation 复用。
5. **`audit` 模式只用于迁移**：记录 would-deny，仍注入；一旦 binding 标为 `required`，进入 `enforce`，身份就不是可灰度项。

### 3.5 身份与凭证的生命周期独立

| 事件 | 身份 | 凭证 | 结果 |
|---|---|---|---|
| 身份过期 | `expired` | 仍 `fresh` | 身份必需 binding 拒绝；凭证不删，等身份恢复 |
| 凭证过期 | `ok` | `expired` | 走原文凭证失败；审计带身份 |
| 凭证刷新 | 不变 | 新 generation | 身份 generation 不变；刷新结果不得改变 `on_behalf_of` |
| 身份刷新（同一 subject） | 新 exp/claims | 不变 | 原子切换身份 generation；同一 subject 的在途请求可完成 |
| 用户切换/换绑 | 新 subject | 撤销旧凭证 | 新 generation；旧代请求拒绝；旧凭证、连接池、缓存全部失效 |
| 身份撤销 | `revoked` | 立即拒绝 | 唤醒 waiter；不自动重建 |

---

## 4. 身份模型

### 4.1 结构

```json
{
  "subject": "user:alice",
  "subject_type": "user",
  "issuer": "https://idp.example.com",
  "audience": "opensandbox:cluster-a",
  "assurance": "sso",
  "claims": {
    "department": "finance",
    "risk_score": 12,
    "task_id": "task-20261127-001"
  },
  "issued_at": "2026-11-27T10:00:00Z",
  "expires_at": "2026-11-27T11:00:00Z",
  "generation": 7,
  "source": "business_task_token"
}
```

| 字段 | 约束 |
|---|---|
| `subject` | 规范化后的稳定 ID；用户用 `user:<id>`，工作负载用 `workload:<ns>/<sa>` |
| `subject_type` | `user` / `workload` / `sandbox` / `service` |
| `issuer` | 完整 HTTPS issuer；不接受裸域名 |
| `audience` | 接收方标识；传播时按目标服务收窄 |
| `assurance` | `sso` / `token` / `certificate` / `spiffe` / `none` |
| `claims` | 白名单、标量、大小上限；不含 secret |
| `generation` | 单调递增；换绑/刷新递增 |
| `source` | `business_task_token` / `k8s_sa` / `oidc` / `spiffe` / `manual` |

### 4.2 可信来源

| 来源 | 机制 | 强度 | 阶段 |
|---|---|---|---|
| 业务层签发的任务令牌 | 业务层用私钥签 JWT，携带 user/department/task；server 验签 | 中–强 | **P0 推荐** |
| K8s ServiceAccount projected token | audience 限定；server/gateway 用 TokenReview 或 JWKS 校验 | 强（工作负载） | P2 |
| OIDC IdP | 用户 SSO；token exchange 或 ID token 校验 | 强（用户） | P2/P3 |
| SPIFFE JWT-SVID / mTLS | 每 sandbox 工作负载身份；短 TTL | 强 | P3 |
| 人工/管理端写入 | 测试与兜底；必须审计 | 弱 | P0（仅测试） |

**不接受**：沙箱自带的 `X-OSB-Identity`、`X-Forwarded-User`、自定义 claims header。身份只能由平台注入或由 server 验签后写入快照。

### 4.3 粒度

| 粒度 | 能证明什么 | 不能证明什么 | 默认 |
|---|---|---|---|
| tenant/department | 归属部门 | 具体用户 | 审计维度 |
| user | 谁发起的任务 | 进程级行为 | 业务提供时启用 |
| workload | 哪个应用/SA 在调用 | 哪个终端用户 | 短任务的默认身份 |
| sandbox | 哪个沙箱实例 | 沙箱内哪个会话/进程 | 传输主体（源 IP） |
| session | 哪个隔离会话 | 非 HTTP/无占位符流量 | 敏感池按需 |

沿用原文的裁决：不虚构 per-process 身份；沙箱内多会话共享 IP 时，身份按 sandbox 级授权，敏感池再用唯一占位符 + L7 绑定提升到 session 级。

### 4.4 绑定、换绑与撤销

**分配时绑定**：

1. 业务层在 create/allocate 请求中带签名身份断言（或由业务层写入 server 的 identity API）。
2. server 验签、校验 issuer/audience/exp、规范化 claims，生成 `identity_generation`。
3. 快照写入身份元数据；data plane ack 后 sandbox 才 Ready。
4. 池化模式下优先走 server 的 allocate 请求字段，不把身份断言放进 Pool 模板的静态 env。若业务只能经 `taskTemplate` 注入，断言必须是短 TTL、`audience=opensandbox`、绑定 sandbox generation 的一次性 token，且不能作为下游传播凭证。
5. 身份断言原文默认不落 Pod spec/env；仅 `taskTemplate` 兼容路径例外，按上一条约束处理。需要传播时由网关重新签发短 JWT。

**池化复用**：

- 每次分配生成新的 `identity_generation`；旧 generation 的凭证、连接池、策略缓存、DNS 缓存全部失效。
- 不复用“上一个用户”的身份；复用前必须显式 rebind。
- 如果业务层没有提供身份，分配可以按 `identityPolicy` 选择 `block` / `wait` / `workload_only`（用 K8s SA/工作负载身份，不要求 user 身份）。

**换绑/用户切换**：

- 显式 API 或新 sandbox；不做“同一 sandbox 内静默换用户”。
- 换绑递增 generation，撤销旧凭证，`conntrack -D` 清旧流，唤醒等待者；旧 generation 的后续请求立即拒绝。
- 同一 subject 的续期可让在途请求完成；subject 变化立即拒绝旧代，不做在途兼容。

**撤销**：

- 业务删除/禁用用户、任务结束、身份源撤销 → `identity.revoked` 事件；数据面立即拒绝。
- 撤销不自动重建；需要业务重新分配或重新授权。

### 4.5 claims 治理

- **白名单**：只接受策略需要的 claim；其他 claim 丢弃并计数。
- **类型化**：字符串、数字、布尔、字符串数组；拒绝嵌套对象和超大值。
- **规范化**：department 统一小写；risk_score 统一数值；时间统一 UTC。
- **隐私**：敏感 claim 只存哈希或分类标签；审计写 claim 名 + 哈希，不写原值。
- **来源绑定**：claim 必须来自已验签的断言；不从 sandbox 环境变量或请求 header 合并。

---

## 5. 传播设计

### 5.1 传播模式

| 模式 | 做法 | 适用 | 阶段 |
|---|---|---|---|
| `none` | 不向 upstream 添加身份 | 第三方 API 默认 | P0 |
| `header` | 注入 `X-OSB-On-Behalf-Of`（仅内网 + mTLS） | 过渡；不作为安全边界 | P1 |
| `jwt` | 网关签发短 JWT，放 `Authorization` 或 `X-OSB-Identity` | 内部服务、需要下游授权/审计 | **P2 推荐** |
| `exchange` | RFC 8693 / RFC 7523 换上游 token | 上游支持 token exchange | P2/P3 |

默认 `none`：绝大多数第三方 SaaS 不认识 OpenSandbox 身份，强行加 header 只会破坏请求。需要下游按身份授权的内部服务显式声明 `jwt`。

### 5.2 身份 JWT

```json
{
  "iss": "https://egress.cluster-a.opensandbox.internal",
  "sub": "user:alice",
  "sub_type": "user",
  "aud": "https://internal.example.com",
  "iat": 1764237600,
  "exp": 1764237660,
  "jti": "01J...",
  "sandbox_id": "sb-123",
  "tenant": "dept-a",
  "task_id": "task-20261127-001",
  "identity_generation": 7,
  "claims": {"department": "finance"},
  "act": {"sub": "sandbox:sb-123"}
}
```

规则：

- 网关用 per-cluster/per-tenant 私钥签名，发布 JWKS；密钥轮换有 `kid` 重叠窗口。
- `exp` 短（建议 60s，按调用链长度调整）；`jti` 用于重放缓存。
- `aud` 必须是具体服务标识；不接受 `*`。
- `claims` 只放下游需要的白名单字段；敏感 claim 用分类标签。
- `act` 表达代理链；最大深度 3，检测环。
- 不把业务层原始断言直接转发；网关重新签发，避免把业务 IdP 的受众/密钥暴露给下游。

### 5.3 下游校验

下游至少检查：

1. 签名与 `kid`（JWKS 缓存并后台刷新；`kid` 未命中时强制刷新）。
2. `iss` 在信任列表内。
3. `aud` 等于自身标识。
4. `exp`/`iat` 在允许偏差内（建议 30s）；`exp` 到点硬拒绝。
5. `jti` 在窗口内未重放。
6. `sub_type` 与所需类型匹配；`claims` 条件满足。
7. 可选：回调网关 introspection 检查 sandbox 是否已撤销/换绑。

### 5.4 信任域

- **集群内**：一个 issuer，按租户分密钥；下游信任本集群 JWKS。
- **跨集群**：显式联邦，交换 trust bundle；没有联邦就剥离身份，`propagation=required` 的 binding 直接拒绝。
- **跨租户**：issuer/audience 带租户标识；拒绝另一租户的 token；不共享签名密钥。
- 这对应 TIP 的“IdP 所在账号 / 同组织”边界：跨边界不静默延续。

### 5.5 调用链

- 服务 A 收到身份 JWT 后调用服务 B：A 可以用自己的服务身份 + `act` 链转发原 `sub`，或重新向网关申请 audience=B 的短 JWT。
- `act` 链保留原始主体和每一跳；最大深度 3；出现环直接拒绝。
- 下游只应信任自己 `aud` 的 token；不能拿 audience=A 的 token 调 B。
- 任何一跳“丢弃身份”都必须显式配置；`propagation=required` 的 binding 不允许丢弃。

### 5.6 STS / AssumeRole 类比

- 如果 P2 增加云凭证交换（AssumeRole、STS、OIDC federation），交换请求必须携带身份上下文；生成的 session 元数据记录 `on_behalf_of`。
- 下游角色代入默认继承身份；如果上游不支持身份上下文，把该 provider 标为 `identity_blind`，限制其 binding 范围并审计。
- 不允许“角色切换后身份静默消失”；这正是 TIP 传播边界要解决的问题。

### 5.7 失败语义

| 失败 | 行为 | 错误 |
|---|---|---|
| 分配时无身份且 binding required | 不交付；可 wait | `identity_context_required` |
| 身份过期 | 本地拒绝；不转发 | `identity_context_expired` |
| issuer/签名/audience 不匹配 | 本地拒绝 | `identity_untrusted` |
| claim 条件不满足 | 本地拒绝 | `identity_claim_denied` |
| sandbox/tenant 与身份不匹配 | 本地拒绝 | `identity_mismatch` |
| 下游 JWT 传播失败 | 本地拒绝；不降级 | `identity_propagation_failed` |
| 下游拒绝 JWT | 不重试无身份请求；记录上游状态 | 502 + 事件 |
| 身份源不可达 | required binding 拒绝；optional 记录 `unmanaged` | `identity_source_unavailable` |

---

## 6. 数据模型与 API 增量

### 6.1 快照

在原文 §6.2 的快照上增加：

```json
{
  "subject": "sandbox:sb-123",
  "generation": 42,
  "revision": "sha256:...",
  "identity": {
    "subject": "user:alice",
    "subject_type": "user",
    "issuer": "https://idp.example.com",
    "audience": "opensandbox:cluster-a",
    "assurance": "sso",
    "claims": {"department": "finance", "risk_score": 12},
    "issued_at": "2026-11-27T10:00:00Z",
    "expires_at": "2026-11-27T11:00:00Z",
    "generation": 7,
    "source": "business_task_token"
  },
  "identity_policy": {
    "mode": "enforce",
    "required_subject_types": ["user"],
    "allowed_issuers": ["https://idp.example.com"]
  },
  "credentials": [
    {
      "key": "OSB_CRED_EXAMPLE",
      "identity": {
        "required": true,
        "subject_types": ["user"],
        "issuers": ["https://idp.example.com"],
        "claims": [{"key": "department", "op": "in", "values": ["finance"]}],
        "propagation": {"mode": "jwt", "audience": "https://internal.example.com"}
      }
    }
  ]
}
```

### 6.2 binding 增量

```json
{
  "identity": {
    "required": true,
    "subject_types": ["user"],
    "issuers": ["https://idp.example.com"],
    "claims": [
      {"key": "department", "op": "in", "values": ["finance"]},
      {"key": "risk_score", "op": "lte", "value": 30}
    ],
    "propagation": {"mode": "jwt", "audience": "https://internal.example.com"},
    "on_missing": "block"
  }
}
```

`on_missing` 取值：`block`（默认）/ `wait`（仅 G2/G3）/ `optional`（注入并审计 `unmanaged`，等价于 `identity.required=false`）。`wait` 不适用于 G1。

### 6.3 status 与错误码

`GET /v1/sandboxes/{sandboxId}/credential-status` 增加 `identity`：

```json
{
  "identity": {
    "state": "ok",
    "subject": "user:alice",
    "subject_type": "user",
    "issuer": "https://idp.example.com",
    "expires_at": "2026-11-27T11:00:00Z",
    "generation": 7,
    "recovery": "none"
  },
  "revision": 42
}
```

| 场景 | HTTP | code |
|---|---|---|
| 缺少必需身份 | 424 | `identity_context_required` |
| 身份过期 | 424 | `identity_context_expired` |
| 签名/issuer/audience 不受信 | 403 | `identity_untrusted` |
| claim 条件不满足 | 403 | `identity_claim_denied` |
| 身份与 sandbox/tenant 不匹配 | 403 | `identity_mismatch` |
| 下游传播失败 | 502 | `identity_propagation_failed` |
| 身份源不可达 | 503 | `identity_source_unavailable` |

错误消息只返回主体类型、issuer、状态、`expiresAt`、claim 名；不返回原始断言、token、敏感 claim 值。

### 6.4 审计 schema

在原文 §4.7 的事件上增加：

```json
{
  "ts": "2026-11-27T10:30:00Z",
  "request_id": "req-...",
  "node": "node-a",
  "sandbox_id": "sb-123",
  "session_id": "sess-...",
  "subject": "sandbox:sb-123",
  "on_behalf_of": {
    "subject": "user:alice",
    "subject_type": "user",
    "issuer": "https://idp.example.com",
    "assurance": "sso"
  },
  "transaction_context": {
    "department": "finance",
    "task_id": "task-20261127-001"
  },
  "identity_generation": 7,
  "identity_decision": "allow",
  "identity_reason": "claims:department",
  "credential_generation": 42,
  "action": "credential:use",
  "destination": "api.example.com:443",
  "method": "POST",
  "path": "/v1/items",
  "decision": "allow",
  "policy_revision": "sha256:..."
}
```

约束：

- `on_behalf_of` 始终写；没有身份时写 `{"subject":null,"subject_type":"anonymous","issuer":null}`，不能省略字段。
- `transaction_context` 只写白名单 claim；敏感值写 `sha256:...` 或分类标签。
- 审计事件幂等、可重放；审计失败不 fail-open，沿用原文的本地缓冲策略。
- 指标新增 `identity_denied_total{reason}`、`identity_missing_total`、`identity_propagation_failed_total`。

### 6.5 兼容与灰度

- 新字段全部可选；旧快照没有 `identity` → `identity_state=unmanaged`，保持现有注入行为。
- `identityPolicy: off | audit | enforce`，默认 `off`；`audit` 只记录 would-deny；`enforce` 才阻断。
- `identity.required` 默认 `false`；敏感 binding 显式设为 `true`。
- 错误码新增，不改现有 `credential_*` 语义；SDK 按 `code` 分支，不按状态码猜。
- spec 只做加法：`specs/egress-api.yaml` 增加 `IdentityContext`、`IdentityRequirement`、`IdentityState`、`IdentityPropagation`。

---

## 7. 状态机与 fencing

### 7.1 身份状态

| 状态 | 含义 | 数据面行为 |
|---|---|---|
| `unbound` | 尚未绑定身份 | required binding 拒绝；optional 记 `unmanaged` |
| `ok` | 身份有效且满足条件 | 允许注入 |
| `expiring` | 进入过期窗口，仍有效 | 允许；触发刷新/提醒 |
| `expired` | `now >= expires_at` | 拒绝 |
| `untrusted` | 签名/issuer/audience 校验失败 | 拒绝 |
| `mismatch` | subject/tenant 与 sandbox 不匹配 | 拒绝 |
| `revoked` | 业务撤销/用户禁用/任务结束 | 拒绝 |
| `unmanaged` | 没有身份元数据（binding optional 或无要求） | optional 注入并审计；required 拒绝 |

### 7.2 与凭证状态的组合

| 凭证状态 | 身份状态 | 结果 |
|---|---|---|
| `fresh` / `expiring` | `ok` | 注入 |
| `fresh` / `expiring` | `expired` / `untrusted` / `mismatch` / `revoked` | 拒绝（身份门优先） |
| `fresh` / `expiring` | `unmanaged` 且 binding optional | 注入；审计 `unmanaged` |
| `fresh` / `expiring` | `unmanaged` 且 binding required | 拒绝（身份门） |
| `expired` / `unconfigured` | 任意 | 拒绝（凭证门） |
| `reauth_required`（旧值仍有效） | `ok` | 旧值可用到过期，审计 `reauth_required` |
| `revoked` | 任意 | 拒绝 |

### 7.3 转换

| 转换 | 触发 | 动作 |
|---|---|---|
| `unbound → ok` | 分配绑定/业务补身份 | 写 generation；快照 ack；审计 `identity.bound` |
| `ok → expiring` | `now >= expires_at - lead` | 发 `identity.expiring`；尝试刷新 |
| `expiring → expired` | `now >= expires_at` | 发 `identity.expired`；拒绝 |
| `ok/expiring → revoked` | 撤销/禁用/任务结束 | 发 `identity.revoked`；撤销凭证；唤醒 waiter |
| `ok/expiring → mismatch` | sandbox/tenant 与身份不一致 | 拒绝；告警；不自动修复 |
| `expired/revoked → ok` | 业务重新绑定/刷新 | 新 generation；旧凭证失效 |
| 任意 → `untrusted` | 验签/issuer/audience 失败 | 拒绝；不重试同一断言 |

事件命名与原文保持一致：`identity.bound`、`identity.expiring`、`identity.expired`、`identity.revoked`、`identity.refresh_failed`、`identity.propagation_failed`。

### 7.4 池化复用与 fencing

```text
allocate(slot, identity_assertion)
  → validate assertion
  → identity_generation = slot.generation + 1
  → revoke old credentials / flush caches / conntrack -D
  → snapshot{subject, identity_generation, credentials}
  → data plane ack
  → sandbox Ready
```

- fencing 扩为四元组 `(subject_generation, identity_generation, credential_generation, revision)`。
- 旧 generation 的刷新结果、token exchange 结果、策略缓存一律丢弃。
- 分配门不把“身份待补齐”的 warm Pod 标为 Ready；等待超时释放槽位。

### 7.5 刷新规则

- 凭证刷新不改变身份；刷新回调不得覆盖 `on_behalf_of`。
- 身份刷新（同一 subject）递增身份 generation；同一 subject 的在途请求可完成，后续请求用新代。
- 身份 subject 变化（换用户）必须撤销旧凭证并拒绝旧代；不做“凭证沿用、身份替换”。
- 身份与凭证的 generation 独立；审计同时记录两者。

---

## 8. 缓存与“最后责任时刻”

### 8.1 TIP 的 cached KMS data key 教训

AWS 的 cached data key 用 role 作为缓存键，不含 TIP 上下文；后续 session 复用该 key 时不会重新授权，新的 TIP 条件没有被评估。本仓的对应物是以下缓存：

- 快照 `ActiveSnapshotIfChanged` 的 `304`；
- 策略决策缓存；
- DNS 缓存；
- HTTP/2 连接池；
- token exchange 结果缓存；
- 凭证刷新缓存；
- 审计/指标聚合缓存（只读，风险低）。

结论：**缓存键必须含身份 generation + audience + claims hash**；“安装时校验过”不能替代逐请求检查。

### 8.2 缓存清单

| 缓存 | 现有键（原文） | 必须增加 | 失效 |
|---|---|---|---|
| 快照 304 / revision 比较 | subject + revision | revision 必须覆盖 identity_generation | 身份/凭证 generation 变化 |
| 策略决策 | subject + action + resource + policy_revision | identity_generation + claims_hash + audience + credential_generation | 任一变化；deny 不长期缓存 |
| DNS | subject + qname + qtype | policy_revision | TTL；不跨 subject |
| HTTP 连接池 | subject + upstream + credential_generation | identity_generation + audience | 身份/凭证变化；空闲/撤销 |
| token exchange | subject + resource | issuer + audience + claims_hash | TTL = min(token, identity) |
| 凭证刷新 | subject + credential | 不增加身份键 | 身份变化时撤销 |
| 审计缓冲 | node | 无 | 容量/时间；不 fail-open |

### 8.3 判定顺序（扩原文 §5.3）

```text
1. 网络策略是否允许 target？否 -> 本地 403
2. 是否有 binding 匹配？否 -> 原样转发（若策略允许）
3. 身份是否存在、可信、未过期？否 -> 本地 424/403（不转发）
4. 身份是否满足 binding 的 subject_type/issuer/claims？否 -> 本地 403
5. 凭证是否存在且未过期？否 -> 本地 424/403（不转发）
6. 绑定是否端点匹配、无歧义？否 -> 本地 403
7. 注入前再检查 identity_generation + credential_generation + expiry
8. 注入 / 签名传播 -> 上游
9. 审计 on_behalf_of + transaction_context
```

身份检查放在凭证检查之前：没有可信身份时，不应解析/注入凭证，避免“先拿到凭证再发现身份不对”的侧信道。

### 8.4 304 与安装时校验

- `304` 只表示快照内容未变，不表示凭证或身份仍有效。
- 每次请求用快照里的绝对 `expires_at` 和 `identity_generation` 判定。
- 控制面推送新 generation 时，data plane 原子切换；旧 generation 在 grace 内只接受在途请求。
- 控制面不可达时，last-known-good 仍受身份/凭证硬门约束；超过 TTL 不扩展 allow。

---

## 9. 威胁模型与守卫

| 威胁 | 场景 | 守卫 |
|---|---|---|
| 身份伪造 | 沙箱伪造 `X-OSB-Identity` / `Authorization` | 入口剥离；身份只来自 server 验签或平台注入 |
| 断言重放 | stolen task token 复用 | 短 exp、audience、`jti`、绑定 sandbox generation、mTLS |
| claims 注入/提权 | 客户端自带 `department=finance` | 只接受签名断言；白名单；类型化；不合并客户端 claims |
| 跨租户混淆 | A 租户的 token 调 B 租户服务 | issuer/audience/tenant 三重匹配；拒绝跨租户；分密钥 |
| 池化旧身份 | warm Pod 复用上一个用户 | 新 identity_generation；撤销凭证；清连接池/缓存/conntrack |
| 身份/凭证错配 | Alice 的身份 + Bob 的凭证 | binding 要求 subject 匹配；凭证 scope owner 校验；审计 |
| 传播环/深度 | A→B→A 无限代理 | `act` 链最大深度 3；环检测；audience 收窄 |
| 下游信任错配 | 服务接受任意 `aud` | audience 注册表；契约测试；短 exp；JWKS 轮换 |
| 敏感 claim 泄漏 | 错误消息/日志带部门、风险分 | 白名单；哈希/分类；错误只带 claim 名 |
| 身份源故障 | IdP/业务 token 服务不可达 | required binding fail closed；optional 记 `unmanaged`；事件/告警 |
| 时钟偏差 | 一边有效一边过期 | UTC 绝对时间；30s 仅用于刷新调度；使用门按 `now >= exp` |
| 交换混淆 | token exchange 拿错 audience | `audience`/`resource` 绑定；禁用通配；单次使用 |

---

## 10. 验收用例（V18–V30）

| # | 场景 | 期望 |
|---|---|---|
| V18 | binding 要求身份，sandbox 无身份 | 分配/请求本地 424；无上游连接；事件 `identity_context_required` |
| V19 | 身份已过期，凭证仍有效 | G1 本地 424；不注入；审计带 `identity.expired` |
| V20 | 身份签名/issuer/audience 不受信 | 403；不解析凭证；告警；不重试同一断言 |
| V21 | 身份有效，但 claim 不满足（部门/风险分） | 403 `identity_claim_denied`；不转发；审计记录 claim 名 |
| V22 | 身份有效，凭证过期 | 424 `credential_update_required`；审计同时带身份与凭证状态 |
| V23 | 快照 304 命中后身份过期 | 下一次请求仍被拒绝（逐请求检查） |
| V24 | 池化复用给新用户 | 新 identity_generation；旧凭证/连接池/缓存不沿用；Ready 前完成绑定 |
| V25 | 凭证刷新时身份不变 | `on_behalf_of`/generation 不变；刷新结果不覆盖身份 |
| V26 | 身份 subject 变化 | 旧凭证撤销；旧 generation 请求拒绝；新请求用新身份 |
| V27 | 下游 JWT 传播 | `aud`/`sub`/`exp`/`jti` 正确；错误 `aud`/重放被拒 |
| V28 | 传播链超过最大深度或成环 | 拒绝；审计 `identity_propagation_failed` |
| V29 | binding 显式 optional，无身份 | 注入；`identity_state=unmanaged`；审计不省略 `on_behalf_of` |
| V30 | 跨租户身份调用 | 403 `identity_mismatch`；不泄漏另一租户的 claim/凭证 |

---

## 11. 分阶段实施

| 阶段 | 交付 | 退出条件 | 回退 |
|---|---|---|---|
| **P0 审计** | server 接受业务签名身份断言；快照带 identity；审计 `on_behalf_of`/`transaction_context`；指标 | V29；身份字段全链路可见；不改变注入决策 | 关闭 identity 解析，保留旧快照 |
| **P1 硬门** | binding identity requirements；G1/G2/G3 校验；status/错误码；claim 策略 | V18–V25、V30；身份失败 0 转发；策略发布期校验 | `identityPolicy=audit`；按租户回退 |
| **P2 传播** | 网关签发身份 JWT；JWKS/密钥轮换；audience 注册表；`act` 链 | V27–V28；内部服务契约测试；无跨租户 token | 关闭 `propagation`，回到 `none` |
| **P3 工作负载身份** | K8s SA/OIDC/SPIFFE；跨集群信任联邦；身份源高可用 | 工作负载身份替代人工断言；跨集群矩阵通过 | 保留业务令牌作为兜底 |

落点：

| 层 | 改动 |
|---|---|
| `specs/egress-api.yaml` | `IdentityContext`、`IdentityRequirement`、`IdentityState`、`IdentityPropagation`；status 字段；错误码 |
| `components/egress/pkg/credentialvault` | 身份元数据、generation、快照字段、逐请求判定入口 |
| `components/egress/mitmscripts/system.py` | 注入前身份检查；审计字段；JWT 传播；错误脱敏 |
| `server/opensandbox_server` | 断言验签、规范化、账本、G2/G3、事件/等待、JWT 签名密钥 |
| `components/egress`（cache） | 策略/DNS/连接池/token exchange 缓存键加身份 |
| SDKs | `identity` 可选参数、`credentialStatus()` 返回身份状态；不破坏旧客户端 |
| `docs/guides/credential-vault.md` | 身份绑定、错误码、传播配置、审计字段 |
| Helm/Operator | 签名密钥 Secret、JWKS 发布、信任域配置；最小权限 |

---

## 12. 未验证与开放问题

- **类比而非移植**：AWS TIP 绑定 IAM role session、CloudTrail、STS；本仓是 K8s 沙箱共享 egress 网关，字段和边界是类比设计。落地前需按本仓的 subject/snapshot/OSEP-0022/0023 重新核对。
- **身份来源选择**：P0 推荐业务层签名任务令牌；业务层是否已有用户→部门→任务的签名链、令牌寿命、密钥轮换，未核实。K8s SA/OIDC/SPIFFE 的接入顺序需按业务身份成熟度定。
- **claims schema**：部门、风险分、任务类型由谁定义、谁规范化、谁负责策略发布，未定；claim 命名冲突和类型漂移需要治理。
- **下游支持**：内部服务是否愿意校验 JWT、是否已有 JWKS/audience 体系、是否接受 `act` 链，未核实；audience 注册表的维护方未定。
- **性能**：每请求验签、claim 匹配、缓存键扩展的 p99 影响未压测；传播 JWT 的签名 QPS、密钥轮换窗口未评估。
- **跨集群信任**：联邦的信任根、吊销传播、跨租户隔离未设计到可实施粒度。
- **AWS 事实边界**：文章正文完整，但两段 JSON 代码块因 `cleanfetch` 的 `code-toolbar`/readability 问题丢失；本文只引用字段语义。IAM User Guide 的上下文键、传播边界、缓存 KMS 说明未逐页核对；`250+ 服务`、`新 IdP 默认开启` 等事实可能随 AWS 版本变化。
- **未实施/未联调**：本文没有改代码，也没有在 k3s/Fastlet 上跑过身份绑定、传播或撤销。

---

## 13. 参考

### 原文与参考合集

- [限时凭证的网关治理：开源沙箱核心理论、边界守卫与 OpenSandbox 设计](opensandbox-egress-credential-expiry-and-business-update.md)（`dev` @ `53f29b1f2`）
- `C:\Users\sheng1.zhang\Downloads\OpenSandbox-限时凭证网关设计-2026-11-26.md`（导出副本）
- `opensandbox-reference-design-collection-2026-11-26.zip`：
  - `00-主方案/opensandbox-bwrap-egress-credential-next-stage-design.md` §4.4 主体识别、§4.7 审计、§6.2 快照
  - `04-出口与凭证/opensandbox-external-egress-control-plane-and-credentials.md` §4 目标架构、§5 统一凭证
  - `04-出口与凭证/opensandbox-credential-gateway-industry-designs.md` §1.3 身份粒度、§7 P2 token exchange
  - `04-出口与凭证/opensandbox-egress-steering-to-node-proxy.md`（subject 识别）
  - `04-出口与凭证/opensandbox-k8s-networkpolicy-vs-egress-sidecar.md`（传输边界）
  - `01-业务背景/MEMORY.md` D-3/D-7
- 本仓：[外置网络控制面与统一凭证管理](opensandbox-external-egress-control-plane-and-credentials.md)、[产业级凭证网关设计方案汇编](opensandbox-credential-gateway-industry-designs.md)、[沙箱出口流量牵引](opensandbox-egress-steering-to-node-proxy.md)、OSEP-0012/0022/0023、`docs/guides/credential-vault.md`

### AWS TIP

- 文章：<https://aws.amazon.com/cn/blogs/security/know-the-identity-behind-the-role-authorize-and-audit-with-trusted-identity-propagation/>
- TIP 概览：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip.html>
- 上下文键：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_federation_context_keys.html>
- CloudTrail 记录：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_cloudtrail.html>
- 传播边界：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip.html#id_roles_providers_tip_propagation>
- Identity Center 简化体验：<https://docs.aws.amazon.com/singlesignon/latest/userguide/simplified-tip-overview.html>
- Roles Anywhere：<https://docs.aws.amazon.com/rolesanywhere/latest/userguide/trusted-identity-propagation.html>
- Outbound identity federation：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound.html>
- 支持服务：<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_tip_services.html>
- KMS cached data keys：<https://docs.aws.amazon.com/kms/latest/developerguide/conditions-aws.html#conditions-aws-session-data-key-caching>
