# 豎排截圖生成器

一個純前端、離線可用的傳統東亞豎排文字截圖生成工具。使用 CSS `writing-mode` 進行高質量排版，再通過 `html-to-image` 導出 PNG。

## 在線使用

部署到 GitHub Pages 後，訪問倉庫對應的公網 URL 即可使用。

## 本地使用

```bash
# 進入項目目錄
cd your-repo-name

# 啟動本地 HTTP 服務器（必須用 HTTP，不能直接用 file://）
python -m http.server 8080

# 瀏覽器訪問
http://localhost:8080
```

## 功能特點

- **傳統東亞豎排**：CSS `writing-mode: vertical-rl` + `text-orientation: mixed`
- **中英數混排**：中文直立，英文/數字自動旋轉 90°
- **圖像尺寸調節**：預設 1:1、4:3、3:4、9:16、A4 豎版，支持自定義
- **輸出清晰度**：1x ~ 4x 倍率可選
- **背景主題**：護眼暖黃、白紙、米黃、黑板，支持自定義顏色
- **字體大小 / 行間距 / 字間距**：預設值 + 自定義
- **溢出檢查**：文字超出圖像尺寸時自動提示
- **導出選項**：帶時間戳文件名下載，或複製圖片到剪貼板
- **移動端優化**：窄屏下控制區置頂，無水平滾動
- **完全離線**：所有資源（字體、截圖庫）均為本地文件

## 文件說明

| 文件 | 說明 |
|------|------|
| `index.html` | 主頁面，GitHub Pages 入口 |
| `html-to-image.js` | 本地化的 `html-to-image` 截圖庫 |
| `caoshu.ttf` | 本地草書字體文件 |
| `README.md` | 本說明文件 |

## 注意事項

1. **必須通過 HTTP/HTTPS 訪問**：由於瀏覽器安全策略，本地字體文件無法通過 `file://` 協議加載。本地測試請使用 HTTP 服務器。
2. **字體加載**：首次打開會加載 `caoshu.ttf`（約 7.6 MB），請稍等字體加載完成後再生成預覽。
3. **複製到剪貼板**：需要瀏覽器支持 Clipboard API，部分舊版瀏覽器可能不支持。
4. **下載文件名**：自動命名為 `vertical-text-YYYYMMDD-HHMMSS.png`。

## GitHub Pages 部署步驟

1. 將本目錄所有文件上傳到 GitHub 倉庫。
2. 進入倉庫 **Settings → Pages**。
3. **Source** 選擇 **Deploy from a branch**，分支選擇 `main`，文件夾選擇 `/ (root)`。
4. 保存後等待幾分鐘，GitHub 會生成公網 URL。

## 技術說明

- 不使用 CDN，不依賴外部網絡。
- 不使用 FontFace API 動態創建字體，避免與 CSS `@font-face` 名稱衝突。
- 使用 `document.fonts.load()` 等待字體就緒後再啟用生成按鈕。

## 默認設置

- 圖像尺寸：900 × 1200（3:4 豎版）
- 清晰度：2x
- 字體大小：84px
- 行間距：1.0
- 字間距：1px
- 背景色：#F5F0E1（護眼暖黃）
