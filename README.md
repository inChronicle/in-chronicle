# In Chronicle 公式サイト（試作版0.5）

白黒コピーで印刷して遊べるオリジナルカードゲーム『In Chronicle（イン・クロニクル）』の公式サイトです。
GitHub Pages で公開する前提の静的サイト一式です。

## 中身

- `index.html`：トップページ（紹介、印刷シート、カード一覧、保護者・先生向け案内）
- `play.html`：ブラウザ版（AI対戦・デッキ構築。単体ファイルで完結）
- `rules.html`：ルール15項目と用語集
- `decks.html`：おすすめデッキ3種
- `license.html` / `LICENSE.md`：利用ライセンス
- `print/`：印刷シートPDF、パラレル作成用テンプレートPDF、ルールPDF
- `assets/`：ロゴとカード画像（No.01〜18）
- `style.css`：共通スタイル

## 公開手順（GitHub Pages）

1. GitHubアカウントを作成する（未作成の場合）。アカウント名がURLの一部になります（例：`https://アカウント名.github.io/リポジトリ名/`）。
2. 新しいリポジトリを作成する（Public）。名前はURLになるので短く分かりやすく（例：`in-chronicle`）。
3. このフォルダの中身をリポジトリ直下にアップロードする。
   - ブラウザから：リポジトリ画面の「Add file」→「Upload files」でドラッグ＆ドロップ。
   - gitコマンドから：`git init` → `git add .` → `git commit` → `git remote add origin ...` → `git push -u origin main`。
4. リポジトリの Settings → Pages を開き、Source を「Deploy from a branch」、Branch を `main` / `(root)` にして保存する。
5. 数分待つと `https://アカウント名.github.io/リポジトリ名/` で公開されます。HTTPSは自動で有効になります。
6. 独自ドメインを使う場合は、ドメイン取得後に Settings → Pages → Custom domain に入力し、DNSにCNAMEレコードを設定します（任意）。

## 更新のしかた

- カードやシートを差し替えたら、該当ファイルを上書きアップロード（またはpush）するだけで反映されます。
- `play.html` はHTML版の最新ビルドをコピーして差し替えてください。
- 印刷シートPDFは `print/` の同名ファイルを差し替えてください。リンクは相対パスのまま変わりません。

## 注意

- 試作版0.5の内容です。カードの数値・効果、ルールは今後変わることがあります。
- 利用条件は `LICENSE.md` を参照してください。
