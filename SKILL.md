---
name: yt-social
description: 將 YouTube 長影片（商業拆解、深度訪談、產業分析等）依照 VAE 寫審分離主流程（VAC-01），依序串接四個獨立原子技能（vsc-01-transcript、vsc-02-deconstruct、vsc-03-social-copy、vsc-04-auditor）產出高互動社群貼文，並於滿 2 輪未通過時強制轉人工閘門。當使用者提供 YouTube 網址並提及 yt-social、拆解腳本轉社群貼文、或要求把長影片轉成 FB/Threads/LinkedIn 爆款文時觸發。
---
# yt-social

本技能對應 `VAC-01`，負責編排 `YT-Social-Deconstructor`（MVP v1.1.0）的端到端狀態機，依序調用四個獨立原子技能，落實寫審分離與人工閘門控管。

## When to Use

- 使用者提供 YouTube 網址並加上 `yt-social` 觸發詞。
- 使用者要求將 YouTube 長影片端到端拆解並轉寫為社群平台貼文（FB 長文、Threads 串文或 LinkedIn 觀點文）。

## Workflow & State Machine（不可繞過路徑）

`vsc-01-transcript` -> `vsc-02-deconstruct` -> `vsc-03-social-copy` -> `vsc-04-auditor（唯讀獨立審查）` -> `Human Gate（人工閘門）`

- 角色分工：寫手執行 `vsc-01-transcript`、`vsc-02-deconstruct`、`vsc-03-social-copy`；唯讀獨立審查員執行 `vsc-04-auditor`；人類決策者負責 `Human Gate`。
- 嚴禁 `vsc-03-social-copy` 繞過 `vsc-04-auditor` 直達人工放行。
- 退回上限固定為 2 輪（`retry_count <= 2`）；滿 2 輪仍為 `REVISE` 時強制停止自動重修並轉人工閘門。

## Steps

0. 預設採陳俊宏教練式寫法。先讀 [寫作與工作規範](docs/author.md)，記下平台、目標讀者、要做的決定與驗收方式。缺讀者時依影片受眾暫定並在工作紀錄註明。新任務初始化 retry_count = 0，續作沿用已記錄的次數。每次交接更新紀錄，續作時先核對來源版本及上次退回原因。

1. 啟動 `vsc-01-transcript`（寫手）：來源不可讀或缺段時停止並索取補件，不憑標題代寫。取得並校對影片完整繁體中文逐字稿與時間軸，鎖定唯一事實來源。

2. 啟動 `vsc-02-deconstruct`（寫手）：將校對後逐字稿拆解為四大底層思考引擎、七幕劇腳本骨架與命中變體插件。

3. 啟動 `vsc-03-social-copy`（寫手）：以一個痛點串起證據、取捨與驗證，依目標平台產出五段式社群貼文草稿（含固定署名 `AI Coach 益力康陳董 × CGM Coach 血糖教練 | 2026 AI to Agent | 2027 AI to AGI Agent`）。

4. 派發獨立子代理執行 `vsc-04-auditor`（唯讀獨立審查員）：僅傳入校對逐字稿與貼文草稿，取得 `PASS` 或 `REVISE` 判定與四項紅線證據。若環境無獨立子代理，標示 `[自測，未經獨立審查]` 且不得代簽 `PASS`，停止自動流轉，交人工審查。

5. 依審查判定執行狀態流轉（Human Gate）：

- `PASS`：將七幕劇拆解、候選定稿與獨立審查報告送交人類審閱放行。
- `REVISE` 且 `retry_count < 2`：退回 `vsc-03-social-copy` 依 `revision_notes` 修改，`retry_count + 1` 後重送 `vsc-04-auditor` 複驗。
- 滿 2 輪仍為 `REVISE`（`retry_count == 2`）：強制停止自動重修，立即轉人工閘門（Human Gate），連同最新草稿與初審與兩次複驗紀錄交由人類裁決。

## Gotchas

- 嚴禁由同一個 Agent 自審自修，亦嚴禁 `vsc-04-auditor` 直接代改草稿。
- 嚴禁 `vsc-03-social-copy` 跳過 `vsc-04-auditor` 直接輸出定稿。
- 嚴禁超過 2 輪仍繼續自動重修；滿 2 輪必須交由人工閘門處理。
