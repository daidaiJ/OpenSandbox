# 原型与提交清单

本文件记录本专题调研所依据的原型仓库、调研时的 HEAD 提交、许可证和关键阅读路径。第三方源码不复制进本仓库，避免体积和许可证问题；需要复现时按下面的仓库和提交拉取。

> 提交 SHA 为 2026-12-06 调研时的默认分支 HEAD。上游会继续变化，复现时以本清单的 SHA 为准；许可证以对应提交的 `LICENSE` 为准，本清单只做索引，不构成法律意见。

## 1. 原型总表

| 原型 | 仓库 | 调研提交 | 许可证 | 层次 | 在本专题中的用途 |
|---|---|---|---|---|---|
| just-bash | <https://github.com/vercel-labs/just-bash> | `e52a90acbae813372db807639dd74bca8fd05873` | Apache-2.0 | Shell / VFS | `ReadWriteFs`、`OverlayFs`、`MountableFs` 的 root 语义和透明接入 |
| OpenOrange | <https://github.com/rivet-dev/open-orange> | `bdeff97aa9e17f37ed7c040d05f9b4d0b362aaef` | Apache-2.0 | Workers 运行时 | Durable Object SQLite + S3 的状态存储参考；确认它不属于工作区数据面 |
| JuiceFS | <https://github.com/juicedata/juicefs> | `983abf6ec7e8ba15b4e0d22a95ca2d4325426079` | Apache-2.0 | 分布式文件系统 | S3/NFS 后端、本地缓存、目录配额、clone、CSI 共享挂载 |
| Curvine | <https://github.com/CurvineIO/curvine> | `76ba896d0ebcdf7a79f4b4a3d0fec9567184a7b7` | Apache-2.0 | 分布式缓存文件系统 | S3-native 多级缓存，作为 JuiceFS 的替代数据面 |
| Mountpoint for S3 | <https://github.com/awslabs/mountpoint-s3> | `64a54c55b9db9fcd5b69910920e07e30cacaab87` | Apache-2.0 | FUSE / S3 | 只读/顺序读、本地缓存配置 |
| Mountpoint S3 CSI | <https://github.com/awslabs/mountpoint-s3-csi-driver> | `c80d282e91c4bfc7361e1785e1984c2e2549e9a3` | Apache-2.0 | CSI | emptyDir 缓存、CSI 挂载时机和局限 |
| Fluid | <https://github.com/fluid-cloudnative/fluid> | `b8ff60e309c341b58a9e26b085b76e6067e6bb60` | Apache-2.0 | 数据集编排 | 数据集抽象、缓存编排、可观测性 |
| Nydus | <https://github.com/dragonflyoss/nydus> | `6f990faa110ad37d829d4305bd6ee7b27bd6f7ff` | Apache-2.0 | 镜像 / 只读底座 | 懒加载只读 lower |
| AgentFS | <https://github.com/tursodatabase/agentfs> | `0a014ebd4918615baff589ed17486e557e7c6a23` | MIT | SDK / FUSE | 工作区控制面、SQLite 元数据、FUSE 挂载思路 |
| afs | <https://github.com/neutree-ai/afs> | `633b74dea4dd58134dbd667f78e29baf1d7d9ccf` | TBD | 控制器 + FUSE | Controller + per-host FUSE server 的轻量控制面 |
| gcs-fuse-csi-driver | <https://github.com/GoogleCloudPlatform/gcs-fuse-csi-driver> | `3953341e7b2ac98777883b4a763f22da0fb8e18b` | Apache-2.0 | CSI / Sidecar | Native Sidecar + `/dev/fuse` FD passing，透明 FUSE 的工程标杆 |
| go-fuse | <https://github.com/hanwen/go-fuse> | `26d941ecd30ed941b0898e781bb04b7318f242fc` | New BSD | FUSE 库 | 自研 FUSE 数据面的 Go 底座 |
| fuser | <https://github.com/cberner/fuser> | `8a6ca4f64f2fa1c144f069cc6bb5a79ce6795e60` | MIT | FUSE 库 | Rust FUSE 数据面的底座 |
| Tigris Agent Shell | <https://github.com/tigrisdata/storage> | `2b7318d98d59adc2f74ee778c45531e0ebb4fac4` | MIT | VFS + 对象存储 | 内存写回缓存 + `flush()` 的持久化语义 |

## 2. 关键阅读路径

### just-bash

- `packages/just-bash/src/fs/read-write-fs/read-write-fs.ts`：`root` 映射、路径校验、符号链接策略、单文件读取上限。
- `packages/just-bash/src/fs/mountable-fs/mountable-fs.ts`：按路径前缀路由、运行时 `mount`/`unmount`。
- `packages/just-bash/src/fs/overlay-fs/overlay-fs.ts`：只读真实目录 + 内存 CoW。
- `packages/just-bash/README.md`：四种文件系统实现和用法。

### OpenOrange

- `docs/architecture.mdx`、`docs/internals/durable-objects.mdx`：Durable Object SQLite、Rivet、S3 存储链路。
- `packages/runtime-node/src/internal/rivetkit.ts`：SQLite provider 和本地模式。
- `packages/runtime-node/src/bindings/durable-objects/storage.ts`、`sqlite-snapshot.ts`：DO 存储和快照。

### JuiceFS

- `pkg/object/s3.go`、`pkg/object/nfs.go`、`pkg/object/file.go`：数据后端。
- `pkg/fuse/`、`pkg/vfs/`：FUSE 与 VFS 层。
- 文档：cache、quota、clone、CSI 共享挂载（`STORAGE_CLASS_SHARE_MOUNT`）。

### Curvine

- `README.md`：S3/GCS/Azure/OSS/HDFS 后端、内存/SSD/HDD 多级缓存。
- CSI 文档：卷挂载与目录语义。

### Mountpoint S3 / CSI

- `doc/CONFIGURATION.md`：缓存、预取、端点配置。
- CSI `docs/CACHING.md`：`cache: emptyDir`、`cacheEmptyDirSizeLimit`、缓存大小。
- CSI `docs/CONFIGURATION.md`：静态/动态供应和挂载参数。

### Fluid / Nydus

- Fluid `docs/en/samples/accelerate_pvc.md`：PVC 加速。
- Nydus README / docs：镜像懒加载和 FUSE/EROFS 模式。

### AgentFS / afs / gcs-fuse-csi-driver

- AgentFS README：SQLite 文件系统、FUSE、CoW 快照。
- afs `docs/architecture.md`：Controller（gRPC + SQLite）+ per-host FUSE Server。
- gcs-fuse-csi-driver：Sidecar 注入、`/dev/fuse` FD passing、挂载生命周期。

### Tigris Agent Shell

- `packages/agent-shell`（在 `tigrisdata/storage` 仓库）：`TigrisShell`、`TigrisAdapter`、`flush()`、snapshot/fork。
- 文档：<https://www.tigrisdata.com/docs/ai/agent-shell/>

## 3. 复现方式

```bash
# 例：拉取调研提交
git clone https://github.com/vercel-labs/just-bash.git
git -C just-bash checkout e52a90acbae813372db807639dd74bca8fd05873

# 只读浏览
git clone --depth 1 https://github.com/juicedata/juicefs.git
```

第三方源码的构建、测试和许可证义务由各自仓库负责。若要把某个原型代码引入产品，先做许可证复核和依赖审计。

## 4. 原型结论映射

| 原型 | 对标准组件的启示 | 主文档章节 |
|---|---|---|
| just-bash | VFS 是客户端抽象；`ReadWriteFs` 的 root 可以指向任意已挂载目录；动态会话可以切 root | §2.2、§4.14 |
| OpenOrange | Durable Object 状态存储和 Agent 工作区数据面是两层；S3 上的 SQLite 不适合做 POSIX 工作区 | §2.9 |
| JuiceFS | 共享挂载 + 子目录 + 本地缓存 + 配额/clone，是最接近的现成数据面 | §2.3、§4.8 |
| Curvine | S3-native 多级缓存可以作为 JuiceFS 的替代；不解决绑定和生命周期 | §2.4 |
| Mountpoint S3 CSI | 只读/顺序读强，随机小文件写弱；适合数据集成不是工作区 | §2.5 |
| Fluid / Alluxio | 数据集编排和缓存治理可借鉴，组件偏重 | §2.6 |
| Nydus / EROFS | 只读底座和懒加载，和可写层互补 | §2.7、§4.9 |
| AgentFS / afs | 控制面 + FUSE 的生命周期设计；性能和规模化需自建 | §2.8 |
| gcs-fuse-csi-driver | Sidecar + FD passing 可以在不给业务容器特权的前提下做透明 FUSE | §3.2、§4.3 |
| Tigris Agent Shell | 内存写回 + 显式 flush 的语义，可用于对象存储持久化适配 | §2.11 |
