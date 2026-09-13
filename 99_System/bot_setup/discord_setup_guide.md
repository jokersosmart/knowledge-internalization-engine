# Discord Server 與 Bot 建立完整教學

本教學專為「個人知識內化系統 (PKIS)」設計，引導您從零開始建立專屬的 Discord 伺服器，並設定自動化推播 Bot，將知識複習與系統提醒無縫融入您的日常工作流。

| 項目 | 內容 |
|---|---|
| 適用對象 | 已有 Discord 帳號，但未建立過 Server 的使用者 |
| 預估時間 | 約 30-45 分鐘（含 Bot 設定） |
| 前置需求 | Discord 帳號、GitHub 儲存庫、Python 3.10+ |

---

## 目錄

1. [建立專屬 Discord 伺服器](#1-建立專屬-discord-伺服器)
2. [設定頻道分類與結構](#2-設定頻道分類與結構)
3. [建立 Discord Bot 應用程式](#3-建立-discord-bot-應用程式)
4. [將 Bot 邀請至伺服器](#4-將-bot-邀請至伺服器)
5. [取得頻道 ID](#5-取得頻道-id)
6. [設定 GitHub Webhook 整合](#6-設定-github-webhook-整合)
7. [整合 GitHub Actions 自動推播](#7-整合-github-actions-自動推播)
8. [Telegram Bot 串接設定](#8-telegram-bot-串接設定)
9. [疑難排解](#9-疑難排解)

---

## 1. 建立專屬 Discord 伺服器

### 1.1 建立伺服器

Discord 伺服器（Server）是您的知識系統主控台，所有的自動推播、挑戰通知與進度報告都會集中在這裡。

1. 開啟 Discord 應用程式（桌面版或網頁版皆可），登入您的帳號。
2. 點擊左側伺服器列表最下方的 **「+」按鈕**（新增伺服器）。
3. 選擇 **「建立自己的」** (Create My Own)。
4. 選擇 **「僅供我和我的朋友使用」** (For me and my friends)。
5. 命名伺服器（建議：**「PKIS 知識中樞」** 或 **「第二大腦」**），並上傳一張代表性的圖示。
6. 點擊 **「建立」**，伺服器即建立完成。

### 1.2 基礎伺服器設定

建立完成後，建議進行以下基礎設定：

1. 點擊伺服器名稱旁的下拉箭頭，選擇 **「伺服器設定」**。
2. 在 **「概覽」** 頁面，填寫伺服器描述（例如：「個人知識內化系統的通知與互動中心」）。
3. 在 **「安全設定」** 中，將驗證等級設為 **「低」**（因為是個人使用，不需要嚴格驗證）。
4. 在 **「通知設定」** 中，將預設通知改為 **「僅限 @mentions」**，避免被自己的 Bot 推播洗版。

---

## 2. 設定頻道分類與結構

為了讓系統推播井然有序，建議按照以下架構建立頻道分類（Category）與頻道（Channel）。

### 2.1 建立頻道分類

1. 在左側頻道列表的空白處點擊右鍵，選擇 **「建立類別」** (Create Category)。
2. 依序建立以下三個類別：

| 類別名稱 | 用途 |
|---|---|
| 系統核心 | Bot 自動推播的核心頻道 |
| 學習互動 | 使用者主動記錄與互動的頻道 |
| 系統管理 | 設定、日誌與除錯用的頻道 |

### 2.2 建立頻道

在每個類別下，點擊類別名稱旁的 **「+」按鈕**，選擇 **「文字頻道」**，依序建立以下頻道：

**系統核心**

| 頻道名稱 | 用途 | Bot 推播內容 |
|---|---|---|
| `# 每日挑戰` | 接收每日的 SCAMPER 提問與蘇格拉底思考題 | 每日 09:00 推播 |
| `# 進度報告` | 接收每日/每週的進度摘要與熱力圖 | 每日 20:00 + 每週日 22:00 |
| `# 成就通知` | 接收成就解鎖、等級提升等事件通知 | 事件觸發 |

**學習互動**

| 頻道名稱 | 用途 | 使用方式 |
|---|---|---|
| `# 靈感收集箱` | 隨手記錄想法與靈感 | 使用者主動輸入 |
| `# 輸出驗證` | 記錄「教別人」的驗證嘗試 | 使用者回覆驗證題 |
| `# 專案產出` | 展示已完成的知識應用成果 | 使用者主動分享 |

**系統管理**

| 頻道名稱 | 用途 | 使用方式 |
|---|---|---|
| `# github-通知` | 接收 GitHub Commit/Push 通知 | Webhook 自動推播 |
| `# bot-日誌` | Bot 運行狀態與錯誤日誌 | Bot 自動記錄 |

---

## 3. 建立 Discord Bot 應用程式

### 3.1 註冊 Bot 帳號

1. 前往 [Discord Developer Portal](https://discord.com/developers/applications)，使用您的 Discord 帳號登入。
2. 點擊右上角的 **「New Application」**。
3. 輸入應用程式名稱（建議：**「PKIS 知識教練」**），勾選同意條款，點擊 **「Create」**。
4. 在左側選單點擊 **「Bot」**。
5. 為 Bot 上傳一個辨識度高的頭像（可選），並修改使用者名稱。
6. 在 **「Privileged Gateway Intents」** 區塊，**開啟以下三個選項**：

| Intent | 用途 |
|---|---|
| Presence Intent | 偵測使用者的線上狀態（用於智慧推播時機） |
| Server Members Intent | 讀取伺服器成員資訊 |
| Message Content Intent | 讀取使用者在頻道中的回覆內容（用於驗證回答） |

7. 點擊下方的 **「Save Changes」**。

### 3.2 取得 Bot Token

1. 在同一個 **「Bot」** 頁面，找到 **「Token」** 區塊。
2. 點擊 **「Reset Token」**，然後點擊 **「Yes, do it!」**。
3. **立即複製這串 Token 並妥善保存**。

> **安全警告**：Token 就像 Bot 的密碼，絕對不要將其公開分享或上傳到公開的 GitHub 儲存庫。建議存放在密碼管理員中，或存入本地的 `.env` 檔案（並確保 `.env` 已加入 `.gitignore`）。

---

## 4. 將 Bot 邀請至伺服器

### 4.1 產生邀請連結

1. 在 Developer Portal 左側選單點擊 **「OAuth2」** -> **「URL Generator」**。
2. 在 **「Scopes」** 區塊，勾選 **`bot`** 和 **`applications.commands`**。
3. 在下方出現的 **「Bot Permissions」** 區塊，勾選以下權限：

| 權限 | 用途 |
|---|---|
| Read Messages/View Channels | 讀取頻道內容 |
| Send Messages | 發送推播訊息 |
| Send Messages in Threads | 在討論串中回覆 |
| Embed Links | 發送 Embed 格式的豐富訊息 |
| Attach Files | 發送圖片（如熱力圖） |
| Read Message History | 讀取歷史訊息 |
| Add Reactions | 對訊息加上反應（用於互動） |

4. 複製頁面最下方生成的 **Generated URL**。

### 4.2 授權加入

1. 將複製的 URL 貼上至瀏覽器網址列並前往。
2. 在下拉選單中選擇您剛剛建立的伺服器。
3. 點擊 **「繼續」**，確認權限後點擊 **「授權」**。
4. 完成 CAPTCHA 驗證。
5. 回到 Discord，您應該會在成員列表中看到 Bot 已上線（如果 Bot 腳本正在運行的話）。

---

## 5. 取得頻道 ID

為了讓腳本知道要把訊息發送到哪個頻道，您需要取得每個頻道的 ID。

### 5.1 開啟開發者模式

1. 在 Discord 中，點擊左下角齒輪圖示進入 **「使用者設定」**。
2. 往下捲動找到 **「進階」** (Advanced)。
3. 開啟 **「開發者模式」** (Developer Mode)。

### 5.2 複製頻道 ID

1. 回到伺服器，在左側頻道列表對著目標頻道（例如 `# 每日挑戰`）點擊右鍵。
2. 選擇最下方的 **「複製頻道 ID」** (Copy Channel ID)。
3. 將每個頻道的 ID 記錄下來，建議整理成以下格式存入 `.env` 檔案：

```env
DISCORD_BOT_TOKEN=your_bot_token_here
DISCORD_CHANNEL_CHALLENGE=123456789012345678
DISCORD_CHANNEL_PROGRESS=234567890123456789
DISCORD_CHANNEL_ACHIEVEMENT=345678901234567890
DISCORD_CHANNEL_BOTLOG=456789012345678901
```

---

## 6. 設定 GitHub Webhook 整合

透過 GitHub Webhook，您可以在每次 Push 或 Commit 時，自動在 Discord 的 `# github-通知` 頻道收到通知。

### 6.1 建立 Discord Webhook

1. 在 Discord 中，對著 `# github-通知` 頻道點擊右鍵，選擇 **「編輯頻道」**。
2. 在左側選單點擊 **「整合」** (Integrations)。
3. 點擊 **「建立 Webhook」** (Create Webhook)。
4. 命名為 **「GitHub 通知」**，並複製 **Webhook URL**。

### 6.2 在 GitHub 設定 Webhook

1. 前往您的知識庫 GitHub 儲存庫。
2. 點擊 **「Settings」** -> **「Webhooks」** -> **「Add webhook」**。
3. 在 **Payload URL** 欄位，貼上剛才複製的 Discord Webhook URL，並在結尾加上 `/github`。例如：`https://discord.com/api/webhooks/xxxxx/yyyyy/github`
4. **Content type** 選擇 `application/json`。
5. 在 **Which events would you like to trigger this webhook?** 選擇 **「Let me select individual events」**，然後勾選 `Pushes` 和 `Workflow runs`。
6. 點擊 **「Add webhook」**。

完成後，每次您 Push 新的筆記到 GitHub，Discord 的 `# github-通知` 頻道就會自動收到通知。

---

## 7. 整合 GitHub Actions 自動推播

### 7.1 設定 GitHub Secrets

1. 前往您的知識庫 GitHub 儲存庫。
2. 點擊 **「Settings」** -> **「Secrets and variables」** -> **「Actions」**。
3. 點擊 **「New repository secret」**，依序新增以下 Secrets：

| Secret 名稱 | 值 |
|---|---|
| `DISCORD_BOT_TOKEN` | 步驟 3.2 取得的 Bot Token |
| `DISCORD_CHANNEL_CHALLENGE` | `# 每日挑戰` 的頻道 ID |
| `DISCORD_CHANNEL_PROGRESS` | `# 進度報告` 的頻道 ID |
| `OPENAI_API_KEY` | OpenAI API Key（用於 AI 生成提問） |

### 7.2 建立每日推播工作流程

在儲存庫中建立 `.github/workflows/daily_review.yml`：

```yaml
name: Daily Knowledge Review Push

on:
  schedule:
    # 每天早上 9:00 (UTC+8) = 01:00 UTC
    - cron: '0 1 * * *'
  workflow_dispatch: # 允許手動觸發測試

jobs:
  push_review:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install discord.py pyyaml openai

      - name: Run Review Script
        env:
          DISCORD_BOT_TOKEN: ${{ secrets.DISCORD_BOT_TOKEN }}
          DISCORD_CHANNEL_CHALLENGE: ${{ secrets.DISCORD_CHANNEL_CHALLENGE }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: python Scripts/discord_push.py
```

### 7.3 推播腳本範例 (discord_push.py)

以下是一個完整的推播腳本範例，包含讀取知識節點、生成 SCAMPER 提問、發送 Embed 訊息的完整流程：

```python
import os
import glob
import random
import yaml
import discord

TOKEN = os.getenv('DISCORD_BOT_TOKEN')
CHANNEL_ID = int(os.getenv('DISCORD_CHANNEL_CHALLENGE'))

SCAMPER_PROMPTS = {
    'S': ('替代 (Substitute)', '能用什麼來替代「{title}」中的某個關鍵環節？'),
    'C': ('結合 (Combine)', '如果將「{title}」與「{connection}」結合，會產生什麼新的應用？'),
    'A': ('調整 (Adapt)', '其他領域有什麼方法可以借用來調整「{title}」的運作方式？'),
    'M': ('修改 (Modify)', '如果將「{title}」的某個特徵放大 10 倍，會怎樣？'),
    'P': ('其他用途 (Put to another use)', '「{title}」除了原本的用途，還能用在什麼完全不同的情境？'),
    'E': ('消除 (Eliminate)', '如果從「{title}」中去掉最核心的元素，剩下的部分還有價值嗎？'),
    'R': ('重新排列 (Rearrange)', '如果將「{title}」的流程完全反轉，會產生什麼有趣的結果？'),
}

def load_practice_nodes():
    """載入所有處於 Practice 階段的知識節點"""
    nodes = []
    for filepath in glob.glob('02_Practice/**/*.md', recursive=True):
        with open(filepath, 'r', encoding='utf-8') as f:
            content = f.read()
            if content.startswith('---'):
                yaml_end = content.index('---', 3)
                metadata = yaml.safe_load(content[3:yaml_end])
                metadata['filepath'] = filepath
                nodes.append(metadata)
    return nodes

def generate_challenge(node):
    """為指定節點生成 SCAMPER 挑戰"""
    letter = random.choice(list(SCAMPER_PROMPTS.keys()))
    name, template = SCAMPER_PROMPTS[letter]
    connection = random.choice(node.get('connections', ['其他已知概念']))
    prompt = template.format(title=node['title'], connection=connection)
    return letter, name, prompt

class ReviewClient(discord.Client):
    async def on_ready(self):
        channel = self.get_channel(CHANNEL_ID)
        nodes = load_practice_nodes()

        if not nodes:
            await channel.send("今天沒有待複習的節點，休息一下吧！")
            await self.close()
            return

        node = random.choice(nodes)
        letter, name, prompt = generate_challenge(node)

        embed = discord.Embed(
            title=f"🧠 每日知識挑戰：{node['title']}",
            description=f"目前等級：**{node.get('level', 'L1')}**\n\n"
                        f"💡 **SCAMPER 提問 ({letter} - {name})**\n{prompt}",
            color=0x00ff00
        )
        embed.set_footer(
            text="請在下方回覆你的想法，或記錄到 02_Practice 資料夾中。"
        )
        await channel.send(embed=embed)
        await self.close()

intents = discord.Intents.default()
client = ReviewClient(intents=intents)
client.run(TOKEN)
```

---

## 8. Telegram Bot 串接設定

由於您已有使用 BotFather 串接 GitHub 的經驗，以下簡要說明如何將 Telegram Bot 整合為系統的「快速輸入」介面。

### 8.1 建立 Telegram Bot（如尚未建立）

1. 在 Telegram 中搜尋 **@BotFather** 並開啟對話。
2. 發送 `/newbot`，依照指示設定 Bot 名稱與使用者名稱。
3. 取得 **Bot Token**，存入 `.env` 檔案與 GitHub Secrets。

### 8.2 設定 Webhook 接收訊息

建議使用 GitHub Actions 搭配 Python 腳本（`telegram_handler.py`）來處理 Telegram 訊息。當使用者傳送文字或語音至 Bot 時，腳本會自動將內容存入 `00_Inbox` 並 Commit 到 GitHub。

### 8.3 午休輕量推播

在 GitHub Actions 中建立 `lunch_reminder.yml`，設定 Cron 為 `30 4 * * 1-5`（UTC 時間，對應 UTC+8 的 12:30），透過 Telegram Bot API 發送輕量複習題：

```yaml
name: Lunch Review Reminder

on:
  schedule:
    - cron: '30 4 * * 1-5'

jobs:
  send_reminder:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install requests pyyaml
      - run: python Scripts/telegram_push.py
        env:
          TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
```

---

## 9. 疑難排解

### 9.1 常見問題

| 問題 | 可能原因 | 解決方案 |
|---|---|---|
| Bot 加入伺服器後顯示離線 | Bot 腳本未運行 | GitHub Actions 只在排程時間運行，Bot 不會常駐在線。這是正常的。 |
| Bot 無法發送訊息 | 權限不足 | 確認 Bot 在目標頻道有 `Send Messages` 和 `Embed Links` 權限。 |
| GitHub Actions 未觸發 | Cron 排程問題 | GitHub Actions 的 Cron 有 5-15 分鐘的延遲，這是正常的。也可以手動觸發測試。 |
| Webhook 未收到 GitHub 通知 | URL 格式錯誤 | 確認 Webhook URL 結尾有加上 `/github`。 |
| Token 失效 | Token 被重置或洩漏 | 回到 Developer Portal 重新生成 Token，並更新 GitHub Secrets。 |

### 9.2 測試清單

完成所有設定後，建議依序進行以下測試：

1. 在 GitHub Actions 頁面，手動觸發 `daily_review.yml`，確認 Discord `# 每日挑戰` 頻道收到推播。
2. 在本地 Push 一個新的 `.md` 檔案，確認 `# github-通知` 頻道收到 Webhook 通知。
3. 透過 Telegram Bot 發送一段文字，確認 `00_Inbox` 中出現對應的 `.md` 檔案。
4. 確認所有 GitHub Secrets 都已正確設定（Token、Channel ID、API Key）。

完成以上所有步驟後，您的 Discord 伺服器就已經準備好作為「個人知識內化系統」的通知與互動中心了。
