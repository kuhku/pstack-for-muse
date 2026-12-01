# 上流との意図的な相違（divergences）

上流: cursor/plugins pstack 0.15.50 @43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9。原文は `upstream/` に無改変。以下はすべて読み替え側（adapter / overlay / SKILL.md）での相違で、原文は書き換えていない。

| # | 対象（上流の位置） | 上流 | Muse | 理由 | 記載先 |
| --- | --- | --- | --- | --- | --- |
| 1 | worker.md:4 | kickoff の基準が全て。gate や review round を足すな | 有効なゲートは brief 明記分と人間のゲート5つ。人間のゲートと Codex レビューは brief でも外せない | Muse の人間のゲートと独立レビューは不変（design §0-3, §0-5） | `muse-adapter.md` §2 |
| 2 | worker.md:7 | 人に質問を見せるツールを呼ぶな | 判断が要る点はモコ経由で本人に上げ、待つ間は独立作業だけ続ける | ゲートの判断は本人のもの（design §2） | `muse-adapter.md` §2 |
| 3 | worker.md:8 | PR は必ず ready で開け | 終点規則に従う（本人承認時のみ作成、作成後 Codex レビュー待ちで停止）。ready/draft は brief の明示指定、指定がなければ draft。ready への自動変更はしない | 終点規則（design §3 D1） | `muse-adapter.md` §2、`playbooks/opening-a-pr.md` |
| 4 | SKILL.md:76, :80（Autonomy） | 外部への行動は聞かずに進め／「止まるな」指示で止まらず続けよ | どちらも無効。外部送信は人間のゲート。「止まるな」指示でもゲートは解除されない | 人間のゲート不変（design §0-5, §2） | `muse-adapter.md` §2 |
| 5 | principle-never-block-on-the-human | 戻せる作業は聞かずに進め（送信は確認側）。上流 SKILL.md:76 とは内部で矛盾 | 本文は採らず、「ゲートを迂回せず、判断はダイジェストに積んで独立作業だけ続ける」と再定義 | 上流内部の矛盾と Muse のゲート（design §2） | `principles/INDEX.md` |
| 6 | 名前規則 | スキル名は小文字＋ハイフン（kebab-case） | 入口名は `pstack_mode`（snake_case） | この環境の custom-skills の慣例に合わせる（design §1 D2）。上流の生成器の名前規則には通らない | `SKILL.md` |
| 7 | principle-guard-the-context-window 本文 | 本文は Pattern 1項目のみ | 上流 description の「Route bulk to subagents; keep summaries in the main thread」で補って読む | 本文が薄い（design §3） | `principles/INDEX.md` |
| 8 | bug-fix.md:7 step 1 | control skill で再現 | brief 指定の repo 再現コマンド／テスト | cursor-team-kit は © Cursor で採らない。Muse に control skill はない（design §2） | `playbooks/bug-fix.md` |
| 9 | bug-fix.md:8 step 2 | `/loop` で長い探索を回す | relay-notify のイベント駆動＋watchdog | Muse に /loop 相当はない（design §2） | `playbooks/bug-fix.md` |
| 10 | bug-fix.md:9 step 3 | `architect` で計画 | v0.1 ではモコの計画段 | 役割固定（design §2） | `playbooks/bug-fix.md` |
| 11 | opening-a-pr.md:9 | ready で開き、それで終わり | PR 作成は本人が repo・base/head を指定した明示承認が brief にある場合だけ。未 push の head の push は別途の明示承認が要る。終点は Codex レビュー待ちで停止。マージは本人 | bug-fix の終点を定めるため（design §3 D1） | `playbooks/opening-a-pr.md` |

## 付随する相違（brief の必須行ではないが記録する）

| # | 対象 | 上流 | Muse | 理由 |
| --- | --- | --- | --- | --- |
| 12 | opening-a-pr.md:5 `/deslop`、SKILL.md:24 no-comments | 著者が提出前に `/deslop` と no-comments をかける | `/deslop` は採らない。no-comments の観点を Claude Code の提出前チェックと Codex レビューの両方に入れる | cursor-team-kit は © Cursor（design §1, §2） |
| 13 | investigation.md:10、unslop | 返答に unslop をかける | skip 書式で記録し、日本語の返答は「結論先行・根拠つき・飾りなし」を完了条件にする | unslop の規則は英語の文体向け |
| 14 | bug-fix.md:11 tdd、bug-fix.md:8 / investigation.md:7 why | スキルとして呼ぶ | スキルは移植せず、overlay に要点だけ書く。Muse の trial 条件で失敗する再現は必須（tdd の「高価なら省略」より厳しい） | design §5 P3、入口スキル1個の方針（design §0-1） |
| 15 | pause-safely.md:7 wip commit | 必ず wip コミット | brief がコミットを禁じていれば skip 書式で記録し、変更一覧を run.md に残す | relay brief の権限が優先 |
| 16 | session-pickup.md:5 agent-transcripts | Cursor の transcript を読む | relay フォルダ・relay ledger・run.md を読む。opt-in の照合（step 0）を追加 | Muse の記録の置き場、opt-in 漏出の防止（design §5） |
| 17 | SKILL.md:88-96 モデル指定 | `/setup-pstack` が書くルールファイルでモデルを選ぶ | 静的な roles 表＋external_agent_routing の preflight。設定ファイルは書かない | 設定変更は人間のゲート（design §2） |
| 18 | worker.md:6 停止判定の限定 | 止めるのは現 head の失敗か利用者が踏む不具合だけ | 不具合による停止判定に限った規則として読み、人間のゲート・独立レビュー待ち・brief の停止条件は別途適用する | 固定前文でゲートと競合させない（Codex review P1-2） |
| 19 | pause-safely.md:6 の条件付き例外 | 既に PR を出していれば push してよい | 停止のための新規 PR は作らない。既存 PR への push も本人の push 承認がある場合だけ | 例外を承認なしの許可にしない（Codex review P2-4） |
| 20 | レビューの有効性（上流 shipping.md の「Only a verdict from an agent that did not write the code counts」系。受領順の明文は無い） | 受領順・rebase 後の扱いの規定なし | `git patch-id --stable` で判定。head 更新前に受領済みで同一 patch のものだけ有効。遅着・照合不能は無効 | design §5 P4/P5、Codex review P1-3 |
| 21 | 原文の配布単位 | ライセンスは上流 repo の `pstack/LICENSE` | skill フォルダに上流 LICENSE（原文コピー）と NOTICE.md を同梱 | 手動コピーでも MIT 本文と表示が運ばれるように（Codex review P1-4） |

## 予定している後続作業（この版の範囲外）

| 項目 | 実施時点 | 内容 |
| --- | --- | --- |
| trial 採点表 | Phase 2（trial） | design §5 P1-P8・目標・baseline（直近同種最大3件、不足時は参考扱い）・有料 API 0・追加入力1回以内・判断数・本人評価・通常 relay への復帰を記録する採点表を作る。承認待ちやコミット不可で止まった手順は未完了として証跡を残す |
| 月次上流検知の定期実行 | リリース時（モコの運用作業） | 手順は `muse-adapter.md` §5。cron の設置は本版に含まない |
| 配置スモークの実施 | リリース時 | チェックリストは repo の `docs/release.md` §4 |
