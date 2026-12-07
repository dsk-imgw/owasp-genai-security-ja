# リスク 03: 安全でないマルチ テナント分離とリソースの再利用

| リスク レベル | 発生可能性 | 影響 | 検出の困難さ |
|---|---|---|---|
| **致命的（Critical）** | 低（Low） | 深刻（Severe） | 非常に高（Very High） |

## 定義

このリスクは、共有、分割、または再割り当てされた AI インフラストラクチャが、テナント、ワークロード、または実行環境間の信頼性の高い境界を維持できない場合に発生します。これにより、あるテナントが境界を逸脱し、残存状態を観察したり、隣接するワークロードを検出したり、ホストに影響を与えたり、共有コンピューティング、ストレージ、オーケストレーション、GPU、またはインターコネクトのリソースを介して他のテナントのパフォーマンスを低下させたりする可能性があります。

## 解説

AI インフラストラクチャは、限られたアクセラレータ容量を最大限に活用するために、共有、分割、または迅速に再割り当てされるコンピューティング リソースに依存することがよくあります。ワークロードはアプリケーション API だけでなく、物理 GPU、ベアメタル ホスト、ローカル ストレージ、ホスト カーネル、ドライバ スタック、コンテナ ランタイム、オーケストレーション層、DNS/サービス探索システム、RDMA ファブリック、高速インターコネクトなど、多くの要素を共有する可能性があるため、テナント分離の問題が生じます。

このリスクは、共有または再割り当てされた容量が、テナント、ワークロード、または実行環境間でどのように分離、クリーンアップ、再利用されるかという点における不具合に焦点を当てています。このリスクは、ある層での分離が、スタック全体における分離と誤解された場合に発生します。ワークロードは、Kubernetes 名前空間、コンテナ ランタイム、MIG パーティション、vGPU プロファイル、または専用 GPU 割り当てによって分離されている場合でも、基盤となるホスト、ドライバ、ストレージ、ネットワーク、またはオーケストレーション層を共有している可能性があります。

MIG、vGPU、サンドボックス化されたランタイム、および TEE ベースの機密コンピューティングは、境界の特定の部分を強化することができますが、いずれも単独で完全なテナント分離を提供するものではありません。

分離は、能動的または受動的に障害となる可能性があります。

- **能動的な障害**には、コンテナまたは VM の脱出、GPU ランタイムの侵害、Kubernetes RBAC の脆弱性、安全でないデバイス アクセス、共有 RDMA およびインターコネクト リソースの悪用などが含まれます。
- **受動的な障害**はより静かに発生します。リソースが再利用された後、VRAM の内容、キャッシュ、ローカル ディスクのデータ、資格情報、ログ、オーケストレーション メタデータなどが残存する可能性があります。

これは、稼働中のテナント共有に限ったことではありません。ベアメタル GPU サーバーは、ある顧客にリースされ、プロバイダー プールに戻された後、別の顧客に再割り当てされる場合があります。リセット プロセスがオペレーティング システム イメージのみを再ロードする場合、ローカル ディスク、デバイスの状態、ファームウェア設定、ドライバの状態、キャッシュされたアーティファクト、資格情報、ログ、一時的なワークロード データがそのまま残る可能性があります。スタック全体にわたる意図的なクリーンアップと検証が行われない場合、次のテナントは残存データや状態を引き継ぐ可能性があります。

## 影響および障害モード

### GPU ランタイム統合によるホストまたはクラスタの侵害

GPU ワークロードは、多くの場合、特権を持つランタイム コンポーネント、デバイス マウント、コンテナ フック、ドライバ、およびアクセラレータ インターフェースへのアクセスを必要とします。このスタックの脆弱性により、細工されたコンテナ イメージまたはテナント ワークロードが、ホスト ファイルシステム、ランタイム ソケット、資格情報、マウントされたパス、GPU デバイス インターフェース、または同一ノード上の隣接ワークロードにアクセスできる可能性があります。例: CVE-2024-0132（NVIDIA Container Toolkit コンテナ脱出）。

### GPU 仮想化の障害によるゲストとホストの境界越え

仮想化された GPU 環境では、テナント VM が GPU 仮想化または管理層を介してホストに影響を与える可能性があります。例: CVE-2024-0099（NVIDIA vGPU の問題で、ゲスト OS がホストの仮想 GPU マネージャでバッファ オーバーランを引き起こす可能性）。

### 脆弱なオーケストレーションとサービス探索の境界

Kubernetes 名前空間は、それ自体では強力なテナント分離を提供しません。再利用されたサービス アカウント、脆弱な RBAC、共有ノード プール、安全でないランタイム クラス、広範なデバイス割り当て、または共有 DNS とサービス探索によって、あるテナントが別のテナントに関連付けられたリソースを検出したり、アクセスしたりすることが可能になる場合があります。

### 共有 RDMA またはインターコネクト リソースを介したテナント間干渉

テナントは、ワークロードに影響を与えるために、他のテナントを直接侵害する必要はありません。共有 AI クラスタでは、RDMA、NIC、またはインターコネクト リソースの乱用や過剰使用により、隣接するジョブのパフォーマンスが低下したり、レイテンシが増加したり、帯域幅が減少したり、分散学習の同期が停止したりする可能性があります。

### GPU 状態とサイドチャネルのコンテキスト間での漏洩

Whispering Pixels や NVBleed などの研究では、特定の条件下で、GPU 状態、メモリ動作、およびマルチ GPU インターコネクトのアクティビティが実行コンテキスト間で情報を漏洩する可能性があることが示されています。これらは日常的な本番環境での攻撃ではなく、研究結果ですが、相互に信頼できないワークロードが GPU またはインターコネクトを共有する場合には、依然として未解決の問題です。

## Prevention and Mitigation Strategies

### For neocloud providers and data center operators

1. **Harden GPU runtime boundaries:** Keep GPU drivers, NVIDIA Container Toolkit, device plugins, and container runtimes patched. Restrict privileged containers, hostPath mounts, broad device access, unsafe container hooks, and unnecessary access to accelerator interfaces. Treat GPU runtime integration as part of the tenant-isolation boundary, not as a trusted implementation detail.

2. **Treat bare-metal reassignment as a security boundary:** Before a bare-metal GPU server is reassigned to another tenant, reset and revalidate the full stack - not only the operating system. This includes GPU and device state, MIG configuration, local storage, cached artifacts, orchestration metadata, host identifiers, credentials, and tenant-specific logs, and includes confirming firmware and driver state is known-good rather than inherited from the prior tenant.

3. **Separate high-risk workloads by tenancy model:** Do not treat containers, Kubernetes namespaces, vGPU, MIG, dedicated GPUs, dedicated hosts, and dedicated bare-metal clusters as equivalent isolation models. Use stronger boundaries for untrusted tenants, sensitive training workloads, regulated data, or customers requiring no co-tenancy.

4. **Harden orchestration boundaries:** Use per-tenant namespaces, least-privilege service accounts, strong RBAC, admission controls, dedicated runtime classes where appropriate, and separate node pools for higher-trust and lower-trust workloads. Avoid sharing service accounts, runtime permissions, device plugins, or management components across tenants unless the isolation model has been explicitly reviewed.

5. **Protect service discovery and DNS boundaries:** Ensure that tenants cannot enumerate other tenants' services, records, hostnames, internal architecture, or infrastructure metadata through reverse DNS, shared DNS zones, Kubernetes service discovery, or predictable naming schemes. Restrict cross-tenant DNS visibility, avoid tenant-identifying names in shared records, and test service discovery exposure from a normal tenant position.

6. **Isolate shared model-loading paths:** Treat model loaders, inference services, notebook runtimes, and artifact-processing pipelines as tenant-boundary components when they process customer-supplied files. Do not load untrusted models, checkpoints, or serialized artifacts inside shared or highly privileged services unless the loading path is sandboxed and isolated.

7. **Offer stronger isolation and attestation options for high-sensitivity workloads:** Where the platform supports it, provide dedicated hosts, dedicated clusters, or hardware-backed confidential computing / TEE-based isolation with remote attestation for customers that require stronger protection from the host, hypervisor, or provider-managed layer. Clearly document whether capabilities such as NVIDIA GPU Confidential Computing on H100/H200 are available, what they protect, what remains trusted, and what evidence customers can verify before workload execution.

8. **Keep the GPU virtualization stack patched:** Quickly patch host-side GPU management components, drivers, and device plugins in vGPU, MIG, or other GPU-sharing setups (for example CVE-2024-0099).

9. **Reduce cross-context leakage risk:** Clear or reinitialize GPU memory, including VRAM, as well as GPU contexts, runtime state, MIG or vGPU configuration, and other residual accelerator state before a GPU, MIG slice, vGPU, or bare-metal node is reassigned to another tenant. Restrict low-level diagnostic, profiling, and debug interfaces unless they are required and safely scoped to the tenant.

10. **Control shared RDMA and interconnect resource abuse:** Monitor fabric utilization, congestion, error counters, packet drops, abnormal bandwidth patterns, and synchronization delays. Use fabric partitioning, tenant-level limits where available, congestion monitoring, and isolation of high-sensitivity workloads. Treat RDMA, NIC, and interconnect resources as part of the tenant boundary in distributed AI environments.

### For customers evaluating a provider

How much you can check depends on the offering. On a dedicated or bare-metal node you can inspect the state you are handed. On MIG, vGPU, or fractional offerings you see less and rely more on the provider.

1. **Check the GPU is clean when you receive it:** At the start of a lease, confirm that no unexpected GPU processes, compute contexts, or unexplained memory usage are visible, for example with nvidia-smi. Some memory may be reserved by the driver or platform, so this is a sanity check rather than proof of secure scrubbing. On a shared GPU, seeing processes or contexts outside your own work is a warning sign. On a MIG instance, vGPU, or VM, you should see only the resources and boundary assigned to you.

2. **Check local scratch storage and caches for residual data:** Inspect any local NVMe or SSD scratch disks attached to the node, along with common cache locations, for leftover datasets, checkpoints, logs, containers, credentials, or model files from a previous tenant. Finding any such data is direct evidence that tenant reset and cleanup are incomplete.

3. **Confirm which isolation model you actually have:** Verify whether you have a hardware-partitioned MIG instance, a vGPU slice, a dedicated GPU, a dedicated host, or a full bare-metal node. These models provide different visibility, performance, and isolation properties and should not be treated as equivalent.

## Attack Scenarios

### Host Access Through GPU Runtime Escape

A tenant submits a crafted GPU container image to a managed AI environment. The image abuses CVE-2024-0132, a vulnerability in NVIDIA Container Toolkit, or a similar weakness in the GPU runtime integration path. The tenant workload gains access to host files or GPU device interfaces outside the assigned workload boundary. From the host, the attacker may reach credentials, mounted paths, runtime sockets, or neighboring workloads on the same node.

### Cross-Tenant Service Discovery Through Reverse DNS

A tenant receives access to an environment that is intended to be isolated from other tenants. From that tenant position, the attacker performs reverse DNS lookups against shared infrastructure address space and discovers Kubernetes service names or records associated with other tenants. The attacker does not need initial access to those tenants' workloads. The failure is that shared service discovery or DNS metadata exposes cross-tenant information that should not be visible. This can reveal tenant identities, service names, internal architecture, workload purpose, or possible follow-on targets.

### Cross-Tenant Interference Through Shared RDMA Resources

A tenant runs a workload that heavily consumes shared RDMA, NIC, or interconnect resources in a multi-tenant AI cluster. Neighboring distributed training jobs experience bandwidth degradation, latency inflation, or stalled synchronization. The attacker does not need to read another tenant's data. The isolation failure is that one tenant can materially degrade another tenant's execution environment through shared low-level resources.

### Residual State Exposure After Bare-Metal Reassignment

A bare-metal GPU server is leased to one tenant, returned to the provider pool, and then assigned to another tenant. The provider reinstalls the operating system but does not fully reset local storage, GPU state, cached artifacts, host identifiers, runtime configuration, or orchestration metadata. The next tenant discovers traces of the previous environment, exposing information that should have been removed before reassignment.

## References

- **Wiz Research, Critical NVIDIA AI Vulnerability, 2024.** Deep dive on NVIDIA Container Toolkit escape, CVE-2024-0132. https://www.wiz.io/blog/wiz-research-critical-nvidia-ai-vulnerability
- **Wiz Research, NVIDIA AI Vulnerability Deep Dive, CVE-2024-0132, 2024.** https://www.wiz.io/blog/nvidia-ai-vulnerability-deep-dive-cve-2024-0132
- **NVIDIA vGPU software issue, CVE-2024-0099.** Guest OS to host Virtual GPU Manager buffer overrun.
- **Whispering Pixels, Exploiting Uninitialized Register Accesses in Modern GPUs.** Cross context GPU leakage across workloads. https://arxiv.org/abs/2401.08881
- **NVIDIA Confidential Containers Reference Architecture.** NVIDIA. Describes NVIDIA GPU Confidential Computing support for running GPU workloads inside a hardware-enforced Trusted Execution Environment on Kubernetes. https://docs.nvidia.com/datacenter/cloud-native/confidential-containers/latest/overview.html
- **NVBleed, Covert and Side Channel Attacks on NVIDIA Multi GPU Interconnect.** Side channel attacks over NVLink interconnects. https://arxiv.org/abs/2503.17847
- **Kubernetes Multi-tenancy Documentation.** Guidance on namespace isolation, RBAC, and workload separation. https://kubernetes.io/docs/concepts/security/multi-tenancy/
- **ReDMArk, Bypassing RDMA Security Mechanisms.** Rothenberger et al., USENIX Security 2021. Demonstrates RDMA credential weaknesses enabling unauthorized memory access. https://www.usenix.org/system/files/sec21-rothenberger.pdf
- **Confidential Containers (CoCo) Project.** CNCF project for running cloud-native workloads inside hardware-backed Trusted Execution Environments with attestation support. https://confidentialcontainers.org/