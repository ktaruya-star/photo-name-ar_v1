# 集合写真・名前AR試作品

## 内容
- `index.html` : スマートフォンのブラウザで動くWebARページ
- `assets/target-photo.webp` : 認識対象として登録する元写真
- `assets/names-overlay.png` : Excelの楕円図形から抽出したA～U（Nを除く）の位置を使った透明画像
- `targets.mind` : 下記手順で作成して、このフォルダー直下に置くファイル（未作成）

## 1. 認識ファイル targets.mind を作る
1. PCでMindAR Image Targets Compilerを開く：
   https://hiukim.github.io/mind-ar-js-doc/tools/compile/
2. `assets/target-photo.webp` をアップロードして Start。
3. 処理後、Downloadで `targets.mind` を保存。
4. 保存した `targets.mind` を、このREADMEと `index.html` があるフォルダー直下に置く。

## 2. Webサイトとして公開
カメラ利用にはHTTPSが必要です。GitHub Pages等のHTTPS対応ホスティングに、このフォルダーの中身を配置してください。
公開後、スマートフォンで `index.html` のURLを開き、「カメラを起動」を押します。

## 3. 注意
- まずは元写真を壁に掲示した状態で認識できるかテストしてください。ガラス反射、照明、写真の解像度、撮影距離で認識性能が変わります。
- 現在はExcelの円の中心にA～U（Nを除く）を表示する試作です。実名に置き換える場合は、名前レイヤーを作り直します。
- 本試作はMindAR/A-FrameをCDNから読み込みます。利用にはインターネット接続が必要です。
- 写真と氏名は個人情報です。公開前に本人の同意とアクセス制限を確認してください。

## 位置データ
Excelの図形描画から20個の楕円の中心と文字を読み取り、写真と同じ比率の透明PNGに配置しています。
