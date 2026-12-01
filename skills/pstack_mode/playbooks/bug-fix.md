# bug-fix overlay（Muse 版）

原文: `../upstream/skills/poteto-mode/playbooks/bug-fix.md`（pstack 0.15.50 @43fc4fd）。読み替えは `../muse-adapter.md`。各手順は「完了条件」と「証跡」を満たし run.md の evidence に記録するか、`Skipped in Muse: <step>. <reason>.` を書くまで未完了。

**担当**: モコが計画・判断・統合、Claude Code が再現と実装（relay）、Codex が独立レビュー。

**原文の姿勢（:5）**: 出荷する行はすべて実行時の証跡に結びつく。「効くかもしれない」追加は仮説で、出荷しない。証跡が仮説を否定したら、その仮説で入れた変更を戻す。証跡が正当化する最小の変更だけを出す。

**関わる原則**（使うなら本文を読む。`../principles/INDEX.md`）: fix-root-causes（step 1-2）、laziness-protocol（step 3）、prove-it-works（step 4）、sequence-verifiable-units（step 5）。

## step 1 再現

> 上流 :7 "Reproduce it yourself on the matching surface via the control skill (Non-negotiables), even when a debug or instrumentation protocol says to ask the user to reproduce."

- **Muse 置き換え**: control skill → brief で指定する repo の再現コマンド／テスト。run.md に `Skipped in Muse: bug-fix step 1 control skill. brief 指定の再現コマンドで代替するため.` を書く。
- **完了条件**: 修正前の head で、brief 指定（無ければ実装者が選び run.md に記録）の再現コマンドが**失敗する**ことを実装者自身が確認した。直接再現しないときは、条件を絞る・トリガを合成する・計装を足すのいずれかで再現させた。本人への再現依頼は、再現手段が届かない具体的な理由を書いたうえで、モコ経由でのみ行う。
- **証跡**: 再現コマンド、実行した head の SHA、失敗出力（そのまま）。出力は relay フォルダに保存しパスを記録。

## step 2 原因の二分探索

> 上流 :8 "Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives."

- **Muse 置き換え**: `/loop` → relay-notify のイベント駆動＋watchdog。run.md に `Skipped in Muse: bug-fix step 2 /loop. relay-notify のイベント駆動と watchdog で代替するため.` を書く。
- **why スキルの代わり**: 回帰の経緯は記録から読む（git log / blame、該当 PR の議論）。著者の記述を引用し、推測は推測と明記する（上流 why/SKILL.md の要旨。スキルとしては移植しない）。
- **完了条件**: 候補の仮説を列挙し、各仮説に「否定した証跡」または「残った証跡」がある。生き残った**仕組み**（どこで何が誤った判断をしたか）が実行時の証跡で確認済み。推測だけで step 3 に進んでいない。
- **証跡**: 仮説ごとの判定1行（仮説 / 試したこと / 結果）、計装やログの出力パス、根本原因の `file:line`。

## step 3 修正の計画と実装

> 上流 :9 "Plan the fix. If it crosses a function boundary, `architect` first. Delegate implementation to a subagent using your configured bug-fix model..."

- **Muse 置き換え**: architect → モコの計画段。run.md に `Skipped in Muse: bug-fix step 3 architect. v0.1 ではモコの計画段で代替するため.` を書く。実装の委任先は Claude Code（relay brief、`../muse-adapter.md` §3 の固定前文つき）。モデルは preflight の実効値を記録。
- **完了条件**: モコの計画（変更範囲・触るファイル・受入条件との対応）が run.md の decisions にあり、範囲が issue の受入条件の内側に収まっている。範囲を超えるなら止めて本人に上げる（人間のゲート）。実装は症状が出た場所ではなく根本原因の場所を直し、同じ誤りの他の箇所も確認済み。
- **証跡**: 計画1行、relay-id、diff の要約（行数）、同型箇所の検索コマンドと結果。

## step 4 同じ条件で検証

> 上流 :10 "Verify on the same surface. The original repro now passes. \"Inconclusive\" or wrong-surface is not a pass."

- **完了条件**: step 1 と**同じ再現コマンド・同じ条件**で、新しい head では成功する。旧 head で失敗→新 head で成功の対が揃っている。「判定不能」や別の条件での成功は合格にしない（フラグを立てて run.md に残す）。ユニットテストの成功だけを不具合解消の証拠にしない。
- **証跡**: 新 head の SHA、同じコマンドの成功出力（そのまま）。旧 head の失敗出力と並べて置く。

## step 5 コミットの順序

> 上流 :11-12 "Stage the commits so the failing repro lands before the fix in git history. See the **tdd** skill for the failing-test-first cadence when the bug has a cheap local test path."

- **tdd スキルの扱い**: スキルとしては移植せず、要点だけ使う。安価なローカルテストがあれば失敗するテストを先に書き、意図した理由で失敗することを確認してから直す。テストが高価・結合が重い・不明確なら、最も近い実行可能な再現手段（スクリプト・再現コマンド・ログ確認）を使う。ただし Muse の trial 条件（design §5 P3）として、**修正前に失敗する再現テストか再現手順は必須**。
- **完了条件**: 履歴上、失敗する再現（テスト or 再現スクリプト）のコミットが修正コミットより前にある。テストを追加しなかった場合は理由と代わりの再現手段が run.md にある。コミットは brief がコミットを許す場合だけ行う。
- **証跡**: コミット SHA の順序（`git log --oneline base..head`）、テスト未追加なら skip 行。

## step 6 PR を開く

> 上流 :13 "Run **Opening a PR**."

- **完了条件**: `opening-a-pr.md` overlay を実行し、終点「Codex レビュー待ちで停止」に達した。
- **証跡**: PR の URL、PR 作成時の head SHA と `git patch-id`。

## 返答（上流 :15）

壊れていたもの、根本原因、修正、検証方法。失敗→成功の再現出力をそのまま貼る（長ければ relay フォルダのパス）。使った原則は、この run で本文を読んだものだけを名指しする。
