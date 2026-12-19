# TOEIC Lab — Vocabulary-only Edition

## 本輪調整
- 移除例句填空錯題回顧中的 OpenAI 例句翻譯呼叫。
- 例句填空答錯時，保存當題實際出現的四個選項；回顧顯示四個英文單字、中文解釋與詞性，並標示正確答案及使用者選擇。
- 移除閱讀與聽力頁面、相關前端狀態與 API 呼叫。
- 移除 Express 後端、OpenAI SDK、dotenv、concurrently 與 Vite API proxy。
- 專案改為純前端 Vite 啟動，不需要 API Key。

## 尚未驗證
- 此執行環境無法完成 npm 依賴安裝，因此尚未執行 `npm run build` 或瀏覽器端測試。
- 需要在使用者電腦解壓縮後執行 `npm install`、`npm run build`，再以 `npm run dev` 試用。
