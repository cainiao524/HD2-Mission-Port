---
name: darkfluid-mission-trigger
description: "Chronological research log of the Dark Fluid / TCS port (2026-11-26 to 12-03): every version tested, findings, addresses; current state lives in darkfluid-port-state"
metadata:
  node_type: memory
  type: project
  modified: 2026-11-26T08:03:03.070Z
---

Checked 2026-11-26 from analysis/image/game-25480438.bin:
- Mission row 93 DEPLOY DARK FLUID (id 3858764807): enabled, faction 2, difficulty 1–11, kind (+0x34) = 3, region [1] normal. The other kind-3 bug missions are 90, 91 (ACTIVATE TCS+ STATION, live), 92 and 71.
- Template quotas at +0x178 are 16-byte entries {kind, min, max, f32 weight}, with the count at +0x208. Selector 0x11e5100 first draws a kind from these quotas, then takes only the template-list missions of that kind.
- Only templates 6 (bug ACTIVATE TCS+, 1536944888: {3,1,1,1.0}), 17 and 22 (illuminate) have a kind-3 quota. Template 6's list has only one kind-3 mission, row 91.
- Picker 0x11e6340 takes the minimum per-mission usage count among candidates (least-used first). Adding 93 next to 91 therefore gives roughly alternating picks, not a guarantee.
- So darkfluid-port 0.3.1 OfferMission (append to bug templates with 5 or more entries) does nothing: those templates have no kind-3 quota. The offer must target template 6, ideally replacing 91 with 93.
- To get a planet on template 6, use local.host-ops-test (the F11 template override works since test6). Another path is its 自定義任務 slot = #93 (selector hook; untested).

On 2026-11-26 local.darkfluid-port, zz.darkfluid-resources and local.host-ops-test folders were all gone from HellForge\mods (ids remain in the disabled list), probably from the 0.4 repair.

Related: [[custom-mission-group-goal]] [[host-custom-operations-ref]]

2026-11-26 deleted templates: template rows hold name/briefing/summary string ids at +0x24/+0x28/+0x2c. The current strings still have three name+summary pairs that nothing in game.dll references (searched at any alignment). These are three deleted bug templates:
- ACTIVATE TERMINID CONTROL SYSTEM 2575685330 / "The TCS is ready…" 1880335159
- DEACTIVATE TERMINID CONTROL SYSTEM 270478576 / "The Terminids are mutating…" 691698893
- DEPLOY DARK FLUID 2401299203 / "Inject Dark Fluid beneath the Supercolony's crust…" 3795917234

Template 6 ACTIVATE TCS+ is a later, different operation ("newfound world" briefing).

The 2024 helldivers2.exe is WinLicense-packed and the 2024 data has no mission/template tables, so the original quotas and lists are not readable.

Shrieker waves: the DF stamps only hold bug_spawner markers and bug_tcs_spawner_marker. Objective ids 26/27 still sit in about 12 per-objective-type tables near game.dll 0x2135f00–0x215ab90, so the type code paths likely remain. The SDK has no enemy-spawn call, only difficulty budgets (encounter_points, spawner_cooldown) and HF_ON_SPAWN.

2026-11-26 full checklist: analysis/FULL-PORT-CHECKLIST.md.
- Present now: objective entities ba58a766… (backpack), 0f19b7b6… (payload), drill delivery b1275524…, backpack unit 07327065…, and the Deactivate TCS entities 4bac90c3… and 178183c8…. Source: HellForge live stats-values.tsv plus the Darctor 1.007.100 map.
- Meridia's supercolony terrain still exists: settingsHash 215016124, forest_primordial_base_bug. Meridia itself is a black hole in the war, so use the host-ops-test terrain swap.
- Unknown: whether the supercolony region counts as region type 1, which #93 requires.
- The 2024 objective definitions come from shalzuth 5a2e4b30a2 ObjectiveComponentData. Its location_groups dump is empty, so the original stamp registrations are not available.

2026-11-26 (late): the user moved testing to HellForge 0.5.0-beta at <HD2>\HellForgev5 (SDK 20, same build 25480438; SDK-16 mods load). Installed and enabled there: local.darkfluid-port 0.4.0 (built), pack.zz-darkfluid-resources, and local.host-ops-test test21 (already present). They are also installed in 0.4 at <HD2>\HellForge. 0.4.0 swaps the mapping (DF1/DF2 → payload objective 27, backpack stamp → objective 26), offers only after all 3 stamps, and rewrites template 6's kind-3 slot plus name/summary texts.

2026-11-26 0.4.0 run (HellForge v5): the memory search failed and nothing was written. The user forced missions 92/93 with host-ops-test; they deployed fine but spawned no objectives and did not crash.
Live findings:
- Stamp/objective entries sit at 8-mod-16 addresses; 0.4's `% 16 == 0` check skipped them.
- No pointer to their bucket base exists while on the ship.
- GenerateMissionStampList (0xF8E530): r8 = pass; container = [pass+0x38]; +0x18 buckets (0x40 each), +0x20 u32 count, +0x48 empty key; slot = key % count, linear probe (0xF8E700); key at bucket +0x20; type bytes at +0..+0x1F. rcx: [rcx] set array, [[rcx+8]] set count, [rcx+0x20] objective list.
- The stamp/package entries {key, pkg} (~1561 pairs in one block) fit no key % n or power-of-two scheme.
User rejected taking over vanilla stamps ("不想要改原有模型").
0.5.0 (built in v5, untested): appends location items to drill_01's group; hf->load_package loads the 3 stamp packages; hf->hook on 0xF8E530 inserts the stamp/objective entries into [pass+0x38] before each generation; offers template 6 once everything is ready.

2026-11-26 later findings (v5 runs):
- Live stamp/objective container: +0x18 buckets, +0x20 = 0x8000, +0x48 empty marker = ~0, but free buckets hold key 0. Entries sit at (2*key) % 32768 (probe ≤2). The game's lookup from key % N walks to the key, so an entry in any free bucket is found.
- A package id is a bundle name in this engine. RequestPackages on the 2024 stamp package ids crashed with "Incorrect version found when loading bundle 'fb04…'", Fatal 0x42554E444C45 ("BUNDLE").
- Mods may ship only <bundle>.patch_<n> files, and hf->load_package refuses uncatalogued ids.
- Fix (built): request the 27 current bundles covering the 672 shared resources the stamps list (greedy cover from index_25480438). Our converted resources sit in the boot-bundle patch.

2026-11-26 diagnostics (v5):
- With the hook, the DF generation's stamp list has objective 258ae161 with 1 candidate (backpack stamp) and 89ee71a8 with 2 (DF1/DF2), but nothing was placed and no stamp package loaded.
- Cause (likely): mission row +0x38 = map generation preset, written into the level seed. Kind-3 missions (14, 71, 90–93, 128, 144) share 0x9510800888744760, a small ~250 m map. Terminid standard missions use 0x68C82F6B46E7F5DB (bots 0x0B2BBB282AC9BFDA, Illuminate 0x003621037EC6FFEE).
- Pending fix (written, not built): OfferMission sets #93's +0x38 to the bug standard preset and keeps kind 3.

2026-11-26 0.5.1–0.5.3:
- drill_01-cloned items were never offered on the kind-3 map. With TCS+ station items as the template (stamp e5507fb92bd845a6, set f28cfc63, group bd7c08ab, radius 186.5), both objectives get placed: GenerateObjectiveLocations places 0→2. Then SpreadLocations runs twice and the level regenerates forever: two big stamps don't fit the small map.
- Payload "most 3" = 3 drill points inside one stamp; the mission places 1 backpack stamp + 1 payload stamp.
- The user first rejected map-type changes, then chose "Switch this mission only". 0.5.3 sets mission #93's +0x38 to bug standard and keeps the TCS template; untested.
- The stamp→package data (key, pkg pairs) is a serialized blob (header 3,1 … deadbee7), not an insertable table.

2026-11-26 0.5.4/0.5.5:
- The ICBM template (radius 49.7) still looped. Keeping the template's 49.7 m radius (0.5.5 test) made the map generate with objectives visible, so the 143–187 m radii break SpreadLocations.
- Starting the mission then crashed at game.dll+0xFDA6E7 (fn 0xFDA650): a 4096-entry {id, unit handle} queue at mgr+0xF2AEF8. For each unit it reads unit script data key 0x21FE2A86 ("entity" path string) through [EngineApi+0xB8], hashes it (0xAAFF30) and calls SpawnEntity 0xFDC140. A null pointer for unit 0x400847 crashed it.
- Ported units 935c9d42/9d9f490f/f3f34d92/07327065 carry 2024 entity paths (bug_tcs_03_thumper/_bridge/_backpack, bug_darkfluid_backpack); all exist in the current game. Their converted bytes match old.
- Hypothesis: boot-bundle patch units never get script data registered. The pack was moved from 9ba626afa44a3aa3.patch_0 to d87885c7eaace597.patch_0, one of the 27 bundles requested at runtime; untested.
- Level converter: 424/801 shared levels exact; most size diffs are content edits. Unit converter: 267/400 exact.

2026-11-26 0.5.8 in-game result: the mission enters and the DF tower spawns, but the ground under it is purple and invisible walls don't match the models. The entity-string guard (patch at 0xFDA6DA → stub) skipped 17–87 null-entity units; they aren't spawned through World.spawn_unit.
- D10/11 cannot enter: the ICBM template level word +0x60 = 0x3FE (levels 1–9). 0.5.9 sets it to 0xFFFE.
- Om entry +0x28/+0x2C and +0x38/+0x3C are per-stamp record ranges sized with the stamp (drill 3/5, ICBM 122/17, TCS 991/252), likely ground cells/paint/blockers. The copied ICBM ranges probably cause the purple paint and invisible walls; 0.5.9 zeroes them (untested).
- Material conversion (version byte swap) is exact for only 154/600 shared materials; 419 changed size, so the 10 ported materials may be wrong too.

2026-11-26 settings port (user chose option A = patch the resource):
- Stamp generation settings = boot bundle 9ba626afa44a3aa3, type b8fd4d2cede20ed7, name 8105986402e7f076.
- Layout: S0 records (2024 0x34 → now 0x44); S1 stamp→types table (0x40, slot (2k)%n); S2 (0x38); S3 (0x10); S4 u64 list; S5 u64 names. Om +0x28/+0x2C index S0, +0x38/+0x3C index S5.
- In the 2024 data, DF1/DF2/PACK each list both old types [27,26]; old 26 = Deploy DF (entity ba58…), 27 = Payload (entity 0f19…).
- Record conversion: pad 16 zero bytes; +0x2C map 1→3, 2→4, 3→5, 6→11, 15→17, 12→14 (guess); flag-8 records' +4 map 26→28, 27→29.
- Tool: analysis/port_lgs.py writes darkfluid/generated/darkfluid-settings/9ba626afa44a3aa3.patch_0, installed into mods/zz.darkfluid-resources in v5.
- hash_lookup 7056bc19c69f0f07 (stamp→pkg) also holds the DF entries, but its format changed and was left alone.
- Location items are not in any data resource (compiled), so the mod still adds them (ICBM template, radius 49.7, levels 0xFFFE).
- 0.6.0 no longer writes om entries (logs them from the patch). Untested.
- Full scan of 2024 non-art resources: nothing else references DF; no separate objective scripts or configs.

2026-11-27 full analysis: analysis/FULL-MISSION-ANALYSIS.md.
- The 2024 settings blob has 11 stamps for missions 92/93 (old types 24 deactivate, 25 eggs, 26 deploy, 27 payload).
- Five have levels: DF1, DF2, PACK, TCS-A 465af3d3, TCS-B 004f0e2f.
- Six are record-only (no level, no package): adab38f5, d0a2ca99, ba1d0dda, 74606ed3 (payload-only), 80aca473 (deploy-only), a04d0a19 (TCS).
- With only the 3 dual-use stamps ported, the payload objective landed on the PACK stamp: 4 backpacks, no payload entity, so no drill.
- Set-1 grant of stratagem 64 did not show in the loadout; objective stratagems seem to be the only path.
- Meridia setup forest_primordial_base_bug is Meridia-only; its utility_primordial_day, minimap_primordial packages and 4 rocks plus 15 speedtrees were deleted → purple ground.
- Next step (user wants a 1:1 port): add all 11 stamps to port_lgs.py, give items their 2024 circles, port the TCS stamps.

2026-11-27 0.7.0 (built, untested):
- port_lgs.py now merges all 11 mission stamps; type map 24→26, 25→27, 26→28, 27→29; +0x2C map adds 10→12, 13→15, 20→22.
- The mod places items with their own 2024 circles for all 11, from the kPorted table generated from analysis/stamps-11-20240601.json.
- GrantDrill is turned off.
- The record-only stamps have no level resource, so a crash on load is possible; watch for that.

2026-11-27 0.7.1–0.7.3 results:
- Set-1 grant does work: the 0.7.3 log shows stratagem 64 in player 0's loadout and its mission copy (PlayerHistory record +0x38 / +0xA28, slots +0x188, count +0x788). 0x6AE35D has no HellForge jump in this session. Whether the HUD showed it was not yet confirmed.
- The payload objective entity 0f19 and the deploy entity ba58 do spawn (4–5 and 2 per mission). The stamps' payload slots work.
- The user says 2024 difficulty 9 had 1 Deploy + 3 Payload sites. The drill stratagem is "地殼鑽頭 / TECTONIC DRILL" (string 3177142887), used at the payload sites (crust fissures). Likely cause of the D7+ generation loop: only DF1/DF2/PACK can take payload objectives. The 4 record-only payload stamps (adab, d0a2, ba1d, 7460) are probably the real extra payload sites. Their "?" in 0.7.0 is a missing unit to find.
- Purple ground is NOT from Meridia's deleted utility_primordial_day: nothing in the current game references its 8 missing materials or 12 missing textures. Key ffd46e6b… in the 2024 stamp settings is a utility stamp (S1 key), not ours. The purple sits at the ported stamps, so suspect the stamp levels' ground paint and the converted materials.

2026-11-27 0.8.0–0.8.2:
- data/game/*.dl_bin are encrypted. The engine reader decrypts them: [[game+0x3326308]+0x170], +8 read(name,&size), +0x20 free. 0.8.0 hooked KernelBase CreateFileW to swap in the 2024 file. The decrypted 2024 files are in <HD2>\A\0\hd2_old\20240601\dec\, the current ones in dec\current\.
- The 2024 location_groups registered only DF1, DF2, PACK, TCS-A and TCS-B, all in the ICBM's group (62 entries). The record-only stamps were never placed in 2024.
- Field map, 2024 file → current file, checked on 341 common stamps (memory = current file + 8):
  - 0x54 → 0x58 level (0x1FE → 0x3FE)
  - 0x8C → 0xE0 (0x07ff000f → 0x10f)
  - 0xB0 → 0x108 category
  - 0xC4 → 0x130
  - 0xD4 → 0x140 spacing
  - 0xE0 → 0x154 (top byte renumbered above 5)
  - 0xE4 → 0x158 (0x70 → 0x430, 0x74 → 0x434, 0x7c → 0x43c)
- 2024 values for DF1/DF2: category 4, C4 18, spacing 200 (TCS 24), E0 0x060000ff (PACK/TCS 0x050000ff), E4 0x74 (PACK 0x7c), second list (+0xA0 → mem +0x100) null except PACK.
- 0.8.2 writes these values into the items.

2026-11-27 0.8.3 (purple-ground lead):
- Ruled out: the stamp levels' own terrain materials (children of terrain_parent_material) convert byte-exact. Ruled out: the region settings (no references).
- Shape record = stamp_settings entry of 0xE0 at the key; in memory it starts at key+8 (h).
  - h+0x00 circles, h+0x50 proxies, h+0x60 u32 1.
  - h+0x68 sub-level list: a level hash, then a pointer and a count. It is NOT "rotation types".
  - h+0x80..+0xCF five more lists; h+0xD0 u32.
- 2024 DF1/DF2/PACK: sub-level list empty, the five lists empty, D0 = 0. 186 current stamps look exactly like this.
- The ICBM's record lists its level b96fe7bf… ×1, so every DF site also placed an ICBM level whose packages the mission doesn't load. That is the suspected purple. MakeShape also copied only 0x80 bytes, so circles overwrote h+0x80..+0xD7.
- 0.8.3 copies the full 0xD8, empties the sub-level list, the 5 lists and D0, and keeps +0x60. Untested. The 0.6.2 failure came from also zeroing +0x60.

2026-11-27 generation failure and 1.001.104:
- 1.001.104 = depot 553853 manifest 5472097634894368342 (2024-10-15), the last build with Meridia missions. Download list old-build/stage-1001104-settings.txt. Files in hd2_old\1001104. Decrypted dl_bins in 1001104\dec (decryption by mod 0.9.0).
- Its location_groups use the 2024 layout and hold the same DF/TCS values as 2024. Only E4 differs: 0xB4 (PACK 0xBC), which maps to the current 0x434 / 0x43C. Level 0x1FE maps to 0x3FE. Values in E0's top byte are renumbered: 7→8 between 1.001.104 and now; 6 is unverified.
- The generation failure point: SpreadLocations (op 0x8B) sets the abort flag gen+0x19B0EA on its first call of each generation. The restart counter lg+0xF954 is incremented by 0xF285B0, which SpreadLocations does not use.
- Subregion clearance check 0xF2BA70:
  - If an item's type is not in the subregion's allowed list (+0x210, 4 bytes), it requires distance ≥ item +0x148 plus the subregion size (0xF2B910).
  - Suspect: the standard map doesn't admit the DF type 6. 0.9.1 tests E0 = 0xFF (no type).
- Another editor changed the source at 18:57 (CRLF files): DF clearance (+0x148) = template's 0, TCS 24, plus failure-flag logging in SpreadDetour. D7 still failed with that.
- Mission rows 91, 92 and 93 in the current game.dll (table 0x3773420, 0x380 per row): all kind 3 with the small map preset 0x9510800888744760, with no time field in the row. #93's objectives are 258ae161 and 89ee71a8. The user says the 2024 Dark Fluid mission was a 15-minute short mission. Both old game.dll files (2024-06, 1.001.104) are WinLicense-packed, so their rows are unreadable. DarkFluid Launcher is only an API proxy; its mitm config holds no mission data.
- 0.9.2: no longer overrides #93's preset (the mission is back on its small map). It restores the 2024/1.001.104 type byte (6, or 5 for PACK/TCS) and the clearance (DF 200, TCS 24). Untested.
- The user confirmed the 2024 mission was 40 minutes (wiki: 40 min, D1–9, 3 payload sites to extract). 0.9.2 on the small map generated at no difficulty, so 0.9.3 is back on the bug standard preset.
- analysis/typelib.py parses filediver's dl_library.dl_typelib. Member names are stripped, but member types remain. The memory location item is LocationStampInfo (0x1C8):
  - +0x00 StampInfo (0x68; level word at +0x60); +0xC0 MissionLocationTag[]; +0xD8 radius; +0xE8 StampRaceAffiliation.
  - +0xF0 LevelGenerationRegionType[]; +0x100 u32[]; +0x110 u8.
  - +0x134/+0x138 SubRegionType: 18 = SubRegionType_Bugs in the 2024 DF values.
  - +0x148 f32 clearance; +0x15F GuardForceType (the "type byte" 6/5); +0x160 bitfield; +0x198 LocationFlag[].
- 0.9.3 tests +0x138 = 0 (no Bugs subregion requirement). Untested.
- Mission row objective slots: {id, f32 weight, u32, class, min, max} from +0x40, 0x18 each, 32 slots. Class 0 = main, 1 = step of the main (uses the main's stamp slots, e.g. HALT CYBORG PRODUCTION), 2 = side, 3 = POI. #93 has deploy class 0 1..1 and payload class 0 1..1, so two stamps get placed and all their slots spawn (2 deploy, 6 payload). 0.9.4 sets payload to class 1, 3..3. Untested; 2024 values unreadable, inferred.
- MissionLocationTag of the DF/TCS stamps = 1, the same as the ICBM's. PACK's u32 list (+0x100) in 2024 = 0x0F513B12, unique to PACK; we still copy the ICBM's 0x7E69366D (to fix). analysis/location_groups.py reads registrations (per-instance DL base).
- 0.9.4 test: class 1 with min 3 made the generator place a stamp per payload instance (4 placements, spread failed at every difficulty). So steps also take their own stamp in this build.
- A placed DF site spawns all its objective slots regardless of assignment (1 deploy + 3 payload from DF1/DF2). 0.9.5: payload slot 0..0 and no PACK item, so the mission places one DF1/DF2 site for deploy and gets 3 payload sites from its slots. Untested.
- Location item +0x100 u32 list = satellite group ids (generated_satellite_groups.dl_bin, LevelGenerationSatelliteGroup {id, LevelGenerationSatellite[]}: small stamps placed around a location). PACK's 0x0F513B12 has 2 satellites, 073296d844f046fc and 95c30b4f7a6eb097, both still levels now (bundles d87ceb3e…, 8a895f6d…). The ICBM's 0x7E69366D has 26 ICBM satellites, a possible purple source if PACK keeps it.
- 0.9.5 test: a single objective (Deploy DF, candidates DF1/DF2), only 2 locations (site + extraction). Spread still failed every generation at D1. The DF clearance 200 (+0x148) plus subregion size can't be met on the standard map. 0.8.9 (clearance 0) entered at D1. 0.9.6: single site + subregion 0 + DF clearance 0. Untested.
- No conflict with the new-game supercolony. region_primordial_bug / planet_primordial_base_bug are referenced only by Meridia (planet_data #67) and its setup in both builds. The new Terminid home worlds use region_bug_home (HiveLord/HiveMind components). The mod edits no planet or region data.
- 0.9.6 (clearance 0) still failed with 2 locations (the site + the map's extraction). The user's point: DF1/DF2 hold their own landing zone, a kind-5 record with entity 7d8876ea, plus the bridge f62ebb07 (the wiki's extraction "islands"). 107 current stamps hold such an LZ record, including the TCS+ station (kind 3, small map); no registration field marks it. Hypothesis: the kind-3 small preset's pass list expects the stamp's LZ, while the standard preset adds its own extraction, which conflicts. 0.9.7: #93 back on its own small map, one DF site, clearance 0, subregion 0. Untested.
- 0.9.7 result (small kind-3 map, one DF site, clearance 0):
  - D1 entered: ~40-min timer, one DEPLOY DARK FLUID on the HUD, spawns 0f19 ×3 + ba58 ×1. Payload sites probably appear once the vessel is carried.
  - D9 generated fine but crashed at mission start in helldivers2.exe+0x32F6CE, on null rax. Stack: SpawnEntity (game.dll 0xFDC2B6) → 0x843A39 → 0x581A50 → 0x5D1549 → 0x5D5897 → 0x5D2D2F → 0x5D22DF, which calls [[EngineApi+0x168]+0x50] with a null object, while setting up the 3rd objective entity.
  - 0.9.8 tests DF1 only (skips DF2's item). Built; not installed because the game was running.
- Payload Site (0f19) component data (shalzuth): start_inactive 1, hide_from_ui_if_inactive 1, count_linked_steps 1; stage 0 "Insert Vessel into Drill" (drill drop ≤12 m), stage 1 "Defend Drill". Deploy (ba58) stages 0/1 "Transport Vessel to Payload Site" (vessel drop, 12 uses, ≤150 m). The backpack 0732 has ObjectiveDynamicLink (stratagem, auto_link).
- With the payload slot at 0..0 (0.9.5–0.9.7), the payload sites spawned but stayed inactive and hidden, with no drill (user confirmed in game).
- Live missions: a type that no stamp lists is not placed (LAUNCH ICBM's main, type 118, has 0 stamps); its objectives come from slots of the stamps that are placed.
- 0.9.9: DF1/DF2 om types rewritten at runtime to [28] only; payload slot class 1, 3..3; DF1 only (crash test). Untested.
- 0.9.9 result:
  - D1 and D9 both generate. One DF site is placed; the payload objectives have 0 candidate stamps and are not placed.
  - Spawns: 0f19 ×3 + ba58 ×1. ObjectiveManager has 4 instances; the instance u64 is the entity hash (0f19… ×3, ba58…).
  - The payload sites stay inactive and never show on the HUD, even with the vessel carried to the site (user).
  - D9 still crashes with DF1 alone, so the crash is difficulty-related, not DF2.
- D9 crash path: 0x5D2BB0 walks the level tree recursively through EngineApi domain +0x50 (+0x48/+0x50 sub-levels, +0x58/+0x60 units) and passes each unit to 0x5D2CE0 → 0x5D22B0 → engine. One unit comes back NULL at D9 (likely removed at that difficulty; the +0x2C guesses 12→14 and 13→15 are suspects).
- 1.0.0: hooks 0x5D2CE0 to skip NULL units (logged), and logs objective instance record changes.
- 1.0.1: the NULL-unit guard never fired, so units are not NULL. The engine fn helldivers2.exe+0x32F6A0 (bytes from the crash dump's MemoryList) does `mov ecx,edx; call exe+0x9D8C0`, then uses the result without a check. Its 2nd arg is 0x5D2CE0's 2nd arg (an id). At D9 the lookup returns NULL. 1.0.2 pre-checks with exe+0x9D8C0(id) in the 0x5D2CE0 detour and skips the unit (logged). Untested.
- In 1.0.1 at D1 the HUD showed Deploy Dark Fluid greyed (inactive). The vessel stratagem was listed; the payload sites never appeared even with the vessel called near the tower.
- The 1.001.104 DF resources still use the old formats (level 0xA54D49, unit v1, material 0x102). Compared with 2024-06, 2 levels, 4 units, 3 materials and 3 packages differ: port from 1.001.104. Unit converter with 1.001.104 as source: 89/196 exact, 79 size diffs (mostly content changes, CustomizationInfo absent in old).
- test_convert_unit_v5.py takes an HD2_OLD_DATA env var.
- 1.0.3 (installed, untested): via hf->component_record("ObjectiveComponentData", 0f19…), sets ObjectiveComponent (0xAD0) +0xA85 start_inactive and +0xA86 hide_from_ui_if_inactive to 0. It checks that both read 1 and the stride is 0xAD0 first.
- The 1.001.104 resource pack was rebuilt into darkfluid/generated/darkfluid-port-resources-1001104 (62 resources; build_port_resources.py now takes --old/--cur/--header). NOT installed.
- port_lgs.py fails on the 1.001.104 settings: the S0 record size is not 0x34 (layout parsed to 0x707fc8 of 0x9cd33c). The record size must be found before regenerating the settings patch.

## 2026-11-28：改用 1.001.104 當來源（analysis/PORT-1001104.md）
- 設定 S0 每筆 0x38（2024 0x34、現行 0x44）；+0x2C 一律 +2；目標類型 22～28 +1（部署 27→28、投放點 28→29）。2024 表的 6→11 是內容改動，不是換算。
- S0 +0x10 是印模關卡檔的物件索引，所以設定和資源包必須同一版本。
- 現行版留著 DF1/DF2 的孤兒設定（key 0x494D4CF25E7E4384、0x23D76A72526FCF1C），但沒有關卡檔也沒登記，不能直接用。
- 暗流體形狀紀錄、碰撞圓在 2024 和 1.001.104 完全相同；TCS-B 在 1.001.104 多了子關卡清單。
- 單位轉換器 89/196 完全一致；大小差異主因是現行版新增的 CustomizationInfo 屬性 0x328f2050（內容，不是格式）。
- 11/27 23:33 左右，使用者把 local.darkfluid-port 和 zz.darkfluid-resources 停用並移出 mods。1.001.104 安裝包在 darkfluid/generated/install-1001104/，要裝回去之前先問。
- codex CLI 可用 `codex exec --sandbox read-only`（Windows 沙箱跑不了 shell，它會改用 node 讀檔）。
- 2026-11-28 1.0.2/1.0.3 的 9 級防護是錯的：0x5D2CE0/0x5D22B0 的第 2 個參數是「目標索引」（[mgr+0x60]+b*0x1078），不是物件 id。它在 1 級把目標 0 的單位連同子單位整棵丟掉（日誌 20+ 次「id 0」），9 級照樣在 exe+0x32F6CE 閃退。
- 0x5D22B0 用印模設定的 S2 表（mgr+8 → +0x2CC8，key = EngineApi+0x168[+0x50](unit)）找 S0 紀錄（+0x2C60，0x44，u16 節點索引），取節點代號（api168[+0]），過濾（api18[+0x730]），交給 api18[+0x750]。1.0.4 改成掛 0x5D22B0，只在節點代號查不到物件（exe+0x9D8C0）時跳過（推測 +0x750 會把代號交給 0x32F6A0）。
- 舊版目標元件：部署 ba58 = WaitForBehavior（BehaviorId_objective_bug_tcs_03_backpack，發背包戰備 29，150 m ×12，count_linked_steps 1）；投放點 0f19 = BehaviorId_objective_bug_tcs_03_thumper，start_inactive，第 1 步 TCS03 12 m，第 2 步防守。推進靠行為；行為名稱和定義在現行 game.dll 還在（0x2177c88），邏輯是否還在未確認。
- codex 額度用完時會以 exit 1 中斷，-o 輸出是空檔。
- 2026-11-28 行為邏輯（analysis/BEHAVIOR-LOGIC.md）：現行 id 388 backpack（部署 ba58）、389 bridge、390 thumper（投放點 0f19），分派表都有專屬程式。目標狀態 [mgr+0x60]+i*0x1078+0x1018：0 啟用、1 未啟用、2/3 結束；0x4D7FC0(_, id) 啟用。部署收到 0x8ED59ACA → 發 0x0F197F6D → 投放點的單位腳本資料 0xF52812AA 是 id_01/02/03 時啟用；部署進度 +0x1A0 到 3.0 完成。1.0.3 的 component_record 對 0f19 回傳 0，從沒生效。1.0.4 用 0x4D7FC0 把所有部署／投放點目標全程開放（已安裝，未實測）。
- 0x8ED59ACA 由 0x5DB6E0（被 0xB5A6D0 呼叫）在「目標的單位換成另一個單位」時發給目標實體，推測是容器動態連結到部署目標時。行為 id：b127 鑽頭投放 552、0732 背包 435。使用者描述的每個投放點流程：到現場 → 呼叫鑽頭 → 鑽頭投放 → 放入容器 → 刷怪 → 鑽頭跑完。
- 2026-11-28 1.0.4 實測：1 級能完整打。鑽頭運作時遊戲會把其他投放點關掉（狀態 1），之後再開；1.0.4 每 2 秒重開會打架。9～11 級降落崩潰仍在 exe+0x32F6CE，1.0.4 的預判一次都沒觸發（不是 handle 查不到物件）。第三個投放點崩潰在 exe+0x20d81e（兩場，其中一場剛好有人嘗試加入被 HellForge 擋下）。
- 1.0.5（已安裝，未測）：目標只開一次；DF2 加回（只有 DF1、DF2、背包點有關卡檔，其他 records-only 印模兩版都沒有）；0x5D22B0 掛鉤用 RtlCaptureContext + VEH 在 0x32F6CE 出錯時跳回並跳過該單位；其他 exe 內的存取錯誤記錄堆疊與程式碼位元組。
- 1.0.6（已安裝，未測）：投放點照舊版時機開放：等容器（0732 生成）或部署步驟（同步紀錄 +0x18）推進，給遊戲 5 秒自己開，沒開才由 mod 開，只開一次。部署一開始也是狀態 1，5 秒內遊戲沒開就由 mod 開。投放點事件：0x1F5A9C3D/0x9A7247A2/0xD3EA2FD4 讓 id_01/02/03 開始鑽，並廣播關掉另外兩個（同時只鑽一個）；部署收到 0x8EFF1CFE 進度 +1。
- 1.0.6 實測（1 級）：三個鑽頭都完成、遊戲自己輪流開關投放點，第三個不再崩潰（之前是 1.0.4 重開打架）。容器降落後遊戲沒自己開投放點，部署步驟也沒推進（0x8ED59ACA 沒來），所以三個鑽完後部署停在第 2 步，主任務卡住無法撤離。高難度降落崩潰在 exe+0x32F6A0：mov ecx,edx; call 9D8C0; 用回傳值不檢查；是 api168+0x50（單位 key），1.0.5 的預先檢查自己呼叫它而在防護外崩潰。
- 1.0.7（已建置，遊戲執行中未安裝）：拿掉預先檢查，只用防護包遊戲原本的呼叫；容器送到 5 秒後部署沒推進就呼叫 0x5D7CE0(mgr, id) 補推進；三個投放點都完成 15 秒後部署還開著就再推進（最多 2 次）。
- 1.0.7 實測（1 級）：部署補推進成功（容器後 step 0→1），前兩個投放點正常；第三個鑽頭防守時崩潰在 exe+0x20D8DC（跟 0x20D81E 同函式，走訪 [rsi+0xF8] 每筆 0x38 的陣列，+0 指標為空），堆疊外只有 wwise 外掛。缺的音效庫 84deb5ec3434f8ec = content/audio/obj_tcs_dark_fluid（在 3a8b3b44156a9532，串流還在）；Wwise 格式兩版不同（外層 d82f7678→a5f4a378、BKHD 0x9211bc20→0x9211bc36、長度 +0x10），不能原樣搬。缺的粒子 7b7e55cbd8575168、ab2e6a08ae21037d。
- 1.0.8（已安裝）：遊戲啟動時把解殼後的 helldivers2.exe 寫到 analysis/image/helldivers2-25480438.bin（一次），用來反組譯 0x20D8xx 和 0x32F6A0。
- 2026-11-28 1.0.7：3 級完整打完；9 級降落仍崩潰且在防護外，原因是防護狀態是全域的、目標單位在多個執行緒上處理。1.0.9（已安裝，未測）改成每執行緒一份（TLS + VirtualAlloc 的 Guard{CONTEXT, armed, hit}）。
- 爆炸特效：部署目標 ba58 的 EffectReference 粒子槽 0 = 7b7e55cbd8575168，現行版缺；ab2e6a08ae21037d 只被 1.001.104 的 destruction_settings 引用。粒子格式 0x6B→0x73：89 個共用粒子全部變大，檔頭 +8 位元組、元件清單內某些元件 +4（ffffffff）、系統內偏移與大小跟著調整；HD2SDK stingray/particle.py 有現行版結構。下一步：用 89 對學出轉換規則並逐位元組驗證。
- 使用者的優先順序：先修 4 級以上崩潰 → 缺失的地表（紫色）和爆炸貼圖 → 最後的尖嘯蟲。
- 2026-11-28 紫色地表調查：印模依賴樹 728 個資源，缺的 52 個都在資源包（除 2 個粒子＋音效庫）。貼圖格式兩版相同（189/200 一致）。材質只改版本號：271 個共用材質 110 個完全一致；1da409411c4edfa1（父 2bf04e7c3cbdab76，6 張貼圖）是金屬結構材質（桁架/格柵），參數資料區 0x78 vs 現行 0x60，但按雜湊對應，顏色正常。剩下的懷疑：印模地形塗層對到默里迪亞專屬地表、或資源包還沒載完（曾見 24/27 常駐）。等使用者截圖。
- 紫色地表（截圖：印模周圍大片洋紅、保有表面凹凸，星球其他地方正常）。已排除：缺資源、貼圖/材質格式、結構材質、碰撞圓、登記欄位（DF 與 ICBM 只差已處理的欄位）、+0x2C、地形貼片格式（5d42/e14e/73c7 是 terrain patch 單位，0x1D0 起是高度格點，附一張 R16 高度差貼圖 2aeb1a67…/3aaf8978…/f74534be…，跟現行 1219 個貼片同格式、同父材質 972691f0）、資源包分段寫法、27 個請求包涵蓋全部 673 個現行資源。引擎日誌顯示印模自己的包 fb04/8ac0/efd6 從未被請求。1.0.10（已安裝）用 hf_fn_CanGetResource 在暗流體任務 15 秒和 60 秒檢查 740 個印模資源（src/df_resources.h），列出拿不到的。
- 2026-11-29 1.0.10 實測：740 個印模資源只有 2 個粒子拿不到 → 紫色不是缺貼圖。第二張截圖是低窪處的紫色平面。投放點 = DF1 關卡的 3 個 bug_fog_generator_tcs（腳本資料 id_01..03），材質 smoke_05_fog_generator（現行版有）→ 紫色推測是 TCS 霧氣產生器的孢子霧（高度霧填滿凹地），屬設計；應在投放點完成後散去（部署行為轉事件給霧氣產生器狀態機，bridge 389）。water_circular_plane 只在 DF2。待使用者確認完成投放點後霧是否消失。
- exe 映像已存在 analysis/image/helldivers2-25480438.bin（基址 0x7ff736b00000）。exe+0x9D8C0 = 單位代號→物件（核對世代，過期回 NULL）；exe+0x32F6A0 在 API 表 0x27CAA20（推測 api168+0x50）。1.0.11（已安裝）：防護改掛 0x5D2CE0 遞迴走訪，每執行緒一個狀態堆疊（48 層），exe 或 game.dll 內任何存取錯誤都退回該層並跳過該單位與子樹。
- 2026-11-29 紫色地表原因找到：地形貼片單位（+0x1FC 標記 0x120ad0a0030576f2，+0x21C R16 高度、+0x404 R32 遮罩）的遮罩每格最高 6 位元 = 地表層編號，1.001.104 之後重編：4→3、8→22、9→23、10→24（用兩版共有的貼片 d2292afe2483e88c 對出，各編號格數完全相等；5/6 內容改過）。暗流體三張遮罩（9ed38b9f、95264a5b、47ba75be）全用 8～10，現行版沒有 8 → 洋紅色（是舊版菌毯層）。build_port_resources.py 加了 patch_masks/remap_mask，新包在 darkfluid/generated/darkfluid-port-resources-1001104-v2，只差這三張；遊戲執行中尚未安裝（要改名成 d87885c7eaace597.patch_0*，舊的備份到 generated/backup-zz-resources-1001104-v1）。
- 1.0.11 降落崩潰仍在防護外：反組譯確認呼叫原函式前 depth 已 +1（Guard+0xE700），原因未明，下一版要在接不到時記錄 tg/depth/執行緒。
- 2026-11-29 地表修好（使用者確認）。4 級以上降落崩潰查明：EngineApi 結構在 exe+0x27C8D80（+0x168 表 0x27C9C40：+0 0x314560 節點、+0x18 子數、+0x20 子、+0x50 0x314610 key；+0x18 表 0x27C8F10：+0x730 0x1FEF10、+0x750 0x1FC120）。用自寫 minidump 解析（scratchpad/mdstack.py）找到 0x32F6A0 的呼叫端是 game 0x5D1546（目標設定 0x5D0DE0 的迴圈，在走訪之外，1.0.12 診斷 depth 0）：對目標列的關卡物件（api18+0x768 清單、api50+0x30 取代號）讀腳本資料（鍵 0x2AA21BB6，[[[api+0xB8]]]+0x10 = exe+0x32F6A0），4 級以上暗流體關卡的難度層沒生成那些物件 → 代號無效 → 崩潰。1.0.13（已安裝，未測）掛 exe+0x32F6A0：代號查無物件就回傳 16 個 0（呼叫端本來就會跳過）。
- 1.0.13 實測 4 級：不再崩潰；開場跳過 3 次代號 0（鍵 0x2AA21BB6），任務流程正常。尚待 9～10 級確認。剩下：爆炸粒子 7b7e55cbd8575168（部署目標 ba58 的特效，粒子格式 0x6B→0x73 要寫轉換器）、ab2e6a08ae21037d、音效庫 obj_tcs_dark_fluid（Wwise 版本不同）、尖嘯蟲、背包點與副地形、TCS #92、連線。
- 2026-11-29 無效物件代號調查：0x5D0DE0 迴圈 = 目標單位（[mgr+0x50][i]+0xC）的關卡物件編號清單（api18+0x768），逐一 [api50+0x30](關卡, 編號) 取代號再讀腳本資料。代號 0 = 關卡物件沒生成。暗流體 DF1/DF2 關卡（物件紀錄每筆 0x60，單位 hash 從 0x110 起）用到的單位全部拿得到 → 不是缺資源，推測是難度層排除（物件紀錄本身看不到難度欄位，在別的區段）。1.0.15（本機已裝，給朋友的 v1.0 包是 1.0.14）：檔案層級組語進入點 df_script_data_entry 先存 rsi/rdi/r14/rbp/回傳位址，無效代號時記錄目標、實體、關卡、物件編號（最多 40 筆）。下一步：拿編號對照關卡檔，找出是哪些物件、哪個難度層。

2026-11-29 (1.0.16 logs): DF levels carry two TCS spawner sets on unit bug_tcs_spawner (eff5f0143429e14a): MK1 entity bug_tcs_spawner 0fa5f7bbd6d08fb2 and MK2 bug_tcs_spawner_low_cr a3130b1126344efd. D4 and D11 spawn MK1 only; the deploy objective's own list names 3 MK2, hence the dead handles (by design, not a missing port). Shriekers came 7 s after deploy completed at D4 (user: "4級尖嘯蟲生成正常"). 1.0.17 opens the deploy objective at mission start instead of 5 s in.

2026-11-29 1.0.18 (untested): template 6's list = rows 90/92/93 only (user: guarantee TCS-series missions), name kept ACTIVATE TCS+; resource pack v3 (--set all: DF + TCS-A/B, 113 resources) installed as d87885 (old files deleted first); 9 extra dep bundles for the TCS stamps; layer remap now {3:4?,4:3,5:6,6:5,7:7?,8:22,9:23,10:24} (5/6 swap from the shared patch, 3 and 7 guessed). Pitfalls doc: analysis/PORT-PITFALLS.md. TCS behaviours: deactivate 385, eggs 386, pillar 555, button 659.

2026-11-29 TCS crash root cause: current entity data names particles only the deleted stamp archives held (08f150a6af25d06a x6, e8c859f5d8b14354 x3, 7b7e55cbd8575168 DF explosion); failed spawn leaves a stale id, then particle-world stop/free (EngineApi+0x140 slots 0x20/0x28 -> exe+0x20DBF0 / +0x20D730; game+0x13df260/0x13df360 free without checking slot 0x30) crash. 1.0.20 guards both; pack v5 packs current stand-ins (PARTICLE_STANDIN in build_port_resources.py). Terrain mask texels also renumber bits 20-25 and 14-19, not just the top 6 (only top 6 converted so far); full table needs old-build/stage4-masks.txt download (1.73 GB) + analysis/layer_map.py.
2026-11-29 later: user wanted the original effects, not stand-ins. analysis/convert_particles.py converts particles 0x6B->0x73 (header +8 zero bytes; section B: FF after word 1 and after each {k,1,0,0} block; section C: FF before each {0xC, 8|1} block, C-relative offsets +4 per insertion, fixed fields 31->35 and word53 32->96; tail offset3/size adjusted). Corpus (1765 pairs): B 96%, C 95.7% exact (97.8% structure); target systems matching corpus twins all agree. Pack v6 installed (all 4 old particles converted).
2026-11-29 masks: stage4 download done (374 shared patches). Top-field table confirmed (3->4,4->3,5->6,6->5,7->7,8->22,9->23,10->24, plus 11-13->22-24 etc.). analysis/mask_lut.json = old bits14-31 -> new (94% = corpus ceiling; 100% coverage DF, 99.8%+ TCS); remap_mask uses it. Pack v7 built (not installed: game running). 1.0.20+v6 TCS run: no crash, guard skipped 2 non-particle ids (0x80011a, 0x800585). Objective counter expanding only near the site is vanilla HUD behaviour.
2026-11-29 1.0.21: +4 dep bundles (715dcc69bf13acb0, 18235e0c9ec0e636, f6fb08cc02d24255, 3c5227a93c2382a1) from the stamp levels' full chain (TCS magenta models). Installed with pack v7.
2026-11-29 1.0.22 installed: re-request dropped dep bundles (log which), df_resources.h regenerated (analysis/gen_df_resources.py, 1086 resources of all 4 levels), BehaviourEvent hook game+0x4966D0 logs events of behaviours 385/386/555/659. Bug: eggs objective completing before deactivate leaves deactivate stuck (b3a6 session); deactivate-first works (c578).
2026-11-29: TCS-A one battery never usable = level link pillar #1599 -> button #1606; pillar behaviour 555 sends 0x4E5152BE to its unit at start (game 0x39F914), reaching the button. build_port_resources.py LINK_DROP drops it; pack v8 built (not installed, game running); 1.0.24 built (names units spawned unavailable = purple ?). Likely also the 'eggs first then stuck' report.
2026-11-29 v1.1 test pack: darkfluid/dist/DarkFluid-v1.1(.zip): mod 1.1.0 (= 1.0.24 code), resource pack v8, host-ops-test test22; local install synced identical. Set aside by user: D11 eggs count but don't break visually (HellForge D11 issue); some stamp destructibles unbreakable (2024-only models fd167ee6d378658d, 4ea2dd243386640f, 7f99c9a5ddd02343 have destruction entries only in old generated_destruction_settings; 1.0.24 logged no unavailable unit spawns). Not pushed to GitHub.

2026-12-03 native start (user: no mod forcing; take the CURRENT game's mission system as the baseline):
- Data in current generated_entities: DL instance payload starts at LDLD+0x18. ba58 starts open (A85 0); stages 0/1 type 6, drop req 14, radius 150, uses 12. Vessel 0732 ObjectiveDynamicLink {req 14, +4 0, auto 1} (table [root+0xF12A38], 90 slots). Earlier "4-slot table" at 0x1fc42c was RechargeComponentData (wrong lead).
- All 106 current stratagem objectives have ObjectiveStratagem flags 01 01 01 00 00; only ba58 has 00 01 00 01 01 (old style). Drop matcher game 0x5D9A40: flags only change use counting (+4, +7) and allow state 2 (+8). It requires the current step's drop req, state 0, the objective's own unit (record +0xC) within the radius (flat x/y). Dynamic link 0x5E3310 -> 0x5E3790 -> 0x12AA550 -> 0xB5A6D0 -> 0x8ED59ACA.
- 1.2.0 (built at darkfluid/generated/build-1.2.0, NOT installed: game running, mod folders absent from mods): no DF objective opening/advancing, no 1.1.1 data edit; observe-only hooks on 0x5D9A40 and 0x5E3790; DF state changes logged every frame; behaviour events 388/390/435 logged. TCS objectives are still opened by the mod (1.0.19).
- 2026-12-03 user decisions: Payload Site 0f19 objective switches = sequential 0, start_inactive 0, hide_from_ui_if_inactive 1 (1.2.2 writes A85 once at load). The mod no longer rewrites template 6; the user opens missions by mission id (host-ops-test). Row #93's payload slot (class 1, 3..3) is still set. 1.2.2 installed in HellForge v5.
- ObjectiveComponent field names (shalzuth 2024 component schema, mapped to current offsets): ObjectiveStratagem +4 disable_stratagem_when_used, +5 unique_stratagem, +6 glow_after_first_use, +7 control_stratagem_uses, +8 allow_stratagem_use_after_completion (moved here from the component); +0x40 area_of_interest_min_radius, +0x44 hidden_search_radius, +0x48 hide_on_insertion_map; +0xA58 extraction_unlock_stage, +0xA5C findable_location, +0xA64 hide_from_map_on_completion; +0xA84 sequential, +0xA85 start_inactive, +0xA86 hide_from_ui_if_inactive; +0xAB4 info_range; +0xABC always_show_info_on_hud_when_in_range; +0xABD can_be_completed_partially; +0xABE count_linked_steps; +0xAC0 reward_importance; +0xAC4 show_mission_completed_callout. Stage: +0xD8 map_type, +0xDC use_uoi_position_as_objective_position, +0xDD allow_extraction, +0xE0 stratagem_drop, +0xE4 drop_from_linked_destructible, +0xEC max_stratagem_count, +0xF0 stratagem_drop_max_distance, +0xF4 track_uoi.
- 2026-12-03 1.2.2 log: Deploy closed 5 ms in. Cause: game.dll 0x5D3F4A closes a class-0 (main) objective at its first update while any class-1 step is unfinished (class = mission row slot +0xC, copied to objective +0x1038 at 0x5D0FF9). The mod's 0.9.9 edit made Payload class 1, so Deploy was closed; the vessel landed 64 m away with drop tag 0x7FFF and never linked. Drill links to the payload sites work natively. User chose payload sites as main objectives: 1.2.3 (installed) leaves row #93's payload slot at the game's own class 0 1..1. Objective definition table game.dll 0x32EF870 (153 x 0xA0): row 26 = 258ae161 -> ba58 (max 1), row 27 = 89ee71a8 -> 0f19 (max 3).
- 2026-12-03 1.2.3 test: Deploy stayed open and the three payload sites completed natively, but extraction was blocked. Deploy has 2 steps. Progress 3.0 after the 3rd drill only moved it 0 -> 1, because the vessel never linked (step 0 -> 1 missing). Root cause: the current generated_stratagem_settings has stratagem 29 (vessel) +0x7C drop requirement = 0 (drill 64 = 15). The matcher's first check needs ObjectiveStratagem type's settings +0x7C == requirement 14. Stratagem settings pointer table = lea at game.dll 0x5D9ABF (0x37CB600); records' file offsets = low bits of memory pointers (record 29 at file 0x7990, +0 = type id). 1.2.4 (installed, untested) writes 14 there once at load and gives the vessel its own drop-match log budget.
- 2026-12-03 1.2.4 test: the matcher now picked Deploy for the vessel, but the link still never came. The dynamic link uses only the drop tag (replicated field hash 0xF1D8B86F; its writer was not found) when DynLink +4 is 0. Extraction rule (game.dll 0x8F3370 / 0x8F5090): every class-0 objective must have replicated state 2. The step count is the number of leading stages whose type is not 0 (0x5D0F70). The advance 0x5D7CE0 completes an objective when step == count. +0xA58 / +0x101C are only used by the HUD. The user chose "Deploy has one step": 1.2.5 (installed, untested) writes ba58 stage 1 type 6 -> 0 at load and turns off the 1.2.4 stratagem 29 change.
- 2026-12-03 1.2.5 confirmed working by the user: Deploy (one step) completed at the third drill (state 2) and extraction opened. Native setup now: load-time data writes only (0f19 start_inactive 0; ba58 stage 1 type 0); template 6 untouched; the mod opens and advances nothing; payload slot class 0. The vessel link stays broken (cosmetic: the Deploy marker stays put and carrying the vessel does nothing). Build saved at darkfluid/generated/build-1.2.5.
