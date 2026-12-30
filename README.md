# 嘉豐作品集 / Portfolio

嘉豐的個人作品集合頁；純靜態、無 build step、無 package.json，Three.js r187 已 vendor 在本機 repo。

- Live（現行主頁）：https://fung2222.github.io/portfolio/
- Repository：`fung2222/portfolio`，部署分支 `main` 根目錄
- 新接手開發者／AI：先讀 [`AGENTS.md`](AGENTS.md) 與 [`HANDOVER.md`](HANDOVER.md)

## 五個可直接開啟的入口

| 檔案 | 現行角色 | 技術與內容 | Live |
|---|---|---|---|
| `index.html` | **現行正式主頁** | 「艦橋 BRIDGE」：太空船控制台 3D、8 張弧形 3D 面板、自寫 bloom、雷達、星空與行星；拖動轉頭、點面板開連結 | `/portfolio/` |
| `cyber.html` | 保留的替代視覺版 | 賽博朋克霓虹網格、Three.js 真 3D 卡片與自寫 bloom | `/portfolio/cyber.html` |
| `three.html` | 保留的替代視覺版 | 較簡潔的深色 Three.js 3D 卡片 | `/portfolio/three.html` |
| `console.html` | 無 WebGL 替代版 | CSS 3D 控制台，零 JS library 依賴 | `/portfolio/console.html` |
| `scroll.html` | 歷史長卷版 | 一頁式作品介紹與 WebGL 粒子海洋背景 | `/portfolio/scroll.html` |

這五頁是**各自獨立的完整頁面**，不是自動同步的模板。改作品名稱、說明或網址時，如果希望所有版本一致，必須逐頁檢查；只改 `index.html` 不會更新其他四頁。

## 本機依賴與不要刪的檔案

- `three.module.min.js`：`index.html`、`cyber.html`、`three.html` 以 `<script type="module">` 直接 import。
- `three.core.js`：`three.module.min.js` 內部再 import 的相依檔；**兩個檔案都必須保留**。
- `console.html` 不使用 Three.js；其他三個 3D 版本使用相對路徑 import，因此不能改檔名或移到子目錄而不改 import。
- `.nojekyll` 讓 GitHub Pages 直接按靜態檔提供服務。

## 本機預覽與驗收

```bash
python3 -m http.server 4173 --bind 127.0.0.1
# 開啟 http://127.0.0.1:4173/ 及五個 HTML 入口
```

Repo 沒有已提交的自動化測試。修改後至少用桌面與手機寬度開啟五頁，檢查：

1. 無 JavaScript 未捕捉錯誤、無本機 module 404。
2. WebGL 可建立時場景可顯示；`index.html` 在 WebGL 失敗時仍應顯示 `#fallback` 連結。
3. 所有作品連結仍指向正確網址；AI 管家目前是刻意鎖定的私人項目（`href:null`），不要未經確認公開。
4. 若改作品卡，使用 `grep -n "fung2222.github.io"` 或搜尋產品網址檢查所有入口，避免五個版本不同步。

## 目前作品卡資料

- SONO WORLD 在作品集五頁統一為：標題 `SONO WORLD`、定位 `PWA · 放鬆`（scroll 版為 `PWA · 放鬆與助眠`），說明其沉浸式放鬆空間、環境聲與桌布，連結 `https://fung2222.github.io/sono/`。
- 舊描述「桌布、工具、小遊戲」已在 2026-12-30 全部移除。

部署方式與細節見 [`HANDOVER.md`](HANDOVER.md)。
