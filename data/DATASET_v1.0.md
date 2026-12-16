# Dataset v1.0｜正式 4H 資料集說明

- 資料集版本：v1.0
- 狀態：FROZEN／唯讀
- 最終驗收：PASS
- 市場：Binance USD-M Futures
- 週期：4H
- 標的：BTCUSDT、ETHUSDT、SOLUSDT、XRPUSDT、TRXUSDT

## 1. Google Drive 位置
正式資料集根目錄：

`/content/gdrive/MyDrive/MRX_4H/datasets/v1.0/`

正式行情 CSV：

`/content/gdrive/MyDrive/MRX_4H/datasets/v1.0/crypto/`

檔案：
- `BTCUSDT_4h_um.csv`
- `ETHUSDT_4h_um.csv`
- `SOLUSDT_4h_um.csv`
- `XRPUSDT_4h_um.csv`
- `TRXUSDT_4h_um.csv`

## 2. 已確認的驗收結果
- 五個標的均通過來源檢查與最終資料集檢查。
- 總 K 線數：74,539。
- 修復新增 K 線：90（SOL、XRP、TRX 各 30）。
- 官方 ZIP 數量：15，CRC 檢查全部 PASS。
- 複製至正式資料集後，各 CSV SHA256 與來源完全一致。
- 原始 CSV 與候選 CSV 均未修改。
- 凍結程序最終狀態：PASS。

## 3. 凍結資料集內檔案
- `crypto/BTCUSDT_4h_um.csv`
- `crypto/ETHUSDT_4h_um.csv`
- `crypto/SOLUSDT_4h_um.csv`
- `crypto/XRPUSDT_4h_um.csv`
- `crypto/TRXUSDT_4h_um.csv`
- `dataset_manifest.csv`
- `dataset_manifest.json`
- `repair_record.csv`
- `official_zip_manifest.csv`
- `SHA256SUMS.txt`

## 4. 使用規則
1. 所有研究程式只能讀取 Dataset v1.0，不得覆寫、刪除、重新整理或修補。
2. 指標、訊號、回測輸出必須另存於資料集目錄以外的位置。
3. 若日後發現資料錯誤，不得直接改動 v1.0；應建立新資料集版本、保留舊版並重新執行完整驗收。
4. 每次回測及研究報告須記錄資料集版本。
5. 資料完整性 PASS 只代表資料通過指定檢查，不代表策略有效或獲利。

## 5. 完整性資訊的限制
本文件記錄凍結程序的驗收摘要。逐檔 SHA256、各標的列數與時間範圍的精確值，應以正式資料夾內的 `dataset_manifest.csv`、`dataset_manifest.json` 與 `SHA256SUMS.txt` 為準；本文件不重褄或猜測未列出的雜湊值。
