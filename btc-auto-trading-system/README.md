# 比特幣自動化交易系統

用 **n8n(雲端版)** 打造的端到端自動化交易系統,串接真實的
**Binance API**,搭配 **AI Agent** 決策流程,並透過 **Telegram**
觸發與監控。這是我碩士論文研究「AI驅動交易系統」的一部分。

## 動機

探討LLM-based agent結合即時市場數據、鏈上數據與新聞情緒,
是否能做出結構化、可執行的交易決策——並將這套決策邏輯,
接上一套完整自動化的執行流程,對真實交易所帳戶進行操作。

## 架構
```
Telegram Trigger (user message)
        │
        ▼
   AI Agent (Google Gemini)
   ├─ tool: get_btc_price        (Binance klines, OHLCV)
   ├─ tool: get_btc_network_stats (on-chain data)
   ├─ tool: Tavily search         (news / sentiment)
   └─ Conversation Memory (buffer window)
        │
        ▼
  Structured JSON output
  (side, confidence_score, stop_loss, take_profit, thought_process)
        │
        ▼
  Code node: parse AI output → build signed Binance request
        │
        ▼
  HTTP Request → Binance live API (order execution)
        │
        ▼
  Format result → reply via Telegram
```

## 技術重點

- **多模態訊號整合**:AI Agent同時整合OHLCV/技術指標數據、
  鏈上網路數據,以及新聞情緒(透過Tavily搜尋),而非單純
  依賴價格數據做決策。
- **結構化輸出設計**:反覆調整prompt,讓模型穩定回傳可解析的
  JSON(`side`、`confidence_score`、`stop_loss`、`take_profit`、
  `thought_process`),而非自由格式文字,並搭配關鍵字備援解析
  機制以提升穩健性。
- **真實交易所串接**:請求經過HMAC-SHA256簽章後,直接送往
  Binance的即時REST API,完整驗證身分驗證、下單、回應處理的
  端到端流程。*(已串接真實帳戶,目前帳戶內無資金可實際下單,
  但整個流程本身已完整驗證可運作。)*
- **正式環境等級的錯誤處理**:從n8n的錯誤包裝中解析出Binance
  底層的錯誤代碼(例如timestamp過期、簽章無效、餘額不足),
  並透過Telegram回傳人類可讀的錯誤原因。
- **平台限制的因應方案**:n8n雲端版在此方案下不支援環境變數,
  因此改用`$getWorkflowStaticData`來儲存機密資料。

## 使用工具

n8n(雲端版) · Binance API · Google Gemini · Tavily Search API ·
Telegram Bot API

## 檔案說明

- `workflow_masked.json`:匯出的n8n流程檔,發布前已將機密資訊遮罩處理。
- `screenshots/`:流程總覽截圖與範例Telegram對話截圖。

