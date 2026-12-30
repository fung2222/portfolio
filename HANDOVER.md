# Portfolio 集合網站 — 完整交接文件

> 最後整理：2026-12-30  
> 目標：讓任何 AI 或新開發者能安全修改這個作品集合頁，並清楚知道哪些版本頁、vendor 與鎖定項目不可誤刪。

## 1. 基本資料

- Repo：`https://github.com/fung2222/portfolio`
- 正式分支：`main`
- Live 主頁：https://fung2222.github.io/portfolio/
- 部署方式：GitHub Pages 直接發佈 `main` 根目錄；根目錄有 `.nojekyll`，無 CI build、無 GitHub Actions、無後端。
- 網站作用：作為多個 PWA、工具、遊戲、資料庫與私人 AI 項目（目前鎖定）的集合入口，並非其中任何產品的內容管理後台。

## 2. 五個頁面各自的角色

| 檔案 | Live URL | 地位 | 實作摘要 |
|---|---|---|---|
| `index.html` | `https://fung2222.github.io/portfolio/` | **正式現行版** | 艦橋 BRIDGE；Three.js module；8 張有厚度的弧形 3D 面板；青／橙雙色光；自寫 bloom；26 粒發光按鍵與雷達；2600 粒星、星雲與行星；手機 2×4、桌面 4×2 |
| `cyber.html` | `https://fung2222.github.io/portfolio/cyber.html` | 保留的賽博朋克替代版 | Three.js module、霓虹網格與 bloom |
| `three.html` | `https://fung2222.github.io/portfolio/three.html` | 保留的簡潔 3D 版 | Three.js module、深色 3D 卡片 |
| `console.html` | `https://fung2222.github.io/portfolio/console.html` | 保留的無 WebGL 版 | 純 CSS 3D 面板與 HTML 卡片，無外部 JS library |
| `scroll.html` | `https://fung2222.github.io/portfolio/scroll.html` | 歷史一頁式長卷版 | 作品卡完整段落介紹、WebGL 粒子海洋背景；commit 歷史註明「舊長卷版存為 scroll.html」 |

重要結論：

1. 五個頁面都是真正存在的入口，**不是 template、partial 或已被取代可隨手刪的檔案**。本輪沒有刪任何 HTML。
2. `README.md` 舊稱「全部單一 HTML」已不準確，因為 repo 現有 5 個獨立 HTML 與兩個共享 Three.js 檔案。本次已改寫 README 澄清。
3. 五頁沒有共用外部資料 JSON，作品卡資料直接寫在各頁內。這是此 repo 最大的維護風險：改了主頁不等於其他版本同步。

## 3. 作品卡資料位置（修改作品必查）

### JS 陣列版

- `index.html`：第 69 行附近 `<script type="module">` 內的 `const NODES = [...]`（行號可能隨修改移動，以 `const NODES` 搜尋為準）。
- `cyber.html`：搜尋 `const NODES`（或檔案內卡片資料陣列）並檢查 `Sono` 項目。
- `three.html`：同樣搜尋 `NODES`。

每個 node 大致形如：

```js
{ n:'03', st:'LINKED', tag:'...', title:'...', desc:'...', href:'https://...' }
```

鎖定項目還有 `locked:true`。`index.html` 頂部 HUD 寫有固定文字 `08 NODES`，如果將來增減節點數量，這個靜態數字也要一併更新。

### HTML 固定卡版

- `console.html`：搜尋 `<a class="tile"`，每張卡包含編號、狀態、tag、`h2` 名稱與說明 `p`。
- `scroll.html`：搜尋 `<li><a class="work"`；另外頁面 `<meta name="description">` 也列有產品名稱，新增重要產品時可一併檢查。

### 標準核對命令

在本 repo 根目錄執行（Git Bash／Linux 均可）：

```bash
grep -RIn "fung2222.github.io/sono" -- *.html
grep -RIn "桌布、工具、小遊戲" -- *.html   # 應該沒有輸出
```

## 4. SONO WORLD 整合現況

- 正式連結：`https://fung2222.github.io/sono/`
- 正式名稱：`SONO WORLD`（五頁均已由舊的 `Sono` 統一為官方寫法）
- 產品定位：沉浸式放鬆空間／助眠；6 個核心聲景世界＋3 幅桌布靜景、119 張桌布、CC0 環境聲、睡眠計時與離線 PWA。它已不是舊版的「桌布、工具、小遊戲」網站。
- 五頁顯示文案（本輪更新後）：
  - index／cyber／three：tag `PWA · 放鬆`，title `SONO WORLD`，desc `沉浸式放鬆空間`
  - console：tag `PWA · 放鬆`，`h2` 為 `SONO WORLD`，段落 `沉浸式放鬆空間`
  - scroll：meta `PWA · 放鬆與助眠`，`h2` 為 `SONO WORLD`，描述「結合環境聲、睡眠計時、全螢幕靜景與 9:16 桌布的沉浸式放鬆空間。」，頁面 meta description 同步用 `SONO WORLD`
- 如需進一步瞭解 SONO 產品本身，應讀其獨立 repo `fung2222/sono` 的 `AGENTS.md` 與 `docs/HANDOVER.md`，不要靠作品集卡片推測產品功能。

## 5. 其他八個面板現況與邊界

以本輪 `index.html` 的 `NODES` 為準：

1. 港式 MBTI：`https://fung2222.github.io/hk-mbti/`
2. 快圖 PDF：`https://fung2222.github.io/pdf-zoom/`
3. SONO WORLD：`https://fung2222.github.io/sono/`
4. 電玩次元：`https://fung2222.github.io/cyber-arcade/`
5. 失控飛碟：`https://fung2222.github.io/neon-swarm/`
6. UAP 資料庫：`https://fung2222.github.io/uap-investigation/v2/`（留意有 `/v2/`，不要擅改回根路徑）
7. Project X：`https://fung2222.github.io/project-x/`
8. AI 管家：**私人、刻意鎖定**，`href:null`、`locked:true`，說明為操控 Jellyfin、找字幕。不要公開私人伺服器地址、不要把 `href:null` 當成壞連結而隨意填值，也不要刪除前不問站主。

## 6. 視覺與程式架構

### `index.html`（現行版）

- 單檔包含 CSS、HTML 結構與 `<script type="module">` 程式。
- 直接 `import * as THREE from './three.module.min.js'`。
- `NODES` 同時驅動 WebGL 面板與 `#fallback`。WebGL renderer 建立失敗時會將 fallback 設為顯示並產生 HTML 連結。
- 拖動改變視角 yaw／pitch；點擊面板開對應外部連結。手機直向以 2×4、桌面 4×2 排列，跟隨 aspect 調整。
- 不要隨意將 `<script type="module">` 改成傳統 script，因為它依賴 ES module import 與作用域。

### Three.js 本地檔案

- `three.module.min.js`：ES module 入口。
- `three.core.js`：被 `three.module.min.js` 以相對路徑 import 的核心實作（已確認檔內有引用）。
- README 記錄 vendor 版本為 Three.js r187。若要升級 vendor，必須成對更新並驗證所有 import；不要從 CDN 偷換或只換其中一檔。

### `scroll.html` 與其他版本

- `scroll.html` 內嵌原生 WebGL 背景與較完整文案，字體與配色延續早期長卷設計。
- `console.html` 無 Three.js，適合快速檢查純連結資料。
- 各版本視覺方向不同是刻意保留，不要求它們最終長得一樣；但產品名稱、連結與事實描述應避免互相矛盾。

## 7. 本機預覽與測試

沒有 `package.json` 或自動化測試。用本地 HTTP server，不可用 `file://`（ES module import 會被 CORS 限制）：

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

建議用 Playwright 或真實瀏覽器檢查五個入口，最少涵蓋 390×844 與 1280×900：

1. 收集 `pageerror`、console error、`requestfailed` 與 4xx/5xx response；`three.core.js` 與 `three.module.min.js` 必須 200。
2. 五頁都能搜尋到 `SONO WORLD` 與 `https://fung2222.github.io/sono/`，而且搜不到舊 `桌布、工具、小遊戲`。
3. 檢查橫向 overflow；3D 場景本身固定在 canvas，頁面不應橫向捲動。
4. `index.html` 若頭部模擬 WebGL 不可用，確認 `#fallback` 仍列出可點連結；其他版本也要能操作或讀取卡片。
5. 檢查每個外部連結的 `href` 正確，不論當時外部網站是否短暫維護；若要連線檢查，只對 HEAD/GET 200 與重導向作參考。
6. 鍵盤與觸控：這個作品集的 3D 版本以拖動與點擊為主，不要未經檢查就聲稱完全符合鍵盤操作。修改互動時另補測試。

## 8. Git、部署與驗收流程

- 部署分支 `main`，檔案位於根目錄，沒有 `dist/` 或 build output。
- 提交前確認只包含預期檔案，尤其不要誤提交本地測試腳本、node_modules 或臨時截圖。
- 推送命令（需使用者授權）：`git push origin main`。
- GitHub Pages 通常在數十秒至數分鐘更新。驗收時直接請求：
  - `https://fung2222.github.io/portfolio/`
  - `https://fung2222.github.io/portfolio/cyber.html`
  - 其餘三個版本 URL
- 可附加 `?verify=<commit>` 避免 HTTP cache，確認 HTML 中 SONO 標題與描述已更新，並以真實瀏覽器開頁確認沒有 script error。
- 若 GitHub 顯示已部署但舊頁仍存在，先看是否開錯路徑（例如舊書籤指向 `scroll.html`）；五個 URL 本來就是不同設計。

## 9. 本次（2026-12-30）整理與刻意保留項目

已完成：

- 將五個入口中的 Sono 標題、分類標籤與描述統一更新為目前 SONO WORLD 的放鬆／助眠定位，移除所有「桌布、工具、小遊戲」舊描述。
- 更新 `scroll.html` meta description。
- 修正 `index.html` 原本已存在的 GLSL 編譯錯誤：格線函式原名 `gl_` 使用保留前綴，會令 ShaderMaterial fragment shader 編譯失敗；已改名為 `gridLine` 並經 Chromium console 驗證。
- 新增 `AGENTS.md` 與本文件，重寫過時的 `README.md`。

刻意保留、不可因「看起來重複」而刪除：

- `cyber.html`、`three.html`、`console.html`、`scroll.html`：均為站主保留的不同視覺版本，且有獨立公開 URL。
- `three.core.js` 與 `three.module.min.js`：兩者同時需要。
- `.nojekyll`：確保 GitHub Pages 不經 Jekyll 處理。

本次未新增產品、未刪除任何節點，亦未公開私人 AI 管家連結。
