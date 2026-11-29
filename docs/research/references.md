# 参考文献・OSS・学習順序

2026-11-29 時点までに本プロジェクトの構想段階で調査した資料の整理。主な原典は今回の資料化でも一部再確認したが、すべてのリンク、動画、OSSのバージョンや動作を再検証したわけではない。採用判断時には最新のドキュメント・ライセンス・保守状況を確認する。

## 1. 優先リーディングリスト

### 基本原理・検証

1. [Thoughtworks — Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)：Feedforward、Feedback、Guides、Sensors、制御ループ。
2. [StrongDM — Software Factory](https://factory.strongdm.ai/) / [Techniques](https://factory.strongdm.ai/techniques)：仕様、Scenario、独立した検証、Digital Twin。
3. [Datadog — Closing the verification loop](https://www.datadoghq.com/blog/ai/harness-first-agents/)：参照モデル、観測性、シミュレーション。
4. [Meta — ACH](https://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)：Mutation-Guided Test Generation。
5. [Meta — JiTTesting](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)：変更ごとの実行可能な欠陥証拠。
6. [LayerX — 品質の言語化](https://tech.layerx.co.jp/entry/articulatin_quality)：QA知識の再利用。
7. [Spotify — Feedback loops](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3)：Verifierと修正ループ。
8. [Stripe — Integration Evals](https://stripe.dev/blog/stripe-integration-evals-methodology)：現実の要件を使った厳格な合否判定。
9. [Shopify — App rebuild](https://shopify.engineering/shopify-app-rebuild)：旧アプリを参照仕様として利用。
10. [Deterministic Simulation Testing](https://martinfowler.com/articles/deterministic-simulation-testing.html)：障害の再現性。

### 実行基盤・Context・Workflow

11. [OpenAI — Harness engineering](https://openai.com/index/harness-engineering/)：Agent向けコード構造・設計制約・観測性。
12. [Stripe — Minions Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) / [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)：決定論的工程とAgentの合成。
13. [LayerX — haro](https://tech.layerx.co.jp/entry/why-we-built-our-background-agent) / [登壇資料](https://speakerdeck.com/layerx/built-our-own-background-agent-at-layerx-number-aidevex-findy)：社内Background Agent。
14. [LayerX — 探索的テスト](https://tech.layerx.co.jp/entry/haro-et-agent)：シナリオ、ブラウザ操作、裏付け。
15. [LayerX — haro in haro](https://tech.layerx.co.jp/entry/haro-in-haro)：基盤自体の開発・検証。
16. [Anthropic — Context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)：必要なContextの選択、長期実行。
17. [Meta — Mapping Tribal Knowledge](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/)：コードから分かりにくい知識。
18. [Meta — Thin Orchestrator](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/)：決定論的制御と専門推論の分離。
19. [OpenAI — Symphony SPEC](https://github.com/openai/symphony/blob/main/SPEC.md)：Issue駆動、再試行、Workspace。
20. [Google — Software Factory Codelab（日本語）](https://codelabs.developers.google.com/codelabs/software-factory-end-to-end?hl=ja)：実装とQAの分離を含む構築例。

### 信頼・継続改善

21. [GitHub — Safe Outputs](https://github.github.com/gh-aw/reference/safe-outputs/)：提案と実行の権限分離。
22. [OWASP — Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)：Agentのセキュリティリスク。
23. [Cloudflare — Engineering Standards](https://blog.cloudflare.com/engineering-standards-enforcement/)：共通設計基準。
24. [DoorDash — AI Reviewer](https://careersatdoordash.com/blog/how-we-learned-to-trust-our-ai-code-reviewer-at-doordash/)：既知欠陥による評価。
25. [Anthropic — Demystifying evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)：Agent評価。
26. [LayerX — アラート対応ループ](https://tech.layerx.co.jp/entry/haro-alert-loop)：運用から知識へ。
27. [Simon Willison — Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)：実践パターン。

## 2. OSS・仕様・標準のカタログ

同じ種類のAgentを多数試すより、異なる技術層の代表例を理解する。以下はOSS、公開仕様、商用サービスを含む候補であり、すべてが完全なOSSという意味ではない。

| 分類 | 参考ツール・仕様 | 学ぶこと |
| --- | --- | --- |
| Specification | [Spec Kit](https://github.com/github/spec-kit), [OpenSpec](https://github.com/Fission-AI/OpenSpec), [Kiro specs](https://kiro.dev/docs/specs/), [Cucumber](https://cucumber.io/) | 要求、変更差分、受け入れ条件 |
| Context | [AGENTS.md](https://agents.md/), [Agent Skills](https://agentskills.io/), [MCP](https://modelcontextprotocol.io/), [LSP](https://microsoft.github.io/language-server-protocol/), [Tree-sitter](https://tree-sitter.github.io/tree-sitter/), [ADR](https://adr.github.io/) | Progressive disclosure、構造・知識 |
| Runtime | [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent), [Pi](https://github.com/badlogic/pi-mono), [OpenCode](https://github.com/anomalyco/opencode), [Codex](https://github.com/openai/codex), [goose](https://github.com/block/goose) | Agent Loop、Tools、Session |
| Agent SDK | [OpenHands SDK](https://github.com/OpenHands/software-agent-sdk), [Deep Agents](https://github.com/langchain-ai/deepagents) | Workspace、ツール、Subagent |
| Factory | [Open SWE](https://github.com/langchain-ai/open-swe), [Symphony](https://github.com/openai/symphony), [gh-aw](https://github.com/github/gh-aw), [Roast](https://github.com/Shopify/roast), [Omnigent](https://github.com/omnigent-ai/omnigent) | Background Agent、制御層 |
| Workflow | [Temporal](https://github.com/temporalio/temporal), [LangGraph](https://github.com/langchain-ai/langgraph), [Argo Workflows](https://argoproj.github.io/workflows/), [Gas City](https://github.com/gastownhall/gascity) | Durable execution、状態、並列 |
| Sandbox | [gVisor](https://gvisor.dev/), [Firecracker](https://firecracker-microvm.github.io/), [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox), [E2B](https://e2b.dev/), [Daytona](https://www.daytona.io/) | 隔離とライフサイクル |
| Test | [Vitest](https://vitest.dev/), [Testcontainers](https://testcontainers.com/), [Playwright](https://playwright.dev/) | Unit、Integration、E2E |
| Property / Model | [fast-check](https://fast-check.dev/), [Hypothesis](https://hypothesis.readthedocs.io/), [QuickCheck](https://hackage.haskell.org/package/QuickCheck), [jqwik](https://jqwik.net/) | 不変条件、ランダム入力、縮小 |
| Mutation | [Stryker](https://stryker-mutator.io/), [PIT](https://pitest.org/), [mutmut](https://github.com/boxed/mutmut) | テスト自体の欠陥検出能力 |
| Contract | [Pact](https://pact.io/), [Schemathesis](https://schemathesis.readthedocs.io/), [Buf](https://buf.build/) | API互換性、スキーマ、契約 |
| Architecture | [ArchUnit](https://www.archunit.org/), [dependency-cruiser](https://github.com/sverweij/dependency-cruiser), [Import Linter](https://github.com/seddonym/import-linter), [Semgrep](https://semgrep.dev/), [ast-grep](https://ast-grep.github.io/) | 設計制約、AST、静的解析 |
| Migration | [OpenRewrite](https://github.com/openrewrite/rewrite) | 決定論的なコード変換 |
| Formal methods | [TLA+](https://lamport.azurewebsites.net/tla/tla.html), [Alloy](https://alloytools.org/), [Dafny](https://dafny.org/), [Lean](https://lean-lang.org/) | 状態・モデル検査・証明 |
| Simulation | [FoundationDB](https://github.com/apple/foundationdb), [TigerBeetle](https://github.com/tigerbeetle/tigerbeetle), [Jepsen](https://jepsen.io/), [Antithesis](https://antithesis.com/docs/introduction/welcome/), [Toxiproxy](https://github.com/Shopify/toxiproxy) | 並行処理、障害、再現性（製品・参考実装を含む） |
| Policy | [OPA](https://www.openpolicyagent.org/), [Cedar](https://www.cedarpolicy.com/), [Kyverno](https://kyverno.io/) | Policy as Code |
| Provenance | [SLSA](https://slsa.dev/), [in-toto](https://in-toto.io/), [Sigstore](https://www.sigstore.dev/), [CycloneDX](https://cyclonedx.org/), [SPDX](https://spdx.dev/) | 来歴、署名、SBOM |
| Delivery | [Bazel](https://bazel.build/), [Argo CD](https://argo-cd.readthedocs.io/), [Argo Rollouts](https://argoproj.github.io/rollouts/), [OpenFeature](https://openfeature.dev/) | 再現Build、Canary、Feature Flag |
| Observability | [OpenTelemetry](https://opentelemetry.io/), [Prometheus](https://prometheus.io/), [Phoenix](https://github.com/Arize-ai/phoenix) | Trace、Metrics、Log、Eval |
| Eval | [SWE-bench](https://www.swebench.com/), [Terminal-Bench](https://www.tbench.ai/), [Harbor](https://github.com/harbor-framework/harbor), [Inspect AI](https://inspect.aisi.org.uk/), [promptfoo](https://github.com/promptfoo/promptfoo) | 固定タスク、独立評価、比較 |
| Platform | [Backstage](https://backstage.io/) | サービスカタログ、Golden Path |

最初の優先候補：fast-check、Playwright、Testcontainers、Stryker、dependency-cruiser。実際のスタックに合わせて選択する。Agent本体はClaude + dshを使う前提で、代替Runtimeの比較は必須ではない。

## 3. 学術研究・評価上の注意

- [Evaluating AGENTS.md (arXiv:2602.11988)](https://arxiv.org/abs/2602.11988)：Contextファイルの追加が必ず成功率を改善するわけではなく、余分な費用を生む可能性がある。
- [Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents (arXiv:2609.00006)](https://arxiv.org/abs/2609.00006)：Coding Harnessのソースコード比較。
- [Harness Design (arXiv:2609.20804)](https://arxiv.org/abs/2609.20804)：構成要素の効果はモデルや条件に依存する。
- [Toward Evidence-Based Agentic Software Engineering (arXiv:2610.35348)](https://arxiv.org/abs/2610.35348)：モデル・Harnessのバージョンや比較条件の記録が重要。
- [Does the Agent's Map Match the Territory? (arXiv:2611.29916)](https://arxiv.org/abs/2611.29916)：Agent向けContextと実コードの整合性。
- [METR](https://metr.org/)：AI開発ツールの効果について統制実験とその限界を参照する。
- [DORA](https://dora.dev/)：コード量ではなく、デリバリー能力・安定性・組織の成果を考える。
- [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar)：技術採用の成熟度や認知負債などの論点。

arXivの資料には未査読のプレプリントが含まれる。結果を一般化せず、実験条件・対象タスク・評価器を確認すること。企業ブログのPR数や速度は、品質や費用まで同等に改善した証明ではない。

## 4. カンファレンス・国内事例を追う

- [Red Hat Labs connpass: Software Factory関連イベント](https://redhat-labs.connpass.com/event/413557/)：当初の調査のきっかけ。2026-11-29時点では翌日の開催予定であり、登壇内容そのものを確認した記録ではない。
- [CloudNative Days Winter 2026: Agentic Software Factory](https://event.cloudnativedays.jp/cndw2026/talks/3269)：Platform Engineeringとの接続。
- [QCon SF 2026: Software Factory at Uber](https://qconsf.com/presentation/nov2026/running-software-factory-efficiently-uber-scale-holding-agent-spend-steady)：経済性。
- [QCon SF 2026: Beyond the Model](https://qconsf.com/presentation/nov2026/beyond-model-engineering-agent-harness-autonomous-software-delivery)：Harness設計。
- [LayerX 技術ブログ](https://tech.layerx.co.jp/)：haro、QA、DevEx、Platform Engineering。
- [DeNA 技術ブログ](https://engineering.dena.com/blog/)：AI駆動開発とContext。
- 追跡テーマ：AI Engineer World's Fair、GitHub Universe、JaSST、ICST、SRE NEXT、DevelopersIO、FSE。

カンファレンスは公開概要中心の調査であり、すべての登壇動画の精査は未実施。

## 5. 学び方

記事を読んだら、次の問いに答えてから導入する。

- 何の失敗を解決する技術か。
- 前提となる環境・権限・仕様は何か。
- どのような独立した証拠で効果を示しているか。
- 自分のERPのどのタスクで再現可能か。
- 最小構成は何か。不要なら何を導入しないか。
- 実験の結果、何を仕様・テスト・制約・Skillsとして残すか。

関連： [企業事例](case-studies.md) / [ERP実験カタログ](erp-labs.md)。
