# TOEIC Lab — 30-Day Vocabulary Training

個人 TOEIC 單字學習網站，使用使用者提供的 30 天單字 PDF 擷取資料（1,241 筆）。

## 功能
- 30 天單字課程、單字卡、中文解釋與 PDF 例句
- 瀏覽器內建英文 TTS
- 中翻英、英翻中與例句填空測驗
- 測驗逐題回顧；例句填空答錯時列出本題四個選項的英文單字、中文解釋與詞性，並標示正確答案及你的選擇
- 錯題本、到期複習、學習統計
- 本機學習紀錄、JSON 匯出與匯入

## 系統需求
- Node.js 20 或更新版本

## 安裝與啟動
在專案根目錄執行：

```bash
npm install
npm run dev
```

使用 Vite 顯示的本機網址開啟網站。此版本不需要後端伺服器、OpenAI API Key 或額外 API 費用。

## 建置

```bash
npm run build
npm run preview
```

## 資料來源與限制
- 單字來源：使用者提供的 `TOEIC vocab (Day 01 - Day 30).PDF`。
- 原始 PDF 有少數編號跳號或重複；資料庫保留來源編號，內部 ID 另行確保唯一。
- PDF 目前僅抽樣核對，尚未逐頁人工校對全部 88 頁。
- 學習紀錄保存在目前瀏覽器的 localStorage；建議定期匯出 JSON 備份。
- 閱讀與聽力區塊暫時移除，日後可再新增。
