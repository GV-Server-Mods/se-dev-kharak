---
name: se-dev-kharak
description: >-
  Use this skill when developing, configuring, or balancing features for the GV: Deserts of Kharak (GVK)
  Space Engineers server. Authoritative guide covering Kharak server lore, factions, dynamic alliances,
  zone architecture (Z0-Z3), grid classes & point caps, siegable shields & siege drives, KOTH encounters,
  economy & scrap refining, ModAPI C# engineering standards (60 TPS, Havok/Clang mitigation, Torch PatchManager),
  SBC/ModAdjuster file conventions, and documentation budgets.
license: MIT
allowed-tools: Read
---

# SE Dev Kharak — GV: Deserts of Kharak (GVK) Engineering Guide

**Applies to Space Engineers version 1 on the GV: Deserts of Kharak (GVK) dedicated server.**

Engineering handbook, server context, ModAPI/Torch standards, and SBC/ModAdjuster conventions for GVK.

---

## Reference Links & Sources of Truth

- **Issue Tracker (Hub)**: All GVK issues live in `GV-Server-Mods/GVK-Settings`, including Kharak-specific bugs in shared repos (always `gh issue ... -R GV-Server-Mods/GVK-Settings`). Kharak-only repos have Issues disabled. Shared `GV-*` repos, plugins, MES and other people's mods have their own trackers, but agents never file there: hub only (`references/owner-workflow.md` §3). Board: org project "GVK Server" (#1). Labels, Component field, season milestones, and old-issue mapping: `Docs/agents/` in GVK-Settings.
- **Steam Server Rules & Gameplay Guide**: https://steamcommunity.com/sharedfiles/filedetails/?id=2781522559
- **Steam Workshop Mod Collection**: https://steamcommunity.com/sharedfiles/filedetails/?id=2650582206
- **Known solutions to common crashes or errors**: https://spaceengineers.wiki.gg/wiki/Modding/Reference/Known_Solutions_to_crashes_or_errors
- **Other useful SE modding references**: https://spaceengineers.wiki.gg/wiki/Modding/Reference
- **SBC CubeBlock Definition notes**: https://spaceengineers.wiki.gg/wiki/Modding/Reference/SBC/CubeBlocks/CubeBlock_Definition

---

## Core Engineering & Design Mandates

1. **Automated Enforcement (Zero "Trust Me Bro™" Rules)**: Always enforce server rules programmatically via code/ModAPI (auto-disabling illegal blocks, distance-based state overrides, damage filters). Never rely on written honor systems or manual admin inspection. If a rule exists, write code that makes violating it mechanically impossible.
2. **Sim-Speed & GC Optimization (Target: 60 TPS)**: Zero allocations in hot paths (`UpdateBeforeSimulation`), stepped 100-tick intervals for non-urgent checks, squared distances.
3. **Multiplayer Integrity**: Server-authoritative state (`IsServer`) with clean client synchronization.
4. **Defensive Coding**: Treat the SE engine with defensive rigor against Keen engine regressions, subgrid splits, entity lifecycle traps, and Havok solver saturation.
5. **Synchronized Steam Guide & Rules Mirroring**: Whenever changing or creating server rules, zone behaviors, block limits, or rebalances in code, notify the user so changes are mirrored into the Steam Guide and player documentation.
6. **Rule Simplicity & Low Cognitive Overhead**: Keep rules intuitive with minimal edge-case exceptions.
7. **Anti-Mod-Bloat Strictness**: Aggressively minimize adding new mod dependencies. Always prefer writing clean, lightweight C# scripts or XML overrides within `GVK_Settings` over pulling in heavy third-party mods.
8. **Every block has one limit owner**: A commit that adds or renames a block (or adds a mod with blocks to the collection) also adds its owner in the same commit: a Block Restrictions ban or station-only rule, a Ship Core group entry, or the free list in gvk-server-config `tools/block_owners.json`. A new core subtype also goes into the Beacon Limiter seed, the Essentials cleanup line, DePatch's core list and AutoBeacon. Then run `python tools/check_block_owners.py` in gvk-server-config; it must not report the block. Which layer owns what: gvk-wiki `wiki/systems/block-limit-ownership.md`.
9. **Keen is a company, not a person** (owner, 2026-11-22): Keen Software House, which makes Space Engineers. Write "Keen", "Keen's" or "Keen Software House", and "it" or "its" for it, never "he" or "his" ("Keen's icons", not "his icons"). The people are mod authors such as Digi, Zantulo and Enenra.
10. **C# comments say why, in one line**: every `.cs` edit in a GVK repo stays inside the Comment & Documentation Budget (`references/sbc-conventions.md` §5-6): read it before writing a comment, and trim your own additions to it before the PR (owner, 2026-12-18: "are you following any rules for how to apply and limit comments?").

---

## Quick Reference & Key Coordinates

- **Crossroads Tower (Origin)**: `GPS:Crossroads Tower:62495:28019:37195:`
- **Zones (MES spheres; ground-level distances from Crossroads Tower)**:
  - **Zone 0 (0 – 20 km)**: Safe Starter Hub. No damage to grids from any source; weapons and large production disabled (basic production works); non-siegable shields.
  - **Zone 1 (20 – 35 km)**: PvE & Salvage (Season 11). Small derelicts, weapons/drills enabled, large production disabled, no PvP in or out.
  - **Zone 2 (35 – 50 km)**: Contested Desert. Medium derelicts, large-scale production unlocked.
  - **Zone 3 (> 50 km)**: Deep Desert / Gaalsien Heart. Heavy military wrecks, Gaalsien convoys, full uncapped warfare.
- **Shield Generators**: 250m radius, 1W power, non-siegable in Z0 (all) and Z1 (player shields), siegable in Z2–Z3; both types (`SafeZoneBlock`, `SafeZoneBlockReskin`) share 2 per faction, station only (30-min drain, 15-min recharge, Siege Chips equal to the charge %, 100 at full).
- **KOTH Sites**: Khar Toba (Z3, small 50+/large 100+), Kalash Site (Z3, small grids), Crashed Starship (Z3, just inside the sphere; small rovers), Scraptown (Z3, on foot). 3 km thruster shutoff at Crashed Starship and Scraptown; large-grid power off at Kalash, Crashed Starship and Scraptown.

---

## Modular Reference Library (Progressive Disclosure)

Read the specific reference document needed for your current task:

| Reference Document | Key Topics Covered |
| :--- | :--- |
| **[references/server-context.md](./references/server-context.md)** | Factions, dynamic alliances, zone details, grid classes (UPs/MPs), siege mechanics, KOTH encounters, cleanup cadence, economy (CUs/RUs/scrap), custom logistics (MnM, pipelines, static drills, Grid Defender, dynamic beacons), alliance territory sizes and NPC faction relations, season operations (world build, sandbox switches, SEDB). |
| **[references/modapi-standards.md](./references/modapi-standards.md)** | Physics/Havok/Clang mitigation, 60 TPS sim-speed, multiplayer sync, Torch PatchManager vs Harmony, zero empty catch rule, SE type system, DamageSystem hot-path, memory leaks, PCU authorship, bitmap fonts, async disk I/O, Torch RPC, what Torch Concealment does to mod blocks. |
| **[references/faction-palette.md](./references/faction-palette.md)** | **Read before recoloring a prefab or painting an NPC grid.** How `ColorMaskHSV` stores paint (offsets from the color picker), hex-to-mask conversion, the owner's Kiithid palette with mask values (COALITION S'jet yellow, charcoal, off-white, orange, black running gear), other GVK colors in use (KHAANEPH brown, cargo stacks), the owner's paint mix, and how to recolor prefabs. |
| **[references/sbc-conventions.md](./references/sbc-conventions.md)** | SBC naming (`CubeBlocks_*.sbc` vs `GVK_*.sbc`), single `<SubtypeId>` rule, ModAdjuster folder layout & rules, DefExtAPI vs ModAdjuster, C# XML doc standards, Comment & Documentation Budget. |
| **GVK Wiki** (`C:\Users\blayl\source\repos\gvk-wiki`, private; read `index.md` first) | History, decisions and their reasons, season plans, detailed system pages, what the Steam guide gets wrong. This skill keeps the short current-state summary; when a current fact changes, update both in the same session (rules in the wiki's `AGENTS.md`). |
| **[references/readme-standard.md](./references/readme-standard.md)** | **Read before writing or changing a README or a design doc in a GVK repo.** The sections a README has, what keeps each one current, where other content goes, and the design doc front matter. |
| **[references/owner-workflow.md](./references/owner-workflow.md)** | **Read before any MES upstream post or in-game test.** When MES changes count as available, posting rules, issue/PR/review style, PR code comments, review commits; in-game test setup and the NPC Dev test world; zones, renames, hub issue and Steam guide rules; Workshop publishing with SEWT ("publish <mod>"). |
| **[references/first-release-checklist.md](./references/first-release-checklist.md)** | **Read before preparing a new public mod for its first Workshop upload.** What Keen's blocks have that a new one often misses, fit for vanilla worlds, the page text, the upload steps. |

