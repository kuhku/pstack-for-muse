# 原則の台帳（v0.1）

上流の原則は本文を無改変で `../upstream/skills/principle-*/SKILL.md` に置く（6本、合計 4,834 バイト）。プレイブック overlay 側に完了条件を重ねる二層構成。**引用規則**: 判断に効いた原則を名指ししてよいのは、その run で本文を読んだものだけ（上流 SKILL.md:15）。

## 採用（6本）

| 原則 | 本文 | 要旨（1行） | 使う場所 |
| --- | --- | --- | --- |
| laziness-protocol | `../upstream/skills/principle-laziness-protocol/SKILL.md` | 同じ判断は1か所にまとめ、問題を解く最小の diff にする | bug-fix step 3、opening-a-pr |
| prove-it-works | `../upstream/skills/principle-prove-it-works/SKILL.md` | 完了の前に代理指標でなく実物（実行・実際の値・diff）で確かめる | bug-fix step 4、session-pickup step 5、investigation |
| fix-root-causes | `../upstream/skills/principle-fix-root-causes/SKILL.md` | 症状が出た場所でなく最初に誤った場所を直す。ガードは正当な状態を扱うときだけ修正になる | bug-fix step 1-3 |
| sequence-verifiable-units | `../upstream/skills/principle-sequence-verifiable-units/SKILL.md` | 確認で終わる小さな単位に分け、失敗するテスト→修正の順で積む | bug-fix step 5、opening-a-pr |
| make-operations-idempotent | `../upstream/skills/principle-make-operations-idempotent/SKILL.md` | 何度・どこで止まっても同じ終状態に収束させる。一時ファイル→rename | run.md チェックポイント、session-pickup、pause-safely |
| guard-the-context-window | `../upstream/skills/principle-guard-the-context-window/SKILL.md` | 大きな出力や長いファイルは subagent に回し、本線には要約だけ残す | investigation step 1、session-pickup step 1 |

guard-the-context-window の本文は1項目だけと薄いため、上流 description（"Route bulk to subagents; keep summaries in the main thread, not raw payloads."）で補って読む。補った箇所は `../divergences.md` に記録。

## 不採用（18本）

v0.1 の範囲は design §3 で上の6本に確定した。理由の区分：**範囲外**＝v0.1 のプレイブック（investigation / bug-fix / 薄い3本）で発火場面がほぼない、**v0.2 候補**＝feature・refactoring 等を入れるときに再検討、**再定義**＝Muse のゲートと衝突。

| 原則 | 区分 | 理由 |
| --- | --- | --- |
| never-block-on-the-human | 再定義 | 上流本文は「戻せる作業は聞かずに進め」だが、送信等は確認側に置いており、上流 SKILL.md:76（外部への行動も聞かずに進め）と内部で矛盾する。Muse では「ゲートを迂回せず、判断はダイジェストに積んで独立作業だけ続ける」と再定義し、本文は採らない（`../muse-adapter.md` §2） |
| attack-the-premise | v0.2 候補 | 同じ前提の修正が2回失敗した場面向け。v0.1 では bug-fix step 2 の仮説否定で代替 |
| foundational-thinking | v0.2 候補 | 新規ロジックの型設計向け。feature で再検討 |
| redesign-from-first-principles | v0.2 候補 | 既存設計への要件統合向け。feature で再検討 |
| subtract-before-you-add | v0.2 候補 | refactoring・追加の順序向け |
| minimize-reader-load | v0.2 候補 | コード形状のレビュー向け。Codex レビュー観点側で扱う |
| outcome-oriented-execution | 範囲外 | 計画的な移行・書き換え向け |
| experience-first | 範囲外 | 製品・UX の判断は本人の領分 |
| exhaust-the-design-space | 範囲外 | 2-3案の試作比較は arena 相当で v0.2 以降 |
| build-the-lever | v0.2 候補 | 道具づくり。bug-fix の再現スクリプトで部分的に満たす |
| model-the-domain | v0.2 候補 | 状態の多いロジックの設計向け |
| boundary-discipline | v0.2 候補 | 検証・エラー処理の配線向け |
| type-system-discipline | 範囲外 | 型設計向け。repo ごとの規約が優先 |
| migrate-callers-then-delete-legacy-apis | 範囲外 | API 移行向け |
| separate-before-serializing-shared-state | 範囲外 | 並行書き込み向け。v0.1 は並行実装をしない |
| test-behavior-not-implementation | v0.2 候補 | テストの書き方。bug-fix で有用だが v0.1 の読み込み量を優先 |
| explain-the-number | 範囲外 | 測定値の扱い。perf は v0.1 対象外 |
| encode-lessons-in-structure | 範囲外 | 教訓の構造化。gate 語彙 lint（design §4）で部分的に実現 |
