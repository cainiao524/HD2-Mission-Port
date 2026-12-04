---
name: darkfluid-port-state
description: "Current state of the Dark Fluid #93 / Deactivate TCS #92 port (v1.3, mod 1.3.0, confirmed working 2026-12-03), what the mod does, open items, where things are"
metadata:
  node_type: memory
  type: project
  modified: 2026-12-04T06:34:44.357Z
---

State as of 2026-12-04: v1.3 (mod local.darkfluid-port 1.3.0 = the 1.2.5 code) was played through by the user. Deploy Dark Fluid completes at the third payload-site drill, and extraction opens.

What the mod does at load (the only gameplay data changes):
- Payload Site 0f19 objective +0xA85 start_inactive: 1 -> 0. Switches are now 0 0 1.
- Deploy ba58 stage 1 type: 6 -> 0. Deploy now has one step.
- It opens and advances no objective. Template 6 is untouched. Mission #93's payload slot stays class 0.
- The TCS objectives are still opened by the mod at mission start (1.0.19). This is the one remaining forced step.

Why Deploy needed the change:
- Extraction needs every class-0 objective in state 2.
- Deploy's second advance came from the vessel's dynamic link.
- In the current game, stratagem 29 has drop requirement 0, and the drop tag (field hash 0xF1D8B86F) is never written. Its writer was not found.

Open / set aside:
- The Deploy marker stays put (cosmetic).
- D11 eggs don't break visually.
- 3 destructibles exist only in 2024 data.
- Dark Fluid Wwise bank not ported.
- Mid-join crash seen once.
- Multiplayer not fully tested.

Where:
- Source: darkfluid/darkfluid-port.
- Builds: darkfluid/generated/build-*.
- Test pack: darkfluid/dist/DarkFluid-v1.3.zip (resources same as v1.1, host-ops-test test25).
- Repo: [[darkfluid-github-backup]].
- Full chronological research log: [[darkfluid-mission-trigger]].
- Rules: [[hd2-port-rules]], [[hd2-native-first]].
- Workflow skill: hd2-mission-port (repo cainiao524/HD2-Mission-Port).
