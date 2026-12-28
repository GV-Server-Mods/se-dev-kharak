---
name: se-dev-kharak
description: >-
  GV: Deserts of Kharak (GVK) Space Engineers server: its current facts and the owner's standards for building
  for it. Use for any GVK task: designing or balancing rules, zones Z0-Z3, factions and alliances, grid classes
  and core limits, shields and sieges, KOTH, economy, lore and NPC paint; editing GVK SBC or ModAdjuster files;
  writing or reviewing GVK mod or Torch plugin C# (60 TPS, Havok, Torch PatchManager, comment budget); GVK
  READMEs, hub issues, in-game tests, MES upstream posts and Workshop releases. Load it beside se-dev-mes,
  se-dev-weaponcore, se-dev-blender or se-dev-mod whenever the work is for GVK: they cover the framework, this
  covers what GVK does with it.
license: MIT
allowed-tools: Read
---

# se-dev-kharak: GV: Deserts of Kharak engineering guide

GVK is a Space Engineers 1 dedicated server: single-planet, rover-centric PvPvE on Kharak, themed on Homeworld: Deserts of Kharak. This file holds the mandates every GVK task follows, the few facts nearly every task needs, and a routing table. Everything else lives in `references/`, one file per kind of work.

1. Read the mandates: they apply to every task.
2. Find your task in the routing table and read the file and sections it names before you write anything. Most tasks need one or two files.
3. For why something is the way it is (history, decisions, season plans), read the GVK wiki.

---

## Mandates

1. **Rules are enforced by code, never by trust.** A written rule that only admins police gets broken whenever nobody is watching, so on GVK a rule exists as code or config that makes breaking it impossible: auto-disabled blocks, distance-based state overrides, damage filters. Design the enforcement together with the rule.
2. **Keep the server at 60 TPS.** Sim speed is shared by every player on the server, so hot paths (`UpdateBeforeSimulation`, damage handlers) allocate nothing, non-urgent checks step every 100 ticks, and distances compare squared. Details and engine traps: `modapi-standards.md` §1-2.
3. **The server owns game state.** Change blocks, inventories and damage only where `IsServer` is true; clients display and send requests (`modapi-standards.md` §3).
4. **Code defensively against the engine.** Keen updates, subgrid splits, closing entities and Havok solver load break code that assumes a happy path: null-and-closed guards first, no empty `catch` (`modapi-standards.md` §7).
5. **Player-facing changes reach the Steam guide.** When a change alters a rule, zone behavior, block limit or balance that players see, add it to the season's Steam guide issue (Season 11: GV-Server-Mods/GVK-Settings#645) and say so in your reply, so the guide and player docs stay true.
6. **Keep rules simple.** Players should be able to hold every rule in their head: few exceptions, no edge cases they must memorise.
7. **Add as few mods as possible.** Every mod is more download for each player and one more author's update that can break the server, so prefer a small script or XML override in `GVK_Settings` over a new third-party mod.
8. **Every block has one limit owner.** A commit that adds or renames a block (or adds a mod with blocks to the collection) also adds its owner in the same commit: a Block Restrictions ban or station-only rule, a Ship Core group entry, or the free list in gvk-server-config `tools/block_owners.json`. A new core subtype also goes into the Beacon Limiter seed, the Essentials cleanup line, DePatch's core list and AutoBeacon. Then run `python tools/check_block_owners.py` in gvk-server-config; it must not report the block. Which layer owns what: gvk-wiki `wiki/systems/block-limit-ownership.md`.
9. **Keen is a company, not a person** (owner, 2026-11-22): Keen Software House, which makes Space Engineers. Write "Keen", "Keen's" or "Keen Software House", and "it" or "its" for it ("Keen's icons"). The people are mod authors such as Digi, Zantulo and Enenra.
10. **C# comments say why, in one line.** Every `.cs` edit in a GVK repo stays inside the Comment & Documentation Budget (`modapi-standards.md` §15): read it before writing a comment, and trim your own additions to it before the PR (owner, 2026-12-18: "are you following any rules for how to apply and limit comments?").

---

## Facts every task needs

- **Crossroads Tower (origin of every zone distance)**: `GPS:Crossroads Tower:62495:28019:37195:`
- **Zones** (MES spheres; ground-level distances from Crossroads Tower; full rules in `server-context.md` §4). To place a coordinate in a zone, test it against the spheres in §4, not its distance from Crossroads: the km ranges hold only at ground level, and the Zone 1-3 spheres are centred on the Z3 centre, not on Crossroads.
  - **Zone 0 (0 – 20 km)**: Safe Starter Hub. No damage to grids from any source; weapons and large production disabled (basic production works); non-siegable shields.
  - **Zone 1 (20 – 35 km)**: PvE & Salvage (Season 11). Small derelicts, weapons/drills enabled, large production disabled, no PvP in or out; player shields non-siegable.
  - **Zone 2 (35 – 50 km)**: Contested Desert. Medium derelicts, large-scale production unlocked.
  - **Zone 3 (> 50 km)**: Deep Desert / Gaalsien Heart. Heavy military wrecks, Gaalsien convoys, full uncapped warfare.
- **Shield Generators**: 2 per faction (both types share the cap), station only. A siege on a player shield costs Siege Chips equal to its charge % and works only in Zones 2-3; an NPC shield (alliance Bases included) costs a flat 25 and can be sieged in Zones 1-3. Full rules: `server-context.md` §6.
- **Issue tracker (the hub)**: every GVK issue lives in `GV-Server-Mods/GVK-Settings`, including Kharak bugs in shared repos (`gh issue ... -R GV-Server-Mods/GVK-Settings`). Kharak-only repos have Issues disabled. Shared `GV-*` repos, plugins, MES and other people's mods have their own trackers, but agents file on the hub only (`owner-workflow.md` §3). Board: org project "GVK Server" (#1). Labels, Component field, season milestones and old-issue mapping: `Docs/agents/` in GVK-Settings.
- **GVK wiki** (`C:\Users\blayl\source\repos\gvk-wiki`, private; read `index.md` first): history, decisions and their reasons, season plans, detailed system pages, what the Steam guide gets wrong. This skill keeps the short current state; when a current fact changes, update both in the same session (rules in the wiki's `AGENTS.md`).

---

## Routing table

| Your task | Read first |
| :--- | :--- |
| Design or balance a gameplay system; answer a question about how the server works | [`server-context.md`](./references/server-context.md): §3 factions, alliances, NPC relations and reputation; §4 zones; §5 grid classes and core limits; §6 shields and sieges; §7 KOTH; §8 offline safezones and cleanup; §9 economy; §10 logistics (MnM, Grid Defender, beacons) |
| Season start, world build, admin commands, a Torch load failure | [`server-context.md`](./references/server-context.md) §11 |
| Write or review mod or Torch plugin C# | [`modapi-standards.md`](./references/modapi-standards.md) (start with its review checklist; §15 before writing any comment) |
| Edit an `.sbc` or ModAdjuster file; block recipes, build times, weapon or ammo costs; Kharak Arsenal ids | [`sbc-conventions.md`](./references/sbc-conventions.md): §1 SBC file layout; §2 XML quirks; §3 ModAdjuster (file skeleton, what an adjustment changes); §4 build times, weapon and ammo costs, Kharak Arsenal |
| Recolor a prefab or paint an NPC grid | [`faction-palette.md`](./references/faction-palette.md) |
| Write or change a README or a design doc in a GVK repo | [`readme-standard.md`](./references/readme-standard.md) |
| MES upstream issue, PR or review reply; an in-game test; a hub issue; renames; "publish <mod>" | [`owner-workflow.md`](./references/owner-workflow.md): §1 MES upstream, §2 in-game tests, §3 project rules, §4 Workshop publishing |
| A new public mod's first Workshop upload | [`first-release-checklist.md`](./references/first-release-checklist.md) |

### Neighbouring skills

This skill holds GVK's own facts and rules; load the framework skill alongside it.
- MES or RivalAI profiles: `se-dev-mes` (GVK's posting and test rules on top: `owner-workflow.md` §1-2).
- WeaponCore and CoreParts: `se-dev-weaponcore` (GVK block costs and Kharak Arsenal: `sbc-conventions.md` §4).
- Models, icons and MWM export: `se-dev-blender`.
- Ship Core Framework and Block Restrictions behaviour in general: `se-dev-shipcore`, `se-dev-blockrestrictions`.
- Mod C# in general: `se-dev-mod` and `se-mod-performance`; Torch plugins: `se-dev-torch`.
- Text players read (Discord, Steam, in-game, release notes): `elements-of-style`.

---

## Outside references

- **Steam server rules & gameplay guide**: https://steamcommunity.com/sharedfiles/filedetails/?id=2781522559 (the wiki notes where it is wrong)
- **Steam Workshop mod collection**: https://steamcommunity.com/sharedfiles/filedetails/?id=2650582206
- **Known solutions to common crashes or errors**: https://spaceengineers.wiki.gg/wiki/Modding/Reference/Known_Solutions_to_crashes_or_errors
- **SE modding references**: https://spaceengineers.wiki.gg/wiki/Modding/Reference
- **SBC CubeBlock definition notes**: https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/CubeBlock_Definition
