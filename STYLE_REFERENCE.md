# English Games — Style Reference Library（遊戲參考風格庫）

> **使用方式**：這份檔案收集了 `english-games-studio` 工作區內老師喜歡的遊戲視覺風格，**純屬參考，不必完全照搬**。
> - 每次製作新遊戲前，先詢問老師想選用以下哪一種參考風格，或嘗試全新風格。
> - **必備流程**：每次正式製作或大幅美化遊戲程式碼前，**先生成 16:9 介面效果圖給老師確認**，確認視覺與排版滿意後再動工寫程式。
> - 以後若製作了新的遊戲風格並獲得老師認可，也請順手新增一節與預覽圖記錄到這份檔案裡。

---

## Style 1: 童話繪本水彩風（Fairy-Tale Storybook Watercolor）
- **參考成品**：[`p6-second-conditional.html`](./p6-second-conditional.html)（*Charlie and the Chocolate Factory* — P6 Second Conditional）
- **預覽圖**：
  ![Style 1: Fairy-Tale Storybook Watercolor](./style-previews/style1_fairy_tale_watercolor.jpg)
- **視覺與排版特色**：
  - 溫暖奶油羊皮紙底色（`#fbf5e8`）、米白故事書主卡片（`#fffdf8`），四角點綴手繪糖果／星星捲邊。
  - 水彩／彩鉛童話繪本插圖（Base64 內嵌離線版）＋ 圓潤易讀的 `Fredoka` / `Nunito` 特大字體。
  - 頂部資料夾分頁列 ＋ 右上角音效開關（Web Audio API）＋ **Golden Ticket 星星進度條** ＋ 全遊戲一致的居中 Golden Ticket 底部按鈕列（`← Prev` | `🔍 Clue` | `Next →`）。
- **互動設計亮點**：
  - `Key Points` 溫習總結卡放最前面、兩段式雙空引導（橘色鎖定 → 紫色發亮）、純關鍵字高亮 `🔍 Clue`、答錯輕震小提示可重選、選項自動隨機洗牌。

---

## Style 2: 像素遊戲風格（Retro Pixel Art RPG）
- **預覽圖**：
  ![Style 2: Retro Pixel Art RPG](./style-previews/style2_pixel_art_rpg.jpg)
- **視覺與介面特色**：
  - 溫馨 16-bit 像素 RPG 對話框、雙層像素粗邊框、像素愛心／寶石進度條、復古 8-bit 晶片音效（Web Audio 合成）。
  - **課室可讀性關鍵**：標題與按鈕標籤採像素風格，**英文例句主文維持高清晰圓潤字體**，確保後排學生看字不吃力。
- **適合互動**：答對收集寶箱／發動小勇者勝利動作、答錯提示重試。

---

## Style 3: Mario 冒險闖關風格（Super Platformer Adventure）
- **預覽圖**：
  ![Style 3: Mario Platformer Adventure](./style-previews/style3_mario_platformer.jpg)
- **視覺與介面特色**：
  - 藍天白雲、綠草地、紅磚分頁、**金色問號方塊（`?`）與金幣進度條**、復古跳躍／吃金幣音效。
  - 採用原創可愛「紅帽小勇者」與奇幻水管／金幣磚塊致敬設計，活潑高對比，適合公開學校網站使用。
- **適合互動**：答對撞開 `?` 問號磚塊彈出金幣與星星、過關拉旗桿慶祝。

---

## Style 4: 風之谷奇幻動畫風格（Ghibli / Nausicaä Sky & Wind）
- **預覽圖**：
  ![Style 4: Nausicaa Ghibli Sky & Wind](./style-previews/style4_nausicaa_ghibli.jpg)
- **視覺與介面特色**：
  - 手繪動畫水彩晴空雲海、翠綠山谷風車、柔和微風光點，搭配溫潤羊皮紙卡片、細緻植物葉脈捲邊與風鈴音效鈕。
  - 原創御風滑翔翼少女手繪插畫致敬設計，畫面療癒護眼、故事感極強，特別適合 P5–P6 閱讀與文法單元。
