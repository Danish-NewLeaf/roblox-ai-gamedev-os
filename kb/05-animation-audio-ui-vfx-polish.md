# 05 — Animation, Audio, UI, VFX & Game-Feel Polish

```yaml
pillar: "05 — Animation, Audio, UI, VFX & Polish"
last_verified: 2026-12-26
primary_sources_count: 32
```

> **Canonical Scope:** Post-`Motor6D` rigging (`AnimationConstraint`, mandatory Feb 18, 2027), self-bootstrapping AI motion & Cascadeur physics cleanup, `AnimationGraph` state trees, pooled Modular Spatial Audio & AI audio copyright clearance, 5-layer Style-Lock + Figma-MCP responsive UI, and mobile-safe Unified Lighting / flipbook VFX / game-feel juice.

---

## TL;DR Paradigm Shift

The 2024–2025 "raw AI drop-in" polish stack fails catastrophically on 2026–2027 Roblox: uncleaned AI mocap floats and slides, legacy `Motor6D` character hacks break permanently on **February 18, 2027**, dormant `AudioEmitter`s burn **12 ms/frame** on CPU, free-tier AI audio triggers DMCA/license invalidation, raw 4K `generate_texture(Quality)` maps consume **~89.5 MB VRAM per asset**, and pixel-offset or full-screen `CanvasGroup` HUDs trigger **45% first-30-second mobile churn** (`r/robloxgamedev/1sakqj4`).

The 2026 production shift replaces disconnected asset drops with **four tightly coupled, mobile-budgeted pipelines**:
1. **Physics-Native Motion Stack:** `video_capture` / DeepMotion / Move.ai / Rokoko -> **Cascadeur `AutoPhysics`** -> **`AnimationGraph`** (`<=16` params, `Blend2D` remapped to `[0, 1]`) + **`AnimationConstraint` (`ImprovedAnimationConstraint`)** + `IKControl` + frame-exact `GetMarkerReachedSignal("Impact")`.
2. **Pooled Spatial Audio + Cleared Sources:** Paid **ElevenLabs SFX** + **Stable Audio** (DAW-reworked, mono `.ogg`, uploaded under **Group ID**) -> single `AudioPlayer` -> `AudioPitchShifter` (`±0.05–0.12`) -> `Wire` -> **pooled/destroyed `AudioEmitter`** (`AcousticSimulationEnabled`) with `IsReady` mobile-unload guards.
3. **5-Layer Style-Lock & Figma-MCP UI:** Master Style Anchor (`--sref`/Scenario LoRA) -> Recraft icons + Ideogram type -> `store_image` + whole-Model `generate_texture` (downsampled to `256–512 px`) -> **Figma MCP -> `Roblox_Studio:upload_image` (`"Image"`, never `"Decal"`)** -> 9-slice `SliceCenter`, `UDim2.fromScale`, `UIAspectRatioConstraint`, `PreferredInput`, strict `CanvasGroup` isolation, and `rbx-device-simulator-lua` thumbstick verification.
4. **Visual Glue & Juice:** Unified Lighting (`Realistic`/`Soft` + `Future` lighting fallbacks) + `Atmosphere`/`Bloom`/`ColorCorrection`, `512x512` `Grid4x4` flipbooks (10–15 particles max), `Beam`/`Trail` ribbons, client-only 30–70 ms hitstop, non-drifting rotational trauma shake, and **screenshot-in-the-loop multimodal critique** to kill the grey-box trap.

---

## Mental Model & Architecture

```mermaid
flowchart LR
    A["Motion Capture or Studio video_capture"] --> B["Cascadeur AutoPosing and AutoPhysics"]
    B --> C["AnimationGraph max 16 Params + AnimationConstraint"]
    C --> D["GetMarkerReachedSignal Impact Sync"]
    E["Paid ElevenLabs SFX + Stable Audio DAW Rework"] --> F["Mono OGG Group Upload to AudioPlayer and PitchShifter"]
    F --> G["Wire to Pooled AudioEmitter AcousticSimulation"]
    D --> G
    H["Master Style Anchor sref or LoRA"] --> I["Recraft Icons + Ideogram Type + Whole-Model Retexture"]
    I --> J["Figma MCP to upload_image Image and 9-Slice Scale UI"]
    J --> K["rbx-device-simulator-lua Thumbstick and SafeArea QA"]
    D --> L["512x512 Grid4x4 Flipbook + Beam Trail + Hitstop Shake"]
    L --> M["Unified Lighting Atmosphere + screen_capture Critique"]
    K --> M
```

**Core Principle — Synchronized Audiovisual Authority:** Never let animation, audio, UI, and VFX drift across separate ad-hoc `task.wait()` loops or uncoordinated AI prompts. Every asset inherits one **Master Style Anchor**, every combat/interaction beat fires from one **`AnimationTrack` marker**, and every mobile resource (`AudioEmitter` instances, `SurfaceAppearance` VRAM, `CanvasGroup` surfaces, transparent particle overdraw) obeys strict pooling and memory ceilings.

---

## Verified Systems, Techniques & Hard Numbers

### 1. Self-Bootstrapping Motion, Auto-Rigging & Post-`Motor6D` Physics

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Critical
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Motor6D C0/C1 edits, IsA('Motor6D') R15 queries, ragdoll joint swaps, manual AdjustWeight loops"
```

- **Hard Platform Cutoff — Avatar Joint Upgrade (`#5011479`, Live `get_best_practices`):** On **February 18, 2027**, `StarterPlayer.AvatarJointUpgrade` opt-out is permanently removed for **ALL R15 experiences** (R6 remains untouched per `#4298561`; custom non-avatar `Motor6D` models are untouched). Engine-spawned R15 rigs replace `Motor6D` with **`AnimationConstraint`**, **`BallSocketConstraint`**, and **`RigidConstraint`** (paired with `StarterPlayer.CharacterBreakJointsOnDeath`). See [playbooks/feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md).
- **`Workspace.ImprovedAnimationConstraint` (`#4700211`, Jun 2026, `L2-Primary-Docs-Code`):** Enables mass-independent soft-constraint tracking that eliminates legacy PD-controller chain jitter. Exposes `AngularStrength`, `AngularDamping`, `LinearStrength`, `LinearDamping`, and `BasePart:AngularAccelerationToTorque` for exact inertia-tensor tuning. Pair with **`IKControl`** (slope foot-planting, weapon grips, head look-at) updated on **`RunService.PreSimulation`**.
- **Native Studio MCP Rigging & Motion Tools (`L3-Live-Verified`):**
  - **`video_capture` -> `generate_animation_from_video`:** Capture up to 30 s (`video_capture` hard cap in Headless Studio `#5038555`) or local `.mp4`/`.mov` (in an approved MCP directory) and synthesize an R15 `KeyframeSequence` natively in Studio.
  - **`generate_animation` (`rbx-generate-animation` skill):** Generates 1–30 s R15+ `KeyframeSequence`s from text prompts OR takes `inputAssetId` to perform **R6 -> R15 upscaling** on legacy animation libraries.
  - **`auto_setup_avatar` (3–5 min):** Auto-rigs a static cleaned Workspace `Model` with explicit flags: `setup_type="Development"` (NPCs/experience-only, optional `reduce_triangles`) vs `"Platform"` (Marketplace-compliant, always decimates); **`non_humanoid_rigging=true`** (quadrupeds/creatures, overrides `r15_plus`); **`r15_plus=true`** (upper-torso/neck/hand/foot `HumanoidRigDescription` + `DigitsRigDescriptions`); **`decal_to_dynamic_head=true`** (converts 2D face decal to animated dynamic head); `classifications` (`Body`, `Layered`, `EyeLayered`, `Rigid`); `align_front_angle` (`-Z` front).
  - **`generate_avatar`:** Generates + uploads complete rigged R15/R15+ character (`pipelineName="npc"` bakes clothing into one body mesh for minimum mobile draw calls vs `"platform"` layered clothing).
  - **`segment_mesh`:** AI-splits a single static mesh into **up to 5 named movable sub-parts** for doors, chests, turrets, or hinged props (`generate_mesh(segmentation="explicit")` supports up to **8 named parts**, `#4678458`).

#### External Markerless Mocap & Physics Cleanup Matrix

| Tool | Input -> Output | Roblox R15 Integration | Pricing (2025–2026) | Status & Verification | Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Roblox `generate_animation` / `_from_video`** | Text (1–30s), R6 `inputAssetId`, or `.mp4`/`.mov` -> `KeyframeSequence` | 100% native Studio MCP | Free native Studio | `ADOPT` (`L3-Live-Verified`) | Prototyping, R6->R15 migration, self-bootstrapped reference motion |
| **DeepMotion Animate 3D** | Single-cam 1080p/60fps video -> 30fps FBX | Built-in native **Roblox R15 skeleton preset** (zero Blender retargeting) | Free limited; Starter ~$9/mo annual | `ADOPT` (`L1-Multi-Source`) | Fastest batch external video-to-R15 capture for solo/indie teams |
| **Rokoko Vision & Studio** | Browser/app single-cam video -> FBX | Retarget via Rokoko Studio or Blender to R15 | Free (30s/mo AI); Basic/Studio ~$10–$12/mo annual | `TRIAL` (`L1-Multi-Source`) | Clean browser mocap + Blender rig bridge |
| **Move.ai** | Single or multi-cam video -> FBX | Standard DCC retargeting (Blender/Cascadeur) to R15 | Creator tiers ~$144+/yr | `TRIAL` (`L1-Multi-Source`) | High-fidelity combat/athletic capture (multi-cam kills occlusion jitter) |
| **Cascadeur (Mandatory Polish)** | Raw AI mocap FBX or keyframes -> Physics-cleaned FBX | Built-in **R15 & R6 templates + Direct "Export to Roblox"** (fixes joint matrices/scale) | Free core; **Indie ~$99/yr** unlocks full FBX export | `ADOPT` (`L2-Primary-Docs-Code`) | **`AutoPosing` + `AutoPhysics`** kills floaty AI mocap foot-slide & restores ballistic center-of-mass |
| **Mixamo** | Pre-built library -> FBX | Blender / `RoMixamo` retarget | Free (Adobe account) | `TRIAL` (`L1-Multi-Source`) | Base locomotion ONLY if polished in Cascadeur (raw clips scream "asset flip") |

- **`AnimationGraph` (`TRIAL` / Scoped `ADOPT`, Full Release Jul 15, 2026, `#4739840`, `L2-Primary-Docs-Code`):**
  - Visual node-based motion trees (`AnimationNodeDefinition`, `StateMachineNode`, `Blend1DNode`, `Blend2D`, `Expression`) with unified clip/graph assets, automatic parameter replication, and server/client real-time visual debugging.
  - **Parameter Budget:** Keep **`<= 16` number/boolean parameters** driven via `AnimationTrack:SetParameter(name, value)` so engine blending and Server Authority replication stay lightweight.
  - **Frame-Exact Event Sync:** Trigger combat hitboxes, VFX bursts, hitstop, and SFX strictly from **`AnimationTrack:GetMarkerReachedSignal("Impact")`** — never drifting `task.wait()` timers.
  - **Mandatory `Blend2D` Remap (`#4739840`):** Remap normalized directional axes from `[-1, 1]` to **`[0, 1]`** (`(v + 1) * 0.5`) to bypass the negative-Y coordinate bug.

---

### 2. Modular Spatial Audio API, Pooling & 30-Tool Licensing Clearance

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: High
mobile_risk: High
last_verified: 2026-12-26
replaces: "Legacy Sound, SoundGroup, SoundEffect, RollOffMin/MaxDistance, duplicate Sounds per speaker"
```

- **Modern Signal-Graph Routing (`L3-Live-Verified` + `L2-Primary-Docs-Code`):**
  - Wire one shared **`AudioPlayer`** -> **`AudioPitchShifter`** (randomize `Pitch` by **`±0.05–0.12`** per trigger to eliminate repetitive ear fatigue) -> optional `AudioEqualizer` / `AudioFader` -> **`Wire`** -> **pooled `AudioEmitter`** (`AcousticSimulationEnabled = true` on `SoundService`, `AudioEmitter`, and `AudioListener`, shipped Spring 2026 `#4625473` for automatic wall occlusion, corner diffraction, and material-aware room reverb) -> **`AudioListener`** (`SoundService.DefaultListenerLocation`) -> `Wire` -> **`AudioDeviceOutput`**.
  - Route voice chat via `VoiceChatService.UseAudioApi` + `AudioDeviceInput`.
- **Upload Quotas, Mono `.ogg` & the >6-Second Privacy Trap (`L2-Primary-Docs-Code`):**
  - **Fees & Quotas:** Uploads are **free**. ID-verified accounts receive **100 to 2,000 free uploads per 30 days** (unverified: 10–100 / 30 days).
  - **Hard File Caps:** Duration **`< 7 minutes`**, file size **`<= 20 MB`**, sample rate **`<= 48 kHz`**, formats `.mp3`, `.ogg`, `.wav`, `.flac`.
  - **Mobile Spatial Rule:** Export **mono `.ogg`** for all 3D `AudioEmitter` SFX (halves asset size & RAM vs. stereo `.wav` and guarantees clean 3D attenuation/panning).
  - **>6-Second Private Audio Trap:** Any audio **> 6 seconds** uploads as **Private** by default (playable ONLY by the uploading user or group unless Universe Asset Permissions are manually added). **Team Law:** Always upload experience audio under the **owning Group ID** (`open_cloud_invoke` with `creationContext.creator.groupId`)!
  - **Asset Versioning Cutoff (`#4977769`, Jan 19 / Feb 17, 2027):** Bare `rbxassetid://1234` stays permanently frozen to v1; dynamic audio updates require `AssetService:GetLatestVersionUriAsync()` or `&version=N`.
- **Native Voice AI APIs (`L2-Primary-Docs-Code`):**
  - **`AudioSpeechToText` (Shipped GA, Early 2026, `#4357786`):** Full multi-language release (dozens of languages) + Extended Services options; powers voice spellcasting, live accessibility subtitles, and voice-driven NPCs via Audio API wires.
  - **`AudioTextToSpeech` (Shipped Mid-2025):** Real-time string-to-speech synthesis with preset voices, pitch/speed controls, and localization hooks wired directly into `AudioEmitter`s.

#### 30-Tool AI Commercial Licensing & DSP Audio Audit (`1xc252o`, `1ysl6x6`, Track G)

> **Legal Ground Truth (`L1-Multi-Source`):** A 30-tool gamedev license audit (`r/aigamedev/1xc252o`) confirmed that **virtually zero major AI free tiers permit monetized game shipping** (free tiers of Tripo, Sloyd, Scenario, Luma, Cascadeur, Recraft, Suno, AIVA, Soundful, ElevenLabs, WellSaid, and Rosebud all forbid commercial DevEx use). Furthermore, **vendor commercial license != copyright ownership**: purely machine-generated audio lacks U.S. copyright protection, and if a track echoes a copyrighted master, **your Roblox account receives the DMCA strike**.

| Audio / Asset Source | DSP / Quality Signal | Legal & Licensing Reality (Dec 2026) | Radar Status | Verification |
| :--- | :--- | :--- | :---: | :---: |
| **ElevenLabs (Paid Tier)** | Ranked **#1 in 53-export DSP audit (`1ysl6x6`)** for crisp SFX, UI clicks, weapons, ambience, voice | Paid self-serve plans grant commercial rights; SFX carries lowest melody-fingerprint DMCA risk | `ADOPT` | `L1-Multi-Source` |
| **Stable Audio (Paid / Open-Weight)** | Clean instrumental beds & ambient soundscapes (Stable Audio 3.0 local/commercial) | Open-weight / revenue-capped commercial license; zero cloud download rug-pull risk | `ADOPT` | `L1-Multi-Source` |
| **DAW Post-Processing (Reaper / Audacity)** | Fixes abrupt AI loop seams, normalizes loudness, adds pitch/EQ layering | Mandatory step to kill recognizable "Suno-slop" fatigue (`1n2kzmm`) & reduce fingerprint overlap | `ADOPT` | `L1-Multi-Source` |
| **Suno (Paid Pro / Premier Stems ONLY)** | Ranked #1 for full-track lobby BGM & boss themes (`1ysl6x6`), raw loops need DAW trimming | Commercial rights exist **ONLY** on active paid tiers; ongoing major-label litigation carries residual DMCA risk — retain paid receipts & DAW-rework stems | `TRIAL` | `L1-Multi-Source` |
| **Suno Free Tier & All Free-Tier AI Audio** | N/A | **"Locked at birth"** — upgrading later does **NOT** grant retroactive commercial rights! | `HOLD` | `L1-Multi-Source` |
| **Udio** | N/A | **Restricted/disabled direct audio & stem downloads** during major-label copyright restructuring | `HOLD` | `L1-Multi-Source` |

---

### 3. 5-Layer Style-Lock & Responsive Figma-MCP UI System

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Critical
mobile_risk: High
last_verified: 2026-12-26
replaces: "Unanchored per-prompt art/icons, pixel Offset UI, TouchEnabled sniffing, Decal uploads, full-screen CanvasGroups"
```

Visual incoherence—painterly icons inside flat sci-fi frames over photorealistic 3D props—is the #1 player-facing "AI slop" tell (`r/aigamedev/1wjm00u` proved front-end aesthetic rejection kills games even at **63% D1 / >35% D7** retention). Enforce this strict 5-layer chain:

1. **Layer 1 — Canonical Master Style Anchor:** Lock one art-bible plate (6–10 hex palette tokens, shadow temperature, rim-light angle, stroke weight). Anchor every downstream 2D concept via **Midjourney `--sref <master_url>` / `--tile`** OR a **paid Scenario.gg custom LoRA** trained on 15–20 approved art-bible plates (Flux backend). Use grounded material palettes (parchment, dark iron, carved wood, crisp pixel art) instead of sterile generic gradients (`r/godot/1x5xzug`).
2. **Layer 2 — Unified Icons & Typography:** Generate entire inventory/HUD/currency/skill icon packs in **Recraft (paid)** under one locked Style Preset + exact Hex Palette (identical stroke weight & corner radii, transparent PNG/SVG). Use **Ideogram** for logo headers, rarity badges, and crisp UI typography (zero garbled AI letters).
3. **Layer 3 — Whole-Model 3D & Terrain Style Lock:** Stage the Master Style Anchor via `Roblox_Studio:store_image` (`IMAGEID_<id>`, 5 MB max; **strictly on an air-gapped/sandbox account — see [kb/06-runtime-ai-economics-and-safety.md](./06-runtime-ai-economics-and-safety.md)**!) and run `Roblox_Studio:generate_texture(hintImage="IMAGEID_...", instance_path="Workspace.WholePropModel")` on **entire multi-part Models** so lighting and material response stay coherent. Unify biomes with `generate_material` + **`Terrain:SetMaterialSlot()` (62 slots**, replacing legacy `SetBaseMaterialOverride` hacks).
   - **Mandatory Mobile VRAM Clamp:** `generate_texture` defaults to `model="Quality"` = **4K PBR (~89.48 MB compressed VRAM for 4 maps on ONE asset)**. Use `Fast` for stylized color-only maps or route outputs through Blender MCP (`[kb/04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md)`) to downsample to **`256–512 px` (props)** / **`1024 px` hard max (hero)**.
4. **Layer 4 — Zero-Click Figma MCP -> `Roblox_Studio:upload_image`:** Author screens on a `1920x1080` Figma Auto Layout artboard. MCP agents read `get_design_context` + `get_screenshot`, translate Auto Layout into `UIListLayout` / `UIGridLayout` + `UIPadding` + `UICorner` + **`UIStroke`** + **`UIGradient`** (`Rotation = 90` depth killing flat AI boxes), and batch-upload Figma MCP URLs (`https://www.figma.com/api/mcp/asset/<uuid>`) straight into **`Roblox_Studio:upload_image`** -> `{url: "rbxassetid://..."}`.
   - **Critical Open Cloud Upload Rule (`L3-Live-Verified`):** Always specify `"assetType": "Image"` — **NEVER `"Decal"`** (a Decal ID silently fails to render in `ImageLabel`, `SurfaceAppearance`, and `ParticleEmitter`).
5. **Layer 5 — Mobile-Safe Responsive Scaling & Device Verification:**
   - **9-Slice (`SliceCenter`):** Export compact panel/button shells (`48x48` or `64x64` px), set `ScaleType = Enum.ScaleType.Slice` + `SliceCenter = Rect.new(x0, y0, x1, y1)`. One 4 KB PNG replaces twenty resolution-specific frames.
   - **Scale-Only Geometry:** Mandate **`UDim2.fromScale`**, **`UIAspectRatioConstraint`** on every square/circular icon and button, and **`ScreenInsets`** safe-area compliance (zero hardcoded pixel `Offset`).
   - **Modern Input Detection:** Read **`UserInputService.PreferredInput`** alongside Input Action System (`InputContext`/`InputAction`/`InputBinding`) instead of deprecated `TouchEnabled` / `LastInputTypeChanged` checks.
   - **Post-Apr 30, 2026 Thumbstick Clearance (`#4565267`):** Roblox's Character Controller Library update silently shifted default mobile thumbstick & jump button positions. Anchor menus top/right, make secondary HUD collapsible, and validate clearance across phone portrait/landscape, tablet, and console using Studio's **`rbx-device-simulator-lua`** skill + `screen_capture` (note: Headless Studio MCP locks viewport to `1920x1080` with `DeviceEmulators` disabled `#5038555`; run device matrices in GUI Studio or `Chrrxs/robloxstudio-mcp` `capture_device_matrix`).

---

### 4. Unified Lighting, Flipbook VFX, Juice & Visual Critique Loop

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: High
mobile_risk: Medium
last_verified: 2026-12-26
replaces: "Default plastic grey-box lighting, high-rate opaque particle spam, task.wait() VFX timing, positional camera jitter"
```

- **Lighting & Post-Processing ("Visual Glue"):**
  - Enable Unified Lighting (`Realistic`/`Soft` or `Lighting.Technology = Enum.Technology.Future`) and explicitly inspect lower mobile quality fallbacks so dark zones stay legible.
  - Lock **`Atmosphere`** (`Density`, `Offset`, `Haze`, `Glare`, `Color`/`Decay`) to the Master Style Anchor palette.
  - Tune **`BloomEffect`** (`Intensity ≈ 0.5–1.2`, **`Threshold >= 1.0–2.0`** so ONLY emissive/neon VFX bloom without smearing the screen), **`SunRaysEffect`**, and **`ColorCorrectionEffect`** (`Contrast ≈ 0.1–0.3`, controlled saturation). Reserve `DepthOfFieldEffect` for inspect menus/cutscenes.
- **Mobile Flipbook `ParticleEmitter` & Ribbon Budgets (`L2-Primary-Docs-Code`):**
  - **`512x512` `Grid4x4`** (16 frames, `128x128`/frame): **Mobile gameplay sweet spot** for spells, hit sparks, and dashes.
  - **`Grid2x2`** (4 frames): Ambient dust, distant smoke, debris swarms.
  - **`Grid8x8`** (64 frames): Singular screen-dominant boss ultimates ONLY — never on high-`Rate` emitters.
  - **`Custom`** (`FlipbookSizeX x FlipbookSizeY`, up to 64x64): Eliminates dead transparent margins on rectangular strips.
  - **Overdraw Rule:** Under Future/Unified Lighting, overlapping transparent particles multiply mobile per-pixel shading cost. Emit **10–15 larger particles** with `FlipbookStartRandom = true`, random rotation, and scale curves instead of 50+ small overlapping particles, plus client distance/quality-level LOD throttling.
  - **`Beam` & `Trail` Ribbons:** Parent `Trail` to weapon tip/hilt `Attachment`s for crisp melee arcs and use `Beam` with scrolling tileable noise + `NumberSequence` curves for lasers/lightning — far cheaper mobile fill-rate than dense particle trails.
- **3-Layer Combat VFX + Tactile "Juice" (`L1-Multi-Source`):**
  - **3 Layers:** (1) Anticipation (`0.1s` inward focus particles), (2) Impact Burst (`512x512` `Grid4x4` flipbook + physical `MeshPart` debris + short fading `PointLight` + `Beam`), (3) Impact Frame (`0.05s` `ColorCorrectionEffect` spike: `Brightness = 0.5–1` or `Contrast = 2–3`, `Saturation = -1`).
  - **Client-Only Hitstop (`30–70 ms`):** Freeze local attacker/target `AnimationTrack:AdjustSpeed(0)` for **30–70 ms** (2–5 frames) on `GetMarkerReachedSignal("Impact")`. **NEVER pause server physics** under Server Authority!
  - **Non-Drifting Rotational Trauma Shake:** Accumulate clamped `trauma` (`0..1`), decay linearly per frame, offset camera CFrame on `RunService.PreRender` via `trauma^2` * smooth Perlin noise as a **rotational CFrame offset** (never jarring positional jumps) with **150–350 stud distance falloff**, returning strictly to zero offset at rest.
- **Screenshot-in-the-Loop Visual Critique (`L1-Multi-Source` + `L3-Live-Verified`):** Capture viewport frames via `Roblox_Studio:screen_capture(camera_position, look_at_position)` and feed them to a multimodal critic to catch monochromatic grey-box lighting (*Scuppy* Hour 18 breakthrough `eg43V2LiDEI`), broken silhouettes, UI overlap, and weak "thumbnail moments" (*Ben c Studio* `RUtg5Kw0oIY`) before shipping — directly crushing `<60s` First Play Bounce Rate (`bkRZeTZAvLw`).

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

| # | Anti-Pattern / Bug | Status | Verif. | Exact Failure Mechanism & Hard Numbers | Mandatory Engineering Mitigation |
| :-: | :--- | :---: | :---: | :--- | :--- |
| **1** | **Unpooled / Idle `AudioEmitter`s in Workspace (`#3928632`)** | `HOLD` | `L2` | Staff `@ReallyLongArms` confirmed EVERY `AudioEmitter x AudioListener` pair runs per-frame 3D panning/attenuation math **even when unwired and silent** — **~5,000 idle emitters caused a 12 ms/frame CPU spike** in live game *No Man's Land*. | Strictly pool active `AudioEmitter`s (max ~32–64 active near listener) and `:Destroy()` or parent out of Workspace when idle. |
| **2** | **Legacy R15 `Motor6D` Hacks Past Feb 18, 2027 (`#5011479`)** | `HOLD` | `L2` / `L3` | Mandatory R15 switch to `AnimationConstraint` + `BallSocketConstraint` + `RigidConstraint` on **Feb 18, 2027** with **zero opt-out**. Breaks `Motor6D.C0`/`C1` combat/VR/ragdoll code and `IsA("Motor6D")` lookups. | Migrate to `AnimationConstraint` + `Workspace.ImprovedAnimationConstraint` + `IKControl` before Feb 2027; run [playbooks/feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md). |
| **3** | **`AnimationConstraint.Transform` + `UseFixedSimulation = true` (`#5011479`)** | BUG | `L1` | 6+ month unpatched bug (`@Noble_Draconian`): writing `AnimationConstraint.Transform` every frame silently fails when `Workspace.UseFixedSimulation = true`; also clashes with `IKControl` update order (`@TheNexusAvenger`, `L0`) and upstream `IsKinematic = true` chain freezes (`#2509868`). | Avoid combining `UseFixedSimulation = true` with per-frame `Transform` writes until patched; test `IKControl` + `AnimationConstraint` on `PreSimulation` in live servers. |
| **4** | **`AnimationGraph` `Blend2D` Negative-Y Bug (`#4739840`)** | BUG | `L0` | `Blend2D` accepts `(-1, 0)` but fails on negative Y coordinates like `(-1, -1)`; Studio can also randomly "forget" saved graphs, and clip names pass through localization. | **Remap all `Blend2D` inputs from `[-1, 1]` to `[0, 1]`** (`(v + 1) * 0.5`); keep `.rbxm` backup exports of authored graphs. |
| **5** | **Full-Screen or Nested `CanvasGroup`s** | `HOLD` | `L2` | Every `CanvasGroup` allocates an off-screen rasterized render target; full-screen or nested groups spike mobile VRAM, forcing blurry/pixelated text downscaling or rendering blank on 2–3 GB devices. | Restrict `CanvasGroup` strictly to compact, actively cross-fading modals or fill masks; use plain `Frame`s for static HUDs. |
| **6** | **Raw 4K `generate_texture(Quality)` on Props** | `HOLD` | `L3` / `L2` | Defaults to 4K PBR (`4096x4096`), consuming **~89.48 MB compressed VRAM** (4 maps) for **ONE** prop (64x a `512x512` map) -> permanent blurry low-mip lock or mobile OOM crash. | Use `Fast` for stylized albedo OR downsample in Blender MCP to `256–512 px` (props) / `1024 px` max (hero). |
| **7** | **Uploading UI/Textures as `"Decal"` Instead of `"Image"`** | `HOLD` | `L3` | Open Cloud `/assets/v1/assets` `"Decal"` IDs silently fail to render in `ImageLabel`, `SurfaceAppearance`, and `ParticleEmitter`. | Strictly pass `"assetType": "Image"` on every Open Cloud UI/texture/flipbook upload. |
| **8** | **Unchecked `AudioPlayer.IsReady` & `StreamingEnabled` Audio (`#3619949`)** | `HOLD` | `L2` | Mobile memory pressure unloads idle `AudioPlayer` buffers (`IsReady == false`); streamed-out `AudioEmitter`s historically blasted non-positionally ignoring `AudioInteractionGroup`. | Guard playback with `if not player.IsReady then return end` (no frame yield) and spawn pooled emitters client-side near listener. |
| **9** | **>6-Second Personal Audio Uploads & Free-Tier / Udio Audio (`1xc252o`)** | `HOLD` | `L2` / `L1` | Audio `>6s` defaults to Private (breaks team places unless Group-uploaded); Udio disabled downloads; Suno free-tier tracks are locked non-commercial at birth. | Upload under owning **Group ID**; use ONLY paid ElevenLabs / Stable Audio (+ DAW rework) with archived commercial receipts. |
| **10** | **Ignoring Apr 30, 2026 Mobile Thumbstick Shift (`#4565267`) & `Offset` UI** | `HOLD` | `L2` / `L1` | Default mobile thumbstick/jump positions shifted Apr 30, 2026; overlapping touch controls & pixel `Offset` UI drive **45% 30-second mobile churn** (`1sakqj4`). | Use `UDim2.fromScale` + `UIAspectRatioConstraint` + `ScreenInsets` + `PreferredInput`; verify via `rbx-device-simulator-lua`. |

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1: Self-Bootstrapping Motion & Auto-Rigging MCP Sequence

```text
# 1. Split a static prop into up to 5 articulated parts (doors/chests/turrets)
Roblox_Studio:segment_mesh(instance_path="Workspace.RawChest", part_names=["Base", "Lid", "Lock"])

# 2. Auto-rig a Blender-cleaned NPC/creature mesh (3-5 min)
Roblox_Studio:auto_setup_avatar(
    instance_path="Workspace.CleanWolfModel",
    setup_type="Development",
    non_humanoid_rigging=true,
    align_front_angle=0
)

# 3. Bootstrap animation directly from Studio video_capture or approved local .mp4/.mov
Roblox_Studio:video_capture(duration_seconds=8)
Roblox_Studio:generate_animation_from_video(video_path="C:/RobloxDev/approved_uploads/combo_ref.mp4")

# 4. Or upscale a legacy R6 animation asset to R15+ (read rbx-generate-animation skill first)
Roblox_Studio:generate_animation(input_asset_id="rbxassetid://<R6_ANIM_ID>", prompt="Fluid R15 sword combo")
# -> Export FBX -> Cascadeur (AutoPosing + AutoPhysics + Direct Export to Roblox) -> Bind in AnimationGraph!
```

### Pattern 2: `AnimationGraph` Locomotion (`[0, 1]` `Blend2D` Fix) + `GetMarkerReachedSignal` + `IKControl`

```luau
--!strict
-- StarterCharacterScripts/MotionGraphClient.client.luau
-- Uses AnimationGraph (<=16 params), [0,1] Blend2D remap (#4739840), and PreSimulation IKControl.

local RunService = game:GetService("RunService")

local character = script.Parent :: Model
local humanoid = character:WaitForChild("Humanoid") :: Humanoid
local rootPart = character:WaitForChild("HumanoidRootPart") :: BasePart
local animator = humanoid:WaitForChild("Animator") :: Animator

local graphAnim = Instance.new("Animation")
graphAnim.AnimationId = "rbxassetid://0" -- Replace with published AnimationGraph asset ID
local graphTrack = animator:LoadAnimation(graphAnim)
graphTrack:Play(0.1)

-- Verify post-Feb 18, 2027 AnimationConstraint rig readiness (NEVER assume Motor6D on R15!)
local animConstraints: { AnimationConstraint } = {}
for _, desc in character:GetDescendants() do
	if desc:IsA("AnimationConstraint") then
		table.insert(animConstraints, desc)
	end
end
local footIK = humanoid:FindFirstChildOfClass("IKControl")

-- Helper: remap [-1, 1] -> [0, 1] to avoid AnimationGraph Blend2D negative-Y bug (#4739840)
local function remapUnitToPositive(v: number): number
	return math.clamp((v + 1) * 0.5, 0, 1)
end

-- Frame-exact audiovisual sync (replaces drifting task.wait timers)
local impactConn = graphTrack:GetMarkerReachedSignal("Impact"):Connect(function(param: string)
	-- Fire pooled spatial SFX, 512x512 Grid4x4 ParticleEmitter:Emit(12), client 50ms hitstop, & trauma shake
	character:SetAttribute("LastImpactMarker", param)
end)

-- Update graph parameters & IK targets on PreSimulation (compatible with AnimationConstraint)
local simConn = RunService.PreSimulation:Connect(function(_dt: number)
	local vel = rootPart.AssemblyLinearVelocity
	local localVel = rootPart.CFrame:VectorToObjectSpace(Vector3.new(vel.X, 0, vel.Z))
	local maxSpeed = math.max(humanoid.WalkSpeed, 1)

	local normRight = math.clamp(localVel.X / maxSpeed, -1, 1)
	local normForward = math.clamp(-localVel.Z / maxSpeed, -1, 1)
	local isGrounded = humanoid.FloorMaterial ~= Enum.Material.Air

	-- Keep total graph parameters <= 16 for lightweight replication
	graphTrack:SetParameter("MoveX01", remapUnitToPositive(normRight))
	graphTrack:SetParameter("MoveY01", remapUnitToPositive(normForward))
	graphTrack:SetParameter("IsGrounded", isGrounded)
	graphTrack:SetParameter("SpeedRatio", math.clamp(localVel.Magnitude / maxSpeed, 0, 1.5))

	if footIK then
		footIK.Enabled = isGrounded and #animConstraints > 0
	end
end)

character.Destroying:Once(function()
	impactConn:Disconnect()
	simConn:Disconnect()
end)
```

### Pattern 3: Pooled Spatial `AudioEmitter` Manager (Zero Idle Emitters `#3928632` + `IsReady` Mobile Guard)

```luau
--!strict
-- ReplicatedStorage/Modules/SpatialAudioPool.luau
-- Eliminates the 12ms/frame idle AudioEmitter CPU spike (#3928632) & handles mobile AudioPlayer unloads.

local SoundService = game:GetService("SoundService")
local Workspace = game:GetService("Workspace")

SoundService.AcousticSimulationEnabled = true

type PooledVoice = {
	anchor: Attachment,
	player: AudioPlayer,
	shifter: AudioPitchShifter,
	emitter: AudioEmitter,
	busy: boolean,
}

local MAX_POOL_SIZE = 32 -- Hard cap: NEVER leave thousands of dormant emitters in Workspace!
local DEFAULT_PITCH_JITTER = 0.08 -- Within verified ±0.05-0.12 anti-fatigue band

local SpatialAudioPool = {}
local hostPart: Part? = nil
local pool: { PooledVoice } = {}
local rng = Random.new()

local function getHostPart(): Part
	if hostPart and hostPart.Parent then
		return hostPart
	end
	local p = Instance.new("Part")
	p.Name = "_SpatialAudioHost"
	p.Anchored = true
	p.CanCollide = false
	p.CanTouch = false
	p.CanQuery = false
	p.Transparency = 1
	p.Size = Vector3.one
	p.CFrame = CFrame.identity
	p.Parent = Workspace
	hostPart = p
	return p
end

local function wireNodes(src: Instance, dst: Instance): Wire
	local w = Instance.new("Wire")
	w.SourceInstance = src
	w.TargetInstance = dst
	w.Parent = dst
	return w
end

local function createVoice(): PooledVoice
	local anchor = Instance.new("Attachment")
	anchor.Name = "VoiceAnchor"

	local player = Instance.new("AudioPlayer")
	player.Looping = false
	player.Parent = anchor

	local shifter = Instance.new("AudioPitchShifter")
	shifter.Pitch = 1
	shifter.Parent = anchor

	local emitter = Instance.new("AudioEmitter")
	emitter.AcousticSimulationEnabled = true
	emitter.Parent = anchor

	wireNodes(player, shifter)
	wireNodes(shifter, emitter)

	return {
		anchor = anchor,
		player = player,
		shifter = shifter,
		emitter = emitter,
		busy = false,
	}
end

local function acquireVoice(): PooledVoice?
	for _, voice in pool do
		if not voice.busy then
			voice.busy = true
			return voice
		end
	end
	if #pool < MAX_POOL_SIZE then
		local voice = createVoice()
		voice.busy = true
		table.insert(pool, voice)
		return voice
	end
	return nil -- Gracefully drop lowest-priority SFX when pool saturated
end

-- Play a mono .ogg spatial SFX at worldPos with pitch randomization and zero idle Workspace emitters
function SpatialAudioPool.playAt(assetId: string, worldPos: Vector3, volume: number?, pitchJitter: number?)
	local voice = acquireVoice()
	if not voice then
		return
	end

	local jitter = pitchJitter or DEFAULT_PITCH_JITTER
	voice.anchor.WorldPosition = worldPos
	voice.player.AssetId = assetId
	voice.player.Volume = volume or 1
	voice.shifter.Pitch = 1 + rng:NextNumber(-jitter, jitter)

	-- Parent into Workspace ONLY while actively playing (zero dormant AudioEmitters!)
	voice.anchor.Parent = getHostPart()

	local function releaseVoice()
		voice.player:Stop()
		voice.anchor.Parent = nil -- Detach from Workspace immediately to eliminate per-frame attenuation math
		voice.busy = false
	end

	local function startPlayback()
		voice.player.TimePosition = 0
		voice.player.Ended:Once(releaseVoice)
		voice.player:Play()
	end

	-- Guard mobile RAM unloads: never stall gameplay frame waiting on unloaded buffer
	if not voice.player.IsReady then
		task.defer(function()
			local deadline = os.clock() + 0.35
			while not voice.player.IsReady and os.clock() < deadline do
				task.wait()
			end
			if voice.player.IsReady then
				startPlayback()
			else
				releaseVoice()
			end
		end)
	else
		startPlayback()
	end
end

function SpatialAudioPool.destroyAll()
	for _, voice in pool do
		voice.anchor:Destroy()
	end
	table.clear(pool)
	if hostPart then
		hostPart:Destroy()
		hostPart = nil
	end
end

return SpatialAudioPool
```

### Pattern 4: Client-Only 30–70 ms Hitstop & Non-Drifting Rotational Trauma Shake

```luau
--!strict
-- ReplicatedStorage/Modules/CombatJuice.luau
-- Purely visual client-side hitstop (Server Authority safe) + non-drifting rotational trauma shake.

local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local MAX_SHAKE_DEG = 3.5 -- Keep clamped for mobile touch aiming comfort
local FALLOFF_MIN_STUDS = 150
local FALLOFF_MAX_STUDS = 350

local CombatJuice = {}
local trauma = 0
local lastAppliedOffset = CFrame.identity

-- Client-only 30-70ms hitstop: NEVER pause server physics simulation!
function CombatJuice.hitstopTracks(tracks: { AnimationTrack }, durationSec: number)
	local clamped = math.clamp(durationSec, 0.03, 0.07)
	local savedSpeeds: { [AnimationTrack]: number } = {}
	for _, track in tracks do
		if track.IsPlaying then
			savedSpeeds[track] = track.Speed
			track:AdjustSpeed(0)
		end
	end
	task.delay(clamped, function()
		for track, speed in savedSpeeds do
			if track.IsPlaying then
				track:AdjustSpeed(speed)
			end
		end
	end)
end

function CombatJuice.addTraumaAt(amount: number, sourcePos: Vector3)
	local cam = Workspace.CurrentCamera
	if not cam then
		return
	end
	local dist = (cam.CFrame.Position - sourcePos).Magnitude
	local falloff = 1 - math.clamp((dist - FALLOFF_MIN_STUDS) / (FALLOFF_MAX_STUDS - FALLOFF_MIN_STUDS), 0, 1)
	if falloff <= 0 then
		return
	end
	trauma = math.clamp(trauma + amount * falloff, 0, 1)
end

-- Remove previous frame's rotational offset BEFORE applying new one -> zero cumulative camera drift
RunService.PreRender:Connect(function(dt: number)
	local cam = Workspace.CurrentCamera
	if not cam then
		return
	end
	if lastAppliedOffset ~= CFrame.identity then
		cam.CFrame *= lastAppliedOffset:Inverse()
		lastAppliedOffset = CFrame.identity
	end
	if trauma <= 0.001 then
		trauma = 0
		return
	end
	local t = os.clock() * 24
	local shake = trauma * trauma
	local maxRad = math.rad(MAX_SHAKE_DEG) * shake
	local rx = math.noise(t, 1.37) * maxRad
	local ry = math.noise(t, 5.91) * maxRad
	local rz = math.noise(t, 9.43) * maxRad * 1.25

	lastAppliedOffset = CFrame.Angles(rx, ry, rz)
	cam.CFrame *= lastAppliedOffset
	trauma = math.max(0, trauma - dt * 1.8)
end)

return CombatJuice
```

### Pattern 5: Figma MCP -> `Roblox_Studio:upload_image` + Responsive UI Hygiene Sequence

```text
# 1. Batch-upload Figma MCP sliced frames/icons directly as "Image" (NEVER "Decal")
Roblox_Studio:upload_image(urls=[
    "https://www.figma.com/api/mcp/asset/<frame_9slice_uuid>",
    "https://www.figma.com/api/mcp/asset/<coin_icon_uuid>"
])
# -> Configure panel ImageLabel: ScaleType=Slice, SliceCenter=Rect.new(16,16,48,48), Size=UDim2.fromScale(...)
# -> Attach UIAspectRatioConstraint to all icon buttons; use ScreenInsets=CoreUISafeInsets
# -> Gate touch HUD scaling with UserInputService.PreferredInput (NOT TouchEnabled)
# -> Keep static HUD in plain Frames (reserve CanvasGroup ONLY for compact fading modals!)

# 2. Verify post-Apr 30, 2026 thumbstick clearance + visual polish critique
Roblox_Studio:get_roblox_skill(name="rbx-device-simulator-lua")
# -> Capture phone landscape, phone portrait, tablet via screen_capture -> inspect with multimodal critic
```

---

## Primary Citations & Cross-References

### Internal Knowledge Base Cross-References
- **3D/4D Geometry, Blender MCP Cleanup & Mobile VRAM Budgets:** [kb/04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md)
- **Account Air-Gap Firewall (`store_image`/`generate_texture` Ban Hazard) & Runtime AI:** [kb/06-runtime-ai-economics-and-safety.md](./06-runtime-ai-economics-and-safety.md)
- **Engine 2026 Radar & Mandatory Cutoffs:** [kb/01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md)
- **Autonomous Visual QA & Device Testing Loops:** [kb/07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md)
- **Anti-Slop Visual Retention & QPTR Benchmarks:** [kb/08-anti-slop-growth-monetization-and-matrices.md](./08-anti-slop-growth-monetization-and-matrices.md)
- **Actionable Playbooks:** [playbooks/asset-factory-pipeline.md](../playbooks/asset-factory-pipeline.md) · [playbooks/feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [radar/tech-radar.md](../radar/tech-radar.md) · [AGENTS.md](../AGENTS.md)

### Verified Primary & Community Citations
1. Roblox Live Studio `get_best_practices` (updated 2026-12-15) & 51 `Roblox_Studio` MCP tool schemas (`L3-Live-Verified`, Phase 0 Baseline)
2. Mandatory Feb 18, 2027 Avatar Joint Upgrade Cutoff (`#5011479`, `L2`): https://devforum.roblox.com/t/action-required-avatar-joint-upgrade-on-february-18/5011479
3. `AnimationConstraint` Official API Docs (`L2`): https://create.roblox.com/docs/reference/engine/classes/AnimationConstraint
4. `ImprovedAnimationConstraint` Mass-Independent Tracking (`#4700211`, `L2`): https://devforum.roblox.com/t/improved-animationconstraint-stable-mass-independent-tracking-for-physically-simulated-joints/4700211
5. Avatar Joint Upgrade Live Launch & R6 Exclusion (`#4298561`, `L2`): https://devforum.roblox.com/t/avatar-joint-upgrade-for-physically-simulated-character-movement-is-now-live/4298561
6. `AnimationGraph` Full Release & `Blend2D` Negative-Y Bug (`#4739840`, `L2`/`L0`): https://devforum.roblox.com/t/full-release-animation-graphs-create-complex-character-motion-visually/4739840
7. `AnimationGraph` Additive/Subtractive & `TimePosition` Gaps (`#4591415`, `L1`): https://devforum.roblox.com/t/animation-graph-request-additive-subtractive-animations-timeposition-support/4591415
8. Segment Any Mesh & Multi-Part Generation (`#4678458`, `L2`): https://devforum.roblox.com/t/early-preview-generate-3d-models-segmented-into-multiple-parts/4678458
9. Cascadeur Official Platform & Direct Roblox R15 Export (`L2`): https://cascadeur.com · https://www.youtube.com/watch?v=WQRzvZGmJjo · https://www.youtube.com/watch?v=LFaIsUNdJu8
10. DeepMotion Animate 3D Native R15 & Rokoko+Cascadeur Workflows (`L1`): https://www.youtube.com/watch?v=cIYo5I5kf_s · https://www.youtube.com/watch?v=S-6OTxPDOO0 · https://www.youtube.com/watch?v=C2sVpnCIK74
11. Modular Audio API, Acoustic Simulation & Mobile Unload Docs (`L2`): https://create.roblox.com/docs/sound
12. Dormant `AudioEmitter` 12 ms/frame CPU Spike (`#3928632`, `L2`): https://devforum.roblox.com/t/audio-api-performance-issue/3928632
13. `StreamingEnabled` Audio Emitter Global Playback Bug (`#3619949`, `L2`): https://devforum.roblox.com/t/audio-api-streaming-issue/3619949
14. `AudioSpeechToText` Full Release (`#4357786`, `L2`): https://devforum.roblox.com/t/full-release-speech-to-text-api/4357786
15. `AudioTextToSpeech` Official API Docs (`L2`): https://create.roblox.com/docs/reference/engine/classes/AudioTextToSpeech
16. Asset Versioning URI Rollout (`#4977769`, `L2`): https://devforum.roblox.com/t/asset-versioning-is-coming-to-meshes-images-audio-and-video/4977769
17. 30-Tool AI Gamedev Commercial License Audit (`L1`): https://www.reddit.com/r/aigamedev/comments/1xc252o/i_read_the_license_terms_of_30_ai_gamedev_tools/
18. 53-Export AI Game Audio DSP Audit — ElevenLabs vs. Suno (`L1`): https://www.reddit.com/r/aigamedev/comments/1ysl6x6/we_ran_a_dsp_audit_on_53_ai_game_audio_exports/
19. `SurfaceAppearance` PBR & 4K VRAM Docs (`L2`): https://create.roblox.com/docs/art/modeling/surface-appearance
20. 9-Slice UI & `CanvasGroup` VRAM Docs (`L2`): https://create.roblox.com/docs/ui/9-slice
21. Character Controller Library & Apr 30, 2026 Mobile Thumbstick Shift (`#4565267`, `L2`): https://devforum.roblox.com/t/full-release-the-future-of-character-movement-character-controller-library/4565267
22. Mobile UI Layout & 30-Second Churn Retention Benchmarks (`L1`): https://www.reddit.com/r/ROBLOXStudio/comments/1xg5wgm/how_would_you_fix_this_mobile_ui/ · https://www.reddit.com/r/robloxgamedev/comments/1sakqj4/i_tracked_retention_on_my_roblox_game_for_3/
23. Front-End Aesthetic Rejection vs. Retention Paradox (`L1`): https://www.reddit.com/r/aigamedev/comments/1wjm00u/my_game_gets_called_ai_slop_before_anyone_plays/
24. `ParticleEmitter` Flipbooks & Overdraw Docs (`L2`): https://create.roblox.com/docs/effects/particle-emitters
25. Creator Roadmap Spring 2026 — Acoustic Simulation & 4K Textures (`#4625473`, `L2`): https://devforum.roblox.com/t/creator-roadmap-2026-spring-update/4625473
26. Lighting, Atmosphere, VFX & Screenshot-in-the-Loop Critique Postmortems (`L1`): https://www.youtube.com/watch?v=vkEXLmRAQgs · https://www.youtube.com/watch?v=TkNZETIu0CM · https://www.youtube.com/watch?v=eg43V2LiDEI · https://www.youtube.com/watch?v=RUtg5Kw0oIY
27. RDC 2026 Discovery Algorithm — First Play Bounce Rate `<60s` (`L2`): https://www.youtube.com/watch?v=bkRZeTZAvLw
28. Headless Studio MCP Viewport & `video_capture` Limits (`#5038555`, `L2`): https://devforum.roblox.com/t/early-access-program-headless-roblox-studio-mcp/5038555
29. Figma-to-Roblox Automation Bridges (`L1`): https://figbloxui.dev
30. Roblox Open Cloud Assets API Docs (`L2`): https://create.roblox.com/docs/cloud
31. Responsive AI UI Tutorials — `UIStroke`/`UIGradient`/Scale (`L1`): https://www.youtube.com/watch?v=WWDQa8J4WpM · https://www.youtube.com/watch?v=IKQDzOjtgAQ
32. Server Authority Live Debugging & `AnimationTrack` Streaming Note (`#5035614`, `L2`): https://devforum.roblox.com/t/server-authority-improvements-and-whats-next/5035614
