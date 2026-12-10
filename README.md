# 仙台120円パッ区 陣取り戦況マップ

iPhoneのSafariでそのまま開いて使える、完全オフライン・超軽量Canvas描画の陣取り戦況可視化Webアプリです。

## ファイル構成
- `index.html`: アプリ本体（HTML / CSS / JavaScript を1ファイルに集約）
- `README.md`: GitHub Pages 公開手順書

## iPhoneで開けるようにする手順（GitHub Pages）

iPhoneの「ファイル」アプリで直接HTMLを開くとJavaScriptや保存機能が制限されるため、**GitHub Pages** でURL化してSafariで開きます。

1. GitHubで新しいリポジトリ（例: `sendai-120-map`、公開設定は `Public`）を作成します。
2. このZIP内の `index.html` と `README.md` をリポジトリのルート（一番上の階層）にアップロード（Commit）します。
3. リポジトリ画面上部の **Settings** → 左メニューの **Pages** を開きます。
4. **Build and deployment** の **Source** を `Deploy from a branch` にし、Branchを `main`（フォルダは `/ (root)`）に設定して **Save** を押します。
5. 1〜2分ほど待ってからページを再読み込みすると、画面上部に公開URL（`https://<ユーザー名>.github.io/sendai-120-map/`）が表示されます。
6. そのURLをiPhoneの **Safari** で開き、共有ボタンから **「ホーム画面に追加」** を選ぶとアプリのように全画面で起動できます。
