# 運用生成式 AI 打造課程專屬數位學習夥伴 line-api

這個 repo 用來存放部署到 **Google Cloud Run Function** 的程式碼，對應  
「運用生成式 AI 打造課程專屬數位學習夥伴」簡報中第 75-76 頁。

## 檔案說明

- **main.py**  
  Cloud Run Function 的入口程式，對應「運用生成式 AI 打造課程專屬數位學習夥伴」簡報中第 75 頁設定的 `main.py` 內容。  
  主要處理來自 LINE Messaging API 的 Webhook 請求，並呼叫 OpenAI / Firebase API。

- **requirements.txt**  
  Python 相依套件清單，部署 Cloud Run Function 時會自動安裝。  
  對應「運用生成式 AI 打造課程專屬數位學習夥伴」簡報中第 76 頁設定的 `requirements.txt` 內容。
