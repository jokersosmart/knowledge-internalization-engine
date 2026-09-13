# 知識內化引擎 Bot 設計與教學 (Bot Setup Guide)

本文件詳細說明了如何為「知識內化引擎」建立與設定 Discord 和 Telegram Bot。這些 Bot 是 Joker 與系統互動的主要介面，負責接收靈感、推送複習提醒與進行輸出驗證。

## 1. Discord Bot 建立與設定教學

Discord Bot 適合在電腦前工作時使用，提供豐富的按鈕與選單互動介面。

### 1.1 建立 Discord Server (伺服器)
1. 打開 Discord 應用程式或網頁版。
2. 點擊左側邊欄最下方的 **「+」 (新增伺服器)** 按鈕。
3. 選擇 **「建立自己的」 (Create My Own)**。
4. 選擇 **「僅供我和我的朋友使用」 (For me and my friends)**。
5. 命名為「Joker 的知識內化引擎」，並上傳一張代表性的圖片。
6. 點擊 **「建立」 (Create)**。

### 1.2 建立 Discord 頻道結構
在剛建立的伺服器中，建議建立以下頻道以區分不同功能的訊息：
- `#inbox-收集箱`：發送靈感、網址或快速筆記的地方。
- `#practice-間隔複習`：Bot 每日推送 SM-2 複習卡片的專屬頻道。
- `#challenge-輸出驗證`：Bot 隨機推送「教別人」挑戰的頻道。
- `#system-系統通知`：接收 GitHub Actions 執行結果或錯誤回報。

### 1.3 建立 Discord Bot 應用程式
1. 前往 [Discord Developer Portal](https://discord.com/developers/applications)。
2. 點擊右上角的 **「New Application」**。
3. 命名為「Knowledge Engine Bot」，勾選同意條款後點擊 **「Create」**。
4. 在左側選單選擇 **「Bot」**。
5. 點擊 **「Reset Token」**，複製並妥善保存這串 Token（這是 Bot 的密碼，請勿外洩）。
6. 在同一頁面向下捲動，找到 **「Privileged Gateway Intents」**，將以下三個選項全部開啟：
   - Presence Intent
   - Server Members Intent
   - Message Content Intent
7. 點擊 **「Save Changes」**。

### 1.4 將 Bot 加入伺服器
1. 在 Developer Portal 左側選單選擇 **「OAuth2」 -> 「URL Generator」**。
2. 在 **「Scopes」** 區塊勾選 `bot` 與 `applications.commands`。
3. 在 **「Bot Permissions」** 區塊勾選以下權限：
   - Read Messages/View Channels
   - Send Messages
   - Embed Links
   - Attach Files
   - Read Message History
   - Use Slash Commands
4. 複製頁面最下方的 **Generated URL**。
5. 在瀏覽器中貼上該網址，選擇剛剛建立的「Joker 的知識內化引擎」伺服器，點擊 **「授權」 (Authorize)**。

## 2. Telegram Bot 建立與設定教學

Telegram Bot 適合在通勤或零碎時間使用，提供極快的啟動速度與語音輸入功能。

### 2.1 透過 BotFather 建立 Bot
1. 打開 Telegram，在搜尋列輸入 `@BotFather` 並點擊進入對話。
2. 點擊 **「Start」** 或輸入 `/start`。
3. 輸入 `/newbot` 開始建立新 Bot。
4. BotFather 會要求你輸入 Bot 的顯示名稱（例如：`Joker's Knowledge Bot`）。
5. 接著輸入 Bot 的使用者名稱（必須以 `bot` 結尾，例如：`joker_knowledge_engine_bot`）。
6. 建立成功後，BotFather 會回傳一段訊息，其中包含 **HTTP API Token**。請複製並妥善保存這串 Token。

### 2.2 設定 Bot 指令選單
為了方便操作，可以設定快捷指令選單：
1. 在與 BotFather 的對話中輸入 `/setcommands`。
2. 選擇剛剛建立的 Bot。
3. 貼上以下指令列表：
   ```text
   inbox - 快速記錄靈感或網址
   review - 顯示今日待複習卡片
   challenge - 給我一個輸出挑戰
   status - 查看今日 XP 與熱力圖狀態
   ```
4. BotFather 會確認指令已更新。

## 3. Bot 系統架構與整合

### 3.1 環境變數設定
在 GitHub Repository 的 `Settings -> Secrets and variables -> Actions` 中，新增以下環境變數：
- `DISCORD_BOT_TOKEN`：步驟 1.3 取得的 Token。
- `DISCORD_CHANNEL_INBOX`：`#inbox-收集箱` 的頻道 ID。
- `TELEGRAM_BOT_TOKEN`：步驟 2.1 取得的 Token。
- `TELEGRAM_CHAT_ID`：你與 Telegram Bot 對話的 Chat ID。

### 3.2 核心互動邏輯
無論是 Discord 還是 Telegram，Bot 的後端邏輯（如 Node.js 或 Python 腳本）都遵循以下模式：

1. **接收訊息 (Input)**：
   - 當 Joker 發送文字或連結時，Bot 觸發 Webhook 或透過 Polling 接收訊息。
   - Bot 將內容格式化為 Markdown，並透過 GitHub API 建立新檔案於 `00_Inbox` 資料夾。
2. **推送複習 (Practice)**：
   - 每日定時（或 Joker 輸入 `/review` 時），Bot 讀取 `sm2_scheduler.py` 產生的 JSON 清單。
   - Bot 發送包含知識點標題與內容的訊息（Discord 可使用 Embed 格式）。
   - Joker 透過點擊按鈕（Discord）或回覆數字（Telegram）給予 0-5 分的評分。
   - Bot 接收評分後，透過 GitHub API 更新該 Markdown 檔案的 YAML Frontmatter (`ef`, `interval`, `next_review`)。
3. **SCAMPER 提問 (Creative Thinking)**：
   - 當 `scamper_generator.py` 產生新問題時，Bot 主動推送訊息至 `#practice-間隔複習` 頻道。
   - Joker 回覆的想法會被附加到對應的 Markdown 筆記中。

透過這套雙 Bot 架構，Joker 可以在任何情境下（電腦前深度工作或通勤時碎片化學習）無縫地與知識內化引擎互動。
