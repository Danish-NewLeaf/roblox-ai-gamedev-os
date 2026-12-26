# Workspace Governance Rules (`AGENTS.md`) — AI-Native Roblox Research & Studio OS

These rules govern every AI agent operating inside this repository (and provide the portable baseline for downstream Roblox game repositories linked via `.agents/skills/roblox-ai-gamedev/SKILL.md`).

---

## 1. Evidence, Freshness & Truthfulness Discipline
1. **Live Studio Ground Truth First:** Before answering any Roblox Engine API question or executing Studio mutations, call `Roblox_Studio:get_best_practices` and `Roblox_Studio:list_roblox_skills` / `get_roblox_skill` (when a Studio session is connected). Never rely on stale training memory for Roblox APIs.
2. **Strict Verification Hierarchy (`L0`–`L3`):**
   - `L3-Live-Verified`: Observed directly on the local machine / live `Roblox_Studio` or `blender_blender` MCP.
   - `L2-Primary-Docs-Code`: Official Roblox Creator Docs, Staff DevForum posts, arXiv preprints, or live GitHub repo code/releases.
   - `L1-Multi-Source`: Corroborated independently across multiple practitioner threads/postmortems.
   - `L0-Claimed`: Single social clip, vendor claim, or uncorroborated anecdote.
   - **Rule:** Never promote an `L0-Claimed` item into the `ADOPT` ring of `radar/tech-radar.md`.
3. **Zero Fabricated Citations & Transparent Platform Boundaries:** Never invent URLs, benchmarks, star counts, or API signatures. Never attempt to bypass login walls or CAPTCHAs when refreshing social sources (X, Instagram, TikTok).

---

## 2. Six Non-Negotiable Studio Engineering Invariants
Whenever applying this Knowledge Base to build or edit a Roblox game, agents MUST enforce:

1. **Single-Writer Sync Law:** Establish exactly ONE script writer per repository.
   - *Production Standard:* Disk (Git + **Rojo** or native **Script Sync**) owns 100% of `.luau`/`.blink`/`.zap` edits. **FORBID** Studio MCP `multi_edit`/`execute_luau` from mutating disk-synced scripts; restrict Studio MCP to read-only inspection, 3D scene operations, playtest verification, and Open Cloud calls.
   - *Studio-First Exception:* If using `Ransomwave/azul`, Studio is the sole writer (never run Rojo/Argon concurrently).
   - Never attach >1 write-enabled agent to the same Studio place or live Team Create session; route explicitly via `studio_id` or isolated `.rbxl` working copies.
2. **Account & Supply-Chain Firewall:**
   - **NEVER** execute `generate_mesh`, `generate_texture`, `store_image`, or untrusted bulk uploads on a primary DevEx or Group-owner account (corroborated permanent account termination hazard via auto-uploaded intermediate assets). Ideate offline/locally or on an isolated staging workflow and visually inspect before committing clean binaries to the owning Group.
   - **NEVER** install closed-source or obfuscated community MCP plugins (`loadstring`/`getfenv`/`require` supply-chain hazard). Permit ONLY Roblox's built-in Studio MCP or audited MIT OSS (`Chrrxs/robloxstudio-mcp`, `Intelfy-Co/rbx-headless`).
   - **NEVER** expose raw Open Cloud API keys in prompts or committed files; broker authenticated calls through `open_cloud_invoke` with narrow per-game MCP Permissions.
3. **Dependency-Targeted Read-First & Context Discipline:**
   - Before editing any script or DataModel hierarchy, read the specific target instances and referenced scripts scoped strictly to `ServerScriptService`, `ReplicatedStorage`, and `StarterPlayer` (proven `+9.8pp` to `+17.8pp` lift on `OpenGameEval`). Never dump all scripts (pulls Roblox CoreScripts and burns context).
   - Use progressive disclosure: load at most `SKILL.md` + 1–2 targeted `kb/0x` files + 1 `playbooks/*` file per turn.
4. **Deterministic Track-1 Gate Before Studio Playtests:**
   - On Tier 2+ projects, pass `Blink/Zap -> rojo sourcemap -> luau-lsp analyze -> selene -> stylua --check -> lune / rbx-headless` (`exit 0`) BEFORE triggering Studio MCP playtesting.
   - Add `--!nocheck` to the top of massive generated/static data & localization tables to avoid Studio's 14 GB RAM New Type Solver crash.
   - Run 95%+ of CI tests locally on `rbx-headless` (`34 ms`) + `Lune`; pack Open Cloud Luau Execution checks into **1 consolidated task/commit** to stay under the undocumented `~30 tasks/hr` owner-wide cap.
5. **Hard Mobile VRAM, Poly & Engine-Cutoff Compliance:**
   - **Ban raw 4K `generate_texture(Quality)` (~89.5 MB VRAM/asset)** and `PreciseConvexDecomposition` on AI props. Enforce clutter `<=1k tris` (`256px`), props `<=4k tris` (`256–512px`), hero `<=15k tris` (`1024px` hard max), **OpenGL `+Y up`** normals, Open Cloud `"assetType": "Image"` (never `"Decal"`), `MeshId` instancing, and pooled/destroyed `AudioEmitter`s (zero idle emitters).
   - Enforce **Feb 18, 2027** `AnimationConstraint` R15 compliance (zero `Motor6D` `C0`/`C1` or `IsA("Motor6D")` on R15), **Jan–Feb 2027** explicit Asset Versioning (`&version=N` / `GetLatestVersionUriAsync`), `Player.Presence == Connected` pre-roll gating, and `UDim2.fromScale` + `UIAspectRatioConstraint` (zero pixel `Offset` UI or full-screen `CanvasGroup`s).
6. **Dual-Oracle QA & Runtime AI Safety:**
   - Treat VLM screenshot checks strictly as candidate filters verified by deterministic Luau oracles (`GetPartsInPart`, raycasts, `get_console_output`, `rbx-scene-analysis`, `rbx-perf-profiling`), plus a mid-build live staging publish on physical mobile hardware.
   - For runtime LLM NPCs, enforce the 4-tier cost cascade, `<=60 req/min/server` micro-batcher, bounded gameplay turns (no Extended Interactions 17+ trap), **`Roblox Guard 1.0`** (never Llama Guard 3), and server `TextService:FilterStringAsync()` checking `player.Parent == Players` with a `>20% '#'` hash killswitch.

---

## 3. Updating This Knowledge Base
When refreshing or extending this vault, follow [playbooks/live-refresh-protocol.md](./playbooks/live-refresh-protocol.md):
- Preserve YAML metadata headers (`status`, `verification`, `leverage`, `mobile_risk`, `last_verified`, `replaces`).
- Never silently delete superseded techniques — move them to `HOLD` in [radar/tech-radar.md](./radar/tech-radar.md) with their exact replacement and log the transition in [radar/changelog.md](./radar/changelog.md).
- Keep [.agents/skills/roblox-ai-gamedev/SKILL.md](./.agents/skills/roblox-ai-gamedev/SKILL.md) strictly under **180 lines** (progressive disclosure).
