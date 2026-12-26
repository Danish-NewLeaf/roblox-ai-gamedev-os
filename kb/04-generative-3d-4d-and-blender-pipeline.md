# 04 — Generative 3D/4D, World Models & The Automated Blender Factory

```yaml
pillar: 04-generative-3d-4d-and-blender-pipeline
last_verified: 2026-12-26
primary_sources_count: 37
```

## TL;DR Paradigm Shift

Dropping raw text-to-3D meshes directly into Roblox Studio destroys mobile games: raw AI exports arrive as 35k–250k triangle polygon soup with fragmented UV confetti, DirectX `-Y` inverted normals, **4K `SurfaceAppearance` PBR maps (~89.48 MB compressed VRAM for a single asset = 64× a 512 px map)**, broken pivots, and `PreciseConvexDecomposition` physics bombs. Meanwhile, prompting Roblox Studio's built-in AI tools on a main DevEx-linked account exposes studios to automated **permanent account termination** from silently auto-uploaded reference/output assets.

By December 2026, production teams replace ad-hoc 3D prompting with a **5-Tier Unified Geometry Engine** backed by a **Dual-MCP Automated Blender Factory (`blender_blender` → `Roblox_Studio` Open Cloud)**:

1. **Tier 1 (`ProceduralModel` + 62 Terrain Slots):** Attribute-driven Luau generators compiling upfront with **`0 ms/frame` runtime script overhead** and near-zero VRAM.
2. **Tier 2 (`Cube 3D` / `CubePart` 4D):** Schema-governed rigid-body multi-part synthesis (`GenerationService:GenerateModelAsync`, `0.743` Part F-score / `0.974` Holistic F-score, ~7.8 ms/token / ~4 s/object) for functional greyboxing and runtime UGC.
3. **Tier 3 (External SOTA 3D AI → Headless Blender Factory → Open Cloud `AssetCatalog`):** Route props/heroes across Meshy 7.x, Tripo 3.1/H3.5, Hunyuan3D 3.x, TRELLIS.2, and Rodin Gen 2.5 → automated `bpy` retopo, UV pack, Cycles OpenGL `+Y` normal + `EMIT`-routed Metalness bake (`256–1024 px`) → `render_viewport_to_path` QA → Open Cloud `POST /assets/v1/assets` (`"Model"` / `"Image"`, never `"Decal"`) → `MeshId` GPU hardware instancing.
4. **Tier 4 (`EditableMesh` Batching + Parallel Queries):** Sept 2026's **9 batching APIs + Parallel Luau queries** unlock **640,000 animated grass blades at ~105 FPS** via a single instanced `EditableMesh`, bypassing the ~8 client memory wall via `SetFaceUVs` atlasing.
5. **Tier 5 (`SLIM` Cloud LODs + World-Model Mesh Bridge):** Cloud composite LODs cutting up to **-93% triangles** and **-60% RAM** (`~160k → ~92k` instances), paired with headless Blender `64×64`-stud chunking (`<=18k tris/chunk`) for `.GLB`-exporting world models (**World Labs Marble**, **HunyuanWorld 1.0**).

---

## Mental Model & Architecture

Every geometric asset is routed to the lowest-cost tier capable of delivering its silhouette and gameplay articulation, then passes through deterministic poly/VRAM/collision gates before entering `ReplicatedStorage.AssetCatalog`.

```mermaid
flowchart LR
    A["Asset Requirement: Architecture / Functional Prop / Hero / Dynamic / Vista"] --> B{"Tier Router"}
    B -->|"Tier 1: Parametric / Modular"| T1["Native ProceduralModel (OnGenerate + params:Pause) + Terrain:SetMaterialSlot (62 Slots)"]
    B -->|"Tier 2: Rigid 4D / Runtime UGC"| T2["CubePart 4D (GenerateModelAsync / generate_mesh <=8 parts / segment_mesh <=5 parts)"]
    B -->|"Tier 3: Production Props & Heroes"| T3["External 3D AI (Meshy 7.x / Tripo / Hunyuan3D / TRELLIS.2 / Rodin 2.5)"]
    B -->|"Tier 4: Mass Animated / Dynamic"| T4["1 Shared Instanced EditableMesh (9 Batch APIs + Parallel Luau + SetFaceUVs Atlas)"]
    B -->|"World Vista (.GLB)"| WM["World Labs Marble / HunyuanWorld 1.0 (64x64 Stud Blender Chunk <=18k Tris + Collider .GLB)"]
    T3 --> BL["Dual-MCP blender_blender Factory: Sanitize, -Z Pivot, Retopo, UV Pack, Cycles Bake (512-1024px OpenGL +Y, EMIT Metalness)"]
    WM --> BL
    BL --> QA["Visual QA Gate: render_viewport_to_path + read_file (Check Normals, Silhouette, Bake Rays)"]
    QA -->|Pass| OC["Roblox_Studio:open_cloud_invoke POST /assets/v1/assets (Model / Image ONLY) -> insert_asset"]
    OC --> CAT["ReplicatedStorage.AssetCatalog (MeshId GPU Instancing + Box/Hull Colliders)"]
    T1 --> SLIM["Tier 5: StreamingEnabled + SLIM Cloud LODs (-93% Tris, -60% RAM, ~160k -> ~92k Instances)"]
    T2 --> SLIM
    T4 --> SLIM
    CAT --> SLIM
```

---

## Verified Systems, Techniques & Hard Numbers

### 1. Tier 1 — Native `ProceduralModel` & Custom Terrain Slots

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "One-off part-placing loops, manual size duplicates, and global SetBaseMaterialOverride terrain hacks"
```

- **Architecture & Runtime Cost (`L3-Live-Verified`, DevForum `#4642542` Full Release May 18, 2026):** A `ProceduralModel` binds a `Generator` `ModuleScript` returning `Attributes` + `OnGenerate(params, targetContainer)` (plus `WaitForGenerationAsync`, `ForceGeneration`, `GenerationError`). It compiles geometry upfront at Edit/attribute-change time and runs with **`0 ms/frame` Luau execution overhead at runtime**—rendering identically to static geometry and preserving GPU hardware instancing when assembling shared base primitives/meshes with native `Material`/`MaterialVariant` (near-zero VRAM).
- **Mandatory Implementation Rules:**
  - Call **`params:Pause()`** inside generation loops to respect engine yield budgets and timeouts.
  - Hand edits to generated child instances are **wiped on regeneration**; `ProceduralModel` cannot live inside `Actor`s or `Package`s; Creator Store imports enforce `Sandboxed = true`.
  - **Studio MCP Exposure:** `generate_procedural_model` supports `attachedImageUri` (via `store_image`, max 5 MB) and explicit `partNames` (up to 8 parts).
  - **Terrain Biome Unification (`L3-Live-Verified`):** Pair with **`Terrain:SetMaterialSlot()`** (up to **62 material slots**, slots 2–22 defaults, plus `ReadVoxelChannels`/`WriteVoxelChannels` + `MaterialVariant`) to author multi-biome worlds without global `SetBaseMaterialOverride()`/`SetMaterialColor()` hacks.

---

### 2. Tier 2 — `Cube 3D` & `CubePart` 4D Functional Generation

```yaml
status: TRIAL
verification: L2-Primary-Verified
leverage: High
mobile_risk: Medium
last_verified: 2026-12-26
replaces: "Deprecated GenerationService:GenerateMeshAsync (cutoff March 18, 2026) and monolithic fused meshes"
```

- **Foundation Architecture (`arXiv:2503.15475`, `arXiv:2605.28763v1` SIGGRAPH 2026):**
  - **Cube 3D:** 1.8B-parameter native 3D shape-tokenization VQ-VAE (scaled 512 → 1,024 shape tokens) + autoregressive transformer; open weights `Roblox/cube3d-v0.1` / `v0.5` on Hugging Face (OpenRAIL license—audit checkpoint terms before commercial off-Roblox self-hosting). CUDA Graphs + KV caching (June 2025) cut autoregressive latency from **>60 ms/token to ~7.8 ms/token (~4 seconds per full object)**.
  - **`CubePart` 4D (Roblox + CMU + Stanford, `Roblox/cubepart`):** 3DShape2VecSet VAE + 1.9B flow-matching MM-DiT (21 layers, Qwen-VL text encoder) + **4 zero-initialized Cross-Part Attention blocks at layers 1, 5, 9, 17**, trained on **462K assets / 2.02M parts** (11× PartVerse-XL). Inference runs 2–3 s Stage 1 + 3–4 s Stage 2 on H200.
  - **Verified PartObjaverse-Tiny Benchmarks (`arXiv:2605.28763v1`):** **Part F-score `0.743`** (beating SAM3+OmniPart `0.630`, PatchAlign3D+HoloPart `0.549`, PartPacker `0.475`, PartCrafter `0.290`) and **Holistic F-score `0.974`**.
- **Engine & Studio MCP Surface (`L3-Live-Verified`):**
  - **Runtime API:** **`GenerationService:GenerateModelAsync(inputs, schema)`** — accepts `TextPrompt`, `Image` (`Content`), `Size` (`Vector3`), `MaxTriangles`, `GenerateTextures`, and `PredefinedSchema` (`"Car5"` = chassis + 4 discrete wheels; `"Body1"` = single body) or custom open-vocabulary `SchemaDefinition` `Groups`. Treats schemas as an API contract binding generated parts directly to deterministic Luau scripts.
  - **Studio MCP Tools:** `generate_mesh(segmentation="explicit", partNames=[...])` splits prompts into up to **8 named sub-parts** (`maxTriangles` `12–20,000`, Studio default ~10k); **`segment_mesh`** splits an existing imported single-piece mesh into up to **5 named movable sub-parts** for hinging/articulation.
- **Hard Operational Limits:**
  - **Strict rigid-body only (`arXiv:2605.28763v1`):** No skinned vertex weights for deformable characters; exhibits residual **part-boundary interpenetration** and occasional **left/right spatial mirror swaps**.
  - Studio generation rate cap: **5 generations/min** (`#3558947`); runtime `GenerationService` enforces dynamic concurrency limits and safety moderation (`Moderation failed`—always wrap in `pcall()`). Roblox Staff (`@NickyLarson82`, `#4678458`) explicitly position Cube/Segmentation as a prototyping companion, not a Blender replacement for hero assets.

---

### 3. Tier 3 — External SOTA 3D AI → Dual-MCP Blender Factory → Open Cloud `AssetCatalog`

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Manual Blender decimation, raw AI .glb drops into Studio, and duplicate MeshId uploads"
```

#### 3A. External 3D Generator Routing Matrix (2026 Verified Benchmarks)

| Generator | Deployment & License | Verified Topology & Poly Benchmarks | Best Roblox Role | Primary Trap / Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **Meshy (7.x / 7.5)** | Cloud SaaS + API + Roblox MCP | **82%–86% quads**, fewest open edges & UV islands (`r/TopologyAI/1ym2pil`); up to 8K PBR | **Default production prop & decal weapon generator** | Raw 4K/8K textures crush mobile VRAM; prompt "unlit flat albedo" & downsample to 512 px in Blender. |
| **Tripo (3.1 / H3.5)** | Cloud SaaS + API *(free tier bans commercial use!)* | Strong silhouette accuracy, **but heavily triangulated (~46k faces test char; >4,300 open edges on hard-surface sawmill)** | Fast greybox blockouts & stylized creature silhouettes | Fragmented UVs & open edges require mandatory Blender weld + UV repack; pay commercial tier before shipping. |
| **Hunyuan3D (3.x / 3.6 Pro)** | **Open-weight (local GPU)** + pay-per-call API | Strongest hard-surface mechanical edges, **but ships ~66k raw faces** keeping micro-detail as geometry | High-volume hard-surface props, sci-fi weapons, batch pipelines | Never import raw; bake micro-detail onto low-poly normal maps & repack fragmented UV islands in Blender. |
| **TRELLIS / TRELLIS.2** | **Open-source** (`github.com/microsoft/TRELLIS`), local GPU | SLAT / O-Voxel dual-grid with crisp sharp edges; near-\$0 marginal cost | Zero-recurring-cost local prototyping & IP-private pipelines | Softer base textures; follow with Cycles bake or Studio `generate_texture` restyle pass. |
| **Hyper3D Rodin (Gen 2.5)** | Cloud Pro/Enterprise + API | Highest material fidelity (~35k faces test char), aggressive detail stripping on some rerolls | Close-up hero weapons, lobby centerpieces, showcase statues | Too heavy raw + higher credit burn on rerolls; mandatory Blender high-to-low 1024 px bake (<12k tris). |
| **Sparc3D / Kaedim** | Sparc3D: OSS 1024³ sparse cube; Kaedim: \$150–\$400+/mo human-QA | Sparc3D: watertight manifold bases; Kaedim: studio-clean topology + UVs + LODs | Sparc3D: clean sculpt bases; Kaedim: zero-artist funded studio hero outsourcing | Sparc3D lacks animation edge loops; Kaedim carries high per-asset cost (~\$3–\$10/model). |

#### 3B. Dual-MCP Automated Factory (`blender_blender` → `Roblox_Studio`)
1. **Headless / Interactive Blender Processing (`execute_blender_code` / `execute_blender_code_for_cli`):** Ingest `.glb`/`.fbx` → join & remove doubles/loose geo → recalculate outward normals → align front to **`-Z`** & snap bottom-center pivot to `(0, 0, 0)` → `Apply All Transforms` (`Scale = 1.0`) → Decimate (hard-surface) or Voxel+QuadriFlow (organic) strictly under tier poly cap → Smart UV Project + Pack (margin `0.015`, bake margin `8 px` to stop mobile mipmap seam bleed) → Cycles High-to-Low Bake:
   - Unlit Diffuse `ColorMap` + **15%–25% AO** blended into albedo (because `SurfaceAppearance` has no `AOMap` slot).
   - **OpenGL `+Y up` Tangent-Space `NormalMap`** (`normal_r='POS_X'`, `normal_g='POS_Y'`, `normal_b='POS_Z'`).
   - Linear `RoughnessMap`.
   - **`EMIT`-Routed `MetalnessMap`** (Cycles lacks a native `METALNESS` bake pass; temporarily route high-poly BSDF `Metallic` socket → `ShaderNodeEmission` → `Material Output` and bake `type='EMIT'`).
   - Re-wire clean `Principled BSDF` and export `.glb` (`export_normals=True`, `export_tangents=True`).
2. **Mandatory Visual QA Gate:** Call `blender_blender:render_viewport_to_path` and inspect the render with `read_file` to catch inverted bumps, black cage-ray misses, or collapsed silhouettes *before* uploading.
3. **Open Cloud Ingestion & `MeshId` Hardware Instancing:** Call `Roblox_Studio:open_cloud_invoke` on **`POST /assets/v1/assets`** (max **5 files × 20 MB**; `.glb`/`.fbx`/`.png`/`.ogg`/etc.):
   - Use **`"assetType": "Model"`** for `.glb`/`.fbx` meshes and **`"assetType": "Image"`** for standalone textures/UI PNGs — **NEVER `"Decal"`** (a Decal ID silently fails in `SurfaceAppearance`, `ImageLabel`, and `ParticleEmitter`!).
   - Poll `GET /assets/v1/operations/{operationId}` → `insert_asset` **once** into **`ReplicatedStorage.AssetCatalog`**, then `Clone()` post-import everywhere. Roblox GPU hardware instancing batches draw calls **ONLY** when instances share the exact same `MeshId` and material configuration!
   - *CI/CD & Asset Versioning Note:* Use **`asphalt`** or **`rbxcloud`** for automated Rojo asset sync outside MCP. Prepare for **Asset Versioning** (`rbxassetid://1234&version=3`, rolling out **Jan 19 / Feb 17, 2027**, `#4977769`): bare `rbxassetid://1234` stays frozen at v1 forever; dynamic latest resolution requires `AssetService:GetLatestVersionUriAsync()`.

---

### 4. Tier 4 — `EditableMesh` Single-Mesh Instancing, Sept 2026 Batching APIs & Parallel Queries

```yaml
status: TRIAL
verification: L2-Primary-Verified
leverage: Extreme
mobile_risk: Medium
last_verified: 2026-12-26
replaces: "Per-tile EditableMesh spam (hits ~8 client wall) and skinned-mesh foliage swarms"
```

- **Sept 15, 2026 Full Release (`#4779401`, 12,580 views, 560 likes):** Shipped **9 bulk batching APIs** (up to **~8× faster** by eliminating per-vertex Luau↔C++ bridge overhead) plus thread-safe **Parallel Luau Queries** (`RaycastLocal`, `FindClosestPointOnSurface`, `FindClosestVertex`, `Get*` safe inside Actors).
- **Verified Production Benchmark (`@chkfla2`, `#4779401`):** 10,000 animated grass blades jumped from ~65 FPS to **~110 FPS**, and by **instancing 1 shared `EditableMesh` across multiple `MeshPart`s**, achieved **640,000 animated blades of grass across 400 studs at ~105 FPS**—impossible with skinned meshes.
- **3 Mandatory Production Workarounds for `EditableMesh` Engine Traps:**
  1. **Defeating the ~8 Client Memory Wall (`#3683517`, `#4219561`):** Live clients silently fail / return `nil` around **~8 complex `EditableMesh` objects** even when device RAM usage is <10% (while passing in Studio). **Fix (`@East98`):** Pack dynamic geometry into **1 shared `EditableMesh`** (hard cap: **60,000 vertices / 20,000 triangles**) and vary surface textures per face using **`SetFaceUVs`** mapped to a shared texture atlas; explicitly call `:Destroy()` on unused editables.
  2. **Handling Undocumented `HTTP 429` Burst Cooldown (`#3525044`):** `AssetService:CreateEditableMeshAsync()` performs a hidden network call and throws **`HTTP 429` after ~100 burst calls**, with cooldown persisting across Play Mode restarts. **Fix:** Wrap in `pcall()`, cache results, and use exponential backoff.
  3. **Handling Zero Serialization (`#4867588`, `#4515374`):** Neither `EditableMesh` inside `ProceduralModel` (Staff `@monsterjunjun`) nor live `GeometryService` (`FragmentAsync`/`SweepPartAsync`) `MeshPart`s (Staff `@caepris`) serialize to `.rbxl` or survive Edit→Test transitions. **Fix:** Execute `EditableMesh` synthesis **client-side** (editables do not replicate from server) and invoke **`ProceduralModel:ForceGeneration()`** on join/load.

---

### 5. Tier 5 — `SLIM` Cloud LODs (Scalable Lightweight Interactive Models)

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "StreamingMesh blobs, manual low-poly LOD swaps, and cranking StreamingTargetRadius"
```

- **Cloud Composite LOD Pipeline (`Enum.ModelLevelOfDetail.SLIM`, `Workspace.EnableSLIMAvatars`):** Transcodes multi-part kitbashed or AI-populated compositions into unified cloud-built composite LODs with hidden-surface removal and CDN delivery (SIGGRAPH Advances in Real-Time Rendering + RDC 2026 Creator Keynote).
- **Verified Official Benchmarks (RDC 2026, `track-e.md`):**
  - Triangles: **`~20M → ~3.35M`** (up to **`-93%` triangles**)
  - Client RAM / Memory: up to **`-60%` RAM**
  - Client DataModel Instances: **`~160k → ~92k`**
  - Draw Calls: **`~2,400 → ~1,450`**
- **Hard Prerequisites & Silent Disqualification Trap (`L3-Live-Verified`, `#4632702`):**
  - Requires **`Workspace.StreamingEnabled = true`**, a **published place**, and **Team Create enabled**.
  - **Skip moving or animated models** (static landmarks/architecture only for model SLIM).
  - **Avatar SLIM Caveat (Oct 20, 2026 Staff Update, `#4632702`):** SLIM **silently refuses to generate LODs** for any avatar modified dynamically via `StarterPlayerScripts` or `StarterCharacterScripts`. Use static `StarterCharacter` with `LevelOfDetail = Enum.ModelLevelOfDetail.SLIM` for 50–100+ player worlds.

---

### 6. World-Model-to-Roblox Spatial Bridge

```yaml
status: TRIAL
verification: L2-Primary-Verified
leverage: High
mobile_risk: Medium
last_verified: 2026-12-26
replaces: "Attempting to render raw 3D Gaussian Splats in Roblox or importing 1M-tri monolithic worlds"
```

| World Model Category | Examples | Export Artifacts | Roblox Compatibility & Verdict |
| :--- | :--- | :--- | :--- |
| **Pixel-Locked Video World Models** | **DeepMind Genie 3** (24 fps, 720p, persistent memory), **Genie 4** (native audio + Gemini reasoning + live text-steering), **Decart Oasis** | Autoregressive video frames ONLY (zero native mesh/scene export) | **`HOLD` for production geometry / `ASSESS` for pre-vis only.** Use strictly for mood-boarding, biome look-dev, and feel prototyping. |
| **`.GLB`-Exporting 3D World Models** | **World Labs Marble** (600k–1M tri `.GLB` + collider `.GLB` + `.SPZ`/`.PLY`), **Tencent HunyuanWorld 1.0 / 1.1** (`arXiv:2507.21809`, open-ecosystem semantically layered `.GLB`/`.OBJ` + 3DGS) | Textured high-poly `.GLB` + separate collider `.GLB` + Gaussian Splats | **`TRIAL` via Headless Blender Spatial Bridge.** Raw `.SPZ`/`.PLY` splats CANNOT run in Roblox (no custom HLSL/GLSL fragment shaders; `EditableMesh` 60k vert / 20k tri cap; CPU `BillboardGui` hacks crash mobile). |

- **Production Spatial Bridge Pipeline (Usable Today):**
  1. Export textured `.GLB` + collider `.GLB` from **Marble** or **HunyuanWorld 1.0**.
  2. Run headless **`blender_blender`** spatial grid partitioning: slice world into **`64×64`-stud tiles** (enabling `StreamingEnabled` frustum/distance culling).
  3. Quadric-decimate every chunk strictly to **`<= 18,000` triangles** (safe margin under Roblox's 20k `MeshPart` cap).
  4. Repack UVs and Cycles-bake **`512–1024 px` OpenGL `+Y`** PBR maps per chunk (`SurfaceAppearance`).
  5. Process the separate **collider `.GLB`** via convex hull decomposition or welded invisible primitive proxies; set all visual world chunks to `CanCollide = false`, `CollisionFidelity = Box`, `CanTouch = false`, `CanQuery = false`.
  6. Import chunks into Studio with **`StreamingEnabled = true`** and **`Enum.ModelLevelOfDetail.SLIM`** enabled.

---

### 7. Hard Mobile Performance, VRAM, Normal, Collision & Rigging Budgets

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Extreme
mobile_risk: Critical
last_verified: 2026-12-26
replaces: "Shipping raw 4K generate_texture outputs, 20k-tri clutter, DirectX normals, and PreciseConvexDecomposition"
```

#### 7A. Exact Polygon & Scene Budgets
| Asset Tier | Engine Hard Cap | 60 FPS Mobile Target | `RenderFidelity` | `CollisionFidelity` |
| :--- | :--- | :--- | :--- | :--- |
| **Small Clutter / Pickups** | 20,000 tris / `MeshPart` | **`<= 1,000` tris** (100–1k) | `Performance` / `Automatic` | **`Box`** (`CanCollide/Touch/Query = false`) |
| **Standard Props / Weapons / Foliage** | 20,000 tris / `MeshPart` | **`<= 4,000` tris** (500–4k) | `Automatic` | **`Hull`** (or `Box` if decorative) |
| **UGC Rigid Accessories** | **`4,000` tris hard cap** | **1,500–3,500 tris** | `Automatic` | N/A (accessory) |
| **Hero Assets / Vehicles / Bosses** | 20,000 tris / `MeshPart` | **`<= 15,000` tris** total (5k–15k) | `Precise` (hero ONLY) | **`Hull`** or primitive compound proxies |
| **Scene Mobile Envelope (`Shift+F2`)** | — | **`< 1,000` draw calls**, **`< 1,000,000` visible tris** (~40k/zone) | Pair with **`SLIM`** | Verify via *Collision Fidelity* overlay |

#### 7B. Exact Mobile VRAM Math (`4K` = `64×` `512 px`!)
Roblox permits up to `4096×4096` textures (marketplace avatar accessories remain capped at `2048×2048`), and `Roblox_Studio:generate_texture` defaults to `model="Quality"` (**4K PBR**). On 2–3 GB mobile devices sharing RAM and VRAM, a 4-map `SurfaceAppearance` (`ColorMap`, `NormalMap`, `RoughnessMap`, `MetalnessMap`) scales quadratically:

| Resolution | Target Object Footprint | Compressed GPU Memory / Map *(~1 BPP BC7/ASTC 4×4 + 1.333× mip chain)* | **Total 4-Map `SurfaceAppearance` VRAM** | Multiplier vs. `512 px` | Mobile Rule |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`128–256 px`** | Small props (~5×5 studs) | ~22–87 KB | **~0.09–0.35 MB** | 0.06×–0.25× | Prefer shared `1024 px` atlas across 8–16 props |
| **`512 px`** | Standard props/NPCs (~10×10 studs) | ~349 KB | **~1.40 MB** | **1× (Baseline)** | **Default mobile sweet spot** |
| **`1024 px`** | Large structures/heroes (~20×20+ studs) | ~1.40 MB | **~5.59 MB** | 4× | **Hard mobile ceiling**; omit unused `MetalnessMap` |
| **`2048 px`** | Marketplace avatar ceiling | ~5.59 MB | **~22.37 MB** | **16×** | Avoid on bulk environment props |
| **`4096 px`** | `generate_texture(Quality)` default! | ~22.37 MB *(~89 MB RGBA8 decode buffer!)* | **`~89.48 MB` (ONE asset!)** | **`64×`** | **`HOLD` ON MOBILE** — triggers blurry mip locks or VRAM OOM crashes |

#### 7C. Normal Polarity, AlphaMode, Collision & R15 Cage Rules
- **Normals:** Strictly **OpenGL tangent-space `+Y up`** (`normal_g='POS_Y'`). DirectX `-Y` maps invert bumps into craters unless green-flipped (`1 - G`).
- **AlphaMode:** Prefer `Enum.AlphaMode.Overlay` over `Transparency` (avoids mobile alpha-blending overdraw).
- **No `UCX_` Auto-Colliders:** Roblox's 3D Importer ignores Unreal-style `UCX_` meshes. Build concave arches/caves/buildings using visual `MeshPart` (`CanCollide=false`, `CollisionFidelity=Box`, `CanTouch=false`, `CanQuery=false`) + welded invisible primitive `Part`/`WedgePart` collision proxies (`Transparency=1`, `CastShadow=false`).
- **R15 `_InnerCage` / `_OuterCage` Exact UV Parity:** Suffix-named (`Jacket`, `Jacket_InnerCage`, `Jacket_OuterCage`) with `Uses Cages` enabled. **Roblox pairs cages via identical UV coordinates, NOT world position**—never re-run UV unwrapping/packing on cage meshes!

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

> **All items below are explicitly marked `HOLD` — enforce hard automated blocks.**

### 1. `HOLD` — Studio AI Permanent Account-Ban Hazard (Air-Gap Hygiene Mandatory!)
- **Failure Mode (`L1-Multi-Source`, corroborated across `r/ROBLOXBans/1xc9xjc`, `1yobq4s`, `r/ROBLOXStudio/1xq5evk`, `r/RobloxDevelopers/1xop59o`, DevForum `#4890084` & `#3828156`):** Calling Roblox Studio's built-in AI mesh/texture tools silently auto-uploads hidden `"Studio Assistant Source Image"` and output mesh assets directly to the logged-in developer's account. Glitched outputs or benign classical prompts (e.g., *"classical Greek marble statue of an athlete"*, or even *"cats"* `#3828156`) trigger automated **Sexual Content** / ToS strikes. Strikes accumulate permanently—escalating from 7-day bans straight to **permanent account termination** with automated appeal rejections in minutes.
- **Mandatory Hygiene:** **Air-gap your primary DevEx-linked Studio owner account** from experimental Studio AI prompts! Prefer external Tier-3 generation (local TRELLIS.2 / Hunyuan3D / Meshy) inspected locally via `render_viewport_to_path` + `read_file` *before* Open Cloud upload; audit Violation History Asset IDs immediately on any warning.

### 2. `HOLD` — Shipping Raw `generate_texture(Quality)` 4K PBR Maps on Props
- **Failure Mode (`L3-Live-Verified`):** One 4K 4-map `SurfaceAppearance` eats **~89.48 MB** compressed VRAM (**64×** a 512 px asset) and ~89 MB per single map in uncompressed RGBA8 decode buffers—locking mobile texture streamers into permanent low-mip mud or crashing with `"Failed to allocate VRAM"` / `"Failed to allocate image memory"`.
- **Fix:** Use `generate_texture(model="Fast")` for stylized albedo or downsample every `Quality` bake through the Blender factory to **`256–512 px`** (props) and **`1024 px`** max (heroes); strip unused `MetalnessMap` on dielectrics (wood, cloth, stone).

### 3. `HOLD` — `PreciseConvexDecomposition` on Props, Foliage & AI Polygon Soup
- **Failure Mode (`L2-Primary-Verified`):** Forces heavy multi-hull HACD physics decomposition on dense meshes, spiking server/client physics CPU and memory.
- **Fix:** Mandate `Box` (decorative/visual-only) or `Hull` (solid convex props), and invisible welded primitive `Part`/`WedgePart` collision volumes for concave structures.

### 4. `HOLD` — Uploading Textures/UI via Open Cloud `"assetType": "Decal"`
- **Failure Mode (`L3-Live-Verified`, `open_cloud_invoke` schema):** A Decal Asset ID silently fails to render when assigned to `SurfaceAppearance.ColorMap`, `ImageLabel.Image`, or `ParticleEmitter.Texture`.
- **Fix:** Always upload PNG/JPG textures with **`"assetType": "Image"`** (or use `Roblox_Studio:upload_image` for direct Figma/localhost batch uploads).

### 5. `HOLD` — Importing Duplicate Meshes or Merging Entire Levels Into One `.GLB`
- **Failure Mode (`L2-Primary-Verified`, `r/robloxgamedev/1vw81zo`):** Re-importing the same rock `.glb` 15 times assigns 15 distinct `MeshId`s, shattering GPU hardware instancing and multiplying `GraphicsMeshParts` RAM; conversely, merging an entire map into one monolithic `.glb` breaks both instancing and `StreamingEnabled` culling.
- **Fix:** Import each unique clean asset **once** into `ReplicatedStorage.AssetCatalog`, `Clone()` everywhere, and chunk World-Model vistas into `64×64`-stud tiles (`<=18k tris/chunk`).

### 6. `HOLD` — Calling Deprecated `GenerateMeshAsync` or Using Raw `EditableMesh` Without Serialization/429 Guards
- **Failure Mode (`L2-Primary-Verified`, `#4331818`, `#4867588`, `#3525044`):** `GenerateMeshAsync` hit deprecation cutoff March 18, 2026; unguarded `EditableMesh` inside `ProceduralModel` renders broken on join (does not serialize); >8 complex client editables silently return `nil`; >100 rapid `CreateEditableMeshAsync` calls trigger persistent `HTTP 429`.
- **Fix:** Migrate strictly to `GenerateModelAsync`; merge editables into 1 instanced atlas mesh (`SetFaceUVs`); run client-side via `ForceGeneration`; cache + backoff around `CreateEditableMeshAsync`.

### 7. `HOLD` — Using Blender `Solidify` to Fix Flipped Normals or Repacking R15 Cage UVs
- **Failure Mode (`L2-Primary-Verified`):** `Solidify` doubles triangle count instead of running `Recalculate Outside`; repacking `_InnerCage`/`_OuterCage` UVs breaks Roblox's UV-coordinate cage matcher.

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1: Tier-1 `ProceduralModel` Generator (`0 ms/frame` Runtime) + 62-Slot Terrain

```luau
--!strict
-- Generator ModuleScript inside a ProceduralModel instance
-- Compiles upfront in Edit/Server; incurs 0 ms/frame runtime script cost!
local Generator = {}

Generator.Attributes = {
    SegmentCount = 6,
    SegmentLength = 8,
    PostHeight = 4.5,
    Seed = 42,
}

function Generator.OnGenerate(params, targetContainer: Instance)
    local count = math.clamp(math.floor(params:GetAttribute("SegmentCount") or 6), 1, 64)
    local segLen = math.clamp(params:GetAttribute("SegmentLength") or 8, 2, 24)
    local height = math.clamp(params:GetAttribute("PostHeight") or 4.5, 2, 16)
    local rng = Random.new(params:GetAttribute("Seed") or 42)

    for i = 0, count do
        -- MANDATORY: Call params:Pause() in loops to yield cleanly to Studio/engine budget
        if i % 8 == 0 then
            params:Pause()
        end

        local post = Instance.new("Part")
        post.Name = `FencePost_{i}`
        post.Anchored = true
        post.Material = Enum.Material.WoodPlanks
        post.Size = Vector3.new(0.8, height, 0.8)
        post.CFrame = CFrame.new(i * segLen, height * 0.5, 0)
            * CFrame.Angles(0, 0, math.rad(rng:NextNumber(-2, 2)))
        post.Parent = targetContainer

        if i < count then
            local rail = Instance.new("Part")
            rail.Name = `FenceRail_{i}`
            rail.Anchored = true
            rail.CanTouch = false
            rail.CanQuery = false
            rail.Material = Enum.Material.Wood
            rail.Size = Vector3.new(segLen, 0.45, 0.25)
            rail.CFrame = CFrame.new((i + 0.5) * segLen, height * 0.65, 0)
            rail.Parent = targetContainer
        end
    end
end

return Generator
```

```luau
--!strict
-- Assign custom MaterialVariant to Biome Slot 23 (up to 62 slots; replaces SetBaseMaterialOverride)
local Terrain = workspace.Terrain
Terrain:SetMaterialSlot(23, Enum.Material.Grass, "StylizedMossVariant")
```

---

### Pattern 2: Tier-2 CubePart 4D Runtime Synthesis (`GenerateModelAsync` with Mobile Caps)

```luau
--!strict
local GenerationService = game:GetService("GenerationService")

-- Predefined Car5 schema (1 chassis + 4 discrete wheels) OR open-vocabulary SchemaDefinition
local function spawnFunctionalVehicle(prompt: string, spawnCFrame: CFrame): Model?
    local ok, modelOrErr = pcall(function()
        return GenerationService:GenerateModelAsync(
            {
                TextPrompt = prompt,
                Size = Vector3.new(10, 5, 16),
                MaxTriangles = 4000, -- Enforce strict mobile prop triangle budget!
                GenerateTextures = true,
            },
            {
                PredefinedSchema = "Car5",
                -- Or open-vocabulary CubePart custom groups (rigid-body only!):
                -- SchemaDefinition = { Groups = { "Chassis", "TurretBase", "Barrel", "WheelFL", "WheelFR" } },
            }
        )
    end)

    if not ok or typeof(modelOrErr) ~= "Instance" or not modelOrErr:IsA("Model") then
        warn(`[Cube4D] Generation rejected or rate-limited: {tostring(modelOrErr)}`)
        return nil
    end

    modelOrErr:PivotTo(spawnCFrame)
    modelOrErr.Parent = workspace
    return modelOrErr
end
```

---

### Pattern 3: Tier-3 Automated `blender_blender` Cleanup & Cycles Baking Factory (`bpy`)

Execute via `blender_blender:execute_blender_code` (or headless `execute_blender_code_for_cli`):

```python
import bpy, bmesh, math, os
from mathutils import Vector

# === PARAMETERIZED MOBILE BUDGET CONFIG ===
INPUT_PATH = r"C:\RobloxDev\staging\raw_ai_prop.glb"
OUT_DIR    = r"C:\RobloxDev\staging\clean_exports"
ASSET_NAME = "StylizedChest"
ASSET_CLASS = "prop"       # "clutter" (1k) | "prop" (3.5k) | "hero" (12k)
RETOPO_MODE = "decimate"   # "decimate" (hard-surface) | "quadriflow" (organic)
TEX_SIZE = 512             # 256 clutter | 512 prop (~1.40MB) | 1024 hero (~5.59MB) — NEVER 4096!
AO_BLEND = 0.20            # Bake 20% crevice AO into Albedo (SurfaceAppearance lacks AOMap)
TARGET_TRIS = {"clutter": 1000, "prop": 3500, "hero": 12000}[ASSET_CLASS]

os.makedirs(OUT_DIR, exist_ok=True)
bpy.ops.wm.read_factory_settings(use_empty=True)

# 1. INGEST, JOIN, CLEAN & SNAP GROUND PIVOT (-Z FORWARD)
if INPUT_PATH.lower().endswith((".glb", ".gltf")):
    bpy.ops.import_scene.gltf(filepath=INPUT_PATH)
else:
    bpy.ops.import_scene.fbx(filepath=INPUT_PATH)

meshes = [o for o in bpy.context.scene.objects if o.type == 'MESH']
bpy.ops.object.select_all(action='DESELECT')
for o in meshes: o.select_set(True)
bpy.context.view_layer.objects.active = meshes[0]
if len(meshes) > 1: bpy.ops.object.join()

high_obj = bpy.context.active_object
high_obj.name = f"{ASSET_NAME}_HighPoly"
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.remove_doubles(threshold=0.0001)
bpy.ops.mesh.delete_loose()
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode='OBJECT')

bbox = [high_obj.matrix_world @ Vector(c) for c in high_obj.bound_box]
cx = (min(v.x for v in bbox) + max(v.x for v in bbox)) * 0.5
cy = (min(v.y for v in bbox) + max(v.y for v in bbox)) * 0.5
min_z = min(v.z for v in bbox)
high_obj.location -= Vector((cx, cy, min_z))
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# 2. RETOPOLOGIZE / DECIMATE STRICTLY UNDER ROBLOX BUDGET
low_obj = high_obj.copy()
low_obj.data = high_obj.data.copy()
low_obj.name = ASSET_NAME
bpy.context.collection.objects.link(low_obj)
bpy.ops.object.select_all(action='DESELECT')
low_obj.select_set(True)
bpy.context.view_layer.objects.active = low_obj

bm = bmesh.new(); bm.from_mesh(low_obj.data); bmesh.ops.triangulate(bm, faces=bm.faces[:])
start_tris = len(bm.faces); bm.free()

if RETOPO_MODE == "quadriflow":
    low_obj.data.remesh_voxel_size = max(low_obj.dimensions) / 160.0
    bpy.ops.object.voxel_remesh()
    bpy.ops.object.quadriflow_remesh(target_faces=max(200, TARGET_TRIS // 2), use_preserve_sharp=True)
elif start_tris > TARGET_TRIS:
    dec = low_obj.modifiers.new("RobloxDecimate", 'DECIMATE')
    dec.decimate_type = 'COLLAPSE'
    dec.ratio = min(1.0, TARGET_TRIS / max(1, start_tris))
    dec.use_collapse_triangulate = True
    bpy.ops.object.modifier_apply(modifier=dec.name)

bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT'); bpy.ops.mesh.quads_convert_to_tris()
bpy.ops.object.mode_set(mode='OBJECT')
final_tris = len(low_obj.data.polygons)
assert final_tris <= 20000, f"Exceeded Roblox 20k hard cap: {final_tris}"

# 3. CLEAN UV UNWRAP & PACK (ELIMINATE AI UV CONFETTI)
while low_obj.data.uv_layers: low_obj.data.uv_layers.remove(low_obj.data.uv_layers[0])
low_obj.data.uv_layers.new(name="UVMap")
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.uv.smart_project(angle_limit=math.radians(66.0), island_margin=0.02, correct_aspect=True)
bpy.ops.uv.pack_islands(margin=0.015)
bpy.ops.object.mode_set(mode='OBJECT')

# 4. CYCLES HIGH-TO-LOW PBR BAKE (OPENGL +Y NORMALS + EMIT-ROUTED METALNESS)
scene = bpy.context.scene
scene.render.engine = 'CYCLES'; scene.cycles.device = 'CPU'; scene.cycles.samples = 16
scene.render.bake.use_selected_to_active = True
scene.render.bake.cage_extrusion = max(low_obj.dimensions) * 0.02
scene.render.bake.max_ray_distance = max(low_obj.dimensions) * 0.08
scene.render.bake.margin = 8

low_mat = bpy.data.materials.new(f"{ASSET_NAME}_PBR"); low_mat.use_nodes = True
low_obj.data.materials.clear(); low_obj.data.materials.append(low_mat)
nodes, links = low_mat.node_tree.nodes, low_mat.node_tree.links
bsdf = nodes["Principled BSDF"]

def make_tex(suffix, cs):
    img = bpy.data.images.new(f"{ASSET_NAME}_{suffix}", TEX_SIZE, TEX_SIZE, alpha=False)
    img.colorspace_settings.name = cs
    n = nodes.new("ShaderNodeTexImage"); n.image = img
    return img, n

img_col, n_col = make_tex("ColorMap", "sRGB")
img_nrm, n_nrm = make_tex("NormalMap", "Non-Color")
img_rgh, n_rgh = make_tex("RoughnessMap", "Non-Color")
img_met, n_met = make_tex("MetalnessMap", "Non-Color")
img_ao,  n_ao  = make_tex("AO_Temp", "Non-Color")

def prep_bake(target):
    bpy.ops.object.select_all(action='DESELECT')
    high_obj.select_set(True); low_obj.select_set(True)
    bpy.context.view_layer.objects.active = low_obj
    for n in nodes: n.select = False
    target.select = True; nodes.active = target

prep_bake(n_col)
scene.render.bake.use_pass_direct = False; scene.render.bake.use_pass_indirect = False
scene.render.bake.use_pass_color = True
bpy.ops.object.bake(type='DIFFUSE')

prep_bake(n_nrm)
scene.render.bake.normal_space = 'TANGENT'
scene.render.bake.normal_r = 'POS_X'
scene.render.bake.normal_g = 'POS_Y'  # CRITICAL: Roblox OpenGL +Y up (NOT DirectX NEG_Y!)
scene.render.bake.normal_b = 'POS_Z'
bpy.ops.object.bake(type='NORMAL')

prep_bake(n_rgh); bpy.ops.object.bake(type='ROUGHNESS')
prep_bake(n_ao);  bpy.ops.object.bake(type='AO')

# EMIT Trick for Metalness (Cycles has no native METALNESS bake pass)
saved = []
for mat in high_obj.data.materials:
    if mat and mat.use_nodes:
        nt = mat.node_tree
        p = next((n for n in nt.nodes if n.type == 'BSDF_PRINCIPLED'), None)
        o = next((n for n in nt.nodes if n.type == 'OUTPUT_MATERIAL'), None)
        if p and o:
            em = nt.nodes.new("ShaderNodeEmission"); m_in = p.inputs["Metallic"]
            if m_in.is_linked: nt.links.new(m_in.links[0].from_socket, em.inputs["Color"])
            else: v = m_in.default_value; em.inputs["Color"].default_value = (v, v, v, 1.0)
            orig = o.inputs["Surface"].links[0].from_socket if o.inputs["Surface"].is_linked else None
            saved.append((nt, o, orig, em))
            nt.links.new(em.outputs["Emission"], o.inputs["Surface"])
prep_bake(n_met); bpy.ops.object.bake(type='EMIT')
for nt, o, orig, em in saved:
    if orig: nt.links.new(orig, o.inputs["Surface"])
    nt.nodes.remove(em)

if AO_BLEND > 0:
    c_px, a_px = list(img_col.pixels), list(img_ao.pixels)
    for i in range(0, len(c_px), 4):
        f = (1.0 - AO_BLEND) + AO_BLEND * a_px[i]
        c_px[i] *= f; c_px[i+1] *= f; c_px[i+2] *= f
    img_col.pixels[:] = c_px

for img in (img_col, img_nrm, img_rgh, img_met):
    img.filepath_raw = os.path.join(OUT_DIR, f"{img.name}.png"); img.file_format = 'PNG'; img.save()

# 5. RE-WIRE PRINCIPLED BSDF FOR GLTF -> SURFACEAPPEARANCE AUTO-MAPPING & EXPORT
links.new(n_col.outputs["Color"], bsdf.inputs["Base Color"])
links.new(n_rgh.outputs["Color"], bsdf.inputs["Roughness"])
links.new(n_met.outputs["Color"], bsdf.inputs["Metallic"])
nrm_node = nodes.new("ShaderNodeNormalMap")
links.new(n_nrm.outputs["Color"], nrm_node.inputs["Color"])
links.new(nrm_node.outputs["Normal"], bsdf.inputs["Normal"])
nodes.remove(n_ao)

high_obj.hide_viewport = True; high_obj.hide_render = True
bpy.ops.object.select_all(action='DESELECT')
low_obj.select_set(True); bpy.context.view_layer.objects.active = low_obj
glb_path = os.path.join(OUT_DIR, f"{ASSET_NAME}.glb")
bpy.ops.export_scene.gltf(
    filepath=glb_path, export_format='GLB', use_selection=True,
    export_apply=True, export_normals=True, export_tangents=True, export_image_format='AUTO'
)
result = {"asset": ASSET_NAME, "start_tris": start_tris, "final_tris": final_tris, "tex": TEX_SIZE, "glb": glb_path}
```

#### Dual-MCP Visual QA → Open Cloud Upload → `AssetCatalog` Sequence
```text
1. blender_blender:render_viewport_to_path(output_path="C:/RobloxDev/staging/qa_chest.png")
2. read_file("C:/RobloxDev/staging/qa_chest.png") -> verify OpenGL normals, silhouette, zero bake misses
3. Roblox_Studio:open_cloud_invoke(
     method="POST", endpoint="/assets/v1/assets", scopes=["asset:read", "asset:write"],
     body='{"request":{"assetType":"Model","displayName":"StylizedChest","creationContext":{"creator":{"userId":"<UID>"}}}}',
     files=[{"name":"fileContent","path":"C:/RobloxDev/staging/clean_exports/StylizedChest.glb"}]
   )  # For standalone textures/UI PNGs: ALWAYS use "assetType":"Image" — NEVER "Decal"!
4. Poll GET /assets/v1/operations/{operationId} until done==true -> Roblox_Studio:insert_asset(parentPath="game.ReplicatedStorage.AssetCatalog")
5. Roblox_Studio:execute_luau -> set RenderFidelity=Automatic, CollisionFidelity=Hull (or Box + CanCollide/Touch/Query=false)
```

---

### Pattern 4: World-Model `64×64`-Stud Headless Chunking (`bpy`) & Tier-4 `EditableMesh` Guard

```python
# Headless Blender World-Model Spatial Chunker (Marble / HunyuanWorld .GLB -> <=18k tris/64x64 tile)
import bpy, bmesh, math, os
from mathutils import Vector

CHUNK_SIZE = 64.0  # 64x64 stud tiles align cleanly with StreamingEnabled + SLIM
MAX_CHUNK_TRIS = 18000

obj = bpy.context.active_object
mesh = obj.data
bm_src = bmesh.new(); bm_src.from_mesh(mesh); bmesh.ops.triangulate(bm_src, faces=bm_src.faces[:])

# Partition faces by centroid (X, Y) into 64x64 spatial buckets
buckets = {}
for f in bm_src.faces:
    c = obj.matrix_world @ f.calc_center_median()
    key = (math.floor(c.x / CHUNK_SIZE), math.floor(c.y / CHUNK_SIZE))
    buckets.setdefault(key, []).append(f.index)
bm_src.free()

for (gx, gy), face_indices in buckets.items():
    tile = obj.copy(); tile.data = obj.data.copy()
    tile.name = f"WorldChunk_{gx}_{gy}"
    bpy.context.collection.objects.link(tile)
    bm = bmesh.new(); bm.from_mesh(tile.data)
    keep = set(face_indices)
    drop = [f for f in bm.faces if f.index not in keep]
    bmesh.ops.delete(bm, geom=drop, context='FACES')
    bm.to_mesh(tile.data); bm.free()
    if len(tile.data.polygons) > MAX_CHUNK_TRIS:
        dec = tile.modifiers.new("ChunkCap", 'DECIMATE')
        dec.ratio = MAX_CHUNK_TRIS / len(tile.data.polygons)
        dec.use_collapse_triangulate = True
        bpy.context.view_layer.objects.active = tile
        bpy.ops.object.modifier_apply(modifier=dec.name)
```

```luau
--!strict
-- Tier-4 Client EditableMesh Safe Loader (guards HTTP 429 ~100-call burst & instances 1 shared mesh)
local AssetService = game:GetService("AssetService")
local CACHE: { [string]: EditableMesh } = {}

local function getSharedEditableMesh(contentId: string): EditableMesh?
    if CACHE[contentId] then
        return CACHE[contentId]
    end
    for attempt = 1, 4 do
        local ok, mesh = pcall(function()
            return AssetService:CreateEditableMeshAsync(Content.fromUri(contentId))
        end)
        if ok and mesh then
            CACHE[contentId] = mesh
            return mesh
        end
        -- Exponential backoff handles undocumented HTTP 429 cooldown persisting across Play resets
        task.wait(0.5 * (2 ^ (attempt - 1)))
    end
    return nil
end

-- Assign ONE shared EditableMesh to N MeshParts -> 640k animated grass blades @ ~105 FPS!
-- Use editable:SetFaceUVs(faceId, atlasUVs) to pack multi-material tiles without hitting the ~8 client wall.
```

---

## Primary Citations & Cross-References

### Primary External Sources
1. `CubePart` SIGGRAPH 2026 Paper (`arXiv:2605.28763v1`) — 0.743 Part / 0.974 Holistic F-score, Cross-Part Attention, rigid-body/mirroring limits: https://arxiv.org/abs/2605.28763 · https://huggingface.co/Roblox · https://cubepart.github.io/
2. `Cube 3D` Paper (`arXiv:2503.15475`), Open Weights & CUDA Graphs (~7.8 ms/token / ~4 s): https://arxiv.org/html/2503.15475v3 · https://github.com/Roblox/cube · https://huggingface.co/Roblox/cube3d-v0.5 · https://about.roblox.com/newsroom/2025/06/accelerating-ai-inference-roblox-3d-creation
3. Official Roblox Docs (`ProceduralModel`, `GenerateModelAsync`, `SurfaceAppearance`, `3D Importer`, `Performance`, `SLIM`):
   - https://create.roblox.com/docs/parts/procedural-models
   - https://create.roblox.com/docs/reference/engine/classes/GenerationService/GenerateModelAsync
   - https://create.roblox.com/docs/art/modeling/surface-appearance
   - https://create.roblox.com/docs/art/modeling/3d-importer
   - https://create.roblox.com/docs/performance-optimization
   - https://create.roblox.com/docs/workspace/streaming/slim
4. DevForum Engine & Benchmark Threads:
   - `ProceduralModel` Full Release (`#4642542`) & `EditableMesh` Non-Serialization (`#4867588`): https://devforum.roblox.com/t/full-release-procedural-models-build-parametrized-3d-models-with-code-or-ai/4642542 · https://devforum.roblox.com/t/editable-meshes-in-procedural-models-dont-appear-correctly-when-the-game-starts/4867588
   - `EditableMesh` 9 Batching APIs + Parallel Queries & 640k Grass Benchmark (`#4779401`): https://devforum.roblox.com/t/full-release-editablemesh-batching-apis-parallel-queries/4779401
   - Client ~8 `EditableMesh` Wall (`#3683517`, `#4219561`) & `HTTP 429` Burst Cap (`#3525044`): https://devforum.roblox.com/t/bypassing-8-editablemesh-limit-on-client/3683517 · https://devforum.roblox.com/t/remove-editable-meshimage-limit-on-the-client/4219561 · https://devforum.roblox.com/t/editablemesh-rate-limit/3525044
   - 4D Generation Beta & `GenerateMeshAsync` Cutoff (`#4331818`), Multi-Part Segmentation (`#4678458`), Texture Gen & Ban Fears (`#4890084`): https://devforum.roblox.com/t/beta-4d-generation-unlock-new-types-of-gameplay/4331818 · https://devforum.roblox.com/t/early-preview-generate-3d-models-segmented-into-multiple-parts/4678458 · https://devforum.roblox.com/t/introducing-new-texture-generation-tools-segment-any-mesh-and-image-previews/4890084
   - `SLIM` Platform Avatars (`#4632702`), Asset Versioning (`#4977769`), Live `GeometryService` Non-Persistence (`#4515374`): https://devforum.roblox.com/t/introducing-support-for-platform-avatars-in-slim/4632702 · https://devforum.roblox.com/t/asset-versioning-is-coming-to-meshes-images-audio-and-video/4977769 · https://devforum.roblox.com/t/studio-beta-solid-modeling-on-meshes-new-fragment-and-sweep-apis/4515374
5. SLIM Official Benchmarks (RDC 2026 Creator Keynote, SIGGRAPH, Newsroom): https://www.youtube.com/watch?v=53dj7AG3foA · https://www.youtube.com/watch?v=6CJJA3LCZbU · https://about.roblox.com/newsroom/2025/12/introducing-roblox-slim-scalable-lightweight-interactive-models
6. World Models & External 3D Benchmarks:
   - `HunyuanWorld 1.0` (`arXiv:2507.21809`), World Labs Marble, DeepMind Genie 3/4: https://arxiv.org/abs/2507.21809 · https://www.worldlabs.ai/ · https://deepmind.google/
   - Microsoft `TRELLIS`: https://github.com/microsoft/TRELLIS · Meshy Roblox MCP: https://www.meshy.ai/tutorials/roblox-mcp
   - Topology Benchmarks (Meshy 82–86% quads, Tripo 46k/>4,300 open edges, Hunyuan 66k, Rodin 35k): https://www.reddit.com/r/TopologyAI/comments/1ym2pil/i_compared_the_latest_lowpoly_3d_generators_which/ · https://www.reddit.com/r/TopologyAI/comments/1vmmuk1/ai_retopology_is_getting_insane_i_compared_3/
7. Studio AI Account-Ban Ground Truth (`r/ROBLOXBans/1xc9xjc`) & Mobile Instancing (`r/robloxgamedev/1vw81zo`): https://www.reddit.com/r/ROBLOXBans/comments/1xc9xjc/permanently_banned_after_roblox_studios_ai/ · https://www.reddit.com/r/robloxgamedev/comments/1vw81zo/is_2m_visible_triangles_actually_too_much_for/

### Internal Knowledge Base Cross-References
- Overview & Operating Charter: [README.md](../README.md) · [ENLIGHTENMENT.md](../ENLIGHTENMENT.md) · [AGENTS.md](../AGENTS.md)
- Radar & Evidence Matrix: [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [changelog.md](../radar/changelog.md)
- Related Pillars: [01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md) · [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md) · [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md) · [05-animation-audio-ui-vfx-polish.md](./05-animation-audio-ui-vfx-polish.md) · [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md) · [08-anti-slop-growth-monetization-and-matrices.md](./08-anti-slop-growth-monetization-and-matrices.md)
- Operational Playbooks & Skill: [asset-factory-pipeline.md](../playbooks/asset-factory-pipeline.md) · [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md) · [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
