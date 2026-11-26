# 桃園市立楊梅高中 3D 虛擬校園電話分機導覽

以 **Three.js** 打造的 **3D 互動微縮校園（Virtual Campus Diorama）** 網頁應用程式，將「桃園市立楊梅高級中學語音電話分機一覽表（115/09/07 版）」轉化為可旋轉、縮放、點選與即時搜尋的立體校園導覽系統，並完整支援 **RWD 響應式設計** 與 **PWA（漸進式網頁應用程式）離線安裝**。

---

## 核心特色

- **3D 虛擬微縮校園模型**：建置 11 座各具建築特色的校園地標（總機通訊中樞與警衛室、紅磚鐘樓行政大樓、教務處與啟明／蘊慧樓、學務處與泳池運動館、天文圓頂悅知樓、L 型日新樓、輔導室、書頁造型圖書館、鋸齒屋頂實習處、風帆造型御風樓、溫室天窗生科大樓），搭配操場跑道與紅果楊梅樹林。
- **語音總機訊號路由 3D 動畫**：中央總機通訊塔雷達環持續旋轉，發光語音訊號封包沿著立體弧形光纖飛向全校各棟建築並激起抵達波紋，直觀詮釋總機（`03-4789618`）分派分機的運作流程；支援一鍵暫停／播放。
- **點選高亮、平順拉近與撥號模擬**：點選或輕觸建築及懸浮地標牌，建築發出呼吸高亮與地面光環、鏡頭平順拉近，並於側邊／底部抽屜顯示完整分機資訊；點擊分機旁的 📞 圖示即可從總機發射專屬金色訊號光束。
- **即時分機搜尋**：支援以處室名稱、分機號碼、承辦人姓名或教室名稱（如 `1201`、`游泳池`、`鍾校長`）快速定位。
- **跨裝置 RWD 響應式體驗**：
  - 電腦：左鍵拖曳旋轉、滾輪縮放、右鍵平移。
  - 手機／平板：單指拖曳旋轉、雙指捏合縮放、安全區域（Safe Area）適配、手機版可收合總機資訊卡與底部滑出分機抽屜，並依螢幕比例自動調整 3D 全景視距。
- **PWA 漸進式網頁應用**：內建 `manifest.json` 與 `sw.js`（Service Worker），支援一鍵安裝至手機桌面或電腦應用程式視窗，並快取核心資源與外部模組以支援離線查詢。

---

## 專案目錄架構（GitHub 上傳架構）

```text
.
├── index.html                  # 主程式首頁（3D 校園場景、分機資料庫、RWD 與 PWA 整合）
├── manifest.json               # PWA Web App Manifest 設定檔
├── sw.js                       # Service Worker 離線快取與更新策略
├── icons/
│   ├── icon.svg                # 向量應用程式圖示
│   ├── icon-192.png            # 192×192 PWA 標準／遮罩圖示
│   └── icon-512.png            # 512×512 PWA 高解析圖示
├── .gitignore                  # Git 忽略規則
├── README.md                   # 專案說明文件
└── 楊梅高中電話分機一覽表.pdf     # 原始參考資料（115/09/07 總務處編製，可選擇性一併保留）
```

---

## 本地預覽與測試

因 PWA 的 Service Worker 需要透過 `http://localhost` 或 `https://` 運作，建議在專案目錄啟動本地靜態伺服器進行預覽：

```bash
# 使用 Python 內建伺服器
python -m http.server 8765
```

接著在瀏覽器開啟 `http://localhost:8765/index.html` 即可體驗完整 3D 互動與 PWA 功能。

---

## 部署至 GitHub Pages

1. 在 GitHub 建立一個新的公開儲存庫（例如 `ymsh-3d-phone-directory`）。
2. 在本機專案資料夾執行以下指令推送檔案：

   ```bash
   git init
   git add .
   git commit -m "建立楊梅高中 3D 虛擬校園電話分機導覽（含 RWD 與 PWA）"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<儲存庫名稱>.git
   git push -u origin main
   ```

3. 前往 GitHub 儲存庫的 **Settings → Pages**。
4. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**，分支選擇 `main`、資料夾選擇 `/ (root)`，點擊 **Save**。
5. 等待約 1～2 分鐘後，即可透過 `https://<你的帳號>.github.io/<儲存庫名稱>/` 正式存取，並於手機或電腦瀏覽器安裝為 PWA 應用程式。

> **提示**：本專案的 `manifest.json` 與 `sw.js` 皆已採用相對路徑（`./`），無須修改任何路徑即可直接於 GitHub Pages 子路徑正常運行。

---

## 資料來源與技術棧

- **資料來源**：桃園市立楊梅高級中學語音電話分機一覽表（總務處編製，版本：115/09/07）
- **核心技術**：HTML5、CSS3（RWD / Safe Area / Glassmorphism）、JavaScript（ES Modules）、[Three.js r168](https://threejs.org/)、Web App Manifest、Service Worker
