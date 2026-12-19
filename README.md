# 作品集 / Portfolio

嘉豐嘅作品控制台（全部單一 HTML + vendor 咗 three.js r187）：

- `index.html` — **艦橋 BRIDGE（現行）**：太空船控制台 3D
  - 8 張真 3D 面板（有厚度、弧形排、微微後仰）、雙色打光（青主光＋橙補光）、背後光斑、自寫 bloom
  - 艦橋結構：左右柱＋頂梁＋下檻＋天花燈槽（camera 子物件，跟 aspect 自動對位）
  - 檯面：弧形控制台 + 26 粒呼吸發光按鍵 + 自轉雷達盤
  - 窗外：2600 粒星、兩團星雲、遠處行星 + 光暈
  - 拖動＝轉頭望四周（yaw ±0.5、pitch −0.22~0.3）、點面板開連結；手機 2×4、桌面 4×2
- `cyber.html` — 賽博朋克版（霓虹網格 + bloom）
- `three.html` — 普通深色 3D 卡片版
- `console.html` — CSS 3D 版（零依賴、冇 WebGL）
- `scroll.html` — 舊長卷作品集（WebGL 粒子海洋背景）

Live: https://fung2222.github.io/portfolio/
