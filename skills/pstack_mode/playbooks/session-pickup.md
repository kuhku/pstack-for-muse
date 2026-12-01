# session-pickup overlay（Muse 版・薄い対応）

原文: `../upstream/skills/poteto-mode/playbooks/session-pickup.md`（pstack 0.15.50 @43fc4fd）。読み替えは `../muse-adapter.md`。relay の再開手順（relay スキル）が正本で、この overlay は pstack run 固有の確認を足すだけ。

**関わる原則**（使うなら本文を読む）: guard-the-context-window（step 1）、prove-it-works（step 5）、make-operations-idempotent（再開の収束）。

## step 0 対象 run と opt-in の照合（Muse 追加）

再開は新規起動と別の経路で、ここでは新しい run.md を作らない。

- **照合の順序**: (1) 再開対象の relay-id と、その relay フォルダの run.md を特定する。(2) run.md の `issue` が今回の issue と一致し、`status` が `active` か `paused` であることを確かめる。(3) run.md の `opt_in` の出典（明示起動・issue 指定・brief 指定）が実在し、この issue・この run を指していることを確かめる。
- **曖昧なとき**: 同じ issue に該当する run.md が複数ある、relay-id が特定できない、opt-in の出典が確かめられない場合は、既存の run.md を上書きも新規作成もせず、pstack を使わない通常の relay に戻してモコに上げる。
- **完了条件**: 上の3点が一致した run.md が1つだけ特定できた。`ended` の run や別 issue・別 run の opt-in を引き継いでいない。一致しなければ pstack_mode は起動せず、通常の relay に回す。
- **証跡**: relay-id、run.md のパス、issue / status / opt_in の値。

## step 1 これまでの記録を探す

> 上流 :5 "Locate the prior trail. A local transcript under the active workspace's `agent-transcripts/` directory ..., a cloud-agent URL, or a pushed branch."

- **Muse 置き換え**: agent-transcripts / cloud-agent URL → relay フォルダ（`~/relay/<relay-id>/`）、relay ledger、run.md。他のワークスペースや無関係の relay フォルダを横断して読まない。長い記録は subagent で要約し、本線には時系列の要約だけを残す。
- **完了条件**: 最後のチェックポイントと、そこまでの判断点の一覧を得た。
- **証跡**: 読んだ run.md・relay 報告のパス。

## step 2 状態の復元

> 上流 :6 "Reconstruct operational state. The branch and worktree, what already landed (`git log`, `git diff` against the base), the open todos, the decisions made."

- **完了条件**: ブランチ・作業コピー・base..head のコミット・未完了の手順・決定事項を run.md と git の実物から復元した。記録を権威として扱い、再導出しない。
- **証跡**: `git log --oneline base..head` の結果、現 head の SHA。

## step 3 済みと未済の差分

> 上流 :7 "Diff done vs pending. ... name the resume point, do not re-run the prior repro or redo completed work."

- **完了条件**: 再開点（overlay の step 番号）が run.md の `next` に書かれた。完了済みの手順をやり直していない。**レビューの有効性**: 記録済みのレビューごとに `../SKILL.md`「レビューの有効性」の判定（opening-a-pr と同じ判定・同じ patch-id 算出方法）を当てはめる。head 更新前に受領済みで patch-id が同一のものだけ有効。旧 head への遅着・patch-id の相違・照合不能は無効とし、phase を `waiting-codex-review` に戻す。
- **証跡**: 再開点、レビューごとの依頼 head・受領時の現 head・受領順・patch-id の比較結果と判定。

## step 4 プレイブックへ戻す

> 上流 :8 "Route the remaining work to the matching playbook and pick the verdict ... The pickup playbook ends here."

- **完了条件**: 残りの作業を v0.1 のプレイブックに割り当てた（該当なしなら通常 relay へ）。判定（続行 / 推奨を提出 / 前の結論を追認・覆す / 失敗 run の事後検証）を run.md の decisions に1行。
- **証跡**: その1行。

## step 5 引き継いだ主張の検証

> 上流 :9 "Verify the inherited claims against the original goal on the real artifact (the **principle-prove-it-works** skill). A passing prior self-report is not the proof."

- **完了条件**: 引き継いだ「済み」の主張のうち再開点の前提になるものを、実物（コマンド出力・diff・値）で確かめた。前の実装者の自己申告だけを根拠にしていない。
- **証跡**: 確認したコマンドと結果。チェックポイントの verified 欄を更新。

返答（上流 :11）: 前の担当がどこで止まったか、引き継いだものとやり直したもの（理想はゼロ）、再開点、結果。
