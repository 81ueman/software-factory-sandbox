# 企業事例 — Software Factory / Agentic Engineering

2026-11-29 までの調査ノートを再構成したもの。企業の公開記事は自己報告であり、異なる組織間で成功率・PR数を直接比較することはできない。以下の「ERPへの応用」は本プロジェクトの提案であり、各社の実装をそのまま再現するものではない。

## 1. LayerX（特に重要）

### haro: Background Coding Agent

課題：個別の開発者の端末だけでAgentを実行するのではなく、Slackなどの業務コンテキストから非同期で作業を依頼し、隔離された環境で実行する。

公開資料で説明される構成には、TypeScript、Temporal、Kubernetes/EKSのWorkspace、Agent SDK、Slack、社内外の情報ソースを接続するMCPが含まれる。サービスカタログのService Consoleは生の外部APIを直接使わせるのではなく、サービスという業務上の概念を通してコンテキストを提供する方向性。

- [haroの紹介](https://tech.layerx.co.jp/entry/why-we-built-our-background-agent)
- [登壇資料](https://speakerdeck.com/layerx/built-our-own-background-agent-at-layerx-number-aidevex-findy)
- [Service Console](https://tech.layerx.co.jp/entry/2026/07/22/150006)
- [haro in haro](https://tech.layerx.co.jp/entry/haro-in-haro)

ERPへの応用：まずClaude + dshで実際に作業し、環境の再現性、状態管理、再開、同時実行などの課題が明確になってから共通Workspace APIやBackground Agentを検討する。

### 品質の言語化・QA Skills

QA担当者が持つ品質観点・テスト設計・業務上の判断をAgentが再利用できる形にする。単なるテストケース生成ではなく、要求からリスクや確認観点を抽出する知識が重要。

- [品質の言語化](https://tech.layerx.co.jp/entry/articulatin_quality)
- [10分でテスト計画を生成する取り組み](https://tech.layerx.co.jp/entry/10minute_test_plan_gen)
- [Engineer as Director](https://tech.layerx.co.jp/entry/engineer-as-director)
- [確認テストから品質活動へ](https://tech.layerx.co.jp/entry/quit-qa-start-qa)

ERPへの応用：承認、認可、在庫、金額、非同期処理などの品質観点を個別Skill候補にする。QAのレビューで判明した非自明な観点を蓄積する。ただし機械で強制可能なルールはテストやPolicyに移す。

### 探索的テストAgent

公開記事（2026-11-16）では、haroと社内GPU上のモデルを使い、実際にブラウザを操作して機能を探索する。約10時間で47シナリオを実行した事例が報告されている。シナリオの設計・結果の分析とブラウザ操作を役割分担し、ログなどで結果を裏付けるのが重要。これは全社の品質保証や全ケースの欠陥検出率を示す数字ではない。

- [探索的テストAI Agent](https://tech.layerx.co.jp/entry/haro-et-agent)
- [アラート対応ループ](https://tech.layerx.co.jp/entry/haro-alert-loop)

ERPへの応用：購買申請→承認→発注→納品の途中で操作順を変える、複数タブ、再送、ブラウザBack、権限切替などを探索する。発見した問題は再現可能な回帰テストへ昇格させる。

## 2. OpenAI — Agent向けコードベース

[Harness engineering](https://openai.com/index/harness-engineering/)（2026-02-11）：Agentがコードベース内の知識にアクセスし、アプリケーションの状態を理解し、アーキテクチャ規約を検証できるようにする。小さな入口から詳細資料に辿れる構造、実行可能な設計制約、観測性が重要。

[Symphony](https://github.com/openai/symphony) / [SPEC](https://github.com/openai/symphony/blob/main/SPEC.md)：チケットに対してAgentを実行し、Workspace、状態照合、再試行、並列数を管理する設計の参考。

ERPへの応用：make verifyなどの統一入口、Architecture Test、機械可読な失敗、チケット駆動の実行。Symphonyを採用すること自体は目的にしない。

## 3. Stripe — Minions / Integration Evals

[Minions Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) / [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)：非対話型Coding Agentを既存開発基盤に組み込み、決定論的な工程とLLMによる推論を組み合わせる。Part 2（2026-02-19）では週1,300超のAgent生成・人間レビュー済みマージPRを自己報告。人間の承認が不要という意味ではない。

[Stripe Integration Evals](https://stripe.dev/blog/stripe-integration-evals-methodology)：実際の決済統合タスクで必要条件を評価する。部分的な評価項目の成功と、すべての条件を満たす厳格な成功は異なる。

ERPへの応用：発注・請求などのタスクに複数の必須条件を設定し、全条件合格を成功とする。通常スクリプトでできる工程はLLMに委ねない。

## 4. StrongDM — Software Factory

[Software Factory](https://factory.strongdm.ai/) / [Techniques](https://factory.strongdm.ai/techniques)：仕様とScenarioから非対話型で開発し、人間がコードを書かずレビューもしないという強い実験的制約。外部ScenarioやDigital Twinで振る舞いを確認する。

ERPへの応用：実装Agentから独立した保護テスト、外部会計・配送サービスの模擬環境。レビュー廃止は最初から模倣しない。Twinと実サービスの差異は契約テストで別途確認する。

## 5. Meta — テスト生成と検証

[ACH（Automated Compliance Hardening）](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)：懸念事項を表現する意図的な欠陥（mutant）を作り、元コードに合格しmutantに失敗するテストを生成する。テストの検出能力まで評価する考え方。

[JiTTesting](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)（2026-10-29）：PR単位で潜在的欠陥を検出するテストを生成し、実行結果で裏付ける。旧実装と新実装の差は意図した仕様変更である可能性もある。

[Thin Orchestrator](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/)：決定論的な制御と専門Agentの推論を分けるアプローチ。

[Mapping Tribal Knowledge](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/)：コードから判明しにくいドメイン固有の知識を文書化する。

ERPへの応用：認可チェックや二重納品防止を削除したmutantを検出できるか確認する。AI Reviewerの懸念を再現テストに変換する。複数領域の知識は必要なときだけ読み込む。

## 6. Spotify — Honk

[Strong feedback loops](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)：Background Coding Agentの外側にVerifierを配置し、変更スコープと実行結果などを判定して、修正ループへ戻す。

ERPへの応用：実装プロセスと最終検証を分離し、失敗種別・再現コマンド・期待値を機械可読に返す。エージェントの終了宣言を合格条件にしない。

## 7. Shopify / Airbnb / Datadog — 参照モデルと分割

- [Shopify: Rebuilt the app in 12 weeks](https://shopify.engineering/shopify-app-rebuild)：既存アプリの振る舞い、Checkpoint、検証のためのツール整備。移行の際に既存アプリを参照仕様として利用する。
- [Airbnb: Large-scale test migration](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/)：移行対象を小さな単位に分け、少量でWorkflowを調整してから全体へ適用する。
- [Datadog: Closing the verification loop](https://www.datadoghq.com/blog/ai/harness-first-agents/)：互換システム開発で参照状態、シミュレーション、観測性を使って検証器を強化する。

ERPへの応用：在庫の単純な参照モデルと実DBを比較する。旧APIから新APIへの移行では維持すべき挙動を差分テストにする。モジュール移行は小さなバッチに分割する。

## 8. その他の横断事例

| 事例 | 読み取る論点 |
| --- | --- |
| [Cloudflare: Engineering standards](https://blog.cloudflare.com/engineering-standards-enforcement/) | 組織の設計規約を定義・レビューに適用 |
| [DoorDash: Trusting AI code review](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/) | 過去PRでレビュアーの見逃しを評価 |
| [Ramp: self-maintaining Sheets](https://labs.ramp.com/research/ramp-sheets-self-maintaining/) | 監視シグナルを起点に調査・修正 |
| [Dropbox: Nova](https://dropbox.tech/machine-learning/introducing-nova-our-internal-platform-for-coding-agents) | 既存モノレポ・CI・実行基盤への統合 |
| [Databricks: Omnigent](https://github.com/omnigent-ai/omnigent) | 複数Runtimeを共通の制御層で扱う |
| [Intercom: AI approval](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe/) | リスク別の承認と継続監査 |
| [Uber: efficient software factory](https://www.uber.com/us/en/blog/efficient-software-factory/) | 費用、精度、レイテンシの評価 |
| [Anthropic: AI-native SDLC security](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle) | 権限・レビュー・監査 |
| [DeNA: AI駆動開発体制](https://engineering.dena.com/blog/2026/01/ai-driven-develop/) | Contextと運用の継続改善 |
| [Cursor: scaling agents](https://cursor.com/blog/scaling-agents) | 長時間・大規模並列実行の実験 |

## 9. 横断的な結論

各事例で共通するのは、モデルに仕事を丸投げするのではなく、仕様、実行環境、制約、検証、フィードバックを整備すること。特にMeta・StrongDM・Datadogの事例は、生成能力と判定能力を独立に改善する必要性を示唆する。

企業事例の適用は、まず自分たちの失敗を再現できる実験を用意してから行う。参考： [ERP実験カタログ](erp-labs.md) / [参考文献・OSS](references.md)。
