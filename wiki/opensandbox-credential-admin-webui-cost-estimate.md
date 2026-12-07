---
name: credential-admin-webui-cost-estimate
description: 凭证管理控制台 WebUI 的范围拆分与人日/成本估算
type: project
---

# 凭证管理控制台：WebUI 范围与成本估算

> 日期：2026-11-19
> 定位：凭证网关控制面的管理界面（注册、轮换、撤销、审计、到期看板）
> 关联：[产业级凭证网关设计方案汇编](opensandbox-credential-gateway-industry-designs.md)、[外置网络控制面与统一凭证管理](opensandbox-external-egress-control-plane-and-credentials.md)
> 估算性质：按页面清单与模块拆分的人日估算，未做原型验证；金额按内部全成本折算

---

## 1. 结论

- **MVP（可上线）36–46 人日**：单人串行 7–9 周；前后端两人并行约 4 周。
- **完整版 55–70 人日**：增加审批流、host/path 白名单、批量导入、设计打磨与安全加固。
- **三条降本路径**：Vault 存凭证 + 薄绑定层（12–18 人日）、只读 Grafana/Metabase 看板（2–3 人日）、CLI 先行（10–14 人日）。
- **前置条件**：凭证服务的查询与注册 API 已定型。UI 只消费既有 API，不引入新的凭证语义。

## 2. 与 agentgateway 内置 UI 的边界

agentgateway 自带 UI，但定位是网关配置与调试，不是凭证管理台。

| 维度 | agentgateway UI | 本方案 |
|---|---|---|
| 定位 | 查看/编辑 Gateway、Route、Policy、LLM、MCP 资源 | 凭证生命周期管理 |
| 数据源 | xDS 下发的配置（K8s）或本地配置文件（standalone） | PG 真相源 + Redis 热路径 |
| K8s 模式 | **只读**，`kubectl port-forward` 到 `agentgateway-proxy:15000`，不暴露 Service | 独立 Deployment，经 Ingress + SSO 访问 |
| 多租户 / RBAC | 无 | 4 角色，按部门与 subject 隔离 |
| 审计 | 无 | 写操作全量 + 解密采样 |
| 密文 | 不涉及 | 只写不回显 |
| 可编辑范围 | standalone 可改路由、模型、MCP server、虚拟 API key | 凭证记录与绑定关系 |

内置 UI 里的「虚拟 API key」是发给 LLM 客户端调网关用的凭据，与「按 host + path 向上游注入凭证」是两套对象。用 standalone UI 兼任凭证管理台会缺少加密存储、RBAC、审计和多租户隔离，不建议。

内置 UI 的合理用途：验证监听器/路由/策略是否被代理接收、CEL 表达式调试（CEL Playground）、确认 ExtProc/extAuthz 策略挂载点。

## 3. 需求范围

### 3.1 角色

| 角色 | 权限 |
|---|---|
| 平台管理员 | 全部租户的凭证 CRUD、轮换、撤销、全局设置 |
| 部门管理员 | 本部门 subject 的凭证 CRUD 与审批 |
| 业务开发者 | 本团队凭证的注册、轮换申请与只读查看 |
| 审计员 | 全量只读 + 审计日志导出，无写权限 |

### 3.2 实体与状态机

```
注册 ──> active ──(剩余 TTL < 告警阈值)──> expiring ──(到点)──> expired
           │
           ├──(轮换)──> active(rev+1) + retiring(重叠窗口) ──> retired
           └──(撤销)──> revoked
```

```sql
credential_binding(
  id            uuid primary key,
  subject_type  text,          -- user / team / sandbox
  subject_id    text,
  host          text,          -- 精确匹配，大小写归一
  path_prefix   text,          -- 最长前缀匹配
  scheme        text,          -- https / http
  port          int,
  auth_type     text,          -- bearer / basic / api_key / custom
  ciphertext    bytea,         -- 信封加密
  nonce         bytea,
  key_id        text,          -- KMS KEK 版本
  fingerprint   text,          -- 明文摘要前缀，仅用于人工比对
  expires_at    timestamptz,
  revoked_at    timestamptz,
  revision      int,
  retire_at     timestamptz,   -- 轮换重叠窗口截止
  created_by    text,
  created_at    timestamptz
)
```

关键规则：同一 `(subject, host, path_prefix)` 允许多个 revision 并存，查询时取 `revision` 最大且 `now < retire_at` 的一条；`revoked_at` 非空立即失效。

### 3.3 一期不做

- 明文查看与下载（密文只写，页面只显示 fingerprint 与剩余 TTL）。
- 网关配置编辑（交给 GitOps 与 agentgateway 自身 UI）。
- 多集群凭证联邦与跨区域同步。
- 每请求级的调试面板（属于网关可观测性，不属于凭证管理台）。

## 4. 页面清单与验收要点

| # | 页面 | 核心交互 | 验收要点 |
|---|---|---|---|
| 1 | 登录与租户切换 | OIDC 回调、部门/租户下拉、会话过期 | 未登录跳转 IdP；越权租户不可见；登出清理会话 |
| 2 | 凭证列表 | 按 subject/host/状态/到期筛选、搜索、分页、批量选择 | 1 万条绑定下首屏 < 1s；筛选条件可分享到 URL |
| 3 | 注册向导 | subject、host、path 前缀、认证类型、密钥值、`expires_at` | 密钥字段只写；host/path 格式与冲突校验；提交幂等 |
| 4 | 凭证详情 | 元数据、fingerprint、剩余 TTL、revision 历史、引用关系 | 任何接口都不返回明文或密文 |
| 5 | 轮换 | 新 revision、重叠窗口、影响面提示 | 重叠期内新旧 revision 都可命中；旧 revision 到期自动退役 |
| 6 | 撤销 | 二次确认、撤销原因、影响面 | 撤销后 ≤ 1s 网关侧拒绝（含缓存失效） |
| 7 | 审计日志 | 时间线、操作人、前后指纹、导出 CSV | 不可修改；导出不含密钥材料 |
| 8 | 到期看板 | 24h/7d 内到期、已过期未轮换、撤销趋势 | 聚合接口 < 500ms；数字与列表可下钻一致 |
| 9 | 只读设置 | KMS key 状态、reaper 最近运行、查询服务健康 | 不提供密钥轮换入口（走 KMS 运维流程） |

## 5. 成本估算

### 5.1 MVP

| 模块 | 内容 | 人日 |
|---|---|---|
| 基础框架 | 脚手架、布局、API client、错误/空态规范、SSO 回调、4 角色 RBAC | 5–7 |
| 凭证列表 | 表格、筛选、搜索、分页、批量选择 | 5–6 |
| 注册/编辑 | 表单、字段校验、密文只写不回显 | 4–5 |
| 详情/轮换/撤销 | revision 历史、乐观锁、二次确认、影响面提示 | 3–4 |
| 审计日志 | 列表、详情抽屉、导出、只追加写入 | 3 |
| 到期看板 | 聚合接口、三类统计与下钻 | 2–3 |
| 管理 API | 数据模型、migration、CRUD、RBAC 中间件、审计写入、与 ExtProc 共用读路径 | 8–10 |
| 测试/部署 | 权限矩阵测试、E2E、CSP/CSRF、Helm、文档 | 6–8 |
| **合计** | | **36–46** |

### 5.2 增强项

| 模块 | 人日 |
|---|---|
| 审批流 + host/path 白名单 | 8–10 |
| 批量导入/导出（CSV/YAML） | 3 |
| 设计系统与交互打磨 | 3–4 |
| 渗透测试修复与性能加固 | 4–6 |
| **增强合计** | **18–23** |

完整版 = MVP + 增强项 = **54–69 人日**，取整表述为 55–70。

### 5.3 团队与日历时间

| 配置 | MVP | 完整版 |
|---|---|---|
| 1 名全栈串行 | 7–9 周 | 11–14 周 |
| 1 前端 + 1 后端并行 | 4 周左右 | 6–7 周 |

并行收益主要在前端页面与后端 API 同步推进；接口契约需先冻结，否则联调返工。

### 5.4 金额换算

按内部全成本 ¥2,000–3,500/人日（含税、社保与分摊）折算：

- MVP：约 ¥7.2–16.1 万
- 完整版：约 ¥11–24.5 万
- 年度维护：约 0.5 人/月

费率替换为所在组织的实际数字即可。

### 5.5 偏差来源

- 未做原型：表单复杂度、表格性能、审批流的组织规则可能上浮 20–30%。
- 未计入 IdP 侧配置、KMS 开通与密钥审批、网络策略与 Ingress 接入。
- 若要求中英双语、移动端适配或审计报表自定义，另加 5–10 人日。
- 若凭证服务 API 尚未定型，UI 返工风险单独计 5–8 人日。

## 6. 降本路径对比

| 方案 | 做法 | 剩余工作量 | 代价 |
|---|---|---|---|
| **Vault 存凭证 + 薄绑定层** | Vault KV v2 管密文、版本与访问策略；只做 subject/host/path 绑定页与只读看板 | 12–18 人日 | 静态 KV 的 `expires_at` 需放 metadata；无路由绑定概念 |
| **只读看板** | Grafana/Metabase 直连 PG，出到期、撤销、注册趋势 | 2–3 人日 | 无写操作，注册/轮换仍走 CLI/API |
| **CLI 先行** | `osb` 子命令覆盖注册、轮换、撤销；UI 只做列表与审计 | 10–14 人日 | 业务方需要命令行培训 |

三条路径可以叠加：先用只读看板获得可见性，再用 CLI 跑通生命周期，最后补 MVP UI。

## 7. 实施顺序

1. 冻结凭证服务 API：查询（ExtProc/extAuthz 用）、注册、轮换、撤销、列表。
2. CLI 覆盖全部写操作，验证 TTL、撤销可见延迟与 fail-closed 语义。
3. 只读看板接 PG，先满足运维与审计的可见性诉求。
4. MVP UI 只做展示与表单，业务规则全部留在服务端。
5. 审批流与白名单按组织流程后置。

## 8. 非功能约束

- **密文只写不回显**：创建/轮换接口接受明文，读接口只返回元数据与 fingerprint；日志、trace、错误体统一脱敏。
- **审计不可篡改**：append-only 表或哈希链；记录操作人、动作、对象、前后指纹、来源 IP，不记录密钥材料。
- **幂等与并发**：创建带 idempotency key；更新用 `revision` 做乐观锁，冲突返回 409。
- **Web 安全**：CSRF token、CSP、点击劫持防护、登录态 HttpOnly + SameSite；导出接口限流。
- **权限矩阵测试**：每个角色 × 每个写操作都有拒绝用例，纳入 CI。

## 9. 未验证项

- 未做页面原型与可用性测试，表单字段数以实际凭证类型为准。
- 未核对企业 IdP 的组映射能力，RBAC 可能需要在网关注入部门声明。
- 未评估与现有 `osb` CLI、OpenSandbox server 控制台的导航整合成本。
