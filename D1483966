# 城中異客｜臺中東協廣場影展專題網站

行銷系大二影展專題「城中異客」的介紹網站。主題聚焦於臺中東協廣場周邊的異國文化、街景與城市日常，延續先前完成的 `index05.html` 語意結構並整合影展短片、分頁導覽與響應式設計。

- 作者：陳薇予（D1483966）
- 課程：Project 1（115-1 行銷系）
- 製作方式：Vibe Coding，用 AI（Gemini）依照我的指令產生程式碼，再由我檢查、預覽與修改

## 網站連結

- GitHub：https://github.com/weiyu960615/HW05
- 前次語意頁參考：https://weiyu0615.free.je/index05.html
- InfinityFree：https://weiyu0615.free.je/
- Vercel：（部署後填入你的 Vercel 網址，例如 https://your-project.vercel.app/）

## 我使用的 Vibe Coding 指令

以下是製作這個網站時，我給 AI 的主要指令，依使用順序排列。

### 1. 指定主題與影展素材

> 我要做的是大二「您自己的影展專題介紹」，主題是「城中異客」，影展影片網址是 https://youtu.be/p6QAc2earo8?si=sw8b0yNO2yz4oinq，並延續我之前做的 https://weiyu0615.free.je/index05.html 語意結構。

AI 保留原本的文字、清單、表格、照片、YouTube 影片嵌入、頁內導覽與資料來源，並補充 Google 地圖與更清楚的閱讀層次。

### 2. 依照作業要求檢查與擴充

> 請依照開學至今所學建立具導覽列、側邊欄與分頁的完整網頁，需有 SEO、Grid System、RWD、CSS 切割放進 css 資料夾、圖片放進 images 資料夾，以及 md 說明檔。

AI 對照 Project 1 規範，將單頁擴充為多頁架構（`index.html`、`guide.html`、`about.html`），加入共用導覽列與側邊欄，並規劃模組化 CSS 與圖片路徑。

### 3. 整理樣式與版面細節

> 在原有語意結構上加入 CSS，調整配色、文字、間距、框線與媒體呈現，讓手機與桌機都能完整顯示。

AI 將樣式拆分為 `reset.css`、`layout.css`、`style.css`，使用 CSS Grid 處理雙欄與卡片版面，並以 `@media` 調整手機版側邊欄與表格捲動。

### 4. 確認交付與部署流程

> 產出可放上 GitHub 的 md 說明檔，並準備替換 InfinityFree 首頁與同步部署至 Vercel。

整理檔案結構與上傳檢查清單，確保相對路徑在本機、InfinityFree 與 Vercel 環境下都能正常載入。

## 網站結構

```text
├── index.html          首頁（Landing Page）：專題介紹、YouTube 影片、清單、表格、地圖、頁內導覽、資料來源
├── guide.html          景點與地圖：拍攝動線、取景亮點、Google 地圖
├── about.html          團隊與製作：CSS 模組化說明、專題製作紀錄
├── PROMPT.md           本說明檔（Vibe Coding 指令與專案紀錄）
├── css/
│   ├── reset.css       基礎樣式：重置、字型、色彩變數與連結設定
│   ├── layout.css      版面：導覽列、Grid 雙欄版面、側邊欄與頁尾
│   └── style.css       元件與 RWD：卡片、框線、表格、影片/地圖比例與手機斷點
└── images/
    ├── poster.jpg      專題封面或東協廣場街景照片
    └── scene1.jpg      實地走訪與拍攝花絮照片
