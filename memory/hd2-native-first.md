---
name: hd2-native-first
description: "User wants ported missions to run on the game's own logic; load-time data writes are acceptable, mod-forced opening/advancing and template edits are not; original assets over substitutes"
metadata:
  node_type: memory
  type: feedback
  modified: 2026-12-04T06:34:37.338Z
---

Prefer the game's own logic. Fix by data, not by forcing.
Order of preference:
1. The game's data as it is.
2. A one-time load-time data write (objective data, stratagem settings).
3. A single call to a game function.
4. Own logic.

- 2026-12-03 the user said 「不要mod介入 原生的任務系統」. They wanted the data to be native, not written at load. They accepted load-time writes once shown that HellForge cannot patch generated_entities.
- They said not to rewrite template 6's mission list. Missions are opened by mission id with host-ops-test.
- When the native vessel link could not be fixed, they chose 「Keep it native」 over v1.1's forced advance. Then they picked the data change: Deploy reduced to one step. That worked in 1.2.5 (v1.3).
- For particles and models, they want the original 2024 asset converted, not the "closest current" substitute.
- They asked for analysis before changes (「先分析」). Present options with costs and let them choose.

**Why:** forced opening fought the game's own open/close logic and crashed (1.0.4). The user values a port that behaves like the original.
**How to apply:** when an objective stalls, find the broken native step first (see [[darkfluid-port-state]]). Offer data-level fixes. Only propose mod forcing as a named alternative.
