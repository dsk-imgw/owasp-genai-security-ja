# リスク 06: セキュリティが確保されていない施設およびデータセンター管理システム

| リスク レベル | 発生可能性 | 影響 | 検出の困難さ |
|---|---|---|---|
| **高（High）** | 低（Low） | 高（High） | 非常に高（Very High） |

## 定義

このカテゴリでは、冷却、電力、物理アクセスを制御するシステムなど、物理データセンターを運用するソフトウェア プラットフォームの脆弱性を対象としています。これには、冷却および環境制御のための BMS、電気機器のための EPMS、ラックおよび資産追跡のための DCIM が含まれます。これらのシステムが侵害されると、学習および推論ワークロードが中断され、実行中のチェックポイントが破損し、高価値資産の詳細マップが漏洩し、ワークロードに直接的な影響を与えることなく物理セキュリティが回避される可能性があります。物理セキュリティ自体は対象外です。

## 解説

AI データセンターは、サーバー、ネットワーク、クラウド制御プレーンに注力するセキュリティ チームからは見えにくい施設インフラストラクチャに依存しています。BMS プラットフォームは、冷水ループ、CRAH および CRAC ユニット、高密度 GPU ラックの冷却システムを制御します。EPMS プラットフォームは、スイッチギア、UPS ユニット、発電機、分岐回路の配電を監視し、場合によっては制御します。DCIM プラットフォームは、テレメトリを集約し、ラックと資産の位置を追跡し、キャパシティ プランニングをサポートします。アクセス管理サーバーやドア コントローラーなどのネットワーク接続された物理アクセス制御システムは、建物、データホール、ケージ、列、またはメンテナンス エリアへの入退室を管理します。

これらのシステムは、従来のコンピューティングよりも AI インフラストラクチャにとって重要です。なぜなら、GPU クラスターは従来のサーバー群よりも熱と電力の限界に近い状態で動作するからです。最新の GPU ラックは 50～130 kW 以上を消費することがあり、これは以前の世代の一般的な 5～15 kW をはるかに上回ります。施設側の冷却または電力供給の障害は、数日間にわたる学習実行の中断、多数のノードにわたるチェックポイントの破損、またはホール全体の緊急シャットダウンにつながる可能性があります。

施設システムは、サーバー側のインフラストラクチャに比べてセキュリティ対策が不十分な場合が多いです。BACnet、Modbus、SNMPv1 といった従来の OT プロトコルは依然として広く使われており、デフォルトでは認証や暗号化が実装されていない可能性があります。ベンダーやインテグレーターによるリモート アクセスは広範囲に及ぶ場合や長期間にわたる場合があり、パッチ適用サイクルも IT システムに比べて遅いことが多いです。レガシー システム、デフォルト設定、放置またはパッチ未適用の製品、ベンダーによる広範なアクセス設定、そして施設セキュリティと IT セキュリティが共同所有または検証されていない環境において、脆弱性のリスクは最も高くなります。

## 影響および障害モード

### セキュリティが組み込まれていない従来の建物管理プロトコル

BACnet、Modbus、SNMPv1 は、冷却と電力の制御に今でも広く使用されています。一般的な従来の形式では、コマンドの認証もトラフィックの暗号化も行わないため、ネットワークに到達した人は誰でもセンサーを読み取ったり、設定値を変更したり、シャットダウン コマンドを送信したりできます。認証が利用できるバリアントは存在しますが、デプロイされた施設ではまだ標準ではありません。

### 外部ベンダー向けの常時接続のリモート アクセス

制御インテグレーターや機器ベンダーには、共有アカウントや広範な VPN アクセスを介して、施設ネットワークへの永続的なリモート アクセスが与えられることがよくあります。侵害されたベンダー アカウント、サポート ポータル、またはリモート アクセス経路が、1 つ以上のサイトにわたる施設制御へのルートになる可能性があります。

### インターネットに公開された管理インターフェイス

公的調査により、DCIM プラットフォーム、冷却コントローラー、UPS ユニット、ラック モニターなど、インターネットから直接アクセス可能な数万のデータセンター管理インターフェースが特定されています。デフォルトの資格情報、弱い認証、または VPN およびジャンプ ホスト制御の欠落と組み合わせると、意図せぬ公開は特に危険です。

### 小規模チームまたは単一ベンダーが保守する施設管理ソフトウェア

BMS、EPMS、DCIM、および関連する施設管理プラットフォームは、小規模ベンダーのチーム、インテグレーター、またはオープン ソース コミュニティによって保守されている場合があります。製品が開発中止になったり、大幅にカスタマイズされたり、セキュリティ更新が提供されなくなったりすると、事業者は明確なパッチ適用パスや移行計画を見失う可能性があります。広く普及しているオープン ソース プラットフォームである openDCIM は、2025 年に主要メンテナーがいなくなり、後継者も発表されていません。

## 予防および軽減戦略

### ネオクラウド プロバイダーおよびデータセンター事業者向け

1. **施設システムを独立したセグメント化されたネットワークとしての取り扱い:** BMS、EPMS、DCIM、および物理セキュリティ システムは、テナントのワークロード、企業 IT、またはパブリック インターネットからアクセスできない専用ネットワーク上に配置します。データセンターの境界内にあるだけで十分だと考えてはいけません。
2. **ベンダーからのリモート アクセスの管理:** インテグレーター、制御ベンダー、および機器メーカーが使用するすべてのリモート接続をインベントリ化します。常時接続は、制御されたジャンプ ホストを介した時間制限付きのオンデマンド アクセスに置き換えます。ユーザーごとに固有のアカウント、多要素認証、および完全なセッション ログを要求します。ベンダー アクセスは、利便性ではなく、特権的なパスとして扱います。
3. **サポートされている場合における、認証および暗号化されたプロトコルの使用:** 機器がサポートしている場合は、BACnet/SC や Modbus Security などの最新のプロトコルを優先します。監視には、SNMPv1 および SNMPv2c を SNMPv3 に置き換えます。レガシー プロトコルを置き換えることができない場合は、専用のネットワーク セグメントに分離し、どのデバイスがそれらのプロトコルを使用できるかを制限します。
4. **DCIM アクセスの制限および監視:** DCIM プラットフォームは、高価値資産の詳細マップであるため、適切に保護する必要があります。すべてのアクセスに対して、最小権限ロール、多要素認証、および監査ログを適用します。インベントリ データ全体を読み取りまたはエクスポートできるユーザー、ホスト、および統合を制限してます。
5. **施設ソフトウェアのパッチ適用とライフサイクル管理:** BMS、EPMS、DCIM、および物理セキュリティ ソフトウェアのバージョン、ベンダーが現在もサポートしている製品を含め、インベントリを維持します。ベンダーのパッチを定められたスケジュールに従って適用し、サポートが終了した製品やサポート終了間近の製品については事前に計画を立てます。
6. **物理アクセス制御システムへのアクセスのセグメント化および制限:** ドア コントローラとアクセス管理サーバーは、テナントのワークロード、企業 IT 部門、またはパブリック インターネットからアクセスできないように、セグメント化された施設ネットワーク上に配置します。また、不要な Web インターフェースとサービスは無効にします。資格情報を登録したり、ドア スケジュールを変更したりできるアカウントには、最小権限と多要素認証を適用し、これらのアカウントを定期的にレビューします。

### プロバイダーを評価中の顧客向け

施設インフラはほぼすべてプロバイダー側で管理されており、レンタル ノード内部からはほとんど見えないため、プロバイダーが公開している情報を確認し、記載されていない箇所については直接問い合わせることが重要です。

1. **プロバイダーのセキュリティおよび信頼性に関する文書の確認:** 信頼性またはセキュリティに関するページ、ホワイト ペーパー、コンプライアンス範囲をレビューし、施設および物理インフラがどのようにカバーされているかを把握します。施設、電力、環境制御はこれらのレポートの対象となることが多いため、それらが含まれているか否かは重要な指標となります。
2. **文書に記載されていない箇所についての直接問い合わせ:** 公開されている資料ではすべてを網羅することは稀であるため、施設システム（BMS、EPMS、DCIM）がテナント ネットワークおよびパブリック ネットワークからどのように分離されているか、インテグレーターおよび機器ベンダーのリモート アクセスがどのように管理されているか（時間制限、個別属性、ログ記録など）、施設管理インターフェースがインターネットに公開されているかなどを問い合わせます。

## 攻撃シナリオ

### ベンダーの侵害による冷却システムの障害

複数のデータセンター運用会社にリモート サポートを提供している制御システム インテグレーターが、パッチ未適用の公開メンテナンス ポータルを介して侵害されました。インテグレーターは各顧客の施設ネットワークへの常時接続 VPN を維持しているため、インテグレーターの環境内に侵入した攻撃者は、運用会社に直接侵入することなく、GPU サイトの BMS にアクセスできました。BMS から、攻撃者は冷水設定値を変更し、複数のエア ハンドラーを停止させることで冷却能力を低下させました。影響を受けた環境は不安定になり、ワークロードの中断とクラスタの可用性の低下が発生しました。

### インターネットに公開された DCIM を標的型攻撃の標的として利用

DCIM プラットフォームが、リモートの施設スタッフ向けに公開されており、VPN やジャンプ ホストの背後に配置されていなかったため、パブリック インターネットからアクセス可能になっていました。攻撃者はインターネット全体をスキャンしてこのインスタンスを発見し、脆弱な資格情報またはデフォルトの資格情報を使用してログインしました。 DCIM インベントリからは、どのラックがどのテナントに属しているか、高密度 GPU クラスタがどこに配置されているか、そしてそれらに電力供給と冷却ゾーンが供給されているかが明らかになります。攻撃者はこの情報を利用して、特定の高価値テナントに対する標的型妨害攻撃や物理的なアクセス攻撃を計画します。

## 参考文献

- **Data Centers Facing The Risk of Cyberattacks.** Cyble Research Labs. Investigation finding more than 20,000 internet-exposed data center management interfaces, many secured only by default credentials. https://cyble.com/blog/data-centers-facing-risk-of-cyberattacks/
- **NIST SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security.** NIST. Foundational guidance for securing industrial control and building automation systems, including segmentation, access control, and protocol-specific recommendations. https://csrc.nist.gov/pubs/sp/800/82/r3/final
- **ISA/IEC 62443 Series, Security for Industrial Automation and Control Systems.** ISA/IEC. International standard for OT security covering network segmentation, access control, and lifecycle management of control system components. https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
- **ASHRAE Standard 135, BACnet.** ASHRAE. The base BACnet standard, used by most building management systems for HVAC and environmental control. https://www.ashrae.org/technical-resources/bookstore/standard-135
- **BACnet Secure Connect (BACnet/SC).** ASHRAE. Modern transport addition to BACnet that provides TLS-based authentication and encryption. https://www.ashrae.org/file%20library/technical%20resources/bookstore/bacnet-sc-overview.pdf
- **Modbus Security Specification.** Modbus Organization. Specification adding TLS-based authentication and encryption to the Modbus protocol. https://modbus.org/docs/MB-TCP-Security-v21_2018-07-24.pdf
- **Target 2013 Data Breach Analysis.** Senate Commerce Committee staff report. Documents how an HVAC vendor's compromised remote access was used as the initial access vector into the Target retail network. https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883
- **ICS-CERT Advisories on Building Management and Power Systems.** CISA. Ongoing vendor advisories covering vulnerabilities in BMS, EPMS, UPS, and DCIM products from manufacturers including Schneider Electric, Siemens, Tridium, and Vertiv. https://www.cisa.gov/news-events/cybersecurity-advisories
- **openDCIM Project.** Open-source DCIM platform widely deployed in academic and commercial data centers. The project's lead maintainer announced retirement in 2025 with no successor identified at the time of writing. https://github.com/opendcim/openDCIM