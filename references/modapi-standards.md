# Space Engineers ModAPI C# & Torch Plugin Standards

Contents: review checklist (below); §1 physics and Havok; §2 performance (60 TPS); §3 multiplayer sync and persistence; §4 Torch PatchManager; §5 client plugins; §6 terminal controls and block access; §7 exceptions; §8 blocks, grids and links; §9 memory and static state; §10 PCU and ownership; §11 client UI and text; §12 Torch RPC patches; §13 Torch Concealment; §14 reading Ship Core Framework; §15 comments and documentation budget

## Review checklist
Review GVK C# in this order: the early checks catch the findings that matter most, and each points at the section with the detail.
1. **Which target is it?** A mod (`Data/Scripts`, MDK2 `ModScripts`) compiles against Keen's ModAPI whitelist; a Torch or client plugin doesn't. Mixing the two is the commonest slip: `System.IO.File` and `ThreadPool` work in a plugin and fail to compile in a mod, since neither is on the whitelist (`SpaceEngineers.Game/MySpaceGameDefaultIlChecker.cs:110-112` lists the allowed System and IO types, `:180-182` the threading ones, decompiled 1.211) [HARD]. Mods log with `MyLog.Default.WriteLineAndConsole`, write files with `MyAPIGateway.Utilities.WriteFileIn*Storage` and run background work with `MyAPIGateway.Parallel`, as GVK_Settings `ModScripts` do.
2. **Does it compile?** Check each game API call against the decompiled signature (`~/.se-dev/game-code`) rather than memory: `IMyUtilities.GetVariable<T>(string name, out T value)` returns a `bool` and has no one-argument form (`IMyUtilities.cs:344`). In a repo, `setk test` or the MDK2 build settles it.
3. **Does something already enforce this?** The KOTH plugin, Ship Core, Block Restrictions or another GVK_Settings script may own the rule already (SKILL.md mandates 1 and 7). A second copy of a rule is a finding on its own.
4. **Server only** (§3): state changes behind `IsServer`.
5. **Hot path** (§2): no allocations, LINQ or closures per tick, stepped updates, squared distances, no disk I/O.
6. **Who and where it hits** (§10): check each block's own `OwnerId` when a rule targets players (`BigOwners` counts only working blocks and misses mixed-owner grids), tell NPC owners from players, and test a range rule against each block's position, not only the grid's centre.
7. **Cleanup** (§9): every event unhooked in `UnloadData`/`Close`, every static dictionary evicted.
8. **Exceptions and comments** (§7, §15).

## 1. Physics, Havok & Voxel-Clang Mitigation (High Server Priority)
- **Voxel Phasing & Solver Saturation**: High-speed rover impacts against voxels can tunnel rigid bodies past the surface, trapping them in continuous Havok collision solver loops (cratering server sim-speed to 0.2 and summoning Clang).
- **Anti-Clang Engineering Standards**:
  - Proactively architect systems to detect voxel penetration / trapped grids (e.g. high angular velocity/physics jitter while stationary against voxels).
  - Implement automated unstuck / nudge routines: dampening/zeroing linear and angular velocities and nudging trapped grids along the local gravity up-vector.
  - Keep subgrid constraint counts and excessive suspension stiffness bounded to avoid physics feedback loops against terrain meshes.
- **A Havok ray misses a convex shape it starts inside** [HARD, cast in the 1.211.019 server's own `Havok.dll`; PhysicsOptimizations PR #3]: rays started at a large-grid small hydrogen thruster's flame dummy, 0.1 m past the block, never hit the block touching the nozzle, so the flame did no damage. Start the ray inside your own block and skip hits on that block.
- **In a contact callback, either body can be your own grid** [HARD, decompiled 1.211.019]: each grid registers its own callback, and the game itself handles both orders. Get the other one with `GetOtherEntity(grid)` (`MyPhysicsExtensions.cs:139-163`); always taking body 1 ignores pairs. The server also sets a callback limit of 10 on a grid's body, 1 for 5 blocks or fewer (`MyGridPhysics.cs:2739-2747`), so a grid touching many things may not report every pair.
- **The game resets a grid body's collision quality without telling a plugin** [HARD, decompiled 1.211.019]: `MyGridPhysics.ConvertToDynamic` always sets `RigidBody.Quality = Moving`. "Convert to Ship" raises `MyCubeGrid.OnConvertToDynamic`, which a plugin can patch, but two other callers don't: a ship undocking from a station by connector (`MyCubeGrid.CheckEarlyDeactivation`; docked, the body is `Fixed`) and a wheel coming off its suspension (`MyMotorSuspension.Detach`). A plugin that sets the quality reads `RigidBody.Quality` again instead of trusting its own flag.

---

## 2. Performance & Sim-Speed (Target: 60 TPS Server Health)
Sim speed is shared by every player on the server, so one slow handler slows everyone. General mod performance (C# 6 limits, profiler, parallel work): the `se-mod-performance` skill. GVK's rules and the traps it has hit:
- **Zero Allocations in Hot Paths**:
  - Never allocate objects (`new List`, LINQ queries, lambdas/closures, boxing) in `UpdateBeforeSimulation()` or `UpdateAfterSimulation()`.
  - Prefer cached arrays or reusable `List<T>` buffers with `.Clear()`.
- **Stepped Updates**:
  - Use `UpdateBeforeSimulation100()` (`MyEntityUpdateEnum.EACH_100TH_FRAME`) for periodic distance/zone checks and boundary scans.
  - Use `UpdateBeforeSimulation10()` only for responsive gameplay mechanics.
- **Math Optimization**:
  - Always use `Vector3D.DistanceSquared(a, b) < radiusSquared` instead of `Vector3D.Distance()`.
- **Zero-allocation enum equality**: Never stringify enums (`relation.ToString().Equals(...)`). Calling `.ToString()` on an enum allocates a heap string and burns GC cycles. Always compare enums directly (`relation == MyRelationsBetweenPlayers.Enemies`).

### DamageSystem hot path
- **DamageSystem Target Realities**: `RaiseAfterDamageApplied` / `RegisterAfterDamageHandler` fires thousands of times per second during combat (every grinder tick, deformation pulse, and fragment impact).
  - In Keen's engine, grid damage events **exclusively pass concrete `MySlimBlock` targets**. Fat blocks (`MyCubeBlock`) and `MyCubeGrid` instances are never passed to this event.
  - Never allocate objects, run LINQ, format strings, or execute `try/catch` inside damage handlers. Collapse dispatch logic to:
    ```csharp
    if (info.Amount <= 0f) return;
    var slim = target as MySlimBlock;
    if (slim?.CubeGrid == null) return;
    LastDamageTimes[slim.CubeGrid.EntityId] = DateTime.UtcNow;
    ```
- **`MyDamageInformation.AttackerId` can be a player's identity id, not an entity id** [HARD, ToolCore `SessionLogic.cs`, `DoDamage(..., ownerId)`]: ToolCore hurts characters and loose items with the tool owner's identity, so `GetEntityById` returns null, and a handler that takes "no entity" for environment damage lets it through. `id >> 56 == 2` marks an identity (`MyEntityIdentifier.GetIdObjectType`).
- **A grind can come from a conveyor sorter** [HARD, ToolCore `GridUtils.cs`]: ToolCore grinds blocks with the tool block's entity id, and that block is an `IMyConveyorSorter`, so `as IMyShipGrinder` misses it. Read the owner from `IMyCubeBlock`.

### Disk I/O off the game thread
- **No synchronous disk I/O on the game thread**: disk contention or anti-virus scanning stalls the tick, so `File.AppendAllText`, `File.WriteAllText` and blocking streams stay off it.
- **Torch plugins**: queue audit logs and file writes on `ThreadPool.QueueUserWorkItem` behind a dedicated lock object, so writes stay in order without stalling the simulation.
- **Mods**: neither `System.IO.File` nor `ThreadPool` compiles (review checklist, item 1). Log with `MyLog.Default.WriteLineAndConsole`, only on events and never per tick, and write files with `MyAPIGateway.Utilities.WriteFileIn*Storage` from a cold path.

---

## 3. Multiplayer Synchronization & Persistence
- **Server Authority**:
  - Enforce critical state changes (enabling/disabling blocks, inventory modifications, damage overrides) only when `MyAPIGateway.Multiplayer.IsServer` is `true`.
  - When syncing visual effects or UI to clients, use `MyAPIGateway.Multiplayer.SendMessageToOthers` or ModAPI network handlers.
  - **Check the sender on the server; on a client, `fromServer` proves nothing.** [HARD] With `RegisterSecureMessageHandler`, the server's handler gets the real sender's Steam id, so sender checks belong there. A client's `SendMessageToOthers` is relayed by the server (`ModMessageBroadcastReliable` is `[Server][BroadcastExcept]`), so the other clients receive it with the server as sender and `fromServer = true` (decompiled SE 1.211.019, `Sandbox.Game/Sandbox/ModAPI/MyModAPIHelper.cs:150-172`, `:303`, `:364`). A client can't tell a server message from another player's broadcast: let a received message change only that client's display, and send anything that spends, moves items or changes settings to the server to check.
- **Event Lifecycle & Memory Leak Prevention**:
  - Wire up entity events in `UpdateOnceBeforeFrame()` or `Init()`.
  - Always deregister events in `OnRemovedFromScene()` or `Close()`.
  - Check `if (Entity == null || Entity.MarkedForClose) return;` at the start of component logic.
  - Safely unregister all static handlers and clean up static caches in session `UnloadData()`.
- **Game Logic Persistence (`MyModStorageComponent`) & `MySync`**:
  - **Write mod storage on change (and on a timer for ticking state), never in `IsSerialized()` or `SaveData()`.** [HARD] When two or more mods attach a `MyGameLogicComponent` to the same block type, SE wraps them in `MyCompositeGameLogicComponent` (`Sandbox.Game/Sandbox/Game/Entities/MyCompositeGameLogicComponent.cs:11-36`), which does not override `IsSerialized()`. `MyComponentContainer.Serialize` (`VRage.Game/VRage/Game/Components/MyComponentContainer.cs:324-338`) calls `item.IsSerialized()` only on components in the container, hitting `MyComponentBase.IsSerialized()` (`VRage.Game/VRage/Game/Components/MyComponentBase.cs:105-108`, returns `false`), so a mod's override is skipped and its data is lost on every save. Adding a `MyModStorageComponent` inside `IsSerialized()` also throws `Collection was modified` while the container is iterated; create the storage component at init/load instead. `MySessionComponentBase.SaveData()` runs after `GetSector()` (`Sandbox.Game/Sandbox/Game/World/MySession.cs:4408-4418`), so it is too late as a before-save hook for block storage.
  - **`MySync<T, SyncDirection.FromServer>` on a `MyGameLogicComponent`**: [HARD] `MyEntityComponentBase.OnAddedToContainer` (`VRage.Game/VRage/Game/Components/MyEntityComponentBase.cs:26-33`) calls `SyncType.Append(this)`, so the game creates and wires `MySync` fields automatically when the component attaches. [SOFT] Confirmed in a setk engine run (2026-12-06): values reach late-joining players with no request packet and raise `ValueChanged` on clients. Always null-guard the field before reading or writing.
- **A Torch plugin's state that must match one save goes in the checkpoint's script variables** [SOFT recipe, passed in setk 2026-12-29 (PhysicsOptimizations PR #19); the engine facts are HARD, game code 1.211.019, `Sandbox.Game/Sandbox/Game/World/MySession.cs` unless named]:
  - **The other places fail.** `MyModStorageComponent` saves only GUIDs that a mod's definitions register (`MyModStorageComponent.cs:93-112`). A file in the world folder is deleted at the next save (`MySessionSnapshot.cs:165-180`); one in a subfolder stays, but isn't rolled back with an older save.
  - **Collect, then write:**
    1. In `MySession.Static.OnSavingCheckpoint`, keep the checkpoint and work out the value. Skip a world download, which raises the same event with `Clients` set (`:4466`, `:4563`).
    2. In the static `MySession.OnSaved`, when its bool is true, set `cp.ScriptManagerData.variables` to a copy of the live dictionary plus your key. This runs after the mods' `SaveData` and before the files are written (`:4406-4437`).
    3. After load, read it with `MyAPIGateway.Utilities.GetVariable`.
  - **Never add the key in `OnSavingCheckpoint`.** `variables` is the live dictionary there (`MyScriptManager.cs:467-478`), so every joining player would get the key, and a copy made that early loses what mods write in `SaveData`.
  - **Stamp the value with `cp.ElapsedGameTime`** and drop it at load unless it is within a few seconds of `MySession.Static.ElapsedGameTime`: a save made without the plugin still carries the old value.
- **SafeZoneBlock Serialization & Respawning (`MySafeZoneBlock`)**: [HARD]
  - **Cloned or unhangared safe-zone blocks keep a stale `SafeZoneId`.** When a grid with an active `MySafeZoneBlock` is removed or stored (e.g. Faction Hangar), `GetObjectBuilderCubeBlock(copy: false)` writes the existing `SafeZoneId` into the snapshot (`SpaceEngineers.Game/SpaceEngineers/Game/Entities/Blocks/SafeZone/MySafeZoneBlock.cs:544-550`, SE 1.211.019), while `OnRemovedFromScene` closes the safe-zone entity (`:586-618`). When that grid is spawned back from its object builder, the block keeps the non-zero `SafeZoneId` and never creates a new safe zone: it appears "On" with zero protection until toggled off and on (restarting the 120 s activation timer).
  - **`IMySafeZoneBlock.IsSafeZoneEnabled()` trusts the stale ID.** It only checks `m_safeZoneManager.SafeZoneEntityId != 0` (`MySafeZoneBlock.cs:871-874`) without verifying that the safe-zone entity exists, so mods calling `IsSafeZoneEnabled()` (such as `SafezoneH2.cs`) treat a broken zone as active.
  - **Recreating the zone on spawn without the activation timer:** clear `SafeZoneId = 0` on `MyObjectBuilder_SafeZoneBlock` and set `CreateSafeZoneOnSpawn = true` on its `MyObjectBuilder_SafeZoneComponent` (`OnAddedToScene` `:571-583`, `UpdateOnceBeforeFrame` `:192-201`). Because `MyObjectBuilder_SafeZoneComponent` is off the SE ModAPI whitelist (MDK2 rejects it), rewrite `<CreateSafeZoneOnSpawn>false</CreateSafeZoneOnSpawn>` to `true` in the serialized grid XML before deserializing.
- **GPS Markers With a Lifetime** [HARD, server code 1.211, `Sandbox.Game/Sandbox/Game/Multiplayer/MyGpsCollection.cs`]:
  - **`AddGps` drops a timed marker after 180 s, whatever its `DiscardAt` says**: it sends lifetime 0, which means the default (`:2047-2051`, `:846-857`, `MyGps.cs:264-281`). A Torch plugin sets the lifetime with `MySession.Static.Gpss.SendAddGpsRequest(identityId, ref gps, 0L, playSound, lifetimeSeconds)`, `DiscardAt` set.
  - **A save keeps only whether the marker is final** (`:1693-1710`), so after a restart or a reconnect a timed marker is back to 180 s. Send it again once the player is in the player list.

---

## 4. Torch PatchManager Is Not Harmony
- **GVK Torch plugins patch via `Torch.Managers.PatchManager`** (`PatchContext`/`GetPattern` + `Prefixes`/`Suffixes`/`Transpilers`), which is Torch's own MSIL rewriter (`DecoratedMethod`) - not HarmonyLib. The API is Harmony-*shaped* (a prefix returning `false` skips the original, etc.); the machinery is not Harmony. Commit works by writing a raw jump into the JIT'd method prologue (`AssemblyMemory.WriteJump`), with byte-level revert on unload.
- **Modern Torch installs ship no `0Harmony.dll`** and `Torch.dll` contains no HarmonyLib. Never add a `Lib.Harmony`/`0Harmony` reference to a Torch plugin, and never assume Harmony tooling (`Harmony.GetPatchInfo`, `AccessTools`, `[HarmonyPatch]` attributes, Harmony owner IDs) exists or can see Torch patches - it cannot. Torch detours live in `PatchManager.GetPattern(method)`'s rewrite pattern, not in any Harmony registry.
- **Raw-Harmony plugins are a different ecosystem**: Pulsar client plugins (PluginHub) and Magnetar/Quasar server plugins (MagnetarHub) - the `se-dev-plugin` skill ecosystem, e.g. `viktor-ferenczi/se-performance-improvements` - ship and use their own HarmonyLib. Same patch concepts, separate registries, separate IL rewriters.
- **Both engines on one method = hard conflict, never "compatible"**: two independent IL rewriters writing jumps over the same method prologue is undefined behavior. Conflict audits must check BOTH registries: (1) Torch rewrite patterns for detours from foreign assemblies, (2) HarmonyLib patch ownership via reflection ONLY when a Harmony runtime is actually loaded in the process.
- **Feature gap, not superiority**: Torch PatchManager covers `__instance`/`__result`/`__field_<name>`/bool-prefix/transpilers, but has no `__state`, no finalizers/`__exception`, no reverse patches, no attribute auto-discovery. Plugins needing those - or one codebase across Torch + Magnetar/Pulsar - ship raw Harmony. GVK plugins don't need any of it; if a future feature does, isolate it in one class with a unique Harmony ID, never target methods we patch via PatchManager, and extend the `PatchConflictAudit`.
- **Patch parameters bind by exact name**: a prefix/suffix parameter is matched to the target method's parameter of the same name (`DecoratedMethod.EmitMonkeyCall`, `x.Name == param.Name`); only `__instance`, `__result` and `__field_<name>` are special. A wrong name fails at patch time with `FATAL DecoratedMethod: Error patching ... (Exception: Parameter name e not found)` and that patch never applies. Read the real names from the decompiled game code (Keen's `MyGridPhysics.RigidBody_ContactPointCallbackImpl` takes `value`, `MyShipController.MoveAndRotate` has no parameter named `roll`; `ref`/`out` must match too) instead of writing `e` or guessing.
- **A patch on a tiny method never runs, though Torch logs it as applied** [HARD, read in the server's compiled code and seen in game; PhysicsOptimizations PR #3]: the .NET JIT copies a non-virtual method of 16 bytes of IL or less into its callers, so nothing calls the patched one. `MyProductionBlock.RemoveFirstQueueItemAnnounce` (10 bytes) is one. Patch the method it calls or its caller, and have the plugin's startup audit warn about targets this small.
- **Patches that must come off again can't be `PostTranspilers`** [HARD, Torch `PatchContext.cs` 45-53]: `PatchManager.FreeContext(context)` then `Commit()` removes prefixes, transpilers and suffixes while the server runs, but leaves `PostTranspilers` in place.
- **Give every prefix (or suffix, or transpiler) on one method the same `[PatchPriority]`** [HARD, Torch `MethodRewritePattern.cs`, `MergeSort`]: when a patch that sorts earlier is added after one already there, the sort reads past the end of the list and `Commit()` throws `ArgumentOutOfRangeException`. Equal priorities run in the order they were added. If one must run first, let the first prefix call the other's code. SETestKit applies patches with Harmony, so it doesn't show this.
- **Verify, don't recite**: claims about what wraps what and who ships what are checked against the actual binaries/source (scan `Torch.dll` for `HarmonyLib` strings, read TorchAPI source), not community lore. Legacy "Torch wraps Harmony" facts are obsolete.

---

## 5. Client Plugins: Ship Input, the Camera and Block Writes
Pulsar client plugins (GVK-ShipCamera) patch the game on each player's PC. Three engine traps, all read in the decompiled game code (SE 1.211.019) [HARD]:
- **A prefix that changes `MyShipController.MoveAndRotate` input runs only on the outer call**: guard it with a re-entrancy flag set in the prefix and cleared in a finalizer. In a seat that isn't the grid's main controller (passenger seat, second cockpit), `MoveAndRotate` stores its input in the `m_clientState` sync value, and `ClientStateOnValueChanged` calls `MoveAndRotate` again on clients. Vanilla stops because the nested call stores an equal value; a prefix that changes the input every call never settles and overflows the stack, crashing the game (`MyShipController.cs` 956, 1552-1566, 1819-1838; `VRage/Sync/Sync.cs` equal values return early).
- **Gate camera-dependent patches on the live view**: check that `MySession.Static.CameraController` is the cockpit and `!IsInFirstPersonView` in the patch that acts. `MySession.Update` calls `MyThirdPersonSpectator.Static.Update()` only outside first person (`MySession.cs` 2587-2590), so state a patch on it keeps or clears goes stale when the player presses V, and a HUD or input patch reading that state keeps acting in first person.
- **Check `block.HasLocalPlayerAccess()` before a client writes a block's Custom Data**: the write is a server event validated for access and ownership (`MyTerminalBlock.OnCustomDataChanged`), and the server kicks a client whose relation to the owner is not Owner, FactionShare or NoOwnership, unless it is an admin with Use terminals (`MyReplicableRightsValidator.HasRights`). `HasLocalPlayerAccess()` checks the same relations. When the check fails, offer the text another way, such as the clipboard (`VRage.Utils.MyClipboardHelper.SetClipboard`).
- **An empty block in decompiled client code can be a loop the decompiler dropped**: read the same method in the server decompile (`~/.se-dev/server-code`) before trusting it. `MyTerminalBlock.HasPlayerAccessToBlockWithoutOwnership` ends in an empty `BigOwners` check on the client, which reads as "only unowned grids pass"; the server copy shows the loop that also passes the grid's owner and their faction [HARD, both copies read].

---

## 6. Terminal Controls, Block Access and Equip Guards

- **Add a terminal control only once a block of that type exists** [HARD]. The game builds a type's own controls when its first block is made, and only if the type has no list yet; `TerminalControls.AddControl<T>` makes that list (`MyTerminalControlFactory.cs:26-33`, `:321-328`). `AddAction<T>`, `RemoveAction<T>`, `GetActions<T>` and `GetControls<T>` make it too (`MyTerminalControls.cs:79`, `:371`, `:383`); `CreateControl<T>` and `CreateAction<T>` don't. On a client that joins a server, `BeforeStart` runs before any grid arrives, so one early `AddAction<IMyProjector>` hid every projector control for joining players. Added in a session's `BeforeStart` on a world with no such block, your control is the only one the block ever shows (no Height, Strength or Power on a suspension). Add it from the block's game logic instead: the first one's `UpdateOnceBeforeFrame`, once per session.
- **A mod's toolbar action can take a typed number, by borrowing the thruster's dialog** [HARD, `MyThrust.cs:469-476`, `MyTerminalControlExtensions.cs:45-78`; seen working in game 2026-12-26]. The value is stored on the toolbar slot (`IMyTerminalAction.ParameterDefinitions`, `ActionWithParameters`).
  - Mods can't open the game's number dialog, but can call `DoUserParameterRequestWithItem` of the vanilla `SetOverride` action, read through `GetActions<IMyThrust>` (only once a thruster exists, bullet above). It never casts the block, so it works for any type; most other vanilla ones cast to their own.
  - The dialog says "Set Override Percentage" and takes 0 to 100, so scale and clamp the value in your action.
  - To change the slot's default label, pass your own `IUserCustomizableTerminalAction` wrapper.
- **`HasPlayerAccess` lets enemies into a block that can't be owned** [HARD]. A suspension, or any block without a computer, has no owner, which counts as friendly. The game checks these by the grid, which mods can't call (`MyTerminalBlock.cs:810-840`, `:917-937`). When a server handles a client's message for such a block, do the same check from `CubeGrid.BigOwners`: allow it if there are none, or the player is one or shares a faction with one, or is an admin using terminals.
- **A guard on equipping a hand tool gets the item's id, not the tool's** [HARD]. The toolbar and the inventory pass `PhysicalGunObject/HandDrillItem` to `MyCharacter.CanSwitchToWeapon`, not `HandDrill/HandDrill` (`MyCharacter.cs:7225-7238`, `:8287-8325`), so a check against `MyObjectBuilder_HandDrill` never fires. Look the tool up with `MyDefinitionManager.TryGetHandItemForPhysicalItem(id)` and check its type, which covers modded tools too.
- **A projection hangs from the first block in its blueprint** [HARD, `MyProjectorClipboard.cs:167-172`; engine test 2026-12-26 with the Multigrid Projector plugin]. The projector's offset places that block, and the rest follows from it. Two blueprints of the same shape that list a different block first sit in different places at the same offset, so far fewer blocks count as buildable (1 instead of 9 in the test). The order of the other blocks changes nothing. When you generate or edit a blueprint, keep the first block first, or move the offset by the difference between the two blocks' positions.
- **Keep a terminal action valid for `ButtonPanel` if scripts should reach it**: a programmable block's `GetActionWithName` and `ApplyAction` return only actions valid for that toolbar type (`MyTerminalControlFactoryHelper.cs` 67-84), so an action whose `InvalidToolbarTypes` lists every type does nothing from a script, with no error [HARD].

---

## 7. Exceptions & the Zero Empty Catch Rule
- **Empty `catch { }` is strictly banned**: Empty catch blocks swallow critical engine failures, mask Keen interface regressions, and make debugging impossible.
- **The Catch Cost**: Catching an exception in .NET triggers stack unwinding, metadata token lookups, and stack frame allocations costing several milliseconds of CPU time. In tick updates or damage handlers, caught exceptions will instantly collapse 60 TPS server sim-speed.
- **Defensive Null Guards First**: Always prefer direct precondition checks over `try/catch`:
  ```csharp
  if (grid == null || grid.Closed || grid.MarkedForClose) return;
  ```
- **Delegate Unhooking Does Not Throw**: C# delegate subtraction (`-=`) is null-safe and thread-safe. Never wrap event unhooking in `try/catch`.
- **Log Exceptions With Context**: If an exception must be caught (e.g. disk I/O or network serialization), always catch the specific exception type and log it with context at `Warn` or `Error`. Never use bare `catch { }`.

---

## 8. Blocks, Grids and Links
- **Beware the Deep Inheritance Chain**: In Keen's engine, block hierarchy is deep:
  `MyEntity` → `MyCubeBlock` → `MyTerminalBlock` → `MyFunctionalBlock` → `MyBeacon` (as well as doors, reactors, batteries, etc.).
  Never assume a functional block is not a terminal block (`slim.FatBlock is MyTerminalBlock` is `true` for all functional blocks).
- **Program to ModAPI Interfaces (`IMy...`)**:
  Always prefer interfaces (`IMyBeacon`, `IMyTerminalBlock`, `IMyPowerProducer`) over concrete classes (`MyBeacon`). Interfaces guarantee seamless support for modded blocks, DLC variants, and framework expansions without hardcoded subtype IDs.
- **"Are these two grids docked?" is a question for the Physical group** [HARD, decompiled 1.211.019]. A locked landing gear makes only a Physical link (`MyLandingGear.cs:1218`), and so does a connector with Trading Mode on at either end (`MyShipConnector.cs:2056-2060`). Other connectors add Logical (any powered one adds Electrical); rotors, pistons and suspensions add Logical and Mechanical (`MyMechanicalConnectionBlockBase.cs:757-760`). The Physical group holds the ship's own subgrids too: leave out its Mechanical group. A grid locked to voxels has no link: ask its landing gear.
- **People aboard are in `MyCubeGrid.OccupiedBlocks`** (passengers, cryo sleepers, players who logged off in a seat); the control system knows only who steers.
- **Judge a block's damage by `Integrity / MaxIntegrity`** [HARD, server code 1.211]. `MySlimBlock.MaxDeformation` is a cached value that a dedicated server never refreshes in play (`MySlimBlock.cs:925-937`, `:1499`; the server branch of `MyCubeGrid.UpdateDirtyRegion` only clears the region): it reads 0, or sticks after a weld. `DeformationRatio` is the definition's multiplier, not how dented the block is. Collision dents cost integrity.

---

## 9. Memory Leaks & Static State
- **Entity Eviction on World Removal**: In long-running servers, static dictionaries tracking grid IDs (e.g. cooldowns, damage timestamps) grow monotonically and leak memory indefinitely. Always hook `MyEntities.OnEntityRemove` in `Init()` to evict entities when they close or despawn, and unhook in `Cleanup()`.
- **Cold-Path Pruning**: Sweep expired cache entries only on cold paths (e.g. admin commands, player interactions, or stepped 1000-tick intervals), never in hot simulation frames or damage loops.
- **Thread Safety & Static Collections**:
  - Use dedicated lock objects (`private static readonly object beaconLock = new object();`) when managing shared static manager lists accessed across blocks or events.

---

## 10. PCU, Ownership & Authorship
- **Grid PCU vs. Player Limits**:
  - `grid.BlocksPCU` represents the total PCU of **all** blocks on that physical grid regardless of author. Use it strictly for **physical grid size caps**.
  - `grid.TransferBlocksBuiltByID(senderId, ...)` only transfers and refunds blocks built by that specific player (`slim.BuiltBy == senderId`).
  - Always calculate player refunds by summing `slim.PCU` specifically where `slim.BuiltBy == senderIdentityId` (accounting for functional vs construction stage PCU) to prevent multi-builder or captured derelict telemetry skew.
- **`Owner` and `BuiltBy` part ways** [HARD, decompiled 1.211.019 and engine runs of the game's own paste]:
  - A blueprint paste sets every `BuiltBy` to the pasting player, but `Owner` only on blocks that had one: Nobody's blocks stay Nobody's (`MyGuiBlueprintScreen_Reworked.cs:3788-3820`). Ctrl+C and Ctrl+V change `Owner` only on NPC blocks (`MyGridClipboard.cs:845-858`). With the admin option to keep ownership, both stay as saved, and an owner missing from the world becomes 0.
  - Setting a block to Nobody clears `Owner` and keeps `BuiltBy`.
- **`BigOwners` counts only functional blocks, `SmallOwners` every owned one** (`MyCubeGridOwnershipManager.cs:45-127`) [HARD], so a new grid has no big owner until its first owned block works. A subgrid on a rotor, piston or suspension returns its parent's (`MyCubeGrid.cs:3232-3266`). Ship Core uses `BigOwners` for a grid without a core (`Utils.Grid.cs`, `GetMajorityOwnerId`); a rule that must agree with it uses the same list.

---

## 11. Client Presentation, UI & Internationalization
- **HUDs and game screens use the SE 1.211 screen API, not Text HUD API**: GVK_Settings draws its nav HUD, satellite map, settings screen and KOTH capture panel with `MyScreenSpaceSprite`/`MyScreenSpaceText` and opens screens with `MyModScreen` (since 2026-11-23). New GVK client UI follows it: no new Text HUD API dependency, no F2 menu; settings go on a GVK screen. Wrap every `MyModScreen` callback you override in try/catch (`OnHandleInput`, `OnDraw`, `OnClosed`, and also `OnCancelling`, `OnUpdate`, `OnOpened`, `OnLayoutChanged`), because the game calls all of them with no catch of its own (`MyModScreen.cs` `HandleUnhandledInput`, `Draw`, `Canceling`, `Update`); close a failed screen with `CloseNow()`, since a fading `Close()` of a screen opened that frame is lost, and make a new `MyModScreen` for each open, since the game's late removal of a closed host closes a reopen on the same instance; at most 4 mod screens can be open, so handle a refused `Open()`. Text HUD API stays in the GVK collection only because third-party mods (WC Radar, Build Info, Ship Core Framework) need it. [HARD]
- **HUD text only where the picture needs it** [owner, 2026-12-27, on the ship radar]: before adding a label, check what the drawing, a number or another label already says, and leave out what repeats it. With distances written on the range rings, "rings in km" and the name of the scale both went; the range readout's own unit covers the rest. The scale's name belongs in the setting, and it must be the right one: a square-root scale is not "LOG".
- **Bitmap Font Limits (Tofu Boxes)**: In-game chat and HUD toasts render using Keen's custom bitmap font textures, not system TrueType fonts. Non-ASCII characters like bullets (`•` / `U+2022`) or em-dashes (`—`) lack glyphs in SE fonts and render as blank missing-character "tofu" boxes. Always use plain ASCII characters (`- `, `*`, `->`, `[!]`) in client-facing text.
- **`MyAPIGateway.Gui.GetCurrentScreen` is still `None` while the terminal opens** [HARD, `MyGuiScreenTerminal.Show` builds the controls at `:2334` and sets `IsOpen` at `:2336`]: the `CustomControlGetter` call for the block already selected can come before the screen counts as open, so a getter that checks for `ControlPanel` drops that block. In setk a joined player then never got GV-MnM's panel text (0 of 5 runs, 5 of 5 after commit 1e4aa17). Note the viewed block in the getter without the check, and check the screen on later ticks.
- **A wireframe sphere closes only at 20, 24, 36, 40, 60 or 72 steps** [HARD]: `MySimpleObjectDraw.DrawTransparentSphere` turns `wireDivideRatio` into a whole-number angle, `360 / steps` (`VRage.Game/MyMeshHelper.cs:22-56`), and closes only when that angle divides 90. 16 and 32 leave a slit from pole to pole and a gap round the middle; above 360 the angle is 0 and the game hangs.
- **Culture-Invariant Numeric Parsing**: Servers run on diverse Windows system locales (e.g. `de-DE`, `fr-FR`) where decimals use commas (`3000,5`) instead of periods (`3000.5`). Always specify `CultureInfo.InvariantCulture` for all `float.Parse`, `int.Parse`, and `long.Parse` calls in commands and config parsers.

---

## 12. Torch RPC Interception & Fallback Etiquette
- **Never Swallow Player Clicks on Missing State**: When writing Torch prefix patches that intercept Keen network RPCs (e.g. `RemoveBlocksBuiltByID`), always return `true` (allow vanilla execution) if sender identity resolution fails (`senderIdentityId == 0L`). Returning `false` silently drops player input with zero feedback and no server logs.

---

## 13. Torch Concealment and Mod Blocks
GVK runs Torch Concealment (gvk-server-config `Instance/Concealment.cfg`: conceal past 5 km from every player, reveal within 4 km, production grids included). What it does to a grid, read in TorchAPI/Concealment `Concealment/ConcealGroup.cs` at 68dda3b [HARD]:
- **Projectors switch off**: every projector holding a projection is set `Enabled = false` and switched back on at reveal. The plugin keeps that list in memory only, so a restart while concealed leaves those projectors off. A mod watching the projector's `Enabled` or `IsWorking` sees it stop.
- **Updates stop, the entity stays**: the grid and every child entity leave the update lists (`MyEntities.UnregisterForUpdate` and the game logic's own `UnregisterForUpdate()`) and get entity flag `(EntityFlags)4`, a bit the game's enum doesn't use. Nothing leaves the scene or closes. Block game logic (`UpdateBeforeSimulation100` and the rest) stops; a mod's session component keeps running.
- **Treat a concealed grid as paused, not gone**: detect it with `(grid.Flags & (EntityFlags)4) != 0` (or a block's own update stamp going stale, for other freeze plugins), keep its jobs and state, and carry on at reveal. GV-MnM's job pause does this (PR #12).
- **Nothing is concealed in the first 30 s**: a one-shot 30,000 ms timer started by the plugin's first update must run out first (`Concealment/ConcealmentPlugin.cs`, `Update`), once per Torch start. A test that waits for concealment must wait longer than that.
- **Testing it in setk**: `MyAPIGateway.Entities.UnregisterForUpdate` alone does not stop a block's game logic [SOFT, seen in setk], and the whitelist bars `IMyGameLogicComponent.UnregisterForUpdate` (setk lint MDK01 [HARD]), so a test command can copy only the flag and the entity unregister.

---

## 14. Reading Ship Core Framework From a Mod
Read in the Workshop copy of 3552595651, `Data/Scripts/ShipCoreFramework/` [HARD]; GV-MnM's `ModScripts/ShipCore.cs` does all of this:
- **The raw API needs neither client file** (`ApiData.cs`, `SCF_ModAPIClient.cs`). The server sends `MyTuple<int, int, Func<int, Func<object, object>>>` (version, role, method factory) on mod message 3217652398, once, from `BeforeStart` (`API/ModAPI.cs`, `Session/Session.Run.cs`), so register the handler in `LoadData`. Each method returns a boxed `MyTuple<int, object>`: a status (0 is success) and a primitive or `SerializeToBinary` bytes (`API/ModAPI.Readiness.cs`). Method 10 is a grid's core, 11 a core by subtype; a `[ProtoContract]` class with only `[ProtoMember(1)] string SubtypeId` reads either.
- **An unknown subtype returns the no-core profile, not an error** (`Config/ModConfig.cs`, `GetShipCoreByTypeId`), and so does a grid without a core. To catch a typo in a config, compare the returned `SubtypeId` with the one you asked for.
- **One core replacing another sends no event** (`Server/Components/GroupComponent.Lifecycle.cs`): activated and deactivated events come only when a group gains its first core or loses its last. A mod that follows a grid's class polls it; MnM asks every 5 seconds.
- **The 30 s grace after losing a core needs another core block on the grid or its subgrids** (`Server/Components/GroupComponent.Lifecycle.cs:53-59`, `:453-460`). With none left, such as on a missile that has separated or a ship whose only core was destroyed, the no-core limits apply almost at once.
- **Removing one block switches off every projector on that grid** (`Server/Enforcement/Utils.BlockActions.cs:18-66`): the Delete punishment, placing over a limit and refused cores all do it. Anything that builds from a projection stops there until someone turns the projector back on.
- **Core count limits let extra cores through at a restart** [HARD for the cause; seen in the setk engine 2026-12-26: 6 heavy cores with a limit of 4 stayed 6]. At world load the first scan runs on worker threads and queues its counts for the game thread, and each core is checked before those counts land (`Session/Session.Run.cs:38-55`, `Server/Managers/PerFactionManager.cs:578-582`, `Server/Components/CoreComponent.Authority.cs:136-142`). Per-player, per-faction and manifest limits all do this. Don't take a world's core count after a restart as proof that a limit works or fails; test it by placing a core.

---

## 15. Comments & Documentation Budget
Applies to every C# file in a GVK repo: Torch plugins, game mods and PB scripts. The budget wins wherever the two parts below seem to disagree.

### XML documentation
- Always write XML-style documentation comments (`/// <summary>`, `/// <param>`, `/// <returns>`) on all classes, structs, enums, public/internal methods, constructors, and key properties across all C# projects (Torch plugins, game mods, and PB scripts) — but keep each doc within the length budget below. Short and complete beats long and ignored.
- Ensure XML summaries explain the practical purpose of the component or method, describe any parameter units (e.g. m/s, frames, meters), and note any Keen/engine quirks or workarounds being addressed — in as few lines as the budget allows.
- Keep internal/inline `//` comments focused on non-obvious algorithms, edge cases, and performance considerations, within the budget.

### The budget (anti-bloat rules)
Comment bloat compounds: every AI agent pass historically added prose on top of prior prose, pushing worked files past 30% comment lines. These rules cap that. Violations get trimmed on sight.

- **Comments explain "why" for non-obvious logic only.** Never narrate *what* the adjacent code does, and never narrate *history*. No "Previously this did X", no `// FIX:` story paragraphs, no review or finding ids (`// C4:`, `U5`), no bug-narrative essays, no dated changelog comments ("removed 2026-08"). Bug history belongs in git commit messages; design discussion belongs in README.md, not the .cs file.
- **XML doc budget**: `<summary>` max 3 lines for methods/properties/fields (1-2 preferred); max 6 lines for classes/enums. `<param>`/`<returns>`: one short line each, and only when the name doesn't already say it.
- **Inline comment budget**: single-line `//` comments preferred. Multi-line block comments or banner rulers (`// ----`) only for genuine multi-step algorithm warnings, and at most one per method.
- **Cross-system dependency comments are the one mandatory exception**: any code whose correctness depends on another system (MES spawn configs, other GVK scripts, plugin settings, SBC definitions) always gets a one-line inline comment, e.g. "Friendly NPC structure protection lives in GVK_Derelicts MES config - do not remove this allow." These are never trimmed away.
- **Redundancy ban**: if the comment restates the code line it sits on (`info.Amount = 0f; // block PvP`), delete it unless it adds units, a quirk explanation, or a dependency warning.
- **Agent behavior - the teeth**: When modifying existing code, agents must NOT expand, re-word, or add to existing comments unless the logic change makes them wrong. Trim opportunistically: any comment touched during an edit must comply with this budget. Treat the budget as a hard ceiling - if a summary needs more lines to be clear, the method probably needs splitting, not more prose.
- **Design rationale relocation**: design discussion longer than the budget that is still worth keeping goes into a "Design Notes" subsection for that script in the repo's README.md.
