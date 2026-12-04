---
name: host-custom-operations-ref
description: "Existing host-only HellForge mod local.host-custom-operations 0.2.0 (<HD2>\\...\\mods\\mod-0.2.0.zip): verified war-board addresses for build 25480438"
metadata:
  node_type: memory
  type: reference
  modified: 2026-11-24T10:37:14.080Z
---

`<HD2>\HellForge\mods\mod-0.2.0.zip` = local.host-custom-operations「自定义星球与行动」0.2.0 (HellForge 0.4.0-beta, SDK 16, coop per-player, F11 Win32 menu; src/operations.c, menu.c, catalog_data.c from tools/build_catalog.py). Treat it as the base for host-only planet/operation work.

Mechanism (game.dll, build 25480438, each checked with code_matches): hooks RefreshBoard 0x12D58E0 (copies the live war at the board's start into its campaign snapshot at board+0x101438, then builds operations). Board = [game+0x347CEE8]. Before calling the original it writes, and right after restores: world row (stride 0x130) +0x46044 faction, +0x46050 enabled, +0x460E8 effects u32[32], +0x46168 count; campaign rows board+0x7004C (20 B {id,count,planet,kind,race}, count at +0x7284C, max 512; adds {900000+planet,1,planet,0,1}); regions board+0x6C048 (32 B, count +0x70048). Planet definitions stride 0x118, settingsHash +0x18, count +0x23014. Native operations board+0xF7280 (110 x 92 B: +12 seed, +16 planet u16, +32 difficulty, +52 active, +56 template index into game+0x32FEF10). Active op board+0x78E88. SelectOperation 0x12D1D40 (with map [game+0x3326AA0] +0x4F00 rows) picks a native candidate.
Terrain: it does NOT swap settingsHash; it opens the real planet whose native settingsHash is that biome, so joiners know it. forest_coniferous_base has no registered planet in this build → "仅资源".

Also: HellForge shares lobby packages ("Assets: the lobby's packages from the host …: 9 (version 4)", "the lobby's packages load on every machine") — packages each machine holds for its changes/mods/actions. Whether load_package counts is unverified. Related: [[war-board-sync-facts]] [[custom-mission-group-goal]]
