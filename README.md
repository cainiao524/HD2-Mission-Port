# HD2-Mission-Port

把 HELLDIVERS 2 舊版任務移植到現行構建（25480438，HellForge 0.5）的 Claude Code skill 和記憶。整理自「部署暗流體」（#93）和「關閉 TCS」（#92）從 1.001.104（2024-10-15）移植的全過程。這兩個任務在 v1.3 都能完整打完並撤離。

## 內容

| 路徑 | 說明 |
|---|---|
| `.claude/skills/hd2-mission-port/SKILL.md` | Claude Code skill：鐵則、七個步驟（來源版本 → 任務出得來 → 地圖 → 資源 → 任務邏輯 → 崩潰 → 建置發布）、日誌設計 |
| `.claude/skills/hd2-mission-port/references/objective-system.md` | 目標資料、狀態、步數、類別、撤離條件、投放判定、動態連結、行為事件 |
| `.claude/skills/hd2-mission-port/references/maps-and-stamps.md` | 任務列、任務組、開任務、印模設定、登記、地圖生成 |
| `.claude/skills/hd2-mission-port/references/resources.md` | 舊資源格式轉換、地形遮罩、粒子、依賴資源包、改名模型、關卡連結 |
| `.claude/skills/hd2-mission-port/references/crashes-and-debugging.md` | 除錯方法、崩潰傾印、已遇過的崩潰、掛鉤防護、日誌設計 |
| `.claude/skills/hd2-mission-port/references/hellforge-workflow.md` | mod 結構、建置、安裝、硬連結、測試、發布、上傳前檢查 |
| `.claude/skills/hd2-mission-port/references/addresses-25480438.md` | 已確認的位址與資料表 |
| `memory/` | Claude Code 的專案記憶副本（見 `memory/README.md`） |

## 使用方式

- **在某個專案用：** 把 `.claude/skills/hd2-mission-port/` 放進該專案的 `.claude/skills/`。
- **所有專案都用：** 放進 `~/.claude/skills/hd2-mission-port/`。
- Claude Code 會依 skill 的描述自動載入；也可以直接說「用 hd2-mission-port」。

## 相關的庫

| 庫 | 內容 |
|---|---|
| HD2-DarkFluid-Port | 暗流體／TCS 移植的 mod 原始碼、分析與轉換腳本（`convert_unit.py`、`convert_level.py`、`convert_particles.py`、`port_lgs.py`、`build_port_resources.py`、`disasm.py`、`tools/mdstack.py` 等）、交接文件、踩坑總整理 |
| HD2-Host-Operations | 房主自訂星球、任務組、任務的 mod（host-ops-test） |
| HD2-Map-Port | 把其他遊戲的地圖移植成印模的 skill 和腳本 |

## 不在庫裡的東西

- 遊戲原檔和由遊戲資料轉出的東西：資源包、記憶體映像、資源索引、解密設定、DLL。
- 位址只對構建 25480438 有效；換構建要重新定位（skill 裡有找法）。
