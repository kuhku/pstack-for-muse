# opening-a-pr overlay（Muse 版・薄い対応）

原文: `../upstream/skills/poteto-mode/playbooks/opening-a-pr.md`（pstack 0.15.50 @43fc4fd）。読み替えは `../muse-adapter.md`。bug-fix の最後に呼ばれる。

**終点規則**: PR は必要な本人承認がある場合に限り作成してよい（step 3）。**作成したら Codex レビュー待ちで停止する**。マージは本人の判断で、pstack_mode からは行わない。上流の「Opening a PR does not start a babysit」（:9）と同じく、PR 監視は始めない。

**証跡の置き場**: 既定は relay フォルダ（`~/relay/<relay-id>/`）。PR コメントへの投稿は、本人の別途の明示承認がある場合に限る。本人の承認（誰が・何を・いつ・どこに記録されたか）は run.md の approvals 欄に残す（証跡として扱う）。

**関わる原則**（使うなら本文を読む）: sequence-verifiable-units（コミットの積み方）、laziness-protocol（diff の大きさ）。

## step 1 作業場所とコミット

> 上流 :5 "Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run `/deslop` from `cursor-team-kit` over the diff before commit."

- **Muse 置き換え**: `/deslop`（cursor-team-kit、© Cursor）は採らない。run.md に `Skipped in Muse: opening-a-pr /deslop. cursor-team-kit は別ライセンスのため採らず、Claude Code の提出前チェック（no-comments を含む）で代替するため.` を書く。
- **完了条件**: 作業は brief 指定の base から切ったブランチ（worktree）上にあり、関係ない変更を含まない。コミットは小さく、それぞれ単独で成り立つ。提出前に実装者が自分の diff から不要なコメントを削った。
- **証跡**: `git log --oneline base..head`、`git diff --stat base..head`。

## step 2 タイトルと本文

> 上流 :7 "Title: `type(scope): subject` ... Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones..."

- **完了条件**: タイトルが `type(scope): subject`（変更を担う実在のシンボル名があれば入れる）。本文は**40行以内**で、次の見出しをこの順に、空のものは省いて使う：`## Why` / `## What changed` / `## Scope` / `## Tradeoffs`（レビュアーが聞きそうな却下案だけ） / `## Blast Radius` / `## Verification`。`## Why` は issue の目的から書き出す。長いログ・表は relay フォルダに置いてパスを示す（PR コメントへの投稿は上記の別途承認がある場合のみ）。
- **証跡**: 本文の行数（`wc -l`）。

## step 3 PR の作成と停止

> 上流 :9 "Stack follow-ups by base branch. Open PRs ready, through the run's PR tool with `draft: false`. ... Opening a PR does not start a babysit."

- **ゲート**: PR の作成は、本人が対象リポジトリと base/head を指定して明示承認し、その承認が brief に記録されている場合に限る。head が未 push の場合は、本人が brief 上で remote と作業ブランチへの通常 push を別途明示承認した場合に限り push する。いずれかの必要な承認がなければ、モコ経由で本人に上げて待つ。force-push、既定ブランチへの push、マージ、auto-merge の有効化は行わない。PR 作成後は Codex レビュー待ちで停止する。
- **ready / draft**: 承認済みの PR 作成では brief の明示指定（ready / draft）に従い、指定がなければ **draft** で作成する。draft から ready への変更は自動で行わない（上流 worker.md:8 の「必ず ready」は `../muse-adapter.md` §2 で反転済み）。
- **Codex へのレビュー依頼**: 著者の結論を伏せて、受入条件・diff・base/head を渡す。依頼には次の観点を必ず入れる：**不要なコメント（コードを言い換えるだけのコメント、経緯や作業メモのコメント、回避策を説明するだけのコメント）を所見として評価する**（no-comments の観点）。
- **完了条件**: PR が作成され、PR 作成時の head SHA、base、patch-id（`../SKILL.md`「レビューの有効性」の算出方法）、本人承認の記録位置が run.md にある。Codex へのレビュー relay を出し、依頼時の head と patch-id を run.md の review 欄に記録した。phase が `opening-a-pr/end waiting-codex-review` になっている。ここで止まる。
- **証跡**: PR の URL、head SHA、patch-id、本人承認の記録（brief の該当箇所）、Codex レビュー relay の relay-id。

## 停止後

- Codex レビューを受領したら、`../SKILL.md`「レビューの有効性」の判定をそのまま使う（session-pickup と同じ判定）。受領時刻・受領時の現 head・受領順を run.md に記録する。無効・照合不能なら phase を `waiting-codex-review` に戻す。
- 指摘への対応は新しい relay で行い、往復は2回まで。有効なレビューで P0/P1 がゼロになって初めて phase を `merge-gate` にして本人のマージ判断を待つ。
