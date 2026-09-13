# 知識內化引擎遊戲化系統設計 (Gamification Design)

本文件詳細規劃了「知識內化引擎」的遊戲化機制。遊戲化設計的目標是將枯燥的學習與複習過程，轉化為具備成就感、視覺回饋與探索樂趣的體驗，從而解決 Joker「珍藏很久卻沒有改變行動」的痛點。

## 1. 核心遊戲化元素

本系統採用了以下三種主要的遊戲化呈現方式：
1. **GitHub Contribution Graph 風格的熱力圖**：量化每日的學習投入與產出。
2. **簡單的網頁 Dashboard**：提供全局視角與成就展示。
3. **Markdown 內的 Emoji 與進度條**：在微觀層面提供即時的視覺回饋。

## 2. 遊戲化機制設計

### 2.1 經驗值 (XP) 與行為量化
為了在熱力圖上呈現深淺不一的顏色，我們需要將 Joker 的各種學習行為量化為經驗值 (XP)：
- **新增一則筆記 (Input Data)**：+10 XP
- **完成一次間隔複習 (Practice)**：+5 XP (若評分為 4 或 5，額外 +2 XP)
- **回答一次 SCAMPER 提問**：+15 XP
- **完成一次「教別人」輸出驗證**：+30 XP
- **將一個概念成功轉化為 Library**：+50 XP
- **產出一篇完整文章 (Output)**：+100 XP

### 2.2 GitHub 風格熱力圖 (Contribution Graph)
- **視覺呈現**：使用類似 GitHub 的 5 階綠色方塊矩陣，展示過去一年的每日 XP 總和。
- **顏色對應**：
  - ⬜ 0 XP (未學習)
  - 🟩 1-20 XP (輕度學習，如新增筆記)
  - 🟩 21-50 XP (中度學習，如完成複習)
  - 🟩 51-100 XP (深度學習，如完成輸出驗證)
  - 🟩 100+ XP (高強度產出，如寫文章或將概念內化)
- **實作方式**：使用開源的 JavaScript 函式庫（如 `cal-heatmap` [1]）在靜態網頁上渲染。資料來源為每日 GitHub Actions 統計的 JSON 檔。

### 2.3 Markdown 內的微觀回饋
在每篇筆記的 YAML Frontmatter 中，透過腳本自動更新進度條與狀態 Emoji，讓 Joker 在編輯器中就能感受到進步。

- **狀態 Emoji**：
  - 📥 `#status/input` (剛收集)
  - ⏳ `#status/practicing` (正在內化)
  - 🧠 `#status/library` (已內化)
  - 🚀 `#status/output` (已產出)
- **進度條設計**：
  - 根據 SM-2 演算法的 `interval` (複習間隔) 計算內化進度。
  - 假設目標是 `interval` 達到 90 天即視為內化 (100%)。
  - 範例：`interval: 45` -> `[█████░░░░░] 50%`
  - 腳本會在每次複習後自動更新 Markdown 檔案中的進度條字串。

### 2.4 RPG 升級與地圖探索 (Dashboard 呈現)
為了增加長期的探索樂趣，我們將不同的知識領域（如 Power BI、麥肯錫思維、行銷）設定為「地圖區域」。

- **區域解鎖機制**：
  - 每個領域都有一個「探索度 (Exploration Rate)」，計算公式為：`(該領域 Library 數量 / 該領域總筆記數) * 100%`。
  - 當某個領域的探索度達到 80% 且 Library 數量大於 10 時，該區域在 Dashboard 上會從「迷霧 (Fog of War)」狀態變為「已點亮 (Illuminated)」。
- **成就徽章 (Badges)**：
  - 🏆 **知識煉金術士**：連續 30 天完成間隔複習。
  - 🔗 **跨界連結者**：成功回答 10 次跨領域的 SCAMPER 提問。
  - 🗣️ **蘇格拉底導師**：完美通過 5 次「教別人」輸出驗證。

## 3. 網頁 Dashboard 介面規劃

Dashboard 是一個託管在 GitHub Pages 上的靜態單頁應用 (SPA)，主要包含以下區塊：

1. **頂部狀態列 (Hero Section)**：
   - Joker 的大頭貼與當前等級 (Level)。
   - 總 XP 與距離下一級的進度條。
   - 今日獲得的 XP 與連續學習天數 (Streak)。
2. **熱力圖區塊 (Activity Heatmap)**：
   - 佔據顯眼位置的 GitHub 風格熱力圖。
   - 顯示「Longest Streak」與「Current Streak」。
3. **知識地圖 (Knowledge Map)**：
   - 以雷達圖 (Radar Chart) 或泡泡圖展示各領域的探索度。
   - 顯示已解鎖的區域與獲得的成就徽章。
4. **近期動態 (Recent Activity)**：
   - 條列式顯示最近內化的概念 (Library) 與最新的產出 (Output)。
   - 鼓勵 Joker 點擊回顧自己的成就。

## 4. 實作流程建議

1. **Phase 1 (MVP)**：先實作 Markdown 內的 Emoji 與進度條，這是最容易達成且能立即提供回饋的機制。
2. **Phase 2**：建立 Python 腳本，每日統計 XP 並輸出為 JSON 檔。
3. **Phase 3**：使用 HTML/CSS/JS (搭配 `cal-heatmap`) 建立靜態 Dashboard，並透過 GitHub Actions 自動部署至 GitHub Pages。
4. **Phase 4**：加入知識地圖與成就徽章系統，完善 RPG 體驗。

## 參考文獻
[1] wa0x6e. "cal-heatmap". GitHub. https://github.com/wa0x6e/cal-heatmap
