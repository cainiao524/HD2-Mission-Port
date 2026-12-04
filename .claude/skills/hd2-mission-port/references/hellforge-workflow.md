# HellForge 建置、安裝、發布

## 1. mod 結構

- `hellforge-mod.json`：`format` 1、`id`、`name`、`version`、`description`、`gameplay: true`、`code: {dll, sdk: 16}`。
- `src/*.c`：HellForge 從原始碼自動建置。編譯開了 `-Werror`（沒用到的變數要 `(void)x;`）。
- 資源包 mod：只放 `<bundle>.patch_<n>`（含 `.gpu_resources`、`.stream`）。
- 常用 SDK：`hf->log`、`hf->hook`、`hf->code_matches`、`hf->write`（會處理記憶體保護）、`hf_global_ObjectiveManager`、`hf_hook_SpawnEntity`、`hf_hook_WorldSpawnUnit`、`hf_hook_StratagemPackages`。
- 讀記憶體一律用安全讀取（失敗回傳 0）；指標鏈每一層都檢查非 0。

## 2. C 的坑

- 後面才定義的全域變數，前面要用得先宣告。
- 內嵌組合語言要寫成檔案層級的 `__asm__`；naked 函式不能帶運算元。
- 用 Python 改 C 檔時注意換行和引號跳脫；複雜的改動寫成暫存腳本檔再跑，不要塞進 heredoc。

## 3. 建置與安裝

1. 把 mod 資料夾複製到 HellForge 資料夾裡的試建資料夾（要在 HellForge 底下，否則找不到 SDK）。
2. `app/cli/HellForge.Cli.exe build-mod --mod <試建資料夾>`，看輸出的 JSON（`dll`、`kilobytes`）或錯誤。
3. 建置過了，把 DLL 和 json 存到 `generated/build-<版本>/` 留底，刪掉試建資料夾。
4. **確認遊戲已關**（`tasklist | grep -i helldivers2`），再把 `hellforge-mod.json` 和 `src/*` 複製到 `mods/<mod id>/`。
5. 啟用與順序在 `mods/hellforge-mods.json`（`disabled`、`order`）；改之前先備份。使用者移除或停用的 mod，重新啟用前先問。

## 4. 資源包

- HellForge 用**硬連結**把 mod 檔案連到遊戲 `data`。換資源包要**先刪舊檔再放新檔**；直接覆寫會改到遊戲那份，啟動器會警告「changed in place since it was staged」。
- 第一次啟動會重新暫存資源包，比較久。

## 5. 測試

- 請使用者打一場，說「玩了」再讀日誌。不要在使用者還沒測時推測結果。
- 讀最新 session：`ls -t logs/sessions | head -1`，再 `grep -a` 讀 `mod-<id>.log`；同資料夾還有其他 mod（例如 host-ops-test）的日誌、`crash-*.dmp`。

## 6. 發布

- 所有玩家的 gameplay mod 版本必須一致，不然 HellForge 擋加入（「gameplay mods don't match」）。改版本號或說明都會改變內容雜湊，自己本機也要換成同一份。
- 測試包內容：`mods/<mod>`（原始碼＋json）、`mods/<資源包>`、`房主專用/<房主工具>.zip`、`安裝說明.md`（內容、安裝、開任務、任務流程、已知問題、崩潰回報方式）。
- 壓縮用 Python `zipfile`（檔名用 `/`、中文檔名帶 UTF-8 旗標）；PowerShell 5.1 的 Compress-Archive 會寫反斜線。

## 7. 上傳 GitHub 前

- 掃個人資料：Windows 使用者名稱路徑、暫存資料夾路徑、帳號、信箱。腳本裡曾經寫進含使用者名稱的路徑；mod 原始碼裡的開發者路徑也要改成相對路徑。
- 不上傳遊戲資料轉出來的東西：資源包、記憶體映像、資源索引、遊戲文字、解密設定、DLL。寫清楚怎麼重建。
- 專案資料夾不是 git 庫時，從暫存副本 clone、複製改過的檔案進去再推；推送遇到 TLS 錯誤就重試。
- 交接文件（HANDOFF）跟著更新：現況、執行邏輯、重要位址、已知問題。
