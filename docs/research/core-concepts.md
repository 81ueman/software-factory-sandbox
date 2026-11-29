# Software Factory — コア概念と設計原則

2026-11-29 までの調査をもとにした参考資料。公式標準ではなく、本プロジェクトのための横断的な整理。実装上の必須要件ではない。

## 1. 何を作るのか

Software Factory は、要求から検証済みの変更を継続的に生み出す生産システム。Coding Agentは交換可能な実行主体であり、長期的に蓄積する資産は仕様・ドメイン知識・検証器・制約・実行環境・評価データである。

- Agent Runtime（狭義のHarness）：モデル呼び出し、ツール実行、セッション、コンテキスト圧縮、停止条件。
- Project Harness（広義）：対象リポジトリでAgentが理解・実装・検証・修正できる環境。
- Factory：複数タスクの受付、実行、独立検証、承認、リリース、継続改善を含む全体。

Claude + dsh は実行手段として利用するが、その具体的な機能や構成を本資料では仮定しない。

## 2. 8つのコア概念

| 原理 | 解決する問題 | 実装手段 | ERPでの具体例 |
| --- | --- | --- | --- |
| Intent | 何を作るか | 仕様、例、不変条件、変更差分 | 10万円以上は部門長承認 |
| Verifiability | 正しさをどう知るか | Oracle、独立CI、Property/Model Test | 発注数量を超えて納品できない |
| Legibility | 構造・意味・状態・理由をどう知るか | ADR、Skills、型、ログ、依存グラフ | 発注、納品、在庫の責務を区別 |
| Controllability | 行動と影響をどう限定するか | Sandbox、IAM、静的解析、Policy | Agentが最終検証や本番権限を変更できない |
| Closed-loop | 失敗からどう修正するか | 実行、観測、再現、再試行 | 失敗した操作列と期待値を返す |
| Composability | 複雑な仕事をどう分割・統合するか | Work contract、状態機械、DAG | 仕様→実装→独立検証→統合 |
| Assurance | 受け入れてよいとどう判断するか | Evidence、リスク、承認、来歴 | 請求変更のテスト・監査・移行計画 |
| Adaptation | 開発システムをどう改善するか | Eval、回帰テスト、失敗分析 | 二重計上の不具合を恒久的な検証へ |

## 3. 閉ループとして理解する

```mermaid
flowchart TD
  I[Intent / Specification] --> A[Agent execution]
  C[Context / Tools / Constraints] --> A
  A --> V[Verifier]
  V -->|Failure and evidence| A
  V -->|Pass| G[Independent admission]
  G --> D[Delivery]
  D --> O[Production observation]
  O --> E[Evaluation and learning]
  E --> I
  E --> C
```

内側はEdit → Test → Fix。中間はDeploy → Observe → Repair。外側はTrace → Eval → Harness改善。それぞれ権限、予算、停止条件、時間軸が異なる。

ThoughtworksのGuides/Sensors、OpenAIのHarness Engineering、StripeのBlueprintなどはこの構造を別々の側面から具体化している。

## 4. 意図を外部化する

仕様は長いMarkdownを書くことではない。実行主体が変わっても同じ成果を目指せること。

- 新機能：要求とAcceptance Criteria。
- 既存機能変更：変更する振る舞い、維持する振る舞い、対象外を区別する。
- 移行：旧実装を参照Oracleにする。ただし既存バグを仕様として固定しない。
- 業務ルール：不変条件、事前条件、事後条件、状態モデルを用いる。
- 外部連携：API契約とエラー・再送・タイムアウトの意味を定義する。

例：購買承認の仕様変更。

```yaml
objective: 高額購買の誤承認を防ぐ
expected_changes:
  - 100000円以上には部門長承認も要求する
preserved_behaviors:
  - 100000円未満の既存承認経路
  - テナント分離
  - 操作監査ログ
non_goals:
  - 承認UIの全面刷新
open_questions:
  - 金額は税込か税抜か
  - 変更前に提出済みの申請に新ルールを適用するか
```

曖昧さを推測で確定しない。合意済みルールと未決事項を区別する。検証の詳細は [verification.md](verification.md)。

## 5. Contextと理解可能性

| 種類 | 例 | 適した格納場所 |
| --- | --- | --- |
| Static | 業務用語、設計判断 | docs、ADR |
| Dynamic | CI、デプロイ、障害 | CLI、API、MCP |
| Structural | 型、参照、依存関係 | LSP、AST、依存グラフ |
| Episodic | 過去の判断、失敗、進捗 | 実験記録、Issue、引き継ぎ |

AGENTS.md / CLAUDE.mdは小さな入口にする。コードだけで判明するディレクトリ一覧を重複記載するより、非自明な業務知識や再現コマンドを優先する。現在の構造（descriptive）と目標の規約（prescriptive）を分ける。例外が残るなら明記し、既存違反をbaselineにして新規違反を止める。

人間の理解も重要。生成コード量が増えて認知負債が増える場合、モジュールの単純化、設計判断の記録、コードのウォークスルーで対応する。

## 6. 制御の強さ

| レベル | 実現方法 | 限界 |
| --- | --- | --- |
| Guidance | プロンプト、Skills、例 | 違反する可能性 |
| Detection | Lint、テスト、レビュー | 検出後の処理が必要 |
| Enforcement | CI gate、Policy、Branch protection | ゲートの権限保護が必要 |
| Isolation | Sandbox、ネットワーク制限、最小権限 | 隔離の強さは実装依存 |

禁止事項をすべて自然言語にする必要はない。機械で判定できる設計制約は機械で強制する。Git worktreeは作業ツリーの分離であり、セキュリティ境界ではない。

## 7. 非決定的処理と決定論的処理

LLMには要求の意味理解、設計候補、未知のエラー分析を任せる。環境作成、型検査、テスト実行、権限判定、成果物の署名などは通常のプログラムで扱う。

作業単位は目標、入力のバージョン、変更範囲、合格条件、予算、成果物の契約を持つ。並列化は独立した作業だけに適用し、最後に統合検証する。

## 8. 概念の学習順と導入順

学習：Intent/Oracle → Verification → Context/Runtime → Feedback/Constraints → Workflow → Assurance → Eval。

導入：再現環境・安全性・独立合否判定を先に確保し、実際の失敗に応じて仕様、Skills、検証技術、非同期実行を足す。重要性の順位と導入順は一致しない。

### 成熟度の目安

0. AI支援：人間が操作する。
1. Agent-ready：Agentが自力で起動・検証できる。
2. Verified：仕様・独立検証・制約がある。
3. Orchestrated：非同期でタスクを実行・再開できる。
4. Risk-based：限定領域で証拠に基づく自律承認。
5. Adaptive：Evalと失敗分析による基盤改善。

すべてのチームがLevel 5や人間レビュー廃止を目指す必要はない。

## 9. 原典

- [Thoughtworks: Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [StrongDM: Software Factory](https://factory.strongdm.ai/)
- [Stripe: Minions Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
- [Simon Willison: Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- [Anthropic: Effective context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

関連： [企業事例](case-studies.md) / [実装パターン](harness-patterns.md) / [実験カタログ](erp-labs.md)
