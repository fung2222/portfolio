# AGENTS.md — Portfolio AI 接手規則

開始前必讀 `HANDOVER.md` 與 `README.md`。

- 本 repo 是純靜態 GitHub Pages 網站，正式入口 `main` 根目錄的 `index.html`，Live 為 `https://fung2222.github.io/portfolio/`。
- 不要引入框架、打包器或外部 CDN。Three.js 使用本機 `three.module.min.js`，它同時依賴 `three.core.js`；這兩個檔案都不能當多餘 vendor 刪除。
- `index.html` 是目前正式設計；`cyber.html`、`three.html`、`console.html`、`scroll.html` 是刻意保留的替代／歷史版本。使用者沒有明確要求時不要刪除或改寫它們的設計。
- 作品資料分散在五個獨立 HTML 中：index／cyber／three 在 JS `NODES` 陣列，console 與 scroll 在 HTML。更新產品名稱、說明或連結時必須五頁一起搜尋核對。
- SONO WORLD 連結固定為 `https://fung2222.github.io/sono/`。不要恢復舊描述「桌布、工具、小遊戲」；它是沉浸式放鬆空間，包含環境聲、睡眠計時、靜景與 9:16 桌布。
- 第 08 節點「AI 管家」是刻意 `locked:true, href:null` 的私人項目；不要自行填入私人 URL 或改公開。
- 頁面文案多使用粵語，這是作品集本身的語氣，可保留；與外部產品官方名稱（例如 `SONO WORLD`）保持官方寫法。
- 修改後以 HTTP server 預覽（不要 `file://`），在 390×844 與桌面尺寸檢查五頁 console、module 404、連結與 overflow。
- 沒有經使用者授權不要 commit／push 或公開私人資料。獲授權 push 後，直接 fetch live 頁面加 cache-busting query，確認 GitHub Pages 已提供新 HTML，而不只檢查 git push 成功。
