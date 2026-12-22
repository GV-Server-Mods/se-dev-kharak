# SBC & ModAdjuster Conventions and Documentation Budget

## 1. SBC File Layout Convention

### Naming
- `CubeBlocks_*.sbc` — Keen-named files. **Pure vanilla tweaks only.** Safe to diff against Keen's `Content\Data\CubeBlocks\` originals.
- `GVK_*.sbc` — GVK-original block definitions, plus any vanilla tweaks that are functionally inseparable (e.g., all beacons in one file).

### Folder Structure
```
Content\Data\
├── Cubeblocks\          (CubeBlocks — case-insensitive on NTFS, git-tracked as Cubeblocks)
│   ├── CubeBlocks_*.sbc   — vanilla tweaks
│   ├── GVK_*.sbc          — custom blocks
│   └── ...
├── Factions\
├── Game\
├── ModAdjuster\
├── Particles\
├── Prefabs\
└── *.sbc files at root    — flat, matching Keen's vanilla layout
```

### Design Notes
- **Why `CubeBlocks_` for vanilla tweaks**: Keen's own files use `CubeBlocks_<Category>.sbc`. Keeping that naming means you can diff your override against Keen's file of the same name during an update. If a file is named `CubeBlocks_Energy.sbc`, you know it only contains overrides of vanilla reactors/engines, never custom SubtypeIds.
- **Why `GVK_` for custom blocks**: Files prefixed `GVK_` are GVK's own blocks. No vanilla SubtypeId lives in a `GVK_` file. This makes it immediately obvious which files are safe to diff against Keen's originals and which are yours to maintain.

### Merge Rule
- Never mix vanilla tweaks and custom blocks in the same file. If a functional group genuinely needs both (e.g., beacons), it goes in `GVK_` to signal that it's not a pure vanilla override.

---

## 2. SBC Syntax & XML Deserialization Quirks

### Strict Single `<SubtypeId>` per `<Id>` Block
- In Space Engineers SBC definitions (`MyObjectBuilder_...`), an `<Id>` block must contain strictly one `<TypeId>` and one `<SubtypeId>`.
- Stacking multiple `<SubtypeId>` elements within a single `<Id>` block causes Keen's XML deserializer to silently discard all subsequent `<SubtypeId>` entries, registering only the first.
- **Symptom**: Secondary definitions, actions, triggers, or components fail to load at runtime with missing profile errors (e.g., MES reports `Could Not Load Action Profile From Trigger: : [SubtypeId]`).
- **Rule**: Every distinct definition, component, trigger, or action MUST be encapsulated within its own standalone `<EntityComponent xsi:type="...">` (or `<Definition xsi:type="...">`) block with its own dedicated `<Id>`. Never combine multiple `<SubtypeId>` tags inside a single `<Id>` block.

### Component `Count` Caps at 65,535 [HARD]
- A block's `<Component Subtype="..." Count="..."/>` is read as a `ushort` (`MyObjectBuilder_CubeBlockDefinition.CubeBlockComponent.Count`), so one entry holds at most 65,535.
- **Symptom**: a larger value throws `OverflowException: Value was either too large or too small for a UInt16` in the definitions read, and the game skips the **whole mod** at world load with `MOD_CRITICAL_ERROR ... MOD SKIPPED, Cannot load definition file`. The file it names is just where the loader stopped, not the one at fault: search `SpaceEngineers.log` for `Exception during objectbuilder read` for the real error.
- **Rule**: for more than 65,535 of one component, split it into several entries of the same subtype (vanilla repeats subtypes the same way). Before a build, check that no `Count` is above 65,535.

---

## 3. ModAdjuster File Layout Convention

ModAdjuster files (`.xml`) follow the same Keen-mirroring structure as SBC files, with subfolders matching Keen's vanilla `Content\Data\` layout.

### Folder Structure
```
Content\Data\ModAdjuster\
├── ModAdjusterFiles.txt
├── CubeBlocks\                    (matches Content\Data\Cubeblocks\)
│   ├── CubeBlocks_*.xml           (vanilla block tweaks)
│   └── CubeBlocks_*.xml           (mod block adjustments - name the source mod)
├── Game\                          (matches Content\Data\Game\)
│   └── SessionComponents_*.xml
└── *.xml at root                  (flat, matching Keen's vanilla layout)
    ├── Components_*.xml
    ├── PhysicalItems_*.xml
    ├── BlockVariantGroups_*.xml
    └── VoxelMaterials_*.xml
```

### Naming
- **Subfolder paths in `ModAdjusterFiles.txt`**: Use backslash separators (e.g., `CubeBlocks\CubeBlocks_Thrusters.xml`). ModAdjuster resolves these via string concatenation: `"Data\\ModAdjuster\\" + name`.
- **File naming**: Mirror the SBC convention — `CubeBlocks_*.xml` for block adjustments, `Components_*.xml` for components, etc. When adjusting another mod's blocks, name the file after the source mod (e.g., `CubeBlocks_MESNpcThrusters.xml` for MES NPC thruster tweaks).
- **Vanilla vs mod adjustments**: Files adjusting vanilla definitions stay at root or in the appropriate subfolder. Files adjusting third-party mods get a suffix naming the source mod (e.g., `Components_ZoneChips.xml` for Kamikaze siege-drive economy, not `Components_Economy.xml`).

### Key Differences from SBC Files
- **Extension**: ModAdjuster files use `.xml`, not `.sbc`.
- **List file**: All adjustment files must be listed in `ModAdjusterFiles.txt` with their relative paths from `ModAdjuster\`.
- **No GVK_ prefix**: ModAdjuster files don't use the `GVK_` prefix — they're always adjustments to existing definitions, never new blocks.
- **DefExtAPI files are NOT ModAdjuster files**: Files containing `<ModExtensions>` with `<ModComponents>` and `<GameLogicComponent>` entries are Definition Extensions API files, not ModAdjuster files. These attach gamelogic and custom properties to definitions via `DefinitionExtensions.txt` at the Data root, not through ModAdjuster. The `<ModExtensions>` content looks similar to ModAdjuster adjustments but goes through a completely different pipeline (Draygo's DefExtAPI mod, workshop 2756894170). Never move DefExtAPI files into the ModAdjuster folder — doing so causes ModAdjuster to attempt deserializing them as definition adjustments, which leads to NREs when the definitions resolve to unexpected types.

### What an Adjustment Changes [HARD]
Read in ModAdjuster V2 (Workshop 3017795356, updated 2026-11-17), `Data\Scripts\Adjuster\`:
- **Load order against `.sbc` mods doesn't matter**: adjustments apply in `LoadData()`, after the game has loaded every mod's definitions (`Session\ModAdjuster.cs:29-38`). Between two ModAdjuster mods that change the same definition, the later one in the world's mod list wins (`:50-66`).
- **Existing definitions only**: an `Id` the game hasn't loaded is skipped, logging `Failed to find definition` (`:215-232`). New blocks, items and `_NPC` variants go in a `.sbc`.
- **`<Components>` replaces the block's whole list**: write every component, not just the changed one. Integrity, mass, critical and ownership points and build stages are recomputed. The weld time stays the same unless `<BuildTimeSeconds>` sets it (`Definitions\Blocks\CubeBlock.cs:362-417`); for GVK blocks, take it from the weld-time formula (§4).
- **`<Prerequisites>` replaces the blueprint's whole recipe**, and a new ingredient is added to the input filter of every production block that has the blueprint, so assemblers accept it (`Definitions\Blueprints.cs:42-54`, `Session\ModAdjuster.cs:136-152`).
- **`<BlueprintClassEntries>` empties the class first**: the first entry for a class, from any ModAdjuster mod, removes every blueprint already in it (`Session\ModAdjuster.cs:279-280`), so the tab ends up holding only ModAdjuster's entries. To add a blueprint to a shared tab (`Ammo`, `GVKEliteAmmo`, a vanilla class), put the `<Entry>` in a `.sbc` `<BlueprintClassEntries>` instead.

---

## 4. Other Mod Details & Cross-File Integrity

- When working with Space Engineers mods, always suggest when changes need to be made on related `.sbc` files for things like `BlockVariantGroups`, `BlockCategories`, `BlueprintClasses`, `Components`, `EntityComponents`, etc., so that block changes are fully implemented across all gameplay mechanics.
- **GVK_Weapons block build times follow the weld-time formula** [HARD, `GVK_Weapons/tools/apply_build_time.js`; no other GVK repo has this tool yet]: `BuildTimeSeconds = max(5, round(block integrity / 750))`, where integrity is the sum of the components' integrity. In GVK_Weapons, `node tools/apply_build_time.js --check` lists blocks off the formula and the script without `--check` rewrites them. After changing a block's components, take its build time from the formula. Don't copy or scale another block's time, and don't offer the owner a time off the formula without saying it breaks it. (The owner once picked 9 times another block's build time, then chose the formula value once told, 2026-11-07.)
- **GVK weapon components scale with block size** [HARD, the owner's Weapon Studio workbook `GVK Ship Weapon Scales Kharak.xlsx`, Calculations tab; no repo tool yet]. Use it when a weapon's size changes or a new weapon takes an existing one's recipe (the owner, 2026-11-26, for Keen's torpedo launcher replacing the Crusader):
  1. **Size** = the block's volume in large-grid cells (small-grid cells ÷ 125): a large 1x2x3 is 6, a small 2x2x10 is 0.32.
  2. **Target integrity** = a straight line through (0.032, 2,500) and (1, 25,000) below size 1, and through (1, 25,000) and (125, 400,000) from 1 up, rounded. The end points are the smallest and largest weapons in the workbook.
  3. **Each component's new count** = its share of the old recipe's integrity × target integrity ÷ that component's integrity, rounded up to 2 significant figures (whole numbers below 100, tens below 1,000, hundreds above). Prototech components (Panel, Circuitry) keep their counts and are left out of the shares.
  4. **Build time** = the weld-time formula above, from the finished block's integrity with the Prototech components counted (`apply_build_time.js`). The workbook's own build time column uses the target integrity without Prototech; don't use it (owner, 2026-11-26, after it gave the torpedo launcher 53 s against the formula's 55 s). Component integrities: `GVK_Weapons/studio/data/components_data.js`.
  - Example: the Crusader recipe at the torpedo launcher's sizes gives large 55 steel plates (first) / 22 metal grids / 11 large tubes / 110 motors / 14 interior plates / 220 computers / 220 construction / 220 steel plates (last), target integrity 40,121, block integrity 41,380 with Prototech, 55 s; small 13/6/3/26/4/51/51/51, target 9,194, block 9,855, 13 s (GVK_Weapons `CubeBlocks_Missiles_Torpedoes.sbc`). The workbook's old sizes reproduce the Crusader's own counts exactly.
- **Kharak Arsenal** [owner, 2026-12-15, hub GVK-Settings#871; ids 2026-12-13, #869]: Kharak Arsenal is the public weapons mod made from Kharak's guns. GVK_Weapons is their only source: each gun lives there with Kharak's values (Prototech parts, `*Gatling*` style names, variant groups) under the SubtypeId `KharakArsenal_<Name>` (`KharakArsenal_SentinelTurret`; `KharakArsenal_AvengerTurret` from hub #868, 2026-12-16; `KharakArsenal_ThorTurret`, the Hurricane renamed, from hub #876, 2026-12-16; `KharakArsenal_AnubisTurret`, the new Apollo, named the Anubis since 2026-12-21, from hub #866, 2026-12-19; `KharakArsenal_OsirisRailgun`, the Artemis renamed, from hub #849, 2026-12-21), and Kharak Arsenal's `tools/Export-FromServerPack.ps1` generates the public mod from it: it copies the guns on its export list with their CoreParts definitions, helpers, ammo, sounds, particles, materials, models and icons, and the magazines a gun lists as its own with their ammo definition and blueprint (vanilla magazines stay vanilla, since GVK_Weapons redefines some; Kharak's `GVK_RUs` ingots come off the blueprint), applies one checked-in public-changes file (Prototech parts removed, public names, vanilla G-menu tabs), and keeps only the player blocks' mounts. Its `-Check` mode fails on drift. Kharak never loads Kharak Arsenal: the same ids twice clash, and gvk-server-config `check_block_owners.py` reports it as a banned mod in the server's mod list. So fix a gun in GVK_Weapons and rerun the export; nothing in GVK_Settings (ModAdjuster, tab scripts) touches Arsenal blocks. The `KharakArsenal_` prefix keeps a public block from sharing an id with another mod's block (the Sentinel's old id came from Akiad's weapons mod). When a gun takes its Arsenal id, GVK_Weapons keeps a hidden legacy block on the old id: Kharak's parts, build time and name, `GuiVisible` false, the gun's model, mounted as another `MountPointDef` on the gun's WeaponCore definition (one definition serves the player and legacy ids, and the NPC id too when the NPC copy fires the player's ammo; WeaponCore keys its registry by block SubtypeId, so the same PartName on several blocks registers once per block, `SessionInit.cs` 341). An NPC copy on NPC ammo gets its own definition, same PartName (`OsirisRailgun_NPC`): built from the player one, it replaces the whole `MountPoints` array with the NPC block, or the legacy block would mount twice, once on NPC ammo. The legacy block stays on the player definition. The NPC copy takes the same prefix plus `_NPC` (`KharakArsenal_SentinelTurret_NPC`), with no legacy block for its old id, and NPC and prefab content swaps to the new ids with no backwards compatibility (owner, 2026-12-13). Kharak's G-menu group, ShipCore groups and the AutoRangeBeacon config name the new player id; ShipCore groups and the AutoRangeBeacon config keep the old one for grids that still hold it, and the MES NPC replacer swaps only the new player id to the NPC id. Block Restrictions stay as they are: the legacy block is not banned. The legacy block goes at a season wipe. **G-menu rules [HARD, decompiled `MyGuiScreenToolbarConfigBase.AddCubeDefinitionsToBlocks`, `MyBlockVariantGroup.Postprocess`]:** the text search lists every Public, enabled block whose name matches, one icon per `BlockPairName`, and ignores `GuiVisible` and variant groups (a group overwrites `GuiVisible` anyway: it shows its primary block, sets `GuiVisible` true on it and false on the rest). The primary is the first listed block whose `BlockPairName` has a block for every grid size (`CreateBlockStages` moves that pair to the front), else the first listed: the Railguns group lists the Anubis first, but the Osiris and the small Ares share pair `Railgun`, so the Osiris leads it; a `StrictSearch` tab draws every listed block as its own icon. So a hidden legacy block needs `Public` false (grids, blueprints and projections still load non-Public blocks; Block Restrictions makes terminal blocks Public again for an admin, so also keep the search word out of its name). NPC copies stay Public on purpose: Block Restrictions bans them for players, so a search shows the NPC Sentinel beside the player one, like any NPC gun. A block Kharak puts in a variant group stays out of every tab list: the GVK_Weapons copy lists it in none, and the export adds the vanilla tabs for the public mod only (tabs merge, never shrink, so a loaded mod's tab entry can only be removed from a script). **Pair names [HARD, decompiled `MyDefinitionManager.InitBlockGroups`]:** one block per grid size per `BlockPairName`, the last loaded wins. A public gun on a vanilla pair name steals that size switch (vanilla Large and Small Railgun share `Railgun`, so the Small Railgun would switch to the Osiris), so the public-changes file gives it its own (`KharakArsenal_OsirisRailgun`); Kharak keeps `Railgun`, as GVK_Weapons moves vanilla LargeRailgun to `LargeRailgun`. Check each new Arsenal gun's pair name against vanilla's. (A non-Public weapon would need a MES `[MES Weapon Mod Rules]` profile with `[AllowIfNonPublic:true]`, or the weapon randomizer skips it; NPC copies avoid that by staying Public.)
- **GVK ammo blueprints follow the ammo cost method** [HARD, `GVK_Weapons/docs/design/ammo-cost-method.md`, run by Weapon Studio's Ammo Logistics tab and checked by `tests/test_ammo_cost.js`; owner, 2026-12-06, hub GVK-Settings#852]. Price = 0.5 SC × Priced Damage × Price Tier (2 significant figures); recipe worth 3 × price; Priced Damage weights missiles' own damage and flak and drone fragments by a hit chance. Relic ammo pays 75% of the recipe's value in RUs, counted at the RU value, and 25% in ingots (owner, 2026-12-06; the retired workbook counted RUs at the CU value, which gave about 7.5%). Weapon Studio is the source of truth; the weapon scales workbook is retired and kept for reference only, so don't take ammo costs from it. Price a new or changed magazine in the Studio, never by scaling another blueprint, and don't change a live price or recipe without the owner. A magazine that several ammos share is priced on one Reference Ammo (Curation `referenceAmmo`): the flak shell (`MediumCalibreAmmo`) on its Impact mode (owner, 2026-12-06, hub GVK-Settings#845).

---

## 5. C# Code Documentation & IntelliSense Standards

- Always write XML-style documentation comments (`/// <summary>`, `/// <param>`, `/// <returns>`) on all classes, structs, enums, public/internal methods, constructors, and key properties across all C# projects (Torch plugins, game mods, and PB scripts) — but keep each doc within the length budget below. Short and complete beats long and ignored.
- Ensure XML summaries explain the practical purpose of the component or method, describe any parameter units (e.g. m/s, frames, meters), and note any Keen/engine quirks or workarounds being addressed — in as few lines as the budget allows.
- Keep internal/inline `//` comments focused on non-obvious algorithms, edge cases, and performance considerations, within the budget.

---

## 6. Comment & Documentation Budget (Anti-Bloat Rules)

Comment bloat compounds: every AI agent pass historically added prose on top of prior prose, pushing worked files past 30% comment lines. These rules cap that. Violations get trimmed on sight.

- **Comments explain "why" for non-obvious logic only.** Never narrate *what* the adjacent code does, and never narrate *history*. No "Previously this did X", no `// FIX:` story paragraphs, no review or finding ids (`// C4:`, `U5`), no bug-narrative essays, no dated changelog comments ("removed 2026-08"). Bug history belongs in git commit messages; design discussion belongs in README.md, not the .cs file.
- **XML doc budget**: `<summary>` max 3 lines for methods/properties/fields (1-2 preferred); max 6 lines for classes/enums. `<param>`/`<returns>`: one short line each, and only when the name doesn't already say it.
- **Inline comment budget**: single-line `//` comments preferred. Multi-line block comments or banner rulers (`// ----`) only for genuine multi-step algorithm warnings, and at most one per method.
- **Cross-system dependency comments are the one mandatory exception**: any code whose correctness depends on another system (MES spawn configs, other GVK scripts, plugin settings, SBC definitions) always gets a one-line inline comment, e.g. "Friendly NPC structure protection lives in GVK_Derelicts MES config - do not remove this allow." These are never trimmed away.
- **Redundancy ban**: if the comment restates the code line it sits on (`info.Amount = 0f; // block PvP`), delete it unless it adds units, a quirk explanation, or a dependency warning.
- **Agent behavior - the teeth**: When modifying existing code, agents must NOT expand, re-word, or add to existing comments unless the logic change makes them wrong. Trim opportunistically: any comment touched during an edit must comply with this budget. Treat the budget as a hard ceiling - if a summary needs more lines to be clear, the method probably needs splitting, not more prose.
- **Design rationale relocation**: design discussion longer than the budget that is still worth keeping goes into a "Design Notes" subsection for that script in the repo's README.md.

