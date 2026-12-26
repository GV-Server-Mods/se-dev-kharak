# First release of a public mod

Go through this list before you tell the owner a new public mod is ready for its first Workshop upload, and report only gaps and decisions. It was written while Heavy Turret Mounts was prepared (2026-12-25). An item that already exists on the Workshop follows [`owner-workflow.md`](./owner-workflow.md) §4 instead.

**Tags**: [HARD] read in the game's code; the rest is the owner's preference, or practice from that one mod.

## 1. Compare with Keen's nearest block

Pick the vanilla block that does the same job. Compare the definition field by field, compare the model's dummies, and search `Content\Data` for its SubtypeId to find every list it is in.

- [ ] **Damage:** `DamageEffectName`, `DamagedSound`, `DestroyEffect`, `DestroySound`. Without them a broken block shows no smoke and makes no sound.
- [ ] **G menu:** a variant group for sizes, the same category tabs as Keen's block, and a `BlockPositions` entry. Without a position the block lands in the first empty slot from the top.
- [ ] **Assembler:** an entry in the `LargeBlocks` or `SmallBlocks` blueprint class, so the whole block can be queued.
- [ ] **Progression:** a `ResearchBlock` in the group that unlocks Keen's version.
- [ ] **Ports:** `detector_conveyorline_N` on a block with no inventory. With `detector_conveyor_N`, aiming at the port offers an inventory the block doesn't have.
- [ ] **Build stages** show only the ports and fittings the finished block has. A frame borrowed from another Keen block brings that block's ports with it.
- [ ] **Keen's shared lists stay Keen's.** An entry with Keen's full id replaces Keen's list and clashes with other mods [HARD, `MyDefinitionManager`]. To join a block limit group, add a `BlockTag` with Keen's SubtypeId and another TypeId. `ResearchGroups` has no such way in: leave it and tell the owner.
- [ ] **Names in every game language, by data:** `{LOC:DisplayName_X}` in the `.sbc`, and a `.sbl` plus `.resx` per language in `Data\Localization`, with only English marked `Default`. `<Language>` takes the game's codes (`de-DE`, `nb-NO`), not Keen's file names (`de`, `no`) [HARD, `MyLanguage.ConvertLangEnum`].
- [ ] **No script** unless the owner agrees: "I want to avoid custom scripts in the mod".

## 2. Fit for strangers' worlds

- [ ] Vanilla parts only, no Kharak components, and no required mod unless the owner wants it.
- [ ] Health, cost, mass, PCU and grind time balanced against vanilla. Kharak's own copy keeps its values unless the owner says otherwise.
- [ ] Tested alone, with every vanilla block it should connect to, and with WeaponCore if it should count as armor.
- [ ] Consoles: a mod with any `.cs` file stops the whole world from loading there [HARD, `MyScriptManager`]. That matters only for a mod.io release, which needs a copy without scripts.
- [ ] Anything taken from Keen's DLC or another author is listed for the owner to decide.

## 3. The page text

Load `elements-of-style`. Keep the text in `Docs/workshop-description.txt`, in BBCode.

- [ ] The first line is one plain sentence that sums up the mod, above any heading. Many mod lists show only that line, and a page that starts with a heading gets cut off there and looks amateur (owner, 2026-12-25).
- [ ] Next comes why a player would want it, with numbers from tests. Then: the blocks, what they do, questions, server owners, reuploads, credits.
- [ ] Written for players who know the game. One line lists the vanilla features the mod supports (build stages, LODs, variant groups, G-menu categories, recipes, research, block limits, paint and skins); how those features work is left out (owner, 2026-12-25: "This isn't the place to teach them").
- [ ] Every line tells the reader something new, once. Cut the obvious ("The tie-down loops are decoration") and the repeated ("ask me first; you need my permission").
- [ ] Each `[h2]` heading sits directly under the line before it. Steam adds its own space there, so a blank line only makes the page longer (owner, 2026-12-25).
- [ ] Answers what people will ask: more sizes, more variants, how it compares with vanilla. Ask the owner for each "will you add ..." answer.
- [ ] For server owners: block IDs, required mods, what it changes in the world, and the ModAdjusterV2 link for tweaks.
- [ ] The reupload rule is in the owner's words.
- [ ] The AI note is part of one Credits line, in the text and the README: "Made by Mike Dude, with help from AI tools on the modeling, code and translations." Name only what the tools did. A longer note reads like an excuse (owner, 2026-12-25).

## 4. The pictures

Keep them in `Docs/workshop`, numbered in page order.

- [ ] **Thumbnail:** one of the owner's own in-game screenshots with a short white Century Gothic Bold title and the round GV logo bottom right, checked at thumbnail size. Kharak server mods keep the standard thumbnail.
- [ ] **Extra pictures:** the thumbnail again as the first one (owner, 2026-12-25), then the owner's in-game screenshots.
- [ ] **Bonus:** a hero shot of the block or blocks, rendered in Blender with the game's textures (load `se-dev-blender`). Show it to the owner before it joins the set.

## 5. The upload

- [ ] Until the item exists, say "the Workshop text file", never "the Workshop page": the owner read that as already uploaded.
- [ ] The owner decides: GitHub repository or not, visibility, and the go. The publish script pushes a tag to `origin`, so later updates need the repository.
- [ ] The owner looks at the deployed copy in game: menu slot, assembler, smoke, explosion, paint.
- [ ] The owner uploads once from the game's Mods screen, then on Steam changes the title from the folder name (`Heavy-Turret-Mounts`) to the mod's name, pastes the text, and adds the extra pictures under Owner Controls, **Add/edit images & videos**. SEWT can replace the thumbnail and the description, but has no option for extra pictures.
- [ ] Copy the new `modinfo.sbmi` from `Mods\<ProjectName>` to the repo root and commit it. From then on use `Publish-GvkMod.ps1`.
- [ ] Record the item in the wiki.
