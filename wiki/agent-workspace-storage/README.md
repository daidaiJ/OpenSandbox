# Agent 工作区存储专题

本目录是一份可独立阅读的专题研究包，主题是 **Agent 场景文件持久化优化**：

- 本地存储做缓存，NFS PVC 或 S3 端点做持久化。
- 通过 Sidecar 实现应用透明，支持 Pod 创建后绑定。
- 不依赖 PVC 子目录配额，也能提供工作区/租户配额控制。
- 方案不绑定 OpenSandbox 或 just-bash，二者只作为集成样例。

## 文档

| 文档 | 内容 |
|---|---|
| [research.md](research.md) | 主研究文档：原型调研、设计空间、标准组件、绑定协议、后端适配、配额、可靠性、落地路线 |
| [tensorlake-storage-stack-analysis.md](tensorlake-storage-stack-analysis.md) | TensorLake 公开存储栈拆解（块存储、Artifact Storage、TLFS）；与本文 Sidecar 方案的逐项对比与 P0–P2 吸收建议 |
| [prototypes.md](prototypes.md) | 原型仓库、调研提交、许可证、关键代码路径和复现方式 |
| [references/agent-scenario-fuse-projects.md](references/agent-scenario-fuse-projects.md) | 参考：Agent 场景 FUSE 开源项目推荐 |
| [references/sandbox-storage-design-optimization.md](references/sandbox-storage-design-optimization.md) | 参考：沙箱存储设计优化 |

## 结论速览

1. **默认数据面**：应用和 Sidecar 共享本地 `emptyDir`/local PV；应用只看到 `/workspace`；Sidecar 从 NFS/S3 恢复、周期同步、退出提交。无特权、无 FUSE、无挂载传播。
2. **性能升级**：Mount Sidecar 用 FUSE/Overlay 做懒加载和本地 upper，通过 `Bidirectional` 挂载传播把合并视图暴露给应用；需要特权 Sidecar。
3. **规模化**：Node Agent 每节点一个共享挂载、每工作区一个 Overlay，Pod 通过 hostPath 槽位和 `HostToContainer` 接收挂载；控制面协议与 Sidecar 模式一致。
4. **后绑定**：控制面负责 workspace 元数据、租约和 binding；Sidecar/Agent 负责在 Pod 创建后把工作区挂进预留槽位。
5. **配额**：不依赖远端目录配额。本地项目配额/emptyDir/FUSE 做硬限，控制面做租户预留，commit 做提交闸门；无项目配额且无特权时只能做软配额。
6. **后端**：NFS PVC、S3 兼容端点、JuiceFS、Curvine、本地 PV 都通过统一适配层接入；JuiceFS/Curvine 复用缓存、配额和 clone。
7. **外部对照**：TensorLake 的 Artifact Storage/TLFS 印证了 manifest + 分块去重 + 直传/直读 + 显式快照的可行性；本专题 P0 优先吸收数据面，不引入块存储。详见 [tensorlake-storage-stack-analysis.md](tensorlake-storage-stack-analysis.md)。

## 状态

方案设计（未实施）。主文档包含 MVP 路线、验收标准和风险清单，落地前需要按实际平台补性能实测与许可证复核。
