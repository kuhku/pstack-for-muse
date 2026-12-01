# muse-adapter（上流用語 → Muse の仕組み 読み替え表）

上流原文（`upstream/` 配下、pstack 0.15.50 @43fc4fd）を読むときは、この表で語を置き換えて読む。原文は書き換えない。食い違いの一覧は `divergences.md`。

## 1. 用語の読み替え

| 上流（Cursor / poteto-mode） | Muse での対応 | 備考 |
| --- | --- | --- |
| Task / subagent / poteto-agent / Project worker | relay brief（Claude Code / Codex へ）または Muse の組み込み subagent | brief には該当 playbook overlay の抜粋と原則の完了条件だけを足す。全文は渡さない。worker.md 相当は下の「relay brief 固定前文」 |
| `Read <path>/worker.md before anything else.` | relay brief の固定前文（§3） | 上流 SKILL.md:20 |
| `/loop` | relay-notify のイベント駆動＋watchdog | bug-fix step 2 |
| control skill（`control-ui` / `control-cli`、cursor-team-kit） | brief で指定する repo の再現コマンド／テスト | bug-fix step 1。cursor-team-kit は © Cursor のため採らない |
| `architect` | v0.1 ではモコの計画段 | bug-fix step 3 |
| BugBot / automations | drop（既存 CI と cross-review で代替） | |
| Custom Mode（常駐の poteto-mode） | run.md（`SKILL.md` の「run.md」節） | 範囲と再開を記録で管理 |
| `/setup-pstack`・`pstack-models.mdc` | 静的な roles 表（`SKILL.md` の「役割」）＋ external_agent_routing の preflight | 設定ファイルへの自動書き込みはしない |
| モデル slug・reasoning level の指定（SKILL.md:88-96） | external_agent_routing の preflight で実効値を確認し run.md に記録 | 有料 API へのフォールバックなし |
| `interrogate` / second opinion | Codex クロスレビュー（review_filter） | 著者の結論を伏せる |
| `/deslop`（cursor-team-kit）・**no-comments** | Claude Code の提出前チェック＋Codex レビューの観点に no-comments を入れる | Comment Sicko 専用 agent は作らない |
| **unslop**（返答の文体） | 日本語の返答は「結論先行・根拠つき・飾りなし」を完了条件にする | 規則が英語向けのため skip 書式で記録 |
| **show-me-your-work**（decisions.tsv） | run.md の decisions / evidence 欄 | 別の TSV は作らない |
| todolist tool | run.md の phase / next と各 overlay の手順表 | |
| `agent-transcripts/`・cloud-agent URL | relay フォルダ（`~/relay/<relay-id>/`）・relay ledger・run.md | session-pickup step 1 |
| Babysit / Shipping / watch-pr | v0.1 対象外。PR 作成後は Codex レビュー待ちで停止 | v0.2 で relay-notify＋`gh` |
| arena / swarm | v0.2 以降 | quota は共有プール1つ |
| figure-it-out（該当なしの行き先） | 通常の relay 作業 | pstack を使わない |
| user / human / operator | 本人。連絡はモコ経由 | |

## 2. ゲート反転

上流の次の規則は Muse の人間のゲート（`SKILL.md`「人間のゲート」）と衝突するため、右列の Muse 規則に置き換える。

| 上流の位置 | 上流の規則（要旨） | 置き換える Muse 規則 |
| --- | --- | --- |
| worker.md:4 | kickoff の基準が全て。check・gate・sign-off・review round を足すな | 有効なゲートは relay brief に明示されたものと「人間のゲート」の5つ。brief に書かれていないゲートを実装者が勝手に足さないが、人間のゲートと Codex レビューは常に有効で、brief でも外せない |
| worker.md:7 | 人に質問を見せるツールを呼ぶな。戻せる選択は自分で決めて進め | 戻せる選択は自分で決めて run.md に理由を残す。判断が要る点（人間のゲート・範囲・受入条件の解釈）はモコ経由で本人に上げ、待つ間は独立した作業だけ続ける |
| worker.md:8 | PR は必ず ready で開け、draft にするな | PR は opening-a-pr overlay の終点規則に従う：本人の明示承認がある場合だけ作成し、作成後は Codex レビュー待ちで停止。承認済みの PR 作成では brief の明示指定（ready / draft）に従い、指定がなければ draft で作成する。ready への変更は自動で行わない |
| SKILL.md:76 | 戻せる作業と外部への行動（チームチャット・チケット更新・eval 起動）は聞かずに進めよ | 外部送信・チケットやチャットへの書き込み・課金が生じる起動は人間のゲート。本人の承認なしに行わない |
| SKILL.md:80 | 「止まるな」「寝る」「全自動で」等の指示があれば止まらず続けよ | この種の指示でも人間のゲートは解除されない。ゲートに当たったら停止し、phase を `merge-gate` 等にして待つ |

## 3. relay brief 固定前文（worker.md 相当）

pstack_mode の run から Claude Code / Codex に relay を出すとき、brief の冒頭に次を置く（上流 worker.md を Muse 規則に読み替えたもの）。

```
この作業は本人のための pstack_mode run（issue: <repo>#<番号>）の一部です。
- 受入条件は brief に書かれたものが全て。加えて人間のゲート（マージ・範囲変更・外部送信・本番/ステージング書き込み・設定変更）は常に有効で、ここに当たったら止まって報告する。
- 基準の明記が無ければ、base より悪くせず、自分のテストを通すこと。
- 不具合による停止判定では、この head で失敗する実行と、利用者が踏む不具合を扱う。base にもある問題は1行で報告。人間のゲート、独立レビュー待ち、brief の停止条件は別途適用する。
- 戻せる選択は自分で決め、何を選んだかと理由を報告する。判断が要る点は報告の「判断待ち」欄に1行ずつ書く。モコが run のダイジェストに積んで本人に上げ、待つ間は判断に依存しない作業だけ続ける。
- PR を作る場合は opening-a-pr overlay に従う。PR 作成と push はそれぞれ本人の明示承認が brief に記録されている場合だけ行い、作成後は Codex レビュー待ちで止まる。マージはしない。
- PR タイトル: `type(scope): subject`。本文は40行以内、見出し Why / What changed / Scope / Tradeoffs / Blast Radius / Verification（空の見出しは省く）。
- 証跡・長いログ・表は既定で relay フォルダに置き、本文からはパスで示す。PR コメントへの投稿は本人の別途の明示承認がある場合だけ。
- 提出前に自分の diff から不要なコメントを削る（no-comments）。自分の成果のレビューはしない。
```

## 4. gate 語彙 lint（定義）

design §4 の gate 語彙 lint を、次の照合として定義する。台帳は目視の参考ではなく、この照合の期待値。

- **照合対象**: `upstream/` 配下の全 `.md`（原文コピー）。取り込み候補の新しい原文にも同じ照合をかける。
- **語彙**（大文字小文字を区別しない、語頭一致）: `merge` `push` `deploy` `send` `auto` `ship` `land` `draft`。`auto` は Autonomy / autonomous / Autopilot を含む。
- **単位**: 語彙が1つ以上現れる「ファイル:行」。下の台帳は1行につき1行。
- **例外**: 例外の暗黙扱いはしない。非ゲートの用法（push back 等）も台帳に「非ゲート」として行を持つ。
- **合否**: 照合で見つかった「ファイル:行」のうち台帳に無いものが1件でもあれば**失敗**（取り込み停止）。台帳にあって原文に無い行も失敗（台帳が古い）。
- **実行**（skill フォルダで。読み取り専用）:

```
python3 -I - <<'EOF'
import re, pathlib
voc = re.compile(r"\b(merge|push|deploy|send|auto|ship|land|draft)", re.I)
base = pathlib.Path("upstream/skills")
hits = {f"{p.relative_to(base)}:{n}" for p in base.rglob("*.md")
        for n, line in enumerate(p.read_text().splitlines(), 1) if voc.search(line)}
ledger = set(re.findall(r"^\| `([^`]+:\d+)` \|", pathlib.Path("muse-adapter.md").read_text(), re.M))
print("unmatched:", sorted(hits - ledger)); print("stale:", sorted(ledger - hits))
raise SystemExit(1 if hits ^ ledger else 0)
EOF
```

### 台帳（`upstream/skills/` からの相対パス）

| 出現位置 | 語 | 受ける規則 |
| --- | --- | --- |
| `poteto-mode/SKILL.md:25` | Shipping UI | 読み替え表 control skill 行（再現コマンド）。出荷操作ではない |
| `poteto-mode/SKILL.md:27` | Landing a green stack / Shipping | v0.1 対象外。マージは本人（人間のゲート） |
| `poteto-mode/SKILL.md:74` | Autonomy（見出し） | 節全体を §2 の SKILL.md:76 / :80 反転で受ける |
| `poteto-mode/SKILL.md:78` | force-push, deploys | 上流でも停止対象。Muse では人間のゲート（本番書き込み・不可逆操作） |
| `poteto-mode/SKILL.md:80` | be fully autonomous | ゲート反転 SKILL.md:80 |
| `poteto-mode/SKILL.md:82` | push back | 非ゲート（意見の反論） |
| `poteto-mode/SKILL.md:88` | `auto`（モデル指定値） | 非ゲート。読み替え表 setup-pstack 行 |
| `poteto-mode/SKILL.md:110` | Autonomous run / Autopilot-full / Autopilot-stack / Shipping | v0.1 対象外（選択表に無い＝該当なし→通常 relay）。自律実行・自動着地の経路は持たない。マージは本人 |
| `poteto-mode/playbooks/bug-fix.md:5` | ship / shipped / ships | 非ゲート（修正に含める意） |
| `poteto-mode/playbooks/bug-fix.md:11` | lands | 非ゲート（履歴上の順序）。コミットは brief が許す場合だけ |
| `poteto-mode/playbooks/investigation.md:14` | Push back / Autonomy | 非ゲート（反論）。Autonomy 参照は §2 反転で受ける |
| `poteto-mode/playbooks/opening-a-pr.md:5` | landable | 非ゲート（単独で成り立つコミット） |
| `poteto-mode/playbooks/opening-a-pr.md:9` | `draft: false` / `--draft` | ゲート反転 worker.md:8。PR 作成・push は本人承認が要る（opening-a-pr overlay step 3） |
| `poteto-mode/playbooks/pause-safely.md:6` | no push unless you already had one out | 上流は「既に PR を出していれば例外」とする条件付きの禁止。Muse では停止のための PR 作成はしない。既存 PR への push も、opening-a-pr step 3 の push 承認がある場合だけ（例外を承認なしの許可として読まない） |
| `poteto-mode/playbooks/session-pickup.md:5` | pushed branch | 非ゲート（読むだけ） |
| `poteto-mode/playbooks/session-pickup.md:6` | landed | 非ゲート（取り込み済みの確認） |
| `poteto-mode/playbooks/session-pickup.md:7` | shipped | 非ゲート（完了済み作業） |
| `poteto-mode/playbooks/session-pickup.md:8` | ship a recommendation | 非ゲート（推奨の提出）。PR 化は opening-a-pr のゲートに従う |
| `poteto-mode/worker.md:7` | deploy, force-push | ゲート反転 worker.md:7 |
| `poteto-mode/worker.md:8` | draft | ゲート反転 worker.md:8 |
| `principle-sequence-verifiable-units/SKILL.md:13` | lands | 非ゲート（コミットの単独性） |

## 5. 月次の上流検知（手順）

読み取り専用の検知だけを行い、取り込みは人が判断する（design §4）。定期実行（cron）の設置はリリース時の運用作業で、この文書の範囲外。

1. 上流 clone で `git fetch` し、pin（43fc4fd）と上流 HEAD の差分を `pstack/` に限って一覧する：`git diff --stat 43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9 origin/main -- pstack/`。作業コピー・skill フォルダには書き込まない。
2. 変更パスを `upstream-map.md` と照合し、keep（原文コピー）・手書き対応先がある・不採用のいずれかに分ける。版（`pstack/.cursor-plugin/plugin.json` の version）も記録する。
3. keep 対象の変更ファイルについて、新しい原文に §4 の lint をかける（一時ディレクトリで）。
4. 結果を relay フォルダに報告し、人が tier を決める：**L1** 原文のみの変更で gate 語彙の増減なし（コピー差し替え＋sha256 更新）／**L2** overlay・adapter・INDEX の読み替えに触れる変更／**L3** gate 語彙の追加・変更、または §2 反転対象の行の変更。L2/L3 は review_filter の手順で扱う。
5. community port を参照する場合は、上流の差分と port 固有の差分・fork を分けて記録する（同期元が別）。v0.1 時点で port から取り込む行はない。
