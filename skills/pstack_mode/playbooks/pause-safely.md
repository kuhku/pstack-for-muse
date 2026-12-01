# pause-safely overlay（Muse 版・薄い対応）

原文: `../upstream/skills/poteto-mode/playbooks/pause-safely.md`（pstack 0.15.50 @43fc4fd）。読み替えは `../muse-adapter.md`。relay の停止手順が正本で、この overlay はチェックポイントの完了条件を足すだけ。

**起動は本人の明示指示だけ**（原文 :3）。「続けて」「寝るけど止めないで」等では止めない。ただしそれらの指示でも人間のゲートは解除されない（`../muse-adapter.md` §2 SKILL.md:80）。

**関わる原則**（使うなら本文を読む）: make-operations-idempotent（チェックポイントの書き方）。

## step 1 安全な境界で止める

> 上流 :5 "Stop at a safe boundary. Finish the current atomic step or back out of it. Start nothing new, and cancel any nested subagents."

- **完了条件**: 進行中の手順を終えたか取り消した。新しい作業を始めていない。出している relay と subagent を止めた（relay の停止手順に従う）。
- **証跡**: 止めた relay-id の一覧。

## step 2 止めるために不可逆な操作をしない

> 上流 :6 "Take no irreversible action to pause. No PR and no push unless you already had one out."

- **上流の例外の扱い**: 上流は「既に PR を出していれば例外」とする条件付きの禁止。Muse では停止のために新しい PR は作らず、既存 PR への push も opening-a-pr step 3 の push 承認（本人の明示承認）がある場合だけ行う。例外を承認なしの許可として読まない。
- **完了条件**: 停止のために PR 作成・送信をしていない。push をした場合は、その push 承認の記録位置が run.md の approvals 欄にある。
- **証跡**: 不要（行っていないことを返答に書く）。

## step 3 作業を残す

> 上流 :7 "Make the work durable. Commit uncommitted edits as one clear `wip:` commit on the current branch so nothing is lost."

- **完了条件**: brief がコミットを許していれば、未コミットの変更を作業ブランチに `wip:` コミット1件で残した（壊れた状態ならコミット本文に1行）。brief がコミットを禁じていれば `Skipped in Muse: pause-safely step 3 wip commit. brief がコミットを禁じているため、未コミットの変更を run.md に記録した.` を書き、変更ファイルの一覧を run.md に残す。
- **証跡**: wip コミットの SHA、または `git status --short` の結果。

## step 4 再開メモを書く

> 上流 :8 "Write the resume note off-context. Capture intent, what you were doing, progress and what's verified, current state, next steps, key files, and gotchas."

- **Muse 置き換え**: 再開メモ＝run.md のチェックポイント（`../SKILL.md` の「run.md」）。`/tmp` ではなく relay フォルダに置き、一時ファイル→rename で書く。
- **完了条件**: チェックポイントの全項目（owner / 機械 / base・head / 実施結果 / verified / 未解決所見 / gotchas / 次の一手）が埋まり、`status: paused` になっている。このメモだけで通常の relay 運用に戻れる。
- **証跡**: run.md のパス。

返答（上流 :10）: ループのどこにいるか、ディスクにあるものと頭の中だけのもの（パスで、diff は貼らない）、作ったコミットと tree が clean か、再開時の最初の一手。最終報告ではなく一時停止。
