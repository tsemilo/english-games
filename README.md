# 🏫 小學英文課堂遊戲工作室 (English Games Studio)

這是整合後的專屬 Antigravity 遊戲設計與發布工作區（已連接 GitHub Pages：`https://tsemilo.github.io/english-games-studio/`）。系統已經記住您的**小二**與**小六**學生特性，以及您希望的**「先討論構思、確認風格效果圖與教學建議，確認後才生成遊戲」**工作流程。

---

## 📁 資料夾與檔案說明

- `GEMINI.md`：工作區核心規則（自動記憶小二、小六學生特性、兩階段設計流程與 GitHub 自動同步規範）。
- `STYLE_REFERENCE.md` & `style-previews/`：遊戲視覺風格參考庫與 16:9 風格預覽圖。
- `.agents/skills/design-english-game/`：英文學習遊戲的專業設計與程式規範。
- `prompts/new-game-template.md`：快速開始新遊戲的提問範本（複製貼上即可使用）。
- `site-assets/`：Google Sites 遊戲大廳卡片預覽截圖。
- `games/assets/`：各遊戲開發時使用的原始圖片素材。
- 根目錄 `*.html`：所有生成並發布於 GitHub Pages 的單一檔案 HTML 遊戲。

---

## 🎮 目前已發布的遊戲

- `p2a-ch6-verb-form.html` — 小二 P2A Ch.6 Hedgie's Ice Cream Catch（動詞形式）
- `p2a-ch6-verb-forms-3-stages.html` — 小二 P2A Ch.6 動詞形式三關卡版本
- `p6-second-conditional.html` — 小六 *Charlie and the Chocolate Factory*（Second Conditional）
- `P6_Chocolate_Factory_Adventure.html` — 小六巧克力工廠冒險

---

## 🚀 每次想做新遊戲時，怎麼開始？

### 步驟 1：打開這個工作區
在 Antigravity 中開啟資料夾：
`C:\Users\M\.gemini\antigravity\scratch\english-games-studio`

### 步驟 2：輸入您的課堂需求
您可以直接打字，或複製 [new-game-template.md](./prompts/new-game-template.md) 裡的範本填寫：
- **對象**：小二 或 小六
- **課堂重點**：今天要教或鞏固的單字、句型、文法
- **學生程度補充**：例如「這次有幾個特別難記的字，需要多重複幾次」
- **遊戲點子**：例如「打地鼠」、「賓果」、「密室逃脫選門」、「記憶配對」

### 步驟 3：討論構思與確認視覺效果圖
Antigravity **不會馬上寫程式**，而是會先為您整理教學建議、學生視角試玩，並依 `STYLE_REFERENCE.md` 生成 16:9 介面效果圖給您確認。

等您覺得構思與視覺都滿意了，只要說：**「可以了，請幫我生成遊戲！」**，系統就會在根目錄產生完整的 `.html` 遊戲檔、用內建瀏覽器實測，並自動推送至 GitHub `tsemilo/english-games-studio`。
