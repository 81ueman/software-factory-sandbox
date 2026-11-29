# Engineering Experiments

## 方針

Claude + dsh を使い、Nexus ERPの開発を通じてSoftware Factoryの原理を実践する。特定のツールや方法論の導入自体を成功条件にしない。

| コア概念 | 検証したい問い |
| --- | --- |
| Intent | 要求をどう検証可能な仕様に変換するか |
| Verifiability | 独立した基準で正しさを判定できるか |
| Legibility | Agentと人間が構造・業務知識・状態を理解できるか |
| Controllability | 権限、設計制約、変更範囲をどう強制するか |
| Closed-loop | 実行・観測・修正のループをどう短縮するか |
| Composability | 作業を分割し、独立に検証・統合できるか |
| Assurance | 証拠とリスクに基づいて変更を受け入れられるか |
| Adaptation | 失敗から開発システム自体を改善できるか |

## 導入順序の目安

| 段階 | プラクティス |
| --- | --- |
| Baseline | 最小限の開発環境、通常のCoding Agent、テスト、記録 |
| Specification / Context | Acceptance Criteria、不変条件、ドメイン知識、Skills |
| Verification | 独立した検証、Property-Based / Model-Based / Mutation Testing |
| Harness | 高速なフィードバック、Architecture Fitness、Sandbox |
| Factory | Background Agent、決定論的Workflow、並列実行、探索的QA |
| Assurance / Learning | Evidence-Based Review、Agent Eval、失敗からの継続改善 |

この順序は固定ではない。安全性や独立した合否判定は最初から確保する。

## EXP-001: Baseline（未実施）

最初の小さな購買申請機能を、追加の高度なHarnessを導入せずに実装する。

- 仮説：通常のCoding Agentだけでどこまで実装・検証できるか、ボトルネックは何か。
- 開始時のCommit、仕様、Claude/dshのバージョン・設定、実行環境、指示を記録する。
- 受け入れ条件に基づき、Agentの自己申告とは別に結果を確認する。
- 発見された欠陥、手戻り、介入、検証時間を記録する。
- 同じタスクを後から再実行できる状態で保存する。

比較実験では同一の開始Commit・タスク・最終評価器を使い、可能な限り一つの要因だけを変更する。モデルの非決定性があるため、単一の実行結果を一般化しない。

## 実験記録テンプレート

各実験は必要に応じて experiments/EXP-NNN-*.md に記録する。

- 実験ID / 日付 / 対象タスク
- 仮説 / 比較条件 / 開始Commit
- モデル・Harness・ツール・環境・予算
- 受け入れ条件 / 評価方法
- 結果（成功・失敗・未検証）
- 実装時間 / 検証時間 / 人間の介入 / 再試行 / 欠陥 / 費用（取得可能な範囲）
- 失敗の原因 / 残存リスク
- 次の改善 / 再利用できる知見

## ガードレール

- 実装Agentが最終的な合否基準を都合よく変更しない。テスト基準変更は別途レビューする。
- 実行結果、ログ、再現手順を証拠として扱い、未実行の検証を成功と記録しない。
- 本物の決済・顧客データ・業務環境・認証情報を使用しない。公開リポジトリに秘密情報や未編集のセッションログを保存しない。
- 初期段階では自動マージ・本番自動デプロイは行わない。
- 問題が再発したら、プロンプトだけでなく仕様、テスト、制約、ツールなど適切な場所に改善を反映する。

## 参考資料（出発点）

- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [StrongDM: Software Factory](https://factory.strongdm.ai/)
- [Stripe: Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [LayerX: Background Agent](https://tech.layerx.co.jp/entry/why-we-built-our-background-agent)
- [LayerX: 品質の言語化](https://tech.layerx.co.jp/entry/articulatin_quality)
- [Spotify: Feedback loops](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)

調査と実験を通じてこの一覧と方針を更新する。
