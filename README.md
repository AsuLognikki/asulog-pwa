# 明日ログ PWA版

## 中身
- `index.html`: アプリ本体
- `manifest.webmanifest`: ホーム画面追加用の設定
- `service-worker.js`: オフライン用キャッシュ
- `icons/`: アイコン画像
- `server.command`: Macでローカル確認するための起動ファイル

## Macで確認
1. ZIPを解凍
2. `server.command` をダブルクリック
3. ブラウザで `http://localhost:8080` を開く

## iPhoneで確認（同じWi-Fi）
1. MacとiPhoneを同じWi-Fiにつなぐ
2. Macで `server.command` を起動
3. MacのIPアドレスを確認
   - システム設定 → Wi-Fi → 詳細 → IPアドレス
4. iPhoneのSafariで `http://<MacのIPアドレス>:8080` を開く
5. 共有 → ホーム画面に追加

## ちゃんとPWAとして確認したい場合
Service WorkerなどのPWA機能はHTTPS配信が基本です。
GitHub Pages、Netlify、Cloudflare Pagesなどにこのフォルダをアップロードして、HTTPSのURLで開いてください。

## 注意
ログデータはブラウザのlocalStorageに保存されます。
ブラウザのデータを削除するとログも消えます。
