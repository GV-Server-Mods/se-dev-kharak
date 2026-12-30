# Versioning & Release Policy for se-dev-kharak

This project follows **Semantic Versioning 2.0.0** (`MAJOR.MINOR.PATCH`). 

To ensure consistency across human developers and AI coding agents, all future releases and tag updates must adhere to the rules outlined in this document.

---

## 1. Version Number Criteria

### A. PATCH (`1.0.0` ➔ `1.0.1`) — Bug Fixes & Documentation Polish
Bump the **Patch** number for backward-compatible bug fixes, coordinate corrections, and documentation polish.

**Qualifying changes:**
- Correcting typos, broken markdown links, or formatting glitches across `references/`, `SKILL.md`, and `README.md`.
- Minor clarifications or updates to existing rules, coordinate definitions, or guidelines without altering server balance paradigms or adding new reference sections.
- Minor corrections or syntax fixes to ModAPI/Torch C# code snippets in `references/modapi-standards.md`.
- Minor corrections to SBC / ModAdjuster XML snippets in `references/sbc-conventions.md`.

---

### B. MINOR (`1.0.0` ➔ `1.1.0`) — New Features & Expanded Coverage (Backward-Compatible)
Bump the **Minor** number when adding new capabilities, expanding server balance documentation, or introducing new reference guides without breaking existing workflows or repository structure.

**Qualifying changes:**
- **New Reference Guides**: Adding comprehensive guides for additional server systems or integrations in `references/` (e.g., custom logistics, KOTH mechanics, or economy).
- **Server Context Expansion**: Documenting newly added factions, dynamic alliance rules, new grid classes, or zone mechanics (Z0–Z3) in `references/server-context.md`.
- **New ModAPI & Torch Standards**: Introducing new engineering patterns, Torch PatchManager recipes, or Havok/Clang mitigation strategies to `references/modapi-standards.md`.
- **New SBC & ModAdjuster Conventions**: Adding new syntax templates, block definition patterns, or configuration rules to `references/sbc-conventions.md`.
- **New Automation Tools**: Introducing helper scripts or automation utilities for repository management or validation.

---

### C. MAJOR (`1.0.0` ➔ `2.0.0`) — Breaking Changes
Bump the **Major** number when changes break existing workflows, AI agent prompts, or repository structure.

**Qualifying changes:**
- **Repository Restructuring**: Moving, renaming, or deleting core reference files (`references/server-context.md`, `references/modapi-standards.md`, `references/sbc-conventions.md`) or top-level entrypoints that AI agents (Antigravity, Cline, Claude Code) rely on at fixed paths.
- **Major Server Architecture Paradigm Shifts**: Fundamental restructuring of the GVK zone architecture, complete overhaul of grid class UP/MP point systems, or breaking changes to how ModAPI standards or Torch PatchManager patches are designed.
- **Breaking Tool CLI Changes**: Renaming or removing command-line parameters in repository scripts that break existing automated workflows.

---

## 2. Release & Tagging Checklist

Whenever a release is cut, follow these steps sequentially:

1. **Pre-Flight Validation**:
   Verify that all markdown links, code blocks, and references are valid and consistent across `SKILL.md`, `README.md`, and `references/`.

2. **Commit Changes**:
   Stage and commit modified files using conventional commit messages:
   ```bash
   git add -A
   git commit -m "fix: correct coordinate typo in server-context guide"
   # or
   git commit -m "feat: add dedicated KOTH encounter reference guide"
   ```

3. **Tag the Release**:
   Create an annotated Git tag matching the new version:
   ```bash
   git tag -a v1.0.1 -m "v1.0.1 - Documentation polish and coordinate fixes"
   ```

4. **Push Commit and Tag**:
   ```bash
   git push origin main --tags
   ```

5. **Publish GitHub Release**:
   Use the GitHub CLI (`gh`) to publish the release with structured release notes:
   ```powershell
   & "C:\Program Files\GitHub CLI\gh.exe" release create v1.0.1 `
     --title "v1.0.1 — Documentation Polish & Coordinate Fixes" `
     --notes-file "path/to/release_notes.md"
   ```

---

## 3. Golden Rule on Published Tags
> [!IMPORTANT]
> **Never force-push or overwrite a published tag** once public users or automated agents have cloned or downloaded it. Doing so desynchronizes local git clones and breaks package references.
> 
> If a bug or omission is discovered immediately after release, publish a **Patch bump (`v1.0.1`)** rather than moving the existing tag.

---

## 4. Changelog

Record each release here, newest first, and tag it `vX.Y.Z`.

- **1.4.0** (2026-12-30): ModAPI standards: the game resets a grid body's collision quality without telling a plugin; a damage attacker can be a player's identity id, and a grind can come from a conveyor sorter; per-save Torch plugin state goes in the checkpoint's script variables; Torch patches that must come off again, and mixed patch priorities; nothing is concealed in the first 30 s. SBC conventions: what ToolCore's `NonFriendlyMult`, `Speed`, `WorkRate` and `CacheBlocks` do. Owner workflow: look for release gates before a publish. Server context: the relic ammo list calls the Falcon drone by its new name, the Marmot Gunship.
- **1.3.0** (2026-12-28): `SKILL.md` restructured around mandates, the facts every task needs and a routing table, with a sharper description. C# comment rules moved from `sbc-conventions.md` to `modapi-standards.md` §15, and the standards gained a review checklist. SBC conventions: ModAdjuster file skeleton and what an adjustment changes. Server context: player and NPC shield siege rules side by side (neutrals can't be sieged either), placing a coordinate in a zone by the spheres, and the KOTH plugin alone enforcing its zone rules since the old GVK_Settings scripts were published out. Faction palette: the paint SOBAN grids wear now. Owner workflow and server context: small updates. UI: HUD text only where the picture needs it.
- **1.2.0** (2026-12-27): new reference `first-release-checklist.md` for a mod's first Workshop upload. ModAPI standards: Torch patches on tiny methods never run, Havok rays miss a shape they start in, contact callbacks and their limit per grid, terminal controls and typed toolbar numbers, access to blocks without an owner, equip guards, dropped loops in client decompiles, GPS marker lifetimes, judging block damage by integrity, a projection hangs from its blueprint's first block, which grid link a docking makes, owner and builder after a paste, sphere steps that close, and a new section on reading Ship Core Framework from a mod (raw API, core counts at a restart, when the 30 s grace applies, projectors switched off by a removal). Server context: cores-first build order, relic ammo not sold in stores, the No Core shut-off, what Block Restrictions misses (unowned grids, group slots of a deleted grid). Kharak Arsenal ids for the Osiris and the Anubis. Owner workflow: one Publish card per project, merged workspaces removed, the `NoScripts` tag, test mods in the Mods folder only. Season operations: repairing a failed mod download.
- **1.1.0** (2026-12-20): new ModAPI standards: client plugin traps (a `MoveAndRotate` prefix needs a re-entrancy guard, camera patches stop updating in first person, a client writing Custom Data without access is kicked) and what Torch Concealment does to mod blocks (projectors off and not restored, block logic stopped while the entity and session components run). A core mandate: C# comments follow the comment budget, with no review or finding ids. Kharak Arsenal: `GVK_Weapons` is the only source of the public guns, and the Avenger's, Thor's and Apollo's block ids. Faction palette: the calibrated Ochre Yellow mask (0.090, -0.120, 0.414), the repainted wrecks, one Siege Cruiser left in the store. Server context: the MnM build and repair order; statics have no sandbox switches (`SpawnStaticTown` and `KOTHsEnabled` removed, every static spawns within 100 km). Owner workflow: MDK2 builds pass `-p:MdkInteractive=no`.
- **1.0.0** (2026-12-13): first tagged release. Covers the server context (zones, grid classes, KOTH sites, economy, story setting), ModAPI and Torch standards, SBC and ModAdjuster conventions, the faction paint palette and the owner's workflow (hub issues, Orca workspaces, Workshop publishing). Lessons added since 2026-12-07: a client cannot trust `fromServer`; MES upstream habits (contributing rules, -1 for off, spellings); block storage lost on save when two game logics share a block, and `MySync` wiring; respawned Safe Zone blocks keep a dead zone id; ModAdjuster replaces whole recipe lists and wipes a blueprint class; setk crashes do full vanilla damage (no Grid Defender); Kharak Arsenal block ids and the G-menu rules (text search ignores `GuiVisible` and variant groups, NPC copies stay Public).

