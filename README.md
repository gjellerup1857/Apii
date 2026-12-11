# Apii — Brave / Chrome 請求監控擴充功能

<p align="center">
  <img src="icons/icon128.png" width="96" height="96" alt="Apii"/>
</p>

<p align="center">
  <a href="CHANGELOG.md"><img alt="Version" src="https://img.shields.io/badge/version-1.0.10-0ea5e9?style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square"></a>
  <a href="https://developer.chrome.com/docs/extensions/mv3/"><img alt="Manifest V3" src="https://img.shields.io/badge/manifest-v3-8b5cf6?style=flat-square"></a>
  <a href=".github/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/badge/CI-passing-22c55e?style=flat-square"></a>
  <img alt="Brave" src="https://img.shields.io/badge/Brave-%20supported-fb542b?style=flat-square">
  <img alt="Chrome" src="https://img.shields.io/badge/Chrome-115%2B-4285F4?style=flat-square">
</p>

<p align="center">
  <b>無需開啟 DevTools，自動擷取網頁中所有 <code>fetch</code> / <code>XHR</code> 的請求參數與後端回應</b><br>
  Brave / Chrome · Manifest V3 · 零依賴 Vanilla JS · 浮動面板 · 獨立分頁 · 原生側邊欄 · 頁內懸浮拖曳
</p>

> **核心說明**：**Apii** 是一款專為 Brave／Chrome 打造的零依賴 Manifest V3 瀏覽器擴充功能（純原生 JavaScript），讓開發者無需反覆開啟 DevTools Network 面板，即可即時自動擷取網頁中所有 `fetch` 與 `XHR` 請求參數、標頭及後端回應。核心亮點包含類 MetaMask 浮動面板、獨立雙欄分頁、原生側邊欄與頁內可拖曳縮放懸浮面板四種即時同步 RWD 視圖，並提供分頁隔離、SPA 導航自動清空、僅 API／同源篩選、一鍵複製 cURL、匯出 JSON 與全本地隱私儲存。

<p align="center">
  <a href="#-功能特色">功能</a> •
  <a href="#-安裝">安裝</a> •
  <a href="#-使用方式">使用</a> •
  <a href="docs/ARCHITECTURE.md">架構</a> •
  <a href="docs/DEVELOPMENT.md">開發</a> •
  <a href="#-english">English</a>
</p>

---

## ✨ 功能特色

| 分類 | 說明 |
|------|------|
| **自動攔截** | 注入 `MAIN world` 覆寫 `window.fetch` 與 `XMLHttpRequest`，完整取得 `method/url/queryParams/requestHeaders/requestBody/responseHeaders/responseBody/status/duration/type`，支援 `JSON/FormData/URLSearchParams/Blob/ArrayBuffer`，擷取 `>20KB`、寫入儲存 `>8KB` 自動截斷並短時間去重 |
| **四種呈現** | `popup` 400×600 浮動面板（類 MetaMask）· `fullpage` RWD 雙欄分頁 · `sidepanel` `chrome.sidePanel` 窄版 · `floating-panel` 頁面內懸浮（預設 400×680，支援鎖定／解鎖拖曳、右下/右/下縮放 `320–900 × 400–800`、📌 置頂、最小化） |
| **即時同步** | `background` Service Worker 寫入 `chrome.storage.local`（最多保留 300 筆、UI 單次渲染最新 150 筆）並 `broadcast`，按分頁隔離且於導航／SPA 換頁自動清空，所有視圖 `runtime.onMessage` + `storage.onChanged` 即時更新，分頁徽章顯示數量 |
| **篩選搜尋** | All / Fetch / XHR / Error / Success、僅 API / 僅同源過濾、網域與 Method 下拉，關鍵字涵蓋 `URL/Body/Headers` |
| **詳情** | Query Params / Request Headers / Request Body / Response Headers / Response Body（JSON 深色 `pre`、自動換行），一鍵複製、複製 cURL，單欄位 `>0.5vh` 預設收合，僅收內容不遮標題 |
| **RWD** | `>1024px: 420px+1fr` · `≤768px: 單欄+Drawer` · `≤420px/側欄: 320px 單欄`，`flex-shrink:0 + overflow-wrap:anywhere` 確保不壓縮不溢出 |
| **工具** | 匯出 JSON、清空、啟用開關、徽章 `999+` |

## 📸 截圖

> 建議存放於 `assets/screenshots/`，PR 時請附 GIF

| Popup 浮動面板 | Fullpage 雙欄 | 側邊欄 320px | 懸浮可拖曳 |
|---|---|---|---|
| ![popup](assets/screenshots/popup.png) | ![fullpage](assets/screenshots/fullpage.png) | ![sidepanel](assets/screenshots/sidepanel.png) | ![floating](assets/screenshots/floating.png) |

*若無圖，`test.html` 可快速產生大量日誌驗證。*

## 📦 安裝

### 方式一：開發者載入（推薦）

```bash
git clone https://github.com/gjellerup1857/Apii.git
cd Apii
```

1. 開啟 `brave://extensions`（或 `chrome://extensions`）→ 右上開啟「開發者模式」
2. 點「載入未封裝項目」→ 選擇 `Apii` 資料夾
3. 重新整理任意網頁 → 點工具列 **Apii** 圖示

### 方式二：Release Zip

1. 下載 GitHub Releases 的 `Apii-v*.zip`
2. 解壓後同上「載入未封裝項目」

## 🚀 使用方式

1. 確認面板上方「監控」開關為綠色（啟用）
2. 重新整理目標頁並操作（登入、搜尋、送單）觸發 API
3. 回到面板：列表即時出現卡片（Method 彩色、Domain、Status 膠囊、耗時 `ms`）
4. 點擊卡片：
   - 桌機：右側詳情雙欄
   - 手機/側欄/懸浮窄版：全螢幕 Drawer
5. 詳情可展開/收合、複製單段、複製 cURL
6. 工具列：
   - `📌` 轉懸浮（頁面內可拖曳縮放，`📌` 置頂）
   - `⇥` 側邊欄（`chrome.sidePanel.open`）
   - `↗` 展開為新分頁（`chrome.tabs.create(fullpage.html)`，可加入 Brave 側欄書籤）
   - 側欄內 `懸浮` / `✕ 關閉` 可回到懸浮

## 🧱 專案結構

```
Apii/
├─ manifest.json              # MV3, permissions: storage/tabs/sidePanel/activeTab/scripting/webNavigation
├─ background.js              # Service Worker：儲存、分頁隔離與導航清空、徽章、訊息路由
├─ content.js                 # ISOLATED：注入 injected.js，橋接 postMessage
├─ injected.js                # MAIN：patch fetch/XHR
├─ floating-panel.js/.css     # 懸浮 drag/resize/pin/minimize（content_scripts idle）
├─ popup.html/.css/.js        # 400×600 浮動面板
├─ fullpage.html/.css/.js     # 完整頁 RWD
├─ sidepanel.html             # 側邊欄（複用 fullpage）
├─ icons/                     # 16/48/128
├─ test.html                  # 測試頁（fetch/XHR/FormData/大量）
├─ docs/ARCHITECTURE.md       # 架構
├─ docs/DEVELOPMENT.md        # 開發
└─ .github/workflows/         # CI / Release
```

詳見 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)。

## 🛠️ 開發

```bash
python3 -m http.server 8000
# http://localhost:8000/test.html

node --check background.js && node --check content.js && node --check injected.js && node --check popup.js && node --check fullpage.js && node --check floating-panel.js
python3 -m json.tool manifest.json > /dev/null && echo "manifest ok"

# 打包
zip -r dist/Apii.zip . -x "*.git*" "*.DS_Store" "dist/*" "*.zip"
```

更多請見 [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) 與 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 🔒 隱私

- 僅寫 `chrome.storage.local`，不外傳
- 忽略 `chrome-extension://`、`data:` 等內部請求
- 可隨時清空或關閉監控

## 🗺️ Roadmap

- [ ] HAR / cURL 批次匯出
- [ ] 規則過濾（忽略靜態資源、按網域黑白名單）
- [ ] WebSocket 監控
- [ ] Chrome Web Store 上架

## 🤝 貢獻

歡迎 PR / Issue！請先閱讀 `CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`，並遵循 Conventional Commits。

## 📄 授權

[MIT](LICENSE) © 2026 API Inspector Contributors

---

## 🌐 English

**Apii** is a zero-dependency Manifest V3 browser extension for Brave and Chrome (built with Vanilla JavaScript) that automatically captures every `fetch` and `XHR` request's parameters, headers, and responses—without opening DevTools. It features four real-time synced RWD views (MetaMask-style popup, standalone dual-pane tab, native `sidePanel`, and draggable/resizable in-page floating overlay), per-tab isolation with SPA auto-clear, API/same-origin filtering, one-click Copy as cURL, JSON export, and strictly local privacy-first storage.

- **Intercept**: `MAIN world` monkey-patch, `clone().text()` + `JSON.parse`, 20KB capture / 8KB storage truncation, short-window dedup
- **Views**: popup 400×600 · fullpage grid · sidePanel · floating overlay (400×680 default, lock/unlock drag & resize, pin, minimize)
- **Sync**: `background` `chrome.storage.local` (up to 300 logs, renders latest 150) + broadcast, per-tab isolation & SPA auto-clear, badge `999+`
- **Install**: `brave://extensions` → Developer → Load unpacked
- **Stack**: Vanilla JS, Manifest V3, zero dependencies

See English docs in `docs/` and `README` above. PRs welcome!
---

## Support

如果 Apii 有幫你節省時間，歡迎請作者喝一杯咖啡支持持續維護與開源更新！  
If Apii saves you time, consider buying the author a coffee:

| Channel | Network / Type | Address / Account |
| --- | --- | --- |
| **PayPal** | Email | `rebeccajessica1989@gmail.com` |
| **USDT** | TRC20 | `TGmHUpqyizzhMwMpudJQct7hY89KA9uYqg` |
| **BNB** | BEP20 / BSC | `0x2e527bcd84549e3e1eecbfe612273f8fb1a2ef84` |
| **BTC** | Bitcoin | `1DXG7P7SEvHzK38Aa8E3mhjkkq7tDpPNyg` |
| **ETH** | ERC20 | `0x2e527bcd84549e3e1eecbfe612273f8fb1a2ef84` |

> 轉帳加密貨幣前請再次確認網路類型。Please double-check the transfer network before sending crypto.

---

## 作者與授權 Author & License

- **Author**: [gjellerup1857](https://github.com/gjellerup1857)
- **Email**: [gjellerup1857@gmail.com](mailto:gjellerup1857@gmail.com)
- **LinkedIn**: [linkedin.com/in/gjellerup1857](https://www.linkedin.com/in/gjellerup1857)
- **License**: Released under the [MIT License](./LICENSE).
