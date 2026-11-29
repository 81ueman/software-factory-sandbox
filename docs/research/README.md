# Research Library

Software Factory / Harness Engineering / Agentic Software Engineering の調査・設計パターン・実験アイデア集。

2026-11-29までの調査とプロジェクト設計の議論を整理したもの。プロダクトの正式仕様や実装指示ではない。未確定の例、疑似コード、企業の自己報告、プレプリントを含む。各資料の適用範囲と根拠を確認して利用する。

## 資料一覧

| 資料 | 内容 | 使うタイミング |
| --- | --- | --- |
| [Core Concepts](core-concepts.md) | 8つの原理、閉ループ、制御、成熟度 | 全体像を理解するとき |
| [Case Studies](case-studies.md) | LayerX、Stripe、StrongDM、OpenAI、Meta、Spotify、Shopify、Datadogほか | 具体的な企業の設計を参照するとき |
| [Verification Engineering](verification.md) | Test Oracle、独立性、Property/Model/Mutation、Digital Twin、探索的QA | 仕様・品質保証を設計するとき |
| [Harness Patterns](harness-patterns.md) | 起動・検証、Work Contract、Workflow、Sandbox、Policy、Evidence、Eval | 開発基盤の課題が生じたとき |
| [ERP Labs](erp-labs.md) | 12の実験候補、業務シナリオ、比較方法 | 次に開発・検証するものを決めるとき |
| [References](references.md) | 優先リーディングリスト、OSS・標準、研究、カンファレンス | 技術の深掘り・実装候補の調査 |

## 推奨する読み方

1. Core Conceptsで全体の原理を理解する。
2. Case Studiesで企業がどう実現したか確認する。
3. 最初の機能開発に必要なERP Labsだけ選ぶ。
4. 失敗や課題が発生したらVerification / Harness Patternsから適切な技術を選ぶ。
5. Referencesの原典と最新ドキュメントを確認し、実験に取り入れる。

全資料をAgentの毎回のコンテキストに入れない。必要な箇所だけ参照する。実際のプロダクト仕様は [Product / MVP](../product.md)、実験方針は [Engineering Experiments](../experiments.md) を優先する。

## 原則

導入自体を目的にしない。まず動作する縦断的な業務フローを作り、独立した検証と最低限の安全性を確保する。そのうえで、発生した問題に対し各プラクティスの効果を実測する。実験済みの結果は別途 experiments/ に蓄積する予定。
