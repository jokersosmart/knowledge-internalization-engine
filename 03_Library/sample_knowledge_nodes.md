# 第一批核心知識節點範例 (Sample Knowledge Nodes)

本文件提供了「知識內化引擎」的第一批核心知識節點範例卡片。這些範例展示了 Joker 最常用的四個思考框架在系統中的完整呈現方式，包含 YAML Frontmatter 的所有欄位、內容結構與跨領域連結。

## 1. 4! 思考框架 (一體兩面三階段四元素)

```markdown
---
title: 4! 思考框架（一體兩面三階段四元素）
status: library
ef: 2.8
interval: 120
next_review: 2026-08-18
repetitions: 8
mastery_level: Expert 🏆
tags: [thinking_model, core_framework, decision_making]
linked_concepts: [SCAMPER_Framework, Socratic_Recursive_Analysis]
created: 2026-01-15
last_reviewed: 2026-04-20
progress: "[██████████] 100%"
---

# 4! 思考框架（一體兩面三階段四元素）

## 核心定義

4! 思考框架是一套結構化的分析工具，將任何事物拆解為四個維度進行全方位思考。
「4!」代表 4 的階乘（4 × 3 × 2 × 1 = 24），象徵這四個維度的排列組合能產生豐富的思考角度。

## 框架結構

### 一體：一件事情
任何分析的起點都是明確定義「你在思考的那一件事」。模糊的問題會導致模糊的答案。

### 兩面：對自己、對別人
每件事都有兩個觀察視角。「對自己」是內在影響（我的能力、我的感受、我的成長），
「對別人」是外在影響（對團隊、對客戶、對社會的價值）。

**兩種模式**：
- **序列式思考**：先從「對自己」出發，確認自身狀態後再考慮「對別人」。適合個人決策。
- **平行式思考**：同時考慮兩面，尋找雙贏解。適合協作與談判情境。

### 三階段：過去、現在、未來
將時間軸納入分析，避免只看當下的片面思考。

### 四元素：Input data、Input control、Library、Output
這是框架的核心引擎：
- **Input data**：每次重新投入的努力（如練習、閱讀、實驗）。
- **Input control**：可控制的決策（如選擇學什麼、用什麼方法）。
- **Library**：已內化的知識與能力（不需要查資料就能運用的）。
- **Output**：產出的成果（文章、專案、決策）。

> **Output 的流動性**：過去的 Output 會成為現在的起點。
> 若該 Output 需要持續練習才能維持，它回流為 Input data；
> 若已完全內化，它沉澱為 Library。

## 應用場景

### 場景一：評估是否學習新技能（如 Power BI）
- **一體**：學習 Power BI 這件事。
- **兩面（對自己）**：提升數據分析能力，增加職涯競爭力。
- **兩面（對別人）**：能為團隊產出更好的報表，幫助主管做決策。
- **三階段（過去）**：過去用 Excel 做分析，效率有限。
- **三階段（現在）**：正在學習 DAX 基礎語法。
- **三階段（未來）**：希望能獨立建立互動式 Dashboard。
- **四元素**：Input data = 每日練習 DAX；Input control = 選擇從官方教程開始；
  Library = 已熟悉的 Excel 函數概念；Output = 第一個 Power BI 報表。

## 與其他框架的連結
- 搭配 [[SCAMPER_Framework]]：用 SCAMPER 的「結合 (C)」思考 4! 框架能否與其他分析工具結合。
- 搭配 [[Socratic_Recursive_Analysis]]：對每個元素持續追問「為什麼」以深化理解。
```

---

## 2. SCAMPER 創意思考框架

```markdown
---
title: SCAMPER 創意思考框架
status: library
ef: 2.7
interval: 90
next_review: 2026-07-19
repetitions: 7
mastery_level: Expert 🏆
tags: [thinking_model, creativity, innovation]
linked_concepts: [4_Factor_Thinking, Socratic_Recursive_Analysis]
created: 2026-02-01
last_reviewed: 2026-04-20
progress: "[██████████] 100%"
---

# SCAMPER 創意思考框架

## 核心定義

SCAMPER 是一套系統化的創意思考工具，由 Bob Eberle 在 1971 年提出。
它透過七個動詞引導使用者從不同角度重新審視既有的概念、產品或流程，從而激發創新想法。
Joker 將其視為最常用的思考框架之一，特別適合用於跨領域知識的連結與重組。

## 七個維度

### S — Substitute（替代）
> 能用什麼來替代？

思考現有元素中，哪些可以被其他東西取代。替代的對象可以是材料、流程、人員、工具或概念。

**範例**：在 IC 設計的 debug 流程中，能否用 AI 輔助工具（如 Claude Code）替代部分手動 code review？

### C — Combine（結合）
> 能跟什麼結合？

將兩個看似無關的事物組合在一起，創造新的價值。這是跨領域學習者最強大的武器。

**範例**：將麥肯錫的 MECE 原則與 Power BI 的資料建模結合，建立一套「互斥且完整」的 Dashboard 設計方法論。

### A — Adapt（調整）
> 能調整什麼？

觀察其他領域的成功案例，思考如何將其調整後應用到自己的情境中。

**範例**：將遊戲設計中的「新手教學」機制，調整後應用到知識內化引擎的 Onboarding 流程。

### M — Modify / Magnify / Minimize（修改 / 放大 / 縮小）
> 能放大或縮小什麼？

改變事物的規模、形狀、頻率或強度。放大優勢，縮小劣勢。

**範例**：將間隔複習的頻率「放大」（更頻繁）用於特別難記的概念；將筆記的長度「縮小」為一句話核心摘要。

### P — Put to other uses（其他用途）
> 還能用來做什麼？

思考現有的知識或工具是否能在完全不同的場景中發揮作用。

**範例**：4! 思考框架除了用於個人學習規劃，還能用來做什麼？例如：用於面試準備（分析自己 vs. 面試官的視角）。

### E — Eliminate（消除）
> 能去掉什麼？

簡化是創新的重要途徑。思考哪些步驟、功能或資訊是多餘的。

**範例**：在知識筆記中，能否消除冗長的引用，只保留核心概念與自己的理解？

### R — Reverse / Rearrange（反轉 / 重新排列）
> 能重新安排順序嗎？

改變事物的順序、因果關係或角色，可能產生意想不到的效果。

**範例**：傳統學習是「先讀書再做題」，如果反轉為「先做題再讀書」（即 Test-Driven Learning），效果會如何？

## 與其他框架的連結
- 搭配 [[4_Factor_Thinking]]：對 4! 框架的每個元素進行 SCAMPER 分析，可以產生 7×4=28 個思考角度。
- 搭配 [[Socratic_Recursive_Analysis]]：對 SCAMPER 產生的每個想法追問「為什麼這樣做會更好？」。
```

---

## 3. 蘇格拉底式遞迴分析

```markdown
---
title: 蘇格拉底式遞迴分析
status: practicing
ef: 2.4
interval: 15
next_review: 2026-05-05
repetitions: 4
mastery_level: Intermediate ⚔️
tags: [thinking_model, critical_thinking, philosophy]
linked_concepts: [4_Factor_Thinking, SCAMPER_Framework, First_Principles_Thinking]
created: 2026-03-01
last_reviewed: 2026-04-20
progress: "[██████░░░░] 60%"
---

# 蘇格拉底式遞迴分析

## 核心定義

蘇格拉底式遞迴分析是一種深度思考方法，其核心操作極為簡單：
對任何陳述或結論，交替追問「為什麼？(Why?)」與「所以呢？(So what?)」，
持續迭代直到問題變得沒有意義（即觸及公理、價值觀或無法再分解的基本事實）為止。

這個方法的名稱來自古希臘哲學家蘇格拉底的「產婆術 (Maieutics)」——
透過不斷提問，幫助對方（或自己）「生出」隱藏在表面之下的深層理解。

## 操作方法

### 步驟一：選定一個陳述
從任何一個你認為「理所當然」的結論開始。

### 步驟二：追問「為什麼？」
挖掘這個結論背後的原因或假設。

### 步驟三：追問「所以呢？」
探索這個原因的延伸意義或實際影響。

### 步驟四：遞迴迭代
對步驟二或步驟三的答案，再次追問「為什麼？」或「所以呢？」。
持續進行，直到答案開始重複或觸及無法再分解的基礎。

## 應用範例

**起始陳述**：「我應該學 Power BI。」

| 迭代 | 問題 | 回答 |
|---|---|---|
| 1 | 為什麼？ | 因為數據分析能力在職場上很重要。 |
| 2 | 為什麼數據分析能力重要？ | 因為能用數據支持決策，減少主觀判斷的風險。 |
| 3 | 所以呢？ | 所以我如果學會 Power BI，就能在團隊中提供更有價值的分析報告。 |
| 4 | 為什麼這對我重要？ | 因為我想在職涯中展現不只是技術能力，還有商業思維。 |
| 5 | 所以呢？ | 所以學 Power BI 不只是學工具，而是在培養「用數據說故事」的能力。 |
| 6 | 為什麼「用數據說故事」是終極目標？ | 因為... (此處開始觸及個人價值觀，遞迴可以停止) |

**洞見**：透過遞迴分析，原本模糊的「我應該學 Power BI」被深化為「我要培養用數據說故事的能力」，
這個更清晰的目標能指導學習的方向與深度。

## 與其他框架的連結
- 搭配 [[4_Factor_Thinking]]：對 4! 框架中的每個「為什麼」答案，
  用四元素（Input data, Input control, Library, Output）進行結構化分析。
- 搭配 [[SCAMPER_Framework]]：當遞迴分析觸底時，用 SCAMPER 的「反轉 (R)」
  嘗試從相反方向重新提問，可能發現新的思考路徑。
```

---

## 4. 知識節點範本 (Template)

以下是建立新知識節點時使用的空白範本，存放於 `99_System/templates/knowledge_node.md`：

```markdown
---
title: [概念名稱]
status: input          # input | practicing | library
ef: 2.5                # Easiness Factor (SM-2 初始值)
interval: 0            # 複習間隔天數
next_review: [YYYY-MM-DD]
repetitions: 0         # 成功複習次數
mastery_level: Novice 🌱  # Novice 🌱 | Intermediate ⚔️ | Expert 🏆
tags: []
linked_concepts: []
created: [YYYY-MM-DD]
last_reviewed: null
progress: "[░░░░░░░░░░] 0%"
---

# [概念名稱]

## 核心定義
[用一段話定義這個概念的本質。]

## 為什麼重要？（蘇格拉底式追問）
[對「為什麼要學這個」進行至少 3 層遞迴追問。]

## 應用場景
[列出 1-2 個具體的應用場景，最好與 Joker 的工作或生活相關。]

## SCAMPER 思考
[選擇 SCAMPER 中的 1-2 個維度，對這個概念進行創意延伸。]

## 與其他知識的連結
[使用 [[Wiki-style links]] 連結到相關的知識節點。]

## 我的理解（用自己的話說）
[這是「教別人」輸出驗證的核心區域。用最簡單的語言解釋這個概念。]
```
