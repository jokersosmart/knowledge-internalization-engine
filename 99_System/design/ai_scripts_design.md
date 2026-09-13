# 知識內化引擎 AI 腳本規劃 (AI Scripts Design)

本文件詳細規劃了驅動「知識內化引擎」的四個核心 AI 腳本。這些腳本將透過 GitHub Actions 每日定時執行，或透過 Bot 觸發，負責將靜態的 Markdown 筆記轉化為動態的學習生態系。

## 1. 系統架構與執行環境

- **執行環境**：Python 3.11+ 或 Node.js 20+
- **排程機制**：GitHub Actions (Cron jobs)
- **AI 模型**：OpenAI API (GPT-4o) 或 Claude 3.5 Sonnet (透過 API)
- **資料來源**：GitHub Repository 中的 Markdown 檔案
- **狀態儲存**：Markdown 檔案的 YAML Frontmatter

## 2. 核心腳本規劃

### 2.1 自動分類引擎 (`auto_classifier.py`)

**目標**：解決「知識囤積」的第一步，將 `00_Inbox` 中的雜亂筆記自動歸類到 `01_Input_Data` 的適當資料夾，並加上標籤。

**執行邏輯**：
1. 讀取 `00_Inbox` 目錄下的所有 `.md` 檔案。
2. 提取檔案內容（若為網址，則先抓取網頁摘要）。
3. 呼叫 LLM API，傳入現有的資料夾結構與標籤庫。
4. LLM 回傳建議的目標路徑、標題與標籤 (JSON 格式)。
5. 腳本將檔案移動至目標路徑，並在檔案開頭插入標準的 YAML Frontmatter。
6. 若 LLM 判斷該筆記與現有知識高度重疊，則建議合併。

**Prompt 範本**：
```markdown
你是一個專業的知識管理助理。請分析以下筆記內容，並根據現有的資料夾結構，決定它應該放在哪裡。
現有資料夾：[Data_Analysis, Thinking_Models, Marketing, ...]
請回傳 JSON 格式：
{
  "target_folder": "Thinking_Models",
  "suggested_title": "McKinsey_MECE_Principle",
  "tags": ["mckinsey", "problem_solving"],
  "summary": "一句話總結這篇筆記的核心概念"
}
```

### 2.2 間隔複習排程器 (`sm2_scheduler.py`)

**目標**：基於 SM-2 演算法，每日計算哪些知識點需要複習，並生成當日的複習清單。

**執行邏輯**：
1. 掃描 `02_Practice` 與 `03_Library` 目錄下所有包含 YAML Frontmatter 的檔案。
2. 讀取 `next_review` 日期。若日期 <= 今天，則將該檔案加入今日複習清單。
3. 透過 Discord/Telegram Bot 將清單推送給 Joker。
4. 當 Joker 完成複習並給出評分 (0-5) 後，Bot 呼叫此腳本更新該檔案的 `ef` (Easiness Factor)、`interval` 與 `next_review`。
5. 若 `interval` > 90 天且連續兩次評分 >= 4，自動將狀態改為 `#status/library`，並移動檔案至 `03_Library`。

**SM-2 核心演算法實作參考** [1]：
```python
def calculate_next_review(quality: int, repetitions: int, ef: float, interval: int):
    if quality < 3:
        repetitions = 0
        interval = 1
    else:
        if repetitions == 0:
            interval = 1
        elif repetitions == 1:
            interval = 6
        else:
            interval = round(interval * ef)
        repetitions += 1
    
    ef = ef + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
    if ef < 1.3:
        ef = 1.3
        
    return repetitions, ef, interval
```

### 2.3 SCAMPER 創意提問器 (`scamper_generator.py`)

**目標**：當 Joker 學習新概念時，主動尋找與舊知識的連結，並用 SCAMPER 框架提問，強迫進行平行式思考。

**執行邏輯**：
1. 監聽 `01_Input_Data` 的新增檔案事件。
2. 使用向量資料庫 (如 ChromaDB) 或簡單的關鍵字比對，找出 `03_Library` 中最相關的 1-2 個概念。
3. 將新概念與舊概念輸入 LLM，要求使用 SCAMPER 框架生成 3 個具啟發性的問題。
4. 將問題附加到新筆記的底部，或透過 Bot 推送。

**Prompt 範本**：
```markdown
Joker 正在學習新概念 A：「{new_concept}」。
他過去已經內化了概念 B：「{old_concept}」。
請使用 SCAMPER 創意思考框架（替代、結合、調整、修改、其他用途、消除、重新排列），
提出 3 個能將 A 與 B 結合的深度問題，幫助他產生新的洞見。
```

### 2.4 「教別人」輸出驗證器 (`teach_someone_validator.py`)

**目標**：防止 `03_Library` 中的知識隨時間生鏽，透過隨機抽查要求 Joker 進行輸出（Output）。

**執行邏輯**：
1. 每週隨機從 `03_Library` 中抽取 1-2 個概念。
2. 透過 Bot 發送挑戰：「請用一段話向完全不懂這個領域的新手解釋『{concept_name}』，並舉一個生活中的例子。」
3. Joker 回覆後，腳本呼叫 LLM 評估解釋的清晰度與正確性。
4. 若解釋完美，增加該概念的「精通度 (Mastery Level)」徽章；若解釋模糊，則將該概念降級回 `02_Practice` 重新複習。

## 3. 整合與自動化流程

1. **每日凌晨 00:00 (GitHub Actions)**：
   - 執行 `auto_classifier.py` 清理 Inbox。
   - 執行 `sm2_scheduler.py` 生成今日複習清單。
   - 更新 Dashboard 的熱力圖資料。
2. **Joker 觸發 (透過 Bot)**：
   - 傳送筆記 -> 存入 Inbox。
   - 點擊「開始複習」 -> 顯示卡片 -> 點擊評分 (0-5) -> 更新 YAML。
   - 點擊「給我一個挑戰」 -> 執行 `teach_someone_validator.py`。

## 參考文獻
[1] Umang Sinha. "how spaced repetition actually works: the sm-2 algorithm". DEV Community. https://dev.to/umangsinha12/how-spaced-repetition-actually-works-the-sm-2-algorithm-1ge3
