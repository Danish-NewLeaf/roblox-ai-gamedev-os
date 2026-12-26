---
status: ADOPT
verification: L3-Live-Verified / L2-Primary-Docs-Code
leverage: Critical
mobile_risk: High
last_verified: 2026-12-26
replaces: "Raw 4K AI mesh/texture drops, PreciseConvexDecomposition on props, manual FBX tweaking, legacy Sound instances"
---

# Playbook: Zero-Slop Asset Factory Pipeline (3D/4D, Blender MCP, Figma UI & Spatial Audio)

> **Purpose:** Turn native Roblox 3D/4D generators and external SOTA AI tools into **60 FPS mobile-ready, visually cohesive Roblox assets** via automated `blender_blender` MCP cleanup/baking and keyless `Roblox_Studio:open_cloud_invoke` ingestion—with zero VRAM crashes, zero inverted normals, and zero moderation bans.
>
> **Companion Knowledge Base:** [KB 04 — Generative 3D/4D & Blender Pipeline](../kb/04-generative-3d-4d-and-blender-pipeline.md) · [KB 05 — Animation, Audio, UI & VFX Polish](../kb/05-animation-audio-ui-vfx-polish.md) · [Tech Radar](../radar/tech-radar.md) · [Workspace Rules](../AGENTS.md)

---

## 0. Mandatory Pre-Flight: Account Air-Gap & License Firewall

Execute these two checks before generating a single triangle, texture, or audio clip:

1. **Account Air-Gap Firewall (CRITICAL — Corroborated Termination Trap):**
   - Independently verified across `r/ROBLOXBans` (`#1xc9xjc`, `#1yobq4s`), `r/ROBLOXStudio` (`#1xq5evk`), `r/RobloxDevelopers` (`#1xop59o`), and DevForum (`#4890084`): invoking `Roblox_Studio:generate_mesh`, `generate_texture`, or `store_image` silently auto-uploads background source/output assets (e.g., `"Studio Assistant Source Image"`) to the signed-in account. Benign prompts (like *"classical Greek marble statue of an athlete"*) or AI glitches can trigger automated Sexual Content strikes escalating straight to **permanent account termination** with automated appeal rejections.
   - **Rule:** **NEVER** run experimental Studio AI generation or untrusted bulk asset uploads on a primary DevEx or Group-owner account. Ideate locally/offline (Hunyuan3D/TRELLIS/Blender) or on an isolated staging workflow, visually inspect every single binary (`render_viewport_to_path` -> `read_file`), and upload ONLY clean, audited finals to the owning **Group ID**.
2. **Commercial License Gate (`r/aigamedev` `#1xc252o` 30-Tool Audit):**
   - Free tiers of **Tripo, Suno, ElevenLabs, Sloyd, Scenario, Luma, Cascadeur, Recraft, AIVA, Soundful, WellSaid, and Rosebud** prohibit monetized commercial Roblox games. (Suno free-tier tracks are *"locked at birth"*—upgrading later does NOT grant retroactive rights.)
   - **Rule:** Use paid commercial tiers with archived receipts for all shipped monetized games, or open-weight local models (checking exact OpenRAIL/commercial license cards). **Disqualify Udio** (restricted direct downloads).

---

## 1. 5-Tier Asset Routing Decision Tree

Never force every asset through the same generator. Route each asset strictly by functional role:

```mermaid
flowchart TD
    Start["New Game Asset Request"] --> Q1{"Modular architecture, fences, or parametric variants?"}
    Q1 -->|Yes| T1["TIER 1: ProceduralModel (generate_procedural_model, 0 ms/frame runtime)"]
    Q1 -->|No| Q2{"Articulated rigid interactive prop (vehicle, door, chest, turret)?"}
    Q2 -->|Yes| T2["TIER 2: CubePart 4D (GenerateModelAsync Car5 or segment_mesh)"]
    Q2 -->|No| Q3{"Distant static vista, landmark, or 50+ player crowd LOD?"}
    Q3 -->|Yes| T5["TIER 5: SLIM Cloud Composite LODs (StreamingEnabled + Team Create)"]
    Q3 -->|No| Q4{"Massive instanced dynamic foliage or procedural vertex deformation?"}
    Q4 -->|Yes| T4["TIER 4: EditableMesh Single-Mesh Atlas (Batching APIs + client regen)"]
    Q4 -->|No| T3["TIER 3: External 3D AI -> Blender MCP Cleanup & OpenGL +Y Bake -> Open Cloud"]
```

### Tier Capabilities, Constraints & Failure Modes

| Tier | Best Fit | Tool / API Entry Point | Hard Engine Constraints & Gotchas |
| :--- | :--- | :--- | :--- |
| **Tier 1: `ProceduralModel`** | Buildings, modular walls, fences, trees, stylized props needing size/color presets | `Roblox_Studio:generate_procedural_model` (`Generator` ModuleScript returning `Attributes` & `OnGenerate`) | Upfront compilation = **0 ms/frame runtime cost**; hand-edits to children wiped on regen; cannot live inside Actors/Packages; call `params:Pause()` in loops. |
| **Tier 2: `CubePart` 4D** | Drivable vehicles (`"Car5"`), opening chests, hinged doors, breakable rigid props | `GenerationService:GenerateModelAsync(inputs, schema)` (NEVER deprecated `GenerateMeshAsync`), Studio `generate_mesh(segmentation="explicit", partNames=[...])` (`<=8`), `segment_mesh` (`<=5`) | **Rigid-body only** (no skinned vertex weights per `arXiv:2605.28763`); set explicit `MaxTriangles` (`3000–5000`); wrap runtime calls in `pcall()`; watch occasional left/right symmetry swaps. |
| **Tier 3: External 3D -> Blender MCP** | Stylized props, creatures, weapons, hero centerpieces, World Model backdrops | **Meshy 7.x** (82–86% quads, general props), **Tripo H3.5** (creatures/silhouettes), **Hunyuan3D 3.x** (hard-surface), **Rodin Gen-2.5** (hero centerpieces), **TRELLIS.2** (local \$0), **Marble/HunyuanWorld** (`.GLB` 64×64 stud chunks) | **Mandatory Blender MCP pass** (Section 3): decimate under budget, clean UVs, Cycles bake **512/1024px OpenGL `+Y` normals**, hide high-poly, inspect render before Open Cloud upload. |
| **Tier 4: `EditableMesh` Atlas** | 640k animated grass blades (`@chkfla2`, ~105 FPS), deformable water/terrain, tile walls | `AssetService:CreateEditableMeshAsync()` + 9 Batching APIs + Parallel Luau Queries + `SetFaceUVs` atlas | **60k verts / 20k tris** cap; **~8 client EditableMesh wall** (pack multiple props into 1 shared atlas mesh!); **does NOT serialize to `.rbxl`** (`#4867588`)—call `ForceGenerate` client-side; `pcall` + backoff (`HTTP 429` after ~100 bursts, `#3525044`). |
| **Tier 5: `SLIM`** | Distant architecture/landmarks, 50–100+ player avatar crowds | `Enum.ModelLevelOfDetail.SLIM`, `Workspace.EnableSLIMAvatars` | Up to **93% tri / 60% RAM** cut; requires `StreamingEnabled` + published place + Team Create; skip moving/animated models; avatars modified via `StarterCharacterScripts` silently disqualify (use static `StarterCharacter`, `#4632702`). |

---

## 2. Hard Mobile Geometry, VRAM & Collider Budgets

| Asset Class | Triangle Target (`20k` Hard Cap) | Texture Budget (`4096` BANNED on Mobile!) | Approx. 4-Map `SurfaceAppearance` VRAM | `CollisionFidelity` & Flags |
| :--- | :---: | :---: | :---: | :--- |
| **Small Clutter / Pickups** | `100 – 1,000 tris` | `128 – 256 px` (or shared `1024 px` atlas for 8–16 props) | `~0.09 – 0.35 MB` | `Box` + `CanCollide/CanTouch/CanQuery = false` |
| **Standard Props & Weapons** | `500 – 4,000 tris` | **`256 – 512 px`** *(mobile default)* | `~0.35 – 1.40 MB` | `Hull` (solid) or `Box` + primitive collider proxy |
| **UGC Rigid Accessories** | `<= 4,000 tris` *(hard cap)* | `512 – 1024 px` *(2048 marketplace max)* | `~1.40 – 5.59 MB` | N/A (`Accessory Fitting Tool`) |
| **Hero Props / Vehicles / Bosses** | `5,000 – 15,000 tris` | **`1024 px` hard mobile ceiling** (skip `MetalnessMap` on wood/stone!) | `~5.59 MB` | `Hull` per sub-part or welded invisible `Part`/`WedgePart` proxies |
| **Raw 4K `generate_texture(Quality)`** | **REJECT** | **`4096 × 4096`** (**BANNED!**) | **`~89.48 MB` for ONE asset!** | **Ban `PreciseConvexDecomposition` on all AI props!** |

> **Style-Lock Chain (Zero Visual Drift):** Before generating Tier-3 assets, create **1 canonical Master Style Anchor** (6–10 hex tokens, shadow temperature, rim light). Lock 2D concept plates with **Midjourney `--sref`** or a **Scenario.gg custom LoRA**, lock HUD icon sets under one **Recraft Style + Hex Palette**, use **Ideogram** for clean typography, and assign matching `MaterialVariant`s across biomes via **`Terrain:SetMaterialSlot()`** (62 slots).

---

## 3. Concrete Runnable Blender Python (`bpy`) Cleanup & Baking Script

Run this complete script headlessly via **`blender_blender:execute_blender_code_for_cli`** (or live via `execute_blender_code`). It enforces every Roblox mobile rule: applies transforms, snaps the bottom-center `-Z` ground pivot, decimates under budget, strips AI UV confetti, Cycles-bakes **512/1024 px OpenGL `+Y up`** normals + `EMIT`-routed Metalness + **20% AO-blended Albedo**, saves standalone PNGs, and exports a clean `.glb` ready for Open Cloud.

```python
import bpy, bmesh, math, os
from mathutils import Vector

# === 1. PARAMETERIZE PER ASSET ===
INPUT_PATH = r"C:\RobloxDev\staging\raw_ai_prop.glb"
OUT_DIR = r"C:\RobloxDev\staging\clean_exports"
ASSET_NAME = "StylizedChest"
ASSET_CLASS = "prop"           # "clutter" (1000) | "prop" (3500) | "hero" (12000)
RETOPO_MODE = "decimate"       # "decimate" (hard-surface) | "quadriflow" (organic)
TEX_SIZE = 512                 # 256 clutter | 512 prop | 1024 hero (NEVER 4096!)
BAKE_AO_INTO_ALBEDO = 0.20     # 20% crevice grounding (SurfaceAppearance lacks AOMap)
ROTATE_Z_DEGREES = 0.0         # Set 180.0 if source AI mesh faces +Z instead of Roblox -Z
TARGET_TRIS = {"clutter": 1000, "prop": 3500, "hero": 12000}[ASSET_CLASS]

os.makedirs(OUT_DIR, exist_ok=True)
bpy.ops.wm.read_factory_settings(use_empty=True)

# === 2. INGEST, JOIN, CLEAN GEOMETRY, ORIENT (-Z FORWARD) & GROUND PIVOT ===
if INPUT_PATH.lower().endswith((".glb", ".gltf")):
    bpy.ops.import_scene.gltf(filepath=INPUT_PATH)
elif INPUT_PATH.lower().endswith(".fbx"):
    bpy.ops.import_scene.fbx(filepath=INPUT_PATH)
else:
    raise ValueError(f"Unsupported input format: {INPUT_PATH}")

meshes = [o for o in bpy.context.scene.objects if o.type == "MESH"]
assert len(meshes) > 0, "No mesh objects found in input file"

bpy.ops.object.select_all(action="DESELECT")
for obj in meshes:
    obj.select_set(True)
bpy.context.view_layer.objects.active = meshes[0]
if len(meshes) > 1:
    bpy.ops.object.join()

high_obj = bpy.context.active_object
high_obj.name = f"{ASSET_NAME}_HighPoly"
if ROTATE_Z_DEGREES != 0.0:
    high_obj.rotation_euler[2] += math.radians(ROTATE_Z_DEGREES)
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# Remove degenerate doubles, loose verts, and enforce consistent outward normals
bpy.ops.object.mode_set(mode="EDIT")
bpy.ops.mesh.select_all(action="SELECT")
bpy.ops.mesh.remove_doubles(threshold=0.0001)
bpy.ops.mesh.delete_loose()
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode="OBJECT")

# Center X/Y and snap bottom-most vertex to Z = 0 (Roblox ground-placement pivot)
bbox = [high_obj.matrix_world @ Vector(c) for c in high_obj.bound_box]
min_x, max_x = min(v.x for v in bbox), max(v.x for v in bbox)
min_y, max_y = min(v.y for v in bbox), max(v.y for v in bbox)
min_z = min(v.z for v in bbox)
high_obj.location -= Vector(((min_x + max_x) / 2.0, (min_y + max_y) / 2.0, min_z))
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# === 3. DUPLICATE & DECIMATE / RETOPOLOGIZE UNDER MOBILE TRIANGLE BUDGET ===
low_obj = high_obj.copy()
low_obj.data = high_obj.data.copy()
low_obj.name = ASSET_NAME
bpy.context.collection.objects.link(low_obj)

bpy.ops.object.select_all(action="DESELECT")
low_obj.select_set(True)
bpy.context.view_layer.objects.active = low_obj

bm = bmesh.new()
bm.from_mesh(low_obj.data)
bmesh.ops.triangulate(bm, faces=bm.faces[:])
start_tris = len(bm.faces)
bm.free()

if RETOPO_MODE == "quadriflow":
    low_obj.data.remesh_voxel_size = max(low_obj.dimensions) / 160.0
    bpy.ops.object.voxel_remesh()
    bpy.ops.object.quadriflow_remesh(target_faces=max(200, TARGET_TRIS // 2), use_preserve_sharp=True)
else:
    if start_tris > TARGET_TRIS:
        dec = low_obj.modifiers.new(name="RobloxDecimate", type="DECIMATE")
        dec.decimate_type = "COLLAPSE"
        dec.ratio = min(1.0, TARGET_TRIS / max(1, start_tris))
        dec.use_collapse_triangulate = True
        bpy.ops.object.modifier_apply(modifier=dec.name)

bpy.ops.object.mode_set(mode="EDIT")
bpy.ops.mesh.select_all(action="SELECT")
bpy.ops.mesh.quads_convert_to_tris()
bpy.ops.object.mode_set(mode="OBJECT")

final_tris = len(low_obj.data.polygons)
assert final_tris <= 20000, f"Exceeded Roblox 20,000 hard triangle cap: {final_tris}"

# === 4. SMART UV UNWRAP & PACK (KILLS AI UV CONFETTI & MIPMAP BLEED) ===
while len(low_obj.data.uv_layers) > 0:
    low_obj.data.uv_layers.remove(low_obj.data.uv_layers[0])
low_obj.data.uv_layers.new(name="UVMap")

bpy.ops.object.mode_set(mode="EDIT")
bpy.ops.mesh.select_all(action="SELECT")
bpy.ops.uv.smart_project(angle_limit=math.radians(66.0), island_margin=0.02, correct_aspect=True)
bpy.ops.uv.pack_islands(margin=0.015)
bpy.ops.object.mode_set(mode="OBJECT")

# === 5. CYCLES HIGH-TO-LOW PBR BAKING (OPENGL +Y NORMALS, EMIT METALNESS, 20% AO ALBEDO) ===
scene = bpy.context.scene
scene.render.engine = "CYCLES"
scene.cycles.device = "CPU"  # Set "GPU" if CUDA/OPTIX/HIP configured
scene.cycles.samples = 16
scene.render.bake.use_selected_to_active = True
scene.render.bake.cage_extrusion = max(low_obj.dimensions) * 0.02
scene.render.bake.max_ray_distance = max(low_obj.dimensions) * 0.08
scene.render.bake.margin = 8  # Edge dilation prevents mobile mipmap seam bleed

low_mat = bpy.data.materials.new(name=f"{ASSET_NAME}_PBR")
low_mat.use_nodes = True
low_obj.data.materials.clear()
low_obj.data.materials.append(low_mat)
nodes = low_mat.node_tree.nodes
links = low_mat.node_tree.links
bsdf = nodes.get("Principled BSDF")

def make_bake_target(suffix, colorspace):
    img = bpy.data.images.new(f"{ASSET_NAME}_{suffix}", width=TEX_SIZE, height=TEX_SIZE, alpha=False)
    img.colorspace_settings.name = colorspace
    tex_node = nodes.new("ShaderNodeTexImage")
    tex_node.image = img
    return img, tex_node

img_col, n_col = make_bake_target("ColorMap", "sRGB")
img_nrm, n_nrm = make_bake_target("NormalMap", "Non-Color")
img_rgh, n_rgh = make_bake_target("RoughnessMap", "Non-Color")
img_met, n_met = make_bake_target("MetalnessMap", "Non-Color")
img_ao,  n_ao  = make_bake_target("AO_Temp", "Non-Color")

def select_for_bake(active_node):
    bpy.ops.object.select_all(action="DESELECT")
    high_obj.select_set(True)
    low_obj.select_set(True)
    bpy.context.view_layer.objects.active = low_obj
    for node in nodes:
        node.select = False
    active_node.select = True
    nodes.active = active_node

# 5A. Unlit Albedo (Color Only)
select_for_bake(n_col)
scene.render.bake.use_pass_direct = False
scene.render.bake.use_pass_indirect = False
scene.render.bake.use_pass_color = True
bpy.ops.object.bake(type="DIFFUSE")

# 5B. OpenGL Tangent-Space Normal Map (+X, +Y UP, +Z strictly for Roblox!)
select_for_bake(n_nrm)
scene.render.bake.normal_space = "TANGENT"
scene.render.bake.normal_r = "POS_X"
scene.render.bake.normal_g = "POS_Y"  # CRITICAL: OpenGL +Y up (NEVER DirectX NEG_Y!)
scene.render.bake.normal_b = "POS_Z"
bpy.ops.object.bake(type="NORMAL")

# 5C. Roughness Map
select_for_bake(n_rgh)
bpy.ops.object.bake(type="ROUGHNESS")

# 5D. Ambient Occlusion (blended 20% into ColorMap for stylized grounding)
select_for_bake(n_ao)
bpy.ops.object.bake(type="AO")

# 5E. Metalness Map via EMIT Trick (Cycles has no native METALNESS bake pass!)
saved_links = []
for mat in high_obj.data.materials:
    if mat and mat.use_nodes:
        nt = mat.node_tree
        p_bsdf = next((n for n in nt.nodes if n.type == "BSDF_PRINCIPLED"), None)
        out_n = next((n for n in nt.nodes if n.type == "OUTPUT_MATERIAL"), None)
        if p_bsdf and out_n:
            emit_n = nt.nodes.new("ShaderNodeEmission")
            m_in = p_bsdf.inputs["Metallic"]
            if m_in.is_linked:
                nt.links.new(m_in.links[0].from_socket, emit_n.inputs["Color"])
            else:
                val = m_in.default_value
                emit_n.inputs["Color"].default_value = (val, val, val, 1.0)
            orig_surf = out_n.inputs["Surface"].links[0].from_socket if out_n.inputs["Surface"].is_linked else None
            saved_links.append((nt, out_n, orig_surf, emit_n))
            nt.links.new(emit_n.outputs["Emission"], out_n.inputs["Surface"])

select_for_bake(n_met)
bpy.ops.object.bake(type="EMIT")

for nt, out_n, orig_surf, emit_n in saved_links:
    if orig_surf:
        nt.links.new(orig_surf, out_n.inputs["Surface"])
    nt.nodes.remove(emit_n)

# Blend 20% AO into ColorMap
if BAKE_AO_INTO_ALBEDO > 0.0:
    c_px = list(img_col.pixels)
    a_px = list(img_ao.pixels)
    w = BAKE_AO_INTO_ALBEDO
    for i in range(0, len(c_px), 4):
        factor = (1.0 - w) + w * a_px[i]
        c_px[i]     *= factor
        c_px[i + 1] *= factor
        c_px[i + 2] *= factor
    img_col.pixels[:] = c_px

# Save standalone baked PNGs alongside GLB
for img in (img_col, img_nrm, img_rgh, img_met):
    img.filepath_raw = os.path.join(OUT_DIR, f"{img.name}.png")
    img.file_format = "PNG"
    img.save()

# === 6. WIRE PRINCIPLED BSDF & EXPORT CLEAN GLB ===
links.new(n_col.outputs["Color"], bsdf.inputs["Base Color"])
links.new(n_rgh.outputs["Color"], bsdf.inputs["Roughness"])
links.new(n_met.outputs["Color"], bsdf.inputs["Metallic"])
nrm_node = nodes.new("ShaderNodeNormalMap")
links.new(n_nrm.outputs["Color"], nrm_node.inputs["Color"])
links.new(nrm_node.outputs["Normal"], bsdf.inputs["Normal"])
nodes.remove(n_ao)

high_obj.hide_viewport = True
high_obj.hide_render = True

bpy.ops.object.select_all(action="DESELECT")
low_obj.select_set(True)
bpy.context.view_layer.objects.active = low_obj

glb_path = os.path.join(OUT_DIR, f"{ASSET_NAME}.glb")
bpy.ops.export_scene.gltf(
    filepath=glb_path,
    export_format="GLB",
    use_selection=True,
    export_apply=True,
    export_normals=True,
    export_tangents=True,
    export_image_format="AUTO",
)

result = {
    "asset_name": ASSET_NAME,
    "start_tris": start_tris,
    "final_tris": final_tris,
    "tex_size": TEX_SIZE,
    "glb_path": glb_path,
    "bounds_studs": [round(d, 3) for d in low_obj.dimensions],
}
```

### Mandatory Visual QA Gate Before Upload
Never upload blindly! Run **`blender_blender:render_viewport_to_path`** on the cleaned `low_obj` and inspect the saved PNG via `read_file`:
1. Confirm normal bumps protrude outward (no inverted DirectX `-Y` dents).
2. Confirm zero dark bake ray-misses (if seen, raise `cage_extrusion` from `0.02` -> `0.04`).
3. Confirm thin silhouettes (handles, straps, blades) survived decimation without collapsing.

> **R15 Layered Clothing & Cage Gotcha:** When exporting cages (`Jacket_InnerCage` / `Jacket_OuterCage`), Roblox pairs cages via **identical UV coordinates**—never run `smart_project` on cages! For static NPCs/creatures, skip manual Blender skinning and run `Roblox_Studio:auto_setup_avatar` (`non_humanoid_rigging=true` or `r15_plus=true`), then clean motion capture with **Cascadeur** `AutoPhysics` -> `AnimationGraph` (`<= 16` params).

---

## 4. Keyless Open Cloud Upload, `AssetCatalog` Instancing & Collider Hygiene

1. **Whitelist Export Folder:** Ensure `C:\RobloxDev\staging\clean_exports` is allowed under Studio **Assistant -> MCP Permissions -> Local file access**.
2. **Upload via `Roblox_Studio:open_cloud_invoke`** (limits: max **5 files × 20 MB**; use `groupId` for team projects so permissions never break):
   - **3D Model Upload (`.glb` / `.fbx`):**
     ```json
     {
       "method": "POST",
       "endpoint": "/assets/v1/assets",
       "scopes": ["asset:read", "asset:write"],
       "body": "{\"request\":{\"assetType\":\"Model\",\"displayName\":\"StylizedChest\",\"description\":\"Mobile-baked 3.5k tris 512px PBR\",\"creationContext\":{\"creator\":{\"groupId\":\"<GROUP_ID>\"}}}}",
       "files": [{"name": "fileContent", "path": "C:/RobloxDev/staging/clean_exports/StylizedChest.glb"}]
     }
     ```
   - **Standalone Texture / UI PNG Upload (`Image` — NEVER `Decal`!):**
     ```json
     {
       "method": "POST",
       "endpoint": "/assets/v1/assets",
       "scopes": ["asset:read", "asset:write"],
       "body": "{\"request\":{\"assetType\":\"Image\",\"displayName\":\"StylizedChest_ColorMap\",\"description\":\"512px sRGB Albedo\",\"creationContext\":{\"creator\":{\"groupId\":\"<GROUP_ID>\"}}}}",
       "files": [{"name": "fileContent", "path": "C:/RobloxDev/staging/clean_exports/StylizedChest_ColorMap.png"}]
     }
     ```
     > **CRITICAL GOTCHA:** Uploading with `"assetType": "Decal"` returns a Decal wrapper ID that **silently fails** in `SurfaceAppearance`, `ImageLabel`, and `ParticleEmitter`. Always use `"assetType": "Image"`.
3. **Poll & Insert Once into `ReplicatedStorage.AssetCatalog`:**
   - Poll `GET /assets/v1/operations/{operationId}` until `done == true`.
   - Call `Roblox_Studio:insert_asset(assetId=..., assetType="Model", parentPath="game.ReplicatedStorage.AssetCatalog")`.
   - **Hardware Instancing Rule:** Import each asset **once**, then `:Clone()` from `AssetCatalog` across the map (varying scale/rotation/`Color` tint) so Roblox batches draw calls via identical `MeshId`s.
4. **Apply Post-Import Collider & Render Hygiene (via `execute_luau` on the inserted catalog asset):**
   ```lua
   -- Run once on newly imported catalog model (visuals = Box/non-colliding; gameplay solids = Hull)
   local model = game.ReplicatedStorage.AssetCatalog:WaitForChild("StylizedChest")
   for _, desc in model:GetDescendants() do
       if desc:IsA("MeshPart") then
           desc.RenderFidelity = Enum.RenderFidelity.Automatic
           desc.CollisionFidelity = Enum.CollisionFidelity.Hull -- Use Box + CanCollide=false for decorative visuals
           desc.CanTouch = false
           desc.CanQuery = false -- Re-enable only on raycastable/interactable parts
       end
   end
   ```
   - For concave arches, tunnels, or buildings, set the visual `MeshPart` to `CollisionFidelity = Box`, `CanCollide = false`, and weld invisible primitive `Part`/`WedgePart` collision volumes (`Transparency = 1`, `CastShadow = false`) inside the same `Model`. (Roblox does **not** parse Unreal `UCX_` suffixes.)

---

## 5. Bonus Quick Flows: Figma MCP UI & Modular Pooled Audio API

### 5.1 Figma MCP -> `Roblox_Studio:upload_image` Zero-Click Responsive UI
1. **Design in Figma (`1920×1080`):** Use strict **Auto Layout**, locked hex/typography tokens, and minimal `48×48` or `64×64` px button/panel shells for 9-slicing.
2. **Translate & Batch-Upload Icons/Shells:**
   - Read layout via Figma MCP (`get_design_context`) -> map Auto Layout to `UIListLayout`/`UIGridLayout` + `UIPadding` + `UICorner` + `UIStroke` + `UIGradient`.
   - Pass Figma MCP raster URLs directly into **`Roblox_Studio:upload_image`** (`https://www.figma.com/api/mcp/asset/<uuid>`) to batch-receive `rbxassetid://...` IDs in one turn.
3. **Enforce Mobile UI Invariants:**
   - Use strictly `UDim2.fromScale(...)` + `UIAspectRatioConstraint` + `ScreenInsets` safe areas (zero pixel `Offset`).
   - Apply `ScaleType = Enum.ScaleType.Slice` + exact `SliceCenter = Rect.new(x0, y0, x1, y1)` so one 4 KB PNG scales cleanly across every menu.
   - **Ban Full-Screen `CanvasGroup`s:** Every `CanvasGroup` allocates an off-screen raster buffer that blurs or blanks on 2–3 GB mobile devices; use `CanvasGroup` ONLY for compact actively fading/clipping modals or health-bar fill masks.
   - Verify with **`rbx-device-simulator-lua`** + `screen_capture`.

### 5.2 Modular Spatial Audio API with Pooled Emitters (Zero Silent-Emitter CPU Spike)
- **Source & Upload:** Generate SFX via **Paid ElevenLabs** and ambient loops via **Stable Audio**; DAW-trim/normalize and export **mono `.ogg`** (`<= 48 kHz`, `< 7 min`, `< 20 MB`). Upload all audio **`> 6 seconds`** under your **owning Group ID** via `open_cloud_invoke` so Roblox's 6-second privacy rule never blocks live places.
- **Why Strict Emitter Pooling Is Mandatory (`#3928632`, Staff `@ReallyLongArms`):** Every `AudioEmitter × AudioListener` pair runs 3D panning/attenuation math every frame **even when unwired and silent** (5,000 idle emitters caused a 12 ms/frame Sound spike in *No Man's Land*).
- **Production Pooled Spatial SFX Pattern (`--!strict`):**
  ```lua
  --!strict
  -- One shared AudioPlayer feeds a small fixed pool of AudioEmitters via Wire + AudioPitchShifter
  local SoundService = game:GetService("SoundService")
  SoundService.AcousticSimulationEnabled = true

  local function playPooledSfx(
      playerNode: AudioPlayer,
      pitchNode: AudioPitchShifter,
      emitterPool: { AudioEmitter },
      worldPosition: Vector3
  ): ()
      if not playerNode.IsReady then
          return -- Mobile memory-pressure guard: never yield gameplay frames on unloaded audio
      end
      local emitter = table.remove(emitterPool)
      if not emitter then
          return -- Drop excess concurrent SFX cleanly under pool cap
      end

      local anchor = Instance.new("Attachment")
      anchor.WorldPosition = worldPosition
      anchor.Parent = workspace.Terrain

      emitter.AcousticSimulationEnabled = true
      emitter.Parent = anchor

      local wire = Instance.new("Wire")
      wire.SourceInstance = pitchNode
      wire.TargetInstance = emitter
      wire.Parent = emitter

      pitchNode.Pitch = 1 + (math.random() * 0.16 - 0.08) -- ±0.08 pitch variety kills robotic repetition
      playerNode.TimePosition = 0
      playerNode:Play()

      task.delay(math.max(playerNode.TimeLength, 0.25) + 0.1, function()
          wire:Destroy()
          emitter.Parent = nil -- Detached from Workspace so 0 per-frame spatial panning cost!
          anchor:Destroy()
          table.insert(emitterPool, emitter)
      end)
  end
  ```
- Always test audio across `StreamingEnabled` stream-out boundaries (`#3619949`) and keep VFX flipbooks at `Grid4x4` (`512×512`, 10–15 larger particles with `FlipbookStartRandom = true`) synced strictly to `AnimationTrack:GetMarkerReachedSignal("Impact")`.

---

## 6. Post-Import Verification Handoff
Once assets are cataloged and placed, run [Playbook: Autonomous QA Loop](./autonomous-qa-loop.md) (`rbx-scene-analysis` + `rbx-perf-profiling` + Dual-Oracle visual check) to verify zero mobile memory regressions or clipping defects.
