# Older Maide 公式サイト（GitHub Pages用）

## 置き方
1. GitHubでリポジトリを作る（例: `older-maide`）
2. このフォルダの `index.html` をリポジトリの直下に置く
3. リポジトリの Settings → Pages → Source を `Deploy from a branch`、Branch を `main` / `(root)` にする
4. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で開ける

## 更新の仕組み（Muse不要）
- 開催日：公開Googleカレンダー `oldermaide@gmail.com` から自動で読み込みます
- キャスト・お知らせ：「Older Maide サイト更新用」スプレッドシートから自動で読み込みます
  - https://docs.google.com/spreadsheets/d/10KQfExNYFHu406nVccqSCciOQOyDg9XnJOBP2FvHqQA/edit
  - シートの共有は「リンクを知っている全員（閲覧者）」のままにしてください
- キャスト写真：シートの「写真ファイルID」列に、DriveのファイルIDでも共有URLでも入れられます。写真ファイルは「リンクを知っている全員（閲覧者）」で共有してください

## 注意
- `index.html` は画像を埋め込んだ1ファイル完結型です（約2.1MB）
- 見た目や文面を変えたいときは、Muse側のサイトを直して再書き出しするか、`index.html` を直接編集してください
