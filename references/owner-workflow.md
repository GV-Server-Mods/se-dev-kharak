# Owner Workflow: MES Contributions, In-Game Tests, Project Rules, Workshop Publishing

How the GVK server owner wants upstream MES work, in-game tests and GVK project decisions handled. These rules apply on top of the `se-dev-mes-contributing` and `se-dev-mes` skills, and win where they differ. `se-dev-mes-contributing` belongs to VillanorSE: never edit it; record changes here instead.

---

## 1. MES Upstream Contributions

### When an MES change counts as available
- **Merged into MeridiusIX master is enough.** GVK content may rely on it, and the `se-dev-mes` tag cache and docs may include it, labelled "master after <version>". It doesn't have to be on the Workshop yet.
- **Never build on an unmerged PR or fork branch**, in GVK content or in `se-dev-mes`. Rebuild the tag cache from `upstream/master`, not from the local clone's current PR branch.
  - Exception, only when the owner names the PR: GVK content may use it while it waits, and the local MES clone must run a branch that has it. Now: none (MES #453, `LimitPitchTurning`, merged on 2026-10-26). Add the PR here while it waits, remove it once it merges.
- When GVK content needs a master-only change, say so in the commit or README note: a server on the Workshop MES won't have it until the next release.

### Posting
- Draft first. Nothing goes upstream (issues, comments, PRs, review replies) until the owner says "post it". A comment about the evidence is not approval.
- Settle ambiguous causes with a code check, not an in-game test, then report and wait.
- **Walk the contributing rules before the owner sees a draft.** Load `se-dev-mes-contributing`, go through each of its rules for the post type (issue, PR, review reply), and list every rule with its result under the draft. Loading the skill while writing isn't the check (owner asked "did you use the contributing check?" on MES #480, 2026-12-06, and again on #483, 2026-12-08).

### Issue, PR and comment text
- **Light on code**: two or three code permalinks per post at most, and no more than a couple of backticked snippets in one sentence. A short snippet of the proposed change is fine.
- **Short**: about 100 words for an issue, one sentence per point (problem, link, sibling link, seen in game, fix plus severity, PR offer).
- **Titles** are short and named for what a modder sees, not code internals ("RecolorGrid action can fail after part of the grid breaks off").
- **Bullets** are one short line each. If a point needs several sentences, give it a plain sentence after the list. Never put a permalink inside a bullet.
- **Write for a maintainer who wasn't part of the test**: name the target and setup up front ("with my character as the target"), not "the grid's side of me".
- **Plain language** over precise jargon: one sentence per difference the reader needs ("rounds both colors to 3 decimals, so a typed 0.333 matches a block saved as 0.333333343").
- Backtick the tags the reader needs to spot; leave repeats plain.
- In a comment on someone else's issue, leave links out when the explanation already makes the point.
- Separate the smallest fix from your preferred one when proposing more than the minimum ("The smallest fix would be X. I'd propose this instead: ...").

### PR code
- **No new comments** unless they continue a pattern the file already has (e.g. the `//TagName` line above each tag parse); enenra dislikes comments in code. Put the reasoning in the PR description.
- **Never delete existing comments**, including commented-out code, unless the code they describe is gone.
- **Keep the diff minimal**: gate existing code in place with a flag instead of moving blocks. (MES #449 went from 17+/38- to 8+/1- this way.)
- Check before committing: `git diff master..HEAD | grep "^[+-].*//"`.
- **Off is -1**: a numeric tag that can be switched off defaults to `-1`, and each bound is gated on its own with `>= 0` (like `MinAccumulatedDamage`/`MaxAccumulatedDamage` in `ConditionProfile.cs`), never a large number standing for "no limit" (enenra on MES #484, 2026-12-08).
- **Correct spellings in anything MES writes**: templates, wiki text and new tags use the correct spelling (`Persistent...`), as enenra asked on MES #483 (2026-12-08). Check the profile's parser first: an `[MES Event]` still reads only `[PersistantConditionIds:]` (`EventProfile.cs`, master `8be6d64`), so a template switches only once that parse exists.

### During review
- Answer review comments with **new commits and a normal push**. Don't rebase or force-push while GitHub shows the PR as mergeable: it marks the maintainer's threads outdated and breaks "changes since your last review". Squashing before the first review is fine.
- Reply to each thread, resolve it, then re-request review. Re-requesting only works from the GitHub website (the circular arrow); the API refuses for this account.

---

## 2. In-Game Tests (MES)

- **Confirm the deployed copy first.** GVK repo edits only reach the game after an MDK2 build to `%APPDATA%\SpaceEngineers\Mods` (`dotnet build -c Release -p:MdkInteractive=no`: the switch keeps the build from starting MDK2 Hub and adding the project to its list; owner, 2026-12-20); check the deployed files have the change before handing over a test. The local MES clone is live without a build.
- **A test mod goes in the Mods folder and no further**: deploy it, give the owner its name in the mod list, and let them add it to the save they pick. Edit a save's mod list only when the owner names that save (owner, 2026-12-23: "why did you inject it into the game save without asking. I wanted to add it myself in the mod list screen to a DIFFERENT save.").
- **Deploy while the game is open, unless someone else is working on that mod** or the owner says they are testing it right now; say when it went out and that the world needs a reload to pick it up (owner, 2026-12-23: "no other work is going on with this mod so who cares if the game is running. I'm not going to exit the game every time you want to deploy a mod update").
- **Follow `se-dev-mes` `references/testing_and_debugging.md`**: `/MES.IGGB` and `/MES.Debug.DrawPaths` first, then `[DebugMessage:]`, then logs. Give a pass/fail the tester can read (a GPS or IGGB value that must match, a chat line), not "it seems to follow".
- **Reuse production autopilots and behaviors** for test grids; only build a test profile when the test is about that profile.
- **Nearby test spawns**: a test-only spawn group with `[DroneEncounter:true]`, `[AdminSpawnOnly:true]` and Min/MaxDroneDistance spawns a few hundred metres away; `PlanetaryInstallation` lands about 5 km away. A test spawn group that only reuses production behaviors goes in the repo's `Content/Data/Encounters/Test/GVK-Test-SpawnGroups.sbc` (admin-only, so it ships harmlessly and survives builds). Test-only profiles, triggers and behavior edits (`ZZ-Test-*.sbc`) and uncommented `[DebugMessage:]` lines go in the deployed copy only: MES posts debug messages to every player's chat, and every grid on that behavior would send them. Any local build replaces the deployed copy, including the Stop hook's build at the end of a turn that changed `Content/`, so re-apply them after each build and re-check right before handing over a test.
- **Minimise reloads**: put every case that needs the same config into one load, and include a control (a profile left at the old value) where it costs one extra spawn.
- **Test world "GV Kharak S11 NPC Dev"**: Space Cargo Ships, Random Encounters and Boss Encounters have EnableSpawns false (Drone Encounters and Planetary Cargo Ships are on). Enable a type with `/MES.Settings.<Type>.EnableSpawns.true` and turn it off after. A test group's Frequency is multiplied by 10 and rounded, so use `1.0` (under `0.05` never spawns, even by name). Verify every chat command against `ChatMessage.cs`. The world has many other NPCs; `/MES.Debug.RemoveAllNpcs` clears them (destructive, offer it as optional). Admin Invulnerable (not Untargetable) keeps the tester alive as a target.
- **WeaponCore ignores vanilla `<TargetingGroups>`** (it picks subsystem targets by block class). Every local MES world also loads WeaponCore, so vanilla targeting needs a fresh vanilla + MES world.

---

## 3. Project Rules

- **Zones**: the `[MES Zone]` profiles in GVK-Derelicts (`GVK-Universal-Zone.sbc`) are the source of truth for Z0-Z3. The zone nav HUD and any other display follow them; when they disagree, change the display.
- **Kharak's geometry**: the planet (`PertamKharak`) has its corner at 0,0,0 in the save and 65536 m voxel storage, so its centre is exactly (32768, 32768, 32768); radius 30 km, hills +/-5%. Use that centre for any latitude, longitude or altitude math. GVK_Settings once used a hand-measured (33032, 32396, 32074), about 820 m off, which put map markers up to 1.5 km out (fixed in GVK_Settings 9f48b21). The satellite map texture `KharakMercator1080.dds` is equirectangular, its left edge a quarter turn (`MAP_LON_SHIFT` 0.25) round from -X.
- **Nav HUD site markers**: GVK_Settings `GvkKnownSites` (`ModScripts/GVK_SiteStatus.cs`) marks static encounters by spawn group SubtypeId (Base Sites by the `GVK-Alliance-PresetBases-Site-SpawnGroup-` prefix) and reads their `[StaticEncounterCoords:]`. Renaming, adding or removing a trade station, Supply Depot, Carrier or Base Site spawn group in GVK_Derelicts means updating that table; a missing entry only logs `Known sites: no usable spawn group` once. The server's site status (who holds each site) finds a grid at the site's coords, and an alliance Base as a static non-UNKN NPC grid within 600 m of its Base Site, so moving a Base's CustomSpawn distance past 600 m breaks it. The territory rings read the zone profiles `GVK-Alliance-Zone-<tag>` and the `<tag>_Tier` counter (km) the Influence ladder writes beside each zone resize: a ladder action that resizes a zone without setting its Tier, or a renamed zone profile, leaves the ring at the old size.
- **No relative dampening on aircraft escorts**: `[EscortUsesRelativeDampening:]` stays `false` on aircraft autopilots. With it on, a wing that passes its slot turns around and flies backwards to reach it, which looks ridiculous (decided around 2026-10-18).
- **Server not in production** (as of 2026-10-11): rename spawn groups, behaviors, prefabs and IDs outright, with no legacy aliases or "next wipe" deferrals. Mention a real save-compatibility consequence in one line if it matters for launch. Re-check only if the owner says the server is live.
- **One workspace per hub issue** (owner, 2026-12-05; replaces the main-only rule): in GVK mod and Torch plugin repos each change gets its own Orca workspace and branch off `main`, linked to its hub issue by URL, and lands through a pull request. The Orca card moves `todo`, `in-progress`, Testing (`--workspace-status status-5`, waiting on the owner's in-game test), `in-review` (pull request open), Publish (`status-6`), `completed`. One Publish card per project (owner, 2026-12-27): once a change is merged its workspace is removed (AGENTS.md §7), and while it waits on a release the card of the mod's **main folder** sits in Publish, then goes to `completed` after the release. A main folder is never removed. Agents may merge small pull requests once checks pass (docs, tests, tooling, or a value the hub issue settled exactly); the owner merges the rest. The wiki and the owner's skill repos stay on `main` with no pull requests; GV_MnM keeps `mnm-quick-fixes`; repos the owner doesn't own (GV-AutoRangeBeacon) need the owner's diff review first.
- **Bring a new workspace up to GitHub before reading its code**: `git fetch origin`, then `git merge --ff-only origin/main` (it has no commits yet, so nothing can clash). A workspace made from the checkout's own `main` starts wherever that `main` was last pulled: on 2026-12-13 four new ones (GVK_Weapons, GVK_Settings, GVK_Derelicts, gvk-server-config) were 1 to 2 commits behind, and the first search still found a player turret that a merged pull request had moved [SOFT, seen once in four repos].
- **Hub issues**: record a settled decision on its issue in the same session (comment or tick the box). Add every player-facing change to the season's Steam guide issue (Season 11: GV-Server-Mods/GVK-Settings#645) and say so in the reply.
- **Other people's mods: hub only** (owner, 2026-12-05). A bug or request in a mod or project the owner doesn't own (another author's `GV-Server-Mods` repo such as Merii's GV-AutoRangeBeacon, or any third-party mod) goes on the hub (`GV-Server-Mods/GVK-Settings`) and nowhere else. MES findings go on the hub first too; the owner later posts them to the MES repo or raises them on Discord. Draft for the mod's own repo only when the owner asks, and never post there. (On 2026-11-12 a triage agent opened GV-AutoRangeBeacon#1 and #2 in Merii's repo, and Merii dislikes AI-written work.)

---

## 4. Workshop Publishing (SEWT)

When the owner says "publish <mod>", update its existing Steam Workshop item with `~/.agents/tools/sewt/Publish-GvkMod.ps1` (SEWorkshopTool 0.7.20, linked to the game's Bin64; owner, 2026-11-21). The script builds with MDK2, checks the deployed copy, runs SEWT's compile check and pushes with `--update-only`, so it never creates an item and keeps visibility, tags and the description as Steam has them.

1. Run `Publish-GvkMod.ps1 <repo or project>` (a dry run). It stops on uncommitted or unpushed work, a stale deployed copy, a missing thumbnail, a missing Workshop ID, or a SEWT failure, and lists the commits since the item's last Workshop update.
2. Draft the change note from those commits, for players: load `elements-of-style` first. Only what players see or feel; no file, script or subtype names, commit SHAs or issue numbers. Steam BBCode: `[list][*]...[/list]`, one line per change. Write it to a UTF-8 file (no BOM) outside the mod folder.
3. Show the owner the dry-run summary (item, visibility, tags) and the note, and wait for "go". The owner's go covers that note and that commit only.
4. Run it again with `-Message <file> -Go`. It tags the commit `workshop-<yyyyMMdd-HHmm>` and pushes the tag.
5. Log it in the wiki (`log.md`: `publish | <mod> | Workshop <id> @<sha>`) and give the owner the item link.

- **The dry run still builds**, so it overwrites `Mods\<ProjectName>`, which may be the build the owner is testing; only the Steam upload is dry [HARD, `Publish-GvkMod.ps1` section 2]. `-SkipBuild` runs the other checks on the copy already deployed, but no longer proves it matches the commit: compare the two first. `-AllowDirty` skips both the uncommitted and the unpushed check.
- `-Visibility Public` (or `Unlisted`, `FriendsOnly`, `Private`) changes visibility, only when the owner asks. Never suggest making an unlisted GVK item public: they borrow other authors' content and stay unlisted under fair-use agreements with those authors (owner, 2026-11-21). SEWT can't rename an item; titles are edited on Steam.
- **When a mod gains its first script, publish with `-RemoveTags noscripts`** [HARD, `MyWorkshop.cs:541-557`]. The game's own publisher tags a mod without scripts `NoScripts`, and SEWT keeps old tags, so the tag would stay. Scripts still run on PC, but the Workshop's NoScripts filter would list the mod wrongly. The dry run's `Tags:` line shows it.
- `-Thumb` also uploads the deployed `thumb.png` (or `.jpg`) as the Workshop image; without it SEWT keeps the item's old image. Every GVK item uses the standard Deserts of Kharak thumbnail (`GVK_Derelicts\thumb.png`) unless it has its own art, and the script refuses MDK2's "MOD / Deployed with MDK2" placeholder (owner, 2026-11-29: "use the standard kharak thumb").
- `-AddDependencies <id> <id>` adds required items and keeps the existing ones; `-Description <file>` (BBCode) replaces the whole description, only when the owner asks. A dry run's "Dependencies:" line shows only the item's current list, so check the new ones on the Steam page after the push.
- A description update sends the item through Steam's content check: for a few minutes its page says it is hidden or you lack permission. Wait and reload; don't treat it as a failed push (owner, 2026-11-22).
- New items (no `modinfo.sbmi` Workshop ID) are still published in game, once; later updates use the script. A new public mod first goes through [`first-release-checklist.md`](./first-release-checklist.md).
- SEWT refuses an item another Steam account owns ("Owner mismatch"), even when the owner is a listed contributor. For those (GVK_SiegeableSafeZones_NPC, 3605260551; GV_BeaconLimiter, 3422540280), build, check the deployed `modinfo.sbmi` names the item and the deployed copy has a `thumb.png` (every GVK item carries the standard Deserts of Kharak thumbnail, `GVK_Derelicts\thumb.png`; owner, 2026-11-29: the Beacon Limiter went up without it), and the owner publishes from the game's Mods screen; the change note is then added on the Steam page. The game runs the same owner check when it finds the item among the subscriptions or in the mod list of the world the Mods screen was opened from (`MyGuiScreenMods.OnPublishModQuestionAnswer`), so the owner unsubscribes, restarts the game and opens Mods from a world that doesn't load the item. Publishing subscribes the owner again (the item's folder reappears under `steamapps\workshop\content\244850` within a minute), so unsubscribe before every later update too (owner, 2026-11-29); Steam itself accepts a contributor's update.
- Several deployed folders can share an ID (`GVK Ship Core Framework`, its `_Old` copy and `GVK_ShipCoreFramework`). The script only pushes `Mods\<ProjectName>`, the folder MDK2 deploys to; never point SEWT at another folder by hand.
- If SEWT breaks after a game update, check for a newer release on GitHub (`Gwindalmir/SEWorkshopTool`) and ask the owner before downloading it.
