# 作物資材管理員

給農友使用的資材管理與施用紀錄工具。免註冊、免連線，是可安裝到手機主畫面的網頁 App（PWA）。

網址：https://w94tz7k5bd-jpg.github.io/strawberry-material-manager/

## 主要功能

- **資材庫**：資材名稱、分類、稀釋倍數、安全採收期（PHI）、價格與購買紀錄、標籤照片（最多 5 張）
- **施用紀錄**：一次選多項資材，依水量自動算用量，記錄水肥數值、照片與天氣
- **田間觀察**：記錄土壤 EC／pH／N／P／K 與植株長勢
- **月曆**：每天的施用與觀察數量，安全採收期內以紅色標示，可依田區篩選
- **報表與匯出**：區間統計、PDF、CSV（可選含照片）
- **設定**：單位、語言（繁體中文／简体中文／English）、備份與還原、雲端備份、清除舊資料
- **AI 標籤辨識**（選用）：使用自己的 API 金鑰，金鑰不會寫入備份

## 安裝到 iPhone

1. 用 Safari 開啟上方網址
2. 點分享鈕 →「加入主畫面」
3. 之後從主畫面圖示開啟

更新後請完整關閉主畫面 App 再重開，有時需要重開兩次。

## 資料與隱私

- 所有資料只存在你手機的瀏覽器（localStorage 與 IndexedDB），不會上傳到任何伺服器
- 清除 Safari 網站資料或更換手機前，請先到「設定」匯出備份
- 天氣功能會把座標送到 Open-Meteo 取得天氣；AI 辨識會把照片送到你自己選的服務

## 資料來源與致謝

- 天氣資料：[Open-Meteo.com](https://open-meteo.com/)，依 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。Open-Meteo 免費服務僅限非商業使用，若用於商業販售請改用其付費方案
- AI 標籤辨識（選用）：由使用者自行提供金鑰，串接 Google Gemini、OpenAI 或 Anthropic 的服務，費用與條款依各服務規定
- Safari、iPhone、iCloud、Google Drive、Dropbox 等名稱為各自所有人的商標，本專案僅用於說明操作，與其無隸屬或背書關係

## 技術說明

單一檔案的純 HTML／CSS／JavaScript，無外部相依套件。`sw.js` 提供離線快取，`manifest.json` 與 `icons/` 提供安裝所需資訊。部署在 GitHub Pages。
