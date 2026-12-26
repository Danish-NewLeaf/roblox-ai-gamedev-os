# Phase 0: Local Environment & Live MCP Ground-Truth Audit

- **Audit Date**: 2026-12-26
- **Verification Level**: `L3-Live-Verified` (direct inspection of local MCP schemas and live Roblox Studio session on Start Page)

---

## 1. Live `Roblox_Studio` MCP Best Practices (Updated 2026-12-15)

Every API below was returned directly by live `get_best_practices` and represents Roblox's authoritative 2026 engine direction. **Any AI agent recommending the "Replaces / Legacy" column is generating obsolete or soon-to-break code.**

| Area | Modern 2026 System & Key APIs | Replaces / Deprecated Anti-Patterns | Critical Nuance / Deadline |
| :--- | :--- | :--- | :--- |
| **Building** | **Procedural Models** (`ProceduralModel`, `Generator` ModuleScript returning `Attributes` & `OnGenerate(params, targetContainer)`, `WaitForGenerationAsync`, `ForceGeneration`, `GenerationError`) | One-off part-placing loops; rebuilding models per size; attribute-watcher rebuild scripts | Regenerates live in Edit & Server; hand edits to generated parts lost; not in Actors/packages; call `params:Pause()` in loops |
| **Networking** | **Server Authority** (`Workspace.AuthorityMode = Server`, `RunService:BindToSimulation()`, `RunService:SetPredictionMode()`, `RunService.PostSimulation`, `InputAction:GetState()`, `Instance:SetAttribute()`, `Player:GetCameraState()`) | `BasePart:SetNetworkOwner()` anti-cheat; server speed/teleport checks; `Heartbeat`/`RenderStepped` gameplay loops; `UserInputService` in gameplay sim | Shared `ReplicatedStorage` ModuleScript required by both Server & Client; state stored in Attributes; uses `time()` |
| **Characters** | **Avatar Joint Upgrade** (`AnimationConstraint`, `BallSocketConstraint`, `AnimationConstraint.Transform`, `RunService.PreSimulation`, `IKControl`, `StarterPlayer.CharacterBreakJointsOnDeath`) | `Motor6D` `C0`/`C1` edits; `IsA("Motor6D")` checks; swapping Motor6D for ragdolls; moving `RigAttachment` CFrames | **HARD DEADLINE: Feb 18, 2027** — ALL R15 games switch to `AnimationConstraint` with NO opt-out! |
| **Characters** | **Character Controller Library** (`AvatarAbilities.getAbilityConfigurationForCharacter()`, `waitForAbilityManager()`, `AbilityManager:AddAbility()`, `ControllerManager`, `GroundController`, `AirController`) | `Humanoid.WalkSpeed` / `JumpPower` tweaks; `Humanoid:ChangeState()` hacks; custom `UserInputService` sprint/dash | Recommended for all new games; custom abilities via `AbilityDefinition` modules (Studio beta) |
| **Animation** | **Animation Graphs** (`AnimationTrack:SetParameter()`, `AnimationNodeDefinition`, `StateMachineNode`, `Blend1DNode`, `Expression`) | `AdjustWeight` manual blending; `Animate` script hacks; Luau track state machines | Prefer <=16 number/bool params; engine blends & replicates automatically; works under Server Authority |
| **Audio** | **Modular Audio API** (`AudioPlayer`, `Wire`, `AudioEmitter`, `AudioListener`, `AudioDeviceOutput`, `AudioDeviceInput`, `SoundService.DefaultListenerLocation`, `VoiceChatService.UseAudioApi`) | Legacy `Sound`, `SoundGroup`, `SoundEffect`, `RollOffMin/MaxDistance`, duplicate Sounds per speaker | One `AudioPlayer` feeds many emitters over `Wire`; required for acoustic simulation & voice routing |
| **Streaming** | **SLIM Distant Models & Avatars (BETA)** (`Enum.ModelLevelOfDetail.SLIM`, `Workspace.EnableSLIMAvatars`) | `StreamingMesh`, vanishing distant models, cranking `StreamingTargetRadius`, manual low-poly LOD swaps | Cloud-built multi-LOD stand-ins; requires `StreamingEnabled`, published place + Team Create; skip moving/animated models |
| **Input** | **Input Action System** (`InputContext`, `InputAction`, `InputBinding`) + `UserInputService.PreferredInput` | `ContextActionService:BindAction()` (sunsetting), `UserInputService.InputBegan`, `TouchEnabled` / `LastInputTypeChanged` checks | Cross-platform bindings (keyboard/gamepad/touch) in one handler; Sink + Priority contexts override controls cleanly |
| **Terrain** | **Custom Terrain Materials** (`Terrain:SetMaterialSlot()`, `ReadVoxelChannels()`, `WriteVoxelChannels()`, `MaterialVariant`) | `SetBaseMaterialOverride()`, `SetMaterialColor()`, `ReplaceMaterial()` hacks | 62 material slots (slots 2–22 defaults); enables multi-shade/multi-biome terrain without global overrides |
| **Camera** | **Orthographic Camera (BETA)** (`Camera.ProjectionType = Orthographic`, `OrthographicSize`, `OrthographicMode`, `ViewStretch`) | `FOV = 1` pushed far away; distance-based zoom | Studio beta (not yet published games); `ScreenPointToRay` works |
| **Players** | **Player.Presence & Pre-Roll Ads** (`Player.Presence`, `Enum.PlayerPresence.Loading` / `Connected`, `LoadCharacterAsync()`) | Starting rounds/timers/tutorials on `PlayerAdded` or `game:IsLoaded()` RemoteEvents | Mobile F2P players may see skippable pre-roll video ads; start gameplay ONLY once `Presence == Connected` |
| **Safety** | **TextService Filtering** (`TextService:FilterStringAsync()`, `GetNonChatStringForBroadcastAsync()`, `GetNonChatStringForUserAsync()`) | Unfiltered player signs/pet names; unlimited edits; deprecated `Chat:FilterStringForBroadcast()` | Enforce max 1 submission/player/60s server-side or Roblox throttles/takes down game text; refilter saved text on join |
| **Monetization** | **Paid Random Items** (`PolicyService:GetPolicyInfoForPlayerAsync()`, `ArePaidRandomItemsRestricted`, `IsPaidItemTradingAllowed`) | Paid eggs/crates without PolicyService checks; rarity tiers without numeric % odds | Show exact % odds summing to 100 (updated for luck boosts); test via Player Emulator |
| **Data** | **Automated RTBF DataStore Keys (BETA)** (`User_{UserId}` pattern + `{player.UserId}` userIds metadata in `SetAsync`/`UpdateAsync`) | Username/GUID keys; giant shared keys; manual GDPR/RTBF deletion | Register template in Creator Hub > Data Stores Manager > RTBF Deletion |
| **Social** | **Party API & Native Leaderboards** (`Player.PartyId`, `SocialService:GetPlayersByPartyId()`, `GetPartyAsync()`, `TeleportAsync` + `ReservedServerId`; `OrderedDataStore` Active Leaderboard + `GetFriendsWhoPlayedAsync` + `BatchGetAsync`) | Deprecated `TeleportPartyAsync`; custom external leaderboard servers; per-friend `GetAsync` loops | Keeps friends on same team/match server; zero-backend Friends/Global leaderboard tabs |

---

## 2. Installed `Roblox_Studio` MCP Server Capabilities (51 Tools + 17 Built-in Skills)

### Built-in Official Roblox Skills (`list_roblox_skills` -> `get_roblox_skill`)
1. `rbx-server-authority` — Build/audit/convert/debug Server Authority scripts
2. `rbx-generate-animation` — AI animation generation & R6->R15 upscaling
3. `rbx-import-asset` — Import Blender/Maya/FBX/glTF into Studio via Open Cloud upload
4. `rbx-perf-profiling` — MicroProfiler CPU/GPU bottlenecks, frame spikes, subsystem memory
5. `rbx-scene-analysis` — `SceneAnalysisService` rendering, memory, instance counts, leaks
6. `rbx-network-simulator` — Simulate latency, packet loss, 3G/4G; measure lag/desync/rubber-banding
7. `rbx-device-simulator-lua` — Cross-device & orientation UI testing
8. `rbx-unit-test` — Write, run, debug Luau unit tests for ModuleScripts
9. `rbx-debug` — Runtime breakpoints & thread inspection beyond `print()`
10. `rbx-configs-experimentation` — Live `ConfigService` flags, A/B tests, live-ops without restart
11. `rbx-instrument-analytics` — `AnalyticsService` economy, funnel, custom event instrumentation
12. `rbx-open-cloud-usage` — Manage dev products, game passes, assets, settings via `open_cloud_invoke`
13. `rbx-permissions` — Open Cloud scopes, HTTP allowlist, DataStore access
14. `rbx-plugins` — Build, test, save, publish, install Studio plugins
15. `rbx-ugc-validation` — Validate UGC avatar items/bodies before upload
16. `rbx-docs-search` — Fetch current Roblox Engine API / Creator Guides via `http_get`
17. `rbx-create-skill` — Create/edit/update custom Studio Assistant skills (`create_skill`, `edit_skill`)

### Key Native Generative, Editing, Visual & QA MCP Tools
- **Generative 3D / 4D / Scene / Texture / Avatar / Animation**:
  - `generate_procedural_model` (attribute-driven regenerating Luau `ProceduralModel`, supports `attachedImageUri` via `store_image` and explicit `partNames` up to 8 parts)
  - `generate_mesh` (organic/realistic textured 3D mesh from prompt)
  - `segment_mesh` (AI-splits single-piece mesh into up to 5 named movable sub-parts for rigging/hinging!)
  - `generate_scene` (multi-model scene in bounding box from prompt/reference image)
  - `generate_texture` (in-place AI re-texturing of `MeshPart`/Model from prompt/reference image)
  - `generate_material` (`MaterialVariant` generation)
  - `generate_avatar` (full rigged R15 avatar generation + persistent upload) & `auto_setup_avatar` (auto-rigs static Workspace Model to R15)
  - `generate_animation` (text-to-R15 anim / R6->R15 upscale) & `generate_animation_from_video` (`.mp4`/`.mov` or `video_capture` output -> `KeyframeSequence`!)
  - `upload_image` (batch upload from localhost OR Figma MCP URLs directly to `rbxassetid://`)
- **Code & DataModel Operations**: `execute_luau`, `script_read`, `multi_edit`, `script_search`, `script_grep`, `search_game_tree`, `inspect_instance`, `search_asset`, `insert_asset`, `open_cloud_invoke`, `list_place`, `open_place`, `save_place`, `close_place`
- **Autonomous Playtesting & Visual/GUI Verification**: `start_stop_play` (supports Edit-time mutation while Play is running!), `get_studio_state`, `get_console_output`, `screen_capture` (custom `camera_position` + `look_at_position`, Edit or Client), `video_capture`, `user_keyboard_input`, `user_mouse_input` (supports clicking `plugin_gui_id` widgets!), `character_navigation`, `list_plugin_guis`, `capture_plugin_gui`, `list_plugin_actions`, `open_plugin`
- **High-Leverage Open Cloud Scopes Observed in `get_permissions`**:
  - `asset-generation:read/write`, `universe.place.luau-execution-session:read/write`, `universe.place.instance:read/write`, `universe.content-quality:read`, `universe.matchmaking-configuration:read/write`, `universe.managed-pricing:read/write`, `universe.thumbnail:read/write`, `universe.analytics.dashboard:read/write`, `universe.analytics.alert:read/write`, `memory-store.*`, `universe-datastores.*`.

---

## 3. Companion Local MCPs & CLI Tooling
- **`blender_blender` MCP (24 tools)**: Live `execute_blender_code` / `execute_blender_code_for_cli`, datablock/object inspection, viewport/thumbnail rendering (`render_viewport_to_path`, `render_thumbnail_to_path`), API/manual search — enables automated mesh decimation, retopology, UV/PBR baking, LOD generation, and rigging prior to `rbx-import-asset`.
- **Local CLI Tools**: `python` 3.12.10 (`python3` is Windows Store stub), `node`, `git`, `gh` (installed, unauthenticated).
