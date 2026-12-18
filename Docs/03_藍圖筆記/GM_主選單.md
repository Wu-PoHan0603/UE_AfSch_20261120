# GM_主選單

資產位置為 `/Game/BP/GM_主選單`。

`DefaultEngine.ini` 的 GameMapsSettings 列出了兩個啟動地圖欄位。要判斷實際使用的 GameMode，先查看 [[主選單場景]] 的 GameMode Override，再核對 Project Settings → Maps & Modes。

## 需要記錄的值

- 生效的 GameMode 與 PlayerController 類別
- Default Pawn Class 與攝影機來源
- [[WB_主選單]] 的建立者及輸入模式設定位置

若畫面出現兩次，先對照關卡與控制器是否重複建立 Widget。
