# 豎排截圖生成器

一個純前端的傳統東亞豎排文字截圖生成工具。使用 CSS `writing-mode: vertical-rl`
排版，再通過 `html-to-image` 匯出圖片。

- **線上使用**：https://yindbdhwethdb.github.io/vertical-text-generator/
- **本倉庫**：https://github.com/yindbdhwethdb/vertical-text-generator
  （fork 自 [sujmao/vertical-text-generator](https://github.com/sujmao/vertical-text-generator)，
  原站 https://sujmao.github.io/vertical-text-generator/ ）

## 怎麼用

1. 輸入文字——預覽**即時**更新，不用再按「生成預覽」。
2. 選尺寸、字體、間距、顏色；預覽永遠自動適應螢幕、盡量放大整張看得見，
   匯出永遠是完整尺寸。
3. 按底部「下載圖片」／「複製圖片」／「複製設定連結」，
   或按 `Ctrl`+`Enter`（Mac：`⌘`+`Enter`）下載。
4. 版面設定自動記在本機，文字每次重新整理回到原始範例；
   「複製設定連結」可把目前文字與版面分享給別人打開。

## 功能

- **即時預覽＋直接編輯**：點圖上的文字就能直接打字編輯（
  `Alt`+滾輪調字體大小）；所有設定改了立即反映。寬視窗控制欄在左、
  預覽填滿右側高度；窄視窗預覽佔滿畫面（不再浮在控制區上層），
  設定收在左側欄，頂欄左上角圖示開關（寬視窗預設顯示、可隱藏讓預覽佔滿；窄視窗預設收起）。下載列固定在底部。
- **傳統東亞豎排**：`writing-mode: vertical-rl` + `text-orientation: mixed`，
  中文直立，英文／數字自動旋轉 90°，換行另起一列。
- **尺寸**：1:1、4:3、3:4、9:16、A4 豎、長圖預設，寬高自定義、一鍵交換；
  即時顯示輸出像素尺寸。
- **字體**：草書（本地字體）／系統襯線／系統黑體；大小滑桿＋數字同步輸入。
- **間距（標籤已更正）**：列距＝列與列的距離（`line-height`），
  字距＝同一列字與字的距離（`letter-spacing`），另有邊距。
- **字體自動填滿**：頂欄字體狀態旁一個扁平動態圖示按鈕（放大／縮小／✓）一鍵調整
  填滿圖像；也可開啟開關，每次改動自動調整（縮小或放大）到剛好填滿。
  溢出偵測量測文字實際範圍（含豎排向左溢出的部分）。
- **顏色**：六種背景主題（宣紙／白紙／米黃／竹青／黛藍／黑板）＋自定義
  背景／文字色；文字色可自動配對，並即時顯示對比度。
- **匯出**：PNG／JPEG／WebP，1×–4× 清晰度；下載（帶時間戳檔名）、
  複製到剪貼板（PNG）；底部列另有「複製設定連結」。
- **記住設定**：版面設定以 `localStorage` 保存，文字不保存——每次重新整理
  都回到原始範例文字；目前文字與設定可編進 URL 分享（連結開啟時以連結文字為準）。
- **字體載入不擋畫面**：先以系統字體預覽，頂部顯示真實載入進度，
  草書字體到達自動換上；匯出會等字體就緒，避免匯出成備用字體。
  字體另提供 WOFF2 版（2.36 MB，原 TTF 7.60 MB，字形與 cmap 相同），
  首次載入約快 69%。
- **介面**：深色／淺色／跟隨系統、44px 觸控目標、可摺疊分區、
  鍵盤與螢幕閱讀器支援（`aria-pressed`、即時狀態播報、原生開關與對話框）、
  安全區（瀏海）內距、減少動態與強制色彩模式支援。

## 本地使用

```bash
python -m http.server 8080
# 瀏覽器訪問 http://localhost:8080
```

必須用 HTTP/HTTPS，不能直接用 `file://`（瀏覽器會擋本地字體載入）。

## 文件說明

| 文件 | 說明 |
|------|------|
| `index.html` | 主頁面（介面、樣式、邏輯都在這一個檔案） |
| `html-to-image.js` | 本地化的 `html-to-image` 截圖庫 |
| `caoshu.woff2` | 草書字體 WOFF2 版（優先載入） |
| `caoshu.ttf` | 草書字體原檔（備用） |
| `README.md` | 本說明文件 |

## 預設設置

- 圖像尺寸：900 × 1200（3:4 豎版），清晰度 2×，PNG
- 字體：草書 68px，列距 1.1，字距 1px，邊距 64px，靠上（範例文字一打開就放得下）
- 背景：淺色介面用宣紙 #F5F0E1、深色介面用黛藍 #22384F，文字色自動配對

## 更新紀錄

- **2026-12-18（夜）** —— 動態圖示按鈕改扁平尺寸並移入頂欄
  （草書字體已就緒旁）；窄視窗隱藏站名標題。
- **2026-12-18（夜）** —— 刪除雙擊／雙點自動填滿（會干擾滑鼠選字）。
- **2026-12-18（夜）** —— 自動放大與自動縮小合併為「即時預覽」旁一個
  動態圖示按鈕（有空位放大圖示＋目標 px 提示、溢出縮小圖示、填滿✓）；
  刪除覆蓋圖像的警告／建議 toast 條。
- **2026-12-18（夜）** —— 頂欄與底欄永不超寬：不換行、標題單行省略、
  寬度上限 100vw（依 Modern Web Guidance navbar／single-line-overflow／
  navigation-drawer／icons 指南檢查）。
- **2026-12-18（夜）** —— 窄視窗圖示化：字體狀態（✓）、主題、說明、
  下載／複製圖片／複製設定連結只顯示圖示；窄視窗側欄改為覆蓋圖像
  （圖像保持全高不縮小，背景遮罩可點關），寬視窗仍推擠。
- **2026-12-18（夜）** —— 側欄行為寬窄統一：同為 in-flow 推擠式側欄，
  頂欄圖示開關，只有預設不同（寬開、窄關）；刪除側欄內的「設定」標題
  與「✕ 關閉」及背景遮罩。
- **2026-12-18（夜）** —— 側欄開關改為頂欄左上角圖示（現代文件慣例）：
  寬視窗也可隱藏側欄讓預覽佔滿寬度，窄視窗預設收起、圖示打開；
  移除左緣把手。
- **2026-12-18（夜）** —— 設定改為全域左側欄：刪除「⚙ 設定」按鈕，
  寬視窗側欄常駐顯示（內容同原寬視窗控制欄、獨立捲動），窄視窗預設
  收起為 off-canvas 側欄，點左緣「設定」把手打開（背景／Esc／✕ 關閉）。
- **2026-12-18（夜）** —— 「複製設定連結」移到底部列取代「分享圖片」；
  修復連續加字時側欄被長文字撐寬蓋住預覽的問題（欄位 min-width 歸零、
  文字框可任意斷行）；預設版面依介面主題：深色用黛藍、淺色用宣紙
  （切換主題時兩者互換，其他自選主題不動）。
- **2026-12-18（夜）** —— 移除適應螢幕／100%／150% 縮放按鈕（預覽永遠
  自動適應）；「範例」合併「還原預設」：一點同時回到範例文字與預設版面；
  移除文字位置（上下）選項；自動放大／縮小改以完整邊距為界，末列不再
  貼近左邊；預設按鈕改等寬格線（黑板先前因獨佔一列被 flex 拉寬）。
- **2026-12-18（夜）** —— 文字不再保存：每次重新整理都顯示原始範例文字
  （分享連結帶的文字除外），版面設定仍自動保存。
- **2026-12-18（夜）** —— 窄視窗改版：預覽不再以黏性浮層蓋住控制區，
  改為佔滿畫面、文字可直接點圖編輯，其他設定移入右側可開關側欄抽屜
  （寬視窗維持左控制欄）；匯出時移除編輯狀態與空文字提示字。
- **2026-12-18（晚）** —— 預覽用盡空間：桌面版預覽欄改為填滿視窗高度
  （扣頂欄與底部匯出列），「適應螢幕」可放大也可縮小，另有 100%／150%
  縮放；警告／建議改為浮層不佔預覽高度。新增自動放大建議
  （有空位時提示可放大至多少 px 填滿），自動調整開關同時管縮小與放大；
  溢出偵測改量文字範圍，修正豎排向左溢出測不到、縮小後警告仍在的問題。
- **2026-12-18** —— fork 後依 Modern Web Guidance 全面改版（見下節）：
  即時預覽＋適應螢幕縮放（原版須按「生成預覽」且預覽為原尺寸捲動）、
  固定預覽與底部匯出列、滑桿與數字同步、更正列距／字距標籤
  （原版兩者標反）、溢出一鍵／自動縮小字體、字體選擇、邊距與上下位置、
  六種主題＋對比度提示、PNG／JPEG／WebP 與分享圖片、設定保存與分享連結、
  字體非阻塞載入＋進度（WOFF2 2.36 MB 取代 7.60 MB TTF 優先載入）、
  深色模式、44px 觸控目標、無障礙與安全區支援。

## 使用的 Google skill：Modern Web Guidance

**Modern Web Guidance** agent skill（Google／Chrome 官方）：

- 文件：https://developer.chrome.com/docs/modern-web-guidance
- 原始碼：https://github.com/GoogleChrome/modern-web-guidance
- 用法：`npx -y modern-web-guidance@latest search "<use case>"` 搜尋指南，
  `npx -y modern-web-guidance@latest retrieve "<guide-id>"` 取得指南全文，
  `npx -y modern-web-guidance@latest legacy-scan .` 掃描舊寫法；
  本站執行時以 `DISABLE_TELEMETRY=1` 關閉遙測，CLI 版本 1.0.5。
- 本站檢索並落實的指南：`responsive-design`（容器查詢、`dvh`、流體字級）、
  `form-factor-adaptation`（44px 觸控目標、安全區內距）、
  `content-first-noise-reduction`（次要控制收進可摺疊分區）、
  `accordion`（原生 `<details>`）、`dark-mode`（`color-scheme`＋`light-dark()`）、
  `visually-stable-font-fallbacks`（`font-display: swap`＋`font-size-adjust: from-font`）、
  `progress`（原生 `<progress>` 顯示字體載入）、
  `switch`（原生 `<input type="checkbox" switch>`＋`accent-color`）、
  `form-fields-automatically-fit-contents`（`field-sizing: content` 文字框）、
  `brand-consistent-forms`（原生控制＋`accent-color`）、
  `copy-button`（Clipboard API，含 Safari 的 Promise 寫法）、
  `declarative-dialog-popover-control`（Invoker Commands 開關說明對話框，
  不支援的瀏覽器保留 JS 備用——`legacy-scan` 唯一剩下的提示即此備用）。
- `legacy-scan` 另指出以 `replaceChildren()` 取代 `innerHTML = ""` 清空節點，已照做。
