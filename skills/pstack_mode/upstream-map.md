# 上流パス台帳（upstream-map）

- 上流: https://github.com/cursor/plugins の `pstack/`、版 **0.15.50**、commit **43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9**
- ライセンス: MIT、© 2026 Lauren Tan。**skill フォルダ内に同梱**：`LICENSE`（上流 `pstack/LICENSE` の原文コピー）と `NOTICE.md`（原文コピー一覧と手書きファイルの扱い）。フォルダ単体を手動コピーしても一緒に運ばれ、manifest にも収録される。repo ルートの `LICENSE` / `NOTICE.md` は repo 全体用
- 取得元: cursor/plugins の上記 commit の clone のみ。community port（open-pstack）由来の素材は含まない
- 処置の語彙: keep（原文を無改変で保持）/ translate / drop / deferred（v0.2 以降）

## 1. 原文コピー（13ファイル＋LICENSE、すべて keep）

sha256 は取得元ファイルと一致を確認済み（2026-12-01）。

| 上流パス | 配置先（`skills/pstack_mode/` から） | 版・pin | sha256 | 処置 | 由来・同梱 LICENSE |
| --- | --- | --- | --- | --- | --- |
| `pstack/skills/poteto-mode/SKILL.md` | `upstream/skills/poteto-mode/SKILL.md` | 0.15.50 @43fc4fd | `7aa026dc1fad7db0ea1ff39171e6b768ee99d03a7f46d0b9cd38973511251d81` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/worker.md` | `upstream/skills/poteto-mode/worker.md` | 0.15.50 @43fc4fd | `d051060527ab1649fb1e69d1e7d416950264f9955c3de3635c0d63569f1b90d8` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/playbooks/investigation.md` | `upstream/skills/poteto-mode/playbooks/investigation.md` | 0.15.50 @43fc4fd | `1009fdb6596a9c06cb93e224ec86bfb60226f2c603474c968a4f2c2983e96a69` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/playbooks/bug-fix.md` | `upstream/skills/poteto-mode/playbooks/bug-fix.md` | 0.15.50 @43fc4fd | `eef68686ea0128d36979c39ce88f5cd5c248eb4e58f1ca3229692b9902961170` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/playbooks/session-pickup.md` | `upstream/skills/poteto-mode/playbooks/session-pickup.md` | 0.15.50 @43fc4fd | `15a6b61eeb89e2dd66ab8254f7c6807694a06eb103342983a7620f10c942ecf9` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/playbooks/pause-safely.md` | `upstream/skills/poteto-mode/playbooks/pause-safely.md` | 0.15.50 @43fc4fd | `77968cfe5f4a71a8cd33e0ae8ffcdbd88dd693a212c240457773e6c40c96c21d` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/poteto-mode/playbooks/opening-a-pr.md` | `upstream/skills/poteto-mode/playbooks/opening-a-pr.md` | 0.15.50 @43fc4fd | `a14cf04833cd6a3eb899fb8814759c937294d0faa3da1ef09d568f45002026b4` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-laziness-protocol/SKILL.md` | `upstream/skills/principle-laziness-protocol/SKILL.md` | 0.15.50 @43fc4fd | `1be6e7a435f26a75a76eb848b9c3d611b9977d0f5822361753244da25ca3ca45` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-prove-it-works/SKILL.md` | `upstream/skills/principle-prove-it-works/SKILL.md` | 0.15.50 @43fc4fd | `3d6c482e341974cfcb8d19ebf66fb1d4274d8673af35e36d3c231a6aa9e03f25` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-fix-root-causes/SKILL.md` | `upstream/skills/principle-fix-root-causes/SKILL.md` | 0.15.50 @43fc4fd | `79afd7e67d8951203231f6f1ccfc7b4a1f30d8d6cdb68e92755c80012414dbeb` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-sequence-verifiable-units/SKILL.md` | `upstream/skills/principle-sequence-verifiable-units/SKILL.md` | 0.15.50 @43fc4fd | `ab0cc331cf317c07bb0ed6dd13ee9f618338b36e4e851521977bc5c4a8d429e1` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-make-operations-idempotent/SKILL.md` | `upstream/skills/principle-make-operations-idempotent/SKILL.md` | 0.15.50 @43fc4fd | `76ad0a99b6ff2a05a159accfeee48412d62f62774eb8d05bbff26a1f3aa3eab5` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/skills/principle-guard-the-context-window/SKILL.md` | `upstream/skills/principle-guard-the-context-window/SKILL.md` | 0.15.50 @43fc4fd | `af0b9dd70b43628ce4a59a4d332e9d9ad055084e460f430e7a757495c627e81a` | keep（原文） | 上流原文（無改変）・`LICENSE` |
| `pstack/LICENSE` | `LICENSE` | 0.15.50 @43fc4fd | `bc957ca6bee02792566a1a028d105e02e247c6e77cf057061674273da77b200e` | keep（原文） | 上流原文（無改変）・自身 |

## 2. 原文に対応する手書きファイル

| 上流パス | 手書きの対応先 | 関係 | 由来・同梱 LICENSE |
| --- | --- | --- | --- |
| `pstack/skills/poteto-mode/SKILL.md` | `SKILL.md`、`muse-adapter.md` §1-2 | 入口と読み替え | 手書き（上流の引用・要約を含む、© kuhku、MIT）・`LICENSE` と `NOTICE.md` |
| `pstack/skills/poteto-mode/worker.md` | `muse-adapter.md` §2-3 | 反転と relay brief 固定前文 | 手書き（上流の引用・要約を含む、© kuhku、MIT）・`LICENSE` と `NOTICE.md` |
| `pstack/skills/poteto-mode/playbooks/{investigation,bug-fix,session-pickup,pause-safely,opening-a-pr}.md` | `playbooks/` の同名 overlay | 完了条件と証跡 | 手書き（上流の引用・要約を含む、© kuhku、MIT）・`LICENSE` と `NOTICE.md` |
| `pstack/skills/principle-*/SKILL.md`（6本） | `principles/INDEX.md` | 台帳 | 手書き（上流の引用・要約を含む、© kuhku、MIT）・`LICENSE` と `NOTICE.md` |

## 3. コピーしない主な項目

| 上流パス | 処置 | 理由（design） |
| --- | --- | --- |
| `pstack/skills/poteto-mode/playbooks/feature.md` | deferred（v0.2） | 上流 feature が arena を必須としており、v0.1 の役割分担では満たせない（§3） |
| `pstack/skills/arena/` | deferred（v0.2 以降） | quota は共有プール1つ。Codex との2案比較等で代替を検討（§2, §6） |
| `pstack/skills/swarm/` | deferred（v0.2 以降） | 同上（§2） |
| `pstack/skills/poteto-mode/scripts/watch-pr`（PR 監視 CLI）と `pstack/skills/poteto-mode/playbooks/babysit.md` | drop（v0.2 で babysit を relay-notify＋`gh` で代替） | 終了コード体系だけ run.md の phase 分類の参考にした（§2） |
| `pstack/automations/`（benny） | drop | 既存 CI と cross-review で代替（§2） |
| BugBot（`pstack/skills/poteto-mode/references/bugbot-triage.md`） | drop | 同上（§2） |
| `pstack/skills/setup-pstack/` | drop | 静的な roles 表＋external_agent_routing の preflight。設定ファイルへ自動で書かない（§2） |
| `pstack/skills/tdd/`、`pstack/skills/why/`、`pstack/skills/unslop/` | drop（スキルとして移植しない） | overlay に要点と参照行だけを置く（impl-notes の step 0 判断） |
| `pstack/skills/no-comments/`、`pstack/agents/`（comment-sicko 等） | drop | no-comments の観点を Codex レビューと Claude Code の提出前チェックに入れる（§2） |
| `pstack/skills/show-me-your-work/` | drop | run.md の decisions / evidence 欄で代替 |
| `pstack/skills/principle-*`（上記6本以外の18本） | drop（v0.1） | `principles/INDEX.md` の不採用表 |
| その他の playbook（shipping, autopilot-*, autonomous-run ほか） | deferred / drop | v0.1 の範囲は D1 の5本のみ（§3） |
