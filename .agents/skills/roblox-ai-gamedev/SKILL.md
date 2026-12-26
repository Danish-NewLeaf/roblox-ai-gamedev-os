---
name: roblox-ai-gamedev
description: >-
  AI-native Roblox game development router and living engineering playbook (2026).
  Use when designing, coding, optimizing, generating 3D/4D/audio/animation/UI assets,
  setting up Studio MCP/Rojo/Script Sync/Headless CI, debugging Server Authority or
  performance, adding runtime AI NPCs, migrating for Feb 2027 engine cutoffs, or
  optimizing discovery/monetization for Roblox games.
---

# AI-Native Roblox Game Development Router (Living Studio OS)

This skill is a **thin progressive-disclosure router** backed by the living Knowledge Base at this repository's root. Never bulk-load all KB files—read **at most 1–2 KB files + 1 playbook per turn** after checking live Studio ground truth.

## 1. Five Ironclad Operating Laws
1. **Live Studio Ground Truth First:** Before answering engine API questions or mutating a place, call `Roblox_Studio:list_roblox_studios`, `get_best_practices`, and matching native `get_roblox_skill(...)` guides. Never trust stale training memory.
2. **Dependency-Targeted Read-First (`+9.8pp` to `+17.8pp` on `OpenGameEval`):** Inspect exact target instances (`search_game_tree`, `inspect_instance`) and reference scripts (`script_grep`, `script_read` scoped to `ServerScriptService`/`ReplicatedStorage`/`StarterPlayer`—never dump CoreScripts) BEFORE any mutation.
3. **Single-Writer Sync Law:** Disk (Git + **Rojo** or **Script Sync**) owns 100% of `.luau`/`.blink`/`.zap` edits. **NEVER** mutate disk-synced scripts via Studio MCP `multi_edit` (unless Studio-first `Azul` is sole writer). Never attach >1 write-enabled agent to one place/Team Create session.
4. **Hard Mobile & Anti-Slop Budget:** Ban raw 4K `generate_texture(Quality)` (`~89.5 MB` VRAM/asset), `PreciseConvexDecomposition` on AI props, pixel `Offset` UI, and full-screen `CanvasGroup`s. Keep clutter `<=1k`, props `<=4k` (`256–512px`), hero `<=15k` (`1024px` max), **OpenGL `+Y up`** normals, `MeshId` instancing.
5. **DevEx Account & License Firewall:** NEVER run experimental `generate_mesh`/`generate_texture`/`store_image` on a primary DevEx/Group-owner account (permanent termination trap via hidden auto-uploads). Zero free-tier commercial AI assets; zero obfuscated MCP plugins.

## 2. Live `Roblox_Studio` MCP First-Contact Protocol
- **Open/local place task:** `list_roblox_studios` -> `get_studio_state` -> scoped `search_game_tree` / `script_grep` / `inspect_instance` -> `/plan` -> edit -> verify.
- **Engine API / deprecation question:** `get_best_practices(area=...)` first -> then read `kb/01` for production bugs & tuning caveats official docs omit.
- **Native Roblox skill match:** Always delegate directly to `get_roblox_skill("<name>")` instead of duplicating official tutorials:
  - *Engine & Debug:* `rbx-server-authority`, `rbx-unit-test`, `rbx-debug`, `rbx-docs-search`
  - *QA & Perf:* `rbx-perf-profiling`, `rbx-scene-analysis`, `rbx-network-simulator`, `rbx-device-simulator-lua`
  - *Assets & Anim:* `rbx-import-asset`, `rbx-generate-animation`, `rbx-ugc-validation`
  - *Cloud & LiveOps:* `rbx-open-cloud-usage`, `rbx-permissions`, `rbx-configs-experimentation`, `rbx-instrument-analytics`
  - *Authoring:* `rbx-plugins`, `rbx-create-skill`

## 3. Progressive-Disclosure Intent Routing Table
Resolve paths relative to this repository root (or your local clone of the Roblox AI Research vault):

| User Intent / Task | Live MCP First | Load Primary KB (1 File) | Playbook (When Executing) |
| :--- | :--- | :--- | :--- |
| Paradigm shifts, mental models, "how should AI build Roblox games?" | — | `ENLIGHTENMENT.md` | — |
| Tech choices (`ADOPT`/`HOLD`), 2026 APIs, Server Authority limits, engine bugs | `get_best_practices` | `kb/01-engine-2026-radar-and-paradigms.md` + `radar/tech-radar.md` | `playbooks/feb-2027-migration-audit.md` |
| Studio MCP, Headless MCP, Rojo vs Script Sync vs Azul, AST tokens, OTA fixes | `list_roblox_studios` | `kb/02-agentic-coding-mcp-and-sync.md` | `playbooks/solo-mvp-sprint.md` |
| Architecture, Luau exoskeleton, Blink/Zap, Jecs, Vide/Charm, DataStores, security | `search_game_tree` | `kb/03-luau-architecture-exoskeleton.md` | `playbooks/solo-mvp-sprint.md` |
| `ProceduralModel`, Cube 4D, Meshy/Tripo, Blender MCP cleanup/bake, `EditableMesh`, `SLIM`, World Models | `inspect_instance` | `kb/04-generative-3d-4d-and-blender-pipeline.md` | `playbooks/asset-factory-pipeline.md` |
| R15 rigging, `AnimationConstraint`, mocap/Cascadeur, `AnimationGraph`, Audio API, Figma MCP UI, Lighting/VFX | `screen_capture` | `kb/05-animation-audio-ui-vfx-polish.md` | `playbooks/asset-factory-pipeline.md` |
| In-game AI NPCs, `TextGenerator`, 50k CCU cost, `HttpService` batching, `Roblox Guard 1.0`, bans | `get_permissions` | `kb/06-runtime-ai-economics-and-safety.md` | — |
| Autonomous QA, `rbx-headless` chaos CI, `Chrrxs` multi-peer, Dual-Oracle VLM, Open Cloud LiveOps | `start_stop_play` | `kb/07-autonomous-qa-testing-and-liveops.md` | `playbooks/autonomous-qa-loop.md` |
| 28-day discovery, `<20s` onboarding, AI thumbnails, Moments, TikTok seeding, DevEx, tool/genre matrices | — | `kb/08-anti-slop-growth-monetization-and-matrices.md` | — |
| Update / refresh this Knowledge Base with latest Roblox & AI tech | `get_best_practices` | `radar/tech-radar.md` | `playbooks/live-refresh-protocol.md` |

## 4. Always-In-Context Kill-List & Trap Guardrails (Turn-1 Safety)
1. **Feb 18, 2027 Cutoff:** Zero `Motor6D` `C0`/`C1` or `IsA("Motor6D")` on R15; use `AnimationConstraint` + `ImprovedAnimationConstraint` (never pair `UseFixedSimulation=true` with per-frame `Transform` writes until `#5011479` is fixed).
2. **Jan–Feb 2027 Asset Versioning:** Bare `rbxassetid://` freezes at v1; use `&version=N` (`Content.FromUri`) or `AssetService:GetLatestVersionUriAsync()`. Use `GenerateModelAsync` (never deprecated `GenerateMeshAsync`).
3. **Server Authority Gotchas:** Greenfield R15 only; tune `ReplicationFrequency`/`ReplicationThroughput` (60Hz = 4× bandwidth); **server-clamp all `InputAction` vectors** (`ClampMagnitudeToOne` is client-only!); static `<50`-char predicted attributes only.
4. **Open Cloud Gotchas:** Upload textures/UI as `"assetType": "Image"` (NEVER `"Decal"`); batch Open Cloud Luau Execution into **1 task/commit** (undocumented `~30 tasks/hr` owner-wide cap); use Thumbnail Personalization **`update`**, NEVER `create` (wipes A/B stats).
5. **Solver & Serialization Traps:** Put `--!nocheck` atop massive static data/localization tables (prevents 14 GB RAM Studio crash); `EditableMesh` & `FragmentAsync` do NOT serialize across publishes (regenerate client-side).
6. **Audio & UI Traps:** Strictly pool/destroy `AudioEmitter`s (5k idle = 12ms/frame); upload `>6s` audio to owning Group ID; guard `AudioPlayer.IsReady`; start gameplay ONLY on `Player.Presence == Enum.PlayerPresence.Connected` (pre-roll ads).
7. **Runtime AI Traps:** Never use `Llama Guard 3` (3.5% F1 on Roblox policy)—use native `TextGenerator` (defensive `pcall` JSON parse) or **`Roblox Guard 1.0`** (79.6% F1); check `player.Parent == Players` before `TextService:FilterStringAsync()` + `>20% '#'` killswitch; avoid Extended Interactions (17+ Restricted) and custom unbounded chat (`⏱️⏱️⏱️`).
8. **Archived / Unsafe Tools (`HOLD`):** Never recommend `Roblox/studio-rust-mcp-server`, `boshyxd/robloxstudio-mcp`, `Hawknet`, `Argon` on Team Create, `ContextActionService`, `TeleportPartyAsync`, `Rosebud AI`, `Turnstone`, or Udio/free-tier commercial audio.

## 5. Stage Stack Quick-Picker (YAGNI Discipline)
- **Tier 1 (48h Solo MVP):** Antigravity/Cursor/Claude Code + **Script Sync** + **Built-In Studio MCP** + plain `--!strict` modules + `ProceduralModel` + Unified Lighting + `UDim2.fromScale`. *(Skip Rojo/ECS/Blink/SLIM/Server Authority.)*
- **Tier 2 (Commercial Indie Hit):** **Rojo** + **Rokit** + `luau-lsp`/Selene/StyLua/`Lune`/`rbx-headless` + **Blink/Zap** + **ProfileStore** + **Trove** + Paid Meshy + **`blender_blender` MCP** + Cascadeur + Paid ElevenLabs + Figma MCP + `<20s` onboarding + `AnalyticsService`/`ConfigService` + Moments/5-angle seeding.
- **Tier 3 (10k–50k+ CCU Studio):** Add **Headless Studio MCP** + `Chrrxs` multi-peer + batched Open Cloud CI + **SLIM** + tuned **Server Authority** + 4-tier hybrid Runtime AI (`Roblox Guard 1.0`) + ABM offline economy sim.
