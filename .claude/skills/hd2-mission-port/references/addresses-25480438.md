# 重要位址（構建 25480438）

`game` = game.dll 的 RVA，`exe` = helldivers2.exe 的 RVA。換構建時用特徵位元組或呼叫關係重新定位。

## 全域與資料表

| 位址 | 內容 |
|---|---|
| game 0x3326DA0 | ObjectiveManager 指標 |
| game 0x3326D08 | 動態連結系統指標 |
| game 0x3326308 | EngineApi 指標 |
| game 0x346BF98 | 實體設定根（`+0xF12758` 目標元件表、`+0xF12A38` 動態連結元件表） |
| game 0x37CB600 | 戰備設定指標表（`0x5D9ABF` 的 lea） |
| game 0x3773420 | 任務表（162 × 0x380） |
| game 0x32FEF10 | 任務組表（25 × 0x490） |
| game 0x32EF870 | 目標定義表（153 × 0xA0） |
| exe 0x27C8D80 | EngineApi 結構 |

## 目標

| 位址 | 用途 |
|---|---|
| game 0x4FA880 | 取得 ObjectiveComponent（特徵 `48 85 C9 74 71 48 8B 05`） |
| game 0x503190 | 取得 ObjectiveDynamicLink |
| game 0x5D0DE0 | 目標設定（讀關卡物件的腳本資料；0x5D1546 是 4 級以上的崩潰點） |
| game 0x5D0F70 | 數步數 |
| game 0x5D0FF9 | 類別寫入目標 +0x1038 |
| game 0x5D2DA0 / 0x5D3F4A | 目標更新 / 開場依類別關閉主任務 |
| game 0x4D7FC0 / 0x4D8030 | 啟用 / 關閉目標 |
| game 0x5D7CE0 / 0x5D7E40 | 推進 / 完成目標 |
| game 0x5D8AD0 | 目標還沒結束嗎 |
| game 0x4D7C00 | 行為所屬的目標 |
| game 0x5D9A40 | 投放判定（特徵 `40 55 53 48 8D 6C 24 D8 48 81 EC 28 01 00 00`） |
| game 0x5E3310 / 0x5E3790 / 0x5E3AC0 | 動態連結：每幀處理、連結（特徵 `40 53 57 41 57 48 83 EC 40 4C 8B F9 41 8B F8`）、找目標 |
| game 0x5DB6E0 | 目標換單位並發 `0x8ED59ACA` |
| game 0x8F3370 / 0x8F5090 | 撤離條件 |

## 行為

| 位址 | 用途 |
|---|---|
| game 0x4966D0 | BehaviourEvent 事件分派 |
| game 0x4795C4 / 0x493108 / 0x4A0154 | Update / Stage / Event 分派表（`id - 1`，693 格） |

## 地圖生成

| 位址 | 用途 |
|---|---|
| game 0xF8E530 | GenerateMissionStampList |
| game 0xF8F1D0 | GenerateObjectiveLocations |
| game 0xF7C310 | SpreadLocations |
| game 0xF285B0 / 0xF25E30 | 產生器重啟 / 重設 |
| game 0x11E5670 / 0x11E5100 / 0x11E6800 | 每星球任務產生器 / 類型選擇器 / 任務過濾 |

## 引擎

| 位址 | 用途 |
|---|---|
| exe 0x9D8C0 | 由代號取得物件（22 位元索引 + 世代） |
| exe 0x32F6A0 | 讀腳本資料 |
| exe 0x20D730 / 0x20DBF0 | 粒子世界的釋放 / 停止 |
| game 0x13DF260 / 0x13DF360 | 特效紀錄的釋放 / 停止命令 |
| game 0xFDC140 | SpawnEntity |
| exe 0x1A7E50 | WorldSpawnUnit |
