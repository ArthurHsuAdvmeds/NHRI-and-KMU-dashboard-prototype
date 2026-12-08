# NHRI-and-KMU-dashboard-prototype

國衛院－高醫高齡健康計畫（NKAG）的 **ICOPE 六大功能異常儀表板**原型。
整個儀表板是一份靜態 HTML，不經任何編譯或打包；push 到 `main` 後由 GitHub Actions 自動部署到 GitHub Pages。

> ⚠️ 這個 repo 是公開的，整個根目錄都會部署成網頁。
> 畫面上的個案、姓名、照護據點與數字一律虛構；真實個案資料、API Key、帳號密碼、內部網址都不可以放進 repo。

## 網址

https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/

## 儀表板內容

範圍是共照群組 **#155475**（ICOPE 收案群組）的成員：看他們身上的六個 2026 ICOPE 異常標籤，
並把成員所屬的**其他共照群組**當作照護據點來比較。

內容分成四個頁籤，每一頁在 1920×1080 的螢幕上不用捲動就看得完。手機、平板上，頁籤換成上方的「頁面」下拉選單。
上方的篩選（照護據點、性別、年齡層）套用到前三頁。

| 頁籤 | 內容 |
| --- | --- |
| 六大異常總覽 | 重點數字：收案人數、有異常標籤、多重異常（2 項以上）、照護據點數<br>六大異常標籤：各標籤的人數與占收案比例，點長條可篩選個案清單<br>異常項數與常見組合：每位個案有幾項異常、最常一起出現的組合 |
| 照護據點分析 | 照護據點 × 六大異常，一個據點一列：收案人數、任一異常比例、異常項數分布、六個標籤的比例（顏色越深比例越高）<br>點比例格會切到「個案清單」，列出那些個案 |
| 個案清單 | 姓名遮蔽後的個案、所屬據點與異常標籤，可依標籤篩選、搜尋、排序、分頁 |
| 資料說明 | 標籤的判定條件與計算方式、以本機 JSON 檔預覽 |

每張圖都可以切換成表格。網址加 `#sites`、`#cases`、`#notes` 會直接開到那一頁，例如 `…/NHRI-and-KMU-dashboard-prototype/#sites`。

瀏覽器視窗寬 1200、高 860 以上時，整個儀表板固定在一個畫面裡。1920×1080 螢幕把瀏覽器開到最大就符合這個條件。表格太長時在卡片裡捲動，表頭固定。
視窗比這小時（例如筆電），照一般網頁往下捲。

## 專案結構

```
NHRI-and-KMU-dashboard-prototype/
├─ .github/workflows/pages.yml   # 自動部署設定（與 advmeds-prototype 相同）
├─ .gitignore                    # 真實資料、參考截圖只留本機
├─ CLAUDE.md                     # 開發規則、判定邏輯、待確認事項
├─ README.md
├─ index.html                    # 儀表板本體（HTML、CSS、JS 都在這一份）
└─ logo.png                      # 頁首院徽（也當分頁圖示）
```

版面樣式參考 [rapid-response-platform-dashboard](https://arthurhsuadvmeds.github.io/rapid-response-platform-dashboard/prod/)：白底、置中的院徽頁首、黑底選取的頁籤、細框卡片、彩色大數字。

## 本機預覽

用瀏覽器直接開 `index.html` 就可以，不用安裝任何東西，離線也能看（不載入任何網路資源，字型用電腦內建的字型，Windows 是微軟正黑體）。

### 用真實資料預覽（只在自己的電腦）

「資料說明」頁籤的「以本機 JSON 檔預覽」可以選一個 `patientgroup/usersvitalsign`（patientGroupId 155475）回應存成的 JSON 檔，
各頁籤就改用那份資料計算。檔案只在瀏覽器裡讀取，不會上傳；重新整理就回到虛構資料。

- 可以是整份回應、多頁回應組成的陣列，或成員（`dataList`）陣列。
- 只讀 `caseGid`、`name`、`gender`、`birthday`、`labels`、`patientGroupList`。
- **含個資的檔案不要 commit。** 一定要放在這個資料夾裡的話，放進 `local-data/` 或把檔名取成 `*.local.json`，這兩種已列入 `.gitignore`。

## 部署

push 到 `main` 後，[`.github/workflows/pages.yml`](.github/workflows/pages.yml) 會把整個根目錄原樣上傳到 GitHub Pages（約 1 分鐘，不做 build）。
進度看 repo → **Actions** → `Deploy GitHub Pages`，綠燈才代表已上線。要手動重新部署：同一頁右側 **Run workflow** → 選 `main`。

### 第一次設定 GitHub（只要做一次）

1. **Pages 的來源改成 GitHub Actions**：repo → **Settings** → **Pages** → Build and deployment → **Source** 選 **GitHub Actions**（不是 Deploy from a branch），選完會自動儲存。
2. **確認 Actions 可以執行**：Settings → **Actions** → **General** → Actions permissions 選 **Allow all actions and reusable workflows**（或至少允許 GitHub 官方的 `actions/*`）。Workflow permissions 維持預設即可，需要的權限已寫在 workflow 檔裡。
3. push 到 `main`（已經推過的話，到 Actions → `Deploy GitHub Pages` → **Run workflow**）。
4. 綠燈後開上面的網址。第一次部署有時要多等幾分鐘，看到 404 先等一下再重新整理。

### 常見錯誤

| 症狀 | 處理 |
| --- | --- |
| `Setup Pages` 失敗，訊息含 `Get Pages site failed` 或 `Not Found` | Pages 的來源還不是 GitHub Actions → 做步驟 1 |
| `Deploy to GitHub Pages` 失敗，訊息含 `is not allowed to deploy to github-pages` | Settings → **Environments** → `github-pages` → Deployment branches and tags，加入 `main` |
| Actions 頁面沒有任何執行紀錄 | Actions 被停用（步驟 2），或推的分支不是 `main` |
| 綠燈但畫面是舊的 | 瀏覽器快取 → `Ctrl` + `F5` 強制重新整理 |

## 虛構資料

- 206 位個案、12 個照護據點，用固定的亂數種子產生，每次開啟都一樣。
- 姓名、個案 id、據點名稱都是虛構的；據點 id 用 900101–900112，不會跟真實群組混淆。
- 標籤名稱與正式平台一致（例如 `2026認知功能異常`），因為儀表板是用標籤名稱比對。
- 各項比例與據點之間的差異是為了示意刻意設計的，**不代表真實的盛行率**。
