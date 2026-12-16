# MRX_4H

本儲存庫專門管理 MRX 的 4 小時（4H）研究，與既有日線研究分開管理。

## 研究文件
- [研究總計畫](PLAN.md)
- [研究紀錄](RESEARCH_LOG.md)
- [版本變更紀錄](CHANGELOG.md)
- [Dataset v1.0 資料集說明](data/DATASET_v1.0.md)
- [Route A：全新 4H 策略](specifications/A_NEW_4H_v1.0.md)
- [Route B：日線策略遷移至 4H](specifications/B_DAILY_MIGRATION_v1.0.md)

## 核心原則
1. Route A、Route B 獨立研究、獨立回測、獨立報告。
2. Dataset v1.0 為唯讀，不得覆寫或修補。
3. 策略規則、參數、資料版本與測試期間均須版本化。
4. 第一階段績效標示 Gross Return（未扣交易成本），不可稱為淨績效。
5. 實際使用前仍須完成成本測試與前向觀察。
