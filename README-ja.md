# itk-jinsb 修正版ソース

jinsbのソース形式（本家 source_template / tools/make_source.py 準拠）に作り直したもの。

## 置き換え手順
1. リポジトリの `repo.json` をこの `repo.json` に置き換える
2. `packages/com.sasaki.xhello-1.0.json` をリポジトリの `packages/` に置く
   （旧 `packages/ellekit/` と `packages/neofreebird/` はjinsbからは使えないので削除してよい）
3. jinsbで旧ソースを削除してから、ソースアドレスとして次を追加し直す
   https://raw.githubusercontent.com/l-ituki8000/itk-jinsb/main/
4. AppsタブでXを選び、"X Hello (test)" をInject。ログに
   `itk-jinsb: X Hello test tweak is running` が出れば配布経路は正常

## 形式の要点
- repo.json の各packageには `"file": "packages/<id>-<version>.json"` と
  そのファイルの `"sha256"` が必須。これが無いと
  「source does not say where the package is」になる
- パッケージ本体JSONには tweak.js の中身が `"script"` として入る
- jinsbのソースで配れるのはJavaScriptのスクリプトtweakだけ。
  .debや.dylib（ElleKit / BHTwitter）はこの経路ではインストールできない
