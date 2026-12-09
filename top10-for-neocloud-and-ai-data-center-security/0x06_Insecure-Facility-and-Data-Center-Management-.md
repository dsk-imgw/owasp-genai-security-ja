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

### Legacy building-control protocols with no built-in security

BACnet, Modbus, and SNMPv1 are still widely used to control cooling and power. In their common legacy form they do not authenticate commands or encrypt traffic, so anyone who reaches the network can read sensors, change setpoints, or send shutdown commands. Authenticated variants exist but are not yet the norm in deployed facilities.

### Always-on remote access for outside vendors

Controls integrators and equipment vendors are often given persistent remote access into facility networks, sometimes through shared accounts or broad VPN access. A compromised vendor account, support portal, or remote-access path can become a route into facility controls across one or more sites.

### Internet-exposed management interfaces

Public research has identified tens of thousands of data center management interfaces, including DCIM platforms, cooling controllers, UPS units, and rack monitors, reachable directly from the internet. Exposure is especially dangerous when combined with default credentials, weak authentication, or missing VPN and jump-host controls.

### Facility software maintained by small teams or single vendors

BMS, EPMS, DCIM, and related facility platforms may be maintained by small vendor teams, integrators, or open-source communities. When a product is abandoned, customized heavily, or no longer receives security updates, operators may be left without a clear patch path or migration plan. openDCIM, a widely deployed open-source platform, lost its lead maintainer in 2025 with no successor announced.

## Prevention and Mitigation Strategies

### For neocloud providers and data center operators

1. **Treat facility systems as a separate, segmented network:** Place BMS, EPMS, DCIM, and physical security systems on dedicated networks that are not reachable from tenant workloads, corporate IT, or the public internet. Do not assume that being inside the data center perimeter is enough.

2. **Govern vendor remote access:** Inventory every remote connection used by integrators, controls vendors, and equipment manufacturers. Replace always-on connections with time-bound, on-demand access through a controlled jump host. Require unique accounts per person, multi-factor authentication, and full session logging. Treat vendor access as a privileged path, not a convenience.

3. **Use authenticated and encrypted protocols where supported:** Where the equipment supports it, prefer modern variants such as BACnet/SC and Modbus Security. Replace SNMPv1 and SNMPv2c with SNMPv3 for monitoring. Where legacy protocols cannot be replaced, isolate them on dedicated network segments and restrict which devices can speak them.

4. **Restrict and monitor DCIM access:** A DCIM platform is a detailed map of high-value assets and should be protected accordingly. Apply least-privilege roles, multi-factor authentication, and audit logging for all access. Limit which users, hosts, and integrations can read or export full inventory data.

5. **Patch facility software and track lifecycle:** Maintain an inventory of BMS, EPMS, DCIM, and physical security software versions, including which products are still actively maintained by their vendors. Apply vendor patches on a defined schedule, and plan ahead for products that are abandoned or near end-of-life.

6. **Segment and restrict access to physical access control systems:** Keep door controllers and access management servers on the segmented facility network, not reachable from tenant workloads, corporate IT, or the public internet, and disable web interfaces and services that are not needed. Apply least privilege and multi-factor authentication to the accounts that can enroll credentials or change door schedules, and review those accounts regularly.

### For customers evaluating a provider

Facility infrastructure sits almost entirely on the provider side and is rarely visible from inside a rented node, so this is about checking what the provider publishes and asking directly where documentation is silent.

1. **Check the provider's security and trust documentation:** Review trust or security pages, whitepapers, and compliance scope for how facility and physical infrastructure is covered. Facility, power, and environmental controls are often in scope for these reports, so their presence or absence is a useful signal.

2. **Ask directly where the documentation is silent:** Published material rarely covers everything, so ask how facility systems (BMS, EPMS, DCIM) are segmented from tenant and public networks, how integrator and equipment-vendor remote access is governed (time-bound, individually attributed, logged), and whether facility management interfaces are internet-exposed.

## Attack Scenarios

### Vendor Compromise to Cooling Disruption

A controls integrator providing remote support to several data center operators is breached through an unpatched public-facing maintenance portal. The integrator maintains always-on VPN connections into each customer's facility network, so once inside the integrator's environment, the attacker can reach the BMS at a GPU site without breaching the operator directly. From the BMS, the attacker lowers cooling capacity by changing chilled-water setpoints and disabling several air handlers. The affected environment becomes unstable, causing workload interruptions and reduced cluster availability.

### Internet-Exposed DCIM as a Map for a Targeted Attack

A DCIM platform is reachable from the public internet because it was made accessible for remote facilities staff and was never placed behind a VPN or jump host. The attacker discovers the instance through internet-wide scanning and logs in using weak or default credentials. The DCIM inventory reveals which racks belong to which tenants, where high-density GPU clusters are located, and which power feeds and cooling zones serve them. The attacker uses this information to plan a targeted disruption or physical-access attempt against a specific high-value tenant.

## References

- **Data Centers Facing The Risk of Cyberattacks.** Cyble Research Labs. Investigation finding more than 20,000 internet-exposed data center management interfaces, many secured only by default credentials. https://cyble.com/blog/data-centers-facing-risk-of-cyberattacks/
- **NIST SP 800-82 Rev. 3, Guide to Operational Technology (OT) Security.** NIST. Foundational guidance for securing industrial control and building automation systems, including segmentation, access control, and protocol-specific recommendations. https://csrc.nist.gov/pubs/sp/800/82/r3/final
- **ISA/IEC 62443 Series, Security for Industrial Automation and Control Systems.** ISA/IEC. International standard for OT security covering network segmentation, access control, and lifecycle management of control system components. https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
- **ASHRAE Standard 135, BACnet.** ASHRAE. The base BACnet standard, used by most building management systems for HVAC and environmental control. https://www.ashrae.org/technical-resources/bookstore/standard-135
- **BACnet Secure Connect (BACnet/SC).** ASHRAE. Modern transport addition to BACnet that provides TLS-based authentication and encryption. https://www.ashrae.org/file%20library/technical%20resources/bookstore/bacnet-sc-overview.pdf
- **Modbus Security Specification.** Modbus Organization. Specification adding TLS-based authentication and encryption to the Modbus protocol. https://modbus.org/docs/MB-TCP-Security-v21_2018-07-24.pdf
- **Target 2013 Data Breach Analysis.** Senate Commerce Committee staff report. Documents how an HVAC vendor's compromised remote access was used as the initial access vector into the Target retail network. https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883
- **ICS-CERT Advisories on Building Management and Power Systems.** CISA. Ongoing vendor advisories covering vulnerabilities in BMS, EPMS, UPS, and DCIM products from manufacturers including Schneider Electric, Siemens, Tridium, and Vertiv. https://www.cisa.gov/news-events/cybersecurity-advisories
- **openDCIM Project.** Open-source DCIM platform widely deployed in academic and commercial data centers. The project's lead maintainer announced retirement in 2025 with no successor identified at the time of writing. https://github.com/opendcim/openDCIM