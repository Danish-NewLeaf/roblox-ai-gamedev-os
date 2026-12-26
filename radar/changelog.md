# Living Tech Radar & Knowledge Base Changelog

All dated baseline compilations, Tech Radar ring promotions/demotions, engine deprecation cutoffs, and living refresh deltas are tracked here. Follow [playbooks/live-refresh-protocol.md](../playbooks/live-refresh-protocol.md) when appending new entries.

---

## [v1.0.0] — 2026-12-26 (Initial Deep-Dive Compilation)

### Scope & Verification Summary
- **Baseline Audit (Phase 0, `L3-Live-Verified`):** Captured all 17 live `Roblox_Studio:get_best_practices` entries (updated 2026-12-15), all 51 `Roblox_Studio` MCP tools, 17 built-in Roblox skills, Open Cloud permission scopes, and 24 `blender_blender` MCP tools.
- **Multi-Channel Discovery (Phase 1 — 8 Parallel Tracks, ~339 Verified Sources):**
  - Track A (Official Roblox Frontier, RDC, Cube 3D/4D, Open Cloud): 49 canonical sources
  - Track B (GitHub OSS Toolchains, MCP Servers, Luau Benchmarks): 28 sources (23 live GitHub REST API verified)
  - Track C (Roblox DevForum Deep-Mine): 62 verified threads with Staff attribution & Discourse metadata
  - Track D (Reddit Truth-Seeker): 54 verified threads (`r/robloxgamedev`, `r/aigamedev`, `r/ROBLOXStudio`, `r/ROBLOXBans`, `r/LLMDevs`)
  - Track E (YouTube Tech Talks, RDC Sessions & Full-Build Postmortems): 59 verified URLs (51 videos + 8 official docs/newsroom)
  - Track F (X, Instagram, TikTok/Shorts & Launch Ecosystem): 42 canonical URLs (transparent login-wall logging)
  - Track G (Cross-Engine 3D, Audio, Animation, UI & VFX Pipelines): 22 technical specs & benchmarks
  - Track H (Academic Frontier, World Models & Runtime AI Economics): 23 primary arXiv/engineering sources
- **Live Browser Verification (Step 3 — 4 Parallel Browser Subagents, 0 Blocked Origins):** Verified live DOM content across `devforum.roblox.com`, `github.com`, `raw.githubusercontent.com`, `arxiv.org`, `www.reddit.com`, and `www.bloxclips.com`.
- **Adversarial Red-Team & TRIZ Synthesis (Phase 2 — 3 Parallel Critics):** Compiled 12 Revolutionary Paradigm Shifts (`ENLIGHTENMENT.md`), 12 Lethal Failure Modes & 10 Cross-Track Contradictions (`research/raw/red-team-critique.md`), curated Tech Radar (`radar/tech-radar.md`), Tier 1/2/3 YAGNI stage stacks, and the thin Progressive-Disclosure Router Skill (`.agents/skills/roblox-ai-gamedev/SKILL.md`).

### Initial `ADOPT` Anchors
- Official Built-In Studio MCP + Single-Writer Disk Sync (Native Script Sync for Tier 1; Rojo + Rokit + `luau-lsp` + Selene + StyLua + Lune + Blink/Zap + ProfileStore + Trove for Tier 2+)
- `ProceduralModel` + Paid Meshy 7.x + `blender_blender` MCP automated decimation & OpenGL `+Y` 512/1024px baking + `MeshId` instancing
- `AnimationConstraint` + `BallSocketConstraint` + `ImprovedAnimationConstraint` (ahead of Feb 18, 2027 no-opt-out cutoff)
- Input Action System (`InputContext`/`InputAction`/`InputBinding`) + `UserInputService.PreferredInput` + `Player.Presence == Connected`
- Pooled Modular Audio API (`AudioPlayer`/`Wire`/`AudioEmitter`) + Paid ElevenLabs SFX + Stable Audio + Figma MCP `upload_image` + Unified Lighting
- `EditableMesh` Batching + Parallel Queries + `Terrain:SetMaterialSlot()` + Open Cloud (`open_cloud_invoke`, `"Image"` uploads, Thumbnail `update`)
- `AnalyticsService` (`<=100` SKUs) + `ConfigService` + Roblox Moments + Zero-Intro 5-Angle Short-Form Seeding

### Initial `HOLD` Demotions (Deprecated / Archived / Hazardous)
- Archived MCPs: `Roblox/studio-rust-mcp-server` (Apr 3, 2026), `boshyxd/robloxstudio-mcp` (Jun 6, 2026)
- Supply-Chain / Wrapper Hazards: `Hawknet` obfuscated plugin, thin vibe-coding credit wrappers, mislabeled tools (`Rosebud AI`, `Turnstone`, `BloxBench`)
- Deprecated / Soon-Breaking APIs: `GenerateMeshAsync` (Mar 2026), R15 `Motor6D` `C0`/`C1` edits (hard cutoff Feb 18, 2027), `ContextActionService`, `TouchEnabled` UI sniffing, `TeleportPartyAsync`, `Chat:FilterStringForBroadcast`, legacy `Sound` for acoustic spaces
- Account, Margin & Mobile Killers: Studio AI generation on main DevEx accounts, raw 4K `generate_texture(Quality)`, `PreciseConvexDecomposition` on AI props, full-screen `CanvasGroup`s, `Llama Guard 3` (3.5% F1 on Roblox policy), free-tier commercial AI assets & Udio, Argon on Team Create

### Upcoming Calendar Watch Triggers (Auto-Check on Next Refresh)
- **2027-01-19 / 2027-02-17:** Asset Versioning URI rollout (`&version=N` / `AssetService:GetLatestVersionUriAsync()`; bare `rbxassetid://` freezes at v1)
- **2027-02-18:** Mandatory R15 `AnimationConstraint` cutoff (no opt-out!)
- **Q1 2027:** Headless Studio MCP Device Emulator / Linux updates; `UseFixedSimulation` + `AnimationConstraint.Transform` bug fix (`#5011479`); `TextGenerator` `JSONSchema` fix (`#4592233`); `Orthographic` Camera GA status; `ControlState` SA instance release.
