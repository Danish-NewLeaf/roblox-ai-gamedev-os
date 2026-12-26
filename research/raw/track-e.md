# Track E: YouTube Technical Tutorials, RDC Talks & Full-Build Postmortems (2024–2026)

**Research Scope:** Official Roblox Developers Conference (RDC 2024, 2025, 2026) technical sessions, high-signal YouTube solo-dev/agentic build tutorials, 3D/Blender/Animation/UI/VFX pipelines, and forensic deconstruction of the "I Made a Roblox Game Using ONLY AI in 24 Hours" YouTube genre.  
**Data Cutoff / Verification:** December 2026. Every YouTube URL, channel name, and video title below was resolved directly from live search redirects and verified against YouTube's official oEmbed metadata API. Where exact upload dates were not exposed in search snippets, dates are marked transparently rather than estimated.

---

## 1. Executive Discovery Summary & Top 5 Paradigm-Shifting Findings

Between RDC 2024 and December 2026, the Roblox YouTube developer ecosystem underwent a rapid three-stage transformation:
1. **2024 (Assisted Code & Static 3D Preview):** Copy-paste LLM scripting + early Studio Assistant + RDC 2024 announcements of proprietary 3D foundation models.
2. **2025 (Open-Sourced Cube 3D, MCP Emergence & Server Authority Beta):** GDC 2025 open-sourcing of Cube Foundation, RDC 2025 launch of 4D object generation, Roblox Moments, and Server Authority; early Rojo + Cursor workflows on YouTube.
3. **2026 (Agentic Studio, Official MCP + Script Sync Hybrid, SLIM & Anti-Slop Polish):** By RDC 2026 (Sept 10–12, 2026, San Jose), Roblox reported that **over 80% of top experiences use AI tools during creation**. The winning solo-developer workflow on YouTube shifted decisively away from pure "one-prompt vibecoding" toward **hybrid local-sync + live-MCP agentic pipelines paired with deliberate human art direction, Blender cleanup, and game-feel juice**.

### Top 5 Paradigm-Shifting Findings

1. **The Hybrid "Script Sync + Official Studio MCP" Pattern Beats Both Pure-MCP and Pure-Rojo for AI Agents (Late 2026 Breakthrough):**
   - Pure-MCP scripting hits a hard wall on real games: reading and rewriting large Luau modules purely through MCP tool calls burns context tokens rapidly and slows edits.
   - Late-December 2026 technical tutorials (notably *MrWonderHow* and *ScriptedOcean*) establish the new gold-standard stack: **Roblox Studio's official Script Sync** mirrors scripts as local `.luau` files on disk (giving Claude Code, Antigravity, or Cursor native fast file I/O and Git rollback without third-party Rojo boilerplate), while **Roblox Studio's built-in MCP Server** handles spatial DataModel inspection, GUI/world generation, instance mutation, and **automated Playtest → Console Log → Self-Fix loops**.
2. **Roblox's "Agentic Studio", 4D Functional Generation, and `ProceduralModel` Shift AI From Static Props to Interactive Schemas:**
   - Across RDC 2025–2026, Roblox expanded Cube 3D into **4D Generation** (`GenerateModelAsync`), which emits pre-segmented, multi-mesh interactive objects bound to fixed gameplay schemas (e.g., drivable vehicles with independently articulating wheels and doors), alongside early-access editable meshes and in-experience player generation.
   - Paired with **`ProceduralModel`** (parameter-driven `ModuleScript` generators rebuilt live from viewport attributes) and **Studio Assistant Planning Mode** (multi-step editable plans + reusable AI **Skills**), Studio itself now operates as an agentic loop rather than a single-turn autocomplete box.
3. **SLIM + Native Server Authority Eliminate the Two Historic Scaling Ceilings of Solo/AI-Built Games:**
   - **SLIM (Scalable Lightweight Interactive Models)** moves world optimization to Roblox's cloud transcoding pipeline—merging multi-part kitbashed/AI-populated compositions into coherent composite LOD meshes delivered via CDN. Official benchmarks on dense scenes show client DataModel instances dropping from **~160k → ~92k**, triangles plunging from **~20M → ~3.35M** (up to **93% triangle** and **60% memory** reduction), and draw calls falling from **~2,400 → ~1,450**, with 2026 extensions covering NPCs and automatic regeneration when avatar gear changes.
   - **Native Server Authority** (RDC 2025 → RDC 2026 deep dive) provides a workspace-level toggle running humanoid movement and physics authoritatively on the server with **built-in client-side prediction and rollback**—shutting down speed/fly hacks and fixing vehicle/projectile collision desync without custom netcode.
4. **The Discovery Algorithm Explicitly Punishes "24-Hour AI Slop" via the 28-Day Window & First-Play Bounce Rate:**
   - At RDC 2026 (*What Drives Discovery: Understanding the Algorithm*), Roblox detailed its move from a **7-day spike window to a 28-day retention window** for *Recommended For You*.
   - Alongside **QPTR (Qualified Play-Through Rate)** and **Play Days (D1/D7/D28)**, **First Play Bounce Rate** (strictly bucketed at **<60 seconds** vs. **1–3 minutes**) acts as a ruthless filter. Because AI tools flooded the catalog with gray-box clones, naive 24-hour AI games suffer catastrophic <60s bounce rates and flatline at 0 CCU unless creators solve first-minute visual hook, lighting, UI scaling, and core-loop engagement—or funnel external traffic via **Roblox Moments** (one-tap "Join" clips) and **In-Browser Chrome Launching ("Roblox Everywhere")**.
5. **The Real Differentiator Between Failed AI Builds and Profitable Hits Is "Multimodal Critique + Specialized Toolchain Splitting":**
   - Top YouTube postmortems (*Scuppy*, *Retpixra*, *Ben c Studio*, *Brick by Prompt*) converge on a single architectural rule: **never let a coding LLM do 3D modeling, raw art direction, or blind one-shot shipping**.
   - High-performing creators split responsibilities: coding agent (Claude Code / Codex / Antigravity) scoped via `CLAUDE.md` or a shared **Obsidian markdown vault** for state/economy/scripts; dedicated asset pipelines (**ForgeGUI/ForgeMCP**, **Meshy/Tripo/Hunyuan3D → Blender Decimate/Quad Remesher + Cycles Bake → `SurfaceAppearance`**, **Figma → `UIStroke`/`UIGradient`/AutoScale**); and **screenshot-in-the-loop visual critique** to destroy the "monochromatic grey-box" trap.

---

## 2. High-Signal YouTube Channels, RDC Sessions & End-to-End Build Case Studies

### 2.1 Official RDC 2024–2026 Technical Sessions & Engineering Talks

| Year / Date | Session Title | Channel | Verified URL | Core Technical Takeaways |
|---|---|---|---|---|
| RDC 2024 | *Opening Keynote \| RDC 2024* | Roblox | https://www.youtube.com/watch?v=HswlmgnYtAA | Unveiled Roblox's proprietary 3D foundation model roadmap for text-to-3D object and environment generation natively in Studio. |
| RDC 2024 | *Create & Ship Faster with AI and Collaboration \| RDC 2024* | Roblox | https://www.youtube.com/watch?v=XrxUy51NsvI | Practical pre-production workflows combining text-to-3D, material generation, and collaborative Studio iteration. |
| Mar 2025 (GDC) | *Roblox 'Cube' - 3D GenAI Open Sourced at GDC 2025* | Gamefromscratch | https://www.youtube.com/watch?v=MK8CpidsZEU | Breakdown of Roblox open-sourcing **Cube 3D / Cube Foundation** for native mesh generation from text (and multimodal roadmap). |
| RDC 2025 | *Opening Keynote \| RDC 2025* | Roblox | https://www.youtube.com/watch?v=PVlCHE9pc50 | Launched Experience Generation, **4D functional objects**, Studio Assistant MCP upgrades, **Roblox Moments**, and Server Authority roadmap. |
| RDC 2025 | *Building Fun Games with AI \| RDC 2025* | Roblox | https://www.youtube.com/watch?v=3h25HUtBHFk | Practical engineering guidance on integrating generative AI into playable mechanics rather than static set-dressing. |
| RDC 2025 | *Building Competitive Games \| RDC 2025* | Roblox | https://www.youtube.com/watch?v=V7MKrGggOOA | Introduced native **Server Authority** and **Custom Matchmaking** (custom skill signals) to unlock fair competitive genres. |
| RDC 2025 | *The Science of Game Discovery: What Works \| RDC 2025* | Roblox | https://www.youtube.com/watch?v=cUxgt4asjFU | Data-backed breakdown of organic discovery signals, social co-play loops, and short-form clip conversion via Roblox Moments. |
| Late 2025 / 2026 | *SLIM: SCALING USER-GENERATED 3D WORLDS ON ROBLOX* | SIGGRAPH Advances in Real-Time Rendering | https://www.youtube.com/watch?v=6CJJA3LCZbU | Deep architectural talk on **SLIM** cloud composition transcoding, hidden-surface removal, coherent multi-part LOD transitions, CDN delivery, and `SlimTintMode` debugging. |
| RDC 2026 (Oct 2026 upload) | *Opening Keynote \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=3a2RbLOAl4A | Announced **Roblox Everywhere** (in-browser Chrome play with zero install + standalone app packaging), 2D/2.5D orthographic camera support, and platform AI adoption (>80% of top experiences). |
| RDC 2026 (Oct 2026 upload) | *Creator Keynote \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=53dj7AG3foA | Detailed SLIM scaling (up to 93% triangle / 60% memory cut + NPC support), built-in Studio MCP, Procedural Models, and 4D generation expansion. |
| RDC 2026 (Oct 2026 upload) | *Rapid Creation with Agentic Studio \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=KB5iAzy86Fo | Deep dive on Studio's **Agentic Loop**: Assistant **Planning Mode** (editable multi-step action plans), reusable **AI Skills**, automated validation, plus live studio case study from Yuji Higaki (*Fluff Pet Park*). |
| RDC 2026 (Oct 2026 upload) | *Building 3D Worlds with AI \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=QhZpK2hdnjE | Live prompt-to-playable world demo combining multi-part segmented mesh generation, procedural terrain/splines, and material generation inside the build-test-iterate loop. |
| RDC 2026 (Oct 2026 upload) | *Mastering Server Authority to Build Competitive Multiplayer Games \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=9IqNHhYXK0s | Production deep dive on Workspace Server Authority toggle, authoritative humanoids & server-owned projectiles/balls, and native client-side prediction + rollback. |
| RDC 2026 (Oct 2026 upload) | *Going Under the Hood with Mesh and Texture Streaming \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=OToDz3Ghpjo | Engineering guide to dynamic proximity/memory-budget streaming, PBR + SLIM pairing, and preventing OOM crashes on low-end mobile devices. |
| RDC 2026 (Oct 2026 upload) | *What Drives Discovery: Understanding the Algorithm \| RDC 2026* | Roblox | https://www.youtube.com/watch?v=bkRZeTZAvLw | Full transparency on the **28-day retention window**, tiered signals (Primary: QPTR, First Play Bounce Rate <60s vs 1–3m, Play Days, Playtime; Secondary: co-play, sessions, monetization), and the **Small Game Equity Rule** (per-player averages). |
| 2025–2026 | *How Server Authority works on Roblox* & *How Procedural Models work on Roblox* | Roblox Creators | https://www.youtube.com/watch?v=hb14MxhZiOU / https://www.youtube.com/watch?v=gu1iPJmyMgA | Official concise technical explainers covering Server Authority architecture and `ProceduralModel` attribute-driven `ModuleScript` generators. |

---

### 2.2 High-Signal Agentic Coding & MCP/Rojo/Script Sync Creators

#### A. **MrWonderHow** (`@mrwonderhow24`) — Cutting-Edge Official MCP, Script Sync, Antigravity & Claude Skills
MrWonderHow emerged in late 2026 as one of the highest-signal technical channels specifically covering **official Roblox Studio MCP + external agent stacks**:
- **Script Sync + Official MCP Hybrid (*Set Up Claude Code With Roblox Script Sync + MCP (Official Way)*, Dec 21, 2026 — https://m.youtube.com/watch?v=MG82sIbFsdc):** Demonstrates why pure-MCP fails on medium/large codebases (token exhaustion and slow script round-trips). Uses Studio's native **Script Sync** to mirror scripts locally for fast Claude Code filesystem reads/edits, while reserving **Roblox Studio MCP** for world assembly, instance inspection, and automated playtest verification.
- **Google Antigravity + Roblox Studio MCP (*Roblox Studio + Antigravity MCP Setup Tutorial - Build Drag & Drop Inventory GUI* — https://www.youtube.com/watch?v=PfpNeuDU2D4):** Walks through raw JSON MCP server configuration (`robloxstudio-mcp`) inside **Google Antigravity** to drive live Studio sessions—building a working drag-and-drop inventory GUI, item pickup logic, and procedural props end to end.
- **Reusable Claude Skills for Roblox (*How to Create a Claude Skill for Roblox Studio (Build Games Your Way!)*, Dec 24, 2026 — https://m.youtube.com/watch?v=wn6-LK2AE_8):** Packages repeatable Roblox architecture conventions, UI rules, and Studio MCP tool usage into custom Claude Skills so the agent stops drifting across sessions.
- **2D Orthographic Game & Auto-GUI Generation (*How to Make a 2D Game in Roblox Studio with Claude AI (MCP Tutorial)*, Dec 24, 2026 — https://www.youtube.com/watch?v=PKLD5JAer0Q; *Roblox Studio + Claude MCP Setup Tutorial Auto Generate In Game GUI system* — https://www.youtube.com/watch?v=gF75DxFkfJo):** Shows direct spatial/UI control and RDC 2026-era 2D camera/UI mechanics driven through MCP.

#### B. **ScriptedOcean**, **StackdAI**, **TwinPlayz**, **Once Upon a Find**, and **BloxxedDev** — Production IDE & Rojo Workflows
- **ScriptedOcean** (*How to Use Claude Code with Roblox Studio's Script Sync* — https://www.youtube.com/watch?v=Rn24BdhSedE): Deep focus on avoiding MCP token bloat via local Script Sync file mirroring.
- **StackdAI** (*How to Make a Roblox Game With AI Claude Code Full Tutorial*, Dec 10, 2026 — https://www.youtube.com/watch?v=ljxjPBWo71U), **TwinPlayz** (*How To Connect Claude Code To Roblox Studio (Updated)* — https://www.youtube.com/watch?v=ujCTnQSR_KY), and **Once Upon a Find** (*How to Make a Roblox Game With Claude (Roblox Studio MCP)* — https://www.youtube.com/watch?v=oTYtlFOsKS8): Clean step-by-step setup guides covering Studio `Assistant Settings > MCP Servers > Quick Connect`, JSON config export, Git safety nets, and incremental prompting.
- **BloxxedDev** (*How to Make Roblox Games with VSCode & Cursor AI Code Editor | Step-by-Step Tutorial for Beginners* — https://www.youtube.com/watch?v=B5NCPSNDZl4): The classic **Cursor + Rojo (`localhost:3487`) + `luau-lsp` + StyLua/Selene + `.cursorrules`/`CONTEXT.md`** pipeline. Still preferred by traditional software teams needing strict Git branching, CI/CD, Knit/Roact frameworks, and multi-developer source control while keeping Roblox Studio strictly as a visual viewport/assembly tool.

---

### 2.3 Real End-to-End AI Build Postmortems & Case Studies

| Creator / Video | Verified URL | AI Toolchain Used | Game Built & Key Architectural / Production Lessons |
|---|---|---|---|
| **Scuppy** — *I Gave AI 24 Hours to Make a Fun Roblox Game!* | https://www.youtube.com/watch?v=eg43V2LiDEI | Claude Opus 5.5 + **ForgeGUI / ForgeMCP** + Roblox Studio MCP | Turned a deliberately dull premise ("rolling a tire down a mountain") into a playable simulator. Key takeaways: (1) scrapped early AI misinterpretation (it built a racing game); (2) broke out of the grey-box trap at Hour 18 by **feeding screenshots back to Claude** to fix lighting/sky/palette; (3) solved a **fatal publish-freeze bug** caused by runtime procedural model streaming on initialization by pre-packaging assets before publish; (4) transformed a passive "screensaver" into an actual game by adding **steering, nitro boost, offline cash, and a 2× rebirth loop**. |
| **Retpixra** — *I Made a Roblox Game Using ONLY AI* | https://www.youtube.com/watch?v=thE6_kLwemk | **Claude AI + OpenAI Codex** synced via a shared **Obsidian Markdown Vault** + **Blender** + Roblox Studio | Built aquatic simulator *"Swim for Fish"*. Pioneered a **dual-agent + shared Obsidian vault architecture** where Claude and Codex cross-checked tasks, notes, and bugs. Replaced an "AI slop" initial map by injecting explicit Roblox stud/voxel style constraints; used Codex to audit zone pacing and inject rare fish + **Gold/Diamond/Rainbow mutations**; scripted monetization (Double Power, Double Money, VIP tag game passes) after catching an initially blank shop UI. |
| **Sanji Nai-Chien** — *AI Built My Roblox Game in 2 Hours — It Made $1,000 in 7 Days* | https://www.youtube.com/watch?v=fDZ8GX4aGzc | Claude + **Higgsfield AI** + Roblox Studio MCP | Demonstrates rapid end-to-end monetization and external traffic funneling (short-form social distribution + game-pass loops) rather than relying passively on Roblox's overcrowded organic catalog. |
| **djafar1** — *I Built a Roblox Game in 24 Hours Using AI (FREE PROMPTS + MAP)* | https://www.youtube.com/watch?v=_WSQbCCV5xY | AI coding agent + shared prompt pack | Built *"Grow an Army for Animals"* in 24h; illustrates why structured prompt templates and pre-defined map layouts massively outperform open-ended single-sentence prompts. |
| **Ben c Studio** — *Your Roblox Game Looks Like AI Slop. Here's the Fix.* | https://www.youtube.com/watch?v=RUtg5Kw0oIY | Anti-slop visual/art-direction audit | Diagnoses the "first-unfiltered-output" syndrome across Claude/ChatGPT/Assistant builds and prescribes concrete fixes: custom styled lighting/atmosphere, cohesive genre-matched UI, unified color palette, scale/spacing normalization, and intentional **"thumbnail moments"**. |
| **Brick by Prompt** — *Why Your AI Roblox Game Looks Like SLOP (5 Fixes)* | https://www.youtube.com/watch?v=p_kEWP2ZICM | 5-point visual polish checklist | Breaks down repeatable design interventions that separate amateur AI-generated prototypes from studio-grade experiences. |

---

## 3. Visual, Asset, Blender, Animation, UI & VFX Pipelines Demonstrated on YouTube

### 3.1 AI 3D Asset Generation → Blender Cleanup/Retopology → Roblox Studio Import

Raw outputs from **Meshy**, **Tripo**, **Rodin**, **Hunyuan3D**, or early **Cube 3D** routinely ship with 100k–500k+ messy triangles, non-manifold edges, inverted normals, broken pivots, and unaligned UVs that either fail Roblox's 3D Importer or destroy mobile FPS.

**Verified Benchmark & Pipeline Videos:**
- *Tripo vs Meshy vs Hunyuan3D vs Rodin — Best AI 3D Generator?* — **BMF MEDIA** (https://www.youtube.com/watch?v=9XlhEELIJIg)
- *Fix High-Poly AI Models in Blender with Remesh + Texture Bake* — **Shift4cube** (https://www.youtube.com/watch?v=CSSpQBd-mmI)
- *How to PROPERLY use Quad Remesher in Blender - Tutorial* — **Uzair Bukhari** (https://www.youtube.com/watch?v=WhMK1cPKy4o)
- *Import 3D Models with PBR Textures + Tips & Tricks in Under 4 Minutes \| Roblox Studio* — **Templates** (https://www.youtube.com/watch?v=q9zScEsDsIc)
- *Fix Roblox Import Issues by Applying Transforms* — **Corg** (https://www.youtube.com/watch?v=YQBoI7WyE8I)
- *How to FIX Degenerate Triangles in Roblox Dynamic Heads \| Blender Tutorial* — **Shine 愛** (https://www.youtube.com/watch?v=Lqj_wDEkKRY)
- *Roblox Tutorial - Importing model too many triangles* — **Cookie Tech** (https://www.youtube.com/watch?v=bzPcVynicmI)
- *How to Generate Seamless PBR Textures with AI in Seconds \| Meshy tutorial* — **MeshyAI** (https://www.youtube.com/watch?v=nnwEc0JwNFE)
- *How to download Meshy & Tripo models \| import into Roblox, Godot, Unity* — **PolyDown** (https://www.youtube.com/watch?v=rVYzmSBZJ_w)

**The Repeatable 6-Step YouTube Production Pipeline:**
1. **Generate & Export:** Generate from text or clean reference image (T-pose/A-pose for characters/pets) in Meshy, Tripo, Rodin, or Hunyuan3D; export `.glb` or `.obj` with Base Color, Normal, and Roughness maps.
2. **Scale, Origin & Transforms in Blender:** Import `.glb`, scale to Roblox stud proportions, place object origin cleanly at base center (for floor placement), and run **`Ctrl + A` → Apply All Transforms (Location, Rotation, Scale)** *before* UV unwrapping—preventing giant/microscopic imports and stretched UVs.
3. **Normals & Geometry Hygiene:** Enable Viewport Overlay → **Face Orientation** (blue = outside, red = flipped); run `Edit Mode → A → Shift + N` (**Recalculate Outside**) to eliminate invisible single-sided faces in Roblox. **Never** use a Solidify modifier as a lazy normals fix (it doubles triangle count). Strip degenerate triangles before uploading dynamic heads/accessories.
4. **Retopology (Decimate vs. Quad Remesher):**
   - *Static props (fast/free):* Duplicate original as `High`, apply Blender's **Decimate Modifier** (ratio `0.1–0.2`) onto `Low` targeting **<4,000–10,000 triangles** for props (strictly under Roblox's 20k per-mesh comfort ceiling for mobile).
   - *Deforming characters/pets:* Use **Quad Remesher** to produce clean edge loops around joints before rigging to R15 / `Motor6D` bone hierarchies.
5. **High-to-Low PBR Texture Baking (Cycles):** On `Low`, run `U → Smart UV Project`, create an unconnected `2048×2048` Image Texture node in Shader Editor, switch Render Engine to **Cycles**, enable **Selected to Active** (select `High`, Shift-click `Low`), tune **Ray Distance**, and bake **Diffuse (Color), Normal, and Roughness** maps externally as PNGs.
6. **Roblox Studio Import & `SurfaceAppearance`:** Export `Low` as `.fbx` (`Selected Objects` checked) → import via Studio **3D Importer** → attach a child **`SurfaceAppearance`** inside the `MeshPart` and wire `ColorMap`, `NormalMap`, `RoughnessMap`, and `MetalnessMap`. Set **`CollisionFidelity`** intentionally: `Box` or `Hull` for decorative/background props, reserving `PreciseConvexDecomposition` strictly for complex interactable geometry.

---

### 3.2 AI Animation, Video-to-Animation & Mocap → Roblox R15 / Animation Graph

**Verified Tutorials:**
- *How I Make Roblox Animations With AI (3 Ways)* — **Scarlet** (https://www.youtube.com/watch?v=C2sVpnCIK74)
- *Roblox Tutorial: Animate in Minutes with AI Motion Capture! \| By DeepMotion* — **DeepMotion** (https://www.youtube.com/watch?v=cIYo5I5kf_s)
- *Cascadeur to Roblox \| Rigging and Exporting the R15 Character* — **Cascadeur** (https://www.youtube.com/watch?v=WQRzvZGmJjo) & *How to Animate a Roblox Character in Cascadeur?* (https://www.youtube.com/watch?v=LFaIsUNdJu8)
- *Easy High-Quality Animation in Blender with Rokoko & Cascadeur (Step-by-Step Tutorial)* — **Animatable** (https://www.youtube.com/watch?v=S-6OTxPDOO0)
- *How to Create Blender Animations for Roblox (Full Guide)* — **MikoLikesHat** (https://www.youtube.com/watch?v=_IzF5ybL_RQ)

**Three Proven Pipelines:**
1. **Direct Video-to-R15 (Fastest for Emotes/Dances):** Capture clean 1080p/60fps full-body video (feet always visible, even lighting, static camera) → process through **DeepMotion Animate 3D** or **Uthana** using their native **Roblox R15 skeleton target** → export 30fps Roblox-formatted `.fbx` → import onto a default R15 rig via Studio's Animation/Avatar Importer → clean foot-sliding and jitter in **Animation Editor**.
2. **Physics-Cleaned Combat/Action Pipeline (Highest Quality):** Capture base motion via **Rokoko Video** or **FreeMoCap** (or pull **Mixamo** base clips, as shown by *Scarlet*) → import into **Cascadeur** to run **AutoPosing** and **AutoPhysics** (eliminating floaty AI mocap weight and restoring ballistic momentum/anticipation) → retarget onto R15 in Cascadeur/Blender → export to Roblox Studio via Blender-to-Roblox rig plugins.
3. **Runtime Blending via Roblox Animation Graph Editor (Studio Beta):** Rather than writing brittle Luau state-machine spaghetti to cross-fade idle/walk/sprint/attack clips, creators wire imported R15 clips into Roblox's node-based **Animation Graph Editor** for smooth visual blend trees and state transitions.

---

### 3.3 AI UI/HUD & Icons (Ideogram/Midjourney → Figma → Roblox Responsive UI)

**Verified Tutorials:**
- *How to Make PROFESSIONAL Roblox UI With AI* — **slinkygood** (https://www.youtube.com/watch?v=WWDQa8J4WpM)
- *How to Make Roblox UI With AI (Menus That Fit Every Screen)* — **Rbizzy** (https://www.youtube.com/watch?v=IKQDzOjtgAQ)
- *The Ultimate Beginner's Guide to Roblox GUI* — **Kek** (https://www.youtube.com/watch?v=lmNWskz9cEI)
- *UIGradient - Roblox Tutorial* — **AlvinBlox** (https://www.youtube.com/watch?v=ZnVgddR7xjc)

**Concrete Pipeline & Settings:**
- **Tool Split:** Use **Ideogram** for clean vector-style icons, badges, and text-bearing UI concepts (far cleaner edges/typography than generic photo models); use **Midjourney** for painterly/fantasy backgrounds and thumbnails. Always prompt isolated assets on a solid background (`flat vector icon, game UI asset, isolated on solid background, cartoony style, high contrast, glossy finish`) and run background removal to transparent PNG.
- **Figma Layout Before Studio:** Design screens on a 16:9 `1920×1080` Figma artboard for consistent padding, typography hierarchy, and palette cohesion, then export sliced PNG assets rather than relying solely on auto-generated Studio frames.
- **Native Studio Depth (`UIStroke` + `UIGradient`):** Eliminate "flat AI box UI" by adding **`UIStroke`** (darker-hue outline or crisp white/black border) and **`UIGradient`** (`Rotation = 90`, vibrant top → slightly darker/desaturated bottom) to every primary frame and button.
- **Zero-Break Cross-Device Scaling:** Never leave AI-generated UI in pixel `Offset`. Run the **AutoScale Lite** plugin (`Unit Conversion → Scale`) on root GUI trees and attach **`UIAspectRatioConstraint`** to every square button, circular badge, and icon container so mobile, tablet, and ultrawide layouts never stretch or overlap.

---

### 3.4 Lighting, Atmosphere & VFX "Juice" (Turning Flat Prototypes Into Polished Hits)

**Verified Tutorials:**
- *Make Your Roblox Game Look 10x Better With Lighting* — **Develuper** (https://www.youtube.com/watch?v=vkEXLmRAQgs)
- *How I Do Lighting & Atmosphere in Roblox* — **RingWorld Studio** (https://www.youtube.com/watch?v=UlvSrWHESwA)
- *How to ACTUALLY Use VFX in Roblox* — **Develuper** (https://www.youtube.com/watch?v=TkNZETIu0CM)
- *I FINALLY figured out how to do VFX in ROBLOX [Tutorial]* — **DatBoiEle** (https://www.youtube.com/watch?v=JUZFYim0eew)

**Repeatable Polish Recipe:**
1. **Lighting Stack:** Switch `Lighting.Technology` to **`Future`** for pixel-accurate dynamic shadows from VFX lights/beams. Add **`Atmosphere`** (tuned `Density`, `Haze`, genre-matched `Color`/`Decay`), **`BloomEffect`** (`Intensity ≈ 0.5–1.2`, `Threshold ≈ 1–2` so neon/VFX bleed light naturally), **`SunRaysEffect`**, and a baseline **`ColorCorrectionEffect`** (`Contrast ≈ 0.1–0.3`, tuned `Saturation`).
2. **Frame-Exact Event Sync:** Never time VFX, SFX, or hitboxes with arbitrary `task.wait()` delays. Bind them to **`AnimationTrack:GetMarkerReachedSignal("Impact")`** so animation contact, particle burst, audio, and screen feedback fire on the exact same rendered frame.
3. **3-Layer VFX Composition:**
   - *Anticipation (0.1s pre-hit):* Inward-pulling focus particles directing the player's eye.
   - *Impact Burst:* Layered **flipbook sprite-sheet particles** + physical `MeshPart` debris/shards + short-lived fading `PointLight` + `Beam` trails.
   - *Impact Frames:* 1–3 frame `ColorCorrectionEffect` flash (`0.05s` spike to `Brightness = 0.5–1` or `Contrast = 2–3` with `Saturation = -1`).
4. **Hitstop (Weight):** On impact marker, call `AnimTrack:AdjustSpeed(0)` on both attacker and target plus pause active attack emitters/tweens for **2–5 frames (`0.04s–0.08s`)**, then resume.
5. **Non-Drifting Camera Screen Shake:** Apply shake strictly as a **rotational CFrame offset** (not jarring positional jumps) with **distance falloff** fading to zero across `150–350 studs`, clearing cleanly back to exact target CFrame on completion so camera angle never permanently drifts.

---

## 4. Repeating On-Camera Failure Modes of Naive AI Roblox Builds (and Concrete Fixes)

Deconstructing the *"I Made a Roblox Game Using ONLY AI in 24 Hours"* genre (*Scuppy*, *Retpixra*, *djafar1*, *Dumble*, *Sanji Nai-Chien*) alongside anti-slop audits (*Ben c Studio*, *Brick by Prompt*) reveals **8 repeating failure modes** caught directly on camera—and the exact human/agentic interventions that fix them:

| # | Repeating On-Camera Failure Mode | Concrete Symptom Seen in Videos | Proven Intervention / Engineering Fix |
|---|---|---|---|
| **1** | **Broken Physics, Unanchored Parts & Floor Clipping** | Moving props/tires tip over and sink cleanly through the baseplate (*Scuppy*); characters launch off-map or obbies become mathematically unjumpable. | Enforce explicit `Anchored` vs. `CanCollide` + `CollisionFidelity` contracts in `CLAUDE.md`; validate obstacle spacing mathematically; enable Roblox **Server Authority** for authoritative physics & anti-exploit movement rather than fragile client-side hacks. |
| **2** | **The "Monochromatic Grey-Box" Trap** | AI builds functional logic on dreary gray rocks/gray snow/default plastic lighting for hours (*Scuppy* Hour 18; *Ben c Studio*), destroying first-60s QPTR and bounce rate. | Run a **screenshot-in-the-loop visual critique** (feed live Studio screenshots back into the multimodal model), enforce a locked color palette + Roblox stud/voxel style rules (*Retpixra*), and apply the `Future` Lighting + `Atmosphere` + `Bloom` + `ColorCorrection` preset immediately after core mechanics work. |
| **3** | **Client/Server Desync & Broken Data Persistence** | 20–30+ silent prompt retries required just to keep `leaderstats`/DataStores from wiping data, duplicating rewards, or desyncing UI from server state; blank shop passes (*Retpixra*). | Pre-specify server-authoritative architecture, RemoteEvent boundaries, and battle-tested persistence modules (e.g., `ProfileService`) in a master architecture doc (`CLAUDE.md` or shared Obsidian vault) *before* writing gameplay code. Never ask for an entire game in one prompt; build atomic systems incrementally with Git commits after each green playtest. |
| **4** | **Publishing Freeze / Runtime Asset Streaming Violations** | *Scuppy*'s build hung permanently on the Roblox publish screen because AI scripts attempted to generate/stream procedural models live at initialization in a way blocked by Roblox publishing checks. | Audit initialization scripts to pre-load, bake, and package static/procedural assets cleanly before publishing; run an early publish smoke test halfway through the build rather than at Hour 23. |
| **5** | **UI Scaling Collapse Across Devices** | AI-generated HUDs look acceptable in a single desktop Studio pane, then overlap, clip off-screen, or become unclickable on mobile/tablet ratios. | Mandate `Scale`-only layouts (zero hardcoded pixel `Offset`), run **AutoScale Lite** (`Unit Conversion → Scale`), attach `UIAspectRatioConstraint` to icons/buttons, and test inside Studio's Device Emulator (phone + tablet) during every verification loop. |
| **6** | **Primitive "Block Art" & Unsolicited Hallucinations** | Coding LLMs asked to build 3D art output awkward stacked `Part` primitives or hallucinate bizarre unrequested objects (e.g., random camels on a snowy cliff in *Scuppy*'s video) with broken pivot points and oversized bounding boxes. | **Split the toolchain:** never ask Claude/Codex to hand-model complex 3D assets in Luau. Route 3D props/icons/audio to dedicated pipelines (**ForgeGUI/ForgeMCP**, **Cube 3D/4D**, or **Meshy/Tripo → Blender → Studio**), and enforce a strict style guide + normalized stud bounding boxes. |
| **7** | **Zero Game Feel ("Passive Screensaver" Loop)** | Early AI builds technically "work" yet have zero agency or tactile feedback—e.g., *Scuppy*'s tire originally just rolled downhill passively while the player watched, and *Retpixra*'s early zones lacked rare progression hooks. | Inject active agency + progression + juice: add active controls/risk-reward (steering, nitro boost), progression sinks (offline earnings, **2× rebirth loops**, **Gold/Diamond/Rainbow rare mutations**, clear Game Pass perks), and layered audio + `KeyframeMarker`-synced VFX/hitstop/screen shake. |
| **8** | **Post-Launch "0 CCU" Discovery Collapse** | Even finished 24-hour AI games sit at zero concurrent players because Roblox's catalog is flooded and the **28-day / First Play Bounce Rate (<60s)** algorithm buries shallow games. | Design deliberate **"thumbnail moments"** for high QPTR (*Ben c Studio*), ruthlessly polish the first 60 seconds to crush bounce rate, integrate **Roblox Moments** clips (one-tap Join), and pair launch with external short-form funnels (TikTok/YouTube Shorts + zero-install **Chrome Web Launch** links). |

---

## 5. Verified Source Table & Top 3 YouTube URLs for Step 3 Live Browser Inspection

### 5.1 Complete Verified Source Table (59 Verified URLs: 51 YouTube Videos + 8 Official Roblox Engineering Docs/Announcements)

#### Official RDC & Roblox Engineering YouTube Videos (16)
| # | Channel | Verified Video Title | Date / Event | Verified URL |
|---|---|---|---|---|
| 1 | Roblox | Opening Keynote \| RDC 2024 | RDC 2024 | https://www.youtube.com/watch?v=HswlmgnYtAA |
| 2 | Roblox | Create & Ship Faster with AI and Collaboration \| RDC 2024 | RDC 2024 | https://www.youtube.com/watch?v=XrxUy51NsvI |
| 3 | Roblox | Opening Keynote \| RDC 2025 | RDC 2025 | https://www.youtube.com/watch?v=PVlCHE9pc50 |
| 4 | Roblox | Building Fun Games with AI \| RDC 2025 | RDC 2025 | https://www.youtube.com/watch?v=3h25HUtBHFk |
| 5 | Roblox | Building Competitive Games \| RDC 2025 | RDC 2025 | https://www.youtube.com/watch?v=V7MKrGggOOA |
| 6 | Roblox | The Science of Game Discovery: What Works \| RDC 2025 | RDC 2025 | https://www.youtube.com/watch?v=cUxgt4asjFU |
| 7 | Roblox | Opening Keynote \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=3a2RbLOAl4A |
| 8 | Roblox | Creator Keynote \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=53dj7AG3foA |
| 9 | Roblox | Rapid Creation with Agentic Studio \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=KB5iAzy86Fo |
| 10 | Roblox | Building 3D Worlds with AI \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=QhZpK2hdnjE |
| 11 | Roblox | Mastering Server Authority to Build Competitive Multiplayer Games \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=9IqNHhYXK0s |
| 12 | Roblox | Going Under the Hood with Mesh and Texture Streaming \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=OToDz3Ghpjo |
| 13 | Roblox | What Drives Discovery: Understanding the Algorithm \| RDC 2026 | Oct 2026 (RDC 2026) | https://www.youtube.com/watch?v=bkRZeTZAvLw |
| 14 | Roblox Creators | How Server Authority works on Roblox | 2025–2026 | https://www.youtube.com/watch?v=hb14MxhZiOU |
| 15 | Roblox Creators | How Procedural Models work on Roblox | 2025–2026 | https://www.youtube.com/watch?v=gu1iPJmyMgA |
| 16 | SIGGRAPH Advances in Real-Time Rendering | SLIM: SCALING USER-GENERATED 3D WORLDS ON ROBLOX | 2025–2026 | https://www.youtube.com/watch?v=6CJJA3LCZbU |

#### High-Signal Creator Tutorials, MCP/Agent Builds & Postmortems (15 Core + Additional Pipeline References)
| # | Channel | Verified Video Title | Date (where verified) | Verified URL |
|---|---|---|---|---|
| 17 | MrWonderHow | Set Up Claude Code With Roblox Script Sync + MCP (Official Way) | Dec 21, 2026 | https://m.youtube.com/watch?v=MG82sIbFsdc |
| 18 | MrWonderHow | Roblox Studio + Antigravity MCP Setup Tutorial - Build Drag & Drop Inventory GUI | 2026 | https://www.youtube.com/watch?v=PfpNeuDU2D4 |
| 19 | MrWonderHow | How to Create a Claude Skill for Roblox Studio (Build Games Your Way!) | Dec 24, 2026 | https://m.youtube.com/watch?v=wn6-LK2AE_8 |
| 20 | MrWonderHow | How to Make a 2D Game in Roblox Studio with Claude AI (MCP Tutorial) | Dec 24, 2026 | https://www.youtube.com/watch?v=PKLD5JAer0Q |
| 21 | ScriptedOcean | How to Use Claude Code with Roblox Studio’s Script Sync | 2026 | https://www.youtube.com/watch?v=Rn24BdhSedE |
| 22 | StackdAI | How to Make a Roblox Game With AI Claude Code Full Tutorial | Dec 10, 2026 | https://www.youtube.com/watch?v=ljxjPBWo71U |
| 23 | BloxxedDev | How to Make Roblox Games with VSCode & Cursor AI Code Editor \| Step-by-Step Tutorial for Beginners | 2025–2026 | https://www.youtube.com/watch?v=B5NCPSNDZl4 |
| 24 | Scuppy | I Gave AI 24 Hours to Make a Fun Roblox Game! | 2026 | https://www.youtube.com/watch?v=eg43V2LiDEI |
| 25 | Retpixra | I Made a Roblox Game Using ONLY AI | 2026 | https://www.youtube.com/watch?v=thE6_kLwemk |
| 26 | Sanji Nai-Chien | AI Built My Roblox Game in 2 Hours — It Made $1,000 in 7 Days | 2026 | https://www.youtube.com/watch?v=fDZ8GX4aGzc |
| 27 | Ben c Studio | Your Roblox Game Looks Like AI Slop. Here's the Fix. | 2026 | https://www.youtube.com/watch?v=RUtg5Kw0oIY |
| 28 | Brick by Prompt | Why Your AI Roblox Game Looks Like SLOP (5 Fixes) | 2026 | https://www.youtube.com/watch?v=p_kEWP2ZICM |
| 29 | Shift4cube | Fix High-Poly AI Models in Blender with Remesh + Texture Bake | 2025–2026 | https://www.youtube.com/watch?v=CSSpQBd-mmI |
| 30 | Scarlet | How I Make Roblox Animations With AI (3 Ways) | 2025–2026 | https://www.youtube.com/watch?v=C2sVpnCIK74 |
| 31 | Develuper | Make Your Roblox Game Look 10x Better With Lighting | 2024–2026 | https://www.youtube.com/watch?v=vkEXLmRAQgs |

*Additional Verified Pipeline Videos Cited in Section 3:*
- **Gamefromscratch** (*Roblox 'Cube' - 3D GenAI Open Sourced at GDC 2025*): https://www.youtube.com/watch?v=MK8CpidsZEU
- **BMF MEDIA** (*Tripo vs Meshy vs Hunyuan3D vs Rodin — Best AI 3D Generator?*): https://www.youtube.com/watch?v=9XlhEELIJIg
- **Uzair Bukhari** (*How to PROPERLY use Quad Remesher in Blender - Tutorial*): https://www.youtube.com/watch?v=WhMK1cPKy4o
- **Templates** (*Import 3D Models with PBR Textures + Tips & Tricks in Under 4 Minutes \| Roblox Studio*): https://www.youtube.com/watch?v=q9zScEsDsIc
- **Corg** (*Fix Roblox Import Issues by Applying Transforms*): https://www.youtube.com/watch?v=YQBoI7WyE8I
- **Shine 愛** (*How to FIX Degenerate Triangles in Roblox Dynamic Heads \| Blender Tutorial*): https://www.youtube.com/watch?v=Lqj_wDEkKRY
- **DeepMotion** (*Roblox Tutorial: Animate in Minutes with AI Motion Capture!*): https://www.youtube.com/watch?v=cIYo5I5kf_s
- **Cascadeur** (*Cascadeur to Roblox \| Rigging and Exporting the R15 Character*): https://www.youtube.com/watch?v=WQRzvZGmJjo
- **Animatable** (*Easy High-Quality Animation in Blender with Rokoko & Cascadeur*): https://www.youtube.com/watch?v=S-6OTxPDOO0
- **MikoLikesHat** (*How to Create Blender Animations for Roblox (Full Guide)*): https://www.youtube.com/watch?v=_IzF5ybL_RQ
- **slinkygood** (*How to Make PROFESSIONAL Roblox UI With AI*): https://www.youtube.com/watch?v=WWDQa8J4WpM
- **Rbizzy** (*How to Make Roblox UI With AI (Menus That Fit Every Screen)*): https://www.youtube.com/watch?v=IKQDzOjtgAQ
- **Kek** (*The Ultimate Beginner’s Guide to Roblox GUI*): https://www.youtube.com/watch?v=lmNWskz9cEI
- **AlvinBlox** (*UIGradient - Roblox Tutorial*): https://www.youtube.com/watch?v=ZnVgddR7xjc
- **Develuper** (*How to ACTUALLY Use VFX in Roblox*): https://www.youtube.com/watch?v=TkNZETIu0CM
- **RingWorld Studio** (*How I Do Lighting & Atmosphere in Roblox*): https://www.youtube.com/watch?v=UlvSrWHESwA
- **DatBoiEle** (*I FINALLY figured out how to do VFX in ROBLOX [Tutorial]*): https://www.youtube.com/watch?v=JUZFYim0eew
- **TwinPlayz** (*How To Connect Claude Code To Roblox Studio (Updated)*): https://www.youtube.com/watch?v=ujCTnQSR_KY
- **djafar1** (*I Built a Roblox Game in 24 Hours Using AI (FREE PROMPTS + MAP)*): https://www.youtube.com/watch?v=_WSQbCCV5xY
- **Dumble** (*Can AI Make A VIRAL Roblox Game In 24 Hours?*): https://www.youtube.com/watch?v=-69XjgAiHGw

#### Official Roblox Engineering Announcements & Docs Corroborating RDC Videos (7)
| # | Publisher | Document / Announcement | Verified URL |
|---|---|---|---|
| 32 | Roblox Newsroom | Introducing Roblox Cube (Mar 2025) | https://about.roblox.com/newsroom/2025/03/introducing-roblox-cube |
| 33 | Roblox Newsroom | Roblox RDC 2025 Announcements (Sep 2025) | https://about.roblox.com/newsroom/2025/09/roblox-rdc-2025 |
| 34 | Roblox Newsroom | Introducing Roblox SLIM: Scalable Lightweight Interactive Models (Dec 2025) | https://about.roblox.com/newsroom/2025/12/introducing-roblox-slim-scalable-lightweight-interactive-models |
| 35 | Roblox Newsroom | Roblox Studio Going Agentic (Apr 2026) | https://about.roblox.com/newsroom/2026/04/roblox-studio-going-agentic |
| 36 | Roblox Newsroom | Optimizing Discovery so Great Games Reach Millions (Jun 2026) | https://about.roblox.com/newsroom/2026/06/optimizing-discovery-great-games-reach-millions-players-roblox |
| 37 | Roblox Newsroom | RDC 2026: The World Needs More Play (Sep 2026) | https://about.roblox.com/newsroom/2026/09/rdc-2026-the-world-needs-more-play |
| 38 | Roblox Creator Docs | Official Roblox Studio MCP Server Documentation & SLIM Streaming Docs | https://create.roblox.com/docs/studio/mcp / https://create.roblox.com/docs/workspace/streaming/slim |

---

### 5.2 Top 3 High-Value YouTube Video URLs Recommended for Live Browser Inspection (Step 3)

1. **`https://www.youtube.com/watch?v=KB5iAzy86Fo`** — ***Rapid Creation with Agentic Studio | RDC 2026*** (`Roblox`, Oct 2026)
   - **Why inspect live:** Official engineering session covering Studio's **Agentic Loop, Planning Mode, AI Skills, automated playtest/validation workflows**, and Yuji Higaki's (*Fluff Pet Park*) production walkthrough. Reading the exact transcript, chapter timestamps, and live Studio UI screenshots will confirm the exact built-in Studio capabilities and constraints we should align our pipeline with.
2. **`https://www.youtube.com/watch?v=MG82sIbFsdc`** — ***Set Up Claude Code With Roblox Script Sync + MCP (Official Way)*** (`MrWonderHow`, Dec 21, 2026) *(Companion option: `https://www.youtube.com/watch?v=PfpNeuDU2D4` for Google Antigravity + Roblox Studio MCP)*
   - **Why inspect live:** Late-December 2026 walkthrough of the **hybrid Script Sync + official Studio MCP architecture**—the single highest-leverage workflow pattern discovered in Track E for eliminating MCP token burn on large scripts while keeping live DataModel inspection and playtest control. Inspecting the video transcript/description yields exact Studio toggle paths, JSON config syntax, and sync gotchas.
3. **`https://www.youtube.com/watch?v=RUtg5Kw0oIY`** — ***Your Roblox Game Looks Like AI Slop. Here's the Fix.*** (`Ben c Studio`, 2026) *(Backup/companion: `https://www.youtube.com/watch?v=eg43V2LiDEI` — Scuppy's 24-hour AI game build postmortem)*
   - **Why inspect live:** Visual before-and-after breakdown of the exact lighting, UI hierarchy, asset spacing, and "thumbnail moment" fixes that separate 0-CCU AI slop from high-QPTR, low-bounce hits—visual details that cannot be fully extracted from text search summaries alone.
