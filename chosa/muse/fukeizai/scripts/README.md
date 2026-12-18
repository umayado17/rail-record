# scripts/（取得・OCR手順の記録）

## 1. 『不敬事件』PDFの取得（実施済み）

- 取得元: Wikimedia Commons のファイルページ
  - https://commons.wikimedia.org/wiki/File:NDL1281190_%E4%B8%8D%E6%95%AC%E4%BA%8B%E4%BB%B6_part1.pdf
  - https://commons.wikimedia.org/wiki/File:NDL1281190_%E4%B8%8D%E6%95%AC%E4%BA%8B%E4%BB%B6_part2.pdf
- 実ファイルは upload.wikimedia.org 上のハッシュパス配下。ファイルページの「Original file」リンクから取得する。
- 検証: `pdfinfo` で頁数（part1=100、part2=95）、`sha256sum` でハッシュ（00_status.md・sources.csv に記録）。
- ライセンス: Commons 上は Public domain 表示（日本の官庁刊行物・著作権保護期間満了）。

## 2. 頁画像の切り出し（実施済み）

- `pdftoppm -png -r 110 -f <頁> -l <頁> <pdf> /tmp/fukeizai/pg` で見開き画像化し、目視確認した。
- テキストレイヤーは無し（`pdftotext` は空）。

## 3. tesseract OCR（試行・不採用）

- tesseract 5.3.4、言語データ jpn / jpn_vert を導入して試行。
- 結果: 見開き・縦書き・旧字体の画像では空出力が多く、頁によっては処理が極端に遅く、本VM（共有CPU）での全頁処理は実用的でなかった。全文OCRは不採用。
- 単頁・横組み部分（統計表等）では部分的に読めるが、事件抽出の主手段にはしない。

## 4. Azure AI Vision Read OCR（検証済み・本格適用は次回）

- 接続: `~/workspace/custom-connectors/custom.azure-ai-vision/`（リソース 4doku-vision）。ヘルパー `bin/azure_ai_vision.py ocr --image <file>`。
- 目次頁1枚で検証: 人名・年次・頁番号を概ね正確に読み、縦書き日本語に有効だった。
- 本格適用の設計（第8輯本文スクリーニング用）:
  1. `pdftoppm -r 200` で全頁を見開き画像化（約195枚）。
  2. 見開きを左右に分割して単頁化（約390枚）。
  3. ヘルパーで順次OCR（無料枠: 20 calls/min、月5,000 calls。第8輯全頁で約390 calls に収まる）。
  4. テキストを頁番号付きで保存し、「陵」「神宮」「墓」「瞰」「見下」「撮影」「写生」「侵入」等で一次抽出。
  5. ヒット頁とその前後は必ず原本画像を目視確認する。OCRでヒットしないことを「該当なし」の根拠にしない。

## 5. 注意

- 一時ファイルは /tmp のみ（成果物は GitHub `chosa/muse/fukeizai/`）。
- NDLデジタルコレクション由来資料の再配布可否は資料ごとに備考する（本資料はパブリックドメイン）。
