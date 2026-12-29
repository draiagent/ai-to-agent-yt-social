# VAD 系統架構與治理規格（v1.2.0）

## 1. 角色與權限邊界（寫審分離）

| 角色 | 對應技能 | 讀寫權限 | 禁止事項 |
| :--- | :--- | :--- | :--- |
| **寫手（Builder）** | `vsc-01-transcript`、`vsc-02-deconstruct`、`vsc-03-social-copy` | 產出逐字稿、拆解報告與貼文草稿 | 不得跳過 `vsc-04-auditor`；不得自評或代簽 `PASS` |
| **獨立審查員（Reviewer）** | `vsc-04-auditor` | **嚴格唯讀**（僅讀逐字稿與貼文草稿） | 嚴禁動筆改稿；嚴禁超範圍加扣分項 |
| **人類決策者（Human Gate）** | 人工放行 / 超限裁決 | 最終發布、手動修改或終止 | 掌控對外發布權限 |

## 2. 狀態機與停止條件

- **唯一主幹路徑**：`VSC-01 -> VSC-02 -> VSC-03 -> VSC-04 -> Human Gate`
- **退回條件**：`VSC-04` 任一紅線未過判定 `REVISE` 時，退回 `VSC-03` 依 `revision_notes` 修改並重送複驗。
- **退回上限與出口**：`retry_count <= 2`。當 `retry_count == 2` 仍判 `REVISE` 時，強制停止自動重修並立即轉入 **Human Gate**，由人類檢視最新草稿與初審與兩次複驗證據做最終裁決。
- **降級標示**：若執行環境不支援隔離子代理，輸出必須標註 `[自測，未經獨立審查]`，不可宣稱通過獨立審查。

## 3. 長影片腳本拆解方法論

### 四大底層思考引擎
1. 反直覺衝突與核心提問
2. 貫穿全片的超級隱喻或重構金句
3. 宏觀數據與微觀具象（一鏡到底案例）對照
4. 翻面診斷、多方換位與決策模擬

### 七幕劇腳本骨架
1. 鉤子定錨
2. 升維溯源
3. 系統拆解
4. 翻面診斷
5. 推演換位
6. 決策預判
7. 落地餘韻

### 四大高階變體插件（依影片屬性選配）
- 單一人物故事線
- 跨國正反對照組
- 先破三迷思開局
- 大企業數字轉小店帳本翻譯

## 4. v1.2.0 四套 GitHub 推理方法整合點

| 來源專案 | 核心機制 | 嵌入節點 |
| :--- | :--- | :--- |
| [ai-to-agent-munger-latticework](https://github.com/draiagent/ai-to-agent-munger-latticework) | 先立初判，再以邊際分析、產能與機會成本、逆向思維找出改判證據與待確認假設 | `VSC-03` 第 4 段【陳董跨領域觀點】 |
| [ai-to-agent-beginner-deep-learning-method](https://github.com/draiagent/ai-to-agent-beginner-deep-learning-method) | 共識層與爭議邊界層；一次一題、新情境遷移驗收 | `VSC-02` 第 5 步、`VSC-03` 第 5 段 |
| [ai-to-agent-fgm-ad-copywriter](https://github.com/draiagent/ai-to-agent-fgm-ad-copywriter) | Fact（去形容詞事實）→ Gap（切出缺口）→ Meaning（言外之意不硬塞） | `VSC-03` 第 1 段與第 5 段 |
| [ai-to-agent-textbook-check](https://github.com/draiagent/ai-to-agent-textbook-check) | 必要嗎、接得上嗎、看得懂嗎、問題解決了嗎、回答標題嗎、前後一致嗎 | `VSC-04` 紅線 4 |

單面吹捧或結構缺漏的影片，`VSC-02` 標註「原片缺失／證據缺口」，`VSC-03` 在第 3 段點破，`VSC-04` 紅線 2 與 3 核對是否分層。
