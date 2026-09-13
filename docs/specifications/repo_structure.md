# 知識內化引擎 GitHub Repository 結構 (Repo Structure)

本文件定義了「知識內化引擎」在 GitHub 上的 Public Repository 完整結構，涵蓋知識內容、自動化腳本、Dashboard 前端、Bot 程式碼與 CI/CD 設定。

## 1. Repository 基本資訊

| 項目 | 設定值 |
|---|---|
| Repository 名稱 | `knowledge-internalization-engine` |
| 可見性 | Public（作為個人品牌與未來創業的展示） |
| 主要語言 | Markdown, Python, JavaScript |
| License | MIT License |
| 描述 | A gamified personal knowledge internalization system powered by AI, spaced repetition, and the 4! Thinking Framework. |

## 2. 完整目錄結構

```text
knowledge-internalization-engine/
│
├── .github/
│   └── workflows/
│       ├── daily_scheduler.yml       # 每日排程：清理 Inbox、生成複習清單、更新 Dashboard
│       ├── weekly_review.yml         # 每週排程：生成週報、觸發輸出驗證
│       └── deploy_dashboard.yml      # 當 Dashboard 資料更新時，自動部署至 GitHub Pages
│
├── 00_Inbox/                         # 收集箱
│   └── .gitkeep
│
├── 01_Input_Data/                    # 輸入資料 (按領域分類)
│   ├── Data_Analysis/
│   │   └── PowerBI_DAX_Basics.md
│   ├── Thinking_Models/
│   │   ├── McKinsey_MECE_Principle.md
│   │   └── First_Principles_Thinking.md
│   ├── Marketing/
│   │   └── SEO_Fundamentals.md
│   ├── AI_Tools/
│   │   └── Claude_Code_Best_Practices.md
│   └── Life_Wisdom/
│       └── Podcast_Career_Insights.md
│
├── 02_Practice/                      # 練習區 (含 SM-2 參數)
│   ├── Active_Review/
│   │   ├── SCAMPER_Framework.md
│   │   └── 4_Factor_Thinking.md
│   └── Output_Validation/
│       └── Explain_MECE_to_Beginner.md
│
├── 03_Library/                       # 內化知識庫
│   ├── Core_Frameworks/
│   │   ├── 4_Factor_Thinking.md
│   │   ├── SCAMPER_Framework.md
│   │   └── Socratic_Recursive_Analysis.md
│   └── Tech_Skills/
│       └── IC_Design_Debug_Methodology.md
│
├── 04_Output/                        # 產出區
│   ├── Articles/
│   │   └── Combining_McKinsey_and_IC_Design.md
│   └── Project_Reviews/
│       └── Learning_Pet_MVP_Postmortem.md
│
├── 99_System/                        # 系統核心
│   ├── scripts/
│   │   ├── sm2_scheduler.py          # SM-2 間隔複習演算法
│   │   ├── auto_classifier.py        # AI 自動分類引擎
│   │   ├── scamper_generator.py      # SCAMPER 創意提問器
│   │   ├── teach_validator.py        # 「教別人」輸出驗證器
│   │   ├── xp_calculator.py          # 經驗值統計腳本
│   │   └── dashboard_builder.py      # Dashboard 資料生成器
│   │
│   ├── bots/
│   │   ├── discord/
│   │   │   ├── bot.js                # Discord Bot 主程式
│   │   │   ├── commands/
│   │   │   │   ├── inbox.js          # /inbox 指令
│   │   │   │   ├── review.js         # /review 指令
│   │   │   │   └── challenge.js      # /challenge 指令
│   │   │   └── package.json
│   │   │
│   │   └── telegram/
│   │       ├── bot.py                # Telegram Bot 主程式
│   │       └── requirements.txt
│   │
│   ├── dashboard/
│   │   ├── index.html                # Dashboard 主頁面
│   │   ├── styles.css                # 樣式表
│   │   ├── app.js                    # 主邏輯 (含 cal-heatmap 初始化)
│   │   └── data/
│   │       ├── xp_history.json       # 每日 XP 歷史資料
│   │       ├── knowledge_map.json    # 知識地圖資料
│   │       └── badges.json           # 成就徽章資料
│   │
│   ├── prompts/
│   │   ├── classifier_prompt.md      # 自動分類 Prompt 範本
│   │   ├── scamper_prompt.md         # SCAMPER 提問 Prompt 範本
│   │   └── teach_prompt.md           # 輸出驗證 Prompt 範本
│   │
│   └── templates/
│       ├── knowledge_node.md         # 知識節點 Markdown 範本
│       └── output_article.md         # 產出文章 Markdown 範本
│
├── GOALS.md                          # 目標與優先順序
├── AGENTS.md                         # AI 助理操作說明
├── CHANGELOG.md                      # 系統更新日誌
├── LICENSE                           # MIT License
└── README.md                         # 專案入口與說明
```

## 3. GitHub Actions 工作流設計

### 3.1 `daily_scheduler.yml` (每日排程)
此工作流在每日凌晨 UTC 16:00（台灣時間 00:00）自動執行，負責三項核心任務。

```yaml
name: Daily Knowledge Engine
on:
  schedule:
    - cron: '0 16 * * *'  # UTC 16:00 = 台灣 00:00
  workflow_dispatch:        # 允許手動觸發

jobs:
  classify-inbox:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install openai pyyaml
      - run: python 99_System/scripts/auto_classifier.py
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      - run: |
          git config user.name "Knowledge Engine Bot"
          git config user.email "bot@knowledge-engine.local"
          git add -A
          git diff --cached --quiet || git commit -m "chore: auto-classify inbox items"
          git push

  generate-review-list:
    needs: classify-inbox
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install pyyaml requests
      - run: python 99_System/scripts/sm2_scheduler.py
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
          TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}

  update-dashboard:
    needs: generate-review-list
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install pyyaml
      - run: python 99_System/scripts/xp_calculator.py
      - run: python 99_System/scripts/dashboard_builder.py
      - run: |
          git config user.name "Knowledge Engine Bot"
          git config user.email "bot@knowledge-engine.local"
          git add -A
          git diff --cached --quiet || git commit -m "chore: update dashboard data"
          git push
```

### 3.2 `deploy_dashboard.yml` (Dashboard 部署)
當 `99_System/dashboard/` 目錄下的檔案有變更時，自動部署至 GitHub Pages。

```yaml
name: Deploy Dashboard
on:
  push:
    paths:
      - '99_System/dashboard/**'

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '99_System/dashboard'
      - id: deployment
        uses: actions/deploy-pages@v4
```

## 4. README.md 範本

```markdown
# 知識內化引擎 (Knowledge Internalization Engine)

> 拒絕知識囤積，專注知識內化。

這是一套基於 4! 思考框架、SCAMPER 創意思考與 SM-2 間隔複習演算法的個人知識管理系統。
它的目標不是幫你「記住更多」，而是幫你「真正學會」。

## Dashboard
[點擊這裡查看我的知識熱力圖與成長地圖](https://joker.github.io/knowledge-internalization-engine/)

## 核心理念
- **Input Data → Practice → Library → Output**：知識的完整生命週期。
- **間隔複習**：在你快要忘記的那一刻提醒你。
- **SCAMPER 提問**：強迫你將新舊知識做創意連結。
- **教別人驗證**：如果你無法解釋清楚，代表你還沒真正學會。

## 技術堆疊
Cursor | GitHub Actions | OpenAI API | Discord Bot | Telegram Bot | GitHub Pages
```
