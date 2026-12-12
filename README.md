# Facebook-video-translate-for-Khmer
解決高棉文 Facebook 視頻翻譯字幕困擾！現在你可以輕鬆在觀看時同步出現翻譯字幕。

此專案採用google live translate api,需輸入您個人的api token,目前測試免費額度非常夠用

## 如何註冊取得Gemini api token
https://aistudio.google.com/

## 使用方法
1. 下載壓縮檔解壓縮至資料夾
2. chrome擴充功能開啟"載入未封裝項目",選擇解壓縮的資料夾,點選即可安裝完畢
3. 點選擴充功能的"FB 影片即時口譯字幕"輸入您的gemini api token.
4. 點選儲存,接著點選下方測試連線,當顯示

```text
1) 使用模型 gemini-4-live-translate, 目標語言 zh-Hant
2) 正在連線 WebSocket…
3) WebSocket 已開啟, 送出 setup 訊息…
4) ✓ 收到 setupComplete! session 建立成功。

   ✓ 測試通過：API key、模型與網路都正常。
```
5. 啟動facebook頁面,視窗右下角會出現翻譯工具
6. 播放影片後,點選"開始翻譯",就會出現字幕了

## 注意事項
1. 本服務token儲存於地端,開發者無取得.
2. 目前測試可用 tier 0 免費額度.

## 特別感謝
