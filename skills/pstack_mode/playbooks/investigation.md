# investigation overlay（Muse 版）

原文: `../upstream/skills/poteto-mode/playbooks/investigation.md`（pstack 0.15.50 @43fc4fd）。読み替えは `../muse-adapter.md`。各手順は完了条件と証跡を run.md に記録するか、`Skipped in Muse: <step>. <reason>.` を書くまで未完了。

**読み取り専用**（原文 :5）。成果は引用つきの説明か推奨で、コード変更ではない。repo への書き込み・コミット・PR はしない。

**関わる原則**（使うなら本文を読む）: guard-the-context-window（大きな出力・長いファイル）、prove-it-works（主張を実物で確かめる）。

## step 1 コードをたどる

> 上流 :7 "Trace the code the question is about. For motivation questions, also route through the **why** skill."

- **why スキルの代わり**: 「なぜこうなっているか」の問いは記録から答える（git log / blame、PR の議論）。著者の記述を引用し、推測は推測と明記し、記録が答えない点はそう書く。
- **完了条件**: 問いに関わるコードの経路を実際に読んだ。主張ごとに `file:line` かコミット・PR の引用がある。大量の読み込みは subagent に回し、要約だけを本線に残した。
- **証跡**: 読んだファイルと行範囲の一覧、引用したコミット SHA・PR 番号。

## step 2 throughput checkpoint

> 上流 :8 "Throughput checkpoint stays one line: `throughput checkpoint: n/a, read-only investigation`."

- **完了条件**: run.md の evidence に `throughput checkpoint: n/a, read-only investigation` の1行がある。
- **証跡**: その1行。

## step 3 成果を書く

> 上流 :9 "Produce the output (Overview / Key Concepts / How It Works / Where Things Live / Gotchas), or a recommendation with a tradeoffs table if the request is a decision between alternatives."

- **完了条件**: 説明なら「概要 / 主要な概念 / 仕組み / 場所 / 注意点」の5見出し、選択肢の比較なら推奨とトレードオフ表がある。各主張に根拠か「測定 / 推測 / 仮説」のラベルがある。成果物は relay フォルダに置く。
- **証跡**: 成果物のパス。

## step 4 文体

> 上流 :10 "Apply the **unslop** skill to the reply."

- **Muse 置き換え**: run.md に `Skipped in Muse: investigation step 4 unslop. 規則が英語の文体向けで日本語の返答に直接当てはまらないため、結論先行・根拠つき・飾りなしを完了条件にする.` を書く。
- **完了条件**: 結論が先頭にある。根拠のない形容・決まり文句・水増しの段落がない。
- **証跡**: 不要（成果物そのもの）。

## 終点

> 上流 :12 "No PR, no babysit, no `architect` unless the investigation precedes a code change. If it does, hand back to the user and re-route to Bug fix or Feature."

- 調査がコード変更につながる場合は、ここで止めてモコに返す。bug-fix へ進むかは、その issue の opt-in と本人の判断で決める。feature に当たるものは v0.2 対象外として返す。
- 返答（上流 :14）: 調査の成果。「本当に大丈夫か」型の問いには根拠つきで本音の判断を書き、前提が誤っていれば反論する。
