# PDF/Image-to-Text LINE Chatbot

## 動機
幫非技術背景的家人,把手機拍的PDF/照片自動整理成需要的報告格式。

## 架構

LINE Webhook → 判斷訊息類型(PDF/圖片/文字) → OCR → Gemini/Gemma結構化輸出 → 回覆

## 技術重點
- 條件式路由:依訊息類型分流處理
- Prompt Engineering:限制模型輸出為固定模板,並用persona system prompt擋掉離題閒聊,降低免費額度的token消耗
- 多模態輸入處理:PDF與圖片走同一套處理流程,共用同一套模板輸出邏輯
- 成本控制:透過人設化system prompt,避免使用者閒聊消耗過多免費額度token

## 使用工具
Make (Integromat) · LINE Messaging API · Google Gemini/Gemma API

## 檔案說明
- `scenario_masked.json`:匯出的Make流程檔,所有機密資訊(LINE channel access token)與個人/業務相關識別資訊已於發布前遮罩處理
- `screenshots/`:流程總覽截圖與範例對話截圖
