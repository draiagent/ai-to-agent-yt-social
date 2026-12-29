# ai-to-agent-yt-social（YT-Social-Deconstructor MVP）

<table>
<tr><th width="50%">1/6　VAC-01 長影片轉社群工作流</th><th width="50%">6/6　陳董跨領域觀點 × 四大推理法</th></tr>
<tr><td><a href="cards/01_VAC-01_workflow.jpg"><img src="cards/01_VAC-01_workflow.jpg" width="100%" alt="VAC-01 長影片轉社群工作流"></a></td><td><a href="cards/06_chairman_perspectives.jpg"><img src="cards/06_chairman_perspectives.jpg" width="100%" alt="陳董跨領域觀點 × 四大推理法"></a></td></tr>
</table>

<table>
<tr><th width="25%">2/6　VSC-01<br>逐字稿校對</th><th width="25%">3/6　VSC-02<br>七幕劇拆解</th><th width="25%">4/6　VSC-03<br>社群改寫</th><th width="25%">5/6　VSC-04<br>獨立審查</th></tr>
<tr><td><a href="cards/02_VSC-01_transcript_skill.jpg"><img src="cards/02_VSC-01_transcript_skill.jpg" width="100%" alt="VSC-01 逐字稿校對"></a></td><td><a href="cards/03_VSC-02_deconstruct_skill.jpg"><img src="cards/03_VSC-02_deconstruct_skill.jpg" width="100%" alt="VSC-02 七幕劇拆解"></a></td><td><a href="cards/04_VSC-03_social_copy_skill.jpg"><img src="cards/04_VSC-03_social_copy_skill.jpg" width="100%" alt="VSC-03 社群改寫"></a></td><td><a href="cards/05_VSC-04_auditor_skill.jpg"><img src="cards/05_VSC-04_auditor_skill.jpg" width="100%" alt="VSC-04 獨立審查"></a></td></tr>
</table>

點選圖卡可查看大圖 · [主流程操作說明](SKILL.md)

以 **VAE（Visual Agent Engineering）** 四層架構（`VAD / VSA / VAC / VSC`）打造的 YouTube 長影片拆解與高互動社群貼文轉譯專案。將 30 至 90 分鐘長影片，透過嚴格「寫審分離」流程轉化為結構化教學拆解與可直接發布的五段式社群貼文。

## v1.2.0｜四套 GitHub 方法論融合

在 v1.1.0 教練式寫作之上，把陳董的四套思考與檢查方法嵌入各站，強化拆解深度、個人跨領域觀點與結尾互動留白。

| 來源專案 | 核心機制 | 嵌入節點 |
| :--- | :--- | :--- |
| [ai-to-agent-munger-latticework](https://github.com/draiagent/ai-to-agent-munger-latticework) | 邊際分析、產能與機會成本、逆向思維、改判證據與待確認假設 | `vsc-03-social-copy` 第 4 段【陳董跨領域觀點】 |
| [ai-to-agent-beginner-deep-learning-method](https://github.com/draiagent/ai-to-agent-beginner-deep-learning-method) | 共識模型＋爭議邊界、新情境遷移驗收 | `vsc-02-deconstruct` 邊界層、`vsc-03-social-copy` 結尾留白 |
| [ai-to-agent-fgm-ad-copywriter](https://github.com/draiagent/ai-to-agent-fgm-ad-copywriter) | Fact → Gap → Meaning | `vsc-03-social-copy` 開頭缺口與結尾餘韻 |
| [ai-to-agent-textbook-check](https://github.com/draiagent/ai-to-agent-textbook-check) | 必要嗎、接得上嗎、看得懂嗎、問題解決了嗎、回答標題嗎、前後一致嗎 | `vsc-04-auditor` 紅線 4 |

## 陳董會先問哪個問題？

「接了能增加營收」和「接了能多賺多少」中間，還差一張成本表。這一版讓寫手先找出讀者要做的決定，再用原片證據說明取捨，最後給一個可以驗證的行動。

[寫作與工作方式](docs/author.md) · [急單五段貼文與退回示範](examples/coach.md)

圖卡更新為 6 張一套（`1/6`～`6/6`）：1/6、3/6～5/6 改為 v1.2.0 內容，新增 6/6【陳董跨領域觀點 × 四大推理法】。署名、開場與審查細則以 v1.2.0 文字技能為準。主流程預設啟用，無須額外提示詞。

## VAE 四層架構總覽

| 層級 | 定位 | 本專案對應檔案 |
| :--- | :--- | :--- |
| **VAD**（Visual Agent Design） | 角色邊界、狀態機拓撲、退回上限與人工閘門 | `docs/vad-architecture.md` |
| **VSA**（Visual Style Agent） | 視覺風格規範，確保全系列圖卡 100% 一致 | `docs/vsa-style-guide.md` |
| **VAC**（Visual Agent Card） | 端到端工作流主控圖卡與編排技能 | `SKILL.md`、`cards/01_VAC-01_workflow.jpg` |
| **VSC**（Visual Skill Cards） | 四個單一職責、可獨立複用的原子技能與圖卡 | `skills/vsc-01~04/SKILL.md`、`cards/02~05_VSC-*.jpg`、`cards/06_chairman_perspectives.jpg` |

## 核心流程狀態機（VAC-01）

```mermaid
flowchart TD
    S1["VSC-01 逐字稿校對 (寫手)"] --> S2["VSC-02 七幕劇與邊界拆解 (寫手)"]
    S2 --> S3["VSC-03 FGM貼文＋陳董觀點＋留白 (寫手)"]
    S3 --> S4["VSC-04 唯讀獨立審查＋六問 (隔離審查員)"]
    S4 -- "PASS" --> HG["Human Gate 人工裁決"]
    S4 -- "REVISE (retry < 2)" --> S3
    S4 -- "REVISE (滿 2 輪強制停止)" --> HG
```

## 專案目錄結構

```text
ai-to-agent-yt-social/
├── README.md
├── CHANGELOG.md                          # 版本紀錄
├── SKILL.md                              # 主流程編排技能（yt-social / VAC-01）
├── docs/
│   ├── author.md                         # 陳董寫作與工作方式、交接紀錄
│   ├── release.md                        # v1.2.0 Release Notes
│   ├── vad-architecture.md               # VAD 狀態機、七幕劇與四套方法論整合點
│   └── vsa-style-guide.md                # VSA 視覺規範與動態配圖張數
├── skills/                               # 四個獨立原子技能（相容 Gemini / Codex / Antigravity）
│   ├── vsc-01-transcript/SKILL.md
│   ├── vsc-02-deconstruct/SKILL.md
│   ├── vsc-03-social-copy/SKILL.md
│   └── vsc-04-auditor/SKILL.md
├── cards/                                # 6 張 2K 4:5 VSA 視覺圖卡（1/6 ~ 6/6）
│   ├── 01_VAC-01_workflow.jpg
│   ├── 02_VSC-01_transcript_skill.jpg
│   ├── 03_VSC-02_deconstruct_skill.jpg
│   ├── 04_VSC-03_social_copy_skill.jpg
│   ├── 05_VSC-04_auditor_skill.jpg
│   └── 06_chairman_perspectives.jpg # 陳董跨領域觀點 × 四大推理法
└── examples/
    ├── coach.md                          # 急單五段貼文與退回示範
    └── golden-set-notes.md               # 6 支實測長影片基準對照集（含跨頻道壓力測試）
```

## 快速上手

在能讀取專案檔案的 Agent 中載入 [主流程](SKILL.md)，保留 skills 子目錄。請提供可使用的字幕或附時間碼逐字稿。若無法取得完整來源，請先補件。未提供獨立審查環境時，只能標示自測。

**示範指令**　請用 yt-social 將我附的訪談逐字稿改寫成 Threads 串文，保留原片時間碼供核對。

預期收到七幕拆解（含共識與爭議邊界）、含【陳董跨領域觀點】的五段貼文及四項審查結果。通過後由本人決定是否發文。兩次重修仍未通過時，保留退回原因並交人工裁決。

| 工作 | 操作文件 | 視覺指引 |
|---|---|---|
| 逐字稿校對 | [技能](skills/vsc-01-transcript/SKILL.md) | [圖卡](cards/02_VSC-01_transcript_skill.jpg) |
| 七幕劇拆解 | [技能](skills/vsc-02-deconstruct/SKILL.md) | [圖卡](cards/03_VSC-02_deconstruct_skill.jpg) |
| 社群改寫 | [技能](skills/vsc-03-social-copy/SKILL.md) | [圖卡](cards/04_VSC-03_social_copy_skill.jpg) |
| 獨立審查 | [技能](skills/vsc-04-auditor/SKILL.md) | [圖卡](cards/05_VSC-04_auditor_skill.jpg) |
| 陳董跨領域觀點 | [寫作規範](skills/vsc-03-social-copy/SKILL.md) | [圖卡](cards/06_chairman_perspectives.jpg) |

[架構](docs/vad-architecture.md) · [風格](docs/vsa-style-guide.md) · [回歸案例](examples/golden-set-notes.md) · [版本紀錄](CHANGELOG.md) · [發布資料](docs/release.md) · [參與方式](CONTRIBUTING.md) · [授權](LICENSE)

### 日常觸發方式
- **全流程（預設 FB 長文）**：`https://youtu.be/<影片ID>，yt-social`
- **指定平台**：`https://youtu.be/<影片ID>，yt-social，改寫成 Threads 串文` 或 `LinkedIn`
- **單站呼叫**：於 Antigravity / Codex / Gemini 中直接引用對應 `skills/vsc-XX-*/SKILL.md`（例如僅執行 `vsc-04-auditor` 審查現有貼文草稿）。


---
AI Coach 益力康陳董 × CGM Coach 血糖教練 | 2026 AI to Agent | 2027 AI to AGI Agent
