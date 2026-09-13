# 知識內化引擎資料夾架構設計 (Folder Structure Design)

本文件定義了「知識內化引擎」在 GitHub Repository 中的完整 Markdown 檔案資料夾結構。此結構基於 4! 思考框架與知識生命週期設計，旨在讓 AI 腳本能輕鬆解析，同時保持人類閱讀的直觀性。

## 1. 根目錄結構

```text
knowledge_system/
├── 00_Inbox/           # 收集箱：未處理的靈感、快速筆記、從 Notion 匯入的內容
├── 01_Input_Data/      # 輸入資料：初步整理、待學習或正在學習的新概念
├── 02_Practice/        # 練習區：正在進行間隔複習、SCAMPER 提問或輸出驗證的知識點
├── 03_Library/         # 內化知識庫：已熟練掌握、可隨時取用的核心能力
├── 04_Output/          # 產出區：基於 Library 知識產生的文章、專案記錄或分享
├── 99_System/          # 系統設定：AI 腳本、Bot 設定、Dashboard 生成程式碼
├── GOALS.md            # 目標與優先順序 (Joker 的北極星指標)
├── AGENTS.md           # AI 助理操作說明與 Prompt 範本
└── README.md           # 系統入口與 Dashboard 連結
```

## 2. 各資料夾詳細說明與範例

### 2.1 `00_Inbox/` (收集箱)
- **用途**：所有新資訊的第一站。無論是透過 Telegram Bot 快速發送的靈感、通勤時聽到的 Podcast 摘要，或是從舊 Notion 搬運過來的未分類筆記，都先存放在這裡。
- **處理原則**：定期（如每晚）由 AI 腳本或手動清空，分類至 `01_Input_Data` 或直接歸檔。
- **範例檔案**：
  - `20260420_podcast_mckinsey_notes.md` (通勤聽麥肯錫思維的隨手記)
  - `idea_powerbi_dashboard.md` (突然想到的 PowerBI 點子)

### 2.2 `01_Input_Data/` (輸入資料)
- **用途**：已初步分類，準備進入學習循環的知識。這裡的筆記通常包含原始資料、參考連結與初步理解。
- **結構**：按領域或主題建立子資料夾。
- **範例結構**：
  ```text
  01_Input_Data/
  ├── Data_Analysis/
  │   └── PowerBI_DAX_Basics.md
  ├── Thinking_Models/
  │   └── McKinsey_MECE_Principle.md
  └── Marketing/
      └── SEO_Fundamentals.md
  ```
- **Metadata 範例** (YAML Frontmatter)：
  ```yaml
  ---
  title: McKinsey MECE Principle
  status: input
  tags: [thinking_model, mckinsey]
  created: 2026-04-20
  ---
  ```

### 2.3 `02_Practice/` (練習區)
- **用途**：正在積極內化的知識點。這些檔案會被 AI 腳本（間隔複習排程器）頻繁讀取與更新。
- **核心機制**：包含 SM-2 演算法所需的參數，以及 SCAMPER 提問的記錄。
- **範例結構**：
  ```text
  02_Practice/
  ├── Active_Review/
  │   └── SCAMPER_Framework.md
  └── Output_Validation/
      └── Explain_MECE_to_Beginner.md
  ```
- **Metadata 範例** (YAML Frontmatter)：
  ```yaml
  ---
  title: SCAMPER Framework
  status: practicing
  ef: 2.5              # Easiness Factor (SM-2)
  interval: 6          # 下次複習間隔天數
  next_review: 2026-04-26
  progress: "[████░░░░░░] 40%" # 遊戲化進度條
  ---
  ```

### 2.4 `03_Library/` (內化知識庫)
- **用途**：已經過多次複習與驗證，真正成為 Joker 能力的知識。這些是未來創作或解決問題時的「積木」。
- **結構**：高度結構化，通常包含「概念定義」、「應用場景」、「與其他知識的連結」。
- **範例結構**：
  ```text
  03_Library/
  ├── Core_Frameworks/
  │   ├── 4_Factor_Thinking.md
  │   └── Socratic_Recursive_Analysis.md
  └── Tech_Skills/
      └── Claude_Code_Prompt_Engineering.md
  ```
- **Metadata 範例** (YAML Frontmatter)：
  ```yaml
  ---
  title: 4! 思考框架
  status: library
  mastery_level: Expert 🏆
  linked_concepts: [Socratic_Recursive_Analysis, SCAMPER]
  ---
  ```

### 2.5 `04_Output/` (產出區)
- **用途**：將 Library 中的知識組合後產生的具體成果，如部落格文章、專案覆盤、或分享簡報的大綱。
- **核心價值**：Output 會成為下一階段的 Input data，形成正向循環。
- **範例結構**：
  ```text
  04_Output/
  ├── Articles/
  │   └── How_to_Combine_PowerBI_and_McKinsey_Thinking.md
  └── Project_Reviews/
      └── Learning_Pet_MVP_Postmortem.md
  ```

### 2.6 `99_System/` (系統設定)
- **用途**：存放所有驅動這個知識引擎的程式碼、設定檔與 Prompt 範本。
- **範例結構**：
  ```text
  99_System/
  ├── scripts/
  │   ├── sm2_scheduler.py       # 間隔複習演算法實作
  │   ├── auto_classifier.py     # AI 自動分類腳本
  │   └── scamper_generator.py   # SCAMPER 提問生成器
  ├── bots/
  │   ├── discord_bot.js         # Discord Bot 邏輯
  │   └── telegram_bot.js        # Telegram Bot 邏輯
  ├── dashboard/
  │   ├── index.html             # 靜態 Dashboard 頁面
  │   └── heatmap.js             # GitHub 風格熱力圖實作
  └── prompts/
      └── teach_someone_prompt.md # 「教別人」輸出驗證的 Prompt
  ```

## 3. 檔案命名與格式規範
1. **命名規則**：使用 PascalCase 或 snake_case，避免空格（如 `Socratic_Thinking.md` 或 `socratic_thinking.md`）。
2. **YAML Frontmatter**：所有知識節點（01~03 資料夾內的檔案）必須包含 YAML Frontmatter，以便腳本解析狀態與屬性。
3. **雙向連結**：鼓勵使用 `[[Wiki-style links]]` 來建立知識點之間的關聯，方便 AI 腳本繪製知識圖譜。
