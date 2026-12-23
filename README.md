# MatriX RTD2811M Atomic 使用文件

MatriX RTD2811M Atomic SDK 的繁體中文使用文件，單頁靜態網頁，以 GitHub Pages 發佈。

> **English:** A single-page, zh-Hant user guide for the MatriX RTD2811M Atomic SDK
> (hardware, setup, CNN / OCR / LLM / VLM / speech examples, model conversion, demo web app).
> Static HTML, no build step, no external resources.

## 線上閱讀

<https://corn-rtk.github.io/matrix-docs/>（GitHub Pages，來源為本 repo 的 `main` 分支根目錄）

## 本機開啟

整份文件就是一個檔案 `index.html`（約 5 MB，圖片以 base64 內嵌），**不需要 build、不需要伺服器**：
直接用瀏覽器開啟即可，離線也可以。章節以網址 hash 切換（例如 `index.html#ocr`）。

## 內容概覽

頁面左側目錄依序為：

| 區塊 | 章節 |
|---|---|
| 產品介紹 | 產品概述、產品線與配置選擇、硬體規格、使用須知 |
| 快速開始 | 環境搭建、韌體更新（OTA） |
| 開發（SDK 內附） | SDK 概述、Hello World、Python API、CNN 推論、OCR 文字辨識、LLM 推論、VLM 影像問答、攝影機與 RTSP、多模型並行、matrixrtcli 工具、模型轉換（MLToolkit） |
| 進階範例 | OpenAI 相容服務、Python 版 LLM／VLM、AI Agent（工具呼叫）、VLM 巡檢、OCR 服務、工業異常檢測、語音辨識（Whisper） |
| Demo 應用 | Demo 網頁總覽、會議記錄、照片分類與搜尋、看圖說話、視覺應用（檢測／姿態／分割）、雲台追蹤 |
| 更多模型（model zoo） | Gemma-4 E4B、Qwen3 LLM／Qwen VL、人臉辨識、單眼深度估測、超解析度、車道線偵測、空拍旋轉框偵測、街景語意分割 |
| 參考 | SDK 內附文件、Model Zoo、效能數據、資料下載、常見問題 |

## 如何更新

1. 直接修改 `index.html`（章節是 `<article data-page="...">`，目錄在 `<nav class="side">`）。
2. 用瀏覽器本機開啟確認排版與連結。
3. `git commit` 後 push 到 `main`，GitHub Pages 會自動重新部署（通常數分鐘內生效）。

注意：
- 檔案內有 30 張 base64 圖片，單檔約 5 MB；改檔時避免用會重排或截斷長行的編輯器。
- 每次替換圖片都會讓 git 歷史增加一份完整大小，圖片請先縮小再內嵌。
- `.nojekyll` 要保留，讓 Pages 直接提供原始 HTML、不經 Jekyll 處理。

## 圖片授權

頁面部分圖片為第三方照片，授權標示在每頁最下方的「圖片授權」：

- Dietmar Rabich / Wikimedia Commons（布拉格瓦茨拉夫廣場街景）：[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，文件中的版本有加上偵測框、遮罩等標註（有修改），標註結果同樣以 CC BY-SA 4.0 提供
- NASA（SpaceX Crew-9 太空人合照）：Public Domain
- White House Photographic Office（會議室照片）：Public Domain
- Arpingstone / Wikimedia Commons（英國 M5 高速公路駕駛視角）：Public Domain
- U.S. Navy（海地太子港物流區空拍）：Public Domain
- 其餘圖片（Demo 網頁與介面截圖、SDK 附的發票樣本等）為 Realtek 製作

新增或更換圖片時，請同步更新頁尾的授權清單。

## 技術與注意事項

- 語言 `zh-Hant`；單一 HTML 檔，樣式與腳本皆內嵌。
- **沒有外部資源**：字型使用系統字型，不載入 CDN、字型服務或追蹤程式，可完全離線開啟。
- 頁內的 `127.0.0.1`、`<主機>` 等位址都是範例，不是實際服務。
- 這是公開 repo：**不要放入內部網址、IP、帳號密碼、token、私鑰、內部專案代號或未公開的客戶資料**。提交前請搜尋 `token`、`password`、內部主機名稱再推送。
- 文件內容對應特定 SDK／韌體版本，數據為實測值，版本更新後請重新核對。
