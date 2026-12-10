# リスク 08: 認証ギャップおよびプロバイダーの透明性の不全

| リスク レベル | 発生可能性 | 影響 | 検出の困難さ |
|---|---|---|---|
| **高（High）** | Medium | High | Medium |

## 定義

この不具合は、顧客が、実際にワークロードを実行している AI インフラストラクチャに明確に適用されないプロバイダーの認証（cerfitication）、証明（attestation）、またはセキュリティに関する主張に依存している場合に発生します。プロバイダーが監査対象範囲、上流事業者、再販契約、サブサービス組織、地域差、または各環境に適用される管理策について開示しない場合、リスクは増大します。

## 解説

多くのネオクラウド プロバイダーは、SOC 2 や ISO 27001 といった認証を通じてセキュリティ保証を謳っていますが、これらの認証は AI インフラストラクチャ スタック全体が評価されたことを自動的に証明するものではありません。監査範囲は、プロバイダーの顧客ポータル、API、内部ソフトウェア プロセスを対象としている一方で、物理 GPU ホスト、バックエンド ファブリック、BMC 環境、ファームウェア ライフサイクル、ノード再割り当て手順、あるいは上流のインフラストラクチャ事業者を除外している場合があります。

プロバイダーの透明性が低い場合、このギャップはより発見しにくくなります。一部のプロバイダーは、他の事業者から容量を再販または集約したり、サードパーティからインフラストラクチャをリースしたり、顧客には見えないサブサービス組織に依存したりしています。地域によって管理体制、事業者、監査対象環境が異なる場合、地域差が問題となる可能性があります。 [NIST SP 800-223](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-223.pdf) や [NIST SP 800-234](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-234.pdf) などの HPC セキュリティ ガイダンスは、顧客が専用ハードウェア、高速ネットワーク、アーキテクチャ、セキュリティ管理策についてより的確な質問をするのに役立ちます。しかし、これらはガイダンス文書であり、プロバイダー固有の保証ではありません。

これらのガイダンスは、特定のプロバイダーが管理策を実装したこと、あるいは監査対象範囲が実際にワークロードを実行しているインフラストラクチャを網羅していることを証明するものではありません。結果として、誤った安心感が生じる可能性があります。認証範囲が部分的または不明確な場合、顧客は認証プロバイダーが AI 環境全体のセキュリティを独自に検証したと信じてしまうかもしれません。これは、セキュリティ文書、管理策の標準化、インフラストラクチャの透明性が導入に追いつかない可能性のある、急速に成長しているネオクラウド環境において特に重要です。

## 影響および障害モード

### 認証範囲に AI インフラストラクチャが含まれない

プロバイダーは SOC 2 または ISO 27001 の認証を取得しているものの、評価対象範囲に GPU ホスト、ネットワーク ファブリック、BMC 制御、ファームウェアの完全性、ノード ライフサイクル運用が含まれていません。

### インフラストラクチャのペネトレーション テストを実施していない

新興のネオクラウドや既存ベンダーを含む一部のプロバイダーは、AI インフラストラクチャ環境の定期的なペネトレーション テストを実施していません。そのため、根本的なセキュリティ上の脆弱性が悪用されるまで発見されない可能性があります。

### 上流事業者が非公開

顧客は 1 つのプロバイダーと契約していますが、ワークロードは別の事業者が運用するインフラストラクチャ上で稼働しており、その事業者の管理策、パッチ適用頻度、インシデント対応プロセスが明確に開示されていません。

### 集約されたキャパシティ全体にわたる保証の不整合

プロバイダーは、セキュリティ管理策が異なる複数の上流事業者のキャパシティを組み合わせていますが、顧客には単一の信頼体制を提示しています。

### 地域別またはサブサービス別のギャップ

セキュリティ管理策とその証明（アテステーション）は、地域、ベンダー、またはサブサービス組織によって異なりますが、顧客はどの環境が保証範囲外となるのかを明確に知らされていません。

### 限定的な認証による誤った信頼

顧客は、自己認証、SOC 2 Type I、またはマーケティング上の主張を、AI スタック全体にわたる継続的な運用有効性の証明であるかのように信頼します。

## 予防および軽減戦略

### ネオクラウド プロバイダーおよびデータセンター事業者向け

1. **証明（アテステーション）範囲の明確に:** 認証が実際にスタックのどの部分を対象としているのかを明確に示し、顧客がポータルと API の監査をフルスタック保証と誤解しないようにします。
2. **インフラストラクチャの調達先の開示:** 容量が自組織所有、リース、仲介、または再販されているかどうかを開示し、関係する上流事業者またはサブサービス組織を特定し、地域ごとの管理の違いも明記します。
3. **ソフトウェアだけでなくインフラストラクチャもテスト:** 顧客ポータルと API だけでなく、GPU インフラストラクチャ環境全体に対して定期的なペネトレーション テストとセキュリティ レビューを実施します。

### プロバイダーを評価中の顧客向け

1. **証明（アテステーション）範囲の慎重なレビュー:** 認証および監査レポートに、API やソフトウェア層だけでなく、GPU インフラストラクチャ、バックエンド ファブリック、管理プレーン制御、ファームウェア ライフサイクル、テナント再割り当て手順が含まれているかを確認します。
2. **インフラストラクチャの調達に関する透明性の要求:** 契約書およびセキュリティ文書には、容量が所有、リース、仲介、または再販されているか、また、関与する上流事業者またはサブサービス組織が明示されていることを要求します。
3. **必要に応じて、より強力な独立保証の優先:** 本番環境または規制対象のワークロードについては、自己認証や特定時点のレビューのみに頼るのではなく、運用に関連する範囲を持つ SOC 2 Type II や ISO 27001 などの、意味のある第三者機関による保証を要求します。
4. **認証（certification）だけでなく、AI 固有の管理策の検証:** 一般的な認証だけでなく、AI インフラストラクチャ自体を対象とした質問票または管理策レビューを実施します。CSA AI-CAIQ は有用な出発点となります。
5. **マシンが想定どおりのプロバイダーによって運用されていることの確認:** 割り当てられたインフラストラクチャが、契約したプロバイダーに帰属し、非公開の上流事業者に帰属していないことを確認します。ノードの外部 IP、逆引き DNS、管理エンドポイントまたは API エンドポイントの TLS 証明書の公開所有権記録から、実際に誰が運用しているかがわかります。インフラストラクチャは多くの場合、親または上流事業者に登録されているため、不一致は問題の証拠ではありませんが、プロバイダーが開示した情報と照合する価値はあります。

## 攻撃シナリオ

### 認証範囲の不一致

ある企業は、SOC 2 Type II 認証と、セキュリティが確保された AI インフラストラクチャに関するマーケティング上の主張に基づいて、ネオクラウド プロバイダーを選定しました。しかし、セキュリティ インシデント発生後、監査対象範囲がプロバイダーのオーケストレーション プラットフォームと顧客ポータルのみであったことが判明しました。物理 GPU システム、BMC 環境、バックエンド ファブリック、ストレージ層は、評価範囲外の第三者によって運用されており、実際のワークロード環境が期待されるセキュリティ管理策を満たしていたという証拠が得られませんでした。

### 隠れた上流プロバイダー

あるプロバイダーは、複数の上流事業者から容量を集約していますが、その仕組みを明確に開示していません。顧客は、宣伝されているセキュリティ態勢がすべてのリージョンとクラスターに均一に適用されていると想定していました。しかし、インシデント発生後の調査で、影響を受けたワークロードは、ライフサイクル管理が弱く、パッチ適用方法も異なる別の事業者が管理するインフラストラクチャ上で稼働していたことが判明し、約束されたセキュリティ管理策と実際の環境との間にギャップが生じました。

## 参考文献

- **NIST SP 800-234.** High-Performance Computing (HPC) Security Overlay. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-234.pdf
- **NIST SP 800-223.** High-Performance Computing Security: Architecture, Threat Analysis, and Security Posture. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-223.pdf
- **AICPA SOC 2 / Trust Services Criteria.** Audit standard for service organization controls. https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2
- **ISO/IEC 27001.** Information security management system standard. https://www.iso.org/standard/27001
- **Cloud Controls Matrix (CCM).** Cloud Security Alliance. Cloud-specific security control framework. https://cloudsecurityalliance.org/research/cloud-controls-matrix
- **CAIQ / STAR Level 1 Security Questionnaire.** Cloud Security Alliance. Standardized cloud security self-assessment. https://cloudsecurityalliance.org/artifacts/star-level-1-security-questionnaire-caiq-v4-1
- **STAR Registry.** Cloud Security Alliance. Public registry of cloud provider security postures. https://cloudsecurityalliance.org/star/registry
- **NIST SP 800-161 Rev. 1.** Cybersecurity Supply Chain Risk Management. Supply chain risk management practices for systems and organizations. https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final
- **Shared Assessments, SIG Questionnaire.** Standardized third-party risk assessment. https://sharedassessments.org/sig/
- **AI Consensus Assessments Initiative Questionnaire (AI-CAIQ).** Cloud Security Alliance. AI-specific cloud security assessment. https://cloudsecurityalliance.org/artifacts/ai-consensus-assessments-initiative-questionnaire-ai-caiq