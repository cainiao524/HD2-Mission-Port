---
name: custom-mission-tools-survey
description: How existing HD2 custom mission/planet tools handle joiners (2026-11-24 survey) — which ones let unmodded joiners in
metadata:
  node_type: memory
  type: project
  modified: 2026-11-24T10:50:37.791Z
---

Survey 2026-11-24 for the goal「客機免 mod 加入自定義任務」:

- MDBE (mostlycloudy.mdbe, "Mission/Difficulty/Biome Editor", F9; only mdbe.dll on disk at temp\mod-builds, no source): edits the 162-row mission table (objective drafts), difficulty rows and planet biome records locally. Co-op: "the host's copy is authoritative"; shares planet settings through HellForge's host stats sync (host-mod-stats.json / "sandbox stats sync") or a clipboard recipe; joiner-side MDBE applies them ("share: applied the host's planet %d settings"). Joiners need MDBE.
- local.host-custom-operations 0.2.0 (mods\mod-0.2.0.zip, F11): host-only war-board edits during the board refresh (see [[host-custom-operations-ref]]). Its README says multiplayer (pre-launch join, mid-mission join, reconnect) is still untested.
- skyeshade.hell-forge difficulty and aht.eight-player-expansion 8PM (includes CowboyBingus Complex Operations): shared mods, friends need them.
- HD2Runtime docs/asset-loading.md §Multiplayer: loading is local; clients without the mod see what their own game resolves and may miss assets of host-authoritative objects.
- CampaignLab, hd2-proxy-toolkit, hd2-network-proxy: rewrite the war HTTP response on the proxy machine only; per [[war-board-sync-facts]] effect ids follow the host's board, definitions don't.

Conclusion: only "choose among vanilla things every HellForge install already has" works for unmodded joiners — vanilla planets, vanilla operation rows (id + seed), effect ids in HellForge's 24-id table, native regions. Editing mission/objective/biome tables needs the mod on every machine.
