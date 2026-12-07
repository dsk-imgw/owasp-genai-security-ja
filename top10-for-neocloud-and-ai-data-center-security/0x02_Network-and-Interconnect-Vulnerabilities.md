# リスク 02: ネットワークおよび相互接続の脆弱性

| リスク レベル | 発生可能性 | 影響 | 検出の困難さ |
|---|---|---|---|
| **致命的（Critical）** | 中（Medium） | 深刻（Severe） | 高（High） |

## 定義

ネットワークと相互接続の脆弱性は、AI クラスタで使用される高性能ファブリック（InfiniBand、RoCE、RDMA ベースの通信パスなど）に適切な分離、監視、または保護が欠けている場合に発生します。これらのファブリックはスループットと低遅延を優先するため、制御が不十分だと、バックエンドの AI 環境が探索活動、横方向移動（ラテラル ムーブメント）、データ傍受、サービス拒否、またはワークロード操作にさらされる可能性があります。

## 解説

最新の AI インフラストラクチャでは、モデルの重み、勾配、チェックポイント、その他のデータを GPU クラスタ間で転送するために、高性能な相互接続が使用されています。これらの環境では、一般的に [InfiniBand](https://network.nvidia.com/pdf/whitepapers/IB_Intro_WP_190.pdf) と [RoCE](https://en.wikipedia.org/wiki/RDMA_over_Converged_Ethernet) が使用され、多くの場合 RDMA を介して、従来のカーネル ネットワーク パスへの依存度を低減した低遅延通信が実現されます。これによりパフォーマンスは向上しますが、従来のネットワークおよびホスト型セキュリティ ツールで利用できる可視性と制御が低下する可能性があります。

繰り返し発生する弱点の一つは、フロントエンド ネットワークとバックエンド学習ファブリック間のギャップです。API、オーケストレーション、監視（モニタリング）、および管理アクセスに使用されるフロントエンド ネットワークは、通常、より強力なアクセス制御と監視を受けます。一方、分散学習およびストレージ トラフィックを処理するバックエンド ファブリックは、よりフラットで、検査が少なく、セグメント化が不十分な場合があります。ファブリックの分離、管理制御、またはワークロード境界が不十分な場合、テナント ノードからの通常の診断クエリでさえ、本来表示されるべきではないトポロジ、エンドポイント、および管理の詳細を明らかにしてしまう可能性があります。

セキュリティ モデルはトランスポートによって異なります。InfiniBand は、パーティション、管理鍵、サブネット管理ポリシーなど、ファブリック固有の制御機能を使用します。RoCE は、InfiniBand サブネット マネージャを使用せずにイーサネット上で動作するため、イーサネット/IP のセグメンテーション、アクセス制御、およびデバイス分離に大きく依存します。どちらの場合も、デフォルト設定が脆弱であったり、管理インターフェイスの保護が不十分であったりすると、高性能ファブリックが偵察、横方向移動（ラテラル ムーブメント）、または妨害の経路となってしまう可能性があります。

## 影響および障害モード

### バックエンド トラフィックの暗号化保護が不十分

ファブリック トラフィックは、多くの場合、デフォルトでは暗号化されていません。ネイティブ InfiniBand では、P_Key や M_Key などの鍵は、暗号化保護ではなくアクセス制御機構として機能します。RoCE やその他のイーサネット ベースのデプロイメントでは、オペレーターが MACsec や IPsec などの保護を明示的に導入しない限り、モデルの重み、勾配、学習データはワイヤレベルの暗号化なしでバックエンドネットワークを通過する可能性があります。

### InfiniBand パーティショニングが脆弱、またはデフォルト設定のまま

InfiniBand は、パーティション レベルの分離に P_Key を使用します。パーティション設定がない場合、OpenSM はエンドポートを広範なデフォルト パーティション（一般的には 0x7fff）に配置することができ、横方向移動（ラテラル ムーブメント）の到達可能性と侵害されたノードの影響範囲が拡大します。強化されたデプロイメントやベンダー管理のデプロイメントでは、これらのデフォルト設定が上書きされる場合があるため、脆弱性は実際のサブネット マネージャの設定に依存します。

### InfiniBand 管理プレーンの保護が脆弱

InfiniBand は、スイッチやアダプタ上の管理操作を保護するために M_Key を使用します。OpenSM では、m_key=0 や m_key_protection_level=0 といったデフォルト設定では、オペレータが明示的に強化しない限り、管理鍵の保護が無効、または最も脆弱なレベルに設定されます。ファブリックの広範な到達可能性と相まって、これはトポロジー、ポートの状態、および制限されるべき管理機能を危険にさらす可能性があります。

### RDMA メモリ アクセス資格情報の悪用

RDMA は、登録済みメモリ領域へのアクセスを認可するために rkey などの鍵を使用します。調査によると、RDMA セキュリティ機構の脆弱性により、通常のホスト ベースのセキュリティ ツールでは検出が困難な環境で、不正な読み取りまたは書き込みが可能になる場合があります。

### 攻撃者による制御ポイントとしてのファブリック管理ソフトウェア

ファブリック管理ソフトウェアの脆弱性により、管理プレーンが権限昇格、改ざん、サービス拒否、そしてファブリック全体の侵害に晒される可能性があります。例えば、[CVE-2024-0130](https://nvd.nist.gov/vuln/detail/CVE-2024-0130) は NVIDIA UFM に影響を与え、イーサネット管理インターフェイスを介したj不適切な認証を許してしまう可能性がありました。

### コンテナ環境における RDMA 分離の弱化

Kubernetes や類似のプラットフォームでは、HCA 共有アクセスや RDMA 対応デバイスが共有されている場合、オペレーターが RDMA デバイス、名前空間、仮想機能を個別に分離せずに通常のポッドネットワーク制御のみに依存していると、ワークロードの分離が弱まる可能性があります。

## 予防および軽減戦略

### ネオクラウド プロバイダーおよびデータセンター事業者向け

1. **プロトコル固有のファブリック制御を適用し、デフォルト設定に依存しません。** InfiniBand の場合、P_Key、M_Key、SM_Key、SA_Key、allowed_sm_guids などの制御を明示的に設定し、レビューします。RoCE（サブネット マネージャを使用せずにイーサネット上で動作）の場合、VLAN や ACL などのイーサネット/IP セグメンテーションを明示的に適用します。多くの保護機能は上流のデフォルト設定では脆弱または無効になっているため、ファブリックが分離されていると想定するのではなく、実際に設定されていることを確認します。
2. **ファブリック管理プレーンを強化し、分離します。** サブネットおよびファブリック管理インターフェースへのアクセスを制限し、管理トラフィックを信頼できないネットワークから遮断し、信頼できないノードからのトポロジー検出および機密性の高い管理操作を制限し、カウンターと管理イベントを監視して、なりすましや設定ミスの兆候がないか確認します。
3. **フロントエンドの分離と同等のバックエンド分離を提供します。** RDMA 学習ファブリックをフラットな内部ネットワークとして運用するのではなく、文書化されたセグメンテーション、ワークロード境界、およびテナント分離を提供します。
4. **サポートされている場合および必要な場合は、ワイヤレベルの暗号化を使用します。** 機密性の高いワークロードの場合、サポートされている場合は、RoCE およびその他のイーサネット ベースのファブリックに MACsec または IPsec をデプロイします。P_Key や M_Key などのネイティブ InfiniBand 鍵はアクセス制御であり、暗号化ではありません。ネイティブ InfiniBand のファブリック内暗号化はハードウェアに依存し、常に利用できるとは限らないため、特別な保護対策が講じられていない限り、バックエンド  トラフィックは暗号化されていないものとして扱います。
5. **オーケストレーションと RDMA デバイスの分離を堅牢化します。** 通常の Pod トラフィックには Kubernetes NetworkPolicies を使用し、ジョブごとに一意の最小権限サービス アカウントを割り当て、資格情報を定期的に監査およびローテーションします。RDMA 対応トラフィックは、Kubernetes 層の制御だけで保護されると想定してはなりません。RDMA は、NetworkPolicies が適用される通常の Pod ネットワーク パスを迂回したり、パス外で強制されたりする可能性があるためです。 RDMA 対応ワークロードの場合、基盤となるデバイスとネットワーク名前空間を個別に分離します。例えば、複数のテナントが同じ HCA インターフェースを共有するのではなく、各テナントまたはジョブに専用の SR-IOV 仮想機能を割り当てるなどです。

### プロバイダーを評価中の顧客向け

1. **ファブリックをどれくらい多く列挙できるかの確認:** ノードから、ibstat、ibv_devinfo、saquery、sminfo、および（許可されている場合は）ibnetdiscover などの標準的な診断クエリを実行します。割り当てられたポートを操作するのに十分な情報が表示されますが、無関係なテナントの対応付け、スイッチ トポロジー、または管理プレーンの詳細までは表示されません。ファブリック全体を列挙したり、他のテナントのノードを検出したり、割り当てられた範囲外の管理機能にアクセスしたりできる場合は、ファブリックのパーティショニングまたは管理プレーンの保護が不十分である可能性があります。
2. **パーティション メンバーシップの確認:** ポートがどの P_Key パーティションに属しているかを確認します（例: `/sys/class/infiniband/<device>/ports/<port>/pkeys/` の P_Key テーブル、またはベンダー ツールを使用）。ポートが専用のテナント/ジョブ パーティションではなく、広範囲のデフォルト パーティション（一般的には 0x7fff またはフル メンバーシップ 0xffff）に表示され、到達可能性が広い場合、分離設定がデフォルトのままになっている可能性があります。
3. **RoCE/イーサネット ファブリックの場合、バックエンド サブネットのスキャンの実施:** RoCE はイーサネット上で動作するため、通常の IP ツールが適用できます。ARP テーブルを確認し、サブネット マスクを調べ（バックエンドは /16 で、すべてのホストが接続されているか？）、ストレージ ネットワークまたは学習ネットワーク上の他のホストの IP アドレスとポートにアクセスできるかどうかを判定します。他のテナントのアドレスにアクセスできる場合は、VLAN/セグメンテーションが欠落している可能性があります。
4. **ポート カウンターでのノイジー ネイバーの兆候の確認:** 独自のポート エラー カウンターと輻輳カウンター（perfquery や `/sys/class/infiniband/<device>/ports/<port>/counters/` など）は、リンク エラー、輻輳、再送信、パケット損失、または共有ファブリックの競合を示す可能性のあるその他の症状を示す場合があります。これらのカウンターは有用な証拠となりますが、他のテナントの干渉の証拠として扱うのではなく、ベースラインとワークロード プロファイルと比較して解釈する必要があります。

## 攻撃シナリオ

### ファブリック管理の不正使用

攻撃者は、侵害されたコンテナ、ワークロード、またはアカウントを介してテナント ノードに侵入します。そのノードから、ファブリック診断クエリと管理クエリを使用して、バックエンド インターコネクトの対応付け、トポロジーの検出、ノード アドレスの特定、ポートまたはスイッチの状態の検査を行います。InfiniBand ファブリックのパーティション分割が不十分な場合（例えば、デフォルトの P_Key 0x7fff が広範囲に使用されている場合）、および M_Key などの管理保護が設定されていないか、設定が不十分な場合、攻撃者は割り当てられた範囲外のファブリック動作を可視化したり、影響を与えたりする可能性があります。セキュリティが強化された環境では、テナント ノードは、割り当てられたファブリック スコープを超えて、無関係なトポロジーを列挙したり、管理アクションを実行したりすることはできません。

### RDMA メモリの意図せぬ公開

攻撃者は、RDMA メモリ アクセス保護の脆弱性を悪用し、登録済みメモリ領域の rkey などの資格情報を取得または悪用します。その後、本来アクセスできないはずのメモリに対して、片方向 RDMA 読み取りまたは書き込みを実行します。片方向 RDMA 操作はリモート CPU の積極的な関与なしに完了できるため、攻撃者は通常のホスト ベースのセキュリティ ツールでは検出できない範囲で、学習データ、チェックポイント、勾配、またはモデル関連バッファを抽出する可能性があります。

### オーケストレーションの崩壊

侵害は、前処理やジョブ設定に使用される低権限コンテナで発生します。この環境ではサービス アカウントの資格情報が再利用され、ワークロードの分離が厳密に行われていないため、攻撃者はより高価値な GPU ワークロードやサポート サービスへと攻撃対象を移します。信頼できるバックエンド環境に侵入すると、オーケストレーション、ストレージ、学習ファブリック間のセグメンテーションが不十分なため、侵害は元のコンテナを超えて拡大し、限定的なアプリケーション侵害がモデル ストレージ、ジョブ制御、分散学習インフラストラクチャへの広範なアクセスへと発展します。

### RDMA ノイジー ネイバー

共有 AI 環境において、悪意のあるテナントは RDMA 対応デバイス、共有 HCA、またはインターコネクト リソースを悪用し、帯域幅を消費したり、輻輳を引き起こしたり、RNIC リソースを枯渇させたりします。隣接する分散学習ジョブは、スループットの低下、レイテンシの増加、同期の失敗、または実行の停止を経験する可能性があります。攻撃者は他のテナントのデータを読み取ったり変更したりする必要はありません。問題は、あるテナントが共有の低レベル ファブリック リソースを介して、他のテナントのワークロードを著しく低下させることができる点にあります。

## 参考文献

- **NVIDIA InfiniBand Security Overview and Guidelines.** NVIDIA. Vendor guidance on IB fabric security controls including P_Key, M_Key, and subnet management. https://docs.nvidia.com/networking/display/nvidiainfinibandsecurityoverviewandguidelines/security+in+infiniband
- **OpenSM Partition Configuration.** linux-rdma. P_Key partition configuration reference for InfiniBand subnet managers. https://github.com/linux-rdma/opensm/blob/master/doc/partition-config.txt
- **NVIDIA MLNX_OFED, Kubernetes with Shared HCA.** NVIDIA. RDMA device sharing and isolation in Kubernetes environments. https://docs.nvidia.com/networking/display/mlnxofedv23106161lts/Kubernetes-with-Shared-HCA
- **opensm(8) man page, M_Key Configuration.** Debian. OpenSM management key defaults and hardening options. https://manpages.debian.org/testing/opensm/opensm.8.en.html#MKEY_CONFIGURATION
- **OpenSM Source, osm_base.h.** linux-rdma. Default M_Key and protection level constants in source code. https://github.com/linux-rdma/opensm/blob/master/include/opensm/osm_base.h
- **Set up InfiniBand on HPC VMs.** Microsoft Azure. InfiniBand configuration for cloud HPC and AI workloads. https://learn.microsoft.com/en-us/azure/virtual-machines/setup-infiniband
- **CVE-2024-0130.** NVIDIA UFM improper authentication via Ethernet management interface. https://nvd.nist.gov/vuln/detail/CVE-2024-0130
- **CVE-2024-0101.** Mellanox OS ipfilter bypass. https://nvd.nist.gov/vuln/detail/CVE-2024-0101
- **ReDMArk: Bypassing RDMA Security Mechanisms.** Rothenberger et al., USENIX Security 2021. Demonstrates weaknesses in RDMA memory-access credentials enabling unauthorized remote reads and writes. https://www.usenix.org/system/files/sec21-rothenberger.pdf
- **NeVerMore: Exploiting RDMA Mistakes in NVMe-oF Storage Applications.** Taranov et al., arXiv 2022. RDMA vulnerabilities in storage applications. https://arxiv.org/abs/2202.08080
- **Distributed Training Attack Surface.** Red Teams AI. Security analysis of distributed training communication and orchestration. https://redteams.ai/topics/training-pipeline/advanced/distributed-training
- **Noisy Neighbor: Exploiting RDMA for Resource Exhaustion in Containerized Clouds.** SecAssure 2025. RDMA-based denial-of-service in shared container environments. https://arxiv.org/abs/2510.12629
- **RFC 4391, Transmission of IP over InfiniBand.** IETF. Section 13 covers security considerations for IPoIB deployments. https://www.rfc-editor.org/rfc/rfc4391
- **NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations.** https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final