# 經管團隊 App — 測試版 1.7.0-beta

這是測試用網站，非正式版。正式版在 https://brucehu43.github.io/gongsheng-mgmt/ 。

- 測試網址：https://brucehu43.github.io/gongsheng-mgmt-beta/
- 測試版的資料存在自己的空間（IndexedDB `gongsheng-mgmt-beta`、localStorage `mgmt-state-beta` / `mgmt-ui-beta`、快取 `gongsheng-mgmt-beta-*`），不會讀取或覆蓋正式版的資料。
- 想用正式版的資料試用：在正式版「設定」匯出備份（JSON），再到測試版「設定」匯入。
- 建置：由原始碼產生後，用 `build-beta.py` 改成測試版專用的儲存名稱並加上「測試版」標記。預設發證人姓名為範例「王大明」。
