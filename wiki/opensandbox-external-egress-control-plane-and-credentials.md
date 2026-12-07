---
name: external-egress-control-plane-and-credentials
description: OpenShell 网络管控与凭证管理实现拆解，以及 OpenSandbox 落地"外置网络控制面 + 统一凭证管理"的目标架构、协议、失效语义与分阶段路线
type: project
---

# 外置网络控制面与统一凭证管理：OpenShell 拆解与 OpenSandbox 参考方案

> 调研日期：2026-11-13
> OpenShell 依据：`D:\pro\openshell`，commit `1358941`（2026-09-28，浅克隆，已用 codegraph 建索引核对符号）
> 本仓库依据：`dev` @ `8aff879f`；`MEMORY.md` D-1~D-10；`oseps/{0012,0023}`；`components/egress/`；`specs/egress-api.yaml`
> 定位：**方案设计（未实施）**。与 [OpenShell 可移植策略设计](opensandbox-openshell-portable-policy-design.md) 互补：那篇做"策略字段筛选"，本篇做"控制面外置 + 统一凭证"的部件、协议与失效语义。
> 本文所有 OpenShell 结论均来自源码/官方文档阅读，**未在本仓库实现，也未做联调实测**。

---

## 0. 结论

OpenShell 真正值得借鉴的是三个不变量，而不是某几个 YAML 字段：

1. **控制面只做授权与分发，数据面逐请求执行**：网关存策略/凭证、做刷新与编译，不做出网判决；判决在沙箱侧的数据面（supervisor），按请求进行。
2. **明文凭证只存在于数据面的"请求重写瞬间"**：沙箱进程只拿占位符（`openshell:resolve:env:<KEY>`），真实值由代理按"目标端点"解析后写入上游请求。
3. **网络授权与凭证授权是两条独立边界**：网络策略放行某个目标，**不等于**允许把凭证发往该目标；放宽网络规则不会顺带放宽凭证。

对 OpenSandbox 的结论：

- 按 D-3/D-7（池化主路径、去 per-sandbox sidecar），**数据面必须外置为每节点/每 namespace 的共享出网网关**，沙箱内只留"占位符 env + 信任锚 + 静态重定向"。
- 可以拿到 OpenShell 约 80% 的语义；**代价是放弃 per-binary 授权**（共享代理看不到进程身份）和"每沙箱独立 CA"。这两点必须写进设计前提，否则会把"沙箱级"说成"进程级"。
- 统一凭证管理的核心不是"多一个保险库"，而是**凭证生命周期上移到控制面**：中心存储、中心刷新、按 subject 版本化下发、代理逐请求解析。现有 Credential Vault 的 API 与语义可以保留为"沙箱本地覆盖层"，避免破坏兼容。

---

## 1. OpenShell 的实现

### 1.1 三段式职责

| 层 | 组件 | 职责 | 关键事实 |
|---|---|---|---|
| 控制面 | gateway（`openshell-server`） | 身份认证（mTLS / edge JWT / OIDC）、沙箱记录、策略存储与合成、provider/凭证存储与刷新、策略分发、advisor/prover | **不做逐包/逐请求判决**；是凭证刷新原料的唯一持有者 |
| 数据面 | 每沙箱一个 supervisor（`openshell-supervisor`） | 内嵌 OPA 评估、DNS 中介、TCP 中介、TLS 终止、L7 解析、凭证注入、审计事件 | 明文凭证只在这里的内存里 |
| 外栅栏 | compute driver | Docker `network_mode=none`、Podman `--network=none`、VM 零网卡、K8s NetworkPolicy | 数据面失效时仍阻断直连出网（`architecture/sandbox.md:120-123`） |

K8s 形态：网关为每个沙箱创建 `Sandbox` 资源 + 独立 supervisor Pod + workload Pod + 一个边界 Service + PVC；NetworkPolicy 只允许 supervisor 访问 workload 的边界端口，并**拒绝 workload 主动发起连接**（`docs/kubernetes/setup.mdx`）。supervisor 主动向网关维持出站会话，workload 的网络请求经该会话回到 supervisor。

### 1.2 五种落地的入口，最终汇到同一套授权

| 入口 | 机制 | 适用 |
|---|---|---|
| seccomp 中介（默认） | 沙箱内装 seccomp user-notification broker，**虚拟化 INET socket**：`connect()` 被阻塞，broker 解析调用进程的二进制身份，把 `PendingTcpOpen` 交给 supervisor；批准后 supervisor 返回 relay 流，字节走内核 socket | Linux 容器 |
| 显式代理 | CONNECT 隧道 + absolute-form forward HTTP；应用需使用 `HTTP(S)_PROXY` | 兼容性路径 |
| 透明 TCP | DNS 返回**合成地址**，连接被捕获后用 `SO_ORIGINAL_DST` 反查映射，只拨号映射里 pin 住的真实地址 | 原生 TCP 端点（`protocol: tcp`） |
| Policy DNS | 沙箱内精确解析器 `127.0.0.53:53`，UDP/TCP DNS 经 supervisor 中介；未授权域名在 DNS 层拒绝 | 全部 |
| `policy.local` | 沙箱内保留地址上的本地 API（当前策略、拒绝摘要、提案提交/等待） | 策略自省与 advisor |

seccomp 中介的关键设计（`architecture/sandbox.md:230-300`，`crates/openshell-isolation-interface/src/contract.rs:1008-1047`）：

- 只有一个 launcher 线程装监听器，所有子进程继承；socket 在进入 agent FD 表**之前**被虚拟化。
- 决策结构 `PendingTcpOpen` 携带：`stream`（已暂态的流）、`binary_identity`（解析失败即拒绝）、`destination`、`socket` 元数据、`policy_generation`、单次完成通道。
- 外部 TCP open 最多等 30s，超时 `ETIMEDOUT` 并释放配额；批准绑定原始 socket 身份，换 fd 不能转移批准。
- 失败一律 fail-closed，外栅栏兜底。
- **不依赖 nftables、不依赖 proxy 环境变量、不需要在 workload netns 里装规则**。

> 注意：`rfc/0005` 的 current-shape 附录仍描述 `openshell-supervisor-process` 负责 nftables bypass 规则，但**当前源码树里没有任何 nft/nftables 依赖或调用**（全仓 grep 仅命中 OCSF 文本与文档）。引用该 RFC 时要按"历史/未来形态"标注，实际实现以 seccomp 中介 + 驱动级无网络为准。

### 1.3 一次出网的完整链路

```
进程 connect("api.github.com",443)
  → seccomp broker 暂态化 socket，解析二进制身份
  → supervisor: OPA 评估 (policy, binary, destination, port) + 端点元数据
  → 目标校验: 私网/loopback/link-local/metadata/控制面端口硬阻断; allowed_ips; DNS pin
  → 选择 relay: L4 原样 / TLS 终止 + HTTP L7 / WebSocket / 原生 TCP 处理器
  → 每个 HTTP 请求再评估一次 REST/GraphQL/JSON-RPC/MCP 规则
  → middleware（可选）→ 凭证解析（仅端点绑定命中）→ 首次上游写前校验 revision
  → 拨号（只拨已校验地址）→ 转发
  → OCSF 事件（allow/deny/audit，绝不带 secret）
```

### 1.4 策略模型与判决语义

- 策略是 YAML（`version: 1`），五段：`filesystem_policy`、`landlock`、`process`、`network_policies`、`network_middlewares`。前两段 + process 在启动期固定，网络段可热加载（`docs/how-it-works/policies/overview.mdx`）。
- 网络规则：`endpoints[]` 声明 `host/port/path/protocol/tls/enforcement/access/rules/deny_rules/allowed_ips/credential_binding`，`binaries[]` 是允许使用该端点的可执行文件白名单。
- 判决顺序（`architecture/security-policy.md:59-73`）：强制走代理 → 识别二进制 → 硬阻断 → 网络规则匹配 → L7 规则 → allow/deny/audit/log。**显式 deny 与加固检查优先于 allow；无匹配即拒绝**。
- `enforcement: audit | enforce`：audit 只记录不阻断；无法安全解析的请求在两种模式下都拒绝。
- 主机通配有严格文法（`*.example.com`、`**.example.com`、首标签内 `*-aiplatform`、中间整标签 `*`），`*`/`*.com` 这类全通配在加载期拒绝。
- 策略**代（generation）**贯穿：一次判决的所有字段必须来自同一代；reload 期间到达的请求得到 stale-policy 拒绝，而不是混合结果。
- 运行时校验失败默认 `fail_closed`：发布隔离代、拒绝新出网、作废在途 relay，旧策略不再生效（可显式配 `retain_last_valid`）。
- SSRF 基线：loopback、link-local、unspecified（含 `169.254.169.254`）**永不授权**；私网需 `allowed_ips` 显式放开；控制面端口（2379/2380/6443/10250/10255）另做阻断。

### 1.5 凭证管理

#### 模型

```
Provider 实例（一套凭证 + 类型）
  └─ 引用 Provider Profile（可审阅 YAML：credentials / endpoints / binaries / refresh / token_grant）
Binding：provider → sandbox 附件 + 端点授权（profile endpoints 或策略里的 credential_binding）
```

- Profile 的 `endpoints` 决定凭证**可以到达哪些 host/port/path**；`binaries` 决定**哪个进程**可以用；`refresh` 声明刷新策略与原料；`material.secret: true` 的原料（SA 私钥、refresh token）**永不进沙箱**。
- 凭证存储是插件化的 `CredentialDriver` gRPC 契约（`proto/credential_driver.proto`），5 个 RPC：能力协商、存、删、批量解析、可选列举。第一方驱动：
  - `kubernetes-secrets`：K8s Secret，确定性对象名 + 属主校验；
  - `vault`：KV v1/v2；
  - `openshell-gateway`（默认，进程内 `db-credstore`）：**AES-256-GCM 双层信封**，每条凭证随机 DEK，DEK 由 KEK 包装，两层 AEAD 都用 AAD 绑定 `{id, provider, key}`，换 id 复用密文会解密失败；KEK 来自受限文件或 base64 env。
- 刷新策略（`crates/openshell-server/src/provider_refresh.rs:652-684`）：`static`、`external`、`oauth2_refresh_token`、`oauth2_client_credentials`、`google_service_account_jwt`、`aws_sts_assume_role`；另有 `token_grant`：用 SPIFFE JWT-SVID 作 client assertion 换 OAuth2 access token（`crates/openshell-supervisor-network/src/token_grant.rs`）。

#### 下发

`GetSandboxProviderEnvironment` 返回（`crates/openshell-server/src/grpc/policy.rs:3357-3505`）：

- `environment`：**值全部替换为占位符**，非密钥显式列入 `non_secret_environment_keys`；
- `provider_env_revision`：环境内容指纹；
- `static_credential_bindings`：env key → 授权端点；
- `readiness_reason`：`CredentialsWithheld` / `CredentialExpired` / `UnsupportedSupervisor` 等；能力不足的 supervisor 拿不到静态凭证，未绑定端点的静态凭证被扣留——**fail-closed**。

#### 沙箱侧与注入

- 子进程环境 `env_clear()` 后只注入 `child_env`（占位符 + 非密配置）；`OPENSHELL_*` 前缀被过滤（`crates/openshell-sandbox/src/boundary_exec.rs`）。
- `ProviderCredentialState` 保留 **最近 8 代 resolver**（`provider_credentials.rs:16`），兼容轮换期间在途的旧占位符；K8s 路径用 `from_child_env_snapshot` 构造**无 resolver** 的状态，进程叶只拿 env、不拿 gateway 侧材料。
- 逐请求注入：`resolver_for_endpoint_with_revision(host,port,path)` 只把**绑定到该端点**的 key 放进作用域 resolver；不匹配返回 `EndpointMismatch`。重写位置：请求行、头、表单/buffered body（需显式开启）、WebSocket 客户端文本帧（需显式开启）。AWS SigV4 由代理代签。
- TOCTOU：`CredentialGenerationGuard` 在**首次上游写之前**校验 revision 未变。
- 防泄漏：`SecretResolver` 手写 `Debug` 只输出数量；日志用 `[CREDENTIAL]` 替换后的 target；不可检视面（如 WebSocket 二进制帧、未开启 body rewrite 的 body）出现保留标记时**直接拒绝**；OCSF 事件只记录目的地址/策略/原因，不记录凭证名、占位符、body。

#### 信任链

`CLI/operator → gateway`（mTLS 或 edge/OIDC token）→ `sandbox → gateway`（per-sandbox bootstrap JWT，Ed25519，`typ` + `aud` 双判别）→ `gateway → credential driver`（PeerMetadata 协商 + 驱动侧身份校验）→ `gateway/supervisor → extension 服务`（短命 `openshell-ext+jwt`，≤1h）→ `sandbox → 上游`（不持明文）。

### 1.6 成本模型（决定 OpenSandbox 不能照抄的部分）

OpenShell 的数据面是**每沙箱常驻 supervisor**：OPA 引擎、TLS 终止、代理、DNS 中介、凭证 resolver 都在里面。换来的能力是 per-binary、per-request、per-sandbox CA。对 OpenSandbox 的池化密度模型（D-3/D-7），这是 20~50MB/沙箱的固定开销，直接冲突。

---

## 2. 机制清单与移植判断

| # | 机制 | 解决什么 | OpenSandbox 落点 | 判断 |
|---|---|---|---|---|
| M1 | 控制面/数据面职责分离 | 状态集中、执行分布；控制面故障不等于放行 | server 新增 egress 控制面模块 | **直接借** |
| M2 | 占位符 + 逐请求端点限定解析 | 明文不进沙箱；网络放行 ≠ 凭证可用 | 共享出网代理 + env 注入 | **直接借** |
| M3 | 内容指纹 revision + 原子安装 | 策略/凭证不同步会产生混合授权 | 快照协议 | **直接借** |
| M4 | 凭证驱动契约 + 信封加密 | 多后端、可轮换 KEK、防对象混淆 | 新 `credential-store` 服务 | **借契约，缩后端** |
| M5 | 刷新策略（OAuth/SA JWT/STS）+ token_grant | 短期凭证、免人工轮换 | 控制面后台 worker | **借策略集，先做 2 种** |
| M6 | SSRF/元数据/控制面端口基线 | 防 SSRF、防云元数据窃取 | 数据面内置基线 | **直接借** |
| M7 | 合成 DNS + 地址 pin | 防 DNS rebinding、绑定"名→址→端口" | 数据面 DNS 中介 | **改造借**（共享代理需按 subject 分区） |
| M8 | 策略代 + stale 拒绝 | 长连接不跨代授权 | 快照 + relay 代检查 | **直接借** |
| M9 | audit/enforce 灰度 | 上线先观察后阻断 | `specs/egress-api.yaml` 加字段 | **借**（已有方案见可移植策略设计 A1） |
| M10 | per-binary 授权（procfs 身份） | 同一沙箱内最小权限 | 共享代理看不到进程 | **不借**（分级处理，见 §5.5） |
| M11 | 每沙箱临时 CA | CA 泄露爆炸半径 = 1 沙箱 | 共享代理只能 per-tenant CA | **改造借** |
| M12 | OPA/Rego 嵌入式 | 策略表达力 | 现有 egress 是 Go 规则引擎 | **不借**（先结构化规则，必要时再上 OPA） |
| M13 | policy advisor + prover | 代理自助申请 + 形式化审查 | 可作为 P3 | **部分借**（只借 advisor 流程） |
| M14 | fail-closed 边界契约 | 未确认即不启动 | 与既有 `fail-open but honest` 冲突 | **不借**（改失效语义，见 §4.6） |

---

## 3. OpenSandbox 现状与差距

### 3.1 已有的东西（不要重造）

| 能力 | 现状 | 位置 |
|---|---|---|
| 沙箱级出网策略 | DNS + nftables，FQDN/IP/CIDR，default-deny，`deny.always` 平台覆盖层 | `components/egress/` |
| 透明 MITM + 凭证注入 | 逐请求 header 注入、绑定匹配、CA 下发、redaction | `components/egress/mitmscripts/` |
| Credential Vault | sidecar 内存态，写接口 + 绑定 + revision + 乐观并发 | `specs/egress-api.yaml`、`docs/guides/credential-vault.md` |
| 共享数据面雏形 | fast-sandbox profile：**一个 egress 进程服务 N 个 subject**，按源 IP 分派，per-subject nft/DNS/凭证 | `components/egress/fastsandbox*.go`、`docs/architecture/fast-sandbox/networking.md` |
| 策略 API 与代理 | `PUT/PATCH/DELETE /sandboxes/{id}/networkpolicy`，fsb 走 CRD actionBindings，sidecar 走 `:18080` 代理 | `server/opensandbox_server/api/network_policy.py` |
| 池化隔离 | Pool 模板预置 egress 或 NetworkPolicy；`networkPolicy` + `poolRef` 互斥 | `wiki/opensandbox-egress-pool-higress-architecture.md` |

### 3.2 差距（外置控制面要补的）

1. **状态在数据面**：策略与凭证都落在 sidecar/fsb 进程里；server 只是转发 API，不持有权威副本，重启即丢（Vault 明确"进程内存、pause/resume 后需重新注入"）。
2. **凭证无中心生命周期**：没有 provider/profile 模型、没有中心刷新与轮换、没有"哪些沙箱用了哪个凭证"的账本；凭证由 SDK 直接写 sidecar。
3. **策略与凭证无统一 revision**：两者可独立变化，缺少"同一快照内原子生效"的约束。
4. **池化模式无法按沙箱注入**：预热 Pod 不能加 sidecar，`networkPolicy` 与 `poolRef` 互斥；只能模板级统一管控。
5. **无进程身份**：共享代理只看源 IP，per-binary 授权不可得（这是外置的结构性代价）。
6. **失败语义未定义**：控制面不可达、快照过期、subject 未注册时，数据面该放行还是拒绝，没有契约。

---

## 4. 目标架构：控制面外置 + 共享数据面

### 4.1 拓扑

```
                      ┌──────────────────────────────────────────────┐
                      │ 业务层（IAM / 配额 / 审批 / 审计）              │
                      └───────────────┬──────────────────────────────┘
                                      │ 部门 API（已有）
┌─────────────────────────────────────▼─────────────────────────────────────┐
│ 控制面：server（每部门一个实例，D-2）                                        │
│  ┌────────────────┐  ┌──────────────────┐  ┌───────────────────────────┐  │
│  │ policy store   │  │ credential store │  │ compiler / revision       │  │
│  │ 沙箱策略意图     │  │ provider/binding │  │ baseline+tenant+provider  │  │
│  │                │  │ 信封加密 + 刷新    │  │ → subject snapshot        │  │
│  └───────┬────────┘  └────────┬─────────┘  └────────────┬──────────────┘  │
│          └────────────┬───────┴─────────────────────────┘                 │
│                       │ mTLS gRPC：WatchSubject(快照流) / Ack             │
└───────────────────────┼───────────────────────────────────────────────────┘
                        │
        ┌───────────────▼────────────────┐        ┌──────────────────────────┐
        │ 数据面：egress gateway（每节点） │        │ 沙箱 Pod（池化/普通）      │
        │  - subject 注册（一次性 token）  │◄───────│  - env 占位符             │
        │  - per-subject 策略/凭证缓存     │  流量   │  - 信任锚（CA）           │
        │  - DNS + nft + MITM + 注入      │        │  - 无 sidecar / 无 NET_ADMIN│
        └───────────────┬────────────────┘        └──────────────────────────┘
                        │ 只拨已校验地址
                        ▼
                  上游（LLM / GitHub / 包源 / 内网服务）
```

三个不变量对应到 OpenSandbox：

- 控制面（server）**不接触包**，只产出 subject 快照；
- 数据面（egress gateway）持有明文凭证，只在请求重写瞬间使用；
- 外栅栏是 NetworkPolicy：沙箱只能到本节点 gateway，其他出网一律拒绝。

### 4.2 控制面数据模型

```text
CredentialProvider
  id, type, display_name, workspace/tenant
  credentials[]        # {key, auth_style, refresh?, token_grant?}
  endpoints[]          # {host, port, path?, protocol, access}
  binaries[]           # 仅 sidecar 分级使用；共享网关忽略
  resource_version

CredentialBinding      # 独立于网络策略的授权边界
  provider_id, sandbox_scope(tenant/user/sandbox), 
  match{scheme, host, port, method?, path?}, auth{bearer|basic|apiKey|customHeaders|passthrough}
  substitutions[]

SubjectSnapshot        # 数据面唯一消费对象
  subject_id (= sandbox_uid), generation, revision(内容哈希)
  policy{defaultAction, rules[], ssrfBaseline, allowedIps[]}
  credentials[{key, placeholder, value?, expires_at}]   # 仅该 subject 绑定到的
  bindings[{key, match[], auth}]
  trust{caBundleRef}
  issued_at, expires_at
```

**API 草案**（全部经业务层鉴权；凭证值 write-only，读接口只返回 key 名）：

```
POST   /credential-providers            创建 provider（inline 值或引用外部 KMS）
PATCH  /credential-providers/{id}       轮换/更新（expected_revision）
POST   /sandbox/{id}/credentials/attach 附件 + 绑定
GET    /sandbox/{id}/credentials        只返回 key 名、绑定、到期时间
POST   /sandbox/{id}/networkpolicy      已有，扩展 enforcement / credential_binding
GET    /internal/egress/subjects/{uid}  数据面拉快照（mTLS + 短命 token）
```

**编译规则**：

```
effective = platform_baseline(deny.always + SSRF + 控制面端口)
          ∩ tenant_policy(部门白名单)
          ∩ provider_derived(profile endpoints ∩ attachment)
          ∩ template_override(Pool 模板级)
revision = sha256(canonical(effective) + credential_key_set)
```

凭证值**不参与** revision 哈希（只参与 `credential_key_set` 与身份指纹），避免轮换导致策略代抖动；轮换走独立的 credential generation。

### 4.3 数据面：给 `components/egress` 增加 gateway profile

现有 fast-sandbox profile 已经具备 80% 的骨架：一个进程、N 个 subject、按源 IP 分派、per-subject nft/DNS/MITM、内存态凭证。缺三块：

1. **subject 注册**：不是 Fastlet 推送，而是沙箱启动时用一次性 token 向网关 `POST /register`，网关按连接源 IP 绑定 subject。好处：不依赖控制器 watch Pod IP，池化/普通模式统一。
2. **快照拉取**：gateway profile 主动向 server `WatchSubject`，而不是被动等 Fastlet 动作。
3. **接入方式**：现有 egress 没有显式 forward proxy 监听（只有透明重定向 + mitmproxy），需要二选一：
   - **A. 显式代理**：新增 `CONNECT`/absolute-form 监听（`HTTP_PROXY=http://<node-ip>:<port>`），网关按源 IP 认 subject；实现量小、无需任何 pod 内权限；缺点是忽略 proxy env 的程序会失败（但 NetworkPolicy 保证失败而非绕过）。
   - **B. 静态重定向**：Pool 模板里的 **init container**（`NET_ADMIN`）在 pod netns 写入"全部 TCP + 53 → 节点网关"的 nft 规则后退出；netns 规则随 Pod 存活，**不需要常驻 sidecar**。透明性最好，代价是每个 Pod 一次特权初始化。
   - **C. CNI 层**：Cilium Egress Gateway / `toFQDNs`、Istio/Higress egress gateway。若集群管理员愿意提供，这是最干净的外置路径；本仓业务侧无集群管理员权限，只能作为可选项。

| 接入方式 | 需要的能力 | 透明性 | 池化可用 | 建议 |
|---|---|---|---|---|
| A 显式代理 | 无 | 中（依赖 proxy env） | ✅ | **P0 先做** |
| B init 静态重定向 | Pod 级 `NET_ADMIN`（仅 init） | 高 | ✅（模板预置） | **P2 升级** |
| C CNI/网关 | 集群管理员 | 高 | ✅ | 视集群能力 |

> 现状修正：`docs/architecture/network/egress.md` 中"每沙箱 sidecar"是默认形态；本文不改默认形态，新增的是**并列的 gateway profile**，三者（sidecar / fast-sandbox / gateway）互斥部署。

### 4.4 沙箱内最小面

- **env**：分配/创建时经 taskTemplate 注入占位符（沿用 D-8 的用户信息注入通道），如 `ANTHROPIC_API_KEY=osb:secret:ANTHROPIC_API_KEY`；非密配置照常明文。
- **信任锚**：MITM 需要客户端信任 CA。两种投放：镜像预置（简单，CA 生命周期长）或 init container 写入系统/NSS/JDK 信任库（轮换友好）。**按租户签 CA**，不要把集群级 CA 私钥放在共享网关镜像里。
- **无 sidecar、无常驻 NET_ADMIN**；`execd` 不承担网络职责。

### 4.5 快照协议与 subject 状态机

```text
unregistered ──register(token)──► syncing ──snapshot(rev)──► ready
      ▲                              │                         │
      │                              │ 校验失败/过期             │ snapshot 变化
      └──────── evict ◄──────────────┴──────── stale ◄──────────┘
```

- 快照带 `generation` 与 `expires_at`；数据面**先装后用**：校验通过才切换，失败保留上一份并置 `stale`。
- 写路径 fencing：`sandbox_uid + generation`，旧代写入丢弃（与 fsb 的 `X-Fast-Sandbox-Generation` 同构）。
- **ack 语义**：数据面只在 nft/内存都切换成功后 ack；控制面据此推进"已生效 revision"，未 ack 不算生效。
- 长连接：策略代变化时关闭上一代 relay（OpenShell 同款），HTTP keep-alive 在下一个请求前检查代。

### 4.6 失效语义（与既有 `fail-open but honest` 的冲突裁决）

既有可移植策略设计主张 `fail-open by default, never fail-open silently`。外置控制面改变了这个前提：数据面是**唯一**出网路径，"fail-open"等于"绕过全部管控"。

本文建议的裁决：

| 情形 | 行为 | 理由 |
|---|---|---|
| 控制面不可达 | 用 **last-known-good** 快照继续，超过 `snapshot_ttl`（建议 10min）后**只保留已缓存 allow 目标**，未知目标拒绝 | 保可用性但不放开新增面 |
| 快照过期且无 LKG | 默认拒绝新连接 | 与 default-deny 基线一致 |
| subject 未注册 | 拒绝（fail-closed） | 未注册就没有策略，放行等于全通 |
| 数据面进程崩溃 | NetworkPolicy 让沙箱出网直接失败 | 外栅栏兜底，故障域=单节点 |
| 凭证解析失败/端点不匹配 | 请求失败（本地 403），不发上游 | 防占位符泄漏 |
| 轮换瞬间 | 在途请求沿用旧代到首次写之前，之后用新代 | 与 OpenShell TOCTOU guard 一致 |

所有分支都必须产生结构化事件：`policy_stale`、`policy_unavailable`、`subject_unregistered`、`credential_endpoint_mismatch`。**"honest" 是硬要求**，否则 fail-open 不可接受。

---

## 5. 统一凭证管理设计

### 5.1 从"沙箱本地保险库"到"中心账本"

保留现有 Credential Vault 的 API 与匹配语义，改变**权威位置**：

| 维度 | 现状 | 目标 |
|---|---|---|
| 权威存储 | sidecar 进程内存 | 控制面加密库（KEK 来自 KMS/Secret） |
| 生命周期 | SDK 写入，重启即丢 | 中心创建/轮换/删除，subject 重启自动恢复 |
| 可见性 | 只有调用方知道写了什么 | 账本：谁、哪个沙箱、哪个 provider、何时用过 |
| 下发 | SDK → sidecar | 控制面 → 数据面快照（按 subject 过滤） |
| 兼容 | `POST/PATCH /credential-vault` | 保留为"沙箱本地覆盖层"，优先于中心快照 |

凭证值的读取接口**永不存在**：只有"写入"和"解析给上游"两条路径。列表/详情只返回 key 名、绑定、到期时间、revision。

### 5.2 占位符与注入

- 语法：`osb:secret:<KEY>`（与现有 `openshell:resolve:env:` 同构，避免与业务字符串冲突；保留 `%s` 式 body 替换留给 passthrough）。
- 作用域：**逐请求**按 `binding.match{scheme,host,port,method,path}` 计算；不匹配 → `EndpointMismatch`，请求失败。
- 注入点：请求行/query、头、可选 body（需显式开启）、可选 WebSocket 文本帧（需显式开启）。注入时机必须在 middleware（若有）之后、**首次上游写之前**。
- 不可检视面：二进制 WS 帧、未开启 rewrite 的 body 出现保留标记 → 拒绝，不放行。
- 响应：不把解析后的值回显；日志与审计统一用 `[CREDENTIAL]`。

### 5.3 轮换与刷新

控制面后台 worker 负责，数据面只认"当前值 + 到期时间 + generation"：

| 策略 | 原料 | 产出 | 优先级 |
|---|---|---|---|
| `static` | 用户写入 | 原值 | P0 |
| `oauth2_client_credentials` | client_id/secret | access token | P1 |
| `oauth2_refresh_token` | refresh token | access token | P1 |
| `google_service_account_jwt` | SA 私钥（永不进沙箱） | 短期 token | P2（按需） |
| `aws_sts_assume_role` | AK/SK 或角色 | 临时凭证（代理代签 SigV4） | P2（按需） |
| `token_grant` | 工作负载身份（K8s SA projected token → OIDC） | 目标系统 access token | P3 |

对 OpenShell 的 SPIFFE 依赖做本地化：内部集群没有 SPIRE 时，用 **K8s ServiceAccount projected token + OIDC 交换**替代 JWT-SVID；控制面保存 subject token 的引用，不保存对方的 refresh token。

刷新语义：提前刷新（建议剩余寿命 20%）、最短重试 1s、失败保留旧值直到过期、过期后 `readiness_reason=CredentialExpired` 并在数据面拒绝该凭证的注入（而不是发空值）。

### 5.4 明文暴露面收敛

| 层 | 措施 |
|---|---|
| 控制面 | 信封加密；KEK 与密文分离；解密只发生在下发前的一刻 |
| 传输 | mTLS + 短命 token；快照按 subject 过滤，数据面拿不到别人的凭证 |
| 数据面 | 内存态、不落盘、不写日志；`Debug` 脱敏；崩溃 core dump 需禁用或加密 |
| 注入 | 端点限定 + 代检查 + 不可检视面拒绝 |
| 审计 | 只记录 provider/key 名、目标 host、决策、revision；不记录值、占位符、body |

### 5.5 身份粒度：必须承认的降级

共享网关只能看到 **源 IP / pod**，看不到进程与二进制。因此：

- **普通池（大多数任务）**：sandbox-coarse 授权——"这个沙箱可以用这个凭证访问这些端点"。风险是同一沙箱内任意进程可用；对策是沙箱本身短命、镜像受控、任务单一。
- **敏感池**：保留 per-sandbox sidecar（或 fast-sandbox per-subject），继续用 `binaries` 白名单；此时控制面仍统一管凭证，只是下发到沙箱本地而非共享网关。
- **可选增强**：`execd` 是命令的启动者，天然知道 session/进程组；可由 execd 在启动命令时向数据面注册"本会话允许的凭证子集"，把粒度从 sandbox 提升到 session。这比移植 procfs 归因便宜，且与现有 `/command` 路径一致（这是对 OpenShell per-binary 的可落地替代）。

### 5.6 与现有 Credential Vault 的迁移

1. 保留 `POST/PATCH /credential-vault` 与 `credentialProxy.enabled`；语义变为"沙箱本地覆盖层"。
2. 新增 `credentialProviderRefs`（创建沙箱时）：控制面据此生成占位符 env 与 subject 快照。
3. 两者同时存在时：本地覆盖层优先，冲突产生 `credential_shadowed` 事件，便于迁移期对账。
4. 迁移完成后，新沙箱默认走中心凭证；旧 SDK 调用仍可用。

---

## 6. 与 OpenShell 的差异与不可照搬项

| 项 | OpenShell | 本方案 | 影响 |
|---|---|---|---|
| 数据面位置 | 每沙箱 supervisor | 每节点共享网关 | 省内存；共享故障域、共享 CA |
| 身份粒度 | 进程/二进制（procfs + hash） | sandbox（可选 session） | 最小权限弱一档，靠分级补偿 |
| CA | 每沙箱临时 CA | 每租户 CA | 爆炸半径从 1 沙箱变为 1 租户 |
| 策略引擎 | 嵌入式 OPA/Rego | 结构化规则（Go） | 表达力弱；L7 复杂策略交 Higress |
| 网络捕获 | seccomp 中介（无 nft） | 显式代理 / init 重定向 | 透明性略低；无内核依赖 |
| 失效 | fail-closed 边界契约 | LKG + TTL + 外栅栏 | 可用性优先，但"未知即拒绝" |
| 策略来源 | global 替换 sandbox | 平台基线**叠加**租户策略 | 与 D-1/D-2 责任分层一致 |
| Prover | 形式化 containment | 不做（或 CI diff 报告） | 靠评审 + audit 灰度 |

**明确不抄**：per-binary 强制、每沙箱 CA、`global policy` 替换语义、形式化 prover、fail-closed 启动契约。

---

## 7. 落地路线

### P0（先打通一条真链路，2~3 周）

- 控制面：凭证库（信封加密）+ provider/attach API + 占位符 env 生成。
- 数据面：单节点 egress gateway（显式 CONNECT + MITM + header 注入 + 端点绑定 + redaction）。
- 沙箱：NetworkPolicy 只允许到网关；env 注入占位符；镜像预置 CA。
- 验收：把 token 发往未绑定 host → 上游收不到占位符、请求被本地拒绝、产生 `credential_endpoint_mismatch`；绑定 host 请求成功且日志无明文。

### P1（策略统一与可观测）

- 策略编译（基线 + 租户 + provider 端点）+ revision + 快照下发 + ack。
- `enforcement: audit|enforce`；结构化事件（allow/deny/audit/stale/mismatch）。
- 池化模板接入（init 容器或 NetworkPolicy 收口）。
- 验收：改一条规则 → 数据面在 N 秒内 ack；audit 下请求放行且有事件；切 enforce 后同请求被拦；控制面断开 → LKG 生效、过期后未知目标拒绝、有 `policy_stale` 事件。

### P2（透明化与基线）

- init container 静态重定向 + DNS 中介（合成地址 + pin），去掉对 proxy env 的依赖。
- SSRF/元数据/控制面端口基线；`allowed_ips`。
- 多节点 gateway、PDB、就绪门禁、容量与 fd 上限。
- 验收：忽略 proxy env 的客户端仍受控；连 `169.254.169.254`、Pod/Service CIDR、6443 均失败；单节点网关重启不影响其他节点。

### P3（轮换与自助）

- OAuth client_credentials / refresh_token 刷新；K8s SA → OIDC token_grant。
- 策略 advisor（拒绝 → 建议规则 → 人工审批），复用 `policy.local` 思路。
- 敏感池分级（sidecar / fsb 保留 per-binary）。
- 验收：凭证轮换对在途请求无 5xx；advisor 提案不会自动放行凭证可达面（prover-lite 规则至少覆盖 `credential_reach_expansion`）。

---

## 8. 源码索引

**OpenShell（`D:\pro\openshell` @ `1358941`）**

| 主题 | 路径 |
|---|---|
| 架构与外栅栏 | `architecture/sandbox.md:120-300`、`architecture/security-policy.md` |
| 网络中介契约 | `crates/openshell-isolation-interface/src/contract.rs:949-1047` |
| 沙箱内 broker | `crates/openshell-sandbox/src/network_broker.rs` |
| 策略 DNS / 合成地址 | `crates/openshell-supervisor-network/src/policy_dns/{runtime,store,resolver}.rs` |
| 透明 TCP / CONNECT / relay | `crates/openshell-supervisor-network/src/proxy.rs`、`src/l7/*` |
| 策略引擎 | `crates/openshell-supervisor-network/src/opa.rs`、`data/sandbox-policy.rego` |
| 凭证快照与端点限定 | `crates/openshell-core/src/{secrets.rs,provider_credentials.rs}` |
| 凭证下发 | `crates/openshell-server/src/grpc/policy.rs:3357-3505` |
| 刷新策略 | `crates/openshell-server/src/provider_refresh.rs:652-684` |
| 驱动契约 | `proto/credential_driver.proto` |
| 信封加密 | `crates/openshell-driver-db-credstore/src/lib.rs` |
| token grant | `crates/openshell-supervisor-network/src/token_grant.rs`、`src/spiffe_endpoint.rs` |
| K8s 部署 | `docs/kubernetes/setup.mdx`、`deploy/helm/openshell` |
| egress 适配器 RFC | `rfc/0005-sandbox-proxy-egress-adapter/` |

**OpenSandbox（本仓）**

| 主题 | 路径 |
|---|---|
| 策略 API | `specs/egress-api.yaml`、`server/opensandbox_server/api/network_policy.py` |
| fsb 策略路由 | `server/opensandbox_server/services/fast_sandbox/network_policy.py` |
| egress 数据面 | `components/egress/`（`fastsandbox*.go`、`pkg/nftables/`、`pkg/dnsproxy/`、`mitmscripts/credential_bound.py`） |
| Credential Vault | `docs/guides/credential-vault.md`、`oseps/0012-credential-vault.md` |
| 绑 HTTPS 拦截 | `oseps/0023-credential-bound-tls-interception.md` |
| 池化出网现状 | `wiki/opensandbox-egress-pool-higress-architecture.md`、`wiki/opensandbox-egress-netpol-vault-verification.md` |
| 共享数据面形态 | `docs/architecture/fast-sandbox/networking.md` |
| 既有可移植项判断 | `wiki/opensandbox-openshell-portable-policy-design.md` |

---

## 9. 未验证与边界

- 所有 OpenShell 行为来自源码/文档阅读；**未在本仓库实现任何一行**，也未做跨集群联调。
- `rfc/0005` 所述 nftables 旁路检测在当前树中未找到实现（无 nft 依赖）；本文按 seccomp 中介 + 驱动外栅栏描述，引用 RFC 时需标注。
- 共享网关的吞吐/内存/并发上限、单节点可承载的 subject 数、MITM 的 fd 与 CPU 成本，**均未实测**；P2 需要压测数据才能定 `requests/limits` 与每节点网关数。
- "init container 写 nft 规则后退出、规则随 netns 存活"是 Linux 网络命名空间的常规行为，但**未在本仓 Pool 模板上验证**；需确认 Pool 是否允许 init 容器、以及 `NET_ADMIN` 的 PodSecurity 准入。
- 每租户 CA 的签发与轮换、客户端信任库（NSS/JDK）注入，依赖镜像与 init 方案，未做 PoC。
- 显式代理路径对忽略 `HTTP(S)_PROXY` 的客户端不友好，属已知边界；是否可接受取决于业务工具链盘点。
