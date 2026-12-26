# 01 — Roblox Engine 2026 Radar, Cutoffs & Server-Authoritative Paradigms

```yaml
pillar: 01-engine-2026-radar-and-paradigms
last_verified: 2026-12-26
primary_sources_count: 36
```

## TL;DR Paradigm Shift

Between 2024 and December 2026, Roblox executed a hard architectural break from its 2015-era engine defaults. **Legacy AI training data (2018–2023 DevForum posts) is now actively hazardous**: models default to `Motor6D` `C0`/`C1` manipulation, `BasePart:SetNetworkOwner()` anti-cheat patches, `ContextActionService`, `Humanoid.WalkSpeed` hacks, `Sound` instances, `GenerationService:GenerateMeshAsync`, and `PlayerAdded` match triggers—systems that are deprecated, throttled, broken by mobile pre-roll ads, or scheduled for **mandatory no-opt-out platform cutoffs in Q1 2027**.

Three non-negotiable engineering realities define 2026 Roblox production:
1. **Engine-First Architecture Over Luau Re-Implementation:** 17 live-verified (`L3`, Dec 15, 2026) native engine systems—including `ProceduralModel`, `Server Authority`, `AnimationConstraint`, `Character Controller Library`, `Animation Graphs`, `Modular Audio API`, `SLIM`, `Input Action System`, and `Player.Presence`—replace thousands of lines of brittle agent-written boilerplate.
2. **Hard Imminent Engine Cutoffs (Q1 2027):** All R15 experiences are forcibly migrated to `AnimationConstraint` with **zero opt-out on February 18, 2027** (despite an unpatched 6-month `UseFixedSimulation` bug); **Asset Versioning** freezes bare `rbxassetid://<id>` strings to **version 1 permanently** starting **January 19 / February 17, 2027**; and `GenerateMeshAsync` was deprecated in **March 2026**.
3. **Production Budgets Require Tuning, Not Blind Toggles:** Modern features carry sharp production cliffs—Server Authority auto-enables 60Hz `NextGenerationReplication` (**4× bandwidth explosion**, hitting 150+ KB/s in a 12-player FPS), `InputAction.ClampMagnitudeToOne` is **not sanitized server-side**, unwired `AudioEmitter`s burn **12 ms/frame** at 5,000 instances, `EnableSLIMAvatars` silently disqualifies script-modified rigs, and `EditableMesh`/`FragmentAsync` geometry **does not serialize to `.rbxl`**.

---

## Mental Model & Architecture

Modern 2026 Roblox engineering separates **deterministic simulation**, **compiled/streamed geometry**, and **lifecycle-gated UX** across explicit engine boundaries rather than cramming gameplay loops into `Heartbeat` and `Motor6D` scripts.

```mermaid
flowchart TD
    A["Client Input Layer (InputContext / InputAction / PreferredInput)"] --> B["Server-Side Input Validation (Manual Vector Clamping + Rate Limits)"]
    B --> C["Shared ReplicatedStorage Simulation (RunService:BindToSimulation + Static Max-50-Char Attributes)"]
    C --> D["Workspace.NextGenerationReplication (Tuned 15/30/60Hz & 50/100/200 KB/s)"]
    D --> E["Live Client Server Authority Visualizer (CTRL+SHIFT+F6 Resim & Latency Telemetry)"]
    C --> F["Character Physics & Motion (AnimationConstraint + ImprovedAnimationConstraint + AnimationGraph)"]
    G["Geometry & Rendering Envelope"] --> H["Upfront Compiled Static (ProceduralModel OnGenerate = 0ms Runtime)"]
    G --> I["Cloud LOD Streaming (SLIM Models & Static StarterCharacter Avatars)"]
    G --> J["Ephemeral Client Runtime (Batched/Instanced EditableMesh + FragmentAsync)"]
    K["Session Lifecycle Gate"] --> L["Player.Presence == Connected (Pre-Roll Ad Safe Spawn via LoadCharacterAsync)"]
    L --> C
```

---

## Verified Systems, Techniques & Hard Numbers

### 1. The 17 L3-Verified Engine-First Systems vs. Legacy Kill-List (Dec 15, 2026)

```yaml
status: ADOPT
verification: L3
leverage: Critical
mobile_risk: Low-to-Medium (system-dependent)
last_verified: 2026-12-26
replaces: Legacy 2015-2023 Roblox APIs (Motor6D rigs, CAS, Sound, StreamingMesh, PlayerAdded spawns, manual anti-cheat)
```

Every system below was directly verified (`L3`) against Roblox Studio's live `get_best_practices` endpoint (updated Dec 15, 2026). Any AI agent emitting the **Legacy Kill-List** column must be blocked in code review and `AGENTS.md` (see [AGENTS.md](../AGENTS.md) and [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md)).

| # | Domain | Modern 2026 System & Canonical APIs | Legacy Deprecated Kill-List (Ban in Prompts) | 2026 Production Status & Critical Nuance |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Building** | **Procedural Models** (`ProceduralModel`, `Generator` `ModuleScript` returning `Attributes` & `OnGenerate(params, targetContainer)`, `WaitForGenerationAsync`, `ForceGeneration`, `GenerationError`) | One-off part-placing loops; rebuilding models per size; attribute-watcher rebuild scripts | **GA (May 18, 2026).** Zero runtime script cost (renders as static/GPU-instanced geometry). Hand edits to generated children are wiped; unsupported in Actors/packages; call `params:Pause()` in loops. |
| **2** | **Networking** | **Server Authority** (`Workspace.AuthorityMode = Server`, `RunService:BindToSimulation()`, `RunService:SetPredictionMode()`, `RunService.PostSimulation`, `InputAction:GetState()`, `Instance:SetAttribute()`, `Player:GetCameraState()`) | `BasePart:SetNetworkOwner()` anti-cheat; server speed/teleport patch scripts; `Heartbeat`/`RenderStepped` gameplay loops; `UserInputService` in gameplay sim | **Early Access / Active Production Iteration.** Shared `ReplicatedStorage` ModuleScript required by server & client; state stored in static <50-char Attributes; uses `time()`. Must tune bandwidth & sanitize inputs manually. |
| **3** | **Characters** | **Avatar Joint Upgrade (AJU)** (`AnimationConstraint`, `BallSocketConstraint`, `RigidConstraint`, `AnimationConstraint.Transform`, `RunService.PreSimulation`, `IKControl`, `StarterPlayer.CharacterBreakJointsOnDeath`) | `Motor6D` `C0`/`C1` edits on R15; `IsA("Motor6D")` rig checks; swapping Motor6D for ragdolls; moving `RigAttachment` CFrames | **GA; MANDATORY NO-OPT-OUT FEB 18, 2027** for all R15 experiences (R6 untouched). Enable `Workspace.ImprovedAnimationConstraint`; beware `UseFixedSimulation` bug. |
| **4** | **Characters** | **Character Controller Library (CCL)** (`AvatarAbilities.getAbilityConfigurationForCharacter()`, `waitForAbilityManager()`, `AbilityManager:AddAbility()`, `ControllerManager`, `GroundController`, `AirController`, `AbilityDefinition`) | `Humanoid.WalkSpeed` / `JumpPower` tweaks; `Humanoid:ChangeState()` hacks; custom `UserInputService` sprint/dash | **GA (Apr 8, 2026) + Expanded Abilities Beta (Dec 10, 2026).** Open-source forkable Luau over `ControllerManager`; forces `DevEnableMouseLock = false`; R6+SA broken. |
| **5** | **Animation** | **Animation Graphs** (`AnimationTrack:SetParameter()`, `AnimationNodeDefinition`, `StateMachineNode`, `Blend1DNode`, `Expression`) | `AdjustWeight` manual blending; `Animate` script hacks; hand-rolled Luau track state machines | **GA (Jul 15, 2026).** Keep `<= 16` number/bool parameters; automatic replication; works under Server Authority. Avoid negative-Y `Blend2D` coords (`#4739840`). |
| **6** | **Audio** | **Modular Audio API** (`AudioPlayer`, `Wire`, `AudioEmitter`, `AudioListener`, `AudioDeviceOutput`, `AudioDeviceInput`, `SoundService.DefaultListenerLocation`, `VoiceChatService.UseAudioApi`) | Legacy `Sound`, `SoundGroup`, `SoundEffect`, `RollOffMin/MaxDistance`, duplicate `Sound` per speaker | **GA (Acoustic Simulation shipped Spring 2026).** One `AudioPlayer` fans out to many `AudioEmitter`s via `Wire`. Strictly pool emitters (idle emitters cost CPU!). |
| **7** | **Streaming** | **SLIM Distant Models & Avatars** (`Enum.ModelLevelOfDetail.SLIM`, `Workspace.EnableSLIMAvatars`) | `StreamingMesh`, vanishing distant models, cranking `StreamingTargetRadius`, manual low-poly LOD swaps | **GA / Avatar Beta expanded Oct 20, 2026.** Up to 93% triangle & 60% memory reduction. Requires `StreamingEnabled`, published place + Team Create; skips moving/animated models and script-modified rigs. |
| **8** | **Input** | **Input Action System (IAS)** (`InputContext`, `InputAction`, `InputBinding`, `PrimaryModifier`/`SecondaryModifier`) | `ContextActionService:BindAction()` (officially sunsetting); raw `UserInputService.InputBegan` gameplay bindings | **GA (Jun 11, 2026).** Cross-platform keyboard/gamepad/touch in one handler; `Sink` + `Priority` contexts override controls cleanly. Retain `UserInputService` for local co-op or custom 2D deadzones. |
| **9** | **Input UX** | **Preferred Input Detection** (`UserInputService.PreferredInput`) | `UserInputService.TouchEnabled`, `KeyboardEnabled`, or `LastInputTypeChanged` device-type heuristics | **GA.** Canonical signal for switching HUD prompts and mobile layouts dynamically without misclassifying touch-screen laptops. |
| **10** | **Terrain** | **Custom Terrain Materials** (`Terrain:SetMaterialSlot()`, `ReadVoxelChannels()`, `WriteVoxelChannels()`, `MaterialVariant`) | `SetBaseMaterialOverride()`, `SetMaterialColor()`, `ReplaceMaterial()` global terrain hacks | **GA.** 62 material slots (slots 2–22 are platform defaults), enabling multi-biome/multi-shade terrain without mutating global material overrides. |
| **11** | **Camera** | **Orthographic Camera (BETA)** (`Camera.ProjectionType = Enum.ProjectionType.Orthographic`, `OrthographicSize`, `OrthographicMode`, `ViewStretch`) | `FieldOfView = 1` camera pushed hundreds of studs away; distance-based pseudo-ortho zoom | **STUDIO BETA ONLY (Dec 2026).** Not yet live in published experiences. `ScreenPointToRay` works; use for prototyping only until GA. |
| **12** | **Session UX** | **Player.Presence & Pre-Roll Ads** (`Player.Presence`, `Enum.PlayerPresence.Loading` / `Connected`, `LoadCharacterAsync()`) | Starting match timers, rounds, spawns, or tutorials on `PlayerAdded` or `game:IsLoaded()` RemoteEvents | **GA / Mandatory Hygiene.** Mobile F2P joiners may watch skippable pre-roll video ads while `Loading`. Gate gameplay strictly on `Presence == Connected`. |
| **13** | **Safety** | **TextService Filtering & Rate Caps** (`TextService:FilterStringAsync()`, `GetNonChatStringForBroadcastAsync()`, `GetNonChatStringForUserAsync()`) | Unfiltered player signs/pet names; unlimited edit loops; deprecated `Chat:FilterStringForBroadcast()` | **GA / Enforcement Active.** Enforce **max 1 submission/player/60s** server-side or Roblox throttles/disables game text; always refilter saved player text on rejoin. |
| **14** | **Monetization** | **Paid Random Items Compliance** (`PolicyService:GetPolicyInfoForPlayerAsync()`, `ArePaidRandomItemsRestricted`, `IsPaidItemTradingAllowed`) | Paid eggs/crates without `PolicyService` gating; vague rarity labels without numeric `%` odds | **GA / Policy Enforced.** Display exact numeric `%` odds summing to 100% (dynamically updated for luck boosts); verify regional restrictions via Player Emulator. |
| **15** | **Data / Legal** | **Automated RTBF DataStore Keys (BETA)** (`User_{UserId}` key pattern + `{player.UserId}` `userIds` metadata in `SetAsync`/`UpdateAsync`) | Username or GUID DataStore keys; giant shared multi-user keys; manual GDPR/RTBF deletion scripts | **BETA.** Register key template in Creator Hub > Data Stores Manager > RTBF Deletion for zero-ops automated erasure compliance. |
| **16** | **Social** | **Party API** (`Player.PartyId`, `SocialService:GetPlayersByPartyId()`, `GetPartyAsync()`, `TeleportAsync` + `ReservedServerId`) | Deprecated `TeleportPartyAsync`; manual friend-grouping hacks | **GA.** Keeps party friends on the same match/team server cleanly across reserved teleports. |
| **17** | **Social / Data** | **Native Leaderboards** (`OrderedDataStore` Active Leaderboard + `GetFriendsWhoPlayedAsync` + `BatchGetAsync`) | Custom external leaderboard web servers; per-friend sequential `GetAsync()` loops | **GA.** Zero-backend Global and Friends leaderboard tabs without exhausting DataStore request budgets. |

---

### 2. Hard Imminent Engine Cutoffs (Q1 2027 & 2026 Deprecations)

```yaml
status: ADOPT
verification: L2
leverage: Critical
mobile_risk: High (breaking physics/assets if unmigrated)
last_verified: 2026-12-26
replaces: Motor6D R15 rigs, bare unversioned asset URIs for live updates, GenerationService:GenerateMeshAsync, ContextActionService
```

Track every hard deadline below in [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) before shipping or maintaining any R15 or asset-heavy title:

| Cutoff Date | Engine Change | Scope & Irreversibility | Known Production Landmines & Required Action |
| :--- | :--- | :--- | :--- |
| **Mar 18, 2026** *(Passed)* | **`GenerateMeshAsync` Deprecated** (`#4331818`) | Superseded by `GenerationService:GenerateModelAsync(inputs, schema)` (Cube 4D `"Car5"`/`"Body1"` or custom `SchemaDefinition` `Groups`). | Delete all legacy `GenerateMeshAsync` calls; wrap `GenerateModelAsync` in `pcall()`, set `MaxTriangles`, and handle `Moderation failed` / `HTTP 429`. See [04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md). |
| **Jun 11, 2026** *(Sunsetting)* | **`ContextActionService` Sunset** (`#3890979`) | IAS reached Full Release; CAS officially slated for sunset (`UserInputService` explicitly retained). | Migrate all CAS action bindings to `InputContext`/`InputAction`/`InputBinding`. |
| **Jan 19 / Feb 17, 2027** | **Asset Versioning v1 Freeze** (`#4977769`, `#5035761`) | Rolls out to Meshes, Images, Audio, and Video (`rbxassetid://1234&version=3`, `Content.FromUri("rbxassetid://1234&version=3")` replacing `LoadAssetVersion`). | **Bare `rbxassetid://1234` stays permanently frozen to Version 1** for backwards compatibility (Staff `@bballerblox`). Any live-ops pipeline pushing updated textures/meshes/audio MUST resolve latest URIs via `AssetService:GetLatestVersionUriAsync()` or pin `&version=N`. |
| **Feb 18, 2027** | **Mandatory R15 Avatar Joint Upgrade (AJU)** (`#5011479`, `#4298561`, `#4700211`) | `StarterPlayer.AvatarJointUpgrade` opt-out is **permanently deleted**. All engine-spawned R15 avatars switch from `Motor6D` to `AnimationConstraint` + `BallSocketConstraint` + `RigidConstraint`. *(R6 permanently excluded; custom non-avatar `Motor6D` models untouched.)* | **Three verified hazards:** (1) **6+ month unfixed bug:** writing `AnimationConstraint.Transform` every frame silently fails when `Workspace.UseFixedSimulation = true` (`#5011479`); (2) `Transform` writes clash with `IKControl` update order; (3) upstream `IsKinematic = true` can choke downstream replication (`#2509868`). **Mitigation:** Enable `Workspace.ImprovedAnimationConstraint = Enabled` (Jun 2026 mass-independent soft-constraint fix exposing `AngularStrength`/`AngularDamping`/`LinearStrength`/`LinearDamping`) and compute torque bounds via `BasePart:AngularAccelerationToTorque` (`#4700211`). |

---

### 3. Server Authority Production Diet & Bandwidth Engineering

```yaml
status: TRIAL
verification: L2
leverage: High (competitive/physics anti-cheat)
mobile_risk: High (4x recv bandwidth if untuned)
last_verified: 2026-12-26
replaces: SetNetworkOwner() anti-cheat hacks, client-authoritative vehicles/combat, Heartbeat physics loops
```

Server Authority (`Workspace.AuthorityMode = Enum.AuthorityMode.Server`) is Roblox's long-term answer to speed, fly, and vehicle collision exploits, running authoritative simulation on the server with engine-managed client prediction and rollback. However, Dec 2026 staff confirmations (`#5035614`) and live FPS stress tests (`#4728153`, `#4738901`) prove that **enabling Server Authority without a strict "Production Diet" breaks live 12+ player games**:

- **The 4× Bandwidth Bomb (`NextGenerationReplication`):** Turning on Server Authority automatically enables `Workspace.NextGenerationReplication`, unifying Property and Physics replication from **15Hz to 60Hz (~4× raw bandwidth)**.
  - *Measured Production Numbers:* In a 12-player FPS stress test (`@AtlasCreative`, `#4728153`), client receive rates surged to **150+ KB/s** (dropping ~100 KB/s when SA was disabled), causing hitches and dropped shots. Independent tests (`@Meat_Make`) measured **2–10 KB/s per moving player** (vs. **0.5–2 KB/s** legacy)—meaning **just 5 actively moving players can saturate Roblox's default 50 KB/s receive budget**.
  - *Mandatory Tuning Knobs (`@Khanovich`, `#5035614`):* Explicitly configure `Workspace.ReplicationFrequency` (**`15`**, **`30`**, or **`60` Hz**) and `Workspace.ReplicationThroughput` (**`50`**, **`100`**, or **`200` KB/s**) to match your player count and genre rather than accepting 60Hz blindly on 24-player mobile servers.
- **The 50-Character Static Predicted-Attribute Prison:** Staff (`@Khanovich`, `#4738901`) confirmed that Luau module caches (`Simulation.Cache = {}`) **break time-travel resimulation** because the engine cannot roll back arbitrary Luau tables. All predicted state on simulated instances (`HumanoidRootPart`, vehicles, projectiles) must reside in Instance Attributes—which Staff (`@DustMage1337`, `#5035614`) confirmed are **strictly capped at 50 characters** and penalize performance if schemas mutate at runtime.
  - *Production Rule:* Freeze attribute names/types on predicted instances at creation (never call `SetAttribute(k, nil)` or change types mid-match); relocate large strings/inventories/JSON payloads onto **non-predicted instances** (e.g., `Player` metadata folders). Monitor Roblox's experimental **`ControlState`** instance for schema-compressed batched input dictionaries.
- **Live Server Authority Visualizer (`CTRL + SHIFT + F6`):** Live-only seat and physics desyncs often vanish in Studio Play Solo (`#4738901`). Always stress-test 12+ players on a live server with **`CTRL + SHIFT + F6`** open, verifying that **`Resim Steps < Max Resim Steps`** (never saturating `Resim Steps >= Max Resim Steps`) and **`Input Latency = 0`**. *(Note: historical blockers—the 1-in-5 fresh-server rollback loop [fixed v732, `#4732650`], `VectorForce` levitation [patched Jul 28, `#4738901`], and Studio join kicks [fixed Jun 2026, `#4614542`]—are resolved.)*
- **R6 Incompatibility:** Server Authority + R6 is broken/unplayable (`#4565267`). Architect Server Authority strictly for **greenfield R15 experiences**; do not attempt to bolt SA onto legacy R6 combat codebases.

---

### 4. High-Leverage Rendering & Procedural Geometry (`ProceduralModel`, `SLIM`, `EditableMesh` Batching, `EditableImage`)

```yaml
status: ADOPT
verification: L2
leverage: High
mobile_risk: Low (when instanced/pooled) to High (if unbatched)
last_verified: 2026-12-26
replaces: StreamingMesh, per-part runtime scripts, unbatched per-vertex EditableMesh loops, upload-queued 2D sprite hacks
```

- **`ProceduralModel` (GA May 18, 2026, `#4642542`):** Runs `OnGenerate(params, targetContainer)` upfront at edit/attribute-change time and renders as **static geometry with 0 ms/frame runtime Luau overhead**. As long as generators emit shared primitive/mesh assemblies (rather than unique unshared `EditableMesh` blobs), GPU instancing stays intact within the mobile envelope (**`< 1,000` draw calls**, **`< 1,000,000` visible triangles**, ~40,000 tris per local zone, hard **20,000 tris** per single mesh).
- **SLIM Cloud Composite LODs (GA + Avatars Oct 20, 2026, `#4632702`, SIGGRAPH / RDC 2026):** Cloud-transcoded multi-part LODs delivered via CDN. Official dense-scene benchmarks cut client DataModel instances from **~160k -> ~92k**, visible triangles from **~20M -> ~3.35M** (up to **93% triangle** and **60% memory** reduction), and draw calls from **~2,400 -> ~1,450**. Requires `StreamingEnabled` + published Team Create place.
- **`EditableMesh` Batching APIs + Parallel Luau Queries (GA Sep 15, 2026, `#4779401`):** 9 bulk batching methods eliminate Luau-to-C++ bridge overhead (~8× speedup), and spatial queries (`RaycastLocal`, `FindClosestPointOnSurface`, `FindClosestVertex`, `Get*`) are thread-safe across Parallel Luau `Actor`s.
  - *Proven Community Benchmark (`L1`, `@chkfla2`, `#4779401`):* 10,000 animated grass blades jumped from ~65 FPS to **~110 FPS**; **instancing one shared `EditableMesh` across many `MeshPart`s** rendered **640,000 animated grass blades across 400 studs at ~105 FPS**.
  - *Hard Ceiling:* **60,000 vertices / 20,000 triangles** per `EditableMesh`.
- **`EditableImage` 2D Escape Hatch (`#4578818`, `#4988062`):** Publishing barrier removed and shared/group assets supported (still excludes arbitrary public Creator Marketplace decals per `@Kampfkarren`). The **`1024×1024px`** limit was lifted for **Studio plugins only**; published experiences remain capped at **`1024×1024px`**. Solo devs leverage pixel-buffer `EditableImage` pipelines with Claude Code to ship ultra-fast 2D games with zero asset-moderation upload lag.

---

### 5. `Orthographic` Camera (Studio Beta) — Assess Only

```yaml
status: ASSESS
verification: L3
leverage: Medium (2D/2.5D/isometric genres)
mobile_risk: Low
last_verified: 2026-12-26
replaces: FOV = 1 distant-camera hacks
```

`Camera.ProjectionType = Enum.ProjectionType.Orthographic` (`OrthographicSize`, `OrthographicMode`, `ViewStretch`, full `ScreenPointToRay` support) is live in **Studio Beta** (`#4880208`, `get_best_practices`), **NOT yet enabled in published games** as of December 26, 2026. Prototype 2D/isometric mechanics in Studio now, but do **not** target an imminent commercial launch relying on live `Orthographic` projection until GA ships.

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

| Severity / Action | Anti-Pattern or Verified 2026 Engine Bug | Exact Failure Mechanism & Evidence | Mandatory Mitigation |
| :--- | :--- | :--- | :--- |
| **`HOLD` / CRITICAL SECURITY** | **Trusting `InputAction.ClampMagnitudeToOne` Server-Side** (`#5035614`, `L2`) | **Day-0 Server Authority security bug:** `ClampMagnitudeToOne` is **NOT sanitized server-side**. An exploiter calling `InputAction:Fire(Vector2.new(999, -999))` injects uncapped vectors straight into authoritative simulation. | Always explicitly clamp every directional `Vector2`/`Vector3` input inside `BindToSimulation` on the server (`if v.Magnitude > 1 then v = v.Unit end`) and reject `NaN`/`inf` (`v ~= v`). |
| **`HOLD` / COMBAT BUG** | **Same-Frame Hitbox Rewind Under Server Authority** (`#5035614`, `L1`) | Engine change moved `stepAnimation` **before** `BindToSimulation`, introducing a **+1 frame offset** that breaks same-frame server hitbox rewind; `AnimationTrack` state also replicates beyond streaming radius. | Account for the +1 frame animation offset in lag-compensated hitboxes (or decouple server hurtbox poses from client `stepAnimation` timing) and verify with `CTRL+SHIFT+F6`. |
| **`HOLD` / PHYSICS BUG** | **`Workspace.UseFixedSimulation = true` + Per-Frame `AnimationConstraint.Transform`** (`#5011479`, `L1`) | **6+ month unpatched bug:** writing `AnimationConstraint.Transform` every frame silently fails when `UseFixedSimulation = true`; additionally, `Transform` writes conflict with `IKControl` evaluation order. | Disable `UseFixedSimulation` if driving per-frame `AnimationConstraint.Transform` procedurally; enable `Workspace.ImprovedAnimationConstraint` and audit all R15 rigs before **Feb 18, 2027**. |
| **`HOLD` / DATA LOSS** | **Assuming `EditableMesh` or `FragmentAsync` Geometry Serializes** (`#4867588`, `#4515374`, `L2`) | Both `EditableMesh` inside `ProceduralModel` (Staff `@monsterjunjun`) and `GeometryService` `FragmentAsync`/`SweepPartAsync` `MeshPart`s (Staff `@caepris`, live Jul 7, 2026) **do NOT save to `.rbxl` or survive Edit -> Test / publish**. | Use `FragmentAsync`/`SweepPartAsync` strictly for ephemeral runtime destruction; for `EditableMesh`-backed `ProceduralModel`s, invoke `ForceGeneration()` client-side on load (editables never replicate server -> client). |
| **`HOLD` / CLIENT CRASH** | **Spawning >8 Unpooled Complex `EditableMesh`es or Bursting `CreateEditableMeshAsync`** (`#4219561`, `#3683517`, `#3525044`, `L1`) | Passes in Studio, then silently returns `nil` on live clients around **~8 complex editables** even at <10% device RAM. Rapid `CreateEditableMeshAsync` calls (>~100 burst) hit an **undocumented `HTTP 429` network rate limit** that persists across Play Mode restarts. | Pack dynamic tiles into **one `EditableMesh`** (up to 60k verts / 20k tris) using `SetFaceUVs` texture atlases, or instance one shared `EditableMesh` across many `MeshPart`s; wrap `CreateEditableMeshAsync` in `pcall` + cache + backoff. |
| **`HOLD` / CPU SPIKE** | **Leaving Dormant `AudioEmitter`s in Workspace** (`#3928632`, `#3619949`, `L2`) | Staff (`@ReallyLongArms`) confirmed **every `AudioEmitter × AudioListener` pair runs per-frame 3D panning & attenuation even when unwired and silent** (**12 ms/frame** Sound spike at ~5,000 emitters in *No Man's Land*). Unloaded `AudioEmitter`s under `StreamingEnabled` also triggered global non-positional ear-blasts (`#3619949`). | Strictly **object-pool** or dynamically spawn/destroy `AudioEmitter`s only while actively audible; test streaming stream-out boundaries explicitly. (See [05-animation-audio-ui-vfx-polish.md](./05-animation-audio-ui-vfx-polish.md).) |
| **`HOLD` / SILENT PERF LOSS** | **Mutating SLIM Avatars via `StarterPlayerScripts` / `StarterCharacterScripts`** (`#4632702`, `L2`) | Oct 20, 2026 Staff update (`@FGmm_r2`): `Workspace.EnableSLIMAvatars` **silently disqualifies** any avatar mutated by runtime scripts—zero LODs are generated with no loud error. Also requires `StreamingEnabled`. | Author custom rigs as static `StarterCharacter`/`StarterHumanoid` with `LevelOfDetail = Enum.ModelLevelOfDetail.SLIM`; never mutate character hierarchies via join scripts if relying on SLIM. |
| **`HOLD` / UX & EXPLOIT** | **Unmodified `Character Controller Library` on R6 or Tight Mobile HUDs** (`#4565267`, `#4863739`, `L2`) | Forces `DevEnableMouseLock = false`; **Apr 30, 2026** shifted default mobile thumbstick/jump positions (breaking custom mobile HUDs); R6 + Server Authority is unplayable; duplicate `TouchGui` jump buttons reported; launch shipped with a client-kill exploit (patched Apr 20, 2026) and bhop/double-jump quirks. | Audit mobile HUD margins via Device Emulator after enabling CCL; fork the Luau library or build directly on `ControllerManager` for deterministic combat; keep R6-only titles on legacy `Humanoid`. |
| **`HOLD` / ANIMATION BUG** | **Negative-Y Coordinates in `AnimationGraph` `Blend2D`** (`#4739840`, `L1`) | `Blend2D` nodes reject negative Y inputs (`(-1, 0)` works; `(-1, -1)` fails); loading clips routes names through localization; Studio occasionally forgets saved graphs; no IK/nested-graph/dynamic-AssetId nodes yet. | Remap 2D directional locomotion inputs from `[-1, 1]` to `[0, 1]` before calling `AnimationTrack:SetParameter()`; keep <=16 parameters and back up authored graph assets. |
| **`HOLD` / RETENTION KILLER** | **Spawning or Starting Rounds on `PlayerAdded` / `game:IsLoaded()`** (`L3`) | Mobile F2P joiners watching skippable pre-roll video ads remain in `Enum.PlayerPresence.Loading`—causing instant spawn deaths, missed tutorials, and <60s bounce-rate penalties. | Gate `LoadCharacterAsync()`, round timers, and onboarding UI strictly on `player.Presence == Enum.PlayerPresence.Connected`. |

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1: Server Authority Simulation + Day-0 `ClampMagnitudeToOne` Sanitization + Static Attribute Diet

```lua
--!strict
-- ReplicatedStorage/Shared/MovementSim.luau
-- Required identically by Server and Client under Workspace.AuthorityMode = Server
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local MAX_SPEED = 24
local MOVE_ACTION_NAME = "MoveVector" -- InputAction inside Player's InputContext

-- MANDATORY DAY-0 SECURITY FIX (#5035614):
-- InputAction.ClampMagnitudeToOne is NOT enforced server-side.
local function sanitizeMoveVector(raw: unknown): Vector2
	if typeof(raw) ~= "Vector2" then
		return Vector2.zero
	end
	local v = raw :: Vector2
	if v.X ~= v.X or v.Y ~= v.Y or math.abs(v.X) == math.huge or math.abs(v.Y) == math.huge then
		return Vector2.zero
	end
	local mag = v.Magnitude
	if mag > 1 then
		return v / mag
	end
	return v
end

-- Initialize static, <50-char attribute schema ONCE at spawn (never mutate schema mid-sim)
local function initPredictedAttributes(root: BasePart)
	root:SetAttribute("Stamina", 100) -- number (fixed type)
	root:SetAttribute("State", "Idle") -- short string << 50 chars
end

RunService:BindToSimulation(function(dt: number)
	for _, player in Players:GetPlayers() do
		if player.Presence ~= Enum.PlayerPresence.Connected then
			continue
		end
		local character = player.Character
		local root = if character then character:FindFirstChild("HumanoidRootPart") else nil
		if not (root and root:IsA("BasePart")) then
			continue
		end

		local inputAction = player:FindFirstChild(MOVE_ACTION_NAME, true)
		if not (inputAction and inputAction:IsA("InputAction")) then
			continue
		end

		local dir2D = sanitizeMoveVector(inputAction:GetState())
		local camCF = player:GetCameraState() -- Server Authority camera state
		local forward = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
		if forward.Magnitude > 1e-4 then
			forward = forward.Unit
		end
		local right = Vector3.new(-forward.Z, 0, forward.X)

		local moveWorld = (right * dir2D.X + forward * dir2D.Y) * MAX_SPEED
		local vel = root.AssemblyLinearVelocity
		root.AssemblyLinearVelocity = Vector3.new(moveWorld.X, vel.Y, moveWorld.Z)
	end
end)

return {
	initPredictedAttributes = initPredictedAttributes,
}
```

### Pattern 2: `Player.Presence == Connected` Pre-Roll Ad Guard + Asset Versioning v1-Freeze Safe Resolver

```lua
--!strict
-- ServerScriptService/SessionBootstrap.server.luau
local AssetService = game:GetService("AssetService")
local Players = game:GetService("Players")

Players.CharacterAutoLoads = false

-- Jan 19 / Feb 17, 2027 Asset Versioning guard (#4977769):
-- Bare "rbxassetid://1234" stays frozen to Version 1 permanently.
local function resolveLiveAssetUri(assetId: number): string
	local ok, latestUri = pcall(function()
		return AssetService:GetLatestVersionUriAsync(assetId)
	end)
	if ok and type(latestUri) == "string" and #latestUri > 0 then
		return latestUri
	end
	return `rbxassetid://{assetId}`
end

local function onPlayerConnected(player: Player)
	-- Safe to spawn character, start round timers, and begin tutorial funnel
	player:LoadCharacterAsync()
end

Players.PlayerAdded:Connect(function(player: Player)
	if player.Presence == Enum.PlayerPresence.Connected then
		task.spawn(onPlayerConnected, player)
		return
	end

	local conn: RBXScriptConnection?
	conn = player:GetPropertyChangedSignal("Presence"):Connect(function()
		if player.Presence == Enum.PlayerPresence.Connected then
			if conn then
				conn:Disconnect()
				conn = nil
			end
			task.spawn(onPlayerConnected, player)
		end
	end)
end)
```

### Pattern 3: Bandwidth-Tuned Server Authority & Feb 2027 AJU Pre-Flight Audit (Studio MCP `execute_luau`)

Run this non-destructive audit snippet through Official Studio MCP (`execute_luau`) on Edit mode before shipping any R15 or Server Authority place:

```lua
-- Read-only 2026/2027 Readiness Audit via Studio MCP execute_luau
local StarterPlayer = game:GetService("StarterPlayer")
local Workspace = game:GetService("Workspace")
local report = {
	authorityMode = tostring(Workspace.AuthorityMode),
	avatarJointUpgrade = tostring((StarterPlayer :: any).AvatarJointUpgrade),
	replicationFreqHz = (Workspace :: any).ReplicationFrequency,
	replicationThroughputKBps = (Workspace :: any).ReplicationThroughput,
	improvedAnimConstraint = tostring((Workspace :: any).ImprovedAnimationConstraint),
	useFixedSimulation = (Workspace :: any).UseFixedSimulation,
	enableSLIMAvatars = tostring((Workspace :: any).EnableSLIMAvatars),
	streamingEnabled = Workspace.StreamingEnabled,
	motor6DRefs = {},
	dormantAudioEmitters = 0,
	generateMeshAsyncRefs = {},
}

for _, inst in game:GetDescendants() do
	if inst:IsA("AudioEmitter") then
		local hasWire = false
		for _, child in inst:GetChildren() do
			if child:IsA("Wire") then hasWire = true break end
		end
		if not hasWire then report.dormantAudioEmitters += 1 end
	elseif inst:IsA("LuaSourceContainer") and not inst:IsDescendantOf(game:GetService("CoreGui")) then
		local ok, src = pcall(function() return (inst :: Script).Source end)
		if ok and type(src) == "string" then
			if string.find(src, "Motor6D", 1, true) then
				table.insert(report.motor6DRefs, inst:GetFullName())
			end
			if string.find(src, "GenerateMeshAsync", 1, true) then
				table.insert(report.generateMeshAsyncRefs, inst:GetFullName())
			end
		end
	end
end
return report
```

---

## Primary Citations & Cross-References

### Primary External Sources (All Verified 2025–2026)
- **Live Studio MCP Ground Truth (`L3`):** Official `Roblox_Studio` MCP `get_best_practices` (updated Dec 15, 2026; verified Dec 26, 2026) — 17 modern engine systems & deprecation rules.
- **Avatar Joint Upgrade Mandatory Feb 18, 2027 Cutoff:** https://devforum.roblox.com/t/action-required-avatar-joint-upgrade-on-february-18/5011479 | https://devforum.roblox.com/t/improved-animationconstraint-stable-mass-independent-tracking-for-physically-simulated-joints/4700211 | https://devforum.roblox.com/t/avatar-joint-upgrade-for-physically-simulated-character-movement-is-now-live/4298561 | https://create.roblox.com/docs/reference/engine/classes/AnimationConstraint
- **Asset Versioning Jan 19 / Feb 17, 2027 v1 Freeze:** https://devforum.roblox.com/t/asset-versioning-is-coming-to-meshes-images-audio-and-video/4977769 | https://devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761
- **Server Authority Production Diet, 4× Bandwidth, 50-Char Attributes & Security Bug:** https://devforum.roblox.com/t/server-authority-improvements-and-whats-next/5035614 | https://devforum.roblox.com/t/server-authority-issues/4728153 | https://devforum.roblox.com/t/multiple-server-authority-game-breaking-bugs/4738901 | https://devforum.roblox.com/t/server-authority-constantly-rollbacks-no-matter-what-movement-the-player-does/4732650 | https://www.youtube.com/watch?v=9IqNHhYXK0s
- **4D Generation & `GenerateMeshAsync` Deprecation:** https://devforum.roblox.com/t/beta-4d-generation-unlock-new-types-of-gameplay/4331818 | https://create.roblox.com/docs/reference/engine/classes/GenerationService/GenerateModelAsync | https://create.roblox.com/docs/reference/engine/classes/GenerationService/GenerateMeshAsync
- **SLIM Distant Models & Platform Avatars:** https://devforum.roblox.com/t/introducing-support-for-platform-avatars-in-slim/4632702 | https://create.roblox.com/docs/workspace/streaming/slim | https://about.roblox.com/newsroom/2025/12/introducing-roblox-slim-scalable-lightweight-interactive-models | https://www.youtube.com/watch?v=6CJJA3LCZbU
- **Character Controller Library & Input Action System:** https://devforum.roblox.com/t/full-release-the-future-of-character-movement-character-controller-library/4565267 | https://devforum.roblox.com/t/studio-beta-expanding-the-character-controller-library-new-default-abilities-custom-abilities-api/4863739 | https://devforum.roblox.com/t/client-beta-input-action-system-is-now-available-to-publish-in-experiences/3890979 | https://devforum.roblox.com/t/issue-with-inputaction-system-not-detecting-input-ended-using-a-ui-button-on-mobile-devices/3897882
- **Animation Graphs & Audio API Traps:** https://devforum.roblox.com/t/full-release-animation-graphs-create-complex-character-motion-visually/4739840 | https://devforum.roblox.com/t/audio-api-performance-issue/3928632 | https://devforum.roblox.com/t/audio-api-streaming-issue/3619949
- **ProceduralModel, EditableMesh Batching, EditableImage & FragmentAsync:** https://devforum.roblox.com/t/full-release-procedural-models-build-parametrized-3d-models-with-code-or-ai/4642542 | https://devforum.roblox.com/t/editable-meshes-in-procedural-models-dont-appear-correctly-when-the-game-starts/4867588 | https://devforum.roblox.com/t/full-release-editablemesh-batching-apis-parallel-queries/4779401 | https://devforum.roblox.com/t/studio-beta-solid-modeling-on-meshes-new-fragment-and-sweep-apis/4515374 | https://devforum.roblox.com/t/editablemesh-and-editableimage-now-support-shared-assets/4578818 | https://devforum.roblox.com/t/remove-editable-meshimage-limit-on-the-client/4219561 | https://devforum.roblox.com/t/bypassing-8-editablemesh-limit-on-client/3683517 | https://devforum.roblox.com/t/editablemesh-rate-limit/3525044
- **RDC 2026 & Creator Roadmap:** https://devforum.roblox.com/t/creator-roadmap-2026-fall-update/4880208 | https://about.roblox.com/newsroom/2026/09/rdc-2026-the-world-needs-more-play | https://www.youtube.com/watch?v=3a2RbLOAl4A

### Internal Cross-References
- Core Radar & Governance: [README.md](../README.md) · [ENLIGHTENMENT.md](../ENLIGHTENMENT.md) · [AGENTS.md](../AGENTS.md) · [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [changelog.md](../radar/changelog.md)
- Companion Manuals: [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md) · [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md) · [04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md) · [05-animation-audio-ui-vfx-polish.md](./05-animation-audio-ui-vfx-polish.md) · [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md)
- Operational Playbooks & Skill: [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md) · [live-refresh-protocol.md](../playbooks/live-refresh-protocol.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
