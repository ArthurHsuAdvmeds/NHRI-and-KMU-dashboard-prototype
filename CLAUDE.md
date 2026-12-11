# NHRI-and-KMU-dashboard-prototype

國衛院－高醫高齡健康計畫（NKAG，mPHR orgId 1283）的**社區高齡健康評估與轉介數據儀表板**原型（ICOPE 六大功能異常＋前後測、轉介、肌少症、CFS、慢性病），版面照客戶提供的樣板（2026-12-11 改版）。
靜態網頁分版本放：最新版 [V2/index.html](V2/index.html)（照客戶樣板），原版 [V1/index.html](V1/index.html)（改版前），根目錄 [index.html](index.html) 只負責自動導向最新版。
push 到 `main` 後由 GitHub Actions 原樣部署到 GitHub Pages，**沒有 build、套件管理或測試流程**。

- 線上網址：https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/
- 部署方式照 `advmeds-prototype`（workflow 檔相同）；部署與 GitHub 設定步驟、畫面功能見 [README.md](README.md)。

本文件只放**每次都要遵守的規則**。設計細節（客戶樣板、收案範圍、六大標籤、計算規則、個案明細、頁籤與一頁一畫面、樣式與圖表色、虛構資料、驗證步驟、待確認事項）放在 Claude 的專案記憶，需要時再讀；設計改了就更新記憶，不寫回這裡。
記憶不在 repo 裡：在沒有記憶的電腦上，完整的舊版說明用 `git show 7582f64:CLAUDE.md` 找回。

> **這個 repo 是公開的，整個根目錄都會部署，`data/data.json` 也會公開。** API Key、Token、帳密、內部網址一律不可進 repo；
> 資料檔目前是虛構資料。真實個案資料**去識別化後就可以公開**（使用者 2026-12-11 確認）；沒去識別化的一律不可進 repo。
> 資料檔每位成員只放 `gender`、`age`、`labels`（六大標籤的 `name`）、`patientGroupList` 四欄（格式見 README「資料」）；姓名、`caseGid`（只留一段也不行）、生日、其他原始欄位一律不放（使用者要求盡量少透露）。
> 前後測、轉介、肌少症、CFS、慢性病只放 `assessment` 的各範圍**彙總人數**，不放到個人身上；`siteRegions` 是據點→區域的群組層級對應。兩塊目前是示意資料，換真實值前先確認（待確認事項在 `issue.md`）。
> `issue.md` 也會公開：不寫真實人數、個案資料，也不寫收案群組 155475 以外的群組或機構 id 與名稱（要給客戶的清單在對話裡另外提供）。
> 文件裡提到其他專案時用相對路徑（`../mPHR_script/…`），不寫本機的絕對路徑。

## 檔案

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 導向頁：開到最新版（`LATEST`），網址的 `?…`、`#頁籤` 一起帶過去，JS 關掉時用 meta refresh。出新版時改檔案開頭註解寫的三處 |
| `V1/index.html` | 原版（commit 260d50a，2026-12-11 改版前：黑色頁籤、篩選列、圖表／表格切換）。保留不動，使用者要求才改 |
| `V2/index.html` | 最新版（客戶樣板版），整個儀表板，CSS、HTML、JS 都在這一份（約 2,600 行）。頁首右邊是篩選範圍的按鈕（全選、三個區域、未加入其他群組、兩家醫院的轉介）；四個頁籤（總覽、照護據點分析、年齡與性別分布、資料說明）；個案從圖表點進「個案明細」對話框。JS 分 8 節：1 設定、2 資料檔格式、3 資料整理、4 狀態與篩選、5 小工具（建元素、提示框）、6 圖表元件、7 畫面（含頁籤切換 `showTab()`、個案明細 `openDrill()`）、8 資料載入與事件；Grep `* 1.`～`* 8.` 找節標題 |
| `data/data.json` | 儀表板唯一的資料來源，各版本共用（頁面裡寫 `../data/data.json`；格式見 V2/index.html 第 2 節與 README）。V1 只讀 `asOf`、`fictional`、`dataList`，改格式時兩版都要測。去識別化，每人只有四欄（不含姓名、caseGid、生日）；另有 `siteRegions`、`assessment` 兩塊示意的群組對應與彙總人數。目前全是虛構資料 |
| `issue.md` | 資料面待確認事項：示意區塊的預計來源（享健康平台）、疑慮、要請客戶確認的問題。公開文件 |
| `logo.png` | 頁首院徽（高雄醫學大學附設中和紀念醫院，使用者提供），也當 favicon；各版本用 `../logo.png` |
| `.github/workflows/pages.yml` | 部署設定，與 advmeds-prototype 相同。**不要改**，除非使用者明確要求 |
| `.gitignore` | 只留本機的東西：`local-data/`、`*.local.json`（真實資料 JSON）、`ref/`（正式系統截圖，可能有個資）、`.tool/` |

## 開發規則

- 不能用需要編譯的寫法（JSX、TypeScript、SCSS、npm 套件）；不載入任何外部資源（含網路字型），離線也能開。
- 一律用相對路徑。資料用 `fetch` 讀根目錄的 `data/data.json`（版本資料夾裡寫 `../data/data.json`），所以要用網頁伺服器在 repo 根目錄開（`python -m http.server`）；直接開 `file://` 只會顯示說明。自己用 Playwright 測也要開本機伺服器。
- 改功能就改最新版 `V2/`；`V1/` 是保留的原版，平常不改。出新版時放新資料夾（`V3/`），根目錄 `index.html` 改成導向它（使用者 2026-12-11 指定這個分版方式）。
- DOM 一律用 `el()` 建（`textContent`，不用 `innerHTML`）：群組名稱等資料是外部輸入。
- 不顯示姓名，也不做遮罩：資料是去識別化的，程式不讀 `name`（使用者指定）。
- 還沒去識別化的真實資料只能放 `local-data/` 或取名 `*.local.json`（已列入 `.gitignore`），不要 `git add -f`。
- 狀態改變就整頁 `render()`；重畫後要保留鍵盤焦點的按鈕加 `data-fk`（下探按鈕一定要有，關掉個案明細後焦點靠它回來）。
- 每張圖都要有滑鼠移入與鍵盤焦點都會出現的提示框（`bindTip`），以及表格檢視或完整的 `aria-label`。
- 手機、平板（直放、橫放、觸控）也要好用，不能只顧 1920×1080（使用者要求）：不能左右捲、表格太寬就改卡片、觸控按鈕要夠大。改版面後照記憶的 RWD 檢查跑過各尺寸。
- 改完一定要驗證（cwd 在這個 repo）：

  ```
  ../advmeds-prototype/.tool/.venv/Scripts/python.exe -I ../advmeds-prototype/.claude/skills/verify-page/scripts/check_page.py ./V2/ --widths 1440,1024,390,320 --clip --full --out <暫存資料夾>
  ```

  要 console 0 錯誤、四種寬度都沒有左右捲（「被切掉的文字」只有 `.sr-only`（表格 caption、據點表的區域名稱）是正常的），截圖要實際打開看。
  這個指令只截最新版的總覽；其他頁籤（`./V2/#sites`、`./V2/#notes`）、動到原版時的 `./V1/`、根目錄導向、一頁一畫面（1920×1080 不用捲）、個案明細對話框的檢查方式在記憶的驗證流程。

## Git 與部署

- 直接在 `main` 上工作，push 即部署（約 1 分鐘）；Actions → `Deploy GitHub Pages` 綠燈才算上線。
- **使用者明確說要推，才 commit／push。**
- Commit message 用繁體中文，描述改了什麼。
- 只 `git add` 這次改的路徑，不要 `git add -A`。
- 環境是 Windows；Python 用 advmeds-prototype 的 `.tool/` uv 環境（`-I` 執行）。
- 參考資料在 `../mPHR_script/`（唯讀），照它自己的 CLAUDE.md（例如不印 `.env`、不做破壞性 API 呼叫）。
