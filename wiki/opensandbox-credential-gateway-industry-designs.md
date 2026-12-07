---
name: credential-gateway-industry-designs
description: 产业级凭证注入网关/凭证代理的公开设计方案汇编（E2B、OpenKruise Agents、agentgateway、Agent Router、Secretless Broker、Nango），含评估坐标系、横向对照与 OpenSandbox 吸收项
type: project
---

# 产业级凭证网关设计方案汇编

> 调研日期：2026-11-19
> 目的：为 OpenSandbox egress 凭证通道（OSEP-0012 / OSEP-0022 / OSEP-0023 方向）提供横向参考，说明社区在「凭证替换」这件事上的设计分歧与收敛点。
> 范围限制：**全部结论来自公开文档、README 与仓库元数据，未做任何部署验证，也未做源码级核对。** 文末列出明确未核实的条目。

---

## 0. 结论

1. **头部替换是行业默认，因为它是成本最低的形态，不是能力最强的形态。** 沙箱类网关（E2B、OpenKruise）公开文档只描述 header 注入；一个能承载企业内网多协议出口的网关需要把注入面作为契约字段显式声明（header / query / path / body）。
2. **凭证来源正在从「静态 secret」向「运行时交换」分叉。** agentgateway 用 RFC 8693 / 7523 把入站身份换成上游 token，缓存键是 `(主体, 资源)`；这类实现和静态替换是两套机制，不能互相简化。
3. **策略决策点与凭证交付点分离**已被 IETF 草案（CB4A，2026-03）写成建议，并要求基于 SPIFFE 之类的工作负载身份。附带证据非常具体：草案把 2026-03 LiteLLM 供应链事件列为动机——凭证集中在一个进程即意味着该进程被攻破等于凭据全失。
4. **沙箱场景可对照的开源实现只有两家半**：E2B（托管为主）、OpenKruise Agents（Apache-2.0，CRD 化），外加 agentgateway 的交换模型可借。Secretless Broker、Nango 这类是「让应用不持有密码」，语义不同，不能直接套用。
5. **你们的注入面比这些沙箱类网关都宽。** `components/egress/mitmscripts/system.py` 已把 `path` / `query` / `header` / `body` 做成一等字段，并按 content-type 做编码感知替换，同时要求 value 的所有表示形式进入 redaction 集合。差距在契约表达（对外没写清）、身份粒度（依赖源 IP）与签名类上游（不支持）。

---

## 1. 评估坐标系：四个正交维度

讨论「哪个网关好」之前先定位，否则会把不同层次的东西放在一起比。

### 1.1 中介模型：凭证最终存在谁手里

| 模型 | 机制 | agent 侧暴露 | 代表 |
|---|---|---|---|
| A. 代理注入 | agent 完全不持凭证，网关在出口处附上 | 无 | E2B Secrets、OpenKruise `tokenTransformation`、agentgateway、Secretless、OpenSandbox Credential Vault |
| B. 短期窄域令牌 | 网关签发短期 token 给 agent | 短时可用、可被窃取 | CB4A 推荐的 Model B；SPIFFE + DPoP 类实现 |
| C. 先发后撤销 | 给真凭证，事后排期撤销 | 全套暴露 | CB4A 明确不推荐 |

agentgateway 的公开立场是把 A 当作主路径，理由是 Model B 要两端配合：授权服务器签发绑定密钥的 token，资源服务器逐请求校验 proof；GitHub PAT、绝大多数 SaaS token 都不校验，缺任一端就退回 bearer。这个判断对沙箱场景同样成立——沙箱要打的是任意第三方 API，不能假设对方支持短令牌。

### 1.2 注入面：改请求的哪一部分

| 注入面 | 代表 | 实现难点 |
|---|---|---|
| 请求头 | E2B `transform.headers`、OpenKruise `apiKey.targetHeaders`、agentgateway、Agent Router `APIKey` | 几乎没有 |
| 查询参数 / 路径 | 通用网关插件（APISIX/Higress/Kong 类） | percent-encoding；值会进上游访问日志 |
| 请求体 | mitmproxy 派生实现（含本项目 `system.py`） | 需解析 + 按 content-type 重编码 |
| 协议签名 | Envoy `AWSCredentials`（SigV4）、DPoP | 签名覆盖 canonical request（含 body hash），改任何 header 都要重签 |

签名类要单独走「重签」路径，不能复用替换逻辑，这是最容易漏的一类。

### 1.3 身份粒度：怎么认定请求属于谁

| 实现 | 依据 | 强度 |
|---|---|---|
| OpenKruise Agents | Pod 标签选择 + Pod UID 与派生身份比对，不一致或陈旧即 fail closed | 强 |
| agentgateway | 入站 JWT 的 `sub`，凭证按 `(sub, resource)` 存储 | 强（用户级） |
| E2B | 沙箱所属 project/connection | 中 |
| OpenSandbox（当前） | 源 IP → subject（fastlet netns 内 per-subject DNAT） | 中（依赖 IPAM，沙箱无 NET_ADMIN/NET_RAW） |
| Secretless Broker | 无客户端认证，能连到监听端口即获得后端会话 | 弱，硬依赖 NetworkPolicy + loopback |

### 1.4 替换 vs 交换（与注入面正交）

- **静态替换**：库里存长期 secret，匹配到目标后写入请求。轮换即生效，实现简单。
- **运行时交换**：用入站身份断言换上游凭证（RFC 8693 token exchange、RFC 7523 JWT bearer assertion、Entra OBO），每次现取。缓存键、失效语义、审计记录都不同。

---

## 2. 沙箱类：直接同构的实现

### 2.1 E2B Secrets

公开形态（2026 年 GA）：沙箱创建时在 `network.rules` 里按目标 host 声明 header 变换，值用 `Secret.fill('name')` 引用；真实值在沙箱外由 egress proxy 注入。

```js
const sandbox = await Sandbox.create({
  network: {
    allowOut: ({ rules }) => [...rules.keys()],
    denyOut:  ({ allTraffic }) => [allTraffic],
    rules: {
      'api.anthropic.com': [{
        transform: { headers: { 'x-api-key': Secret.fill('anthropic-api-key') } },
      }],
    },
  },
})
```

设计要点：

| 维度 | 做法 |
|---|---|
| 注入面 | header，按 host 键控 |
| 凭证存储 | 加密落盘；管理 API 对值只写不读（create/update 可，read/list 只返回元数据） |
| TLS | 对配置了 transform 的 host，egress proxy 用自有 CA 签发证书，客户端必须信任该 CA |
| 轮换 | 更新一次即对后续匹配请求生效；无需重启或改网络规则；暂停中的沙箱恢复后取当前值 |
| 边界 | 已经解析出旧值的请求可以用旧值跑完（非原子切换） |

值得借鉴的是 API 形状：**沙箱配置里只出现密钥名字，值永远不进沙箱配置对象**。

### 2.2 OpenKruise Agents

公开形态：`Sandbox` 声明 `traffic-proxy` runtime 后注入 TrafficProxy 边车，流量路径为「边车捕获 → egress gateway → Envoy ext_proc → Egress Policy Enforcer 判决 → 放行或阻断」。两层职责分离：`TrafficPolicy` 管 L3/L4 可达性，`SecurityProfile` 管 L7 请求检查。

```yaml
apiVersion: agents.kruise.io/v1alpha1
kind: SecurityProfile
spec:
  selector:
    matchLabels: { app: agent }
  rules:
    - name: inject-example-api-key
      match:
        - domains: [api.example.com]
          schemes: [https]
          paths: [{ type: Prefix, value: /v1/ }]
      actions:
        tokenTransformation:
          type: ApiKey
          failStrategy: Block
          credentialRef:
            secret: { name: example-api-credentials }
          apiKey:
            targetHeaders:
              names: [authorization]
            value:
              template: "Bearer {{ .Token }}"
```

设计要点：

| 维度 | 做法 |
|---|---|
| 匹配字段 | `domains`（必填，支持单个前导通配符）、`paths`（Prefix/Exact/RE2）、`methods`、`schemes`、`ports`、`headers`、`queryParams`；clause 内字段 AND、clause 间 OR；`priority` 默认 1000，低值先合并 |
| 模板上下文 | `{{ .Token }}` 之外可读 `.Header`、`.Request`、`.Pod`、`.Profile`、`.Rule`、`.Inputs`；header 名可用 CEL 动态选择 |
| 失败语义 | `failStrategy` 默认 `Block`：Secret 解析失败则拒绝请求，绝不无凭证转发 |
| 动作分级 | `block` / `bypass` 是终止性动作；`headerManipulation` 只能写明文 header（文档明确「不要用于凭证」）；`tokenTransformation` 才是凭证路径 |
| 生命周期 | 每请求解析 Secret，不落 Pod spec / env / metadata；轮换 Secret 无需重启 |
| 池化限制 | `traffic-proxy` 必须声明在 Pool/SandboxTemplate 上，从池领取时无法再注入边车 |

**动作分级这个设计值得直接抄**：把「改普通 header」与「注入凭证」拆成两个 action，就从 API 层杜绝了把 secret 写进明文 header 字段的路径。

---

## 3. Agent 网关类

### 3.1 agentgateway

Apache-2.0，约 6.3k★（2026-11 仍活跃）。数据面 Rust + 控制面 Go，定位 MCP / A2A 的 AI 原生代理。

| 能力 | 事实 |
|---|---|
| 令牌交换 | `backendAuth.oauthTokenExchange`：RFC 8693 令牌交换、RFC 7523 JWT bearer assertion、Entra on-behalf-of，全部是网关侧配置 |
| 跨身份域 | 两跳模型：Leg 1 在连接建立时用 IdP 登录确立用户身份（eager auth）；Leg 2 首次调用缺凭证的上游时返回授权 URL，用户在浏览器完成 OAuth 同意后，网关捕获 access/refresh token |
| 凭证存储 | STS 按 `(用户 sub, 资源)` 存储；此后每次调用注入 `Authorization`，agent 与 MCP server 都看不到 |
| 对 ID-JAG 的立场 | ID-JAG 只改变 token 的授权来源，不消除 token store；「同意屏消失，保险库保留」 |

它的价值不在于「更好的 header 替换」，而在于给出了**身份来源与凭证归属分离**的完整流程：入站身份决定策略，出站凭证按资源查找，两者不在同一处解析。

### 3.2 Agent Router（原 Envoy AI Gateway）

Apache-2.0，约 2.4k★。2026-11 更名为 Agent Router（Agentic AI Foundation 项目），仓库迁到 `theagentrouter/agent-router`；官方声明 CRD、API 组 `aigateway.envoyproxy.io`、CLI `aigw`、镜像与 Go module 路径均不变。

| 资源 | 作用 |
|---|---|
| `AIGatewayRoute` | 统一入站 schema（当前仅 OpenAI）与按模型路由 |
| `AIServiceBackend` | 上游后端定义，挂 `BackendSecurityPolicy` |
| `BackendSecurityPolicy` | 上游鉴权：`APIKey`（注入 Authorization）或 `AWSCredentials`（凭据文件 / OIDC 换临时凭证） |

它的 `AWSCredentials` 说明签名类鉴权必须在网关侧完成签名，而不是改 header；`LLMRequestCosts` + 令牌数限流说明凭证网关与用量治理可以共用同一数据面。

### 3.3 LLM 专用一排（语义不同，供排除）

| 项目 | 许可证 / 规模 | 定位 |
|---|---|---|
| LiteLLM | 约 63.5k★，许可证未核实 | 虚拟 key → provider key，多上游路由与配额 |
| Portkey Gateway | MIT，13.4k★ | 同上，偏可观测与护栏 |
| Bifrost | Apache-2.0，9.7k★ | 同上，Go 实现 |
| Higress / APISIX `ai-proxy` | Apache-2.0，9.8k★ / — | 网关插件形态接入 LLM provider |

共同点：按 **provider 维度**而非目标 host 维度做凭证隔离，只覆盖 LLM/嵌入类上游。虚拟 key 的签发与吊销模型可以借鉴到「沙箱 → 平台」这一跳，但不构成沙箱出口的注入层。

---

## 4. 连接代理与集成平台（语义不匹配）

### 4.1 CyberArk Secretless Broker

Apache-2.0，399★，v2.0.0（2026-09）。按协议实现连接器（PostgreSQL、MySQL、SSH、HTTP Basic），在建连握手阶段替换认证。

关键事实：

- HTTP 支持仅 Basic auth，且标为 Beta——**无法按域名/路径做 L7 匹配**。
- 明确「不做客户端认证」，任何能连到监听端口的进程即获得已认证会话；README 因此把 NetworkPolicy 与 loopback/Unix socket 监列为**硬要求**。
- README 自述 PostgreSQL 吞吐约降 25%（每连接两个 goroutine 双向拷贝）。

结论：它解决的是「应用不持有数据库密码」，与「让不可信代码不持有任意 API key」不同层，引入只会给 fail-closed 语义增加一个不一致的层面。

### 4.2 Nango / Infisical Agent Vault

- **Nango**：Elastic License 2.0，约 13.2k★。`proxy` 按 `providerConfigKey` + `connectionId` 解析连接、注入凭证、处理重试与限流；强项是 1300+ API 的 OAuth 应用与刷新。
- **Infisical Agent Vault**：以代理形式为 agent 附加凭证，支持 E2B 的 BYO-proxy 模式。**具体实现未核实**（官方文档需 JS 渲染，抓取为空）。

两者都以「连接/SDK」为单位而非以「沙箱」为单位，适合业务应用长期持有用户授权，不适合作为不可信代码的出口边界。

---

## 5. 横向对照

| 项目 | 层次 | 注入面 | 身份依据 | 失败语义 | 许可证 / 活跃度 |
|---|---|---|---|---|---|
| E2B Secrets | 沙箱 egress | header（按 host） | 沙箱/连接 | 未匹配不注入 | 托管为主，infra 仓开源范围未核实 |
| OpenKruise Agents | 沙箱 egress | header（+ 模板渲染） | 标签 + Pod UID 校验 | `failStrategy: Block` | Apache-2.0，v0.6.0（2026-10） |
| agentgateway | Agent 网关 | header | 入站 JWT `sub` | 未授权即拒绝 | Apache-2.0，6.3k★ |
| Agent Router | AI 网关 | header / 签名 | 路由 + 后端策略 | 未配置即不注入 | Apache-2.0，2.4k★ |
| Secretless Broker | 连接代理 | 协议握手 | **无** | 不适用 | Apache-2.0，v2.0.0 |
| Nango | 集成平台 | proxy header | connection | 无连接即失败 | Elastic-2.0，13.2k★ |
| **OpenSandbox egress** | 沙箱 egress | **header / query / path / body** | 源 IP → subject | fail-closed + 粘性恢复 | Apache-2.0（本仓） |

---

## 6. 共性不变量

各家在实现上分歧明显，但这四条反复出现，可以当作评审清单：

1. **凭证值不进入工作负载可见面**：不落 Pod spec、env、metadata、文件系统。E2B 与 OpenKruise 都把这条写成对外的明确承诺，并保证轮换即时生效。
2. **决策点与交付点分离**：做「是否允许」判断的组件不接触凭证，接触凭证的组件不单独做授权判断（CB4A 的核心建议）。
3. **失败即拒绝**：Secret 解析失败、绑定陈旧、匹配歧义，一律拒绝；没有「降级为无凭证转发」这条路径。
4. **明文只存在于重写瞬间**：凭证在代理进程内存中停留于单次请求改写窗口，不常驻、不缓存明文。

---

## 7. 对 OpenSandbox 的吸收项

### P0：契约与表达（改动小、收益直接）

1. **把注入面写进对外契约**。当前四类注入面只在 `system.py` 内部隐式存在；文档应显式声明支持 `header` / `query` / `path` / `body`，并注明签名类鉴权（SigV4、DPoP）不在替换语义内，需要独立的「重签」路径。
2. **拆分「改头」与「注入凭证」两种动作语义**。参考 OpenKruise 的 `headerManipulation` 与 `tokenTransformation` 分级，从类型上避免把 secret 写进明文 header 字段。
3. **匹配字段补齐**。现有多为 host/path/header 三件套；OpenKruise 的 `schemes` / `ports` / `queryParams` / `priority` 是现成的、已被产品验证的表达，可按需取用。

### P1：实现强化

4. **主体标识加交叉校验**。当前 subject 由源 IP 决定；可参考 OpenKruise 的做法——数据面回报的 Pod UID 与从 Sandbox 派生的身份不一致时拒绝绑定。这能在 IPAM 之外多一道防线。
5. **凭证表示形式闭环校验**。E2B 的 `Secret.fill` 与我们的 redaction 集合是同一思路的两端；建议把「每种编码形式都必须登记 redaction」提升为加载期校验，并覆盖全部注入面。

### P2：能力扩展（按需）

6. **签名类上游**：若出现 S3/Bedrock 类出口需求，需要独立的重签步骤，不能复用 header 替换。
7. **令牌交换**：仅在出现「沙箱以最终用户身份调用第三方 API」需求时引入；否则 `(主体, 资源)` 缓存与刷新是纯增量复杂度。

### 不吸收

- **Secretless Broker 的模型**：无客户端认证 + 硬依赖网络隔离，与本仓 fail-closed 前提冲突。
- **Nango / Infisical 的 SDK 形态**：以连接为单位而非以沙箱为单位，且平台侧需长期持有大量三方 OAuth token，放大集中风险。
- **CB4A 的 Model B 作为主路径**：要求目标 API 支持短令牌与发送方约束，第三方 SaaS 普遍不支持（同 agentgateway 的论证）。

---

## 8. 未核实项

| 项 | 说明 |
|---|---|
| `e2b-dev/infra` 开源范围 | GitHub API 查询触发限流，未能确认自托管可用性 |
| Infisical Agent Vault 实现细节 | 官方文档需 JS 渲染，抓取为空 |
| LiteLLM 当前许可证条款 | GitHub 返回 `NOASSERTION`，商用前需单独确认 |
| Agent Router 更名后的路线图 | 更名声明称 CRD/镜像/module 路径不变，未核实是否将引入凭证相关新资源 |
| OpenKruise Agents per-request 判决性能 | 文档描述 ext_proc 链路，未见公开吞吐数据 |
| 星标数与最近提交时间 | 取自 2026-11-19 的 GitHub API 快照，会持续变化，仅供量级参考 |

---

## 9. 参考

- IETF `draft-hartman-credential-broker-4-agents-00`（2026-03）
- agentgateway 博客：Credential Injection Patterns for AI Agents（Part 1 / Part 2）
- E2B：Introducing E2B Secrets；`docs.e2b.dev/secrets`
- OpenKruise Agents：Credential Injection、Traffic Access Control 用户手册
- Agent Router（原 Envoy AI Gateway）：`docs/proposals/001-ai-gateway-proposal`
- CyberArk Secretless Broker README（含 Security hardening、Performance）
- Nango README（Auth / Proxy / 许可证）
- 本仓：`components/egress/mitmscripts/system.py`、`components/egress/pkg/credentialvault/`、`components/egress/docs/policy-traffic-vault-flow.md`、`oseps/{0012,0022,0023}`
