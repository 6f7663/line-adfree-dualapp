# LINE Ad-Free Dual-App Build

整合廣告移除與雙開支援的 LINE 版本。

## 功能

- 移除廣告，提供更乾淨的介面體驗
- 支援雙開，可與原版 LINE 並存使用
- clone 版本名稱已改為 `LINEc`，方便與原版 LINE 區分
- 提供可直接安裝的預先編譯 Release APK
- 目前可透過 `xplineme.ACTION_MESSAGE` / `xplineme.ACTION_CHAT` 廣播，讓第三方 App 接收並整理訊息資料
- 預設不會同步超過 30 分鐘以上的舊訊息

## 下載

請前往 [Releases](../../releases) 頁面下載最新 APK。

## 安裝方式

1. 下載最新版本的 Release APK。
2. 如果裝置有要求，請允許安裝未知來源應用程式。
3. 在裝置上安裝 APK。
4. 啟動 App 並依需求完成設定。

## 注意事項

- 此倉庫主要用於發佈預先編譯的 Release 版本。
- 實際相容性可能會因 Android 版本、裝置型號與既有 LINE 安裝狀態而有所不同。
- 安裝任何修改版之前，請先備份重要資料。

## 已知問題

- 如果 clone 版本與原版 LINE 同時開啟，可能會造成連線混亂，進而導致其中一邊漏收訊息。建議登入不同帳號使用。

## 免責聲明

- 這是非官方版本，與 LINE Corporation 無關，也未獲其認可或背書。
- LINE 為其各自權利人所有之商標。
