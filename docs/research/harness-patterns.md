# Harness / Factory Engineering — 実装パターン集

参考設計。ここに記載する仕組みを初期段階ですべて実装する必要はない。Claude + dsh の実際の機能や制約を確認してから適用する。

## 1. まずリポジトリをAgent-readyにする

人間もAgentも同じ方法で環境構築・実行・検証できることを目指す。

| コマンド案 | 責務 |
| --- | --- |
| make bootstrap | 固定依存関係のインストールと環境準備 |
| make dev | DB・API・UIを起動 |
| make seed | 再現可能な架空データの投入 |
| make verify-fast | 型検査、lint、対象テスト |
| make verify | 統合テスト、E2E、設計制約 |
| make reset | 実験用環境の初期化（明示的な対象指定） |

これらの名前は例であり、pnpm scripts等でもよい。重要なのは入口が少なく、失敗が明確で、秘密情報や外部環境なしで動くこと。開始時点の依存・DB・seed・設定を再現できるようにする。

### Repository構成案（必要になったものだけ追加）

```text
apps/web/
apps/api/
packages/
docs/domain/
docs/specifications/
docs/decisions/
docs/research/      # 参考資料（必須規約ではない）
factory/skills/
factory/workflows/
factory/verifiers/
factory/policies/
evals/
experiments/
```

CLAUDE.md等は短く保ち、詳細は必要に応じて読ませる。現在の規約と参考資料は区別する。

## 2. Agent実行と状態管理

狭義のHarnessは、モデル呼び出し、tool dispatch、context、権限、セッション、予算、終了条件を担当する。

```text
while budget remains:
  ask model with current task context
  validate tool request against policy
  execute permitted tool in isolated workspace
  record observation and trace
  if model proposes completion:
    run verifier
    if accepted: return artifact and evidence
    if retryable: give actionable feedback
    else: escalate
persist state
```

これは説明用疑似コード。実際にはキャンセル・例外・再起動・タイムアウト・競合・ストリーミングが必要になる。既存Agentが提供する機能を再実装する必要はない。

### Work Contract

```yaml
task_id: PO-014
base_commit: abc123
objective: 同じ納品要求を再送しても在庫が二重計上されない
spec_version: v1
scope:
  - procurement
  - inventory
non_goals:
  - 認証方式の変更
acceptance:
  - 同一納品IDかつ同一内容なら結果は変わらない
  - 同一IDで異なる内容なら競合エラー
limits:
  max_attempts: 3
  max_runtime_minutes: 30
deliverables:
  - patch
  - test_results
  - residual_risks
```

実際の時間・回数・範囲は個別タスクで決定する。

### Workspaceの隔離

Git worktreeは同時作業を分離するだけで、セキュリティ隔離ではない。Agentごとに独立DB、作業ディレクトリ、ポート、テストデータを用意し、認証情報・ネットワーク・CPU・メモリ・実行時間を制限する。外部から取得したIssue、PR、ログ、Web、MCPの文章は信頼済みの命令として扱わない。

選択肢：Docker、gVisor、Firecracker、Kubernetes Agent Sandbox、E2B、Daytona。必要な強度を脅威モデルに合わせる。コンテナだけで安全とみなさない。

## 3. フィードバックの階層

| 段階 | フィードバック |
| --- | --- |
| 編集直後 | 型エラー、Lint、AST、LSP |
| 小さな変更 | Unit、対象Integration |
| タスク終了 | 独立CI、全体Integration、E2E |
| 高リスク変更 | Mutation、負荷、Fault Injection、探索 |
| リリース後 | SLO、エラー率、業務不変条件、Canary |

すべての重い検証を毎回実施しない。短い内側ループと独立した最終ゲートを分離する。

```json
{
  "status": "failed",
  "category": "behavior",
  "requirement": "REC-02",
  "expected": "received quantity = 60",
  "actual": "received quantity = 120",
  "reproduction": "receipt R1 twice",
  "rerun": "make verify-receipts",
  "retryable": true
}
```

CIログをそのまま渡すより、原因・期待値・実測・再現方法を返す。環境障害は再構築、仕様矛盾は人間へ、予算超過は停止。全部をLLM再試行にしない。

## 4. Architecture Fitness Function

設計規約を機械で検証する。初期案のModular Monolithでは、各業務モジュールの責務と依存方向を明確にする。

| ルール候補 | 強制手段 |
| --- | --- |
| DomainからInfrastructureへの直接依存を禁止 | dependency-cruiser / Import Linter |
| 循環依存を禁止 | 依存グラフ |
| 他モジュールの内部実装へ直接アクセスしない | export境界 / Lint |
| APIの後方互換性 | OpenAPI差分 / Contract |
| テナント条件を省略しない | Integration / DB policy |
| 機密情報をログ出力しない | 静的解析・動的テスト |
| 監査ログを無断更新しない | DB権限・設計制約 |

ルール違反のメッセージには、修正方法や代替の公開インターフェースを記載する。意味的な設計判断は人間やAIレビューに残す。

## 5. Agentic Workflow

```mermaid
stateDiagram-v2
  [*] --> Queued
  Queued --> Provisioning
  Provisioning --> Implementing
  Implementing --> Verifying
  Verifying --> Implementing: retryable failure
  Verifying --> NeedsHuman: ambiguity or exhausted budget
  Verifying --> AwaitingApproval: pass
  AwaitingApproval --> Accepted: approved
  AwaitingApproval --> NeedsHuman: rejected
  NeedsHuman --> Queued: revised task
  Accepted --> [*]
```

オーケストレーターは永続的な状態、冪等性、lease、再試行、予算、同時実行数を管理する。LLMに状態遷移・権限・終了判定をすべて委ねない。

- Single loop：まず単体のAgentで十分。
- Sequential：仕様、実装、検証の成果物を明確に引き渡す。
- Evaluator/Optimizer：独立評価と予算内の修正。
- Fan-out/Fan-in：独立した変更を並列化し、最後に統合テスト。
- Router/Specialist：異なるドメインの知識が干渉する場合に分離。

Stripe Blueprint、Meta Thin Orchestrator、Shopify Roast、Symphonyが参考。Temporalなどは長時間実行・再開の必要性が生じてから検討する。

## 6. 信頼境界・承認・Delivery

Agentには最小限の権限を与える。読み取り・提案と、信頼された書き込み主体を分ける（GitHub Agentic WorkflowsのSafe Outputsが参考）。実装Agentが検証ポリシーや最終承認を変更できないようにする。公開リポジトリでの未信頼PR実行に秘密情報を渡さない。

### Evidence Package（架空の例）

```yaml
claim: 同一納品の再送で在庫が二重計上されない
artifact_commit: abc123
spec: REC-02/v1
evidence:
  - type: acceptance
    status: pass
    result_ref: ci/run-001
  - type: property
    status: pass
    result_ref: ci/run-002
  - type: concurrency
    status: not_run
residual_risks:
  - 並行処理の検証が未実施
decision: needs_review
```

証拠は実行基盤が生成し、対象コミット、検証環境、成果物digestと紐づける。Agentの文章だけでPASSにしない。署名やAttestationは来歴を保証するものであり、振る舞いの正しさそのものではない。

| リスク | 初期の扱い |
| --- | --- |
| 文書・限定的UI | 通常レビュー、後に限定自動承認の候補 |
| 一般的な業務機能 | 独立CIと人間レビュー |
| 金額・認可・DB移行 | 強い検証と専門的レビュー |
| 権限・本番制御・最終ゲート | 自動実行しない、別途明示承認 |

本プロジェクトの初期運用では自動マージ・本番自動デプロイなし。模擬環境でのみ実験する。リリースを扱う段階では、検証済みArtifactの再利用、Canary、Feature Flag、停止条件、監視、DB移行の復旧方針を設計する。

## 7. Factory自体の評価

同じ開始コミット・タスク・最終評価器で、モデル、Harness、Skills、環境のうち一つを変えて比較する。複数回実行し、失敗例も記録する。

記録対象：model/runtime/skills/policy/verifierの版、環境image、予算、成功、検証時間、人間介入、費用、残存リスク。

レビューAgentの評価では、既知の欠陥を含む評価セットでPrecision（正しい指摘 / 全指摘）とRecall（検出した欠陥 / 既知の欠陥）を測る。採用率だけでは見逃しが分からない。

Factoryの指標：検証済み変更数、初回合格率、人間介入率、流出欠陥率、変更障害率、手戻り、成功変更あたり総費用、Time to Confidence。最後は本プロジェクトでの提案指標で公式DORA指標ではない。

### 失敗を恒久対策へ変換する

| 原因 | 改善先 |
| --- | --- |
| 要求誤認 | 仕様・例 |
| 非自明な業務知識不足 | Context / Skill |
| 同じ設計違反 | Lint / Fitness Function |
| テストの見逃し | 回帰・Property・Mutation |
| 環境起因の失敗 | Runtime / Workspace |
| レビューの見逃し | Reviewer Eval |
| 本番相当でのみ発生 | Observability / Simulation |

Harness自身の改善も独立評価・レビュー対象とする。成功率を上げるために評価器を緩めない。

## 原典・関連資料

[Stripe Minions Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) / [OpenAI Symphony SPEC](https://github.com/openai/symphony/blob/main/SPEC.md) / [GitHub Safe Outputs](https://github.github.com/gh-aw/reference/safe-outputs/) / [Anthropic Agent Evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) / [OWASP Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/) / [SLSA](https://slsa.dev/) / [Argo Rollouts](https://argoproj.github.io/rollouts/)

関連： [コア概念](core-concepts.md) / [検証](verification.md) / [実験カタログ](erp-labs.md)。
