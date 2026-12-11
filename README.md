# 湯めぐりキャンプ場マップ（公開版）

関東＋静岡のオートキャンプ場を地図で探せるページです。`index.html` 1ファイルだけで動きます（データも中に入っています）。

- 地図：Leaflet＋国土地理院タイル
- 収録：40件（表示39件）／千葉・神奈川・埼玉・群馬・栃木・茨城・山梨・静岡
- 絞り込み：オートキャンプ場／温泉／行った／行きたい／設備
- ピンの色：自動（行った＝グレー、行きたい＝オレンジ、通常＝緑）＋手動6色

## GitHub Pages で公開する（Web画面だけでOK）

1. GitHub にログイン → 右上「＋」→ **New repository**
2. Repository name を `camp-map` などにして **Public** → **Create repository**
3. 作成後の画面で **uploading an existing file** をクリック
4. このフォルダの `index.html` と `README.md` をドラッグ＆ドロップ → **Commit changes**
5. リポジトリの **Settings → Pages**
6. Source: **Deploy from a branch** / Branch: **main** / Folder: **/(root)** → **Save**
7. 1〜2分後、`https://<ユーザー名>.github.io/camp-map/` が公開URLになります

そのURLを友達に送れば見てもらえます（ログイン不要）。

### コマンドで上げる場合

```bash
git init
git add index.html README.md
git commit -m "add campsite map"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/camp-map.git
git push -u origin main
```

そのあと Settings → Pages で Branch を `main` / `/(root)` に設定。

## 修正のしかた

### 1. キャンプ場の追加・編集（おすすめ）
Genspark 側のアプリ（湯めぐりキャンプ場マップ）で追加・編集するのが一番ラクです。データベースに保存され、追加フォームの入力チェックで既存と同じ項目が埋まります。
反映するときは、このチャットで「GitHub用に再出力して」と伝えてください。新しい `index.html` ができるので、GitHub の画面で **Add file → Upload files** から上書きコミットします（同じ名前なら置き換わります）。

### 2. index.html を直接なおす
`index.html` の下の方にある `<script type="application/json" id="seed">` の中がデータ本体（JSON 1行）です。

- 文言・料金の修正：エディタで施設名を検索して、その前後の `"price"` などを書き換える
- 追加：`{ ... }` をカンマで区切って1件追加（`id` は重複しない番号）
- 見た目・動き：同じファイル内の `<style>` と `<script>` を編集

編集したら GitHub で **Upload files**（または `git commit` → `git push`）。Pages は1分ほどで自動反映されます。

### 3. 反映の確認
GitHub の **Actions** タブ、または Settings → Pages の「Your site is live at …」を開いて再読み込み（スマホはキャッシュが残るのでスーパーリロード）。

## 注意点

- この公開版は**閲覧用**です。追加・編集・削除のボタンは出ません。
- 「行った／行きたい／ピンの色」は**見ている人のブラウザにだけ**保存されます（localStorage）。友達同士で共有はされません。
- みんなの「行った」を共有したい場合は、Supabase などのバックエンドをつなぐ必要があります（別途ご相談ください）。
- 写真は Wikimedia Commons などの外部URL、地図タイルは国土地理院を利用しています。施設情報は目安なので、料金・営業時間は各施設の公式サイトでご確認ください。
