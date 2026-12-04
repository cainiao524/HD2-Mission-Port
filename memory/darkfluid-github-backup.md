---
name: darkfluid-github-backup
description: Dark Fluid port repo cainiao524/HD2-DarkFluid-Port (PRIVATE since 2026-11-30); what is excluded and how it was staged
metadata:
  type: reference
---

Created 2026-11-27 at the user's request ("傳到github留個備份"): https://github.com/cainiao524/HD2-DarkFluid-Port, made PUBLIC 2026-11-27 at the user's request for collaborators, branch main, first commit at mod 0.8.2.
Contents: darkfluid-port, darkfluid-probe, mission-groups, old-build, analysis scripts and .md files, compat-test/compat-report.json, docs/research-log.md (a copy of [[darkfluid-mission-trigger]]).
Excluded: game binaries and game-derived data (analysis/image, index_25480438.json, strings-25480438, *.patch_*, decrypted .dl_bin, DLLs).
It was staged from a scratchpad copy, not the project folder (the project folder is not a git repo). To update it, clone it, copy the changed files in, and push.
docs/HANDOFF.md is the collaborator handoff; keep it current when pushing updates.
- 2026-11-29 發布 v1.0（mod 1.0.14）：tag v1.0、Release https://github.com/cainiao524/HD2-DarkFluid-Port/releases/tag/v1.0（不含資源包）。給朋友的完整包在 darkfluid/dist/DarkFluid-v1.0.zip（含 zz.darkfluid-resources 和房主用的 host-ops-test zip）。背包點與副地形確定為廢案。
- 2026-11-30 發布 v1.1（mod 1.1.0，commit 2947dc2）：tag v1.1、Release https://github.com/cainiao524/HD2-DarkFluid-Port/releases/tag/v1.1（不含資源包）。同日依使用者要求把庫改成**私人**（gh repo edit --visibility private）。給朋友的完整包在 darkfluid/dist/DarkFluid-v1.1.zip。上傳前要檢查 Windows 使用者名稱路徑（convert_particles.py 曾帶 scratchpad 路徑）。
- 2026-12-03 發布 v1.3（mod 1.3.0 = 1.2.5 code，commit 3bd1db9）：tag v1.3、Release https://github.com/cainiao524/HD2-DarkFluid-Port/releases/tag/v1.3（不含資源包）。HANDOFF 第 0/3/8 節改成原生邏輯版本，INSTALL 換成 v1.3 安裝說明。測試包在 darkfluid/dist/DarkFluid-v1.3.zip（資源包同 v1.1，房主 host-ops-test test25）。mod 的 EXE_DUMP 開發者路徑已改成相對路徑。
