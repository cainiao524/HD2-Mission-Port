---
name: hd2-port-rules
description: "Hard rules the user set for HD2/HellForge mod work: no game-file edits, install only with the game closed, ask before re-enabling removed mods, privacy and upload limits"
metadata:
  node_type: memory
  type: feedback
  modified: 2026-12-04T06:34:31.077Z
---

- Never modify the game's own files. Use HellForge only: a mod DLL and `<bundle>.patch_<n>` resource patches.
- Install or build-install only when the game is closed. Check with tasklist first.
- Ask before reinstalling or re-enabling mods the user removed or disabled.
- The user does Steam logins (DepotDownloader etc.) themselves.
- Do not change system security settings.
- Keep personal info (email, Steam account, Windows username paths) out of repos and packages.
- Do not upload game-derived resources (resource patches, memory images, decrypted settings, indexes, DLLs) unless asked.

**Why:** the user stated these repeatedly across the Dark Fluid port (2026-11). HellForge hardlinks mod files into the game data, so editing in place also changes the game copy.
**How to apply:** check these before every install, upload or package step. See [[hd2-native-first]] for how to choose fixes, and the hd2-mission-port skill for the full workflow.
