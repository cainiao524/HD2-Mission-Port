---
name: havoc-ct-mission-editing
description: "How the Havoc Experimental Division CT (<HD2>\\HellForge\\Havoc) edits planets, operations, modifiers and Eagle Storm — reference for host-only mission edits"
metadata:
  node_type: memory
  type: reference
  modified: 2026-11-24T11:30:40.305Z
---

`<HD2>\HellForge\Havoc\Havoc_Experimental.CT` (Cheat Engine table, 10 MB; main scripts obfuscated with decodeFunction; Havoc Hub.exe needs kernel protections off — read the CT only, never run it). Dropdown lists in `Havoc\files\dropdowns\*.txt`, some "generated from MissionTableEditor.CT — Mission Data Editor" (that CT is not on disk).

- Planet → "OnHover Planet Hash": u32 at symbol planetID+0 = settingsHash of the planet hovered on the galactic map; dropdown includes template hashes not on the map: Magma World 4125730959, Hive World 2442303658, Hive World Testing 1413440747 (coniferous template in the reference catalog: 2100206204 planet_forest_coniferous_base). User reports public unmodded joiners join fine after such a swap.
- Operation Editor (game 01.400.002): operationPTR+0 = operation type = template index 0–24 (names in operation_types.txt: 5 SAFEGUARD VITAL E-711, 6 ACTIVATE TCS+, 7 PROVING GROUND, 12 COMMANDO, 13 LIBERATE MEGAFACTORY, 14 LIBERATE CYBERSTAN, 19 QUELL EXOSTORM, 20 AVERT VOID, 21 DISRUPT VOID, 22 CITY VOID, 23/24 INVESTIGATE VOID PLANET…); seed at −0x2C; active modifier count at +0xC (script lifts the hardcoded limit of 2 to 12); modifiers are u32 hashes (Gunship Patrols 4143034567, AA Defenses 2691200577, Spore Cloud Pockets 1839506998, Atmospheric Spores 285336156, Roving Shriekers 2225788134, Leviathan Blockade 2838432079, Civilians 1529422759, Civilians & SEAF 119843639, SEAF 496036464, Poor Intel 3615409424, Orbital Fluctuations 3464426298, Complex Stratagem Plotting 3659060719, Atmospheric Interference 2393279206). Same layout as the reference mod's native operation rows (92 B: +12 seed, +56 template) — see [[host-custom-operations-ref]].
- Mission table region flag (mission_region_flag.txt): 1 Normal, 2 Colonies, 3 Cities, 4 Hive World, 5 Factory World. game_mode: 1 Normal … 6 Blitz, 7 Gloom Expedition, 8 Commando.
- Eagle Storm Editor (game 01.800.000): record at eagleStormAddr: +0x44 entity hash 9717601978335302972 "DSS Eagle Storm", +0x74/+0x78 lifetime, +0x7C/+0x80 spawn cooldown, +0x84 radius, eagle type (eagle_storm_type.txt). Tunes a storm; does not show how to trigger one.
- Enemy roster rows: +0x58 subfaction hash (spawn table, not planet effects).
