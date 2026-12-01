# OSSFS 桶挂载机制：从 Pydantic harness 到沙箱存储

> 日期：2026-12-01
> 范围：Pydantic AI harness 的 `OpenSandboxBackend(volumes=...)`、Python SDK `Volume(ossfs=...)`、OpenSandbox server 的 Docker 与 Kubernetes 运行时。
> 结论依据：本仓 `specs/sandbox-lifecycle.yml`、`server/opensandbox_server/services/docker/`、`services/k8s/volume_helper.py`、`sdks/sandbox/python/`、`examples/docker-ossfs-volume-mount/`。
> 定位：解释 OSS bucket 如何变成沙箱里的目录，以及它能承担、不能承担哪些存储职责。

---

## 1. 结论

1. **Pydantic harness 不实现挂载。** `OpenSandboxBackend` 把 `Volume` 对象原样传给 `Sandbox.create`，真正的挂载发生在 OpenSandbox server 的运行时适配层。
2. **Docker runtime 的路径是“宿主机 FUSE + 容器 bind mount”。** server 先在 Linux 宿主机上把 OSS bucket/prefix 挂到 `storage.ossfs_mount_root/<bucket>/<subPath>`，再把这个宿主机目录 bind mount 到容器的 `mountPath`。
3. **OSSFS 挂的是数据卷，沙箱 rootfs 仍来自镜像。** 写进 `mountPath` 的文件落到 OSS；容器其他路径随沙箱删除而消失。
4. **Kubernetes runtime 不支持 `ossfs` 这种 volume backend。** in-tree provider 只实现了 `pvc` 与 `host`；K8s 上应使用由 OSS CSI 驱动提供的 PVC，再以 `pvc=...` 挂载。
5. **挂载是按需、引用计数的。** 同一个 bucket/prefix 在一台宿主机上只挂一次，多个沙箱共享；最后一个使用者释放后卸载。

---

## 2. 从 harness 到 server 的调用链

```text
OpenSandboxBackend(volumes=[Volume(ossfs=OSSFS(...), mountPath="/workspace")])
        │
        ▼
Sandbox.create(volumes=...)                       Python SDK
        │  POST /v1/sandboxes  { volumes: [...] }
        ▼
OpenSandbox server
        │
        ├─ Docker runtime
        │     ├─ 校验 bucket / endpoint / 凭据 / subPath
        │     ├─ 宿主机挂载：ossfs 或 ossfs2  →  /mnt/ossfs/<bucket>/<subPath>
        │     ├─ bind mount：/mnt/ossfs/<bucket>/<subPath> → 容器 <mountPath>
        │     └─ 引用计数 + 删除/过期时卸载
        │
        └─ Kubernetes runtime
              └─ 只接受 pvc / host；ossfs 需先做成 PVC（如 OSS CSI）
```

请求里的关键字段（`specs/sandbox-lifecycle.yml:2308`）：

```json
{
  "name": "workspace",
  "ossfs": {
    "bucket": "my-bucket",
    "endpoint": "oss-cn-hangzhou.aliyuncs.com",
    "version": "2.0",
    "options": ["allow_other"],
    "accessKeyId": "...",
    "accessKeySecret": "..."
  },
  "mountPath": "/workspace",
  "subPath": "users/alice",
  "readOnly": false
}
```

- `subPath` 对 `ossfs` 表示 **bucket 内的前缀**，不是宿主机路径。
- `endpoint` 可以带 `http://` / `https://`；不带 scheme 时 server 补 `https://`（`server/opensandbox_server/services/helpers.py:185`）。
- 当前实现只支持 **内联 AK/SK**；`OSSFS` 模型没有 STS token 或实例角色字段（`sdks/sandbox/python/src/opensandbox/models/sandboxes.py:630`）。

Pydantic harness 中的等价写法：

```python
from opensandbox.models.sandboxes import OSSFS, Volume
from pydantic_ai_harness.opensandbox_sandbox import OpenSandboxBackend

backend = OpenSandboxBackend(
    image="python:3.13-slim",
    working_dir="/workspace",
    volumes=[Volume(
        name="workspace",
        ossfs=OSSFS(
            bucket="my-bucket",
            endpoint="oss-cn-hangzhou.aliyuncs.com",
            version="2.0",
            accessKeyId="...",
            accessKeySecret="...",
        ),
        mountPath="/workspace",
        subPath="users/alice",
    )],
)
```

`working_dir` 与 `mountPath` 对齐后，agent 的工作目录就是 OSS 上的这个前缀。harness 文档同时说明：`volumes` 只在创建新沙箱时生效，attach 到已有 ref 不会改变它的挂载。

---

## 3. Docker runtime 的挂载过程

### 3.1 解析宿主机路径

`storage.ossfs_mount_root` 默认 `/mnt/ossfs`（`server/opensandbox_server/config.py:900`）。server 把 volume 解析为：

```text
<ossfs_mount_root>/<bucket>/<subPath?>
```

例如 `bucket=my-bucket`、`subPath=users/alice`，宿主机路径就是 `/mnt/ossfs/my-bucket/users/alice`。解析时会做路径规范化，并检查结果没有逃出 bucket 根目录（`services/docker/ossfs_mixin.py:144`）。

### 3.2 校验

在创建容器之前，Docker volume 校验会检查：

- bucket 名符合 OSS 规则（3–63 位小写字母、数字、连字符，首尾为字母或数字）。
- endpoint、挂载路径、`options` 不含 shell 元字符。
- `subPath` 规范化后不越界。
- 宿主机是 Linux（`os.name != "nt"`），且具备 FUSE。
- `accessKeyId` / `accessKeySecret` 都存在。

对应错误码包括 `VOLUME::INVALID_OSSFS_CREDENTIALS`、`VOLUME::INVALID_OSSFS_MOUNT_ROOT`、`VOLUME::INVALID_SUB_PATH`、`VOLUME::OSSFS_MOUNT_FAILED`（`services/constants.py:176`）。

### 3.3 用 ossfs / ossfs2 挂载

`_mount_ossfs_backend_path` 根据 `volume.ossfs.version` 选择命令（`services/docker/ossfs_mixin.py:276`）：

| 版本 | 命令形态 | 凭据载体 |
|---|---|---|
| `1.0` | `ossfs <bucket>:<prefix> <host_path> -o url=... -o passwd_file=...` | 临时 passwd 文件 |
| `2.0`（默认） | `ossfs2 mount <host_path> -c <conf_file>` | 临时配置文件，内容为 `--oss_endpoint=...`、`--oss_bucket=...`、`--oss_access_key_id=...` 等 |

临时文件用 `0600` 权限、随机 UUID 文件名创建，挂载命令结束后立即删除（`services/docker/ossfs_mixin.py:241`、`:302`）。`options` 按版本编码：v1 追加 `-o <option>`，v2 写成 `--<option>` 配置行；传入时不要带前导 `-`。

### 3.4 bind mount 进容器

挂载成功后，`_build_volume_binds` 生成 Docker bind 字符串：

```text
/mnt/ossfs/my-bucket/users/alice:/workspace:rw
```

只读卷使用 `:ro`（`services/docker/volumes.py:332`、`:400`）。server 在创建容器前先执行 `_prepare_ossfs_mounts`，再把挂载 key 写进容器 label `opensandbox.io/ossfs-mounts`，供删除和过期回收使用（`services/docker/docker_service.py:765`）。

### 3.5 引用计数与回收

- 同一个宿主机路径只挂载一次；后续沙箱创建时如果 `os.path.ismount` 为真，直接复用并增加引用计数（`services/docker/ossfs_mixin.py:363`）。
- 沙箱删除或 TTL 过期时，`_release_ossfs_mount` 减少引用；计数归零后先尝试 `fusermount -u`，失败再 `umount`（`:396`）。
- server 重启时会扫描已有容器的 label，恢复引用计数（`services/docker/docker_service.py:491`）。
- 如果一次创建多个卷时有部分挂载失败，已挂载的卷会回滚释放（`services/docker/ossfs_mixin.py:446`）。

---

## 4. Kubernetes runtime 的差异

Kubernetes provider 的 `apply_volumes_to_pod_spec` 只处理两种 backend：

| backend | Pod spec 映射 |
|---|---|
| `pvc` | `persistentVolumeClaim.claimName` + `volumeMounts`，支持 `subPath` |
| `host` | `hostPath.path` + `volumeMounts`，`type: DirectoryOrCreate` |
| `ossfs` | 落到 else 分支，抛 `ValueError: Volume '...' has no supported backend specified. Supported backends: pvc, host` |

见 `server/opensandbox_server/services/k8s/volume_helper.py:64`。

因此 K8s 上要让沙箱使用 OSS，推荐路径是：

```text
Alibaba Cloud OSS CSI Driver
        │  创建 PV / StorageClass
        ▼
PVC（ReadOnlyMany / ReadWriteMany，按 CSI 支持能力）
        │
        ▼
Volume(name="workspace", pvc=PVC(claimName="..."), mountPath="/workspace")
```

这仍然是 OSS，只是挂载由 CSI 驱动在节点侧完成，OpenSandbox 只负责把 PVC 写进 Pod spec。具体做法与本仓 `docs/examples/kubernetes-pvc-volume-mount.md` 一致。

池化模式还有额外限制：

- `extensions.poolRef` 的创建请求拒绝 `volumes`；卷必须预置在 `Pool.spec.template` 里。
- FastSandbox 适配器目前拒绝 volume mounts。
- 多个沙箱共享同一 PVC 时，访问模式必须允许（例如 `ReadWriteMany`），并且不能使用 `deleteOnSandboxTermination=true` 的独占 PVC。

---

## 5. 作为沙箱存储系统的语义

| 维度 | OSSFS 挂载 |
|---|---|
| 存储对象 | OSS bucket 中的前缀（对象存储） |
| 沙箱内形态 | 普通目录（FUSE 文件系统 + bind mount） |
| 持久性 | 随 OSS 持久化；沙箱删除后文件仍在 |
| 共享 | 同一 bucket/prefix 可被多个沙箱挂载；同一宿主机共享一个 FUSE 挂载 |
| 一致性 | 单客户端内近似 POSIX；跨宿主机/跨客户端没有协调，避免多写同一前缀 |
| 性能 | 元数据和小文件操作受 OSS 请求延迟影响；大文件顺序读写更合适 |
| rootfs | 不能作为容器根文件系统；只挂载数据目录 |
| 快照 | 不参与 OpenSandbox 的 pause/snapshot；文件状态由 OSS 自身保存 |
| 凭据 | 创建请求内联 AK/SK；server 临时落盘后删除 |

实践建议：

- 按用户/任务分配独立前缀（如 `users/<user_id>/<run_id>/`），避免跨租户共享写权限。
- 把 OSS 当工件和工作区，不当数据库；高并发随机写、频繁 rename、大量小文件不适合。
- 需要跨节点、多写共享时优先 NAS/CPFS 或支持 `ReadWriteMany` 的 CSI 存储；OSS 更适合只读共享与产物落盘。
- 使用最小权限的 AK，按 bucket/prefix 收敛；当前 API 没有 STS，短期凭据需要业务层自行轮换。

---

## 6. 常见失败与排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `VOLUME::INVALID_OSSFS_CREDENTIALS` | 缺少 `accessKeyId` / `accessKeySecret` | 在 `OSSFS(...)` 中补齐内联凭据 |
| `VOLUME::INVALID_OSSFS_MOUNT_ROOT` | `storage.ossfs_mount_root` 不是绝对路径 | 配置为 `/mnt/ossfs` 一类绝对路径 |
| `VOLUME::OSSFS_MOUNT_FAILED` | 宿主机没有 `ossfs`/`ossfs2`、FUSE 不可用、endpoint/bucket 错误、AK 无权限 | 在 server 宿主机手工执行同一挂载命令验证；检查 `stderr` |
| `OSSFS backend on Docker runtime requires a Linux host with FUSE support` | server 跑在 Windows | 把 server 放到 Linux 宿主机，或改用 K8s + PVC |
| K8s 创建报 `Supported backends: pvc, host` | 在 K8s runtime 传了 `ossfs` | 改用 PVC（OSS CSI） |
| 池化创建报 `Pool mode does not support volumes` | 池 Pod 已预热，不能追加卷 | 把 PVC 预置到 `Pool.spec.template` |
| 挂载成功但容器内看不到文件 | `subPath` 前缀为空/错误，或 bind 目标被镜像内容覆盖 | 检查 `/mnt/ossfs/<bucket>/<subPath>` 与容器 `mountPath`；空目录会覆盖镜像同路径内容 |

---

## 7. 证据索引

| 主题 | 位置 |
|---|---|
| Volume / OSSFS 公共契约 | `specs/sandbox-lifecycle.yml:2185`、`:2308` |
| Python SDK 模型 | `sdks/sandbox/python/src/opensandbox/models/sandboxes.py:630`、`:664` |
| Docker 路径解析与校验 | `server/opensandbox_server/services/docker/ossfs_mixin.py:37`、`:144` |
| Docker 挂载命令 | `server/opensandbox_server/services/docker/ossfs_mixin.py:184`、`:214`、`:276` |
| Docker bind mount | `server/opensandbox_server/services/docker/volumes.py:332`、`:400` |
| 引用计数与卸载 | `server/opensandbox_server/services/docker/ossfs_mixin.py:363`、`:396`、`:446` |
| 创建/删除/重启恢复 | `server/opensandbox_server/services/docker/docker_service.py:765`、`:1122`、`:491` |
| K8s 卷映射 | `server/opensandbox_server/services/k8s/volume_helper.py:64`、`:119` |
| 配置默认值 | `server/opensandbox_server/config.py:900` |
| Docker OSSFS 示例 | `examples/docker-ossfs-volume-mount/main.py`、`docs/examples/docker-ossfs-volume-mount.md` |
| K8s PVC 示例 | `docs/examples/kubernetes-pvc-volume-mount.md` |
