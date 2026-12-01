# リリース手順（pstack_mode）

v0.1 は installer なし。タグ付きリリースの `skills/pstack_mode/` を `~/workspace/custom-skills/pstack_mode/` に手動でコピーする（design §1 D3）。manifest（`skills/pstack_mode/.pstack-install.json`）で配布内容を検証する。

## 1. manifest 生成コマンド

repo ルートで実行する。skill フォルダ内の全ファイルの sha256 を記録し、manifest 自身（ルートの `.pstack-install.json` のパスだけ）は `"self"` とする。生成中の一時ファイル（ルートの `.pstack-install.json.tmp`）は除外する。一時ファイルに書いてから rename する。

```sh
python3 -I - <<'EOF'
import hashlib, json, os, subprocess
root = "skills/pstack_mode"
name = ".pstack-install.json"
tmpname = name + ".tmp"
files = sorted(p for p in (os.path.relpath(os.path.join(d, f), root)
                           for d, _, fs in os.walk(root) for f in fs)
               if p not in (name, tmpname))
sha = {p: hashlib.sha256(open(os.path.join(root, p), "rb").read()).hexdigest() for p in files}
sha[name] = "self"
manifest = {
    "skill": "pstack_mode",
    "version": "0.1.0",
    "repo": "kuhku/pstack-for-muse",
    "repo_commit": subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip(),
    "upstream": {"repo": "cursor/plugins", "path": "pstack", "version": "0.15.50",
                 "commit": "43fc4fd50d73f4f32cca95cf8563a4c7b24b80c9"},
    "files": sha,
}
tmp = os.path.join(root, tmpname)
with open(tmp, "w") as fh:
    json.dump(manifest, fh, indent=2, ensure_ascii=False); fh.write("\n")
os.replace(tmp, os.path.join(root, name))
print(len(sha), "entries, repo_commit", manifest["repo_commit"])
EOF
```

`repo_commit` は生成時の HEAD。manifest は自身を含むコミットの SHA を持てないので、「manifest だけを足す子コミットの親」（＝配布内容を確定したペイロードコミット）を指す。

## 2. リリースの順序

1. **ペイロードコミット**: skill フォルダの manifest 以外の全変更（と repo の他の変更）をコミットする。この時点で `skills/pstack_mode/` の manifest 以外の内容が確定する。作業ツリーが clean であることを確認する（`git status --porcelain` が空）。
2. **manifest 生成**: §1 のコマンドを、ペイロードコミットを HEAD にした状態で**一度だけ**実行する。`repo_commit` がペイロードコミットを指す。
3. **manifest だけの子コミット**: `git add skills/pstack_mode/.pstack-install.json` だけをコミットする。
4. **タグ**: その子コミットにタグ（例 `v0.1.0`）を付ける。
5. 途中で配布内容を直したら 1 からやり直す（親が動くので manifest も再生成）。「コミットのたびに再生成」はしない。

push・タグの push・リリース公開は本人の承認事項（人間のゲート）。

## 3. 検証

タグ `T` について、次をすべて確認する。

```sh
T=v0.1.0
M=skills/pstack_mode/.pstack-install.json
# (1) タグの親 = repo_commit
test "$(git rev-parse "$T^")" = "$(git show "$T:$M" | python3 -I -c 'import json,sys; print(json.load(sys.stdin)["repo_commit"])')"
# (2) 親とタグの差分は manifest だけ
test "$(git diff --name-only "$T^" "$T")" = "$M"
```

配置後（コピー先 `DEST=~/workspace/custom-skills/pstack_mode`）は、manifest の全相対パスとハッシュ、および過不足を確認する。

```sh
DEST=~/workspace/custom-skills/pstack_mode
python3 -I - "$DEST" <<'EOF'
import hashlib, json, os, sys
dest = sys.argv[1]
m = json.load(open(os.path.join(dest, ".pstack-install.json")))["files"]
bad = [p for p, h in m.items() if h != "self" and
       (not os.path.isfile(os.path.join(dest, p)) or
        hashlib.sha256(open(os.path.join(dest, p), "rb").read()).hexdigest() != h)]
on_disk = {os.path.relpath(os.path.join(d, f), dest) for d, _, fs in os.walk(dest) for f in fs}
extra = sorted(on_disk - set(m))
print("mismatch:", bad); print("extra:", extra)
sys.exit(1 if bad or extra else 0)
EOF
```

`extra` に出たファイルは利用者の手製ファイルの可能性があるので、消さずに報告する。

## 4. 配置スモーク（チェックリスト）

配置のたびに次を確認し、結果を relay フォルダに残す（design §1）。

- [ ] **入口が1件だけ発見される**: スキル検索で `pstack_mode` が1件だけ解決される。`upstream/skills/*/SKILL.md`（上流の frontmatter つき原文）が別スキル（poteto-mode・principle-*）として見えていない。
- [ ] **明示起動と issue opt-in の両方から入口を解決できる**: `skill.yaml` は `include_in_prompt: false`。この設定で明示起動・issue opt-in のどちらかの経路が失われるなら、true に戻して記録する。その場合は opt-in なしで読み込み・実行に入らないことを確認する。
- [ ] **解決された絶対パスと版**: 解決された入口の絶対パスが `~/workspace/custom-skills/pstack_mode/SKILL.md` で、manifest の `version` が 0.1.0、`repo_commit` がタグの親と一致する。
- [ ] **参照の解決**: `SKILL.md` の選択表の overlay 5本、`principles/INDEX.md`、INDEX が指す原則6本、各 overlay が指す上流原文が実在する（§3 の配置後検証で mismatch・欠損 0）。
- [ ] **同名の旧版・手製コピーの検知**: custom-skills 配下に `pstack_mode` 以外の名前で同じ内容のフォルダ（`pstack-mode`、`pstack`、`poteto-mode` 等）や旧版が残っていない。manifest の無い同名フォルダは手製とみなす。
- [ ] **利用者の配置を優先**: 衝突があれば上書きせずに止め、本人に上げる。暗黙に上書き・削除しない。
