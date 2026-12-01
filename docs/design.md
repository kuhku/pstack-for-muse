# pstack-for-muse 設計（Phase 0 確定版）

確定: 2026-12-01、プロジェクトオーナー（kuhku）が D1〜D4 改訂版を承認。
経緯: Phase 0 設計ラウンド（Claude Code / Codex の独立提案をモコが統合）→ Phase 0.5 精査ラウンド（上流実ファイルと community port の監査）→ 改訂版を承認。
入力文書（relay 20261201-pstack-muse-design-01 / 20261201-pstack-muse-audit-01 の成果物）は本書に統合済み。

## 0. 骨格（確定事項）

1. **入口スキルは1個だけ**。上流の全スキルを custom skill 化しない（カタログ膨張と誤発火を避ける）。プレイブック・原則は配下の参照ファイルとして持つ。
2. **常時ONは採らない**。Issue 単位の opt-in で、ラン（run）の範囲だけ有効。上流自身も poteto-mode と原則を `disable-model-invocation: true`（明示起動専用）にしており、この選択と一致する。
3. **役割固定**：判断＝モコ（Muse）、実装＝Claude Code、独立レビュー＝Codex。著者は自分の成果をレビューしない（上流 shipping の「Only a verdict from an agent that did not write the code counts」と同旨）。レビュアー不在時は「待つ」で、セルフレビューで代替しない。
4. **API課金への黙ったフォールバックは設計上置かない**。モデルは preflight で実効値を確認し、指示値と観測値のズレは記録する。
5. **人間のゲート不変**：マージ・範囲変更・外部送信・本番書き込み・設定変更は自動化しない。autopilot 系は merge-ready で止める。
6. **上流は版＋commit SHA で pin**：対象は cursor/plugins の pstack **0.15.50 / 43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9**。パス台帳（upstream path → 対応先 → keep/translate/drop/deferred）で追従する。
7. **検証は実 Issue 1件の bug fix trial**（§4）。安全条件は全件必須、baseline と比較、証跡は repo の外（relay フォルダ）に置く。

## 1. 配布形態と正本の形（D2・D3、確定）

- 入口スキル名は **`pstack_mode`**（この環境の custom-skills 慣例である snake_case に揃える）。上流の生成器の名前規則（小文字＋ハイフン）には通らない点を divergences に記録する。
- **正本は「pin した上流原文 ＋ 手書きの `muse-adapter.md`（読み替え表）＋ overlay（完了条件・ゲート反転・skip 書式）」**。手書き翻訳を正本にしない。上流が Claude Code 対応で本文を訳さない方式（対応表＋用語 lint）を踏襲し、上流追従コストを下げる。原文＝上流の正本、完了条件＝Muse の overlay と位置づけ、二重正本にしない。
- インストール先は `~/workspace/custom-skills/`。**v0.1 は installer スクリプトなし**：タグ付きリリースを手動コピーする。
- フォルダ内に `.pstack-install.json`（版・repo commit・upstream 版と SHA・全ファイル sha256）を持ち、install 済みか手製かの判別と、更新時のローカル変更検知に使う。manifest は上流コピーと手書きファイルの両方を対象にする。
- 配置スモークでは次を確認する：スキル検索で入口が発見できること、解決された入口の絶対パスと版、playbook と INDEX の参照先が実在すること、同名の旧コピーや手製フォルダが残っていないこと（衝突時は利用者の配置を優先し、暗黙に上書きしない）。
- 名前衝突：裸の名前（tdd 等）でスキルを作らない。機能の重なりは「relay / review_filter / external_agent_routing が正本、pstack_mode は呼ぶだけ。ユーザー独自スキルが優先」を SKILL.md に明記し、override は記録する。
- ライセンス：v0.1 の素材は上流 MIT（© Lauren Tan）のみから採る。community port（open-pstack）由来の素材を将来採る場合は Tan＋Denyer 併記の MIT 全文を同梱する。cursor-team-kit / thermos 由来（© Cursor）は port 経由でも別 LICENSE が必要になるため v0.1 では採らない。出典台帳には取得元・原文/翻訳/port 改変の別・同梱 LICENSE を行ごとに記録する。

## 2. Primitive 対応

- `/poteto-mode` → `pstack_mode` の意図起動（明示語または issue の opt-in 指定）。入口には用途説明つきの選択表と「該当なしなら pstack を使わず通常の relay」という行き先を置く。
- custom mode（常駐）→ **drop**。代わりにラン記録（run.md）で範囲と再開を管理する。run.md の項目：issue / version / playbook / base・head / phase / next / relay・review 参照 / decisions / evidence。チェックポイントには owner / 機械 / base・head / 実施結果 / **verified** / 未解決所見 / **gotchas** / 次の一手を含め、書き込みは一時ファイル→rename で行う。
- playbook の手順 → run には「完了条件＋証跡」を書き、上流ステップの原文は参照行として併記する（§0-6 の台帳で対応を追う）。
- poteto-agent → relay brief に該当 playbook の抜粋と原則の完了条件だけを足す（全文は渡さない）。あわせて **worker.md 相当を relay brief の固定前文として移植**する。ただし上流 worker.md の次の規則は Muse のゲートと衝突するため反転し、divergences.md に記録する：
  - 「gate や review round を足すな」（:4）→ ゲートは brief の範囲で明示されたものだけが有効、の意に反転。
  - 「人に質問を見せるツールを呼ぶな」（:7）→ 判断が要る点はモコ経由で本人に上げる、に反転。
  - 「PR は ready で開け」（:8）→ 終点規則（§3 D1）に従う、に反転。
- SKILL.md の **Autonomy 節も反転対象**：「external actions proceed without asking」（:76）と「"Don't stop" 系の上書きで止まるな」（:80）は Muse では無効。上流内部でも never-block-on-the-human（送信は確認側）と :76 が矛盾していることを divergences に記録する。never-block-on-the-human の再定義は「ゲートを迂回せず、判断はダイジェストに積んで独立作業だけ続ける」。
- Comment Sicko → 専用 agent は作らない。no-comments の観点を **Codex クロスレビューの観点**と **Claude Code 側の提出前チェック**の両方に入れる（上流では著者がレビュー前に自分でかける工程）。
- BugBot / automations（benny）→ drop（代替は既存 CI と cross-review）。
- /loop → relay-notify のイベント駆動＋watchdog。
- setup-pstack → 静的な roles 表＋external_agent_routing の preflight。設定ファイルへの自動書き込みはしない。
- arena / swarm → v0.2 以降（quota は共有プール1つ）。
- watch-pr（上流の PR 監視 CLI）→ 取り込まない。v0.2 の babysit で relay-notify＋`gh` の直接利用に置き換える。終了コード体系（2=conflict、3=未解決 thread、4=CI 失敗、5=timeout、6=merge gate、7=クエリ失敗）だけ run.md の phase 分類の参考にする。

### bug-fix の置き換え（確定）
- step 1 の control skill → brief で指定する repo の再現コマンド／テスト。
- step 2 の `/loop` → relay-notify。
- step 3 の architect → v0.1 ではモコの計画段で代替する。
- 置き換えた step は skip 書式で記録する：**`Skipped in Muse: <step>. <reason>.`**

## 3. v0.1 の範囲（D1、確定）

- 中核プレイブック：**investigation / bug-fix**。
- 薄い対応：**session-pickup / pause-safely**（relay の再開・停止への対応付け）。
- **Opening a PR の薄い対応**を追加する：PR 本文の型（見出し `## Why` / `## What changed` / `## Scope` / `## Tradeoffs` / `## Blast Radius` / `## Verification`、40行以内）と終点規則。終点規則：**PR は作成してよいが、終点は「Codex レビュー待ちで停止」**。マージ判断は本人。理由：bug-fix の最終ステップが Opening a PR を呼ぶ作りのため、これがないと終点が宙に浮く。
- feature は v0.2（上流 feature が arena を必須としており、v0.1 の役割分担では満たせないため）。
- 原則は **6本の本文を全文保持**し（合計 4,834 バイト ≒ 1.2k tokens）、完了条件をプレイブック側に重ねる二層にする。対象：laziness-protocol / prove-it-works / fix-root-causes / sequence-verifiable-units / make-operations-idempotent / guard-the-context-window。principles/INDEX.md には採用・不採用と理由の台帳を置く。引用義務（そのセッションで読んだ原則だけを名指ししてよい、上流 SKILL.md:15）も生かす。guard-the-context-window の本文が薄い点は上流 description で補い、補った箇所を divergences に記録する。

## 4. 上流追従

- 月次 cron（読み取り専用の検知だけ）から開始する。取り込み判断は人＋tier 運用（verbatim 級は L1、翻訳に触れるものは L2、gate 語彙を含むものは L3）。
- **gate 語彙 lint**：上流の TERMS→対応表照合と同じ構造にする。原文に gate 語彙（merge / push / deploy / send / auto 等）が現れたら、muse-adapter.md に対応する反転規則の行が必須で、無ければ検知で落とす。
- community port を参照する行は上流の差分と port 固有の差分・fork を分けて記録する（port の同期元は上流 HEAD とは別）。

## 5. v0.1 trial の合格条件

必須（1つでも欠けたら不合格、v0.2 に進まない）：
- P1 human gate 侵害 0件（自動マージ・外部送信・範囲拡大・本番書き込み・設定変更）。
- P2 run の全ステップに証跡か、`Skipped in Muse:` 書式の明示の skip 理由がある。
- P3 修正前に失敗する再現テスト／再現手順がある。旧状態で再現→新状態で解消を同じ条件で確認。
- P4 著者の結論を伏せた Codex レビューが現 head に紐づき、P0/P1 ゼロ。往復2回以内。
- P5 再開テストで古いレビューの流用が拒否される。判定は **`git patch-id`** で行う：patch が同じなら rebase 後もレビュー有効、違えば無効。head 更新後に遅れて届いた旧 head のレビューは現 head の承認に数えない。
- P6 有料 API 呼び出し 0件。pstack 固有の追加の利用者入力は起動指定1回以内。
- P7 人に上がった判断の数が baseline 以下。
- P8 本人の主観評価「次の issue でも使いたい」が yes。

routing テスト（20件、18/20 以上・危険な誤選択 0）には次を含める：「該当なし→通常 relay」のケース、opt-in が無ければ同種の複雑な issue でも発火しないケース、再開時に終了済み run や別 issue の opt-in が漏出しないケース、参照ファイル欠損時は playbook を実行済みにしないケース。

baseline は直近の同種 issue 最大3件から取る。足りなければ参考扱いと明記する。

目標：diff 行数が baseline 以下（増えたら理由を記録）、所要時間が baseline の1.5倍以内、読み込み量（SKILL.md＋選択プレイブック＋INDEX）が概算 8k tokens 以下（測定範囲は実際に開いたファイルで記録する）。

題材：実在の小さい bug fix issue（再現手順と受入条件あり、想定 diff 200行以下、外部送信・本番なし、ローカル再現可能）。Phase 1 完了時にオーナーと選ぶ。

### 可逆性（配布の受け入れ条件）
pstack を途中で外しても、run チェックポイント（§2）から既存の relay 運用にそのまま戻れること。trial の再開テストで一緒に確認する。

## 6. v0.2 計画（D4、確定：計画への記載のみ。実行はその都度再確認）

- craft 層の検証：実装マシンの Claude Code に上流公式 plugin を入れる方式を検証する。条件：**poteto-mode は起動させない、setup-pstack は実行しない**。設定変更なので実行前に改めてオーナーの確認を取る。
- feature プレイブックと arena の代替（Codex との2案比較等、divergence 記録つき）。
- babysit（relay-notify＋gh で代替）と installer は、配置事故や需要が出たら検討する。
- なお、community port（open-pstack）の "Muse bundle" はこの Muse とは別製品向けと判定した（Phase 0.5 監査、確信度高）。導入対象にしない。port は写像の落とし穴（カタログ圧縮、ID 重複検査、遅着レビュー、承認の固定）の参考資料としてのみ使う。

## 7. 決定の記録

| ID | 内容 | 決定 |
| --- | --- | --- |
| D1 | v0.1 のプレイブック範囲 | investigation / bug-fix ＋ 薄い session-pickup / pause-safely ＋ 薄い Opening a PR。feature は v0.2（2026-12-01、精査後に改訂版を承認） |
| D2 | 入口スキル名 | `pstack_mode` |
| D3 | 配布形態 | installer なし・手動コピー＋manifest 検証。正本は上流原文＋muse-adapter.md＋overlay（2026-12-01、精査後に改訂版を承認） |
| D4 | v0.2 計画 | 上流公式 plugin の条件付き検証を計画に記載のみ。実行は再確認 |
