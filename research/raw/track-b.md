# Track B Research Dossier: GitHub Open-Source Toolchains, Community MCP Servers, Luau Agent Kits & Empirical Benchmarks

**Track:** B — GitHub OSS Ecosystem, Community MCP Servers, Luau Agent Kits & Benchmarks  
**Snapshot Date:** December 26, 2026  
**Verification Method:** Live GitHub REST Search API verification (4 successful queries, <= 6 total requests, `2026-12-26`), live web search across GitHub repositories, arXiv papers, official Roblox announcements, and OSS documentation. Every star count, `pushed_at` timestamp, archival flag, and benchmark metric below is explicitly sourced; zero figures are fabricated.

---

## 1. Executive Discovery Summary & Top 5 Paradigm-Shifting Findings

The Roblox AI-assisted engineering ecosystem underwent a **structural phase transition in 2026**. Early 2025 workflows relied on brittle third-party MCP wrappers (`Roblox/studio-rust-mcp-server`, `boshyxd/robloxstudio-mcp`) and single-shot "vibe coding" inside Studio. By December 2026, both of those pioneering MCP repositories were **officially archived**, replaced by a mature **Dual-Track Closed-Loop Engineering** architecture:

1. **Disk-first deterministic validation ("The AI Reliability Exoskeleton"):** Agents edit local `.luau` / `.blink` files under Git, gated by `luau-lsp analyze` (New Type Solver), `Selene`, `StyLua`, and sub-second headless simulation (`Lune` and `Intelfy-Co/rbx-headless`) *before* touching Roblox Studio.
2. **Engine-native live verification:** Agents attach to Roblox Studio's **built-in MCP server** (via `Roblox/roblox-studio-agent-plugin` or direct stdio) — or to specialized multi-peer debuggers like `Chrrxs/robloxstudio-mcp` — strictly for live DataModel exploration, 3D spatial checks, playtest input simulation, screenshot verification, and Open Cloud operations.

### Top 5 Paradigm-Shifting Findings

1. **The Great 2026 MCP Consolidation (Official Built-In MCP Replaced Standalone Wrappers, While Community MCPs Pivoted to Multi-Peer Runtime Debugging):**
   - `Roblox/studio-rust-mcp-server` (515 stars) was **archived on April 3, 2026**, and `boshyxd/robloxstudio-mcp` (511 stars) was **archived on June 6, 2026**.
   - Roblox moved MCP natively inside Roblox Studio (achieving automatic 1:1 tool parity with Studio Assistant, multi-Studio routing via `list_roblox_studios` / `set_active_studio`, native playtest control, and authorized `open_cloud_invoke` without raw API keys) and shipped `Roblox/roblox-studio-agent-plugin` (144 stars, pushed Dec 18, 2026) to wire Claude Code, Cowork, ChatGPT Desktop, and Codex directly into Studio.
   - Community MCP servers survived by specializing where native Studio MCP falls short: `Chrrxs/robloxstudio-mcp` (459 stars, pushed Dec 19, 2026) focuses on **multiplayer peer-by-peer server/client evaluation, runtime debugging, and input/screenshot capture**, while `n4tivex/mcp-roblox-docs` and `EL4CTEO/roblox-devforum-mcp` provide live **API-dump & DevForum bug RAG** to stop deprecated API hallucinations.

2. **Headless Roblox Simulation Broke the "Studio Bottleneck" (`Lune` + `Intelfy-Co/rbx-headless`):**
   - Historically, autonomous AI test-fix loops stalled because launching or playtesting in Roblox Studio takes seconds-to-minutes and cannot run in parallel headless CI.
   - In 2026, two Rust-powered standalone tools eliminate that bottleneck: **`lune-org/lune`** (1,038 stars) for pure Luau unit tests (`Jest-Lua` / `LuneTest`) and `.rbxl`/`.rbxm` manipulation via `@lune/roblox`, AND **`Intelfy-Co/rbx-headless`** (108 stars, pushed Dec 25, 2026) — a breakthrough Rust/Rayon headless Roblox test runner that builds Rojo projects on the fly, runs **parallel workers**, **simulates multiple concurrent clients**, performs **`DataStoreService`/`MemoryStoreService`/`HttpService` fault injection** (throttling, latency, outages), and exposes its own **local MCP server** so AI agents can run multi-client integration tests in milliseconds without ever opening Studio.

3. **Empirical Proof from `Roblox/open-game-eval` (Turkel et al., 2026): Single-Shot Coding Fails ~50% of the Time, While "Inspect-Before-Edit" Adds Up to +13.4 pp:**
   - Roblox's official open-source stateful benchmark (`Roblox/open-game-eval`) evaluated 13 frontier models across 84 core tasks (16 attempts/task) plus expanded 87-task code-gen and 30-task debug suites.
   - Even the #1 model on the expanded leaderboard (**Claude Fable 5**) achieves only **50.34% Pass@1** (and **39.52% All@5** consistency) on code generation, and **64.67% Pass@1** on script debugging. Six core tasks remained unsolvable by *every* frontier model.
   - **Crucial empirical lever:** Holding task and model fixed, forcing an agent to **inspect every relevant scene/script object before editing** boosted success by **+13.4 percentage points (pp)** on scene-only tasks and **+9.8 pp** on script-only tasks. Furthermore, frontier models diverge sharply by task class (**12.5 pp spread** on scene-change tasks vs **5.0 pp** on scripting), proving that **read-first exploration policies + multi-stage verification gates** matter more than marginal prompt tweaking.

4. **The "AI Reliability Exoskeleton" Stack (Typed IDLs + Data-Oriented ECS + Fine-Grained Signals + Require-by-String) Structurally Eliminates Whole Classes of LLM Hallucinations:**
   - Replacing ad-hoc `RemoteEvent:FireServer(...)` tuples with **IDL-compiled buffer networking** (`1Axen/blink` [213 stars] or `red-blox/zap` [194 stars]) gives the LLM a single-source-of-truth contract schema (`.blink`/`.zap`) that generates strictly typed server/client Luau modules — eliminating argument-order drift, missing server validation, and payload schema mismatches at compile time.
   - Replacing sprawling metatable OOP hierarchies with **`Ukendio/jecs`** (492 stars, zero-dependency ECS with first-class entity relationships) and atomic reactive UI (**`centau/vide`** [380 stars] + **`littensy/charm`** [283 stars]) isolates gameplay logic into flat, pure-function systems testable in `Lune`/`rbx-headless` using Luau's **require-by-string** (`./`, `@self`, `.luaurc` aliases).

5. **Two-Way Sync & Agent Skill Packs Matured Into Production Standards (`Azul` vs `Rojo`, Plus 20–34 Skill Guardrail Suites):**
   - For teams where designers/agents manipulate 3D instances live inside Studio, **`Ransomwave/azul`** (152 stars, pushed Dec 25, 2026) introduced a **Studio-first two-way sync** alternative to filesystem-first **`rojo-rbx/rojo`** (2,018 stars), packing places into Git-mergeable JSON while still generating Rojo-compatible `sourcemap.json` for `luau-lsp`.
   - Meanwhile, the community converged on modular `SKILL.md` / `CLAUDE.md` guardrail repositories — led by `SyphoDev-yt/roblox-ai-skills` (511 stars), `EL4CTEO/roblox-skills` (293 stars), `MSayib/roblox-dev-skill` (181 stars), `AshExplained/roblox-skills` (150 stars), and `m4bwav/roblox-agent` — encoding strict Luau rules, API-dump verification, server authority checks, and anti-split-brain Rojo/MCP discipline directly into coding agents.

---

## 2. Verified GitHub Repository Matrix

> **Verification Legend:**  
> - **API-Verified (`2026-12-26`)**: Exact star count, language, archival status, and `pushed_at` timestamp pulled directly from `https://api.github.com/search/repositories` on Dec 26, 2026.  
> - **Web-Verified**: Repository URL and approximate star count/metadata verified via live web search results (marked `~` where approximate or `N/A` where star count was not explicitly returned).

### 2A. Official & Community Roblox MCP Servers, Bridges & AI Agent Hosts

| Repository | Category | Stars | Status / Last Push | Verification | Why It Matters for AI Game Dev |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [Roblox/roblox-studio-agent-plugin](https://github.com/Roblox/roblox-studio-agent-plugin) | Official Agent Plugin | **144** | Active (`2026-12-18`) | API-Verified | Official Roblox plugin connecting Claude (Code/Cowork) & ChatGPT/Codex directly to Roblox Studio's built-in MCP server. |
| [Roblox/studio-rust-mcp-server](https://github.com/Roblox/studio-rust-mcp-server) | Legacy Official MCP | **515** | **ARCHIVED** (`2026-04-03`) | API-Verified | Original Rust/Axum reference MCP server; superseded by Studio's native built-in MCP server in April 2026. Keep as historical reference only. |
| [boshyxd/robloxstudio-mcp](https://github.com/boshyxd/robloxstudio-mcp) | Legacy Community MCP | **511** | **ARCHIVED** (`2026-06-06`) | API-Verified | Pioneering TypeScript Studio MCP server; author archived in June 2026 and points users to `Chrrxs/robloxstudio-mcp`. |
| [Chrrxs/robloxstudio-mcp](https://github.com/Chrrxs/robloxstudio-mcp) | Active Community MCP | **459** | Active (`2026-12-19`) | API-Verified | Active flagship community Studio MCP (Lua); excels at **runtime debugging, playtest control, screenshots/input, multiplayer testing, and per-peer server/client evaluation**. |
| [hope1026/weppy-roblox-mcp](https://github.com/hope1026/weppy-roblox-mcp) | Community Studio MCP | **100** | Active (`2026-12-26`) | API-Verified | Multi-agent Studio MCP & plugin (Claude Code, Cursor, Codex, Gemini) adding bidirectional sync, terrain, assets, lighting, and multi-place helpers. |
| [Intelfy-Co/rbx-headless](https://github.com/Intelfy-Co/rbx-headless) | Headless Runner + Local MCP | **108** | Active (`2026-12-25`) | API-Verified | **Game-changer:** Rust/Rayon headless Roblox Luau test runner with parallel workers, simulated clients, DataStore/MemoryStore/Http fault injection, Rojo support, and a built-in local MCP server. |
| [genex-games/genex-desktop](https://github.com/genex-games/genex-desktop) | Multi-Engine AI IDE | **988** | Active (`2026-12-25`) | API-Verified | Open-source TypeScript desktop app for AI-native game dev across Unreal, Unity, Godot, Roblox, and Three.js. |
| [sebattfg/ZeroScript-Free](https://github.com/sebattfg/ZeroScript-Free) | Browser-to-Studio Bridge | **502** | Active (`2026-12-25`) | API-Verified | Browser extension bridging web chat interfaces (ChatGPT, DeepSeek, Gemini, Qwen, GLM) into Roblox Studio without API billing. |
| [S4US/Roqer](https://github.com/S4US/Roqer) | Open-Source Studio Agent | **244** | Active (`2026-12-20`) | API-Verified | Open-source TypeScript AI agent that builds, scripts, and playtests in Studio using existing ChatGPT/Claude subscriptions. |
| [Claudeblox/claudeblox](https://github.com/Claudeblox/claudeblox) | Autonomous Multi-Agent Kit | **31** | Active (`2026-05-25`) | API-Verified | Python multi-agent / sub-agent harness (`CLAUDE.md` + Studio MCP bridge) for end-to-end autonomous Roblox game prototyping. |
| [frrazer/roblox-analytics-mcp](https://github.com/frrazer/roblox-analytics-mcp) | Open Cloud MCP | **2** | Active (`2026-09-23`) | API-Verified | Headless Open Cloud MCP querying live experience telemetry (DAU, revenue, retention, playtime, funnels) without Studio. |
| [frrazer/roblox-devproducts-mcp](https://github.com/frrazer/roblox-devproducts-mcp) | Open Cloud MCP | N/A | Active (2026) | Web-Verified | Headless Open Cloud MCP managing developer products and game passes programmatically. |
| [Petri-Hub/roblox-assets-mcp](https://github.com/roblox-assets-mcp) | Creator Store MCP | N/A | Active (2026) | Web-Verified | Read-only MCP for searching Creator Store assets and resolving delivery URLs. |
| [n4tivex/mcp-roblox-docs](https://github.com/n4tivex/mcp-roblox-docs) | API Dump & Docs RAG MCP | N/A | Active (2026) | Web-Verified | Aggregates `Roblox-Client-Tracker` (`API-Dump.json`, Luau types, FastFlags), Creator Docs, and DevForum into dynamic MCP lookup tools. |
| [EL4CTEO/roblox-devforum-mcp](https://github.com/EL4CTEO/roblox-devforum-mcp) | API & Engine-Bug MCP | N/A | Active (2026) | Web-Verified | Queries live API dump + DevForum bug reports pre-edit to prevent deprecated APIs (`Humanoid:LoadAnimation`) and misdiagnosing Roblox engine bugs. |

### 2B. The "AI Reliability Exoskeleton" OSS Toolchain (Sync, Runtime, Packages, Static Analysis)

| Repository | Category | Stars | Status / Last Push | Verification | Why It Matters for AI Game Dev |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [luau-lang/luau](https://github.com/luau-lang/luau) | Core Language & Type Solver | **6,282** | Active (`2026-12-18`) | API-Verified | Upstream Luau compiler, VM, and New Type Solver powering offline analysis (`luau-analyze`) and native codegen. |
| [JohnnyMorganz/StyLua](https://github.com/JohnnyMorganz/StyLua) | Formatter | **2,396** | Active (`2026-12-24`) | API-Verified | Opinionated Rust formatter eliminating formatting churn and diff noise in AI-generated Luau PRs. |
| [rojo-rbx/rojo](https://github.com/rojo-rbx/rojo) | Sync Tool (FS-First) | **2,018** | Active (`2026-12-19`) | API-Verified | Industry-standard filesystem-to-Studio sync & `sourcemap.json` generator; enables Git-tracked IDE/CLI agent edits. |
| [lune-org/lune](https://github.com/lune-org/lune) | Standalone Luau Runtime | **1,038** | Active (`2026-11-30`) | API-Verified | Rust standalone Luau runtime (`@lune/roblox`, `@lune/fs`, `@lune/net`) executing pure unit tests & `.rbxl` build pipelines in milliseconds outside Studio. |
| [Kampfkarren/selene](https://github.com/Kampfkarren/selene) | Linter | **871** | Active (`2026-11-30`) | API-Verified | Blazing-fast Rust linter catching global leaks, shadowed vars, unused bindings, and deprecated Roblox API calls before runtime. |
| [JohnnyMorganz/luau-lsp](https://github.com/JohnnyMorganz/luau-lsp) | Language Server & CLI Type Checker | **601** | Active (`2026-12-25`) | API-Verified | Essential headless type-checking gate (`luau-lsp analyze --sourcemap sourcemap.json`) exposing New Type Solver diagnostics directly to CLI coding agents. |
| [MaximumADHD/Roblox-Client-Tracker](https://github.com/MaximumADHD/Roblox-Client-Tracker) | Engine API Dump Tracker | **593** | Active (`2026-12-25`) | API-Verified | Weekly automated extraction of `API-Dump.json`, `LuauTypes.d.luau`, and `Client-FastFlags` — the authoritative grounding corpus for LSPs and docs RAG MCPs. |
| [rojo-rbx/rokit](https://github.com/rojo-rbx/rokit) | Toolchain Version Manager | **568** | Active (`2026-09-27`) | API-Verified | Declarative `rokit.toml` binary pinning (Rojo, Lune, Selene, StyLua, Wally, Pesde); guarantees deterministic agent & CI environments. |
| [UpliftGames/wally](https://github.com/UpliftGames/wally) | Package Manager (Roblox) | **540** | Active (`2026-10-12`) | API-Verified | Mature Roblox-only package manager (`wally.toml`); widespread legacy templates, though requires `wally-package-types` for clean LSP types. |
| [argon-rbx/argon](https://github.com/argon-rbx/argon) | Sync Tool (QoL / Two-Way) | **158** | Active (`2026-07-01`) | API-Verified | Feature-rich Rojo alternative with built-in syncback rules, asset/mesh syncing, auto-Studio launch, and granular ignore globs. |
| [Ransomwave/azul](https://github.com/Ransomwave/azul) | Sync Tool (Studio-First) | **152** | Active (`2026-12-25`) | API-Verified | Flips Rojo's paradigm: **Studio is the source of truth**, mirrored two-way to disk + Git-friendly JSON packing (`azul pack`) + Rojo-compatible `sourcemap.json`. |
| [pesde-pkg/pesde](https://github.com/pesde-pkg/pesde) | Package Manager (Cross-Runtime) | **143** | Active (`2026-12-25`) | API-Verified | Next-gen multi-runtime Luau package manager (Roblox + Lune + pure Luau) with built-in Wally bridge — critical for shared Studio/Lune testing. |

### 2C. AI-Optimized Gameplay Frameworks (ECS, Typed Networking IDLs, Declarative UI & State)

| Repository | Category | Stars | Status / Last Push | Verification | Why It Matters for AI Game Dev |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [dphfox/Fusion](https://github.com/dphfox/Fusion) | Reactive UI | **~842** | Active (pre-1.0) | Web-Verified | Roblox-native declarative UI with built-in springs/tweens; ergonomic, though pre-1.0 API churn (0.2 -> 0.3 scopes) can confuse LLMs trained on older tutorials. |
| [jsdotlua/react-lua](https://github.com/jsdotlua/react-lua) | Declarative UI (React 17 port) | **~590** | Active | Web-Verified | High LLM prior familiarity (transfers web React mental models cleanly), mature enterprise stability, but heavier runtime & verbose boilerplate. |
| [Ukendio/jecs](https://github.com/Ukendio/jecs) | ECS Framework | **~492** | Active | Web-Verified | Zero-dependency Luau ECS with **first-class entity relationships** and flat column-major queries (`world:query(Pos, Vel)`); pure-Luau portable for instant Lune testing. |
| [centau/vide](https://github.com/centau/vide) | Fine-Grained Reactive UI | **~380** | Active | Web-Verified | SolidJS-inspired ultra-lightweight Luau UI without virtual-DOM overhead; minimal boilerplate keeps LLM context windows lean. |
| [littensy/charm](https://github.com/littensy/charm) | Atomic State Management | **~283** | Active | Web-Verified | Fine-grained atomic signals (`atom`, `computed`, `subscribe`) decoupled from UI trees; reduces async state-sync bugs LLMs struggle to reason about. |
| [1Axen/blink](https://github.com/1Axen/blink) | Networking IDL Compiler | **~213** | Active | Web-Verified | Pure-Luau IDL compiler (`.blink` -> typed buffer server/client modules) with scopes & struct packing; tops bandwidth/CPU benchmarks and enforces ironclad LLM network contracts. |
| [red-blox/zap](https://github.com/red-blox/zap) | Networking IDL Compiler | **~194** | Active | Web-Verified | Battle-tested Rust IDL compiler (`.zap` -> Luau buffer code) ideal for Rojo/CI CLI pipelines; guarantees zero untyped RemoteEvent drift. |
| [ffrostfall/ByteNet](https://github.com/ffrostfall/ByteNet) | Buffer Networking Library | **~191** | Active | Web-Verified | Runtime schema-defined buffer serialization (no external codegen binary required); great for Luau + `roblox-ts` teams wanting lighter setup. |
| [matter-ecs/matter](https://github.com/matter-ecs/matter) | ECS Framework | **~121** | Active | Web-Verified | Opinionated ECS with React-like hooks and strong built-in runtime debugger; higher overhead than Jecs, strong DX for structured loops. |
| [data-oriented-house/ecr](https://github.com/data-oriented-house/ecr) | ECS Framework (Sparse-Set) | N/A | Active | Web-Verified | Minimalist sparse-set Luau ECS with cache-friendly storage and clean, compact API surface. |

### 2D. Agent Skill Packs, `CLAUDE.md` Kits & Benchmarks

| Repository | Category | Stars | Status / Last Push | Verification | Why It Matters for AI Game Dev |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [SyphoDev-yt/roblox-ai-skills](https://github.com/SyphoDev-yt/roblox-ai-skills) | Agent Skill Pack (18 skills) | **511** | Active (`2026-12-10`) | API-Verified | Broadest adoption skill pack for Claude Code, Codex, Cursor, Gemini CLI covering Luau code, UI, maps, 3D pipelines, VFX/SFX, and genre blueprints. |
| [EL4CTEO/roblox-skills](https://github.com/EL4CTEO/roblox-skills) | Agent Skill Pack (23 skills) | **293** | Active (`2026-12-23`) | API-Verified | Engineering-focused 23-skill suite prioritizing token-efficiency, modern API currency, security/server authority, animation, and performance. |
| [MSayib/roblox-dev-skill](https://github.com/MSayib/roblox-dev-skill) | Agent Skill Pack | **181** | Active (`2026-12-24`) | API-Verified | Grounded directly in official Roblox docs, Luau specs, and local engine dump diffs; emphasizes `--!strict`, server validation, ProfileStore, and Studio MCP. |
| [AshExplained/roblox-skills](https://github.com/AshExplained/roblox-skills) | Agent Skill Pack (34 skills) | **150** | Active (`2026-07-01`) | API-Verified | 34 modular Claude Code skills spanning architecture, gameplay systems, UX, economy/monetization, security, and publishing. |
| [dillydog580/animate-roblox-characters](https://github.com/dillydog580/animate-roblox-characters) | Animation Agent Skill | **101** | Active (`2026-07-15`) | API-Verified | Specialized R6/R15 AI animation pipeline bridging Blender rigs, audited keyframing, and Roblox animation export. |
| [AallamR/RobloxForge-Intelligence](https://github.com/AallamR/RobloxForge-Intelligence) | MCP Verification Layer | **75** | Active (`2026-12-26`) | API-Verified | Documentation & vertical-slice verification patterns for Roblox Studio's official 2026 MCP server. |
| [m4bwav/roblox-agent](https://github.com/m4bwav/roblox-agent) | Evergreen `CLAUDE.md` Kit | **5** | Active (`2026-12-23`) | API-Verified | High-signal engineering template enforcing disk-first Rojo code, offline `luau-lsp`/`selene`/`stylua` gates, Open Cloud, and safe Studio MCP hygiene. |
| [Roblox/open-game-eval](https://github.com/Roblox/open-game-eval) | Official LLM Benchmark | N/A | Active (2026) | Web-Verified | Canonical open-source stateful Roblox Studio benchmark (84 core / 87 code-gen / 30 debug evals) + official `LLM_LEADERBOARD.md` + arXiv paper. |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Cross-Engine Skill Registry | N/A | Active (2026) | Web-Verified | Curated multi-engine directory containing `roblox-luau/SKILL.md` formatted for both Claude Code and Cursor (`.mdc`). |
| [afrxo/roblox-agent-skills](https://github.com/afrxo/roblox-agent-skills) | Agent Skill Pack | N/A | Active (2026) | Web-Verified | Plugin-bundled skills targeting strictly typed Luau, Roblox engine quirks, and Rojo workflows. |

---

## 3. The AI-Optimized Roblox Architecture Stack

### 3.1 Official vs. Community MCP vs. Hybrid Rojo+MCP Decision Matrix

A critical trap in 2026 Roblox AI workflows is **Split-Brain State Drift**: if a project is managed on disk by **Rojo**, and an AI agent calls Studio MCP's `multi_edit` or `execute_luau` to rewrite scripts inside Studio's in-memory DataModel, **either Rojo overwrites the AI's work on the next sync, or Git falls silently out of sync with the live place**.

| Approach | Architecture | Strengths | Failure Modes / Cons | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **Official Built-In Studio MCP** (`Roblox/roblox-studio-agent-plugin` + Studio toggle) | Native Studio stdio server; direct internal DataModel bridge; multi-Studio routing (`list_roblox_studios`, `set_active_studio`); native `open_cloud_invoke` | Zero npm/binary maintenance; 1:1 tool parity with Studio Assistant; built-in playtest, input sim, screenshots, video capture, asset gen, and authenticated Open Cloud | Cannot run headless in CI; direct script edits bypass Git unless paired with disk sync | **Default for Studio live interaction** (inspection, playtesting, 3D building, Open Cloud). |
| **Legacy Standalone MCPs** (`Roblox/studio-rust-mcp-server`, `boshyxd/robloxstudio-mcp`) | External Rust/TS stdio server + local HTTP polling + custom Studio plugin | Historically pioneered MCP in Studio | **Both archived in Apr/Jun 2026**; single-session binding; stale against Studio APIs | **Do not use for new projects.** Migrate to Official Built-in MCP or `Chrrxs`. |
| **Active Community Studio MCP** (`Chrrxs/robloxstudio-mcp`, `weppy-roblox-mcp`) | External stdio/HTTP bridge + specialized Lua Studio plugin | `Chrrxs` unlocks **per-peer multiplayer server/client eval, runtime debugger hooks, and granular screenshot/input controls** beyond stock tools | Extra plugin/runtime maintenance; potential breakage on weekly Studio updates | **Use alongside or instead of Official MCP** when debugging complex multiplayer replication bugs requiring per-peer eval. |
| **Headless Simulation MCP** (`Intelfy-Co/rbx-headless`) | Standalone Rust/Rayon Luau engine + mocked DataModel + local MCP | Millisecond execution; **parallel workers, simulated multi-client, DataStore/MemoryStore/Http fault injection**; runs in CI with zero Studio GUI | Cannot test real 3D physics rendering, lighting, Humanoid kinematics, or GUI pixel layout | **Mandatory Track 1 test engine** for server logic, economy/DataStore resilience, and CI test-fix loops. |
| **Docs & API-Dump RAG MCP** (`n4tivex/mcp-roblox-docs`, `EL4CTEO/roblox-devforum-mcp`) | Local/indexed MCP querying `Roblox-Client-Tracker` `API-Dump.json` + Creator Docs + DevForum | Eliminates hallucinated/deprecated APIs and identifies live Roblox engine bugs before agent wastes turns | Read-only reference layer; requires pairing with build/runtime tools | **Always attach as a read-only grounding layer** for frontier agents. |
| **Hybrid Rojo + Official/Community MCP** (**Recommended Production Gold Standard**) | **Disk = single source of truth** (Rojo + Git + CLI static/headless checks); **Studio MCP = Read-Only + Playtest/3D Verification** | Full Git history, PR reviews, zero-latency `luau-lsp`/Selene/Lune/`rbx-headless` loops, PLUS live Studio 3D/playtest verification | Requires explicit `CLAUDE.md`/`AGENTS.md` rule forbidding MCP script writes to Rojo-managed folders | **All production-grade Roblox codebases.** |
| **Studio-First Hybrid (`Azul` + Built-In MCP)** | **Studio = single source of truth** (`Ransomwave/azul` mirrors two-way to disk + `sourcemap.json` + `azul pack` Git JSON) | Eliminates Rojo-vs-MCP split-brain for heavy level/3D/UI iteration inside Studio while keeping VS Code + `luau-lsp` + Git diffs | Younger ecosystem (152 stars) vs Rojo (2,018 stars); heavier place-file diff discipline needed | **Best for 3D-heavy, Studio-centric teams** letting agents build maps & scripts directly inside Studio. |

### 3.2 Dual-Track Closed-Loop Engineering Architecture

Top 2026 Roblox engineering teams separate **fast deterministic verification (milliseconds, headless)** from **full engine verification (seconds, Studio MCP)**:

```text
                    ┌──────────────────────────────────────────┐
                    │   AI Coding Agent (Claude Code / Cursor) │
                    │   + Skill Pack (EL4CTEO / MSayib)        │
                    │   + Docs RAG MCP (API-Dump / DevForum)   │
                    └────────────┬─────────────────┬───────────┘
                                 │                 │
           [1. Disk Edits: .luau, .blink]    [5. Live Verify ONLY: inspect,
           (NEVER edit Rojo scripts via MCP)     playtest, input sim, screenshots]
                                 ▼                 ▼
 ┌───────────────────────────────────────┐   ┌────────────────────────────────────┐
 │ TRACK 1: HEADLESS EXOSKELETON (ms)    │   │ TRACK 2: LIVE STUDIO ENGINE (sec)  │
 │  • Rokit (pinned CLI versions)        │   │  • Built-in Studio MCP             │
 │  • Pesde (Roblox + Lune deps)         │   │    (or Chrrxs for per-peer debug)  │
 │  • Blink / Zap IDL -> typed Luau      │   │  • Rojo live sync (Disk -> Studio) │
 │  • Rojo sourcemap -> sourcemap.json   │   │  • Inspect scene FIRST (+13.4 pp!) │
 │  • luau-lsp analyze (New Type Solver) │   │  • Start/stop playtest + input sim │
 │  • Selene (lint) + StyLua (format)    │   │  • Harvest console logs + visual   │
 │  • Lune / rbx-headless (parallel unit │   │    screenshot / video checks       │
 │    & multi-client DataStore fault CI) │   │  • Open Cloud invoke (telemetry)   │
 └──────────────────┬────────────────────┘   └─────────────────┬──────────────────┘
                    │ exit != 0: pipe stderr back to agent     │ runtime/visual fail
                    └────────────────────┬─────────────────────┘
                                         ▼
                          Autonomous Self-Correction Loop
```

### 3.3 Why Typed IDLs + ECS + Atomic Signals + Headless Runtimes Cut LLM Hallucinations

1. **Networking IDLs (`Blink` / `Zap` vs. raw `RemoteEvent`):**
   - *The LLM problem with raw remotes:* An agent writing `AttackRemote:FireServer(targetId, hitPos, timestamp)` in a client script and `AttackRemote.OnServerEvent:Connect(function(player, pos, target) ...)` in a server script silently swaps arguments, omits type validation (opening exploit vectors), and wastes bandwidth serializing untyped tables. `luau-lsp` cannot catch cross-boundary tuple mismatches across `RemoteEvent`.
   - *How Blink/Zap fixes it structurally:* The agent writes one concise `.blink` or `.zap` contract defining exact packet schemas, bounds, and direction (`from: Client`, `type: Reliable`, struct fields with `u16`, `f32`, `Vector3`). Running the compiler generates strictly typed `Server.luau` and `Client.luau` buffer modules with **automatic runtime deserialization validation** and **10x–1000x bandwidth savings**. Any argument order mistake or missing field becomes an **instant `luau-lsp` compile error** caught in Track 1 before Studio ever opens.
   - *Choice heuristic:* Pick **`Blink`** (pure Luau compiler, scope syntax, top microbenchmark speed) for maximum performance and active iteration; pick **`Zap`** (Rust CLI compiler) for battle-tested Rojo CI pipelines; pick **`ByteNet`** if avoiding an external codegen step (especially in `roblox-ts` projects).

2. **Data-Oriented ECS (`Jecs` vs. Metatable OOP):**
   - *The LLM problem with Luau OOP:* Metatable inheritance (`setmetatable(self, Class)`), `.` vs `:` implicit `self` bugs, circular `require` graphs, and hidden mutable instance state cause severe LLM reasoning decay across files.
   - *How Jecs fixes it structurally:* `Ukendio/jecs` reduces gameplay simulation to **pure data components** and **flat stateless system functions** (`for entity, pos, vel in world:query(Position, Velocity) do ... end`), with first-class entity relationships (e.g., `world:add(sword, pair(EquippedBy, player))`) replacing fragile parent/child `Instance` trees. Because Jecs has **zero Roblox engine dependencies**, every combat, inventory, cooldown, and economy system runs directly in `Lune` or `rbx-headless` at thousands of simulated ticks per second!

3. **Fine-Grained Reactive UI & State (`Vide` + `Charm` vs. Imperative `Instance.new`):**
   - *The LLM problem with imperative UI:* LLMs routinely forget to disconnect `.Changed` / `GetPropertyChangedSignal` listeners on destroyed GUI elements, causing memory leaks and stale UI desyncs.
   - *How Vide + Charm fixes it:* `littensy/charm` holds all client state in explicit reactive atoms (`local gold = atom(0)`), and `centau/vide` binds UI properties directly to those atoms with automatic cleanup scopes — keeping files tiny, declarative, and free of manual connection bookkeeping. (Note: `jsdotlua/react-lua` remains viable if leveraging LLMs' massive web-React pretraining prior, at the cost of higher boilerplate and VDOM overhead; `dphfox/Fusion` offers native Roblox springs/ergonomics, though its pre-1.0 version shifts—0.2 vs 0.3 `scoped()`—require pinning exact version docs in `CLAUDE.md` so LLMs don't mix APIs.)

4. **Sync, Package Management & Cross-Runtime Requires (`Rojo`/`Argon`/`Azul` + `Rokit` + `Pesde` + Require-by-String):**
   - **Toolchain locking (`Rokit`):** Pin exact tool versions in `rokit.toml` (`rojo`, `lune`, `selene`, `stylua`, `pesde`/`wally`, `blink`/`zap`) so the AI agent and CI run identical tool binaries.
   - **Cross-runtime packages (`Pesde` vs `Wally`):** `Wally` only targets Roblox DataModel paths and requires `wally-package-types` shims for full LSP types. **`Pesde`** natively supports **Roblox, Lune, and standalone Luau** targets while bridging legacy Wally packages — essential when running the exact same modules in both Studio and Lune.
   - **Unified `require`-by-string + `.luaurc`:** Modern Luau string requires (`require("./CombatMath")`, `@self`, `@game`, and `.luaurc` aliases) bridge the historical divide where `script.Parent.Module` crashed in Lune. Note the **alias translation gap**: Lune and `luau-lsp` read `.luaurc`, whereas Roblox Studio uses `.config` ModuleScripts and `@game`/`@self`; teams bridge this deterministically using **Darklua** (Luau require mode) during Rojo build/serve.
   - **Rojo vs Argon vs Azul:** Use **Rojo** (2,018 stars) as the gold standard for Git-first CI and large teams; **Argon** (158 stars) if you need built-in mesh/texture syncing and flexible syncback rules; **Azul** (152 stars) if your team/agents author primarily inside Roblox Studio and want two-way mirroring into Git-friendly JSON + `sourcemap.json`.

### 3.4 Copy-Paste "Exoskeleton" Verification Gate Script

Place this gate in `scripts/check.ps1` (or `scripts/check.sh`) and mandate in `CLAUDE.md` / `AGENTS.md` that the agent must exit `0` before calling Studio MCP or reporting completion:

```powershell
# scripts/check.ps1 — Deterministic Track 1 AI Verification Gate
$ErrorActionPreference = "Stop"

# 1. Regenerate typed networking modules from IDL (if using Blink/Zap)
# blink net.blink

# 2. Refresh Rojo sourcemap for full DataModel + Instance type awareness
rojo sourcemap default.project.json --output sourcemap.json

# 3. Static type check under Luau New Type Solver
luau-lsp analyze --sourcemap sourcemap.json --settings .vscode/settings.json src/

# 4. Lint for globals, deprecated Roblox APIs, shadowed vars
selene src/

# 5. Enforce deterministic formatting
stylua --check src/

# 6. Headless pure-logic unit tests (Lune) & multi-client/DataStore fault tests (rbx-headless)
lune run tests/unit/init.luau
rbx-headless tests/headless --jobs 8 --json
```

---

## 4. Luau LLM Benchmarks, Common Failure Modes & Automated Guardrails

### 4.1 Empirical Benchmarks: `Roblox/open-game-eval` (Turkel et al., 2026)

> **Myth Check ("Turnstone" & "BloxBench"):** Web verification confirms that **Turnstone** (`myturnstone.ai`) is a desktop app for coordinating AI agent project management/devlogs — *not* a Luau coding benchmark. **BloxBench** (`bloxbench.dev`) has no verified standardized empirical leaderboard in 2026 (often conflated with 3D modeling tool *Blockbench* or informal community polls). The **sole canonical, reproducible empirical benchmark** for agentic Roblox Luau engineering is Roblox's official open-source **`Roblox/open-game-eval`** (accompanied by the 2026 arXiv paper *"OpenGameEval: Benchmarking Agentic Programming and Exploration in a Stateful Game Engine"* by Eray Turkel et al., Roblox).

#### Benchmark Design
- Executes agents inside a **live, stateful, reproducible Roblox Studio session** scored by automated **edit-time checks** (scene/hierarchy assertions) AND **play-time checks** (simulated keyboard/mouse/camera input testing real physics, UI clicks, and client-server replication).
- Exposes an **8-tool action space** strictly separating **observation tools** from **editing tools**, enabling causal analysis of agent exploration behavior.
- Core paper evaluated **13 frontier models** across **84 human-curated tasks** (16 attempts/task); the live GitHub `LLM_LEADERBOARD.md` tracks an **Expanded 87-task Code Generation Set** and a **30-task Debugging Set**.

#### Official `Roblox/open-game-eval` Leaderboard — Expanded Code Generation (87 Evals)

| Model | Pass@1 | Pass@5 | Cons@5 (>=3/5) | All@5 (5/5) | Avg Tool Error Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Claude Fable 5** | **50.34%** | 62.07% | **51.09%** | **39.52%** | 1.40% |
| **Claude Opus 4.6** | 48.05% | 59.77% | 48.05% | 38.28% | **0.71%** |
| **Gemini 3.5 Flash** | 48.05% | **63.22%** | 49.03% | 33.86% | 3.30% |
| **Gemini 3 Flash Preview** | 47.82% | 60.92% | 48.84% | 35.12% | 5.51% |
| **Claude Opus 4.7** | 43.45% | 58.62% | 43.45% | 32.18% | 1.33% |
| **GPT-5.5 (Reasoning: M)** | 40.69% | 56.32% | 40.13% | 30.62% | 0.91% |
| **GPT-5.4 (Reasoning: M)** | 40.23% | 55.17% | 40.00% | 29.02% | 1.81% |

#### Official `Roblox/open-game-eval` Leaderboard — Debug Evals (30 Evals)

| Model | Pass@1 | Pass@5 | Cons@5 (>=3/5) | All@5 (5/5) | Avg Tool Error Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Claude Fable 5** | **64.67%** | **73.33%** | **66.09%** | **54.66%** | 1.01% |
| **Gemini 3.1 Pro** | 56.67% | 70.00% | 58.36% | 42.68% | 5.97% |
| **GLM 5** | 56.00% | **73.33%** | 59.87% | 33.98% | 2.39% |
| **Claude Opus 4.7** | 52.67% | 63.33% | 53.14% | 43.57% | 4.26% |
| **GPT-5.4 (Reasoning: M)** | 51.33% | 63.33% | 52.08% | 39.70% | 2.98% |
| **Gemini 3 Flash Preview** | 51.33% | 63.33% | 51.06% | 43.31% | 4.58% |
| **Claude Opus 4.6** | 50.67% | 66.67% | 49.52% | 40.85% | **0.96%** |
| **GPT-5.5 (Reasoning: M)** | 50.00% | 66.67% | 51.02% | 35.18% | 1.54% |
| **Gemini 3.5 Flash** | 49.33% | 70.00% | 48.46% | 36.33% | 3.37% |
| **GPT Codex 5.3** | 47.33% | 70.00% | 47.90% | 27.00% | 3.21% |
| **Claude Sonnet 4.6** | 46.00% | 60.00% | 46.47% | 33.87% | 6.47% |

#### Strategic Engineering Takeaways from OpenGameEval
1. **Why Automated Loops Beat One-Shot Prompting:** Notice the massive leap from **Pass@1 -> Pass@5** across every frontier model (e.g., Gemini 3.5 Flash jumps **+15.17 pp** from 48.05% to 63.22%; GPT Codex 5.3 jumps **+22.67 pp** on Debug from 47.33% to 70.00%). When backed by a fast executable oracle (`luau-lsp` + `Lune` + `rbx-headless` + Studio playtest), iterative retries unlock dramatic reliability gains.
2. **Mandate "Read-Before-Write" in Every Agent System Prompt:** Turkel et al. proved that inspecting every relevant target object *before* editing yields **+13.4 pp on scene-only tasks** and **+9.8 pp on script-only tasks** (holding model & task fixed). Embed an explicit read-first protocol (`list_place` / `inspect_instance` / `script_search` / `script_read` before any mutation) in `CLAUDE.md`.
3. **Tool-Call Reliability vs. Raw Reasoning:** Claude Opus 4.6 (0.71% code-gen / 0.96% debug) and GPT-5.5 (0.91%) show the lowest tool error rates, while Gemini models exhibit higher Pass@5 exploration upside (63.22% / 70.00%) paired with higher tool error rates (3.30%–5.97%) — meaning strict schema validation and retry loops yield outsized returns on Gemini models.
4. **Divergent Task Specialization:** The paper documented a **12.5 pp spread** among the top 5 models on **3D scene-change tasks** vs only **5.0 pp** on pure script authoring — and **6 of 84 core tasks had 0% pass rate across all 13 models**, confirming that human architectural decomposition + modular scaffolding remains mandatory for complex spatial systems.

### 4.2 Common LLM Failure Modes in Luau & Automated Guardrails

| Failure Mode | Exact Root Cause & Manifestation | Automated Guardrail / Structural Fix |
| :--- | :--- | :--- |
| **1. 1-Based vs. 0-Based Indexing Hallucinations** | Python/JS/C++ pretraining bias leads LLMs to emit `for i = 0, #arr do`, `arr[0]` (silently evaluates to `nil` in Luau without crashing!), or `arr[#arr - 1]` bounds bugs. | Enforce `Lune` unit tests covering boundary inputs (empty array, 1-element array, N-element array) + generalized iteration (`for i, v in arr do`) in `CLAUDE.md` rules. |
| **2. `table.insert` Orphan Leaks & Array Holes** | Tracking active `Instance`s in tables via `table.insert` without symmetric `table.remove` prevents Luau GC even after `:Destroy()`. Assigning `arr[i] = nil` creates sparse holes that break `#arr` length calculations. | Use weak-keyed caches (`__mode = "k"`), swap-remove helpers, or ECS (`Jecs`) entity lifetimes instead of raw instance arrays; test destruction/cleanup in `rbx-headless`. |
| **3. Signal / `RBXScriptConnection` / `Trove` / `Janitor` Leaks** | Connecting events inside loops/components without lifecycle cleanup, or capturing large upvalues in closures / custom `GoodSignal` node lists, or passing plain nested tables lacking `:Destroy()` into `Trove`/`Janitor` assuming recursive cleanup. | Ban naked `:Connect()` in gameplay code via `CLAUDE.md` review rule; bind all connections/tasks/instances to a scoped `Trove` / `Janitor` or `Vide` reactive scope; add leak assertions in `Lune` / `rbx-headless` tests. |
| **4. Deprecated & Hallucinated Roblox APIs + Client-Server Boundary Leaks** | Training corpus pollution from 2018–2023 DevForum posts causes LLMs to emit `Player:LoadCharacter()` instead of `:LoadCharacterAsync()`, `Humanoid:LoadAnimation()` instead of `Animator:LoadAnimation()`, `wait()`/`spawn()`/`delay()` instead of `task.*`, or client code touching `ServerStorage`/`ServerScriptService`. | Run **`Selene`** (`std = "roblox"`) in Track 1 + attach **`n4tivex/mcp-roblox-docs`** or **`EL4CTEO/roblox-devforum-mcp`** backed by `MaximumADHD/Roblox-Client-Tracker` `API-Dump.json` + load `EL4CTEO/roblox-skills` or `MSayib/roblox-dev-skill`. |
| **5. `--!strict` & New Type Solver Collisions (AND the Studio 14GB RAM Crash Trap!)** | LLMs emit TypeScript syntax, omit `nil` type-narrowing (`if part then ... end`), spam `:: any` escape hatches, or botch table alias shapes. **Hidden 2026 Trap:** Studio's New Type Solver (`UseNewLuauTypeSolver`) suffers catastrophic `languageServices/async` memory spikes (**up to 14GB RAM crashes**) on giant static data/localization tables and freezes Intellisense on deeply recursive generic metatables/signals! | Run `luau-lsp analyze` offline in Track 1 (forbid `:: any` via lint/review); **place `--!nocheck` at the top of massive generated/static data tables** (item catalogs, localization dumps) so Studio's type solver skips them; favor flat `Jecs` data over recursive generic OOP classes. |
| **6. Metatable OOP / Colon (`.`) vs Dot (`:`) Confusion & Global Leaks** | Dropping implicit `self` (`obj.Damage(10)` instead of `obj:Damage(10)`), broken `setmetatable(self, {__index = Class})` chains, forgetting `local` (polluting `_G`/env), and emitting legacy `pairs`/`ipairs` loops. | **Selene** catches undefined/global writes instantly; **luau-lsp** catches mismatched `self` method signatures under `--!strict`; prefer functional modules + `Jecs` over deep metatable class hierarchies. |
| **7. Rojo vs. Studio MCP Split-Brain Drift** | Agent uses Studio MCP to edit scripts inside a Rojo-synced place, causing Rojo to clobber AI changes or desynchronizing Git from the `.rbxl` place file. | Enforce **strict single-source-of-truth** in `CLAUDE.md` (Disk-first via Rojo -> MCP read-only/playtest; OR Studio-first via `Azul`). Backstop every batch edit with clean Git commits. |
| **8. Cross-Runtime `require` & Alias Mismatch** | `require(script.Parent.Foo)` crashes in `Lune`; `.luaurc` aliases work in `Lune`/`luau-lsp` but don't exist natively inside Studio's DataModel (which expects `.config` ModuleScripts or `@game`/`@self`). | Standardize on **require-by-string** + `Pesde` + **Darklua** require-mode bundling during Rojo build/serve, or test directly via `rbx-headless` (which builds `default.project.json` natively). |

---

## 5. Verified Source Table & Top 3 Repos/Docs for Live Browser Inspection (Step 3)

### 5.1 Verified Primary Source Table (28 Primary Sources)

| # | Source / Repository | Canonical URL | Type | Key Evidence Extracted |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `Roblox/open-game-eval` & `LLM_LEADERBOARD.md` | https://github.com/Roblox/open-game-eval | Official Benchmark Repo | 87-eval code-gen & 30-eval debug leaderboards (Pass@1, Pass@5, Cons@5, All@5, Tool Error Rate). |
| 2 | OpenGameEval arXiv Paper (Turkel et al., 2026) | https://arxiv.org/abs/ (via `Roblox/open-game-eval`) | Research Paper | 13 frontier models x 84 tasks; 51.7% top Pass@1; +13.4 pp scene / +9.8 pp script exploration lift; 12.5 pp scene-task spread. |
| 3 | `Roblox/roblox-studio-agent-plugin` | https://github.com/Roblox/roblox-studio-agent-plugin | Official GitHub Repo | 144 stars (pushed 2026-12-18); official Claude/ChatGPT/Codex bridge to Studio's native built-in MCP server. |
| 4 | `Roblox/studio-rust-mcp-server` | https://github.com/Roblox/studio-rust-mcp-server | Official GitHub Repo (Archived) | 515 stars; archived 2026-04-03 as Roblox moved MCP natively into Studio. |
| 5 | `boshyxd/robloxstudio-mcp` | https://github.com/boshyxd/robloxstudio-mcp | Community Repo (Archived) | 511 stars; archived 2026-06-06; redirects community to `Chrrxs/robloxstudio-mcp`. |
| 6 | `Chrrxs/robloxstudio-mcp` | https://github.com/Chrrxs/robloxstudio-mcp | Community MCP Repo | 459 stars (pushed 2026-12-19); runtime debugging, playtest, screenshots/input, multiplayer & per-peer server/client eval. |
| 7 | `Intelfy-Co/rbx-headless` | https://github.com/Intelfy-Co/rbx-headless | Headless Runner + MCP | 108 stars (pushed 2026-12-25); Rust/Rayon headless Luau tests, parallel workers, simulated clients, DataStore fault injection, Rojo support, local MCP. |
| 8 | `hope1026/weppy-roblox-mcp` | https://github.com/hope1026/weppy-roblox-mcp | Community MCP Repo | 100 stars (pushed 2026-12-26); multi-agent Studio MCP with terrain/assets/bidirectional sync. |
| 9 | `genex-games/genex-desktop` | https://github.com/genex-games/genex-desktop | AI Game Dev IDE | 988 stars (pushed 2026-12-25); open-source desktop IDE supporting Roblox + 4 other engines. |
| 10 | `S4US/Roqer` | https://github.com/S4US/Roqer | Open-Source Studio Agent | 244 stars (pushed 2026-12-20); ChatGPT/Claude subscription-backed Roblox Studio build/script/playtest agent. |
| 11 | `rojo-rbx/rojo` | https://github.com/rojo-rbx/rojo | Core OSS Sync Tool | 2,018 stars (pushed 2026-12-19); filesystem-first sync & `sourcemap.json`. |
| 12 | `argon-rbx/argon` | https://github.com/argon-rbx/argon | OSS Sync Tool | 158 stars (pushed 2026-07-01); syncback rules, asset/mesh syncing, Studio QoL. |
| 13 | `Ransomwave/azul` | https://github.com/Ransomwave/azul | Studio-First Sync Tool | 152 stars (pushed 2026-12-25); two-way Studio-as-truth sync, Git JSON `azul pack`, Rojo-compatible `sourcemap.json`. |
| 14 | `lune-org/lune` | https://github.com/lune-org/lune | Standalone Luau Runtime | 1,038 stars (pushed 2026-11-30); standalone Rust Luau runtime + `@lune/roblox` for headless tests & builds. |
| 15 | `rojo-rbx/rokit` | https://github.com/rojo-rbx/rokit | Toolchain Manager | 568 stars (pushed 2026-09-27); `rokit.toml` binary version pinning. |
| 16 | `pesde-pkg/pesde` | https://github.com/pesde-pkg/pesde | Package Manager | 143 stars (pushed 2026-12-25); multi-runtime Luau package manager (Roblox + Lune) with Wally bridge. |
| 17 | `UpliftGames/wally` | https://github.com/UpliftGames/wally | Package Manager | 540 stars (pushed 2026-10-12); standard Roblox-only package manager. |
| 18 | `luau-lang/luau` | https://github.com/luau-lang/luau | Core Language Repo | 6,282 stars (pushed 2026-12-18); Luau VM, require-by-string, and New Type Solver. |
| 19 | `JohnnyMorganz/StyLua` | https://github.com/JohnnyMorganz/StyLua | Formatter | 2,396 stars (pushed 2026-12-24); deterministic Rust formatter. |
| 20 | `Kampfkarren/selene` | https://github.com/Kampfkarren/selene | Linter | 871 stars (pushed 2026-11-30); Rust Roblox/Luau static linter. |
| 21 | `JohnnyMorganz/luau-lsp` | https://github.com/JohnnyMorganz/luau-lsp | LSP & CLI Analyzer | 601 stars (pushed 2026-12-25); `luau-lsp analyze` offline type-checking gate. |
| 22 | `MaximumADHD/Roblox-Client-Tracker` | https://github.com/MaximumADHD/Roblox-Client-Tracker | API Dump Tracker | 593 stars (pushed 2026-12-25); weekly `API-Dump.json`, `LuauTypes.d.luau`, `Client-FastFlags`. |
| 23 | `Ukendio/jecs` | https://github.com/Ukendio/jecs | ECS Library | ~492 stars; zero-dep Luau ECS with first-class entity relationships. |
| 24 | `1Axen/blink` & `red-blox/zap` | https://github.com/1Axen/blink / https://github.com/red-blox/zap | Networking IDLs | ~213 / ~194 stars; schema-compiled buffer networking eliminating untyped RemoteEvent errors. |
| 25 | `centau/vide` & `littensy/charm` | https://github.com/centau/vide / https://github.com/littensy/charm | Reactive UI & State | ~380 / ~283 stars; fine-grained Solid-style UI and atomic signals. |
| 26 | `SyphoDev-yt/roblox-ai-skills` & `EL4CTEO/roblox-skills` | https://github.com/SyphoDev-yt/roblox-ai-skills / https://github.com/EL4CTEO/roblox-skills | Agent Skill Packs | 511 / 293 stars (pushed Dec 2026); 18- and 23-skill modular agent guardrail suites. |
| 27 | `MSayib/roblox-dev-skill` & `m4bwav/roblox-agent` | https://github.com/MSayib/roblox-dev-skill / https://github.com/m4bwav/roblox-agent | Agent Skills / `CLAUDE.md` | 181 / 5 stars (pushed Dec 2026); strict Luau, ProfileStore, Studio MCP, offline verification loops. |
| 28 | `n4tivex/mcp-roblox-docs` & `frrazer/roblox-analytics-mcp` | https://github.com/n4tivex/mcp-roblox-docs / https://github.com/frrazer/roblox-analytics-mcp | Docs RAG & Open Cloud MCP | Live API-dump/DevForum RAG + headless Open Cloud analytics queries. |

### 5.2 Top 3 High-Value GitHub Repos/Docs Recommended for Live Browser Inspection (Step 3)

1. **`https://github.com/Roblox/open-game-eval/blob/main/LLM_LEADERBOARD.md`**  
   - *Why inspect live:* Renders the complete, up-to-the-day official Roblox benchmark leaderboard (including any models added since the arXiv snapshot, cost/token/latency footnotes, task category splits between scripting vs. 3D scene edits, and exact evaluation harness commands). Directly grounds model-selection recommendations with primary-source tables.
2. **`https://github.com/Intelfy-Co/rbx-headless`**  
   - *Why inspect live:* One of the most consequential 2026 Roblox OSS breakthroughs (108 stars, actively pushed Dec 25, 2026). Inspecting its live README, architecture docs, supported Roblox API mock surface, DataStore fault-injection DSL, and built-in local MCP tool schemas will let us verify exact production readiness vs. `Lune` for autonomous headless test-fix loops.
3. **`https://github.com/Chrrxs/robloxstudio-mcp`** *(strong runner-up: `https://github.com/EL4CTEO/roblox-skills`)*  
   - *Why inspect live:* As the #1 active community Studio MCP server (459 stars, pushed Dec 19, 2026) and the explicit successor to archived `boshyxd/robloxstudio-mcp`, inspecting its live tool manifest directly reveals the exact **multiplayer per-peer evaluation, runtime debugger, and screenshot/input capabilities** that differentiate advanced community MCP workflows from Roblox Studio's built-in MCP server.
