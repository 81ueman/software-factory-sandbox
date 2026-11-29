# Verification Engineering — 品質保証の設計

参考資料。実際に採用するテストや合否条件はプロダクト仕様・個々のタスクで決める。以下のコードやYAMLは説明用であり、実装済みコードではない。

## 1. Test Oracle Problem

実行した結果が正しいとどう判断するのか。テストが多数あっても、誤った期待値なら欠陥を見逃す。AIに実装とテストを同時に書かせる場合、両方が同じ仕様誤解を共有する可能性がある。

| Oracle | 正解の根拠 | ERP例 |
| --- | --- | --- |
| Example | 合意済み入出力 | 100円×3個=300円 |
| Property | 常に成立する性質 | 在庫は負数にならない |
| Model | 抽象状態機械 | 承認前に発注不可 |
| Reference | 独立参照実装・旧実装 | 在庫台帳と参照モデルの一致 |
| Contract | 相互の約束 | 会計APIのエラー・再送 |
| Statistical | 分布・閾値 | レイテンシ、処理量 |
| Human | 業務上の妥当性 | 操作フロー、UX |

LLM-as-a-judgeは有用だが、推論による判定であり、決定論的検証や独立した証拠を置き換えない。

## 2. テスト技術を目的で選ぶ

| 技術 | 目的 | ツール例 |
| --- | --- | --- |
| Unit | 個別のロジック | Vitest / pytest |
| Integration | 実DBや依存の相互作用 | Testcontainers |
| Acceptance / E2E | 業務フローとUI | Playwright / Cucumber |
| Property-Based | 多数の入力で性質を確認 | fast-check / Hypothesis |
| Model-Based | 操作列と状態遷移 | fast-check commands / Hypothesis stateful |
| Differential | 参照実装・旧実装との比較 | 独自比較Harness |
| Metamorphic | 入力変換前後の関係 | fast-check |
| Mutation | テストが欠陥を検出できるか | Stryker / PIT / mutmut |
| Contract | 外部APIの約束 | Pact / Schemathesis |
| Exploratory | 未知の問題探索 | Browser Agent + Playwright |
| Fault Injection | 部分障害・タイムアウト | Toxiproxy / 独自障害Stub |
| Formal | モデルの不変条件 | TLA+ / Alloy / Dafny |
| Simulation | 障害・並行処理の組合せ | 仮想時計、Seed付きモデル |

UnitとPropertyは排他的ではない。Property-Based Testingはテストケース生成手法であり、UnitやIntegrationでも使える。形式検証も、モデルや仮定の範囲外を保証しない。

## 3. ERPの検証カタログ（例）

| ID | 性質 | 検証方法 |
| --- | --- | --- |
| AUTH-01 | 別テナントのデータを読めない・変更できない | APIとDB統合、権限マトリクス |
| PO-01 | 未承認申請から発注不可 | 状態遷移テスト |
| PO-02 | 同一申請に重複発注不可 | DB一意制約、並行実行 |
| REC-01 | 納品累計が発注数を超えない | Property、並行実行 |
| REC-02 | 同一納品IDの再送で在庫は増えない | Idempotency、Integration |
| INV-01 | 在庫移動で全倉庫合計は不変 | Property、台帳照合 |
| BUD-01 | 予算=利用可能+予約+消費 | Property |
| BUD-02 | 許可なしに予算超過しない | 競合実行、DB制約 |
| BILL-01 | 同一請求に重複支払い不可 | Contract、再送テスト |
| AUD-01 | 主要操作の監査履歴が残る | Integration |

返品、負在庫、予算超過の例外などは仕様確定が必要。ここでの性質を無条件に全ドメインへ適用しない。

## 4. Worked example: 分割納品と在庫

初期仕様案：発注数100、納品60+40は許可、60+50は拒否。同じ納品IDの再送は一回として扱い、同じIDで異なる数量が届けば競合エラーとする。

```text
Given: 発注 PO-1、数量100、受領0
When:  receipt R-1、数量60
Then:  受領累計60、在庫増分60
When:  receipt R-1、数量60を再送
Then:  受領累計60、在庫増分60のまま
When:  receipt R-2、数量50
Then:  拒否、在庫は不変
When:  receipt R-3、数量40
Then:  受領累計100、完納、在庫増分100
```

データベースでは納品IDの一意性、受領数量更新と在庫台帳記録の原子性を検証する。チェックしてから書き込むだけでは並行処理で競合する可能性がある。

### Property-Based Testingの例（TypeScript / fast-check）

以下は実行可能なテスト構造のイメージ。実際のSUTへの接続は未実装。

```ts
import fc from "fast-check";
import { expect, test } from "vitest";

// receipt APIの薄いアダプタを実装時に用意する想定
// createOrder(qty) -> order
// order.receive(id, qty) -> void
// order.received -> number

test("同一納品を再送しても累計が増えない", () => {
  fc.assert(
    fc.property(fc.integer({ min: 1, max: 1000 }), (qty) => {
      const order = createOrder(qty);
      order.receive("receipt-1", qty);
      order.receive("receipt-1", qty);
      expect(order.received).toBe(qty);
    })
  );
});
```

ここで createOrder は将来のSUTアダプタであり、このコード単独では動かない。DB/APIに対してはasyncProperty、テストごとの隔離・初期化、失敗Seedの保存を検討する。

### 参照モデル（Shadow Oracle）

```text
state = { ordered: 100, receipts: map(), received: 0 }

receive(id, qty):
  if qty <= 0: reject
  if id already exists:
    if receipts[id] == qty: return unchanged
    else: reject conflict
  if received + qty > ordered: reject
  receipts[id] = qty
  received += qty
```

参照モデルは本番実装の複製ではなく、意図的に単純な独立モデル。ランダムな操作列をモデルとSUTに適用し、各操作の成功/拒否・累計・台帳を比較する。テナント、取消、並行処理は仕様追加に合わせて拡張する。

### Mutation-Guided Testing

| 意図的な欠陥 | 期待する検出器 |
| --- | --- |
| 重複IDチェックを削除 | 再送テスト |
| 超過判定を無効化 | Property / 境界値 |
| 在庫書き込みを削除 | 台帳照合 |
| テナント条件を削除 | 認可テスト |
| トランザクションを分離 | 部分障害・競合テスト |

元のコードでPASSし、欠陥入り実装でFAILすることを確認する。Mutation scoreは等価mutantや検出対象に依存するので、品質の完全な証明ではない。

### Metamorphic Testing

同じ購買明細の順序を並べ替えても総額が変わらない（丸め規則を同一とする）。同一の有効な納品イベント集合を順不同で処理しても累計が同じ（順序に依存しない仕様の場合）。このように期待値を手計算できない場合も関係を検証できる。

## 5. 検証の5つの独立性

1. Context：実装Agentの思い込みを引き継がない。
2. Specification：期待値は合意済みの仕様から得る。
3. Execution：別プロセス・CIで実行し、自己申告を信じない。
4. Permission：最終ゲート、テスト、結果を実装Agentが無断で書き換えられない。
5. Decision：最終承認は独立したポリシーまたは担当者。

別のLLMセッションを用意するだけでは不十分。公開リポジトリ内のテストは秘密のholdoutにはならない。非公開の評価器が必要なら別のアクセス制御された環境に置く。CIは未信頼PRコードを秘密情報や強い権限から隔離する。

## 6. 外部依存 / Digital Twin

架空会計サービスを作成し、請求登録、タイムアウト、重複Webhook、順序逆転、成功後の応答消失、部分障害を再現する。決済は模擬であり実際の金銭を動かさない。

Twinは本物の外部サービスと同一とは限らない。契約（スキーマ、エラー、idempotency、有効期限）を明示し、将来実サービスを使う場合は別途Sandbox・Contract Testで差異を確認する。

## 7. 探索的テストAgent

1. 仕様をもとに高リスクな探索テーマを選ぶ。
2. 使い捨てのテナント・DB・ブラウザセッションで操作する。
3. 操作列、スクリーンショット、API応答、ログを記録する。
4. 画面上の異常をログ・状態・仕様で裏付ける。
5. 再現性のある欠陥をIssue化し、固定の回帰テストへ変換する。

例：承認画面を2タブで開き、片方で却下後にもう片方から承認。古い画面の操作が正しく拒否されるか。

## 8. 検証の限界

- テスト合格は、テストした条件における証拠。
- 仕様自体が誤っていれば、正しい実装でも利用者の要求を満たさない（Validation）。
- 検証済みコミットと実際のArtifactを紐づける。
- 本番相当の設定、データ移行、監視、復旧、残存リスクまで含めて承認する。

## 原典

[Meta ACH](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/) / [Meta JiTTesting](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/) / [StrongDM](https://factory.strongdm.ai/) / [Datadog](https://www.datadoghq.com/blog/ai/harness-first-agents/) / [LayerX 探索的テスト](https://tech.layerx.co.jp/entry/haro-et-agent) / [Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html)
