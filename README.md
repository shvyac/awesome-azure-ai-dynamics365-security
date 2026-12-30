# Awesome Azure AI / Dynamics 365 / Security

Microsoft Azure AI、Dynamics 365、Power Platform、Identity、Security に関する、日本語を中心とした学習・実務リソース集です。

> A Japanese-first curated list of learning and practical resources for Microsoft Azure AI, Dynamics 365, Power Platform, Identity, and Security.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).
>
> バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次 / Table of Contents

- [Azure AI / OpenAI / Machine Learning](#azure-ai--openai--machine-learning)
- [Dynamics 365 / Power Platform](#dynamics-365--power-platform)
- [Security / Identity / Governance](#security--identity--governance)
- [SDK / Samples / Tools](#sdk--samples--tools)
- [Architecture / Cloud Adoption](#architecture--cloud-adoption)
- [学習リソース / Learning Resources](#学習リソース--learning-resources)
- [日本語コミュニティ / Japanese Communities](#日本語コミュニティ--japanese-communities)
- [実務チェックリスト / Production Checklist](#実務チェックリスト--production-checklist)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Azure AI / OpenAI / Machine Learning

Azure 上で AI、生成 AI、機械学習を活用するための公式情報です。

> Official resources for AI, generative AI, and machine learning on Azure.

### 公式ドキュメント / Official Documentation

- [Microsoft Foundry](https://learn.microsoft.com/ja-jp/azure/foundry/) — AI アプリ・エージェントの開発・評価・運用（旧 Azure AI Foundry / Azure AI サービス / Azure OpenAI のドキュメントを統合）
- [Azure Machine Learning](https://learn.microsoft.com/ja-jp/azure/machine-learning/) — 機械学習モデルの開発と運用
- [Foundry Local](https://learn.microsoft.com/ja-jp/azure/foundry-local/) — Windows・macOS・Linux の端末上でモデルを実行するオンデバイス AI ランタイム（OpenAI 互換 API、2026 年 4 月 GA）
- [Azure AI Search](https://learn.microsoft.com/ja-jp/azure/search/) — 検索拡張生成（RAG）で利用できる検索サービス
- [Responsible AI](https://learn.microsoft.com/ja-jp/azure/ai-foundry/responsible-use-of-ai-overview) — Microsoft Foundry における責任ある AI

### GitHub / Samples

- [Azure-Samples](https://github.com/Azure-Samples) — Azure の公式サンプル集
- [azure-ai-docs](https://github.com/MicrosoftDocs/azure-ai-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/azure-ai-docs.svg) — Azure AI ドキュメント
- [azureml-examples](https://github.com/Azure/azureml-examples) ![](https://shvyac.github.io/b/Azure/azureml-examples.svg) — Azure Machine Learning サンプル
- [foundry-samples](https://github.com/microsoft-foundry/foundry-samples) ![](https://shvyac.github.io/b/microsoft-foundry/foundry-samples.svg) — Microsoft Foundry サンプル
- [Azure-Samples/openai](https://github.com/Azure-Samples/openai) ![](https://shvyac.github.io/b/Azure-Samples/openai.svg) — Azure OpenAI サンプル
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) ![](https://shvyac.github.io/b/microsoft/agent-framework.svg) — Semantic Kernel と AutoGen の後継となる .NET / Python 向けオープンソースのエージェント開発フレームワーク（2026 年 4 月に 1.0 GA、Python 1.29 まで更新。マルチエージェントのワークフローや MCP に対応）
- [azure-skills](https://github.com/microsoft/azure-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/azure-skills.svg) — Azure の各シナリオ向けスキルと MCP サーバー設定を提供する公式エージェントプラグイン

## Dynamics 365 / Power Platform

業務アプリケーション、Dataverse、ローコード開発、業務自動化に関するリソースです。

> Resources for business applications, Dataverse, low-code development, and automation.

### 公式ドキュメント / Official Documentation

- [Dynamics 365](https://learn.microsoft.com/ja-jp/dynamics365/) — Dynamics 365 製品ドキュメント
- [Power Platform](https://learn.microsoft.com/ja-jp/power-platform/) — Power Platform の概要
- [Dataverse](https://learn.microsoft.com/ja-jp/power-apps/maker/data-platform/) — データモデル、テーブル、環境の管理
- [Power Apps](https://learn.microsoft.com/ja-jp/power-apps/) — アプリ開発と管理
- [Power Automate](https://learn.microsoft.com/ja-jp/power-automate/) — ワークフローと業務自動化
- [Power BI](https://learn.microsoft.com/ja-jp/power-bi/) — データ分析と可視化
- [Copilot Studio](https://learn.microsoft.com/ja-jp/microsoft-copilot-studio/) — AI エージェントの構築
- [Dataverse MCP サーバー](https://learn.microsoft.com/ja-jp/power-apps/maker/data-platform/data-platform-mcp) — Copilot Studio、GitHub Copilot、Claude などの MCP クライアントから Dataverse のテーブルやデータを操作する

### GitHub / Samples

- [dynamics-365-customer-engagement](https://github.com/MicrosoftDocs/dynamics-365-customer-engagement) ![](https://shvyac.github.io/b/MicrosoftDocs/dynamics-365-customer-engagement.svg) — Dynamics 365 Customer Engagement ドキュメント
- [power-platform](https://github.com/MicrosoftDocs/power-platform) ![](https://shvyac.github.io/b/MicrosoftDocs/power-platform.svg) — Power Platform ドキュメント
- [PowerPlatformConnectors](https://github.com/microsoft/PowerPlatformConnectors) ![](https://shvyac.github.io/b/microsoft/PowerPlatformConnectors.svg) — コネクタ定義とサンプル
- [powerapps-docs](https://github.com/MicrosoftDocs/powerapps-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/powerapps-docs.svg) — Power Apps ドキュメント
- [powerautomate-docs](https://github.com/MicrosoftDocs/power-automate-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/power-automate-docs.svg) — Power Automate ドキュメント
- [Dataverse-skills](https://github.com/microsoft/Dataverse-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/Dataverse-skills.svg) — Dataverse MCP サーバー・CLI・Python SDK・PAC CLI をまとめた、AI コーディングエージェント向けスキル集

## Security / Identity / Governance

AI と業務データを安全に扱うための、認証、認可、脅威対策、ガバナンスのリソースです。

> Resources for authentication, authorization, threat protection, and governance.

### 公式ドキュメント / Official Documentation

- [Azure Security](https://learn.microsoft.com/ja-jp/azure/security/) — Azure セキュリティの基礎
- [Microsoft Entra](https://learn.microsoft.com/ja-jp/entra/) — ID、アクセス管理、認証
- [Zero Trust](https://learn.microsoft.com/ja-jp/security/zero-trust/) — Zero Trust の設計原則
- [Microsoft Defender for Cloud](https://learn.microsoft.com/ja-jp/azure/defender-for-cloud/) — クラウドセキュリティ態勢管理
- [Microsoft Sentinel](https://learn.microsoft.com/ja-jp/azure/sentinel/) — SIEM とセキュリティ分析
- [Azure Policy](https://learn.microsoft.com/ja-jp/azure/governance/policy/) — 組織のポリシーとコンプライアンス
- [Microsoft Purview](https://learn.microsoft.com/ja-jp/purview/) — データガバナンスとコンプライアンス
- [Azure Key Vault](https://learn.microsoft.com/ja-jp/azure/key-vault/) — シークレット、キー、証明書の管理
- [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/ja-jp/security/benchmark/azure/introduction) — Azure セキュリティ基準

### GitHub / Tools

- [entra-docs](https://github.com/MicrosoftDocs/entra-docs) ![](https://shvyac.github.io/b/MicrosoftDocs/entra-docs.svg) — Microsoft Entra ドキュメント
- [Threat Modeling Tool](https://learn.microsoft.com/ja-jp/azure/security/develop/threat-modeling-tool) — 脅威モデリングツール
- [azure-policy](https://github.com/Azure/azure-policy) ![](https://shvyac.github.io/b/Azure/azure-policy.svg) — Azure Policy のサンプル
- [Microsoft-Defender-for-Cloud](https://github.com/Azure/Microsoft-Defender-for-Cloud) ![](https://shvyac.github.io/b/Azure/Microsoft-Defender-for-Cloud.svg) — Defender for Cloud のポリシー・ワークブック・自動化サンプル

## SDK / Samples / Tools

- [Azure SDK for .NET](https://github.com/Azure/azure-sdk-for-net) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-net.svg) — .NET SDK
- [Azure SDK for Python](https://github.com/Azure/azure-sdk-for-python) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-python.svg) — Python SDK
- [Azure SDK for JavaScript](https://github.com/Azure/azure-sdk-for-js) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-js.svg) — JavaScript / TypeScript SDK
- [Azure SDK for Java](https://github.com/Azure/azure-sdk-for-java) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-java.svg) — Java SDK
- [Azure SDK for Go](https://github.com/Azure/azure-sdk-for-go) ![](https://shvyac.github.io/b/Azure/azure-sdk-for-go.svg) — Go SDK
- [Azure Quickstart Templates](https://github.com/Azure/azure-quickstart-templates) ![](https://shvyac.github.io/b/Azure/azure-quickstart-templates.svg) — ARM テンプレート
- [Azure Verified Modules](https://github.com/Azure/Azure-Verified-Modules) ![](https://shvyac.github.io/b/Azure/Azure-Verified-Modules.svg) — Bicep / Terraform の公式 IaC モジュール
- [Bicep](https://github.com/Azure/bicep) ![](https://shvyac.github.io/b/Azure/bicep.svg) — Azure リソースをコードで管理する IaC ツール
- [Azure CLI](https://github.com/Azure/azure-cli) ![](https://shvyac.github.io/b/Azure/azure-cli.svg) — Azure コマンドラインツール
- [Azure Functions Templates](https://github.com/Azure/azure-functions-templates) ![](https://shvyac.github.io/b/Azure/azure-functions-templates.svg) — サーバーレス関数テンプレート
- [azure-dev (azd)](https://github.com/Azure/azure-dev) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Azure/azure-dev.svg) — AI アプリのビルド・デプロイ・監視を扱う Azure Developer CLI(Foundry 向け azd ai 拡張を含む)
- [azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/microsoft/azure-devops-mcp.svg) — Azure DevOps をエージェントから操作する公式 MCP サーバー

## Architecture / Cloud Adoption

設計、移行、運用、コスト、信頼性を含むクラウド活用のリファレンスです。

> References for architecture, migration, operations, cost, and reliability.

- [Azure Architecture Center](https://learn.microsoft.com/ja-jp/azure/architecture/) — リファレンスアーキテクチャと設計ガイド
- [Azure Well-Architected Framework](https://learn.microsoft.com/ja-jp/azure/well-architected/) — 信頼性・セキュリティ・コスト最適化
- [Cloud Adoption Framework](https://learn.microsoft.com/ja-jp/azure/cloud-adoption-framework/) — クラウド導入・統制の方法論
- [Azure Design Patterns](https://learn.microsoft.com/ja-jp/azure/architecture/patterns/) — クラウド設計パターン
- [Landing Zone 実装オプション](https://learn.microsoft.com/ja-jp/azure/cloud-adoption-framework/ready/landing-zone/implementation-options) — Bicep / Terraform / AVM による大規模 Azure 基盤の実装
- [Azure Landing Zones](https://learn.microsoft.com/ja-jp/azure/cloud-adoption-framework/ready/landing-zone/) — セキュアな Azure 基盤

## 学習リソース / Learning Resources

### Microsoft Learn

- [Microsoft Learn 日本語](https://learn.microsoft.com/ja-jp/) — Microsoft 製品の公式学習サイト
- [Azure 学習パス](https://learn.microsoft.com/ja-jp/training/azure/) — Azure の体系的な学習
- [Azure AI 学習](https://learn.microsoft.com/ja-jp/training/browse/?products=azure&terms=ai) — Azure AI の学習コンテンツ
- [Dynamics 365 学習](https://learn.microsoft.com/ja-jp/training/browse/?products=dynamics) — Dynamics 365 の学習コンテンツ
- [Security 学習](https://learn.microsoft.com/ja-jp/training/browse/?terms=security) — セキュリティ関連の学習
- [Azure 認定資格](https://learn.microsoft.com/ja-jp/credentials/browse/?products=azure) — Azure 認定資格一覧

### 日本語の学習観点 / Recommended Learning Path

1. Azure の基本、ネットワーク、ストレージ、コンピューティングを学ぶ
2. Microsoft Entra ID と最小権限のアクセス制御を理解する
3. Azure AI / Azure OpenAI と RAG の基本を学ぶ
4. Dataverse、Dynamics 365、Power Platform を理解する
5. Defender、Sentinel、Policy、Purview で保護と監視を設計する
6. Well-Architected Framework と Cloud Adoption Framework で本番設計を確認する

## 日本語コミュニティ / Japanese Communities

- [JAZUG（Japan Azure User Group）](https://jazug.connpass.com/) — 日本の Azure ユーザーグループ
- [Microsoft Tech Community](https://techcommunity.microsoft.com/) — Microsoft 製品の技術記事とディスカッション
- [Microsoft Security Blog](https://www.microsoft.com/security/blog/) — Microsoft セキュリティの最新情報
- [Microsoft Reactor](https://developer.microsoft.com/ja-jp/reactor/) — 技術イベントと学習コンテンツ
- [Dynamics 365 Community](https://community.dynamics.com/) — Dynamics 365 のコミュニティ

## 実務チェックリスト / Production Checklist

本番環境へ展開する前に、次の観点を確認してください。

> Use this checklist before deploying an AI or business application to production.

- [ ] Microsoft Entra ID を利用し、共有アカウントを避けている
- [ ] ユーザー、アプリ、サービスの権限を最小権限にしている
- [ ] シークレットやキーをコード、ログ、設定ファイルに直接保存していない
- [ ] Key Vault などでシークレットを管理している
- [ ] ネットワークアクセス、Private Endpoint、Firewall を検討している
- [ ] Dataverse と AI データのアクセス範囲を定義している
- [ ] 個人情報・機密情報の分類、保持、マスキングを設計している
- [ ] プロンプトインジェクション、データ漏えい、出力検証を検討している
- [ ] Azure Policy、Defender、監査ログ、アラートを設定している
- [ ] コスト上限、レート制限、可用性、障害時の手順を定義している
- [ ] IaC と CI/CD にセキュリティ検査を組み込んでいる
- [ ] ドキュメント、データフロー、脅威モデルを更新している

## Contributing

掲載したいリソースがあれば、次の条件を満たす Pull Request を歓迎します。

> Pull requests are welcome when proposed resources meet the following criteria.

- Microsoft Azure、Dynamics 365、Power Platform、Identity、Security と直接関連している
- 公式または信頼できる一次情報である
- 説明が簡潔で、リンクが有効である
- 同じ内容の重複掲載ではない
- 日本語または英語で利用できる

Issue や Pull Request では、追加理由と対象カテゴリを記載してください。

## License

このリストの構成・編集物は [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) とします（[LICENSE](LICENSE)）。リンク先の各リソースには、それぞれのライセンス・利用条件が適用されます。

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
