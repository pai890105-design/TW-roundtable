# 台股三方討論（GPT + Gemini）

每個平日台北 16:37 左右，GitHub 自動執行 `roundtable.py`：

1. GPT（基本面）用網路搜尋提名 5 檔隔天短線觀察名單。
2. 用 FinMind 公開資料核對這 5 檔的收盤、近 10 日走勢、融資融券與三大法人買賣超。
3. Gemini（反方，Google AI Studio 免費額度）根據這些數字逐檔挑錯。
4. 結果寫成 `results/YYYY-MM-DD.json`，Claude 的「台股收盤大補帖」排程讀它當主席做結論。

金鑰只放在 GitHub 的 Secrets（`OPENAI_API_KEY`、`GEMINI_API_KEY`），不在任何檔案裡。
本專案只做分析，不提供買賣建議。
