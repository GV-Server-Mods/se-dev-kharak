# Server Context: GV — Deserts of Kharak (GVK)

## 1. Core Philosophy
Rules enforced by code, simple rules, few mods: SKILL.md mandates 1, 6 and 7 hold them and why.

---

## 2. World & Terrain Design
- **Theme**: Homeworld: Deserts of Kharak single-planet rover-centric PvPvE.
- **Terrain (Pertam Base)**: Custom graded highways, mountain passes, smoothed dunes, and traversable canyons.
- **Voxel Resets**: Full voxel reset nightly, just before the midnight restart (Essentials `Restart 0000`); the server clock is Pacific, so midnight Pacific, 3 am Eastern (owner, 2026-11-15). It fills subterranean holes; station blocks more than 50 m below the surface, 5 m for solar and wind, are switched off and handed to Gaalsien after 5 minutes; ships and drills are exempt: `GVK_Settings/ModScripts/UndergroundMonitor.cs`).
- **Kharak's geometry**: the planet (`PertamKharak`) has its corner at 0,0,0 in the save and 65536 m voxel storage, so its centre is exactly (32768, 32768, 32768); radius 30 km, hills +/-5%. Use that centre for any latitude, longitude or altitude math. GVK_Settings once used a hand-measured (33032, 32396, 32074), about 820 m off, which put map markers up to 1.5 km out (fixed in GVK_Settings 9f48b21). The satellite map texture `KharakMercator1080.dds` is equirectangular, its left edge a quarter turn (`MAP_LON_SHIFT` 0.25) round from -X.

---

## 3. Factions & Dynamic Alliance System
### Factions and story
- **Core Factions**:
  - `COALITION` (Coalition of the Northern Kiithid, Founder: Rachel S'jet, Starter Hub & Free Scrap Refiners)
  - `GAALSIEN` (Kiith Gaalsien, Founder: Khagaan, Hostile NPC Desert Raiders)
  - `DERELICT` (Hostile automated wreckage & defense relics)
  - `KOTH` (King of the Hill objective faction)
- **Story setting** (owner, 2026-11-15): an alternate Deserts of Kharak before the campaign ends: Gaalsien unbeaten, the Coalition still preparing Operation Khadiim, the old sites (Khar Toba, Kalash Site) and the Jaraci Object (Primary Anomaly) known. `DERELICT` = wrecks of Kharak's old wars plus alien spacecraft pulled down by the Jaraci Object (in the Deserts of Kharak lore, Khar-Toba's reawakened Second Core and its hyperspace interference field; the Coalition doesn't know that yet, so NPCs and the bot treat it as a theory). In story COALITION-KHAANEPH is an uneasy truce (Friendly in game). Write NPC dialogue and lore to match; details in gvk-wiki `wiki/topics/kharak-story.md`.

### Alliances
- **Dynamic NPC Alliances**:
  - `SOBAN` (Kiith Soban, Founder: Soban the Red, mining Kiith)
  - `KHAANEPH` (Khaaneph Scavengers, Clanless southern nomads)
  - Players/Factions choose one-time alignment via `/alliance SOBAN` or `/alliance KHAANEPH`. Territory dynamically expands/contracts based on mission completions and asset destruction.
  - **Territory size** follows each alliance's Influence (`SOBAN_Influence`, `KHAANEPH_Influence`; clamped to 0-1200): under 200 = 10 km, 200-399 = 20 km, 400-599 = 30 km, 600-799 = 40 km, 800-999 = 50 km, 1000 and up = 55 km. Implemented in GVK-Derelicts `GVK-Alliance-Events-ZoneSize.sbc`; every change is announced in chat with its direction.
  - **Bases and their defense waves** (hub #653): a Base is claimed free from the contract board on its Base Site (Friendly standing, site inside the Territory, +50 Influence; a kill always costs its alliance 50). A damaged Base or Outpost calls a defense wave only while it has a target: `GVK-Universal-Trigger-DefensesManualSpawn-AllianceBase` and `-AllianceOutpost` carry `GVK-Universal-Condition-DefensesHasTarget`, because the wave spawns relative to the target and MES throws a NullReferenceException with none (owner, 2026-12-06). The call still uses one of the Base's `DefenseSpawn_Limit` waves. MES's board refresh hands the purge of the old contracts to the game thread but adds the new ones at once, so two refreshes in one pass list a contract twice for under 3 s (engine test); a claim accepted in that window failed once in the test. GVK adds no fix.

### Faction relations and reputation
- **NPC faction relations** (faction-to-faction, set at world build with the commands in §11). Turrets (vanilla and WeaponCore) use these, and so does MES when it rates one NPC against another, including fixed-gun line of fire and attacker conditions (MES 2.75.03 on the Workshop, PR #461 and PR #463). A pair with none set counts as Enemies, so set all 15:

  | Pair | Value |
  |---|---|
  | GAALSIEN with COALITION, SOBAN, KHAANEPH, DERELICT | -1500 (Enemy) |
  | SOBAN with KHAANEPH | -1500 (Enemy) |
  | COALITION with SOBAN, KHAANEPH | 1500 (Friendly) |
  | DERELICT with COALITION, SOBAN, KHAANEPH | 0 (Neutral) |
  | KOTH with GAALSIEN, COALITION, SOBAN, KHAANEPH, DERELICT | 0 (Neutral) |

  - **KOTH is Neutral to everyone, players included** (static, `StartingReputation` 0). Its weapons that have WeaponCore's Neutrals setting on fire on any grid in range, NPC or player; they do not judge site rules. Read from the prefabs' turret storage with se-dev-mes `wc_shootmode.py neutrals` (2026-11-14): Crashed Starship 4 Harbinger + 1 Longsword, Kalash 3 Harbinger, Scraptown 1 Harbinger + 4 XFEL-H Gimbal, Khar Toba no WeaponCore weapons. Every other NPC prefab keeps Neutrals off so nothing NPC fires on KOTH or on DERELICT.
- **Identity reputation** (GVK-Settings `Factions.sbc`, what MES reads when an NPC rates a player; NPC-vs-NPC uses the table above): COALITION is static at 500 (Friendly to players, to the game and to MES since `67320b7`, PR #460); GAALSIEN and DERELICT are static at -1500; SOBAN and KHAANEPH start everyone at -1500 and stay non-static so AllianceRepHelper can set player reputation; KOTH is static at 0. GVK-Derelicts target profiles skip the factions each one leaves alone by tag, and its override profiles handle forced targets (GVK-Derelicts README note 47).
- **Players and alliances** (AllianceRepHelper, workshop 3660799548, config in the world's `Storage\3660799548.sbm_AllianceRepHelper\AllianceRepHelper.cfg`): a new player faction gets -600 with SOBAN and KHAANEPH; `/alliance <TAG>` sets +1500 with the chosen one and -1500 with the other, for the faction and every member; a joining member copies the faction's values. World setting `ReputationDecayRate` is 0, so nothing decays.

### NPC prefab rules
- **NPC drone hangars are saved on Shoot On** (owner, 2026-12-06): every `ARYX_Small_Sidekick_Hangar_NPC` on an NPC prefab (the GAALSIEN and KHAANEPH Production Cruisers, the GAALSIEN Carrier, the `NST [KHAA] Carrier`) has WeaponCore's Shoot Mode on Shoot On (3), because on Auto (AI Controlled) a drone bay never launches at a grid. Set it in the prefab with se-dev-mes `wc_shootmode.py set --mode fire --subtypes ARYX_Small_Sidekick_Hangar_NPC`. The mode is the same one MES fixed guns need, but fixed guns use Mouse Control. A SETestKit run reads it as `WC_Shoot Mode=3` (GVK_Derelicts `tests/kharak/scenarios/khaa-production-cruiser.txt`); the engine never gives a drone bay a target, so launching is checked in game. A drone bay also needs to be saved switched on and fires only at the grid's focus target, which MES sets from the grid's behavior. The KHAANEPH Production Cruiser's and `NST [KHAA] Carrier`'s bays both launch in game (2026-12-25). The Carrier's needs GVK_Derelicts PR #152 (merged 2026-12-25, reaches the server with the next Workshop publish): four bays on, guns and beacon still off, and `GVK-Alliance-Carrier-Behavior-KHAANEPH` (Passive, enemy grids within 2 km). The `NST [SOBA] Carrier` has no drone bays and its guns are saved off (hub #924, open).
- **NPC block replacement** (owner, 2026-12-10, hub #694): `GVK-Replacer-NPCWeapons` is enabled in all 8 production manipulation files, so production NPC grids built with player weapons spawn with their `_NPC` copies (same block type and size, keeping saved shoot mode). Coalition land transports (Transport A, Double Transport A and Transport B) keep their proprietary NPC reactors and NPC thrusters via the server's global block replacer (`Config-Grids.xml`); the dead `[IgnoreGlobalBlockReplacer:true]` in `GVK-PlanetaryCargoShip-Land-Manipulation` was deleted.

---

## 4. Zone Architecture (Distances from Crossroads Tower: 62495, 28019, 37195)
- **Borders are the MES zone spheres** (GVK_Derelicts `GVK-Universal-Zone.sbc`): Zone 0 is the 20,000 m sphere around Crossroads; Zones 1, 2 and 3 are spheres of 57,043, 49,300 and 34,000 m around the Z3 centre (3569.33, 36772.94, 26952.63). The km ranges below hold at ground level; off the ground a border moves about 1.2 km per km of height. `GVK_NoPVPZone.cs`, the full-size refinery and assembler limits (`LimitedProdZone_Zones.cs`), the `/gvk` HUD and the siege seed all use the spheres; each script mirrors the numbers with a keep-in-sync comment.
- **The zone profiles are the source of truth** for Z0-Z3: the zone nav HUD and every other display follow them; when they disagree, change the display.
- **Zone 0 (0 – 20km)**: Safe Starter Hub.
  - Total immunity: `GVK_NoPVPZone.cs` zeroes all damage to blocks on grids inside 20 km, from any source (NPCs included).
  - Heavy production, large assemblers/refineries, advanced static drills, and sorter weapons disabled (`LimitedProdZone_*.cs`). Basic Refinery, Basic and Food assemblers, basic static drills, ToolCore ship tools and the Salvage Beam Turret permitted (Zone 0 sorter whitelist, hub #777).
  - Shield Generators are **non-siegable** in Zone 0.
- **Zone 1 (20km – 35km)**: PvE & Salvage Frontier (Season 11; was PvP before).
  - `GVK_NoPVPZone.cs` blocks player-vs-player damage and cross-faction grinding of player grids; NPCs can still damage player grids, and NPC and unowned grids take damage. PvP lands only when the target and the attacker are both in Zone 2 or 3, so nobody shoots out of Zone 0/1 at Zone 2 players.
  - Player Shield Generators are non-siegable in Zone 1; NPC ones stay siegable (GVK_SiegeableSafeZones_NPC unsiegable areas, hub #640).
  - Small derelicts/wrecks spawn for active players. Weapons and ship drills enabled; large-scale production disabled.
- **Zone 2 (35km – 50km)**: Contested Desert.
  - Medium defended wrecks, cargo ships, and ancient relics. Large-scale production unlocked.
- **Zone 3 (> 50km)**: Deep Desert / Gaalsien Heart.
  - Heavy military wrecks, Gaalsien convoys/cruisers, relic ammo, and Data Cores. Full uncapped production and warfare.
- **Alliance territory vs Zone 0**: the SOBAN territory centre is 37.2 km and KHAANEPH 47.0 km from Crossroads Tower, so their 40-55 km tiers overlap the starter hub. NPC spawning there stays COALITION-only, but hub players see the alliances' territory enter/leave messages.

---

## 5. Grid Classes, Speeds & Ship Core Framework Limits
A grid's class is determined by its Core Beacon. Points: Utility Points (**UPs**), Mobility Points (**MPs**). Core specifics are reference only, subject to change.
- **Small Grid Core**
- **Large Grid Light**
- **Large Grid Medium** (plus the **Support Grid**: Medium limits with 50 UPs, up to 4 Salvage Beam Turrets, no relic weapons; and the Large and Small **Scrap Cores**, which keep a wreck through one cleanup)
- **Large Grid Heavy**
- **Large Grid Fortress**
- **Large Grid Pipeline**
- **Large Grid Shield**

### Point Costs & Hard Caps
- **Mobility Points (MPs)**: Suspensions 10 MPs; small thrusters/hovers 1 MP, large ones 3 MP; no per-type cap beyond the core's MP budget (Season 11). For reference only, subject to change.
- **Utility Points (UPs)** and per-grid caps (Season 11: drills, welders, grinders, pistons, rotors/hinges, production, weapons and the Salvage Beam Turret cost UPs; wind/solar, H2 engines, O2/H2 gens, Shield Generator and Drill Blocker cost none, only a per-grid cap):
  - Wind/Solar
  - Ship Drills (Reg/Adv)
  - Ship Welders
  - Pistons / Rotors / Hinges
  - Production (Basic/Reg/Adv)
  - Weapons
  - Relic Weapon Slots
  - H2 Engines / H2/O2 Gen
  - Shield Generator
  - SRBM / Odin
  - Drill Blocker

- **A grid with no core** (the `Kharak No Core` profile, 100 blocks, 10 MPs): welders, grinders and drills are switched off (`ShutOff`, limit `Restricted Tools`, max 0; owner, 2026-12-06, hub #644). A player who turns one back on has it switched off again, and adding a core later does not turn them back on. Weapons, shields, production, rotors, pistons, H2 engines, gas generators and interior turrets on that grid take `Damage` (cut to 50% integrity, they keep working); wind/solar and MPs are `ShutOff`, warheads `Damage`. Decided 2026-12-25, not yet shipped (hub #920, GVK-ShipCoreFramework PR #12): `Restricted` goes to `ShutOff` too, and only warheads and `H NPC Blocks` (own limit `Restricted NPC Blocks`, all banned for players in Block Restrictions) keep `Damage`, because Ship Core can apply `Damage` twice in one tick and destroy the block.

---

## 6. Siegable Shield Generators & Siege Drives (Kamikaze's Mod)
- **Shield Generators**: Replaces vanilla safezones. 250m radius, 1W power, refills the jetpack H2 of anyone inside (any switched-on safezone does; GVK_Settings `SafezoneH2.cs`). Non-siegable in Z0 (all shields) and Z1 (player shields only); siegable in Z2–Z3 (hub #640). Two types, Shield Generator (`SafeZoneBlock`) and Type II (`SafeZoneBlockReskin`, Economy2 DLC), share one Block Restrictions cap of 2 per faction and per player, station only, through the world cfg group `ShieldGenerators` (hub #771).
- **Siege Drives**: built on a mobile grid within 3 km of the target Shield Generator, paid in Siege Chips carried in cargo on the drive's grid. A siege drains the shield in 30 min (100% to 0%); a shield recharges in 15 min (0% to 100%). Defenders end it by destroying the drive (marked with a red laser). If the defender switches the shield off or it loses power, the siege ends but the charge drops to 25% at most.
- **Player shields and NPC shields follow different siege rules.** Answer with the row for the shield in question; a design that mixes them (an NPC Base Site's flat 25 chips quoted for a player shield) is wrong:

  | | Player shield | NPC shield (alliance Bases included) |
  |---|---|---|
  | Cost to start a siege | Siege Chips equal to its charge % (100 at full) | A flat 25 chips, whatever its charge |
  | Where it can be sieged | Zones 2-3 only (Z0 and Z1 player shields are non-siegable, hub #640) | Zones 1-3 (no shield in Z0) |
  | Defender online | A member of its faction must be online; allies can't be sieged | Nobody needs to be online |
  | Charge | Starts at 25% when switched on; comes back at 25% after reaching 0% | Starts at 100%; stays down once sieged to 0% (an alliance Base's Restore Base contract brings it back) |

  Sources: gvk-wiki `wiki/topics/shields-and-sieges.md` (siege table, from GVK_SiegeableSafeZones_NPC `SiegeLogic.cs` and `SiegableSafeZoneConfig.xml`, `SiegeConsumptionAmt` -1, NPC `NPCSiegeConfig` 25) [HARD].

### Block Restrictions traps (it holds the shield cap)
- **Block Restrictions never scans a grid that spawns already unowned**: it queues a grid's blocks when the owner changes, and an unowned grid starts and stays at owner 0 (`Entity.cs` 353-358, 1113-1128, Workshop 2053202808). Banned blocks on such a grid stay until its ownership changes or a block is added, so a test of the unowned rules spawns the grid owned, then transfers it to nobody [HARD].
- **Block Restrictions keeps a group's slots taken when a whole grid is deleted** (admin delete, cleanup, hangar store), until a restart. Its first handler forgets the blocks after lowering only the per-block counts, and the one that lowers group counts runs when the grid's block list is already empty (`BlockRestrictions.cs:1211`, `Entity.cs:987`) [HARD, reproduced in the engine]. GVK_Settings works around it for shields (PR GVK-Settings#942; hub #944 removes that once the mod is fixed). Any other group limit still has it.

---

## 7. KOTH (King of the Hill) Encounters
- **Sites (Season 11, GVK-KOTH-Plugin `GVK_KOTH.cfg`)**: Khar Toba (Z3, small 50+ and large 100+ blocks, 1,500 m), Kalash Site (Z3, small grids 50+, 1,500 m), Crashed Starship (Z3, small grids 50+, 1,000 m; just inside the Z3 sphere, checked in game 2026-10-26), Scraptown (Z3, on foot only, 132 m, 1 point, no SC or loot; owner, 2026-11-13). All four open at random in four weekly 2-hour slots (Scraptown joined the pool 2026-11-14). `LinkRange` is 5000 at all four sites, so the Scraptown KOTH Camp opens only with a Scraptown slot like the others; the 24/7 contract-loot stores are on the Scraptown town grid, switched on by their shop-room sensors (owner, 2026-11-14).
- **Anti-Abuse Restrictions** (per zone in `GVK_KOTH.cfg`): every site switches off player safezone blocks and projectors within 4 km and drills within 3 km; the same `NoSafeZoneRange` deletes DynamicSafeZones offline zones (`(FSZ)_TAG_gridId` entities, not blocks) and tells the faction (chat, plus SEDB faction Discord channel if set up). Thrusters off within 3 km: Crashed Starship and Scraptown only. Large-grid power off within 3 km: Kalash Site, Crashed Starship and Scraptown. The older GVK_Settings scripts `NoThrusterZone_*.cs`, `NoLargeGridZone_*.cs` and `KOTHNoSafezone_*.cs` and their site beacons were removed in the KOTH cutover (GVK-Settings PR #935, hub #631, merged 2026-12-26), so the plugin alone enforces these rules from the next GVK_Settings Workshop publish; until then the published copy still runs them per site beacon (fixed 3 km and 4 km ranges).
  - No digging/drilling or static blocking around KOTH structures.
  - KOTH Camps (outpost stores and spawn points) carry `[GVK-KOTH-Link]` and open only while their site is open, the Scraptown camp included.

---

## 8. Logoff, Cleanup & Offline Faction Safezones (FSZ)
- **Offline Faction Safezones (FSZ)**: Protects a faction's powered grids of 30+ blocks, large or small, about 30 s after the last member logs off; drops about 10 s after one logs back in. Blocked by any other owner's powered 30+ block grid within 1000 m (enemy, ally, NPC or unowned); Territory blocks play no part. `[nozone]` in a grid name opts out (gvk-server-config `DynamicSafeZones_Settings.xml`).
- **Cleanup Cadence**:
  - Server cleanup every 1 hour (deletes grids without a beacon and ownerless grids, even with a beacon; switches off large projectors and ship welders).
  - Trash removal every 5 mins (grids under 3 blocks, beacon or not; unowned beaconless grids under 10 blocks over 500 m from players). GridSplitNameKeeper deletes splits of 2 blocks or fewer instantly (gvk-server-config `Essentials.cfg`, `GridSplitNameKeeper.cfg`).
  - Connector Throw Out deletes items instead of ejecting them; other floating objects go at the hourly cleanup (cap 56 loose items).
- **Auto-Hangar**: Inactive faction grids auto-stored 8 days after the last member logged off (an owner setting; may change).

---

## 9. Economy, CUs, RUs & Tech Progression
- **CUs (Construction Units)** & **RUs (Resource Units)**: Core ingots for advanced weaponry and tech.
- **Tech Components**: `[Tech] Igniter`, `[Tech] Grav. Reflector`, `[Tech] Bolt Carrier`, `[Tech] Gun Cradle`, `[Tech] Launch Assem.`, `[Tech] Particle Emit.`, `[Tech] Data Core`. `Turbo Encabulator` is not one: no block, recipe or store uses it; it only drops from vote rewards and NPC cruiser loot (checked 2026-11-14).
- **Scrap Refining**: NPC tech grinds into `[Scrap]` Tech; refined into exactly 75% of the tech's assembler cost in CUs and metals (owner, 2026-11-21) for free at Coalition Base (Z0), Skyport, Mastodon, Sevastopol, or Coalition mobile trade cruisers.
- **Relic ammo is not sold in stores**, on purpose (owner, 2026-12-27): 480mm APHE, 50mm and 200mm (MAC) railgun rounds, Harpoon torpedo, Longsword MIRV, Plasma Charge and Falcon drone. Players mostly find it in Zone 3 wrecks. Flares are not relic ammo and are sold.

---

## 10. Custom Logistics, Manufacturing & Quality of Life
- **MnM (Manufacturing & Maintenance)**: Custom performant projector welder. 1 active per construct, stationary (< 2 m/s). 1 Uranium = 5x boost for 20m (S10 config `3038342658.sbm_AutoRepair/Config.xml`; review in hub #790). Build and repair order (fixed in code, owner 2026-12-20): Ship Core cores and beacons, respawn blocks, blocks that steer (cockpits, control seats, remote controls), power/thrusters/weapons, other functional blocks, armor (changed by the owner 2026-12-27, live that day, GV-MnM PR #28); repairs before new blocks inside a group; a block lacking parts is passed over and keeps its place.
- **Pipelines**: Point-to-point wireless logistics hubs (`/pipeline toggle`).
- **Static Drills**: Passive terrain-safe resource wells (50m proximity speed penalty for duplicate ore wells).
- **Grid Defender**: a module of the Physics Optimizer Torch plugin (the standalone plugin and its `GridDefender.cfg` are pre-merger leftovers), configured in `PhysicsOptimizer.cfg`. Collisions do no damage (bumps under 10 m/s, non-missile impacts above 110 m/s ignored); only unpiloted, non-static grids at 20 m/s or more with 4-150 small or 3-50 large blocks count as missiles and deal impact damage. Values from the 2026-11-03 S10 config sync. setk engine and live runs load no Torch plugins, so Grid Defender is absent there and crashes into terrain or grids do full vanilla damage: a test an NPC fails by crashing says nothing about the server. Count only runs without crash damage, or report the crashes separately (GVK_Derelicts PR #97, hover-turns).
- **Dynamic Beacon Signatures**: Beacon range scales dynamically (100 m parked up to 20 km) based on mass, speed, weapon tech, and weather. Season 11 has no TopGrid GPS (owner, 2026-11-15).

---

## 11. Season Operations (Admin)
- **Torch stops loading a world with `Value cannot be null. Parameter name: source`**: a mod failed to download. Torch's own "Missing Mods" report crashes on the failed result and hides the cause (`ModsDownloadingPatch.cs` 35-43), so read the `Failed to download mod` line just before it in the Keen log [HARD].
  - If `workshop_log.txt` in the same folder says `Missing game files` and names another mod's folder, Steam's list of installed mods is out of date: it builds an update from pieces of every mod listed in the instance's `appworkshop_244850.acf`, including mods whose folders were deleted by hand. Taking one mod off the list only moves the error to the next. With Torch stopped, move `content\244850`, `appworkshop_244850.acf` and `downloads` out of the instance folder together, then start Torch so Steam downloads every mod again [SOFT, seen on the S10 test server, 2026-12-13].
- **World build:**
  - Set the NPC faction relations from §3 with the CrunchUtils Torch plugin ([TheCrunchy/CrunchUtils](https://github.com/TheCrunchy/CrunchUtils), `Commands.cs`, checked at 23dfcdc). Admin only.
    - `!faction rep change <TagA> <TagB> <amount>` sets (doesn't add) the faction-to-faction reputation: 1500 friendly, 0 neutral, -1500 hostile. The 15 commands for §3:
      ```
      !faction rep change GAALSIEN COALITION -1500
      !faction rep change GAALSIEN SOBAN -1500
      !faction rep change GAALSIEN KHAANEPH -1500
      !faction rep change GAALSIEN DERELICT -1500
      !faction rep change SOBAN KHAANEPH -1500
      !faction rep change COALITION SOBAN 1500
      !faction rep change COALITION KHAANEPH 1500
      !faction rep change DERELICT COALITION 0
      !faction rep change DERELICT SOBAN 0
      !faction rep change DERELICT KHAANEPH 0
      !faction rep change KOTH GAALSIEN 0
      !faction rep change KOTH COALITION 0
      !faction rep change KOTH SOBAN 0
      !faction rep change KOTH KHAANEPH 0
      !faction rep change KOTH DERELICT 0
      ```
    - To check all of them at once, save the world and run se-dev-mes `scripts/save_relations.py <world>\Sandbox.sbc`.
    - `!faction rep <TagA> <TagB>` shows the current value and relation (any player can use it).
    - Never use `all` as `<TagB>`: it sets `<TagA>`'s reputation with every faction and every player identity.
    - `!player rep change` ignores its amount and always sets 1500.
  - Statics have no sandbox switch: GVK-Derelicts PR 138 (2026-12-20) removed `SpawnStaticTown` and `KOTHsEnabled`, and every static spawns once a player is within 100 km, so clearing static grids needs no toggle. The switches only staggered spawns because MES counted a spawn with no free prefab slot as done; MES `3d20417` (PR #506) retries it instead.
  - Sandbox booleans are set with `/MES.Debug.ChangeBool.<Name>.<true|false>`; GVK-Derelicts' README lists which encounters read each one.
- **About 1-2 weeks into the season:** turn on `LargeWrecksEnabled`; open Medium Grids at the start of week 2 and Heavy Grids at week 3 in the Beacon Limiter config (restart needed).
- **Admin test spawns:** the GVK-Derelicts test spawn groups (`GVK-Test-SpawnGroup-*`) need `GVK_TestSpawns`. Keep it false on the server. In a test world set it true for a test session and false after: while it's true, a random admin spawn (`/MES.SPI` or `/MES.SDE` with no group name) can also pick a test group, though rarely.
- **SEDB (Discord bridge):** when SEDB relays server messages, it also picks up MES chat sent with `SendToAllPlayers`. To keep NPC chatter out of Discord, use `[SendToAllOnlinePlayers:false]`, `[IgnoreAntennaRequirement:true]` and a very large override range.
