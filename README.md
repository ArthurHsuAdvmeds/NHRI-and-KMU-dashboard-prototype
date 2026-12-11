# NHRI-and-KMU-dashboard-prototype

國衛院－高醫高齡健康計畫（NKAG）的**社區高齡健康評估與轉介數據儀表板**原型（ICOPE 六大功能異常＋前後測、轉介、肌少症、慢性病），版面照客戶提供的樣板。
儀表板是靜態 HTML，不經任何編譯或打包；push 到 `main` 後由 GitHub Actions 自動部署到 GitHub Pages。
目前有兩版：`V2/` 是最新版（照客戶樣板），`V1/` 是 2026-12-11 改版前的原版；網址根目錄會自動開到最新版。

> ⚠️ 這個 repo 是公開的，整個根目錄都會部署成網頁，資料檔 `data/data.json` 也會跟著公開。
> 目前的資料是虛構的；API Key、帳號密碼、內部網址都不可以放進 repo，真實個案資料要先去識別化才能放進來（去識別化後可以公開，2026-12-11 確認），格式照下面的「資料」一節（不放姓名、caseGid、生日）。
> [`issue.md`](issue.md)（資料面待確認事項）也會公開，裡面不寫真實人數與群組 id。

## 網址

- 最新版：https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/ （自動開到 `V2/`）
- V2（客戶樣板版）：https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/V2/
- V1（原版）：https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/V1/

## 儀表板內容

範圍是共照群組「2026收案群」（**#155475**，ICOPE 收案群組）的成員：看他們身上的六個 2026 ICOPE 異常標籤，
並把成員所屬的**其他共照群組**當作照護據點來比較。

下面寫的是最新版（V2）。原版（V1）讀同一份資料，同樣是四個頁籤，差別是沒有前後測、轉介、肌少症、CFS、慢性病這些區塊，
上方是照護據點／性別／年齡層的篩選列，總覽的兩張圖可以切換成表格。

內容分成四個頁籤，每一頁在 1920×1080 的螢幕上不用捲動就看得完。手機、平板上，頁籤換成上方的「頁面」下拉選單。

頁首右邊是篩選範圍的按鈕（樣板的七顆，一次選一個，括號是人數）：

- 全選、三個區域（地域偏鄉：大武鄉+其他、城市偏鄉：旗津區、城市據點：三民區）、未加入其他群組：篩選所有頁籤的個案。個案依所屬照護據點歸區（據點屬於哪一區見 `siteRegions`）。
- 旗津醫院轉介、高醫附設醫院轉介：只篩總覽的兩張轉介圖（括號是人次），其他圖表照全體收案。

| 頁籤 | 內容 |
| --- | --- |
| 總覽 | 照樣板排成三排：<br>① 重點數字（收案總數、有異常標籤、多重異常、前後測完整評估、照護據點數）、前後測完成情況、轉介機構分布<br>② 各區域照護據點收案分布（每個據點一塊，大小＝人數、顏色＝區域）、轉介內容分布、異常標籤分布（異常項數占比＋六大標籤／多重組合）、肌少症三項評估／CFS 臨床衰弱分級<br>③ 十種慢性病在三個區域的盛行率 |
| 照護據點分析 | 照護據點 × 六大異常，一個據點一列：收案人數、任一異常比例、異常項數分布、六個標籤的比例（顏色越深比例越高）；左邊的色條是據點的區域 |
| 年齡與性別分布 | 第一格（全體收案或選的區域，當對照）、有異常標籤、六個標籤各一格，每格兩個圓餅圖：年齡層（未滿 65／65–74／75–84／85 歲以上）與性別，旁邊列出人數與比例（分母是該格人數） |
| 資料說明 | 標籤的判定條件與計算方式，以及示意資料的預計來源與待確認事項 |

總覽上標「示意資料」的區塊（前後測、轉介、肌少症、CFS、慢性病，以及據點的區域對應）資料還沒接上，畫面上是虛構的彙總數字；
資料來源與定義的疑問整理在 [`issue.md`](issue.md)。

**個案明細**：個案不另開一頁，從圖表往下看。點總覽區塊圖的據點、異常項數色塊（或它的圖例）、標籤或組合的長條、據點表的比例格，或年齡與性別分布的圓餅圖區塊（或旁邊的數字），
會跳出「個案明細」視窗，列出那些個案（資料已去識別化，不含姓名；可依性別、年齡、據點、異常項數排序）。條件跟點的那一格相同，不會改動頁面上的篩選；
按 ×、`Esc` 或點視窗外面就關掉。手機上（含橫放）這個視窗會佔滿整個畫面。示意資料的區塊只有彙總數字，不能點進去看個案。

每張圖都有滑鼠移入（或鍵盤移到上面）會出現的提示框，寫人數與比例。網址加 `#sites`、`#age-gender`、`#notes` 會直接開到那一頁，例如 `…/NHRI-and-KMU-dashboard-prototype/V2/#sites`；根目錄的 `…/#sites` 也會開到最新版的同一頁。

瀏覽器視窗寬 1200、高 860 以上時，整個儀表板固定在一個畫面裡。1920×1080 螢幕把瀏覽器開到最大就符合這個條件。表格太長時在卡片裡捲動，表頭固定。
視窗不到 1000px 高時（一般開著瀏覽器的 1920×1080 螢幕），總覽的區塊圖和轉介內容左右並排，區塊圖才夠高；全螢幕時照樣板上下排。
視窗比 1200×860 小時（例如筆電），照一般網頁往下捲。

手機、平板（直放、橫放）也能用，不必左右捲：

- 照護據點表比 1000px 窄時改成一個據點一張卡片：據點名稱與收案人數、任一異常、異常項數分布，以及六個標籤的比例色塊。色塊一樣可以點，排序按鈕排成一列放在最上面。
- 個案明細在手機上一位個案一張卡片，排序按鈕在上面。
- 年齡與性別分布的格子夠寬時，年齡、性別兩個圓餅圖並排。
- 總覽的卡片依寬度改成兩欄或一欄；重點數字在手機上兩個一排。
- 觸控螢幕上按鈕和選單會加高，方便手指點；異常項數最小的一段太窄時，點下面的圖例也能下探。

## 專案結構

```
NHRI-and-KMU-dashboard-prototype/
├─ .github/workflows/pages.yml   # 自動部署設定（與 advmeds-prototype 相同）
├─ .gitignore                    # 真實資料、參考截圖只留本機
├─ CLAUDE.md                     # 給 Claude Code 的開發規則
├─ README.md
├─ data/data.json                # 儀表板的資料（去識別化，每人只有性別、年齡、標籤、群組＋示意的彙總數字；目前是虛構資料）
├─ index.html                    # 導向頁：自動開到最新版（目前是 V2）
├─ V1/index.html                 # 原版（2026-12-11 改版前）
├─ V2/index.html                 # 最新版，照客戶樣板（HTML、CSS、JS 都在這一份）
├─ issue.md                      # 資料面待確認事項（示意資料的來源與定義）
└─ logo.png                      # 頁首院徽（也當分頁圖示）
```

版面照客戶提供的樣板：淺灰底、白色圓角卡片、圓形院徽＋標題的頁首、右上的篩選按鈕、深藍的切換按鈕、彩色大數字。
樣板用的 Tailwind、Google 字型、Lucide 圖示都是外部資源，這裡改成直接寫在頁面裡（圖示取自 Lucide，ISC 授權）。
樣板的紅綠配色（兩家醫院、CFS）色盲不易分辨，換成驗證過的顏色；小字的顏色加深到對比 4.5:1。

## 本機預覽

資料放在 `data/data.json`，瀏覽器不讓直接開的檔案（`file://`）讀別的檔，所以要用網頁伺服器開：在這個資料夾執行

```
python -m http.server
```

再開 http://localhost:8000/ （會自動開到最新版；原版在 http://localhost:8000/V1/ ）。直接開 `V2/index.html` 只會看到這段說明。不載入任何網路資源，離線也能看（字型用電腦內建的字型，Windows 是微軟正黑體）。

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

## 資料（`data/data.json`）

儀表板只讀這個檔。**repo 是公開的，這個檔會跟著網站公開**，所以每位成員只放儀表板用得到的四個欄位，其他一律不放：

```json
{
  "asOf": "2026-12-08",
  "siteRegions": {"900101":"city_rural"},
  "assessment": {"scopes": {"all": {"pre":188,"post":164,"referrals":{"cijin":{"vision":40},"kmuh":{"vision":10}},"sarcopenia":{"n":173,"lowStrength":52,"lowMass":65,"sarcopenia":29},"cfs":[12,65,62,28,15,5,1,0,0],"chronic":{"n":183,"hypertension":101}}}},
  "dataList": [
    {"gender":20,"age":85,"labels":[{"name":"2026聽力障礙"}],"patientGroupList":[{"patientGroupId":155475,"patientGroupName":"2026收案群"},{"patientGroupId":900103,"patientGroupName":"福安里關懷據點"}]}
  ]
}
```

| 欄位 | 內容 |
| --- | --- |
| `asOf` | 資料時間（YYYY-MM-DD）；沒寫就以今天計算，狀態列寫「未註明」 |
| `gender` | 10 男、20 女 |
| `age` | `asOf` 當天的足歲 |
| `labels` | 只留六大異常標籤，每個只要 `name`（儀表板用名稱比對） |
| `patientGroupList` | `patientGroupId`、`patientGroupName`（收案群組與照護據點） |
| `fictional` | `true` 代表虛構資料，狀態列寫「原型・虛構資料」；真實資料不寫，狀態列寫「去識別化資料」 |
| `siteRegions` | 照護據點 id → 區域：`geo_rural` 地域偏鄉、`city_rural` 城市偏鄉、`city_hub` 城市據點。群組層級的對應，不是個人資料；沒寫就不分區 |
| `assessment.scopes` | 總覽示意區塊用的**彙總人數**，每個範圍一組：`all` 全體、三個區域、`unassigned` 未加入其他群組。<br>`pre`、`post`：前測人數、後測完成人數<br>`referrals`：`cijin`（旗津醫院）、`kmuh`（高醫附設醫院）× 七個面向（`vision`、`hearing`、`cognition`、`mobility`、`nutrition`、`depression`、`social`）的人次<br>`sarcopenia`：`n`（有做評估的人）、`lowStrength`、`lowMass`、`sarcopenia`<br>`cfs`：1–9 分各幾人<br>`chronic`：`n`（有填答的人）與十種慢性病（`hypertension`、`diabetes`、`hyperlipidemia`、`heart`、`stroke`、`kidney`、`mental`、`copd`、`cancer`、`other`）的人數<br>沒有這一塊時，那幾張卡片顯示「尚無資料」 |

`assessment` 只放人數，不放到個人身上（前後測、轉介、肌少症、CFS、慢性病都是個人健康資訊）；人數很少的範圍要注意會不會認出是誰。資料來源與定義還在確認，見 [`issue.md`](issue.md)。

從 `patientgroup/usersvitalsign`（分頁抓完）匯出真實資料時：

1. 先用 `caseGid` 去掉重複的成員，用 `birthday` 算好 `asOf` 當天的 `age`。
2. 每位成員只留上面四個欄位，`labels` 只留六大異常。原始回應裡的姓名、`caseGid`、生日、身分證、電話、地址、生命徵象等全部不放。
3. 打亂成員順序（API 的順序也可能對得回是誰）。

`caseGid` 只留一段也不行：每人還是一個獨一無二的編號，拿得到完整 `caseGid` 的人一比對就知道是誰。git 會保留每一版，真實資料一旦推上去，之後刪掉也還留在歷史紀錄裡，所以第一次放真實資料就要照這個格式。

儀表板讀檔時仍收原始回應的形狀（方便本機檢查），但檔案裡有多的欄位或其他標籤時，瀏覽器 console 會警告。

目前放的是虛構資料：

- 206 位個案、12 個照護據點，用固定的亂數種子產生。
- 年齡、性別、標籤、據點名稱都是虛構的；據點 id 用 900101–900112，不會跟真實群組混淆。
- 標籤名稱與正式平台一致（例如 `2026認知功能異常`），因為儀表板是用標籤名稱比對。
- 各項比例與據點之間的差異是為了示意刻意設計的，**不代表真實的盛行率**。
- `siteRegions` 與 `assessment` 也是虛構的：據點的區域是隨意指定的，彙總數字是用虛構個案模擬後加總（固定亂數種子），沒有用到樣板上的數字。
