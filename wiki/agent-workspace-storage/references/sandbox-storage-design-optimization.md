# **沙箱存储设计优化**

[https\://gemini.google.com/app/fde95e5d830e96cd](https://gemini.google.com/app/fde95e5d830e96cd)

*User prompt: agent 沙箱这块vfs 开源项目或者商业项目设计上有哪些值得学习的？主要是解决容器类型pod 的远程pvc 存储单节点上可以挂载的数量有限，同时限制只给pvc 写权限会导致读写性能查*

Response: 在容器化 Agent 沙箱（如运行在 Kubernetes Pod 中的代码执行与文件操作环境）场景下，你提到的两个痛点非常典型：

> 1. **单节点挂载上限（Attachment Limit）：** 传统块存储（云盘/CSI Block）或独立的网络文件系统挂载受限于宿主机 PCIe 通道、块设备号或内核 FUSE/NFS 客户端连接数，单节点通常只能挂载几十个独立 PVC（例如 AWS EBS 限制在 28\~39 个左右）。  
> 2. **远程存储读写性能差：** Agent 工作流（如 git clone、npm install、pytest、全库 grep/ripgrep）包含海量小文件随机读写与元数据操作（stat、readdir）。如果直接穿透网络挂载远端存储（特别是仅保障写路径或未做强缓存的共享网络盘），网络 RTT 会直接拖垮执行速度。

业界开源与商业项目针对这两个问题，已经演化出了一套非常成熟的 **“节点级共享池化 \+ 分层写时复制（Overlay/VFS） \+ 异步回写”** 架构设计。以下是核心项目的借鉴思路：

### **一、 值得重点学习的开源与商业项目设计**

#### **1\. 节点级共享挂载 \+ 子目录隔离：JuiceFS CSI (STORAGE\_CLASS\_SHARE\_MOUNT) & 阿里云 OpenSandbox**

> * **解决什么问题：** 彻底打破单节点 PVC 挂载数量上限。  
> * **核心设计：**  
  * **Mount Pod 复用机制：** JuiceFS CSI 默认按 PV 启动独立的 FUSE 客户端进程（Mount Pod），但在高密度沙箱场景下，开启 STORAGE\_CLASS\_SHARE\_MOUNT 后，**同一节点上所有基于该 StorageClass 的 PVC 会共享同一个宿主机级 Mount Pod**。  
  * **动态子目录映射（Subdir Isolation）：** 每个沙箱 Pod 实际上是通过 subPath 或 \--subdir 挂载共享文件系统下的独立子目录（如 /sandboxes/{sandbox\_id}）。节点上物理挂载点永远只有 1 个，却能支撑上千个沙箱的存储隔离。  
  * **元数据与数据面分离缓存：** JuiceFS 将元数据（Redis/TiKV）与数据块（对象存储）分离，并在宿主机本地 NVMe 上建立统一的客户端缓存池（cache-dir \+ writeback\_cache）。多个沙箱安装相同的依赖包时，底层通过内容寻址（Content-Addressed）直接命中宿主机同一份本地缓存。

#### **2\. 只读共享底座 \+ 本地高速可写层：Modal (ImageFS \+ Volumes) & Blaxel (EROFS \+ tmpfs)**

> * **解决什么问题：** 解决远端存储小文件读写慢、冷启动慢的问题。  
> * **核心设计：**  
  * **双层/多层 VFS 架构（OverlayFS）：**  
    * **Lowerdir（只读共享层）：** Modal 自研了基于 Rust 的 FUSE 延迟加载文件系统（ImageFS），Blaxel 则采用 Linux 原生 **EROFS**（压缩只读文件系统）作为底座。因为底座声明为严格只读，操作系统内核可以极其激进地缓存所有 dentry 和 page cache，无需担心多节点缓存一致性失效问题。  
    * **Upperdir（本地高速可写层）：** 沙箱运行时所有的临时写入、编译产物、包管理器解压，**全部拦截在本地 tmpfs（内存文件系统）或宿主机本地 NVMe 的 Overlay Upperdir 中**，完全不走网络 I/O。  
  * **按需/显式提交（Commit & Reload）：** Modal Volumes 放弃了高开销的 POSIX 实时分布式锁，采用 **写时本地缓冲 \+ 显式/周期性 commit() 异步刷盘（Delta Block Upload）**。只有真正需要跨沙箱持久化的数据，才以 8MB 块增量上传到远端对象存储。

#### **3\. 节点级预热池与声明式状态挂起：Kubernetes SIGs agent-sandbox & E2B**

> * **解决什么问题：** 避免每次创建/销毁沙箱都触发漫长的 CSI Attach/Detach 控制面风暴。  
> * **核心设计：**  
  * **Control Plane 与 Data Plane 解耦（E2B）：** 宿主机上的 Orchestrator 节点守护进程直接管理本地块设备映射（DeviceMapper / Overlay），通过用户态拦截（如 userfaultfd）按需拉取远程快照切片，绕过 K8s 原生单 Pod 逐个挂载远程盘的链路。  
  * **WarmPool 预热与快照换出（K8s agent-sandbox）：** 针对 Pod 形态，通过 WarmPool 提前在节点上绑定好存储上下文；当沙箱空闲进入 Suspended 状态时，仅销毁计算 Pod，将上层 Delta 目录打包为轻量级 Tar/SquashFS 归档至对象存储，恢复时再解压回本地盘。

### **二、 针对你当前架构的落地优化建议**

结合你目前“容器型 Pod \+ 远程 PVC \+ 单节点挂载受限 \+ 仅写远端导致性能差”的现状，推荐采用 **“一盘多用 \+ 本地 Overlay 读写加速 \+ 异步增量同步”** 的混合 VFS 方案：

| 架构层级 | 推荐设计方案 | 解决的核心痛点 |
| :---- | :---- | :---- |
| **1\. 节点接入层** | **DaemonSet / 共享 Mount Pod 挂载单一大容量 PVC** | **消除挂载数量上限**：每个 Node 只挂载 1 个（或极少数）高性能共享存储（如 CephFS、JuiceFS、NFSv4.2），不再为每个沙箱 Pod 单独分配 CSI Block PVC。 |
| **2\. 沙箱挂载层** | **OverlayFS 合成视图（Lower=远端只读, Upper=本地高速盘）** | **解决读写性能差**：将远端共享 PVC 上的公共代码库/数据目录作为 lowerdir（只读挂载，开启内核 fscache 缓存）；在宿主机本地 NVMe 或 tmpfs 上为每个 Pod 开辟独立目录作为 upperdir 和 workdir。所有写操作、编译、临时文件都在本地毫秒级完成。 |
| **3\. 持久化同步层** | **Sidecar / 节点守护进程异步回写（Dirty Sync）** | **替代直写远端**：不要让容器直接同步写远端 PVC。通过 inotify 或定期扫描本地 upperdir 的变更（排除 node\_modules、\_\_pycache\_\_、.git/objects 等噪音目录），以异步批量方式增量同步回远端共享存储的对应租户子目录中。 |
| **4\. 安全与防逃逸** | **严格禁用直接 subPath 裸挂载 \+ 配额限制** | **避免数据丢失与写放大**：注意 containerd 在部分版本中对 subPath 挂载的处理存在生命周期陷阱（如节点重启导致上层快照丢失）；建议在宿主机层面由节点级 Storage Agent 组装好 overlay 挂载点后，再通过标准 hostPath（配合 MountPropagation: HostToContainer）注入容器，并对本地 upperdir 施加 prjquota（磁盘配额）防止单个 Agent 写爆宿主机磁盘。 |

### **三、 关键权衡（Trade-offs）提醒**

> * **一致性模型妥协：** 一旦引入本地 upperdir 缓冲，多节点同时读写同一个沙箱目录时，无法保证强一致性的 POSIX 文件锁（类似 Modal 的 Last-Write-Wins 语义）。对于 AI Agent 这种 **“单任务独占工作区（Singleton Stateful）”** 场景，这是完全可接受且收益最高的架构取舍。  
> * **系统调用兼容性：** 如果你在宿主机使用 FUSE（如 JuiceFS / s3fs）作为 OverlayFS 的 lowerdir，需确保 Linux 内核版本 ≥4.19（完整支持 FUSE 作为 OverlayFS lower layer），否则在执行 rename 或 mmap 时可能触发 EXDEV 跨设备错误。

**Sources**

> 1. [Kubernetes Agent Sandboxについての調査 \| sreake.com \| 株式会社スリーシェイク](https://sreake.com/blog/kubernetes-agent-sandbox-explained/)  
> 2. [Choose storage for AI agentic workloads \| GKE AI/ML \- Google Cloud Documentation](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-sandbox-storage)  
> 3. [Architecture \- Docker Sandboxes](https://docs.docker.com/ai/sandboxes/architecture/)  
> 4. [Resource Optimization \| JuiceFS Document Center](https://juicefs.com/docs/csi/guide/resource-optimization/)  
> 5. [Automated PVC failover on a Nexus Kubernetes cluster \- Microsoft Learn](https://learn.microsoft.com/en-us/azure/operator-nexus/howto-kubernetes-cluster-automated-persistent-volume-claim-failover)  
> 6. [Configurations \| JuiceFS Document Center](https://juicefs.com/docs/csi/guide/configurations/)  
> 7. [t41372/modalfs: Mount Modal Volumes as folders on your Mac. Files stream on demand, so terabytes open instantly without filling your disk. \- GitHub](https://github.com/t41372/modalfs)  
> 8. [Building fast filesystems for VMs \- Modal](https://modal.com/blog/vm-sandbox-filesystem)  
> 9. [Sandbox filesystem architecture: EROFS and tmpfs explained \- Blaxel](https://blaxel.ai/blog/sandbox-filesystem-architecture-erofs-tmpfs)  
> 10. [Filesystem \- AgentScope Java](https://java.agentscope.io/v2/en/docs/harness/filesystem)  
> 11. [Volumes \| Modal Docs](https://modal.com/docs/guide/volumes)  
> 12. [runtime/docs/ARCHITECTURE.md at main · e2b-dev/runtime \- GitHub](https://github.com/e2b-dev/runtime/blob/main/docs/ARCHITECTURE.md)  
> 13. [Kubernetes Agent Sandbox \- Agentic AI Knowledge Base](https://agentic-ai.readthedocs.io/en/latest/Standards/k8s-agent-sandbox/)

---

*User prompt: 默认的镜像不也是按需拉取分层的吗？ erofs 有啥优势？ 需要怎么将镜像改成这种？*

Response: **默认的标准 OCI/Docker 镜像并不是“按需读取”，而是“整层下载 \+ 全量解压”**。

标准镜像虽然在存储和分发时是分层的（.tar.gz），但在容器启动前，containerd 必须把每一层的压缩包**完整下载到本地并全量解压**到磁盘上才能挂载运行。对于动辄几个 GB 的 Agent 运行环境（包含 Python/Node 依赖、编译工具链、浏览器内核等），这会导致冷启动极慢、磁盘 I/O 写放大严重，且单节点上多个沙箱难以共享同一份基础环境。

### **一、 EROFS 在 Agent 沙箱中的核心优势**

**EROFS（Enhanced Read-Only File System）** 是合入 Linux 主线内核（5.4+）的原生只读文件系统。与传统 tar 归档或用户态 FUSE 方案相比，它在高密度沙箱场景下有四个决定性优势：

| 对比维度 | 标准 OCI 镜像 (Overlay2) | 传统懒加载 (eStargz / FUSE) | EROFS (如 Nydus RAFS v6) |
| :---- | :---- | :---- | :---- |
| **拉取与启动方式** | 必须下载并解压完整层后才能启动 | 按需拉取，但依赖用户态 FUSE 转发 | **内核态按需块级读取**，秒级启动，无需解压 |
| **随机读与压缩机制** | 全量解压后占满本地磁盘 | 变长压缩块，随机读存在读放大 | **固定输出大小压缩（4KB 对齐）**，读哪块解压哪块 |
| **小文件元数据性能** | 依赖底层 ext4/xfs | 每次 stat 需穿过内核-用户态切换 | **内核原生紧凑目录结构 \+ 二分查找**，性能极高 |
| **多沙箱资源复用** | 每个容器独立解压目录（如果底层未去重） | FUSE 进程占额外内存与 CPU | **多沙箱共享同一内核 Page Cache**，几乎零额外内存 |

> 1. **固定输出大小压缩（Fixed-sized Output Compression）：** 传统压缩（如 gzip）是“固定输入、变长输出”，随机读取中间几个字节往往需要解压整块数据。EROFS 支持将压缩后的数据严格对齐到 **4KB 物理块**（支持 LZ4 / ZSTD），按需拉取时只需精准读取并解压目标 4KB 块，网络与 CPU 开销极低。  
> 2. **彻底摆脱用户态 FUSE 开销：** 在 Linux 5.19+ 内核中，EROFS 原生支持 **fscache 按需加载模式**。内核遇到缺页中断时直接通知守护进程从远端（对象存储/镜像仓库）拉取对应数据块并写入本地缓存，随后的所有读操作完全在内核态完成，没有 FUSE 的上下文切换瓶颈。  
> 3. **专为海量小文件优化的元数据：** Agent 跑 pytest、npm 或代码检索时会产生海量 stat 和 readdir 调用。EROFS 的 inode 和目录项在磁盘上连续紧凑排列，支持二分查找，随机元数据访问速度甚至高于传统可写文件系统。

### **二、 如何将现有镜像改造成 EROFS 懒加载格式？**

目前生产环境最成熟的方式有两种：如果是标准 Kubernetes 集群，推荐直接用 **CNCF Nydus（其 RAFS v6 格式底层即为原生 EROFS）** 透明转换现有镜像；如果是自研沙箱调度器，可直接用 mkfs.erofs 生成单文件镜像。

#### **方案 A：Kubernetes 节点接入（Nydus RAFS v6 \+ containerd，零代码侵入）**

通过 Nydus 将标准 OCI 镜像转换为基于 EROFS 的懒加载镜像，原镜像的 Dockerfile 完全不需要修改。

> 1. **安装转换工具与运行时组件** 在构建机和 K8s Worker 节点上下载 nydus-image、nydusify 和 nydus-snapshotter（确保节点 Linux 内核 ≥5.19 以开启最佳的内核级 fscache 模式）：  
>    \# 下载并安装 nydus 二进制工具集（以 v2.3.0 为例）  
>    wget https\://github.com/dragonflyoss/nydus/releases/download/v2.3.0/nydus-static-v2.3.0-linux-amd64.tgz  
>    tar \-xzf nydus-static-v2.3.0-linux-amd64.tgz  
>    sudo cp nydus-static/\* /usr/local/bin/

> 2. **将现有 Docker/OCI 镜像转换为 EROFS (RAFS v6) 格式** 使用 nydusify convert 直接把镜像仓库里的普通镜像转换为 EROFS 懒加载格式并推送回去（转换过程会自动按数据块切分并生成 EROFS 元数据）：  
>    \# \--fs-version 6 指定生成原生 EROFS 格式  
>    sudo nydusify convert \\  
>      \--fs-version 6 \\  
>      \--compressor zstd \\  
>      \--source registry.example.com/agent/sandbox-base:latest \\  
>      \--target registry.example.com/agent/sandbox-base:erofs-v6

> 3. **配置节点的 nydus-snapshotter 启用内核 EROFS 模式** 编辑 /etc/nydus/config.toml，将后端驱动切换为 fscache（即 Linux 内核原生 EROFS 懒加载）：  
>    version \= 1  
>    root \= "/var/lib/containerd-nydus"  
>    address \= "/run/containerd-nydus/containerd-nydus-grpc.sock"  
>    daemon\_mode \= "dedicated"

>    \[daemon\]  
>    nydusd\_path \= "/usr/local/bin/nydusd"  
>    nydusd\_config \= "/etc/nydus/nydusd-config.json"  
>    fs\_driver \= "fscache"

>    在 /etc/nydus/nydusd-config.json 中配置远程镜像仓库地址与本地缓存目录（建议指向宿主机本地 NVMe 盘）：  
>    {  
>      "device": {  
>        "backend": {  
>          "type": "registry",  
>          "config": {  
>            "scheme": "https",  
>            "host": "registry.example.com"  
>          }  
>        },  
>        "cache": {  
>          "type": "fscache",  
>          "config": {  
>            "work\_dir": "/mnt/nvme/nydus-cache"  
>          }  
>        }  
>      },  
>      "mode": "direct"  
>    }

> 4. **在 containerd 中注册 Snapshotter 并启动沙箱** 在 /etc/containerd/config.toml 中添加 nydus 插件配置并重启 containerd 与 containerd-nydus-grpc：  
>    \[proxy\_plugins\]  
>      \[proxy\_plugins.nydus\]  
>        type \= "snapshot"  
>        address \= "/run/containerd-nydus/containerd-nydus-grpc.sock"

>    之后在 K8s Pod 中直接指定转换后的镜像 tag（sandbox-base:erofs-v6）。容器启动时，底层只读镜像层会自动通过内核 EROFS 按需加载，容器内的所有写入操作依然落入本地可写层（upperdir），完全不影响业务使用。

#### **方案 B：宿主机直接构建本地 EROFS 镜像（适合自研沙箱底座）**

如果你是在宿主机上直接通过 OverlayFS 为每个沙箱拼接挂载点（远端存储放公共基础包，本地 NVMe 做可写层），可以直接把公共依赖目录打包成一个 .erofs 单文件放在共享存储上：

> 1. **安装 erofs-utils 并打包目录**  
>    sudo apt-get install \-y erofs-utils

>    \# 将打包好的 Python/Node 环境目录压制成 4KB 块对齐的 EROFS 文件  
>    mkfs.erofs \-zlz4hc,9 \-C 4096 /mnt/shared-pvc/images/python-env-v1.erofs /tmp/python-rootfs/

> 2. **在节点上以只读回环设备挂载并组装 OverlayFS** 由于 .erofs 是单文件块镜像，整个节点只需挂载一次，即可作为所有沙箱的共享只读底座（lowerdir）：  
>    \# 1\. 节点级只读挂载（所有沙箱复用这一个挂载点，不占 PVC 配额）  
>    mkdir \-p /mnt/erofs-base/python-env-v1  
>    mount \-t erofs \-o ro,loop /mnt/shared-pvc/images/python-env-v1.erofs /mnt/erofs-base/python-env-v1

>    \# 2\. 为单个沙箱组装独立的本地高速可写层  
>    mkdir \-p /mnt/nvme/sandboxes/sbx-001/{upper,work,merged}  
>    mount \-t overlay overlay \\  
>      \-o lowerdir=/mnt/erofs-base/python-env-v1,upperdir=/mnt/nvme/sandboxes/sbx-001/upper,workdir=/mnt/nvme/sandboxes/sbx-001/work \\  
>      /mnt/nvme/sandboxes/sbx-001/merged

---

