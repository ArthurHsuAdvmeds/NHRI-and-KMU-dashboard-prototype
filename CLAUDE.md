# NHRI-and-KMU-dashboard-prototype

國衛院－高醫高齡健康計畫（NKAG，mPHR orgId 1283）的 **ICOPE 六大功能異常儀表板**原型。
只有一份靜態 [index.html](index.html)，push 到 `main` 後由 GitHub Actions 原樣部署到 GitHub Pages，**沒有 build、套件管理或測試流程**。

- 線上網址：https://arthurhsuadvmeds.github.io/NHRI-and-KMU-dashboard-prototype/
- 部署方式照 `advmeds-prototype`（workflow 檔相同）；部署與 GitHub 設定步驟見 [README.md](README.md)。本文件記開發規則、判定邏輯與待確認事項。

> **這個 repo 是公開的，整個根目錄都會部署。** 真實個案資料（姓名、生日、caseGid…）、API Key、Token、帳密、內部網址一律不可進 repo；
> 畫面資料一律虛構。文件裡提到其他專案時用相對路徑（`../mPHR_script/…`），不寫本機的絕對路徑。

---

## 1. 檔案

| 檔案 | 內容 |
| --- | --- |
| `index.html` | 整個儀表板，CSS、HTML、JS 都在這一份（約 1,650 行）。四個頁籤，見 §3「頁籤與一頁一畫面」。JS 分 8 節：1 設定、2 虛構資料、3 資料整理、4 狀態與篩選、5 小工具（建元素、提示框）、6 圖表元件、7 畫面（含頁籤切換 `showTab()`）、8 資料來源切換與事件；Grep `* 1.`～`* 8.` 找節標題 |
| `logo.png` | 頁首院徽（高雄醫學大學附設中和紀念醫院，使用者提供），也當 favicon。用相對路徑引用 |
| `.github/workflows/pages.yml` | 部署設定，與 advmeds-prototype 相同。**不要改**，除非使用者明確要求 |
| `.gitignore` | 只留本機的東西：`local-data/`、`*.local.json`（真實資料 JSON）、`ref/`（正式系統截圖，可能有個資）、`.tool/` |

## 2. 儀表板範圍

- **收案個案**：共照群組 `patientGroupId = 155475`（`CASE_GROUP_ID`，NKAG 的 ICOPE 收案群組）的成員。
- **六大異常**：六個 2026 ICOPE 異常標籤（type 0 通用標籤），見下表。
- **照護據點**：個案 `patientGroupList` 裡 155475 以外的其他共照群組，扣掉 `EXCLUDED_GROUP_IDS`（目前是空的）。沒有其他群組的個案歸「未加入其他群組」。

### 六大異常標籤

比對個案身上的 `labels` **一律用 name**：type 0 標籤不論查哪個群組都會回傳，id 只當參考（正式機 NKAG 的值）。
標籤規則改了要改 `TAGS`（頁面「資料定義與計算方式」的表格由它產生），並同步下表。

| key | 平台標籤名稱 | 正式機 id | 上標籤的條件（2026 ICOPE 標籤補登規格） |
| --- | --- | --- | --- |
| cognition | 2026認知功能異常 | 1880 | 初評認知功能異常（定向力或記憶任一題答錯），且複評 AD8 有 2 題以上答「是」或 BHT 總分 ≤ 9 |
| mobility | 2026行動功能異常 | 1879 | 初評行動功能異常（起站測試超過 12 秒），且複評 SPPB 總分 ≤ 9 |
| nutrition | 2026營養不良 | 1878 | 初評營養異常（體重減輕或食慾不振），且複評 MNA-SF 總分 ≤ 11 |
| vision | 2026視力障礙 | 1877 | 初評視力異常（沒有專項複評，依初評判定） |
| hearing | 2026聽力障礙 | 1876 | 初評聽力異常（沒有專項複評，依初評判定） |
| depression | 2026憂鬱 | 1875 | 初評憂鬱異常（情緒低落或失去興趣），且複評 GDS-15 總分 ≥ 8 |

- **不算**六大異常：`2026多重用藥`（1874）、`2026社會支持問題`（1873）。虛構資料刻意放了這兩個，用來確認名稱比對不會誤算。
- 標籤是**複評確認後**的最終判定：初評異常但還沒複評的個案沒有標籤，所以「沒有標籤」不等於功能正常。頁面說明有寫這一點，改文案時不要拿掉。

## 3. 計算規則

- 比例的分母是該範圍（全體、單一據點或篩選後）的收案人數。
- **有異常標籤**＝六大標籤任一項；**多重異常**＝2 項以上；異常項數分布分 0／1／2／3 項以上。
- 一位個案可能有多項標籤，各標籤人數加總會大於「有異常標籤」人數；六大異常標籤卡片下方有一行說明（加總用「人次」）。
- 同時屬於多個據點的個案，在每個據點都計入，所以據點人數加總會大於收案人數；「全體收案（不重複）」那一列才是不重複人數。
- 收案未滿 `SMALL_N`（10）人的據點，人數旁加 †，表格下方註明比例僅供參考。
- 年齡：以資料時間計算的足歲（虛構資料用 `MOCK_AS_OF`，本機 JSON 用當天）。年齡層 `AGE_BANDS`：未滿 65／65–74／75–84／85 歲以上。性別：`gender` 10＝男、20＝女。
- 篩選：照護據點、性別、年齡層套用在重點數字、兩張圖與個案清單。「照護據點 × 六大異常」表**只套用性別、年齡層**，固定列出全部據點，已選的據點以底色標示（`inBase()` vs `inSite()`）。
- 熱度表：六個標籤欄依比例分 7 級（`HEAT_BINS`：0、≤5、≤10、≤20、≤30、≤40、>40%，上限含等號）。「任一異常」欄只印數字不上色，旁邊的異常項數分布已經畫出這個比例。
- 點熱度格（含任一異常）＝把上方據點篩選設成該據點、個案清單篩成該標籤，切到「個案清單」頁籤、焦點放在清單標題（`drill()`）。總覽「六大異常標籤」選了長條後的「查看個案」也是切過去（`openCases()`）。
- 個案清單：搜尋比對遮蔽後的姓名（實際上只能搜姓氏）與據點名稱；預設依異常項數由多到少排序，每頁 `PAGE_SIZE`（12）筆（12 筆在 1920×1080 一頁裝得下，改大要重量，見下一節）。
- 姓名一律遮蔽成「王○明」；完整姓名在 `normalize()` 就丟掉，不留在頁面狀態裡。

### 頁籤與一頁一畫面

使用者要求：**每一頁在 1920×1080 的螢幕裝得下，放不下的內容照參考儀表板用頁籤切。**

| 頁籤（`TAB_KEYS`） | 網址 | 內容 |
| --- | --- | --- |
| 六大異常總覽 `overview` | （不帶 hash） | 重點數字、六大異常標籤、異常項數與常見組合 |
| 照護據點分析 `sites` | `#sites` | 照護據點 × 六大異常 |
| 個案清單 `cases` | `#cases` | 標籤篩選鈕、搜尋、個案表、分頁 |
| 資料說明 `notes` | `#notes` | 資料定義與計算方式、以本機 JSON 檔預覽（這頁隱藏篩選列） |

- 篩選列是共用的，放在頁籤下面；篩選狀態在頁籤之間保留。
- `showTab()` 切頁：同步頁籤的 `aria-selected`／`tabindex`、面板的 `hidden`、手機下拉選單，並用 `history.replaceState` 改網址 hash。`file://` 改不了網址時就略過，不影響切頁。開頁時讀 hash，改網址也會切（`hashchange`）。
- 鍵盤照 WAI-ARIA tabs：只有選取中的頁籤可用 Tab 鍵到達，左右鍵、Home、End 換頁。
- ≤899px 頁籤列隱藏，改成置頂黏著的「頁面」下拉選單（`#nav-select`，選項由頁籤按鈕產生）。
- **一頁一畫面**：`@media (min-width: 1200px) and (min-height: 860px)` 時，`.dashboard` 是剛好 `100vh` 的 flex 直欄，頁面本身不捲。
  - 總覽的兩張圖拉高填滿；長條上限 20px，其餘留白。
  - 表格卡片（`.card-fill`）照內容高度；放不下時才縮，表格在卡片裡捲（`.table-scroll`／`.cases-scroll`，表頭 sticky）。
  - 視窗比這小時，照一般網頁往下捲。
- 目前的量測結果：1920×1080、1920×910（瀏覽器最大化加書籤列）、1440×900 四頁都不用捲，卡片裡的表格也不用捲。
  頁籤內加東西、改列高或 `PAGE_SIZE` 後要重量：用 §6 的 verify-page 加 `./#sites`、`./#cases` 當目標，`--widths 1920 --height 1080` 與 `--height 910` 都看一次。
- 頁首與狀態列包在 `.masthead` 裡，狀態列以它為定位基準。`.dashboard` 在一頁一畫面時是 flex，絕對定位的子元素會跑到最上面，所以**狀態列不要移出 `.masthead`**。

## 4. 資料

### 虛構資料（預設）

`buildMockMembers()` 照 `patientgroup/usersvitalsign` 回應的 `dataList` 形狀產生 206 位成員，再走跟真實資料相同的 `normalize()`。

- 固定種子 `MOCK_SEED = 20263270`（mulberry32）。功能狀態（性別、年齡、據點、標籤）用 `MOCK_SEED` 這一串；姓名、caseGid、生日、其他標籤用 `MOCK_SEED + 1` 另一串，所以改姓名表不會動到統計數字。
- 標籤機率是 logistic 模型：三個潛在因子 general（整體衰弱，隨年齡與據點 `risk` 上升）、sensory（感官，隨年齡上升）、physical（體能），各面向的基準機率與權重在 `MOCK_TAG_MODEL`；據點的 `bump` 讓特定面向偏高，另外男性聽力、女性憂鬱略高。
- 12 個據點的名稱與 id（900101–900112）都是虛構的；`MOCK_NO_SITE_RATE` 7% 沒有其他群組，`MOCK_MULTI_SITE_RATE` 6% 屬於兩個據點。
- **種子是挑過的**：在 20261200–20264199 之間掃描，挑「各據點設計的偏高面向都看得出來、有 2–3 個未滿 10 人的小據點、常見組合不會全部並列」的。`rand` 的抽取順序、`MOCK_SITES` 或 `MOCK_TAG_MODEL` 一動，數字就全部改變，要重挑種子並重看畫面。
- 目前的數字（改完可用來確認沒有意外變動）：收案 206、有異常標籤 96（46.6%）、多重異常 25（12.1%）、照護據點 12、未加入其他群組 17、同屬多個據點 11；
  標籤人數 認知 12／行動 24／營養 15／視力 37／聽力 30／憂鬱 8；最常見組合 視力＋聽力 8 人。

### 本機 JSON 預覽

「資料說明」頁籤的「以本機 JSON 檔預覽」選檔後，各頁籤改用該檔計算；檔案只在瀏覽器讀取、不上傳，重新整理（或狀態列的「改回虛構資料」）回到虛構資料。

- `extractMembers()` 收：整份回應（`{ data: { dataList } }`）、多頁回應組成的陣列、`dataList` 陣列，或單一成員物件。多頁接起來重複的 `caseGid` 只算一次。
- 只讀 `caseGid`、`name`、`gender`、`birthday`、`labels`、`patientGroupList`。
- 成員的 `patientGroupList` 裡沒有 155475 時，狀態列會提醒「請確認匯出的是這個共照群組」。
- 名稱、群組名稱是外部輸入：一律經 `el()` 以 `textContent` 放進畫面，不可改用 `innerHTML`。
- **真實資料檔不可進 repo**：放 `local-data/` 或取名 `*.local.json`（已列入 `.gitignore`），不要 `git add -f`。

### 正式版的資料來源

- 成員：`patientgroup/usersvitalsign`（patientGroupId 155475，分頁抓完）。
- 標籤讀成員的 `labels`（依名稱比對）；照護據點讀成員的 `patientGroupList`。

## 5. 樣式與色彩

### 版面樣式（照參考儀表板）

使用者指定照 https://arthurhsuadvmeds.github.io/rapid-response-platform-dashboard/prod/ （三總北投精神健康個案通報管理儀表板）的樣式；下面的值是用瀏覽器讀參考頁的 computed style 抄來的。只有淺色模式。

- 白底；字型 `"Microsoft JhengHei", "Noto Sans TC", Arial, sans-serif`，不載網路字型。正黑體沒有 500，要強調用 700／800。版心 `min(1680px, 100% − 56px)`。
- 頁首：院徽 64px＋標題（計畫名稱）24px/800、字距 1px＋藍色副標（儀表板名稱，`#3262B3`）置中；≥1500px 院徽 72px、標題 28px；≤600px 靠左、院徽 52px。
- 狀態列（資料時間、收案群組、資料來源膠囊）：≥900px 疊在頁首右下角（在 `.masthead` 裡 `position: absolute; bottom: 4px`，最寬 `50% − 200px`，不能壓到置中的標題）；較窄時排在頁首下方靠右。
- 頁籤：四欄等寬 grid、間距 8px；每顆 46px 高、1px `#4B4B4B` 框、直角、13px/600；滑過 `#F5F7F9`；選取中 `#222` 底白字 800。
- ≤899px 的「頁面」下拉選單：置頂黏著、46px 高、1.5px `#222` 框、圓角 12px、16px/700（≥16px，iOS 聚焦時不會放大），左邊有「頁面」小標。
- 篩選列是一張細框卡片（`#E0E5EB`、圓角 9px），欄位 32px 高、圓角 5px。
- 重點數字沒有外框：標籤 16px/800 置中，數字 54px、四個色相依序 `--tone-1`～`--tone-4`，後面不加單位（標籤寫成「…人數」「…數」）。
- 卡片：外框 `#E3E3E3`、圓角 8px、淡陰影；標題 16px/700。
- 表頭：`#F3F7FB` 底、12px/800、2px `#CFD8E3` 下緣。
- 按鈕、切換鈕、個案清單的篩選鈕：白底、`#D6DDE7` 框、圓角 5px；選取中 `#EEF7FF` 底＋`#218FEE` 框。

參考頁有幾個顏色當文字用時對比不夠，這裡加深過（色相不變）：

- 連結、選取中按鈕的字：`#218FEE`（白底 3.4:1）改成 `--primary-ink` `#1570C2`（5.1:1）。`#218FEE` 只用在外框、焦點框、長條。
- 欄位標籤：`#7D8898`（3.6:1）改成 `#667085`（5.0:1）。
- 重點數字：`#65B5F6`→`#3393E6`、`#E576B7`→`#DD5FA9`、`#ED9B7C`→`#D97048`（都到 3.2:1 以上；54px 大字的門檻是 3:1）；`#6974CD`（4.2:1）不變。

### 圖表色

取自 dataviz skill 參考色盤的藍色色階（`references/palette.md` 的 Sequential hue）；單一序列的長條用參考儀表板的長條色。

| 用途 | token | 值 | 驗證 |
| --- | --- | --- | --- |
| 單一序列長條 | `--series` | `#218FEE` | 參考儀表板的長條色；只有一個序列，不需要 CVD 驗證 |
| 有選取時其餘長條 | `--deemph` | `#C2C2C2` | — |
| 異常項數 1／2／3 項以上（有序） | `--ord-1`～`--ord-3` | `#84B9F3`、`#257DE0`、`#0F4A96` | `validate_palette.js "#84B9F3,#257DE0,#0F4A96" --ordinal --mode light` 全部通過 |
| 異常項數 0 項 | `--ord-0` | `#E7E7E7` | 中性灰＝「沒有」，不屬於色階，不放進驗證 |
| 熱度表 0% | `--seq-0` | `#F4F6F8` | — |
| 熱度表 1–6 級 | `--seq-1`～`--seq-6` | `#CCE3FD`、`#9DC8F7`、`#6AABF1`、`#338CED`、`#2370CD`、`#0F4A96` | sequential：單一色相、明度單調。用 `--ordinal` 跑會報最淺一級對比不足，這是預期的（palette.md：sequential 最淺一級表示接近 0，可以淡到接近底色），不要改 |

- 熱度格的字色：0 級 `--ink-2`，1–3 級深字 `#191919`，4–6 級白字。每一級都是 APCA 對比較高的那一個（第 3 級最接近：深字 Lc 55.0、白字 Lc 52.3）。改色階要重算。
- 圖表裡的文字（數值、標籤、圖例）一律用文字色（`--ink`、`--ink-2`），不用序列色；分段長條的段與段之間留 2px 間隙。重點數字的彩色是參考儀表板的樣式，不代表任何序列或狀態。

## 6. 開發規則

- 不能用需要編譯的寫法（JSX、TypeScript、SCSS、npm 套件）；目前不載入任何外部資源，離線也能開。
- 一律用相對路徑；本機 `file://` 直接開也要能動。
- DOM 一律用 `el()` 建（`textContent`，不用 `innerHTML`）。
- 狀態改變就整頁 `render()`；需要在重畫後保留鍵盤焦點的按鈕加 `data-fk`。
- 每張圖都要有：滑鼠移入與鍵盤焦點都會出現的提示框（`bindTip`），以及表格檢視或完整的 `aria-label`。
- 改完用 advmeds-prototype 的 `verify-page` 檢查（cwd 在這個 repo）：

  ```
  ../advmeds-prototype/.tool/.venv/Scripts/python.exe -I ../advmeds-prototype/.claude/skills/verify-page/scripts/check_page.py ./ --widths 1440,1024,390,320 --clip --full --out <暫存資料夾>
  ```

  要 console 0 錯誤、四種寬度都沒有左右捲。「被切掉的文字」若只有 `caption.sr-only` 是正常的（給螢幕閱讀器的隱藏標題）。截圖要實際打開看。
  這個指令只截預設頁籤（總覽）；改到其他頁籤時，把目標換成 `./#sites`、`./#cases`、`./#notes` 再跑。一頁一畫面另外用 `--widths 1920 --height 1080` 確認不用捲（見 §3）。

## 7. Git 與部署

- 直接在 `main` 上工作，push 即部署（約 1 分鐘）；Actions → `Deploy GitHub Pages` 綠燈才算上線。
- **使用者明確說要推，才 commit／push。**
- Commit message 用繁體中文，描述改了什麼。
- 只 `git add` 這次改的路徑，不要 `git add -A`。
- 環境是 Windows；Python 用 advmeds-prototype 的 `.tool/` uv 環境（`-I` 執行）。

## 8. 參考資料（`../mPHR_script/`，唯讀）

| 檔案 | 用途 |
| --- | --- |
| `extra_folder/國衛院/國衛院icope補上標籤/補登規格.md` | 六大標籤的判定規則（初評、複評門檻） |
| `extra_folder/國衛院/國衛院icope補上標籤/會用到的標籤資訊.csv` | 8 個 2026 ICOPE 標籤的 id／name／type |
| `extra_folder/國衛院/國衛院icope補上標籤/上標籤條件.csv` | 每個標籤的上標籤條件（一句話版） |
| `function_call/nkag_icope.py` | NKAG 2026 ICOPE 量表 `resultJson` 各區段（初評、BHT、AD8、SPPB、MNA、GDS…）的欄位與轉換 |
| `function_call/export_nkag_form_summary.py` | NKAG 表單填寫紀錄匯出 |
| `mphr_api_ref/patientgroup/usersvitalsign.md` | 成員清單 API 的參數與回應欄位 |
| `.claude/skills/mphr-patient-group/` | 共照群組相關 API 的用法 |

mPHR_script 自己的規則照它的 CLAUDE.md（例如不印 `.env`、不做破壞性 API 呼叫）。

## 9. 待確認

- 155475 的成員裡有沒有管理者或測試帳號要排除？目前全部算收案。
- 個案的其他群組裡，哪些不算照護據點（例如行政或推播用的群組）？確認後填 `EXCLUDED_GROUP_IDS`。
- 同時屬於多個據點的個案，要每個據點都算（目前做法），還是只算一個主要據點？
- 要不要加「待複評」人數（初評異常、還沒複評）？需要 ICOPE 表單資料，`usersvitalsign` 沒有。
- 年齡層的切法（目前 未滿 65／65–74／75–84／85 歲以上）。
