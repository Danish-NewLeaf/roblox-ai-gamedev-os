# AI-Native Roblox Game Development — Living Knowledge Base & Studio OS

> **Last Verified:** `2026-12-26` | **Baseline Version:** `v1.0.0` | **Evidence Base:** ~339 verified sources across 12 channels + live `Roblox_Studio` MCP (`L3`) + host-verified browser reads.

This repository is **not a static link dump** — it is a **3-Layer Hybrid Operating System** built to answer both *what is revolutionary in 2026 AI-driven Roblox development* and *how to categorize, execute, and continuously refresh that knowledge without bloating your AI context window*.

---

## 1. Why a 3-Layer Hybrid (Instead of Just a Skill or Just Notes)?

| Layer | Location | What It Does | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Layer 1: Living Knowledge Base (The Vault)** | `ENLIGHTENMENT.md`, `kb/01..08`, `playbooks/`, `radar/` | Deep, citation-backed engineering manuals, decision matrices, executable scripts, and Tech Radar (`ADOPT`/`TRIAL`/`ASSESS`/`HOLD`). | Captures exact limits, failure modes, and architectures cleanly by production pillar — updated cleanly as Roblox evolves. |
| **Layer 2: Thin Progressive-Disclosure Router Skill** | [.agents/skills/roblox-ai-gamedev/SKILL.md](./.agents/skills/roblox-ai-gamedev/SKILL.md) + [AGENTS.md](./AGENTS.md) | Compact `<180`-line decision router (~1.9k tokens) that enforces Turn-1 safety guardrails, calls live `Roblox_Studio` MCP first, and loads max 1–2 KB files on demand. | Zero context bloat; works across future Roblox game projects without repeating stale docs or triggering deprecated APIs. |
| **Layer 3: Living Refresh Protocol** | [playbooks/live-refresh-protocol.md](./playbooks/live-refresh-protocol.md) + [radar/changelog.md](./radar/changelog.md) | Repeatable multi-channel delta scan (on-demand or optional weekly scheduled automation) that promotes new wins, retires newly deprecated APIs to `HOLD`, and logs every change. | Prevents knowledge rot as Roblox ships new Studio MCP tools, Open Cloud endpoints, and 2027 engine cutoffs. |

---

## 2. How Everything Is Categorized (Dual-Axis Taxonomy)

Instead of filing links by website ("Reddit links", "YouTube links"), every insight is organized across **two orthogonal axes**:

1. **Axis 1 — The 8 Production Pillars (`kb/01`–`08`) + 5 Executable Playbooks (`playbooks/`):** Organized strictly by *what you are building or solving right now* (Engine/Paradigms -> MCP/Sync -> Luau Architecture -> 3D/4D/Blender -> Anim/Audio/UI/VFX -> Runtime AI Economics & Safety -> Autonomous QA & LiveOps -> Anti-Slop Growth, Monetization & Master Matrices).
2. **Axis 2 — Actionability & Verification Metadata:** Every major system carries standardized metadata:
   - **Tech Radar Ring:** `ADOPT` (use by default) | `TRIAL` (high leverage, known sharp edges) | `ASSESS` (2027 horizon/watchlist) | `HOLD` (archived, deprecated, or dangerous — with exact replacement)
   - **Verification Level:** `L3-Live-Verified` (local MCP) -> `L2-Primary-Docs-Code` (Roblox Docs/Staff/GitHub/arXiv) -> `L1-Multi-Source` (corroborated devs) -> `L0-Claimed` (social/vendor — *never promoted to `ADOPT`*)
   - **Mobile Risk & Leverage Multiplier:** Explicitly flags 2–3 GB mobile VRAM/CPU traps before they kill your retention.

---

## 3. Start Here — Quick-Routing Navigation Map

| What You Want To Do Right Now | Open This File |
| :--- | :--- |
| **Get the big breakthrough picture ("What have I not imagined yet?")** | [ENLIGHTENMENT.md](./ENLIGHTENMENT.md) (12 Revolutionary Paradigm Shifts) |
| **Pick the right tools & kill deprecated/archived traps** | [radar/tech-radar.md](./radar/tech-radar.md) |
| **Check 2026 engine APIs, Server Authority diet, & Feb 2027 cutoffs** | [kb/01-engine-2026-radar-and-paradigms.md](./kb/01-engine-2026-radar-and-paradigms.md) |
| **Wire Antigravity / Cursor / Claude Code + Studio MCP + Script Sync / Rojo / Azul** | [kb/02-agentic-coding-mcp-and-sync.md](./kb/02-agentic-coding-mcp-and-sync.md) |
| **Design bulletproof Luau architecture (`Blink`/`Jecs`/`Vide`/`ProfileStore`)** | [kb/03-luau-architecture-exoskeleton.md](./kb/03-luau-architecture-exoskeleton.md) |
| **Build the 5-Tier 3D/4D/Blender/EditableMesh/SLIM/World-Model pipeline** | [kb/04-generative-3d-4d-and-blender-pipeline.md](./kb/04-generative-3d-4d-and-blender-pipeline.md) |
| **Master Animation, Spatial Audio, Figma-MCP Style-Lock UI & VFX Juice** | [kb/05-animation-audio-ui-vfx-polish.md](./kb/05-animation-audio-ui-vfx-polish.md) |
| **Build live in-game AI NPCs at `-99%` cost with `Roblox Guard 1.0` safety** | [kb/06-runtime-ai-economics-and-safety.md](./kb/06-runtime-ai-economics-and-safety.md) |
| **Set up 34ms `rbx-headless` Chaos CI, Dual-Oracle VLM QA & Open Cloud LiveOps** | [kb/07-autonomous-qa-testing-and-liveops.md](./kb/07-autonomous-qa-testing-and-liveops.md) |
| **Beat the 28-day/<60s discovery algorithm, monetize cleanly & compare tools/genres** | [kb/08-anti-slop-growth-monetization-and-matrices.md](./kb/08-anti-slop-growth-monetization-and-matrices.md) |
| **Inspect all verified sources across all 12 channels** | [radar/sources-matrix.md](./radar/sources-matrix.md) |

### Ready-to-Run Executable Playbooks (`playbooks/`)
- [solo-mvp-sprint.md](./playbooks/solo-mvp-sprint.md) — Day-1 (Tier 1 48h MVP) -> Week-2 (Tier 2 Commercial Indie) bootstrap with copy-paste `rokit.toml`, `scripts/check.ps1`, and starter `AGENTS.md`.
- [asset-factory-pipeline.md](./playbooks/asset-factory-pipeline.md) — Runnable `blender_blender` Python cleanup & OpenGL `+Y` Cycles baking pipeline -> Open Cloud upload -> `AssetCatalog` instancing + account air-gap.
- [autonomous-qa-loop.md](./playbooks/autonomous-qa-loop.md) — Closed-loop Read-First -> `rbx-headless` chaos gate -> Studio MCP / `Chrrxs` multi-peer / Dual-Oracle VLM -> OTA recovery & mobile smoke gate.
- [feb-2027-migration-audit.md](./playbooks/feb-2027-migration-audit.md) — Concrete grep queries & Luau fixes for the **Feb 18, 2027 `AnimationConstraint` cutoff** and **Jan–Feb 2027 Asset Versioning freeze**.
- [live-refresh-protocol.md](./playbooks/live-refresh-protocol.md) — Self-contained prompt & multi-channel protocol to update this vault whenever Roblox ships new tech.

---

## 4. Minimum Viable Stack Selector (Anti-Over-Engineering)

Do **not** turn on every tool on Day 1. Match your stack strictly to your current stage (full YAGNI fences in [kb/03-luau-architecture-exoskeleton.md](./kb/03-luau-architecture-exoskeleton.md)):

| Stage | Turn ON Immediately | Explicitly SKIP Until Next Stage |
| :--- | :--- | :--- |
| **Tier 1: Solo Rapid Prototype (48h Jam)** | Antigravity/Cursor/Claude Code + **Native Script Sync** + **Built-In Studio MCP** + plain `--!strict` modules + `ProceduralModel` + Unified Lighting + `UDim2.fromScale` + `<20s` first action | Rojo, Rokit, Pesde, Blink/Zap, Jecs, Vide/Charm, Server Authority, SLIM, Blender Cycles baking, Open Cloud CI, `rbx-headless`, runtime LLM proxies |
| **Tier 2: Commercial Indie Hit (1–5 Devs, DevEx)** | **Rojo** + **Rokit** + `luau-lsp` (`--!nocheck` on huge tables) + Selene + StyLua + Lune/`rbx-headless` + **Blink/Zap** + **ProfileStore** + **Trove** + Paid Meshy + **`blender_blender` MCP** + Cascadeur + Paid ElevenLabs + Figma MCP + `AnalyticsService`/`ConfigService` + Moments/5-angle seeding | Parallel write swarms, Headless Studio farms, World Labs Marble bridges, custom GPU `Roblox Guard 1.0`, Server Authority (unless greenfield competitive PvP), SLIM (unless >50p world) |
| **Tier 3: AI-Native Studio (10k–50k+ CCU)** | **Headless Studio MCP** + `Chrrxs` multi-peer + 1× batched Open Cloud CI + **SLIM** + tuned **Server Authority** + 4-tier hybrid Runtime AI (**`Roblox Guard 1.0`**) + offline ABM economy sim + 350+ Open Cloud LiveOps | Anything in `HOLD` ([radar/tech-radar.md](./radar/tech-radar.md)) |

---

## 5. How to Use & Keep This System Alive
1. **Browse Right Here on GitHub (Zero Setup):** Click straight into [ENLIGHTENMENT.md](./ENLIGHTENMENT.md) -> [radar/tech-radar.md](./radar/tech-radar.md) -> any `kb/01`–`08` pillar or `playbooks/` recipe. All Markdown tables, links, and Mermaid diagrams render natively on GitHub.
2. **Clone for AI Coding Agents (Antigravity / Claude Code / Cursor / Codex):**
   - Clone this repository anywhere on Windows, macOS, or Linux; opening it automatically activates [.agents/skills/roblox-ai-gamedev/SKILL.md](./.agents/skills/roblox-ai-gamedev/SKILL.md) and [AGENTS.md](./AGENTS.md).
   - To use the thin router skill inside a *separate* Roblox game repo, copy `.agents/skills/roblox-ai-gamedev/` into your global skills folder (e.g. `~/.gemini/config/skills/roblox-ai-gamedev/`) and point its routing paths to your local clone of this repo.
   - Run `git pull` anytime to get the latest Tech Radar & engine-cutoff refreshes.
3. **To Refresh to the Latest Tech:** Run *"Execute [playbooks/live-refresh-protocol.md](./playbooks/live-refresh-protocol.md) to refresh the Roblox AI Tech Radar"* on demand (or enable an optional weekly Antigravity Scheduled Automation). Every delta is logged in [radar/changelog.md](./radar/changelog.md).
4. **Full Traceability Archive:** Raw dossiers from Phase 0, Tracks A–H, Step 3 live browser inspections, and Phase 2 red-team critiques are preserved in `research/raw/`.
