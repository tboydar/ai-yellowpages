# AI 黃頁目錄（AI Yellow Pages）

AI 黃頁目錄是一個以 Astro 建置的單頁式靜態展示站，用來呈現「讓 AI 搜尋引擎找到商家」的產品概念。頁面以繁體中文撰寫，展示商家卡片、AEO（Answer Engine Optimization）說明，以及以 p5.js 製作的互動視覺效果。

> 目前版本是前端靜態 Demo：商家資料直接寫在頁面中，申請表單尚未串接後端、資料庫或通知服務。

## 功能亮點

- **單頁式商家目錄**：以卡片呈現商家名稱、分類、簡介、地區與服務標籤。
- **AEO 概念說明**：介紹 ChatGPT、Claude、Meta AI 等 AI 引擎可能如何理解商家資訊。
- **互動視覺效果**：使用 p5.js 呈現首頁網路節點背景與 AI 爬蟲活動模擬。
- **響應式版面**：內建手機版斷點，商家卡片、統計區與表單會隨螢幕寬度調整。
- **靜態輸出**：透過 Astro 產生可部署到靜態主機的 `dist/` 目錄。

## 技術堆疊

- [Astro](https://astro.build/) 7
- [Bun](https://bun.sh/)（套件管理與執行 scripts；lockfile 為 `bun.lock`）
- [p5.js](https://p5js.org/)（由 CDN 載入）
- Google Fonts（Inter、Noto Sans TC、JetBrains Mono）

## 環境需求

- Node.js 22.23.4 以上（本機建置使用 Node.js 26）
- 已安裝 Bun
- 可連線至 npm registry 以下載相依套件

## 安裝與本機開發

```bash
# 安裝相依套件
bun install --frozen-lockfile

# 啟動開發伺服器
bun run dev
```

Astro 預設會在本機顯示開發伺服器網址（通常是 `http://localhost:4321/`）。

## 建置與預覽

```bash
# 產生靜態網站到 dist/
bun run build

# 本機預覽建置結果
bun run preview
```

## 常用 scripts

| 指令 | 用途 |
| --- | --- |
| `bun run dev` | 啟動 Astro 開發伺服器 |
| `bun run build` | 建置靜態網站 |
| `bun run preview` | 預覽建置後的網站 |
| `bun run astro` | 執行 Astro CLI |

## 專案結構

```text
.
├── public/
│   ├── favicon.ico
│   └── favicon.svg
├── src/
│   └── pages/
│       └── index.astro      # 主要單頁內容、樣式與 p5.js 動畫
├── astro.config.mjs         # Astro 設定（目前使用預設設定）
├── package.json             # scripts 與 Astro 相依套件
├── tsconfig.json            # TypeScript 設定（繼承 Astro strict preset）
├── bun.lock                 # Bun lockfile
└── .gitignore
```

## 內容維護

- 商家卡片目前直接維護在 `src/pages/index.astro` 的 `DIRECTORY` 區段。
- 頁面文案、類別樣式與 p5.js 動畫也位於同一個檔案中；修改前建議先搜尋對應的 HTML 註解或 CSS 區段標題。
- 申請表單目前只顯示 Demo 提示，不會真的寄出 Email 或保存資料。

## 一張商家卡需要哪些可查證的資料？

以[首頁](src/pages/index.astro)的「好時光咖啡」為例，店名可對應 `name`，「台北 · 大安區」只能協助確認地區。若要製作 `LocalBusiness` 資料，應先向店家核實街道門牌與營業時間，再依 [Google 在地商家結構化資料指南](https://developers.google.com/search/docs/appearance/structured-data/local-business)整理 `address` 等欄位。不要從畫面中的勾選圖示推論驗證狀態。

在專案根目錄可以分開盤點卡片與 JSON-LD 標記。

```sh
grep -c 'class="biz-card"' src/pages/index.astro
grep -c 'application/ld+json' src/pages/index.astro
```

目前分別是 `6` 與 `0`。第二行沒有命中時 `grep` 會回傳狀態碼 1。這兩個數字只描述原始檔，無法證明搜尋引擎已收錄任何商家。

## 常見問題

### 這個網站現在真的會收錄商家嗎？

目前不會。此 repo 是前端展示頁，尚未包含申請審核、資料儲存、Email 通知或後台管理流程。

### 建置後要部署到哪裡？

`bun run build` 會輸出靜態檔案到 `dist/`，可部署到支援靜態網站的平台。實際部署方式依平台而定，此 repo 目前沒有內建部署設定。

### 為什麼頁面需要外部網路連線？

頁面由 CDN 載入 p5.js，並向 Google Fonts 請求字型；離線預覽時這些資源可能無法正常載入。

### 有自動化測試或 lint 嗎？

目前 `package.json` 尚未定義測試、lint 或型別檢查 script；可用的基本驗證方式是執行 `bun run build`。
