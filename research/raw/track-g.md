# Track G: Cross-Engine 3D, 4D, Animation, Audio, UI & VFX AI Asset Pipeline Dossier

- **Track**: Track G — Cross-Engine 3D, 4D, Animation, Audio, UI & VFX AI Pipeline Specialist
- **Research Date**: December 2026
- **Target Outcome**: Turning external and native AI generation into **60 FPS mobile-ready, cohesive AAA-stylized Roblox assets** (zero AI slop, zero mobile OOM crashes, zero deprecated APIs).
- **Verification Grounding**: Combines `L3-Live-Verified` inspection of local `Roblox_Studio` MCP schemas (51 tools, 17 built-in skills, live `get_best_practices` baseline), `blender_blender` MCP schemas (24 tools), and targeted December 2026 technical web & Roblox Creator Documentation verification.

---

## 1. Executive Discovery Summary & Top 5 Paradigm-Shifting Findings

The naive 2024–2025 "prompt-to-3D -> drop into Roblox Studio" workflow fails catastrophically in production: raw AI meshes ship as 50k–250k triangle polygon soup with fragmented UVs, inverted DirectX normal maps, 4K uncompressed PBR textures, unaligned pivots, and `PreciseConvexDecomposition` colliders that crush 2GB–3GB mobile devices into blurry mipmaps or Out-Of-Memory (OOM) crashes. Meanwhile, prompting icons, props, textures, and audio independently produces instant "AI slop" visual drift and legal DMCA exposure.

By December 2026, a **closed-loop, dual-MCP technical-art architecture**—combining Roblox's native 4D/procedural generators, external SOTA 3D/2D/mocap/audio models, headless **Blender Lab MCP (`blender_blender`)** cleanup/baking, and **Roblox Studio MCP (`Roblox_Studio`)** Open Cloud ingestion—eliminates every one of those bottlenecks.

### Top 5 Paradigm-Shifting Findings

1. **Native 4D Part-Segmented Generation + `ProceduralModel` Replaces Static Mesh Spam**
   - Roblox's **Cube 3D -> CubePart / 4D Generation** (`GenerationService:GenerateModelAsync`, Studio MCP `generate_mesh` with `segmentation="explicit"` up to **8 named parts**, and `segment_mesh` splitting existing static meshes into up to **5 named sub-parts**) produces *articulated, scriptable* assets (spinning wheels, hinged doors, weapon bolts) directly from prompts or reference images.
   - Paired with **`ProceduralModel`** (`generate_procedural_model`, driven by a `Generator` ModuleScript whose Attributes trigger live regeneration), studios generate a single parametric architectural or prop family (trees, buildings, fences, vehicles) instead of uploading dozens of unique static meshes that shatter GPU draw-call instancing.

2. **The 4K PBR VRAM Trap (`generate_texture` Defaults to 4K vs. Mobile OOM Reality)**
   - Roblox lifted its legacy 1024×1024 texture cap to **4096×4096** (marketplace avatar accessories remain capped at **2048×2048**), and `Roblox_Studio:generate_texture` defaults to `model="Quality"`, which outputs **4K PBR textures**.
   - **The Trap**: A single `SurfaceAppearance` binds up to **4–5 texture maps** (`ColorMap`, `MetalnessMap`, `RoughnessMap`, `NormalMap`, plus emissive/alpha). A `2048×2048` map consumes **16×** the memory of `512×512`, and `4096×4096` consumes **64×**. Shipping raw 2K/4K AI PBR maps across props overwhelms shared RAM/VRAM on mobile devices, forcing Roblox's texture streamer to lock textures in permanent blurry low-mip fallbacks or crash with `"Failed to allocate VRAM"` / `"Failed to allocate image memory"`. Production budgets must aggressively downsample/bake to **256–512 px** for props and **1024 px max** for large/hero assets with **OpenGL (+Y up)** tangent-space normals.

3. **Zero-Click Closed-Loop Dual-MCP Cleanup & Upload (`blender_blender` -> `Roblox_Studio` Open Cloud)**
   - Pairing `blender_blender` (`execute_blender_code` / `execute_blender_code_for_cli` + `render_viewport_to_path`) with `Roblox_Studio` (`open_cloud_invoke` -> `POST /assets/v1/assets` accepting `.fbx`, `.glb`, `.gltf`, `.png`, up to **5 files × 20 MB** per request -> `insert_asset` + built-in `rbx-import-asset` skill) automates the entire AAA game-ready pipeline: high-poly ingest -> quad/planar decimation under mobile tri budgets -> UV repack -> Cycles high-to-low PBR baking (including `EMIT`-routed Metalness + subtle AO baked into Albedo) -> glTF `Principled BSDF` auto-mapping -> visual turnaround QA -> direct Open Cloud upload.

4. **Hard Engine Cliff (Feb 18, 2027): `Motor6D` -> `AnimationConstraint` + `AnimationGraph` + Physics-Cleaned AI Mocap**
   - Live `Roblox_Studio:get_best_practices` confirms a **HARD DEADLINE of February 18, 2027**, when **ALL R15 Roblox experiences migrate to `AnimationConstraint` + `BallSocketConstraint` with NO opt-out**. Legacy `Motor6D` `C0`/`C1` hacks and `AdjustWeight` Luau animation loops are obsolete.
   - Modern AI rigging (`auto_setup_avatar` with `non_humanoid_rigging`, `r15_plus`, `decal_to_dynamic_head`), native generation (`generate_animation` 1–30s + R6->R15 upscaling; `generate_animation_from_video` `.mp4`/`.mov` -> `KeyframeSequence`), and external markerless mocap (**DeepMotion** native R15 / **Move.ai** / **Rokoko Vision**) cleaned through **Cascadeur's AutoPhysics + Direct Roblox Export** now plug straight into node-based **`AnimationGraph`** (`StateMachineNode`, `Blend1DNode`, `AnimationTrack:SetParameter()` <= 16 params).

5. **Zero-Drift Style-Lock (Master Anchor -> Recraft/Scenario -> Figma MCP `upload_image`) + Node-Based Spatial Audio**
   - Art-style incoherence is solved via a strict top-down **Style-Lock Chain**: canonical **Master Style Anchor** (Midjourney `--sref` / Scenario custom LoRA) -> **Recraft** locked palette/stroke icon sets + **Ideogram** typography -> `Roblox_Studio:store_image` + `generate_texture(hintImage=...)` applied to whole multi-part Models + `Terrain:SetMaterialSlot()` (62 slots) -> **Figma MCP** URLs piped directly into **`Roblox_Studio:upload_image`** (`https://www.figma.com/api/mcp/asset/...` -> `rbxassetid://...`) with `SliceCenter` 9-slice scaling and strict `CanvasGroup` isolation.
   - On the audio front, **Udio**'s download restrictions and **Suno**'s free-tier/label litigation make **ElevenLabs SFX** + **Stable Audio** (DAW-layered) the safest source stack, routed through Roblox's modular **Audio API** (`AudioPlayer` -> `AudioPitchShifter` -> `Wire` -> `AudioEmitter` with `AcousticSimulationEnabled`) to create dynamic, non-repetitive spatial audio inside Roblox's free monthly upload quotas and 6-second privacy rules.

---

## 2. 3D/4D Generator Comparison Matrix & Roblox Mobile Hard Budgets

### 2.1 2025–2026 SOTA 3D & 4D Generator Comparison Matrix for Roblox

| Generator (2025–2026 Status) | Deployment & API / MCP Access | Core Architecture & Strengths | Raw Topology & UV Quality | PBR & Texture Output | Rigging / 4D Articulation | Pricing / Licensing Model | Best Roblox Use Case | Primary Failure Mode for Roblox |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Roblox Cube 3D / CubePart / 4D** (`generate_mesh`, `GenerateModelAsync`) | Native Studio MCP, Luau Runtime API, Open-Source weights (`github.com/Roblox/cube`) | Native 3D shape tokenization transformer; bounding-box conditioning (`size={x,y,z}`); open-vocabulary **CubePart** semantic schemas (`Car5`, `Body1`, custom up to 8 parts) | Respects `maxTriangles` (`12–20000`, Studio default ~10k); still requires Blender retopo for tight mobile prop budgets | Native `SurfaceAppearance` auto-wired; restylable via `generate_texture` | **Best native 4D**: explicit named sub-parts (up to 8 via `generate_mesh`, 5 via `segment_mesh`) + runtime spawning | Free within Roblox Studio / Creator quotas | Interactive functional objects (vehicles, doors, chests), rapid greybox-to-mesh, in-experience UGC | Stylized coherence lags custom LoRA image-to-3D unless anchored with `hintImage`; default ~10k tris too heavy for small clutter |
| **Roblox `ProceduralModel`** (`generate_procedural_model`) | Native Studio MCP & DataModel Instance | Attribute-driven Luau `Generator` (`OnGenerate(params, targetContainer)`) building clean primitive/part assemblies | Clean native Roblox primitives (ultra-low memory, perfect collisions, crisp silhouettes) | Native Roblox `Material` / `MaterialVariant` (near-zero VRAM overhead) | Up to 8 named explicit parts; live regeneration on `SetAttribute` | Free native Roblox Studio | Buildings, modular architecture, stylized/blocky worlds, trees/props needing size/color variants | Hand-edits to generated children are wiped on regeneration; cannot live inside Actors or Packages; not for organic high-detail sculpts |
| **Meshy** (v4/v5 -> **v7.x / 7.5**) | Cloud Web Studio + REST API (GLB/FBX) | Fast all-rounder text/image-to-3D; strong prompt adherence and crisp surface decals/text | Balanced auto-retopo presets (quad/tri targets), though complex props still need Blender UV/tri audit | **SOTA textures** (up to 8K PBR maps, strong text/decal preservation) | Built-in humanoid auto-rigging & motion library | Credit-based SaaS subscription | Stylized & semi-realistic general props, weapons with decals/runes, quick character prototypes | Over-detailed 4K/8K maps blow mobile VRAM if imported raw; baked lighting in Albedo if not prompted "unlit/flat albedo" |
| **Tripo3D / Tripo AI** (v2.5/v3 -> **v3.1 / H3.5**) | Cloud Web Studio + REST API (GLB/FBX) | Silhouette precision, fast iteration, smart-mesh zoning | **Strongest raw silhouette & cleaner manual-editable UVs** among hosted tools | Solid balanced PBR maps (Color, Roughness, Metalness, Normal) | Broad rigging support: humanoids, quadrupeds, birds, snakes | Credit-based SaaS subscription | Organic creatures, fantasy mounts/pets, stylized props needing accurate concept-art silhouettes | Fine thin geometry (straps, blades, antennae) can generate non-manifold artifacts needing cleanup |
| **Tencent Hunyuan3D** (v2.0/2.1 -> **v3.x / 3.6 Pro**) | **Open-Weight (local GPU)** + Pay-per-call API (no heavy sub lock-in) | Multi-view diffusion + high-precision shape synthesis | **Best hard-surface geometry & mechanical edge flow**; UVs can fragment and benefit from Blender repack | High-res genuine PBR textures | External pipeline required (Blender / `auto_setup_avatar`) | Open-weight / self-hostable or pay-as-you-go API | Hard-surface machinery, sci-fi weapons, modular armor/props, high-volume studio batch pipelines | Fragmented UV islands cause mobile mipmap seam bleeding unless repacked in Blender |
| **Hyper3D Rodin** (Gen 2 / **Gen 2.5**) | Cloud Hosted (Pro / Enterprise) + API | High-end photorealistic & micro-surface fidelity | Dense high-poly geometry; **mandatory** decimation & normal-bake pass before Roblox | **Top-tier material realism** (escapes "AI plastic" look) | Static geometry focus; relies on external rigging | Higher credit/compute cost per asset | Close-up hero weapons, showcase centerpieces, lobby statues, inspectable loot | Way too heavy out-of-the-box (exceeds 20k tri cap); expensive for bulk environment props |
| **Microsoft TRELLIS / TRELLIS.2** | **Open-Source** (`github.com/microsoft/TRELLIS`), Local GPU, or Fal.ai | Structured LATent (SLAT) & Omni-Voxel (O-Voxel) dual-grid representations; outputs Meshes, Gaussians, Radiance Fields | Fast generation with strong sharp-edge retention via dual-grids | Decent base PBR; benefits from secondary texture pass (`generate_texture` or Blender bake) | External pipeline required | Open-source (local GPU = near-\$0 marginal cost) | Zero-recurring-cost local prototyping, privacy-sensitive IP, stylized base meshes | Base textures softer than Meshy/Rodin; requires local VRAM or serverless GPU orchestration |
| **Sparc3D** (NTU) & **Luma (Genie / Capture)** | Sparc3D: Open-source / web playground; Luma: SaaS (\$30–\$300/mo) + iOS Capture | **Sparc3D**: 1024³ sparse cube (`Sparcubes` / `Sparconv-VAE`) watertight manifold reconstruction. **Luma**: Genie text-to-3D + NeRF/Gaussian Splat real-world capture | **Sparc3D**: Ultra-clean watertight manifold base meshes (no holes/thin-wall tears). **Luma**: Dense, noisy capture topology with edge floaters | Sparc3D focuses on geometry; Luma Capture bakes photoreal real-world lighting (hard to relight!) | Static meshes; requires external retopo & rigging | Sparc3D: Open-source/free tier; Luma: \$30 Plus / \$90 Pro / \$300 Ultra | Sparc3D: clean watertight sculpt bases for Blender retopo. Luma: real-world organic scans (rocks, bark) after heavy cleanup | Luma scans have baked shadows & messy geo; Sparc3D lacks animation-ready quad edge loops |
| **Kaedim** | Enterprise Web + Studio API | AI generation + **human-in-the-loop in-house 3D QA artists** | **Production-ready clean topology**, watertight, custom poly budgets, clean UVs, optional LODs | Studio-grade UV-clean textures | Optional rigging & LOD packs | **\$150–\$400+/mo** (~\$3–\$10/model effective) | Funded AA/indie Roblox studios outsourcing hero props/characters with zero internal 3D artists | High per-asset cost and slower turnaround vs. instant automated Blender MCP cleanup |

#### Practical Generator Routing Matrix (Zero-Slop Strategy)
- **Architectural Shells, Modular Props, Stylized/Blocky Variants**: `Roblox_Studio:generate_procedural_model` (1 call -> infinite Attribute variations, zero extra VRAM).
- **Functional Multi-Part Interactive Props (Vehicles, Chests, Doors)**: `Roblox_Studio:generate_mesh(segmentation="explicit", partNames=[...], hintImage=...)` -> optional Blender decimation/bake.
- **Bulk Environment & Hard-Surface Props (Low Cost / High Volume)**: Style-locked 2D Concept Image -> **Hunyuan3D 3.x** or **TRELLIS.2** (local/API) -> Automated Blender MCP Retopo + 512px Bake.
- **Creatures, Stylized Characters & Clean Silhouettes**: Style-locked T-pose/A-pose Concept -> **Tripo AI (H3.5)** or **Meshy (7.5)** -> Blender Cleanup -> `Roblox_Studio:auto_setup_avatar`.
- **Showcase Hero Centerpieces**: **Hyper3D Rodin (Gen 2.5)** -> Mandatory Blender High-to-Low 1024px Normal Bake (< 12k tris).

---

### 2.2 Exact Roblox Technical Constraints & Mobile Perf/VRAM Hard Budgets

Naive AI assets break Roblox mobile clients across five verified hardware and engine boundaries:

#### 1. Geometry & Triangle Budgets
| Asset Tier | Roblox Engine Hard Cap | 60 FPS Mobile Production Target | Recommended `RenderFidelity` |
| :--- | :--- | :--- | :--- |
| **Small Clutter / Pickups** (coins, bottles, grass tufts) | 20,000 tris / `MeshPart` | **100 – 1,000 tris** | `Performance` or `Automatic` |
| **Standard Props & Furniture** (crates, chairs, foliage, weapons) | 20,000 tris / `MeshPart` | **500 – 4,000 tris** | `Automatic` |
| **UGC Marketplace Rigid Accessories** (hats, back items) | **4,000 tris hard cap** | **1,500 – 3,500 tris** | `Automatic` |
| **Hero Assets / Vehicles / Bosses** | 20,000 tris / `MeshPart` (split modularly if higher) | **5,000 – 15,000 tris** total across sub-parts | `Precise` (foreground hero ONLY) |
| **CSG Unions / `EditableMesh`** | **20,000 tris** before auto-decimation/rejection | Avoid runtime CSG for high-detail shapes | `Automatic` |
| **Distant Landmarks / Architecture** | `StreamingEnabled` + published place + Team Create | Enable **`Enum.ModelLevelOfDetail.SLIM`** (and `Workspace.EnableSLIMAvatars` for distant avatars; skip moving/animated models) | Cloud-built multi-LOD SLIM stand-ins |

> **Verified Cap Note**: `Roblox_Studio:generate_mesh` enforces `maxTriangles` between `12` and `20000` (inclusive), with Studio AI defaulting around `10,000`—far too heavy if instanced across 40 unique props without decimation or `MeshId` reuse.

#### 2. `SurfaceAppearance` PBR Specs & Mobile VRAM Budgets
A `SurfaceAppearance` binds up to **4 core PBR maps** (plus emissive/alpha masks):
- **`ColorMap`** (sRGB Albedo — MUST be delight/unlit; bake subtle 15–25% AO crevices since Roblox has no separate `AOMap` slot).
- **`MetalnessMap`** (Linear grayscale: `0` = dielectric, `255` = conductor; keep binary/clean to prevent metallic muddiness).
- **`RoughnessMap`** (Linear grayscale: `0` = mirror glossy, `255` = matte rough).
- **`NormalMap`** (**CRITICAL**: Roblox expects **OpenGL tangent-space `+Y up`**. DirectX `-Y` maps from Substance/external AI tools invert bumps into dents unless the Green channel is flipped `1 - G`!).
- **`AlphaMode`**: Prefer `Overlay` over `Transparency` whenever possible (`Transparency` adds alpha-blending overdraw overhead on mobile GPUs).

**Resolution & VRAM Scaling Trap (2GB–3GB Mobile Devices)**:
While Roblox technically permits textures up to **4096×4096** (and **2048×2048** max for marketplace avatar accessories), mobile devices share system RAM and GPU VRAM. Every doubling of resolution **quadruples** memory: a 2048 map uses **16×** the VRAM of a 512 map, and a 4096 map uses **64×**. Because a single `SurfaceAppearance` multiplies that cost by **4 active textures**, unoptimized AI PBR assets quickly exhaust mobile `GraphicsTexture` budgets, causing Roblox's texture streamer to trap textures at blurry low mipmaps or trigger fatal `"Failed to allocate VRAM"` / `"Failed to allocate image memory"` crashes.

| Object Footprint (Studs) | Roblox Recommended Texture Resolution | Approx. Compressed GPU Memory per Map (with Mipmaps, ~1 BPP BC7/ASTC 4×4)* | Total for 4-Map `SurfaceAppearance` | Production Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Small Props** (~5×5 studs) | **128×128 – 256×256** | ~22 KB – 87 KB | **~0.09 – 0.35 MB** | Prefer **Shared 1024×1024 Atlas** across 8–16 props! |
| **Standard Props & NPCs** (~10×10 studs) | **256×256 – 512×512** | ~87 KB – 349 KB | **~0.35 – 1.40 MB** | **Default mobile sweet spot** for all gameplay assets |
| **Large Structures / Vehicles / Hero** (~20×20+ studs) | **1024×1024** | ~1.40 MB | **~5.59 MB** | **Hard mobile ceiling**; omit unused maps (e.g., skip `MetalnessMap` on pure wood/stone!) |
| **4K Showcase** (4096×4096) | **AVOID ON MOBILE** | ~22.37 MB | **~89.48 MB** (for ONE asset!) | **Instant mobile OOM killer**; never ship raw `generate_texture(model="Quality")` 4K maps on bulk props |

*\*Note: Compressed GPU footprint assumes ~8 bits/pixel (BC7/ASTC 4×4) × 1.333 mipmap chain overhead; uncompressed RGBA8 staging/working buffers in RAM during streaming decode are 4× higher (~89 MB per single 4K map!). Always monitor `PlaceMemory` -> `GraphicsTexture` and `GraphicsMeshParts` in Developer Console (`F9`) and via `rbx-scene-analysis` / `rbx-perf-profiling`.*

#### 3. `CollisionFidelity` Performance Trap & Custom Collision Pattern
| `CollisionFidelity` | Geometry Representation | CPU / Memory Cost | Approved Production Usage |
| :--- | :--- | :--- | :--- |
| **`Box`** | Axis-aligned bounding box | **Lowest** | Background props, foliage, small clutter, and **ALL purely visual meshes** (pair with `CanCollide = false`, `CanTouch = false`, `CanQuery = false`!). |
| **`Hull`** | Single convex shrink-wrap | **Low** | Solid convex gameplay props: rocks, crates, barrels, vehicle exteriors, convex barriers. |
| **`Default`** | Moderate convex decomposition | **Medium** | Simple concave shapes where `Hull` blocks an obvious doorway/indentation. |
| **`PreciseConvexDecomposition`** | Multi-hull HACD approximation | **SEVERE TRAP** | **FORBIDDEN on props/clutter/AI polygon soup.** Reserve strictly for rare walkable concave arenas/ramps where primitive colliders are impossible. |

- **CRITICAL GOTCHA (No Unreal `UCX_` Suffix)**: Roblox's 3D Importer does **not** automatically convert Unreal-style `UCX_` meshes into hidden physics colliders. For complex AI arches, caves, or buildings, set the visual `MeshPart` to `CanCollide = false`, `CollisionFidelity = Box`, `CanTouch = false`, `CanQuery = false`, and place welded/anchored invisible primitive `Part`/`WedgePart` collision volumes (`Transparency = 1`, `CastShadow = false`) inside the same `Model`. Inspect final hitboxes in Studio using **Visualization Options -> Collision Fidelity**.

#### 4. Origin/Pivot Alignment & Draw-Call Instancing (`MeshId` Reuse)
- **Hardware Instancing Rule**: Roblox batches draw calls via hardware instancing **ONLY** when instances share the **exact same `MeshId`** and identical material/texture configuration (`SurfaceAppearance` or `MaterialVariant`).
  - **Anti-pattern**: Importing 15 variations of a rock or uploading the same `.glb` 5 times creates 5 unique `MeshId` assets, multiplying both `GraphicsMeshParts` memory and GPU draw calls.
  - **Fix**: Import each clean asset **once** into `ReplicatedStorage.AssetCatalog`, then `Clone()` / duplicate post-import and vary scale/rotation/tint via `MeshPart.Color` (or `SurfaceAppearance.Color` tinting). Never merge an entire level into one giant `.fbx`/`.glb` (breaks both instancing and `StreamingEnabled` culling).
- **Pivot & Orientation Standard**: Center pivot at bottom-center `(0, 0, min_z)` for ground props (or exact mechanical axis for hinged/rotating `segment_mesh` sub-parts), orient forward along **`-Z`** (matching Roblox Studio's front-facing convention, also used by `auto_setup_avatar`'s `align_front_angle`), and always run **`Apply All Transforms`** (`Location/Rotation/Scale -> 1.0`) in Blender before export.

---

## 3. Automated Blender MCP Cleanup & Baking Blueprint

This end-to-end blueprint uses the installed **`blender_blender`** MCP server (`execute_blender_code` for interactive Studio sessions or `execute_blender_code_for_cli` for headless `blender --background` batch jobs, plus `render_viewport_to_path` for visual QA) chained directly into **`Roblox_Studio`** MCP (`open_cloud_invoke` + `insert_asset`).

```mermaid
flowchart LR
    A["Raw AI Mesh (.glb/.fbx)<br/>Meshy / Tripo / Hunyuan3D / TRELLIS / Rodin"] --> B["Stage 1-2: Blender MCP<br/>Sanitize, Pivot (-Z, Bottom),<br/>Retopo/Decimate (<4k / <15k tris)"]
    B --> C["Stage 3-4: Blender MCP<br/>Smart UV Pack + Cycles Bake<br/>(Albedo+AO, OpenGL +Y Normal,<br/>Roughness, Emit->Metalness)"]
    C --> D["Stage 5-6: Blender MCP<br/>Principled BSDF Re-Wire +<br/>Collider Proxy / R15 Cages"]
    D --> E["Stage 7: Visual QA Gate<br/>render_viewport_to_path<br/>(Verify Normals & Silhouette)"]
    E -->|Pass| F["Stage 8: Export .glb/.fbx<br/>-> Roblox_Studio:open_cloud_invoke<br/>POST /assets/v1/assets"]
    F --> G["Poll Operation -> insert_asset<br/>-> Luau Post-Process<br/>(Box/Hull, Auto LOD, Catalog Clone)"]
```

### Step-by-Step Automated `bpy` Production Script (for `blender_blender:execute_blender_code` / `execute_blender_code_for_cli`)

```python
import bpy, bmesh, math, os
from mathutils import Vector

# === CONFIG (Parameterize per asset class) ===
INPUT_PATH = r"C:\RobloxDev\staging\raw_ai_prop.glb"
OUT_DIR = r"C:\RobloxDev\staging\clean_exports"
ASSET_NAME = "StylizedChest"
ASSET_CLASS = "prop"          # "clutter" (1k), "prop" (3.5k), "hero" (12k)
RETOPO_MODE = "decimate"      # "decimate" (hard-surface) or "quadriflow" (organic)
TEX_SIZE = 512                # 256 clutter | 512 prop | 1024 hero (NEVER 4096 for mobile!)
BAKE_AO_INTO_ALBEDO = 0.20    # Subtle 20% stylized crevice grounding
TARGET_TRIS = {"clutter": 1000, "prop": 3500, "hero": 12000}[ASSET_CLASS]

os.makedirs(OUT_DIR, exist_ok=True)
bpy.ops.wm.read_factory_settings(use_empty=True)

# === STAGE 1: INGEST, SANITIZE, ORIENT (-Z FORWARD) & GROUND PIVOT ===
if INPUT_PATH.lower().endswith((".glb", ".gltf")):
    bpy.ops.import_scene.gltf(filepath=INPUT_PATH)
else:
    bpy.ops.import_scene.fbx(filepath=INPUT_PATH)

meshes = [o for o in bpy.context.scene.objects if o.type == 'MESH']
bpy.ops.object.select_all(action='DESELECT')
for o in meshes:
    o.select_set(True)
bpy.context.view_layer.objects.active = meshes[0]
if len(meshes) > 1:
    bpy.ops.object.join()

high_obj = bpy.context.active_object
high_obj.name = f"{ASSET_NAME}_HighPoly"
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# Clean degenerate geometry, non-manifold loose vertices, and outward normals
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.remove_doubles(threshold=0.0001)
bpy.ops.mesh.delete_loose()
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode='OBJECT')

# Center X/Y and snap bottom-most vertex to Z=0 (Roblox ground pivot)
bbox = [high_obj.matrix_world @ Vector(c) for c in high_obj.bound_box]
min_x, max_x = min(v.x for v in bbox), max(v.x for v in bbox)
min_y, max_y = min(v.y for v in bbox), max(v.y for v in bbox)
min_z = min(v.z for v in bbox)
high_obj.location -= Vector(((min_x + max_x) / 2.0, (min_y + max_y) / 2.0, min_z))
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# === STAGE 2: DUPLICATE & RETOPOLOGIZE / DECIMATE TO ROBLOX TRI BUDGET ===
low_obj = high_obj.copy()
low_obj.data = high_obj.data.copy()
low_obj.name = ASSET_NAME
bpy.context.collection.objects.link(low_obj)

bpy.ops.object.select_all(action='DESELECT')
low_obj.select_set(True)
bpy.context.view_layer.objects.active = low_obj

# Evaluate starting triangle count
bm = bmesh.new()
bm.from_mesh(low_obj.data)
bmesh.ops.triangulate(bm, faces=bm.faces[:])
start_tris = len(bm.faces)
bm.free()

if RETOPO_MODE == "quadriflow":
    # Organic sculpt cleanup: watertight voxel pass -> quad flow
    low_obj.data.remesh_voxel_size = max(low_obj.dimensions) / 160.0
    bpy.ops.object.voxel_remesh()
    bpy.ops.object.quadriflow_remesh(target_faces=max(200, TARGET_TRIS // 2), use_preserve_sharp=True)
else:
    # Hard-surface silhouette preservation
    if start_tris > TARGET_TRIS:
        dec = low_obj.modifiers.new(name="RobloxDecimate", type='DECIMATE')
        dec.decimate_type = 'COLLAPSE'
        dec.ratio = min(1.0, TARGET_TRIS / max(1, start_tris))
        dec.use_collapse_triangulate = True
        bpy.ops.object.modifier_apply(modifier=dec.name)

# Hard safety clamp: guarantee strictly <= 20,000 tris (Roblox hard cap)
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.quads_convert_to_tris()
bpy.ops.object.mode_set(mode='OBJECT')
final_tris = len(low_obj.data.polygons)
assert final_tris <= 20000, f"Exceeded Roblox 20k hard cap: {final_tris}"

# === STAGE 3: SEAM-AWARE UV UNWRAP & PACK (ELIMINATE AI UV CONFETTI) ===
while len(low_obj.data.uv_layers) > 0:
    low_obj.data.uv_layers.remove(low_obj.data.uv_layers[0])
low_obj.data.uv_layers.new(name="UVMap")

bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.uv.smart_project(angle_limit=math.radians(66.0), island_margin=0.02, correct_aspect=True)
bpy.ops.uv.pack_islands(margin=0.015)
bpy.ops.object.mode_set(mode='OBJECT')

# === STAGE 4: CYCLES HIGH-TO-LOW PBR BAKING (OPENGL +Y NORMALS + EMIT METALNESS) ===
scene = bpy.context.scene
scene.render.engine = 'CYCLES'
scene.cycles.device = 'CPU'  # Switch to 'GPU' if CUDA/OPTIX/HIP active
scene.cycles.samples = 16
scene.render.bake.use_selected_to_active = True
scene.render.bake.cage_extrusion = max(low_obj.dimensions) * 0.02
scene.render.bake.max_ray_distance = max(low_obj.dimensions) * 0.08
scene.render.bake.margin = 8  # Prevents mipmap edge bleed on mobile!

low_mat = bpy.data.materials.new(name=f"{ASSET_NAME}_PBR")
low_mat.use_nodes = True
low_obj.data.materials.clear()
low_obj.data.materials.append(low_mat)
nodes = low_mat.node_tree.nodes
links = low_mat.node_tree.links
bsdf = nodes.get("Principled BSDF")

def create_bake_img(suffix, colorspace):
    img = bpy.data.images.new(f"{ASSET_NAME}_{suffix}", width=TEX_SIZE, height=TEX_SIZE, alpha=False)
    img.colorspace_settings.name = colorspace
    tex_node = nodes.new("ShaderNodeTexImage")
    tex_node.image = img
    return img, tex_node

img_col, n_col = create_bake_img("ColorMap", "sRGB")
img_nrm, n_nrm = create_bake_img("NormalMap", "Non-Color")
img_rgh, n_rgh = create_bake_img("RoughnessMap", "Non-Color")
img_met, n_met = create_bake_img("MetalnessMap", "Non-Color")
img_ao,  n_ao  = create_bake_img("AO_Temp", "Non-Color")

def select_for_bake(target_node):
    bpy.ops.object.select_all(action='DESELECT')
    high_obj.select_set(True)
    low_obj.select_set(True)
    bpy.context.view_layer.objects.active = low_obj
    for n in nodes:
        n.select = False
    target_node.select = True
    nodes.active = target_node

# 4A. Albedo (Unlit Diffuse Color Only)
select_for_bake(n_col)
scene.render.bake.use_pass_direct = False
scene.render.bake.use_pass_indirect = False
scene.render.bake.use_pass_color = True
bpy.ops.object.bake(type='DIFFUSE')

# 4B. OpenGL Tangent-Space Normal Map (+X, +Y, +Z strictly for Roblox!)
select_for_bake(n_nrm)
scene.render.bake.normal_space = 'TANGENT'
scene.render.bake.normal_r = 'POS_X'
scene.render.bake.normal_g = 'POS_Y'  # CRITICAL: OpenGL +Y up (NOT DirectX NEG_Y!)
scene.render.bake.normal_b = 'POS_Z'
bpy.ops.object.bake(type='NORMAL')

# 4C. Roughness Map
select_for_bake(n_rgh)
bpy.ops.object.bake(type='ROUGHNESS')

# 4D. AO Map (blended subtly into ColorMap because SurfaceAppearance lacks AOMap)
select_for_bake(n_ao)
bpy.ops.object.bake(type='AO')

# 4E. Metalness Map via EMIT Trick (Cycles has no native METALNESS bake pass!)
# Temporarily route high_obj Principled BSDF Metallic input -> Material Output via Emission
saved_links = []
for mat in high_obj.data.materials:
    if mat and mat.use_nodes:
        nt = mat.node_tree
        p_bsdf = next((n for n in nt.nodes if n.type == 'BSDF_PRINCIPLED'), None)
        out_n = next((n for n in nt.nodes if n.type == 'OUTPUT_MATERIAL'), None)
        if p_bsdf and out_n:
            emit_n = nt.nodes.new("ShaderNodeEmission")
            m_in = p_bsdf.inputs["Metallic"]
            if m_in.is_linked:
                nt.links.new(m_in.links[0].from_socket, emit_n.inputs["Color"])
            else:
                v = m_in.default_value
                emit_n.inputs["Color"].default_value = (v, v, v, 1.0)
            orig_surf = out_n.inputs["Surface"].links[0].from_socket if out_n.inputs["Surface"].is_linked else None
            saved_links.append((nt, out_n, orig_surf, emit_n))
            nt.links.new(emit_n.outputs["Emission"], out_n.inputs["Surface"])

select_for_bake(n_met)
bpy.ops.object.bake(type='EMIT')

# Restore high_obj materials
for nt, out_n, orig_surf, emit_n in saved_links:
    if orig_surf:
        nt.links.new(orig_surf, out_n.inputs["Surface"])
    nt.nodes.remove(emit_n)

# Blend subtle AO into ColorMap pixels (optional stylized grounding)
if BAKE_AO_INTO_ALBEDO > 0:
    c_px = list(img_col.pixels)
    a_px = list(img_ao.pixels)
    w = BAKE_AO_INTO_ALBEDO
    for i in range(0, len(c_px), 4):
        ao_factor = (1.0 - w) + w * a_px[i]
        c_px[i]   *= ao_factor
        c_px[i+1] *= ao_factor
        c_px[i+2] *= ao_factor
    img_col.pixels[:] = c_px

# Save all PNGs to disk (useful for Open Cloud standalone Image uploads or atlas checks)
for img in (img_col, img_nrm, img_rgh, img_met):
    img.filepath_raw = os.path.join(OUT_DIR, f"{img.name}.png")
    img.file_format = 'PNG'
    img.save()

# === STAGE 5: WIRE PRINCIPLED BSDF FOR GLTF -> ROBLOX SURFACEAPPEARANCE AUTO-IMPORT ===
links.new(n_col.outputs["Color"], bsdf.inputs["Base Color"])
links.new(n_rgh.outputs["Color"], bsdf.inputs["Roughness"])
links.new(n_met.outputs["Color"], bsdf.inputs["Metallic"])
nrm_map_node = nodes.new("ShaderNodeNormalMap")
links.new(n_nrm.outputs["Color"], nrm_map_node.inputs["Color"])
links.new(nrm_map_node.outputs["Normal"], bsdf.inputs["Normal"])
nodes.remove(n_ao)

# Hide high-poly before QA render & export
high_obj.hide_viewport = True
high_obj.hide_render = True

# === STAGE 6-8: EXPORT CLEAN GLB FOR ROBLOX OPEN CLOUD / 3D IMPORTER ===
bpy.ops.object.select_all(action='DESELECT')
low_obj.select_set(True)
bpy.context.view_layer.objects.active = low_obj
glb_path = os.path.join(OUT_DIR, f"{ASSET_NAME}.glb")
bpy.ops.export_scene.gltf(
    filepath=glb_path,
    export_format='GLB',
    use_selection=True,
    export_apply=True,
    export_normals=True,
    export_tangents=True,
    export_image_format='AUTO'
)

result = {
    "asset_name": ASSET_NAME,
    "start_tris": start_tris,
    "final_tris": final_tris,
    "tex_size": TEX_SIZE,
    "glb_path": glb_path,
    "bounds_studs": [round(d, 3) for d in low_obj.dimensions]
}
```

### Stage 6–8 Specialized Variants & Upload Automation

1. **R15 Avatar & Layered Clothing Cage Rules (`_InnerCage` / `_OuterCage`)**:
   - Naming is strictly suffix-bound: visible render mesh `Jacket` pairs with `Jacket_InnerCage` and `Jacket_OuterCage`.
   - **Critical Pairing Trap**: Roblox's 3D Importer pairs cages via **identical UV coordinates**, NOT merely world position! Never run a separate UV re-pack on a cage mesh without preserving exact cage template UV layout. Enable **`Uses Cages`** on import.
   - For rigged FBX exports (`bpy.ops.export_scene.fbx`), always set `apply_scale_options='FBX_SCALE_UNITS'` after `Ctrl+A -> All Transforms` (`Scale = 1.0`, `Rot = 0.0`). Better yet, for NPCs/creatures, export the clean static low-poly `.glb` and let **`Roblox_Studio:auto_setup_avatar`** generate the R15/R15+/non-humanoid rig, attachments, and dynamic head automatically (3–5 min).
2. **Stage 7 Visual QA Gate (Zero Blind Uploads)**:
   - Call `blender_blender:render_viewport_to_path` on the cleaned `low_obj` (lit with a neutral 3-point rig) and inspect the PNG with `read_file`. Check for: (a) inverted normal-map bumps, (b) dark cage-ray bake misses (increase `cage_extrusion` if spotted), (c) collapsed thin silhouettes from decimation.
3. **Stage 8 Programmatic Upload via `Roblox_Studio:open_cloud_invoke` (or `rbx-import-asset` / `asphalt`)**:
   - Place exported `.glb` / `.fbx` / `.png` inside a folder whitelisted under **Studio Assistant Settings -> MCP Permissions -> Local file access**.
   - Upload via `Roblox_Studio:open_cloud_invoke` (verified live schema constraints: max **5 files × 20 MB**, extensions `.fbx`, `.glb`, `.gltf`, `.png`, `.jpg`, `.mp3`, `.ogg`, `.wav`, `.flac`, etc.):
     ```json
     {
       "method": "POST",
       "endpoint": "/assets/v1/assets",
       "scopes": ["asset:read", "asset:write"],
       "body": "{\"request\":{\"assetType\":\"Model\",\"displayName\":\"StylizedChest\",\"description\":\"Mobile-baked 3.5k tris 512px PBR\",\"creationContext\":{\"creator\":{\"userId\":\"<USER_ID>\"}}}}",
       "files": [{"name": "fileContent", "path": "C:/RobloxDev/staging/clean_exports/StylizedChest.glb"}]
     }
     ```
   - **CRITICAL IMAGE UPLOAD GOTCHA**: When uploading standalone textures/UI PNGs via `/assets/v1/assets`, ALWAYS use `"assetType": "Image"` — **never `"Decal"`** (a Decal ID will silently fail to load in `SurfaceAppearance`, `ImageLabel`, or `ParticleEmitter` texture properties!).
   - Poll `GET /assets/v1/operations/{operationId}` until `done == true` -> call `Roblox_Studio:insert_asset(assetId=..., assetType="Model", parentPath="game.ReplicatedStorage.AssetCatalog")` -> execute a 10-line Luau hygiene script setting `RenderFidelity = Enum.RenderFidelity.Automatic`, `CollisionFidelity = Enum.CollisionFidelity.Box` (or `Hull`), `CanTouch = false`, `CanQuery = false` on non-interactive visuals.
   - For CI/CD Git/Rojo repositories outside live MCP sessions, **`asphalt`** and **`rbxcloud`** automate deterministic Open Cloud asset syncing and lockfile ID injection into Luau modules.

---

## 4. Animation, Spatial Audio, Style-Locked UI (Figma MCP) & Flipbook VFX Pipelines

### 4.1 Animation & Rigging AI Pipeline (Post-`Motor6D` 2026–2027 Standard)

> **HARD ENGINE DEADLINE (Verified via Live `get_best_practices`)**: On **February 18, 2027**, ALL R15 Roblox experiences automatically switch to the **Avatar Joint Upgrade** (`AnimationConstraint` + `BallSocketConstraint`) with **no opt-out**. Do **not** build new pipelines around `Motor6D.C0`/`C1` manipulation, `IsA("Motor6D")` checks, or swapping `Motor6D`s for ragdolls.

#### Stage A: Automated Rigging & Mesh Articulation
- **Articulating Props (`segment_mesh` & 4D `generate_mesh`)**: Turn single-piece static AI props (doors, chests, vehicles, turrets) into independently rigged/hinged sub-meshes via `Roblox_Studio:segment_mesh` (up to **5 named parts**) or `generate_mesh(segmentation="explicit", partNames=[...])` (up to **8 named parts**).
- **Character & Creature Auto-Rigging (`auto_setup_avatar` & `generate_avatar`)**:
  - `auto_setup_avatar` takes a cleaned static Workspace `Model` (imported via Stage 8) and outputs a rigged avatar in 3–5 minutes with explicit control over:
    - `setup_type`: `"Development"` (NPCs/experience-only; optional `reduce_triangles`) vs. `"Platform"` (Marketplace-compliant; always auto-decimates).
    - `non_humanoid_rigging = true`: Rigs quadrupeds, creatures, and non-humanoid meshes! (Takes priority over `r15_plus`).
    - `r15_plus = true`: Adds upper-torso, neck, hand, and foot joints (`HumanoidRigDescription` + `DigitsRigDescriptions`).
    - `decal_to_dynamic_head = true`: Converts a 2D face Decal/texture into an animated dynamic head.
    - `classifications`: Explicitly tag sub-parts as `Body`, `Layered`, `EyeLayered`, or `Rigid`.
  - `generate_avatar`: Generates + uploads a complete rigged R15/R15+ character directly (`pipelineName="npc"` bakes clothing into a single body mesh for lowest mobile draw calls; `"platform"` outputs swappable layered clothing).

#### Stage B: Motion Generation & Physics Cleanup Comparison
| Tool | Input -> Output | Roblox R15 Integration | Pricing (2025–2026) | Best Role in Pipeline |
| :--- | :--- | :--- | :--- | :--- |
| **Roblox `generate_animation`** | Text prompt (1–30s) OR `inputAssetId` (R6->R15 upscale!) -> R15+ `KeyframeSequence` | 100% Native Studio MCP (`rbx-generate-animation` skill) | Free native Studio | Fast locomotion, emote, combat prototypes & migrating legacy R6 animation libraries to R15 |
| **Roblox `generate_animation_from_video`** | Local `.mp4`/`.mov` (or `video_capture`) -> `KeyframeSequence` | 100% Native Studio MCP (upload path must sit in approved MCP dir) | Free native Studio | Zero-tool smartphone video-to-R15 prototyping directly inside Studio |
| **DeepMotion (Animate 3D)** | Single-cam video -> 3D skeletal FBX | **Built-in native Roblox R15 character preset** (instant retargeting, zero Blender needed) | Free tier (limited credits); Starter ~\$9/mo annual | Fastest external video-to-R15 batch pipeline for solo/small teams |
| **Rokoko Vision & Studio** | Browser/app single-cam video -> FBX | Retarget via Rokoko Studio or Blender to R15 | Free (30s/mo AI); Basic/Studio ~\$10–\$12/mo annual | Clean mocap capture + solid browser cleanup ecosystem |
| **Move.ai** | Single or multi-camera video -> high-fidelity FBX | Standard DCC retargeting (Blender/Cascadeur) to R15 | Creator tiers starting ~\$144+/yr | Highest-fidelity athletic/combat capture (multi-cam kills occlusion jitter) |
| **Mixamo** | Pre-built mocap library -> FBX | Blender retarget or Studio plugins (`RoMixamo`) | Free (Adobe account) | Standard human idles/walks/climbs (always polish in Cascadeur so it doesn't look "stock Mixamo") |
| **Cascadeur** *(Mandatory Polish Layer)* | Keyframes or raw AI mocap FBX -> Physics-cleaned FBX | **Built-in R15 & R6 templates + Direct "Export to Roblox"** (fixes joint matrices & root scale) | Free core; **Indie ~\$99/yr** unlocks full FBX export | **Kills "AI mocap slop"**: `AutoPosing` + `AutoPhysics` snaps sliding feet, restores center-of-mass/momentum, and adds ballistic follow-through |

#### Stage C: Runtime Blending & Physics (`AnimationGraph` + `AnimationConstraint`)
- Replace manual Luau `AnimationTrack:AdjustWeight()` state machines with Roblox's **Animation Graph** (`AnimationNodeDefinition`, `StateMachineNode`, `Blend1DNode`, `Expression`), driven cleanly from code via `AnimationTrack:SetParameter(name, value)` (keep **<= 16** number/boolean parameters per graph so engine blending and Server Authority replication stay lightweight).
- Combine with **`AnimationConstraint`** (supporting simultaneous kinematic playback + physical force/ragdoll strength) and **`IKControl`** (foot planting on slopes, weapon hand placement, head look-at) updated on `RunService.PreSimulation`.

---

### 4.2 AI Audio & Spatial Sound Design Pipeline

#### A. Generative Audio Tools & Copyright/DMCA Trap Matrix
| Tool | Strengths for Roblox | Commercial License & Legal Reality (2025–2026) | Production Verdict |
| :--- | :--- | :--- | :--- |
| **ElevenLabs** (Sound Effects, Voice, Eleven Music) | Best-in-class custom SFX (impacts, UI foley, creature roars, ambience) + NPC voiceover | Paid self-serve plans grant commercial rights; Music Marketplace offers cleared licensing; SFX carries **lowest** melody-fingerprint DMCA risk | **Primary SFX & Voice Engine** |
| **Stable Audio** (Stability AI) | Instrumentals, ambient soundscapes, looping beds, local/open-weight deployment (Stable Audio 3.0) | Open-weight / commercial license options (revenue-capped tiers); zero cloud download rug-pull risk | **Safest Ambient & Instrumental Bed Engine** |
| **Suno** | Full vocal/orchestral music tracks | Commercial rights exist **ONLY** on active paid Pro/Premier tiers ("free-tier tracks are locked at birth"—upgrading later does NOT grant retroactive rights!). Ongoing major-label training-data litigation poses residual third-party DMCA risk | **Use cautiously for instrumental stems only; retain paid receipts & DAW-rework** |
| **Udio** | Music synthesis | **AVOID FOR PRODUCTION**: Restricted/disabled direct audio & stem downloads during major-label copyright restructuring | **Disqualified for reliable asset pipelines** |

- **Critical Legal Trap (License != Copyright Ownership)**: Paying an AI audio platform grants a *commercial use license* from the vendor, NOT enforceable copyright ownership (U.S. Copyright Office excludes purely machine-generated audio lacking human authorship). If an AI music track echoes a copyrighted master, **your Roblox account receives the DMCA strike**. **Mandatory Mitigation**: Always keep paid-tier generation logs, prioritize AI for SFX/foley over full pop songs, and slice/layer/EQ/pitch-modulate outputs in a DAW (Audacity/Reaper) before upload.

#### B. Roblox Audio Upload Specs, Quotas & The 6-Second Privacy Rule
- **Upload Fee**: **Free** (legacy per-upload Robux fees were abolished).
- **Rolling 30-Day Quotas**: Unverified accounts face strict baseline limits (historically **10–100 uploads/30 days**); **ID-verified accounts** receive expanded quotas (**100 up to 2,000 free uploads per 30 days** depending on account verification/creator status).
- **Technical File Caps**: Max duration **< 7 minutes**, max size **20 MB**, sample rate **<= 48 kHz**, formats **`.mp3`, `.ogg`, `.wav`, `.flac`** (mono, 2.0 stereo, 3.0, 5.1). *Mobile tip*: Use **mono `.ogg`** for 3D spatialized `AudioEmitter` SFX (cuts size & memory in half vs. stereo `.wav`!).
- **6-Second Privacy & Moderation Trap**: Under Roblox's Audio Asset Privacy policy, audio **> 6 seconds** defaults to **Private** (playable only in experiences owned by the uploading user/group unless explicit Universe Asset Permissions are granted). Short SFX (< 6–10s) undergo automated copyright + SFX classification and may optionally be shared on the Creator Store. **Team Rule**: Always upload experience audio under the **owning Group ID** (via `open_cloud_invoke` with `creationContext.creator.groupId`) so team places never fail permission checks!

#### C. Modern Modular Audio API Architecture (Replaces Legacy `Sound`)
Never spawn duplicate legacy `Sound` + `SoundEffect` instances per prop or weapon. Build a routed hardware-style node graph:
```text
AudioPlayer (1 shared asset)
   └── Wire ──► AudioPitchShifter (randomize Pitch ±0.05–0.12 on every trigger!)
                  └── Wire ──► AudioEqualizer / AudioFader
                                 └── Wire ──► AudioEmitter (3D speaker on Attachment/BasePart; AcousticSimulationEnabled = true)
                                                ~~~ 3D Space (Occlusion / Diffraction / Reverb) ~~~
                                                AudioListener (SoundService.DefaultListenerLocation; AcousticSimulationEnabled = true)
                                                   └── Wire ──► AudioDeviceOutput
```
- **Acoustic Simulation**: Enabling `AcousticSimulationEnabled` on `SoundService`, `AudioEmitter`, and `AudioListener` gives automatic real-time wall occlusion, corner diffraction, and material-aware room reverb—instantly elevating AI SFX into cohesive world sound.
- **Mobile Unload Guard**: Under severe mobile memory pressure, Roblox dynamically unloads idle `AudioPlayer` buffers, flipping `AudioPlayer.IsReady` to `false`. Always check `IsReady` (or fall back gracefully without yielding gameplay frames) inside pooled audio managers.

---

### 4.3 AI UI, Icons, Textures & Style-Lock Systems (Eliminating Visual Drift)

The #1 tell of an AI-assisted Roblox game is **inconsistent visual grammar**: painterly inventory icons sitting inside flat sci-fi frames on top of photorealistic 3D props. Cure it with a strict **5-Layer Style-Lock System**:

1. **Layer 1 — Canonical Style Anchor (Palette + Lighting + Rendering Grammar)**
   - Lock 1 master style-guide sheet (6–10 hex tokens, shadow temperature, rim-light angle, outline weight).
   - Generate concept plates using **Midjourney** (`--sref <master_url>` for style lock, `--tile` for seamless materials) OR train a dedicated **Scenario.gg custom LoRA** on 15–20 approved art-bible plates (supporting Flux backends) so every subsequent prop/concept inherits identical brushwork and proportions.
2. **Layer 2 — Cohesive Icons, Typography & UI Frames**
   - **Recraft**: Generate *entire* inventory/HUD/currency/skill icon sets under one locked **Recraft Style Preset + exact Hex Palette**, exporting crisp SVGs or transparent PNGs with identical stroke weights and corner radii.
   - **Ideogram**: Generate stylized logo headers, rarity badges, and typographic banners (eliminates garbled AI text).
   - **Flux** (via Scenario or ComfyUI): Generate seamless tileable PBR ground/wall surfaces anchored to the Style Guide.
3. **Layer 3 — 3D Asset & Terrain Visual Unification inside Roblox Studio**
   - Upload the Master Style Anchor via `Roblox_Studio:store_image` (`IMAGEID_<id>`).
   - Run `Roblox_Studio:generate_texture(hintImage="IMAGEID_...", instance_path="Workspace.WholePropModel")` on **entire multi-part Models** (not one MeshPart at a time) so every piece shares unified lighting/material response—then verify resolution (`Fast` for stylized flat color maps or Blender-downsample 4K `Quality` maps to 512/1024 px for mobile!).
   - Generate matching tileable `MaterialVariant`s via `Roblox_Studio:generate_material` and assign them cleanly across biomes using **`Terrain:SetMaterialSlot()`** (up to **62 material slots**, replacing global `SetBaseMaterialOverride` hacks).
4. **Layer 4 — Figma MCP -> `Roblox_Studio:upload_image` Zero-Click UI Pipeline**
   - Assemble UI frames in **Figma** using strict **Auto Layout**, design tokens, and component variants.
   - An MCP agent reads Figma structure (`get_design_context`, `get_screenshot`), translates Auto Layout -> `UIListLayout` / `UIGridLayout` + `UIPadding` + `UICorner` + `UIStroke` using scale coordinates (`UDim2.fromScale`), and pipes rasterized complex shapes/icons straight from Figma MCP URLs into **`Roblox_Studio:upload_image`**:
     - Verified directly in `upload_image.json`: `upload_image` natively accepts batch URLs like `"https://www.figma.com/api/mcp/asset/<uuid>"` (or `http://localhost/...`) and returns `{url: "rbxassetid://..."}` directly!
   - Dedicated Figma-to-Roblox bridge plugins (**FigBloxUI**, **Porter Buddy**) provide similar lossless layout/gradient/asset-upload automation for UI designers working directly in Figma.
5. **Layer 5 — Mobile-Safe Roblox UI Engineering & Automated Device QA**
   - **9-Slice Scaling (`SliceCenter`)**: Export clean minimal button/panel shells (e.g., `48×48` or `64×64` px), set `ScaleType = Enum.ScaleType.Slice`, and lock exact corner bounds via `SliceCenter = Rect.new(x0, y0, x1, y1)`. One 4 KB PNG replaces twenty resolution-specific panel images.
   - **`CanvasGroup` VRAM & Blurriness Trap**: Every `CanvasGroup` renders its entire subtree into an off-screen rasterized texture! Stretching a `CanvasGroup` across full-screen HUDs or nesting them heavily spikes mobile VRAM, causing Roblox to downgrade internal resolution (blurry/pixelated text) or drop the group to blank on 2GB–3GB devices. **Rule**: Wrap *only* compact, actively cross-fading/clipping modals or health-bar fill masks in `CanvasGroup`; keep static HUD containers as plain `Frame`s.
   - **Automated Multi-Device QA**: Enforce `UDim2.fromScale` + `UIAspectRatioConstraint` + `ScreenInsets` safe areas, and test across phone portrait/landscape, tablet, and 10-foot console layouts using Studio's built-in **`rbx-device-simulator-lua`** skill + `screen_capture`.

---

### 4.4 VFX & "Game Feel" (Juice) Pipeline

Handcrafted feel separates breakout Roblox hits from sterile AI prototypes. Combine disciplined mobile VFX budgets with tightly coupled audiovisual timing:

1. **AI-Accelerated Flipbook Sprite Sheets (`ParticleEmitter.FlipbookLayout`)**
   - Generate stylized elemental bursts (slashes, dust puffs, plasma rings, fire) in Blender/EmberGen or AI sprite-sheet workflows, and pack onto power-of-two grids using `ParticleEmitter.FlipbookLayout`:
     - `Grid2x2` (4 frames): Background ambience, distant smoke, rain/debris swarms.
     - `Grid4x4` (16 frames): **Mobile gameplay sweet spot** (spells, hit sparks, dashes) at **`512×512`** total (128×128 per frame).
     - `Grid8x8` (64 frames): Reserve **exclusively** for singular screen-dominant hero bursts (boss ultimates) — never on high-`Rate` emitters!
     - `Custom` (`FlipbookSizeX` × `FlipbookSizeY`, up to 64×64): Prevents dead transparent pixels on rectangular animated strips.
   - **Overdraw Killer Rule**: Under **Future / Unified Lighting**, overlapping transparent particles multiply per-pixel shading cost and crush mobile fill-rate. Emit **10–15 larger particles** with `FlipbookStartRandom = true`, random rotation, and scale curves instead of 50+ small overlapping particles. Add client distance/quality-level LOD throttling to cut `Rate` on low-end phones.
2. **Procedural `Beam` & `Trail` Systems**
   - Use `Trail` (parented to weapon tip/hilt `Attachment`s) for razor-sharp melee arcs and dash streaks, and `Beam` with scrolling tileable noise masks + `NumberSequence` width/transparency curves for lasers, lightning, and tether VFX. Both incur far lower overdraw than dense particle trails.
3. **Cohesive Lighting & Post-Processing Grading (The "Visual Glue")**
   - Configure **Unified Lighting** / `Lighting.Technology = Enum.Technology.Future` (validating low-graphics-level fallbacks so dark areas stay readable on mobile `Voxel`/lower quality tiers).
   - Bind **`Atmosphere`** (`Density`, `Offset`, `Haze`, `Glare`, `Color`/`Decay`) to the game's Master Style Anchor so distant horizons tint every asset into one cohesive palette.
   - Apply a light **`ColorCorrectionEffect`** (controlled contrast/saturation/tint) and disciplined **`BloomEffect`** (`Threshold >= 1.0`, modest `Intensity`/`Size`) so ONLY intentional neon/emissive VFX bloom instead of smearing the viewport. Reserve `DepthOfFieldEffect` for inspect menus and cutscenes.
4. **Tactile Game Feel ("Juice") Loop**
   - **Client-Side Hit-Stop**: On heavy impact, pause local character `AnimationTrack:AdjustSpeed(0)` for **30–70 ms** while firing `ParticleEmitter:Emit(n)` + `Beam` flash + pitch-randomized `AudioPlayer` impact. *(Critical Server Authority Rule: Never pause server physics simulation for hit-stop; keep freeze frames purely visual/client-side!)*
   - **Trauma-Based Camera Shake**: Accumulate clamped `trauma` (`0..1`), decay linearly per frame, and offset camera CFrame on `RunService.PreRender` using `trauma^2` × smooth Perlin noise (small angular clamps keep mobile touch aiming comfortable).
   - **Frame-Exact Sync**: Trigger SFX, flipbook bursts, trail enables, and camera kicks from named **Animation Events** authored in Cascadeur/AnimationGraph—never rough `task.wait()` timers that drift at variable frame rates.

---

## 5. Verified Source Table & Top 3 High-Value URLs for Step 3 Browser Inspection

### 5.1 Verified Source Table (22 Sources)

| # | Source / Artifact | Verification Tier | Canonical URL / Path | Key Technical Facts Verified |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Local `phase0-local-baseline.md` (Live Studio `get_best_practices`) | `L3-Live-Verified` | `research/raw/phase0-local-baseline.md` | Feb 18, 2027 `AnimationConstraint` deadline; `ProceduralModel`; `AnimationGraph` <=16 params; Modular `AudioPlayer`/`Wire`; `SLIM` LOD; 62 terrain slots; 17 built-in Roblox skills |
| 2 | `Roblox_Studio` MCP: `generate_mesh.json` & `segment_mesh.json` | `L3-Live-Verified` | `~/.gemini/antigravity/mcp/Roblox_Studio/` | `maxTriangles` 12–20,000; `segmentation` explicit up to 8 parts (`generate_mesh`), up to 5 parts (`segment_mesh`); `hintImage` + bounding-box `size` |
| 3 | `Roblox_Studio` MCP: `generate_procedural_model.json` & `generate_texture.json` | `L3-Live-Verified` | `~/.gemini/antigravity/mcp/Roblox_Studio/` | Attribute-driven `ProceduralModel`; `generate_texture` whole-Model retexturing (`Quality` = 4K PBR vs `Fast` = color only; `keepExistingUv`, `hintImage`) |
| 4 | `Roblox_Studio` MCP: `auto_setup_avatar.json`, `generate_avatar.json`, `generate_animation*.json` | `L3-Live-Verified` | `~/.gemini/antigravity/mcp/Roblox_Studio/` | `non_humanoid_rigging`, `r15_plus`, `decal_to_dynamic_head`, `setup_type`; `generate_animation` 1–30s & R6->R15 upscale; `generate_animation_from_video` `.mp4`/`.mov` |
| 5 | `Roblox_Studio` MCP: `open_cloud_invoke.json`, `upload_image.json`, `store_image.json` | `L3-Live-Verified` | `~/.gemini/antigravity/mcp/Roblox_Studio/` | `/assets/v1/assets` max 5 files × 20 MB; `Image` vs `Decal` gotcha; `upload_image` direct Figma MCP asset URL batch upload; `store_image` 5 MB max |
| 6 | `blender_blender` MCP: `execute_blender_code*.json`, `render_viewport_to_path.json` | `L3-Live-Verified` | `~/.gemini/antigravity/mcp/blender_blender/` | Live & headless `--background` `bpy` execution returning JSON `result`, plus automated viewport QA screenshot capture |
| 7 | Roblox Creator Docs — 3D Modeling & Mesh Specs | `L2-Official-Docs` | `https://create.roblox.com/docs/art/modeling` | 20,000-triangle `MeshPart` / CSG / `EditableMesh` cap; 4,000-tri UGC rigid accessory cap; `RenderFidelity` & `MeshId` reuse |
| 8 | Roblox Creator Docs — SurfaceAppearance PBR | `L2-Official-Docs` | `https://create.roblox.com/docs/art/modeling/surface-appearance` | 4-map PBR specs (`ColorMap`, `MetalnessMap`, `RoughnessMap`, `NormalMap`), OpenGL `+Y up` normal convention, 4096×4096 cap vs 256/512/1024 mobile guidelines |
| 9 | Roblox Creator Docs — 3D Importer | `L2-Official-Docs` | `https://create.roblox.com/docs/art/modeling/3d-importer` | FBX/glTF/OBJ ingestion, `_InnerCage`/`_OuterCage` naming + identical UV pairing rule, `Uses Cages`, FBX Unit Scale & applied transforms |
| 10 | Roblox Creator Docs — Performance Optimization | `L2-Official-Docs` | `https://create.roblox.com/docs/performance-optimization` | Mobile VRAM OOM thresholds, texture streaming mip downscaling, `CollisionFidelity` (`Box`/`Hull`/`PreciseConvexDecomposition`), Dev Console Memory utility |
| 11 | Roblox Creator Docs — Audio Objects & Acoustic Simulation | `L2-Official-Docs` | `https://create.roblox.com/docs/sound` | `AudioPlayer`, `AudioEmitter`, `AudioListener`, `Wire`, `AcousticSimulationEnabled`, 7-min / 20 MB / 48 kHz specs, 6-second privacy rule, free monthly upload quotas, `IsReady` unload |
| 12 | Roblox Creator Docs — ParticleEmitters & Flipbooks | `L2-Official-Docs` | `https://create.roblox.com/docs/effects/particle-emitters` | `ParticleFlipbookLayout` (`Grid2x2`, `Grid4x4`, `Grid8x8`, `Custom` up to 64×64), `FlipbookStartRandom`, overdraw & Future/Unified Lighting mobile budgets |
| 13 | Roblox Creator Docs — 9-Slice UI & CanvasGroup | `L2-Official-Docs` | `https://create.roblox.com/docs/ui/9-slice` | `ScaleType.Slice` + `SliceCenter` `Rect2D` bounds; `CanvasGroup` off-screen compositing VRAM & dynamic resolution-blur tradeoffs |
| 14 | Roblox Creator Docs — Open Cloud Assets API | `L2-Official-Docs` | `https://create.roblox.com/docs/cloud` | Programmatic `POST /assets/v1/assets` & operation polling for FBX/glTF/PNG/audio automation |
| 15 | Roblox Open-Source Cube 3D Repository | `L2-Official-Repo` | `https://github.com/Roblox/cube` | Native 3D tokenization architecture, Cube 3D v0.5 bounding-box conditioning, CubePart & 4D schema ecosystem |
| 16 | Microsoft TRELLIS Repository | `L2-Official-Repo` | `https://github.com/microsoft/TRELLIS` | Open-source SLAT / O-Voxel dual-grid 3D generation for zero-cost local prototyping |
| 17 | Cascadeur Official Platform & Roblox Export Docs | `L2-Vendor-Docs` | `https://cascadeur.com` | Built-in R15/R6 templates, `AutoPosing`, `AutoPhysics`, direct "Export to Roblox" FBX pipeline, Indie ~\$99/yr tier |
| 18 | 2025–2026 3D AI Benchmarks (Meshy, Tripo3D, Hunyuan3D, Rodin, Sparc3D, Kaedim, Luma) | `L1-Multi-Source-Web` | Aggregated across `meshy.ai`, `scenario.com`, `sparc3d.org`, `kaedim3d.com`, `oryn.dev`, `arcframe.ai`, `mint.gg` | Version capabilities (Meshy 7.x, Tripo H3.5, Hunyuan3D 3.x, Rodin Gen 2.5, Sparc3D 1024³ Sparcubes, Kaedim human-QA pricing \$150–\$400+/mo, Luma \$30–\$300/mo) |
| 19 | Markerless Mocap Comparison (DeepMotion, Rokoko, Move.ai) | `L1-Multi-Source-Web` | Aggregated across `deepmotion.com`, `rokoko.com`, `cinevva.com`, `sinfullstudios.com` | DeepMotion native R15 preset (~\$9/mo), Rokoko Vision (free 30s/mo, ~\$10–\$12/mo), Move.ai multi-cam fidelity (~\$144+/yr) |
| 20 | AI Audio Commercial Licensing & DMCA Legal Guides | `L1-Multi-Source-Web` | Aggregated across `elevenlabs.io`, `stability.ai`, `suno.com`, `promise.legal`, `once.app` | License vs. copyright distinction; Suno free-tier lock-at-birth; Udio download restrictions; ElevenLabs SFX & Stable Audio commercial terms |
| 21 | Style-Lock 2D Game Art Workflows (Recraft, Scenario, Flux, Midjourney, Ideogram) | `L1-Multi-Source-Web` | Aggregated across `scenario.com`, `pravinkumar.co`, `ludo.ai`, `gamesinflutter.com` | Locked Recraft icon systems, Scenario custom LoRAs, Midjourney `--sref`/`--tile`, Ideogram UI typography |
| 22 | Figma-to-Roblox Automation & MCP Bridges | `L1-Multi-Source-Web` | `https://figbloxui.dev` & GitHub/DevForum Figma-MCP tooling | Auto Layout -> `UIListLayout`/`UIPadding`/`UICorner`/`UIStroke`, batch asset sync, scale-based responsive workflows |

---

### 5.2 Top 3 High-Value Technical Guide / Tool URLs for Step 3 Browser Inspection

1. **`https://create.roblox.com/docs/art/modeling/surface-appearance`**
   - **Why inspect live**: Authoritative primary reference for exact 2026 `SurfaceAppearance` channel specifications (`ColorMap`, `MetalnessMap`, `RoughnessMap`, `NormalMap`, emissive/alpha modes), OpenGL normal-map polarity, 4K texture support vs. mobile mipmap streaming behavior, and glTF 2.0 `Principled BSDF` auto-mapping rules.
2. **`https://create.roblox.com/docs/art/modeling/3d-importer`**
   - **Why inspect live**: Contains the exact FBX/glTF importer UI switches, scale-unit handling, `_InnerCage`/`_OuterCage` UV-parity requirements, triangle/size validation errors, and rig/collision import flags needed to keep the automated Blender MCP export script 100% compliant with Studio.
3. **`https://github.com/Roblox/cube`**
   - **Why inspect live**: Official open-source release of Roblox's **Cube 3D / CubePart** foundation model—critical for auditing exact native 3D tokenization constraints, bounding-box conditioning parameters, part-segmentation schemas, and local/custom fine-tuning options for style-locked 3D asset pipelines.
