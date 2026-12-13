# 『Pythonで始める 製造DXの実践』実行教材

著者：西城戸 亮  
副題：現場データの収集・見える化・自動化からAI活用まで

## ダウンロード

[v1.0.0 の教材ZIPをダウンロード](https://github.com/sunnishi/manufacturing-dx-book-materials/releases/download/v1.0.0/manufacturing_dx_code.zip)

ブラウザーからログインせずに取得できます。ZIPを展開すると `code` フォルダーがあります。`code/README.md` を開き、第3章の環境準備へ進んでください。Releases画面では **manufacturing_dx_code.zip** を選びます。自動表示される Source code のZIPとは異なります。

## 内容

- generate_data.py・workflow.py・verify.py：第3〜20章の通し実習（付録Aと同じプログラム）
- sample_data：架空設備M01・品種A01の12日分のCSV（events.csv・truth.csv）
- evidence：制作時の実行結果
- labs：実践編（第21〜28章）の実習プログラム12本。付録Aには収録していません
- templates：記入用帳票と変換設定

Python 3.10以降の標準ライブラリだけで動きます。追加のインストールは不要です。macOS・Python 3.12で verify.py と labs/verify_practice.py（15項目）の合格を確認しました。Windowsは未検証です。

## 利用について

すべて架空のデータです。設備には接続しません。コードと帳票は本書の学習・社内検討・改変に利用できます。実データを sample_data に置かないでください（generate_data.py が上書きします）。書籍本文と表紙はこの配布には含まれません。

SHA256SUMS.txt に教材ZIPの照合値を記載しています。
