---
name: pstack_mode
description: "pstack（cursor/plugins、Lauren Tan 作、MIT）の作業規律を Muse 用に読み替えた、issue 単位・opt-in 専用の実行層。明示起動か issue の opt-in 指定があるときだけ使う。調査・バグ修正・再開・一時停止・PR 作成の5つのプレイブックに、完了条件と証跡を重ねる。relay / review_filter / external_agent_routing が正本で、このスキルはそれらを呼ぶだけ。"
---

# pstack_mode（pstack の Muse 版実行層 v0.1.0）

上流 pstack 0.15.50（cursor/plugins commit 43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9）の poteto-mode を、Muse の運用に載せるための入口スキル。上流の原文は `upstream/` に無改変で置き、Muse での読み替えは `muse-adapter.md`、各手順の完了条件は `playbooks/` の overlay に書く。原文＝上流の正本、完了条件＝この overlay で、二重正本にしない。

## 位置づけ

- **opt-in の issue 単位の実行層**。relay（引き継ぎ）、review_filter（レビューと判断の分担）、external_agent_routing（作業場所とエージェントの選択）が正本で、pstack_mode はそれらを呼ぶだけ。手順が重なるときは正本側の規則に従う。
- **ユーザー独自スキルが優先**。利用者の custom skill や brief の指示と食い違ったら利用者側に従い、run.md の decisions に `override: <どの規則を> <何で上書きしたか>` を1行残す。ただし override は**本人の承認（人間のゲート）・opt-in の要件・独立レビュー（Codex レビューとその待機）を解除できない**。これらを外す内容の override は適用せず、モコ経由で本人に上げる。

## 起動条件

- 起動するのは次の2つだけ：(1) 本人またはモコによる明示起動（「pstack_mode で」等）、(2) issue 本文・ラベル・relay brief に `pstack_mode` の opt-in 指定がある。
- **opt-in が無ければ起動しない**。複雑な issue でも、プレイブックに当てはまりそうでも同じ。
- 起動語が否定（「pstack_mode は使わないで」）や引用（「pstack_mode とは何か」「前回 pstack_mode を使ったときの話」）の中にあるだけなら、指定として扱わない。
- opt-in はその issue のその run の範囲だけ有効。終了済みの run や別 issue の opt-in を引き継がない。
- **再開は新規起動と別の経路**。再開ではまず対象の relay-id と run.md、および opt-in の出典（run.md の `opt_in`）を照合し、新規の run.md 初期化には進まない（手順は `playbooks/session-pickup.md` step 0）。対象 run が特定できない（同じ issue に複数の run がある、relay-id の指定が無い等）ときは、既存の run.md を上書きせず、pstack を使わない通常の relay に戻してモコに上げる。
- 下の選択表に該当しなければ pstack は使わず、**通常の relay 作業**に回す。
- 新規に起動したら run.md を作り（下記。再開では作らない）、選んだプレイブックの overlay と `principles/INDEX.md` を開く。参照ファイルが欠けていたら、そのプレイブックを実行済みにしない（run.md の phase を `blocked: missing <path>` にしてモコへ上げる）。

## 選択表（v0.1）

| プレイブック | 使う場面（1行） | overlay |
| --- | --- | --- |
| investigation | 読み取り専用の調査。コードの仕組み・経緯・選択肢比較を引用つきで答える。コード変更はしない | `playbooks/investigation.md` |
| bug-fix | 再現できる不具合を、失敗する再現→原因特定→最小修正→同条件で解消確認まで進める | `playbooks/bug-fix.md` |
| session-pickup | 中断・引き継がれた pstack run を run.md と relay の記録から再開点を決めて続ける | `playbooks/session-pickup.md` |
| pause-safely | 本人の明示指示で run を安全な境界で止め、冷えた状態から再開できるチェックポイントを残す | `playbooks/pause-safely.md` |
| opening-a-pr | bug-fix の最後に PR を作成し、Codex レビュー待ちで停止する | `playbooks/opening-a-pr.md` |

該当なし（feature・refactoring・perf など上流の他プレイブック）は v0.1 の対象外。feature は v0.2 で扱う（上流 feature が arena を必須とするため）。該当なしの作業を bug-fix 等に無理に当てはめない。

## 役割（固定）

| 役割 | 担当 |
| --- | --- |
| 判断・計画・統合 | モコ（Muse） |
| 実装 | Claude Code（relay 経由） |
| 独立レビュー | Codex（著者の結論を伏せて渡す） |

- 著者は自分の成果をレビューしない。Codex が書いたものは Claude Code がレビューする。
- **レビュアー不在なら待つ**。セルフレビューで代替しない。
- モデルは external_agent_routing の preflight で実効値を確認し、指示値と観測値のズレを run.md に記録する。有料 API への黙ったフォールバックはしない。
- 上流の Task / subagent・/loop・architect などの読み替えは `muse-adapter.md` を参照。

## 人間のゲート（不変）

次は pstack_mode の中で自動化しない。必ず本人の明示の承認を取る（review_filter の L3）。

- マージ
- 範囲の変更（issue の受入条件にない変更・追加）
- 外部送信（チーム外・顧客・公開投稿など run の外の人への送信）
- 本番・ステージングへの書き込み（デプロイ、データ削除を含む）
- 設定の変更（リポジトリ・サービス・エージェントの設定）

上流の Autonomy 節や worker.md の「止まるな・聞くな」系の規則はこのゲートを緩めない。反転規則は `muse-adapter.md` の「ゲート反転」に従う。判断が要る点はモコ経由で本人に上げ、待つ間は独立した作業だけを続ける。

## 原則の引用規則

上流 SKILL.md:15 の規則をそのまま使う：判断に効いた原則を名指しするときは、**その run で本文（`upstream/skills/principle-*/SKILL.md`）を実際に読んだ原則だけ**を挙げる。読んでいない原則の名前を出さない。採用6本と不採用の理由は `principles/INDEX.md`。

## run.md（ラン記録）

上流の常駐 custom mode の代わりに、run の範囲と再開を run.md で管理する。置き場所は relay フォルダ（`~/relay/<relay-id>/run.md`）で、対象 repo の中には置かない。

```
issue: <repo>#<番号>          # opt-in の対象 issue
opt_in: <明示起動 | issue 指定 | brief 指定> <出典>
status: active | paused | ended
version: pstack_mode 0.1.0 / upstream pstack 0.15.50 @43fc4fd
playbook: <investigation | bug-fix | session-pickup | pause-safely | opening-a-pr>
base: <branch>@<sha>   head: <sha>
phase: <手順番号と状態。例 bug-fix/2 running、opening-a-pr/end waiting-codex-review>
next: <次の一手を1行>
relay: <relay-id と relay フォルダ>
heads: <head 更新の履歴。1行1件: 時刻 head-sha patch-id>
review: <1行1件: 依頼時刻 依頼 head patch-id / 受領時刻 受領時の現 head / 判定>
approvals: <本人承認。1行1件: 何を（PR 作成・push・PR コメント等） 対象 記録位置>
decisions: <1行1件。override・skip もここ>
evidence: <1行1件。ファイルパス・コマンド・出力の場所>
```

証跡の既定の置き場は relay フォルダ。PR コメント等 run の外へ置くのは、本人の別途の明示承認がある場合だけ。

**チェックポイント**（手順の区切り・停止・引き継ぎのたびに書く）：owner / 機械 / base・head / 実施結果 / **verified**（実物で確認済みのもの） / 未解決所見 / **gotchas** / 次の一手。書き込みは一時ファイルに書いてから rename で置き換える。

phase の停止分類（上流 watch-pr の終了コードを参考にした語彙）：`conflict` / `unresolved-thread` / `ci-failed` / `timeout` / `merge-gate`（本人のマージ判断待ち） / `query-failed` / `waiting-codex-review` / `blocked: <理由>`。

## レビューの有効性（opening-a-pr と session-pickup の共通判定）

**patch-id の算出**（常にこの方法・このオプションで）：

```
git diff --no-color --no-ext-diff "$(git merge-base <base> <head>)" <head> | git patch-id --stable
```

出力の1列目を patch-id とする（base から head までの単一 diff）。

**記録**: レビュー依頼時の head と patch-id、受領時刻、受領時点の現 head、heads 欄の head 更新履歴（受領順が分かるように）。

**判定**（上から順に当てはめる）：

1. 記録が欠けて受領順や依頼 head を照合できない → **無効**。`waiting-codex-review` に戻す。
2. 受領時点で、依頼 head より後の head 更新がすでにあった（旧 head への遅着） → **無効**。patch-id が同じでも数えない。`waiting-codex-review` に戻す。
3. head 更新の**前に**受領済みで、依頼時の patch-id と現 head の patch-id が同一 → **有効**（rebase 後も有効）。
4. patch-id が異なる → **無効**。`waiting-codex-review` に戻す。

有効なレビューで P0/P1 がゼロのときだけ、phase を `merge-gate`（本人のマージ判断待ち）に進める。

## skip の書式

上流の手順を Muse で置き換えた・実施しなかった場合は、run.md の該当手順に次の1行を書く。証跡も skip 行も無い手順は未完了とみなす。

`Skipped in Muse: <step>. <reason>.`

例：`Skipped in Muse: bug-fix step 2 /loop. relay-notify のイベント駆動と watchdog で代替するため.`

## pstack を外すとき

run.md のチェックポイントだけで既存の relay 運用に戻れるようにしておく。pstack_mode を途中で外しても、relay の引き継ぎ書式に必要な情報（目的・base/head・実施結果・次の一手）は run.md に揃っている。
