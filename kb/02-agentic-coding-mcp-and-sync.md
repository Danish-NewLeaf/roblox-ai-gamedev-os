# 02 — Agentic Coding, Studio MCP, Single-Writer Sync & OpenGameEval Science

```yaml
pillar: 02-agentic-coding-mcp-and-sync
last_verified: 2026-12-26
primary_sources_count: 45
```

## TL;DR Paradigm Shift

The 2025 era of brittle third-party MCP wrappers and single-shot "vibe coding" inside Roblox Studio ended in 2026. Both pioneering standalone MCP servers—**`Roblox/studio-rust-mcp-server`** (515★, archived Apr 3, 2026) and **`boshyxd/robloxstudio-mcp`** (511★, archived Jun 6, 2026)—are dead. They have been replaced by a **three-layer, empirically validated engineering stack**:

1. **Official Built-In Studio MCP + Headless Early Access + Specialized Community MCPs:** Roblox embedded a **51-tool, 17-skill MCP server** directly inside Studio with stateless `studio_id` routing and keyless `open_cloud_invoke`, then launched **Headless Roblox Studio MCP** (Dec 18, 2026, -58–59% RAM). Where native MCP stops, **`Chrrxs/robloxstudio-mcp`** (459★) covers 1–8 peer live `require`-cache debugging and Linux/Wine, while **`Intelfy-Co/rbx-headless`** (108★) delivers 34 ms headless multi-client/fault-injection testing via an 18-tool local MCP.
2. **The Single-Writer Sync Law:** Concurrent edits from Rojo and Studio MCP (or multi-user Argon + Team Create) silently corrupt scripts. Production teams enforce one script writer—**Disk-First (`Rojo` or Official `Script Sync`)** with Studio MCP restricted to inspection/3D/playtesting, OR **Studio-First (`Azul`)**—never two writers on the same script.
3. **Context Engineering & Multi-Model Routing Beat Prompt Tweaks (`Roblox/open-game-eval`, `arXiv:2610.02563v1`):** Even the #1 frontier model tops out at **50.34% Pass@1** (expanded 87-eval code-gen) with an **up to ~31pp+ reliability drop** between multi-sample Pass@5 and 5-for-5 consistency (`All@5`). Reading reference scripts before editing adds **+17.8pp**, observing target instances adds **+13.4pp scene / +9.8pp script**, and top-5 models solve **disjoint task subsets** (**58/84 union vs 27/84 intersection**)—making read-first enforcement, fast executable verifiers, AST token slicing, and sequential QA -> fixer handoffs non-negotiable.

---

## Mental Model & Architecture

```mermaid
flowchart TD
    A["Coding Agent (Claude Code / Codex / Cursor / Antigravity)"] --> B["Read-Only Grounding Layer (n4tivex/mcp-roblox-docs + EL4CTEO/roblox-devforum-mcp)"]
    A --> C["Single-Writer Sync Boundary (NEVER 2 Writers on Same Script)"]
    C --> D["Option A: Disk-First (Rojo 2018-star or Official Script Sync + Git)"]
    C --> E["Option B: Studio-First Two-Way (Azul 152-star + azul pack JSON)"]
    D --> F["Track 1 Headless Exoskeleton (luau-lsp + Selene + StyLua + rbx-headless 34ms MCP)"]
    F --> G["Track 2 Live Engine Verification (Official Studio MCP 51 tools / Headless ZHeadlessDaemon / Chrrxs 1-8 Peer)"]
    E --> G
    G --> H["Sequential QA Handoff (Read-Only QA Agent -> Defect Spec -> Single Fixer Agent)"]
    H --> I["Keyless Open Cloud & TC Publish (open_cloud_invoke / SavePlaceAsync SaveWithoutPublish=false)"]
```

---

## Verified Systems, Techniques & Hard Numbers

### 1. Official Built-In Roblox Studio MCP Server (51 Tools + 17 Skills)

```yaml
status: ADOPT
verification: L3
leverage: Critical
mobile_risk: Low (dev-time tooling)
last_verified: 2026-12-26
replaces: Roblox/studio-rust-mcp-server (archived Apr 3, 2026), boshyxd/robloxstudio-mcp (archived Jun 6, 2026)
```

- **Architecture & Parity (`#4474643`, `#4820583`, `#4998177`, `Roblox/roblox-studio-agent-plugin` 144★ pushed Dec 18, 2026):** Embedded natively inside Roblox Studio (`Assistant -> ... -> MCP Servers -> Enable Studio as MCP server`) with full 1:1 tool parity with Studio Assistant (**51 live-verified tools** + **17 official skills** via `list_roblox_skills` / `get_roblox_skill`, covering Server Authority, MicroProfiler, SceneAnalysis, Network Simulator, Device Simulator, Unit Tests, Configs/Experiments, Analytics, Open Cloud, Plugins, and UGC Validation).
- **Stateless `studio_id` Multi-Agent Routing (`#4820583`, Aug 19, 2026):** Replaced stateful global `set_active_studio` with explicit `studio_id` parameters and Place ID exposure in `list_roblox_studios`, preventing cross-window command leakage across concurrent agent sessions.
- **Keyless `open_cloud_invoke` & Dec 18 Header Fix (`#5035761`, `create.roblox.com/docs/studio/mcp-open-cloud`):** External LLMs invoke **350+ Open Cloud endpoints across 27 categories** (Assets 89, Groups 39, Localization 34, Analytics 29, Accounts 27, Matchmaking 23, Studio 20, Avatars 13, Advertising 12, Affiliate Links 12, Creator Store 10, Notifications 9, Badges 8, Friends 8, Interactions 8, Commerce 7, Metadata 7, Universes 7, Data/Memory Stores 6, Inventories 6, Observability 5, Generative AI 4, Research 4, Team Create 4, Places 3, Service Efficiency 3, Thumbnail Personalization 2) governed by per-game, account-persisted **MCP Permissions** with **zero raw API key exposure**. A **Dec 18, 2026 patch** fixed the `open_cloud_invoke` **4,480-character `x-api-key` header overflow**.
- **Built-In Visual & Playtest Loop (`#4998177`, Nov 20, 2026):** `start_stop_play` (supports Edit-time mutation while Play is running), `get_console_output`, `screen_capture` (custom camera coords), `video_capture`, `user_keyboard_input`, `user_mouse_input` (clicks `plugin_gui_id` widgets), `character_navigation`, `save_place` (with version notes), and `submit_feedback`.
- **Assistant BYOK & Planning Mode (`/plan`, `#4415631`, `#4580715`, `#4566767`):** Studio Assistant supports BYOK frontier keys (e.g., Claude), structured `/plan` approval modals, and a context-isolated Playtest Subagent—though practitioners (`#4580715`, `#4566767`) note native Assistant base models still trail external Claude Code / Codex over MCP on complex architectures and nuanced playtest UI navigation.

---

### 2. Headless Roblox Studio MCP Early Access (`ZHeadlessDaemon`)

```yaml
status: TRIAL
verification: L2
leverage: High (parallel local agent builds & CI-adjacent verification)
mobile_risk: Low (dev-time tooling)
last_verified: 2026-12-26
replaces: Heavy multi-window GUI Studio sessions for parallel agent runs
```

Opened December 18, 2026 (`#5038555`, Staff `@ThisMightGetLoud`, `@crowsegg`, `@DevOdysseus`):
- **Channel & Launch Spec:** `ZHeadlessDaemon` channel, build **`0.752.400.7521754+`**, invoked via `--headless` with `-placeId` or `-localPlaceFile`, bridged via `StudioMCP --stdio` using desktop Studio credentials. **1 headless process = 1 place (`studio_id`)**, enabling parallel local multi-place agent builds on **Windows and macOS** (*Linux not yet supported*; Staff `@yipiokay` replied *"Stay tuned"*).
- **Verified Resource Benchmarks (`MorningForge` #78, confirmed by Staff `@crowsegg`):**
  - **Peak RAM:** **~1,405–1,436 MiB** vs **~3,431–3,445 MiB** GUI Studio (**58–59% reduction**; ~1,014–1,027 MiB play RAM prior to capture).
  - **CPU Render Snapshot:** **~0.81–1.00 ms** vs **~3.34–3.80 ms** GUI Studio.
  - **Trade-offs:** On-demand rendering makes the first capture **~3× slower (~1.30–1.40 s)** with slightly flatter Neon bloom.
- **Disabled Features & Hard Operational Rules:**
  - **Disabled:** `ChangeHistoryService` (no undo stack—commit to Git first!), `TeleportService`, `StudioTestService`, `DeviceEmulators`, `HttpService:GetSecret`, and interactive plugin UI prompts.
  - **Viewport & Video Limits:** Fixed **1920×1080** viewport (device emulation planned per `crowsegg`); **`video_capture` caps at 30 seconds**.
  - **Save & Teardown Traps:** Attribute-only edits return `NotNeeded` on `save_place`; **killing the process instead of calling `close_place` permanently loses unsaved edits**; after closing a Team Create session, agents **must wait 30 seconds** before reopening the same Team Create place.
- **Hidden Team Create Publish Command (Dec 25, 2026, Staff `@DevOdysseus`):** Publish an existing Team Create place programmatically from MCP today by invoking `execute_luau` in the **Edit** DataModel:
  ```lua
  game:GetService("AssetService"):SavePlaceAsync({SaveWithoutPublish = false})
  ```

---

### 3. Specialized Community & Headless MCP Ecosystem (`Chrrxs`, `rbx-headless`, Docs RAG)

```yaml
status: ADOPT
verification: L2
leverage: Critical (multiplayer debug, 34ms fault-injection tests, zero API hallucination)
mobile_risk: Low (dev-time tooling)
last_verified: 2026-12-26
replaces: Archived boshyxd/robloxstudio-mcp, manual multiplayer Studio launches, stale LLM API memory
```

| MCP Server | Stars / License / Push | Core Capabilities Beyond Official Built-In MCP | Recommended Role |
| :--- | :--- | :--- | :--- |
| **[Chrrxs/robloxstudio-mcp](https://github.com/Chrrxs/robloxstudio-mcp)** | **459★** · MIT · Dec 19, 2026 (`L2` code-verified) | 51 tools over local HTTP/WS (`127.0.0.1:58741` + auth token). **1–8 client `multiplayer_playtest`** with OS-level PID/window teardown; live `eval_server_runtime` / `eval_client_runtime` sharing the game's live **`require` cache** (with `wait_until` polling); **non-pausing conditional breakpoints / logpoints** on `edit`/`server`/`client-N`; per-peer `get_runtime_logs`, `capture_script_profiler`, `capture_micro_profiler`, `get_memory_breakdown`, `set_network_profile`, `capture_device_matrix`; **Native Linux under Wine**; **`--compact` & `--defer-tools`** (<26,000 chars vs 53,552); read-only `@chrrxs/robloxstudio-mcp-inspector`. | **ADOPT** alongside Official MCP for multiplayer replication debugging, live `require`-cache inspection, Linux/Wine devs, and token-compact schemas. |
| **[Intelfy-Co/rbx-headless](https://github.com/Intelfy-Co/rbx-headless)** | **108★** · MIT · Dec 25, 2026 (`v0.6.1`, Rust/Rayon, `L2` code-verified) | Zero Studio install/login; **34 ms median** vs 2.80 s Studio launch (M4 Pro); **100% API surface coverage** vs Studio `0.751.0` dump (Dec 22, 2026: `1602/1602` methods/events/callbacks across 473 classes, `2477/2477` properties, `3684/3684` enum items). Builds Rojo `default.project.json` natively; full `DataStoreService`/`MemoryStoreService`/`HttpService` fault injection (`errorRate`, `latencyMs`, `outage`, `budget`, `failNext`). **Built-in 18-tool local MCP (`rbx-headless mcp`)**: up to 8 concurrent sessions, **16 named snapshots & 1,024 steps/branch** (`snapshot_state`/`restore_state` time-travel debugging), `spawn_player`, `disconnect_player`, `simulate_action`, `advance_time`, `configure_datastore`, `take_screenshot`, `record_sound`, `get_errors`. | **ADOPT** as Track 1 autonomous test/CI engine for server logic, economy, DataStore resilience, and sub-second agent verification loops. See [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md). |
| **[n4tivex/mcp-roblox-docs](https://github.com/n4tivex/mcp-roblox-docs)** & **[EL4CTEO/roblox-devforum-mcp](https://github.com/EL4CTEO/roblox-devforum-mcp)** | Active 2026 (`L1` / `L2` via `MaximumADHD/Roblox-Client-Tracker` 593★) | Live RAG over weekly `API-Dump.json`, `LuauTypes.d.luau`, `Client-FastFlags`, Creator Docs, and DevForum engine-bug reports. | **ADOPT** as read-only grounding layer to eliminate deprecated API hallucinations and avoid chasing live engine bugs. |
| **[hope1026/weppy-roblox-mcp](https://github.com/hope1026/weppy-roblox-mcp)** & Open Cloud MCPs (`frrazer/roblox-analytics-mcp` 2★, `frrazer/roblox-devproducts-mcp`, `Petri-Hub/roblox-assets-mcp`) | 100★ (Dec 26, 2026) / Active 2026 (`L1`) | Multi-agent terrain/asset/multi-place helpers; standalone headless Open Cloud MCPs when running CI outside Studio. | **ASSESS / TRIAL** for headless ops without Studio. |

---

### 4. The Single-Writer Sync Law (`Script Sync` vs. `Rojo` vs. `Azul` vs. `Argon`)

```yaml
status: ADOPT
verification: L2
leverage: Critical
mobile_risk: None
last_verified: 2026-12-26
replaces: Dual-writer Rojo+MCP script edits, multi-user Argon+Team Create, raw copy-paste from chat
```

**The Law:** Exactly **one** authority may write `.luau` scripts at any time. Violating this rule causes **Split-Brain State Drift**—either disk sync silently clobbers Studio MCP edits on the next save, or Studio DataModel diverges silently from Git.

| Sync Strategy | Source of Truth | Ideal Use Case | Verified Strengths | Verified Traps & Limits |
| :--- | :--- | :--- | :--- | :--- |
| **Disk-First: `Rojo` (`rojo-rbx/rojo`, 2,018★) + Studio MCP (Read/Verify Only)** | **Disk / Git** | Production teams, CI/CD, `rbx-headless` / `Lune` / `luau-lsp` Exoskeleton | Full Git PRs, deterministic `sourcemap.json`, native `rbx-headless` support, zero script-sync corruption. | Must forbid MCP script writes in `AGENTS.md`. Partially-managed Rojo mini-places wipe locally added non-script instances (e.g., `RemoteEvent`) when pulling assets from Team Create (`#4711504`). |
| **Disk-First: Official `Script Sync` + Built-In Studio MCP** | **Studio-mirrored Local Disk** | Solo / rapid-iteration AI builds without Rojo config overhead | Native Studio feature; eliminates MCP whole-file token burn (agents read/edit local `.luau` fast with Git rollback) while MCP handles Explorer, GUI, and playtesting (*MrWonderHow*, *ScriptedOcean*). | Less flexible than `default.project.json` for complex monorepos, Darklua builds, or multi-target Pesde/Lune workspaces. |
| **Studio-First: `Azul` (`Ransomwave/azul`, 152★, pushed Dec 25, 2026) + Studio MCP** | **Roblox Studio (Two-Way)** | 3D-heavy, Studio-centric builders letting agents edit scenes & scripts live | Flips Rojo: Studio is truth, mirrored two-way to disk; `azul pack` produces Git-mergeable JSON; generates Rojo-compatible `sourcemap.json` for `luau-lsp`. | Smaller ecosystem than Rojo; requires disciplined place-file commit hygiene. |
| **`Argon` (`argon-rbx/argon`, 158★) + Team Create** | **Dual-Writer Conflict (`HOLD` on TC)** | Single-user offline mesh/asset sync only | Built-in syncback rules and asset/mesh syncing. | **`HOLD` with Team Create (`#3775272`):** Multi-user Argon + Team Create triggers deterministic stale & **truncated script corruption** (typing `"hello"` syncs `"hell"`). |

---

### 5. `Roblox/open-game-eval` Empirical Science (`arXiv:2610.02563v1`)

```yaml
status: ADOPT
verification: L2
leverage: Critical (governs prompt/agent architecture & model routing)
mobile_risk: None
last_verified: 2026-12-26
replaces: Unverified AI coding myths ("Turnstone", "BloxBench"), blind single-shot edit prompts
```

> **Benchmark Myth Check:** **Turnstone** (`myturnstone.ai`) is a project-management/devlog desktop app, *not* a Luau coding benchmark; **BloxBench** has no verified standardized 2026 empirical leaderboard. **`Roblox/open-game-eval`** (`arXiv:2610.02563v1`, Oct 1, 2026, MIT) is the sole canonical stateful benchmark executing agents inside live Roblox Studio with dual executable verifiers (`check_scene` + `check_game`) and an 8-tool separated observation/mutation action space.

#### Official Live Leaderboard — Expanded Code-Gen (87 Evals, `LLM_LEADERBOARD.md`)

| Model | Pass@1 | Pass@5 | Cons@5 (`>=3/5`) | All@5 (`5/5`) | Avg Tool Error Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Claude Fable 5** | **50.34%** | 62.07% | **51.09%** | **39.52%** | 1.40% |
| **Claude Opus 4.6** | 48.05% | 59.77% | 48.05% | 38.28% | **0.71%** |
| **Gemini 3.5 Flash** | 48.05% | **63.22%** | 49.03% | 33.86% | 3.30% |
| **Gemini 3 Flash Preview** | 47.82% | 60.92% | 48.84% | 35.12% | 5.51% |
| **Claude Opus 4.7** | 43.45% | 58.62% | 43.45% | 32.18% | 1.33% |
| **GPT-5.5 (Reasoning: M)** | 40.69% | 56.32% | 40.13% | 30.62% | 0.91% |
| **GPT-5.4 (Reasoning: M)** | 40.23% | 55.17% | 40.00% | 29.02% | 1.81% |

#### Official Live Leaderboard — Debug Evals (30 Evals, `LLM_LEADERBOARD.md`)

| Model | Pass@1 | Pass@5 | Cons@5 (`>=3/5`) | All@5 (`5/5`) | Avg Tool Error Rate |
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

#### Four Causal Engineering Laws Proven by `arXiv:2610.02563v1` (84 Core Tasks × 13 Models × 16 Attempts)
1. **Read Reference Scripts First = `+17.8pp`:** Fixed-effects regressions prove reading all dependency/reference scripts before editing boosts pass rate by **+17.8pp** (`none -> full`, `+8.3pp/SD`).
2. **Observe Target Instances Before First Mutation = `+13.4pp` Scene / `+9.8pp` Script:** Inspecting the exact target instances prior to modifying DataModels lifts scene tasks by **+13.4pp** (`+6.4pp/SD`) and script tasks by **+9.8pp** (`+4.3pp/SD`). Generic undirected wandering fails (**+1.2pp** controlling for dependency coverage vs **+3.9pp** targeted coverage).
3. **Disjoint Top-5 Model Union -> Multi-Model Routing:** Top-5 core models all cluster at ~50.6–51.7% Pass@1 yet solve **disjoint subsets**: **union = 58/84 (69.0%) vs intersection = 27/84 (32.1%)**, with a **12.5pp spread** on scene-change tasks vs **5.0pp** on scripting. Specifically, **`Gemini 3.1 Pro` ranks #1 on scripting / #8 on scene**, whereas **`Claude Opus 4.8` ranks #1 on scene / #5 on scripting**. Route **3D scene/hierarchy mutations** to Claude Opus/Fable (ultra-low 0.71%–1.40% tool error) and **script generation/debugging retries** to Gemini 3.1 Pro / 3.5 Flash or Claude Fable behind deterministic verifiers. *(6/84 complex multi-system tasks scored 0% across all 13 models × 16 runs—proving human architectural decomposition remains mandatory.)*
4. **The Reliability / Consistency Gap (~24–31pp+):** Multi-sample ceiling vastly outpaces single-pass consistency (core top model **63.7% Pass@5 -> 39.4% All@5**; expanded Gemini 3.5 Flash **63.22% -> 33.86%**; debug GPT Codex 5.3 **70.00% -> 27.00%**, **43.0pp** drop; paper-wide consistency gap highlighted at **~31pp**). Never trust single-shot generation—always gate commits with automated retries inside Track 1 (`luau-lsp` + `rbx-headless`) and Track 2 (Studio playtest).

---

### 6. Token-Burn Engineering & Context Slicing

```yaml
status: TRIAL
verification: L1
leverage: High (93% token reduction potential; prevents $100+/mo quota lockouts)
mobile_risk: None
last_verified: 2026-12-26
replaces: Whole-file MCP dumps, unbounded workspace scrapes, monolithic single-chat sessions
```

- ***Eternal Blossom* 6.7B Tokens/Month Warning (`r/aigamedev/1ypkbnt`, `L0`/`L1`):** Shipping ~225 scripts / ~170,000 lines of Luau in 1 month on Claude Max (Git + Rojo + Studio MCP + ~130 automated cloud tests/push) consumed **~6.7 billion tokens** (mostly prompt-cache reads) plus **~21 million output tokens**. Without strict prompt caching, scoped sessions, and local file sync, agentic Roblox repos trigger $100+/month overages and weekly quota walls (`L1`).
- **Tree-Sitter AST Symbol Slicing (`r/LLMDevs/1vnlihu`, `L0` — `ASSESS`):** Replacing whole-file reads with a Tree-sitter AST symbol-retrieval MCP cut consumption by **2.1 million tokens (~93%)** on a **164k-token** Roblox codebase. *(Single-source benchmark; verify locally before standardizing.)*
- **Scoped Search & Compact Tool Manifests (`#3707071`, `Chrrxs`, `#4988062`, `L1`):**
  - Never issue unscoped "list/read all scripts" calls—they pull Roblox `CoreScripts` and immediately blow up context windows (`#3707071`). Always scope to `ServerScriptService`, `ReplicatedStorage`, `StarterPlayer`, `StarterGui`, `Workspace`.
  - Pass `--compact` and `--defer-tools` on `Chrrxs/robloxstudio-mcp` to cut tool-definition prompt overhead from **53,552 chars -> <26,000 chars**.
  - Split project rules into a concise root `AGENTS.md`/`CLAUDE.md` plus micro-scoped task skills (`ui-skill`, `datastore-skill`, or audited community packs like `SyphoDev-yt/roblox-ai-skills` [511★], `EL4CTEO/roblox-skills` [293★], `MSayib/roblox-dev-skill` [181★], `m4bwav/roblox-agent` [5★]).

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

| Severity / Action | Anti-Pattern or Verified Failure Mode | Exact Failure Mechanism & Evidence | Mandatory Mitigation |
| :--- | :--- | :--- | :--- |
| **`HOLD` / MALWARE RISK** | **Installing Obfuscated or Off-Store Paid MCP Plugins (`Hawknet`, `#4308613`)** (`L1`) | Security audit by `@WinnersTakesAll` (48 likes) exposed obfuscated Luau calling `loadstring`, `getfenv`, and `require` plus unsigned binary downloads. | **STRICT `HOLD`.** Use only Official Built-In Studio MCP or audited MIT open-source repos (`Chrrxs/robloxstudio-mcp`, `Intelfy-Co/rbx-headless`). Never run obfuscated plugins or thin credit/browser-DOM wrappers (`ZeroScript-Free`) on production/DevEx accounts. |
| **`HOLD` / DATA CORRUPTION** | **Concurrent Rojo + MCP Script Edits OR Multi-User Argon + Team Create** (`#3775272`, `L1`) | Dual writers cause silent overwrites and Git-vs-DataModel split-brain; multi-user Argon against Team Create truncates characters (`"hello"` -> `"hell"`). | Enforce the **Single-Writer Sync Law** in `AGENTS.md`. Never let Rojo/Script Sync and Studio MCP edit the same `.luau` file; never run Argon on shared Team Create. |
| **`HOLD` / RACE CONDITION** | **Parallel Write-Enabled Subagents Editing One Place** (`r/robloxgamedev/1yegta2`, `L1`) | Parallel mapper/implementer/QA agents mutating overlapping scripts or Explorer trees corrupt hierarchy state and clobber fixes. | Use **Sequential Read-Only QA -> Single Fixer**: QA subagent runs playtests & outputs a read-only defect report -> one fixer agent patches & commits -> re-verify. Isolate parallel agents onto separate local `.rbxl` copies or separate Headless `studio_id` processes. |
| **`HOLD` / BLIND EDITS** | **Mutating Scripts/Scenes Without Prior Read & Inspection** (`arXiv:2610.02563v1`, `L2`) | Costs **-17.8pp** (skipping reference scripts) and **-13.4pp scene / -9.8pp script** (skipping target instance inspection). | Hard-gate every agent workflow on `search_game_tree` -> `inspect_instance` -> `script_grep`/`script_read` BEFORE the first mutation. |
| **OPERATIONAL BUG** | **Studio MCP OTA `Assistant.rbxm` Corruption & Launch Startup Race** (`#4849787`, `#4858349`, `#4896239`, `#4648112`, `L2`) | (1) Huge places / high tool volume corrupt `Assistant.rbxm` (`name: null`, `Target is not reachable`); (2) Place opening (~1.2s) faster than `sabuiltin_Assistant.rbxm` (~1.8s) causes silent attach failure; (3) Claude Code 2.1.281+ protocol handshake break; (4) Windows `&` username crashes `mcp.bat`; (5) Codex locks Studio camera away from `Fixed` (`#4998177`). | Follow the exact **Recovery Runbook** in Pattern 3 below (delete OTA `Assistant.rbxm` & restart Studio **twice**; macOS wipe `AssistantSettings`; `MCP_PROTOCOL_NEGOTIATION=legacy claude`; reset `workspace.CurrentCamera.CameraType = Enum.CameraType.Fixed` in `AGENTS.md`). |
| **OPERATIONAL BUG** | **Killing Headless Studio Without `close_place` or Immediate TC Reopen** (`#5038555`, `L2`) | Force-killing headless Studio drops unsaved edits; attribute-only edits return `NotNeeded` on `save_place`; reopening Team Create within **30 seconds** fails. | Always invoke `save_place` (or `AssetService:SavePlaceAsync({SaveWithoutPublish = false})` for TC publish) -> `close_place` -> wait **>= 30s** before re-attaching to the same Team Create place. |

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1: OpenGameEval-Aligned Read-First MCP Sequence (Maximizes +17.8pp / +13.4pp Lift)

```text
# Mandatory 5-Step Agent Protocol (embed in AGENTS.md / CLAUDE.md)
1. DISCOVER (Read-Only):
   - list_roblox_studios() -> lock explicit studio_id
   - search_game_tree(studio_id, root="Workspace", query="<target>")
   - inspect_instance(studio_id, path="<exact_target_path>")
   - script_grep(studio_id, query="<symbol>", scope="ServerScriptService,ReplicatedStorage,StarterPlayer")
   - script_read(...) on EVERY referenced dependency script before planning (+17.8pp!)
2. GROUND (Zero API Hallucination):
   - Query mcp-roblox-docs / roblox-devforum-mcp or get_best_practices() for modern 2026 APIs
3. EDIT (Single-Writer Law):
   - Disk-First (Rojo / Script Sync): edit local .luau files ONLY; NEVER call multi_edit on Rojo scripts
   - Studio-First (Azul / 3D instances): mutate DataModel via MCP, then run `azul pack` / Git commit
4. VERIFY TRACK 1 (34ms Headless):
   - Run luau-lsp analyze -> selene -> stylua --check -> rbx-headless tests/ --jobs 8
5. VERIFY TRACK 2 (Live Studio Sequential QA -> Single Fixer):
   - start_stop_play(mode="play") -> user_keyboard_input / character_navigation
   - get_console_output() + screen_capture() (inspect image) -> start_stop_play(mode="stop")
   - Reset CurrentCamera.CameraType = Fixed if modified
```

### Pattern 2: Headless Studio MCP Launch, Safe TC Publish & `rbx-headless` Local MCP Config

```json
// Example external agent mcpServers config pairing Official Studio MCP + Chrrxs + rbx-headless
{
  "mcpServers": {
    "roblox-studio-official": {
      "command": "StudioMCP",
      "args": ["--stdio"]
    },
    "roblox-multiplayer-debug": {
      "command": "node",
      "args": ["/path/to/Chrrxs-robloxstudio-mcp/dist/index.js", "--compact", "--defer-tools"]
    },
    "rbx-headless-tests": {
      "command": "rbx-headless",
      "args": ["mcp"]
    }
  }
}
```

```powershell
# Launch Headless Studio (ZHeadlessDaemon 0.752.400.7521754+, 1 process = 1 place)
RobloxStudioBeta.exe --headless -localPlaceFile "C:\RobloxDev\MyGame\game.rbxl"

# Protocol negotiation fallback if Claude Code client handshake breaks (#4896239)
$env:MCP_PROTOCOL_NEGOTIATION = "legacy"; claude
```

```lua
-- Hidden Dec 25, 2026 Team Create Publish via Official MCP execute_luau (Edit DataModel ONLY)
-- Always follow with close_place() and wait >= 30s before reopening Team Create (#5038555)
local AssetService = game:GetService("AssetService")
AssetService:SavePlaceAsync({ SaveWithoutPublish = false })
```

### Pattern 3: Official Staff Recovery Runbook for Studio MCP OTA Corruption & Startup Race

```powershell
# Windows: Fix OTA Assistant.rbxm corruption ("name: null" / "Target is not reachable", #4849787)
# 1. Close all Roblox Studio instances cleanly
$otaPlugin = Join-Path $env:LOCALAPPDATA "Roblox\OTAPlugins\Deployed\BuiltInStandalonePlugins\Assistant.rbxm"
if (Test-Path $otaPlugin) { Remove-Item -Force $otaPlugin }
# 2. Launch Roblox Studio -> wait for OTA re-download -> Close -> Launch Roblox Studio a SECOND time.
```

```bash
# macOS: Fix OTA corruption (#4849787) and Startup Race (#4858349) per Staff @yohooyohoo & @Urukeli
killall RobloxStudio
rm -f ~/Library/Roblox/OTAPlugins/Deployed/BuiltInStandalonePlugins/Assistant.rbxm
rm -rf ~/Library/Roblox/AssistantSettings/
# Reopen Roblox Studio twice and re-enable Studio MCP in Assistant Settings.
```

---

## Primary Citations & Cross-References

### Primary External Sources (All Verified 2025–2026)
- **Official Studio MCP, Headless Early Access, Open Cloud 350+ APIs & OTA Fixes:** https://devforum.roblox.com/t/early-access-program-headless-roblox-studio-mcp/5038555 | https://devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761 | https://devforum.roblox.com/t/studio-mcp-server-updates-video-capture-saveplace-and-submitfeedback/4998177 | https://devforum.roblox.com/t/studio-mcp-multi-agent-improvements-and-connected-ai-clients/4820583 | https://devforum.roblox.com/t/assistant-updates-studio-built-in-mcp-server-and-playtest-automation/4474643 | https://devforum.roblox.com/t/studio-mcp-server-updates-and-external-llm-support-for-assistant/4415631 | https://devforum.roblox.com/t/announcing-planning-mode-for-roblox-assistant/4580715 | https://devforum.roblox.com/t/studio-beta-studio-assistant-mcp-playtest-agent/4566767 | https://create.roblox.com/docs/studio/mcp-open-cloud | https://create.roblox.com/docs/studio/mcp | https://github.com/Roblox/roblox-studio-agent-plugin
- **MCP Incident & Recovery Reports:** https://devforum.roblox.com/t/mcp-server-has-trouble-connecting-to-huge-places/4849787 | https://devforum.roblox.com/t/studio-windows-sometimes-fail-to-connect-to-mcp-when-place-opens-before-assistant/4858349 | https://devforum.roblox.com/t/roblox-studio-mcp-works-up-to-claude-code-21280-broken-from-21281/4896239 | https://devforum.roblox.com/t/studio-mcp-play-mode-tools-fail-with-target-is-not-reachable-on-vscode/4648112 | https://devforum.roblox.com/t/we-built-a-full-game-with-2-people-using-ai-in-studio-heres-the-tool/4308613
- **Archived & Active Community / Headless / Docs MCPs:** https://github.com/Roblox/studio-rust-mcp-server | https://github.com/boshyxd/robloxstudio-mcp | https://github.com/Chrrxs/robloxstudio-mcp | https://github.com/Intelfy-Co/rbx-headless | https://github.com/n4tivex/mcp-roblox-docs | https://github.com/EL4CTEO/roblox-devforum-mcp | https://github.com/MaximumADHD/Roblox-Client-Tracker | https://github.com/hope1026/weppy-roblox-mcp | https://devforum.roblox.com/t/v260-roblox-studio-mcp-speed-up-your-workflow-by-letting-ai-read-paths-and-properties/3707071
- **Single-Writer Sync Tooling (Script Sync, Rojo, Azul, Argon):** https://github.com/rojo-rbx/rojo | https://github.com/Ransomwave/azul | https://github.com/argon-rbx/argon | https://devforum.roblox.com/t/argon-team-create-sync-issues-with-vs-code-delayedincomplete-updates/3775272 | https://devforum.roblox.com/t/how-to-approach-team-based-partially-managed-rojo/4711504 | https://m.youtube.com/watch?v=MG82sIbFsdc | https://www.youtube.com/watch?v=Rn24BdhSedE
- **`Roblox/open-game-eval` Empirical Science:** https://arxiv.org/html/2610.02563v1 | https://github.com/Roblox/open-game-eval | https://github.com/Roblox/open-game-eval/blob/main/LLM_LEADERBOARD.md | https://about.roblox.com/newsroom/2025/12/opengameeval-benchmark-agentic-ai-assistants-roblox-studio | https://openreview.net/forum?id=dxOUbLWpGk
- **Token-Burn Engineering, Multi-Agent Collision & Skill Packs:** https://www.reddit.com/r/aigamedev/comments/1ypkbnt/claude_max_connects_to_roblox_studio_through_mcp/ | https://www.reddit.com/r/LLMDevs/comments/1vnlihu/i_built_a_roblox_game_with_claude_code_and/ | https://www.reddit.com/r/robloxgamedev/comments/1yegta2/discussion_wiring_ai_coding_agents_into_roblox/ | https://devforum.roblox.com/t/claude-optimization/4988062 | https://github.com/SyphoDev-yt/roblox-ai-skills | https://github.com/EL4CTEO/roblox-skills | https://github.com/MSayib/roblox-dev-skill | https://github.com/m4bwav/roblox-agent

### Internal Cross-References
- Core Radar & Governance: [README.md](../README.md) · [ENLIGHTENMENT.md](../ENLIGHTENMENT.md) · [AGENTS.md](../AGENTS.md) · [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [changelog.md](../radar/changelog.md)
- Companion Manuals: [01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md) · [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md) · [06-runtime-ai-economics-and-safety.md](./06-runtime-ai-economics-and-safety.md) · [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md) · [08-anti-slop-growth-monetization-and-matrices.md](./08-anti-slop-growth-monetization-and-matrices.md)
- Operational Playbooks & Skill: [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md) · [autonomous-qa-loop.md](../playbooks/autonomous-qa-loop.md) · [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [live-refresh-protocol.md](../playbooks/live-refresh-protocol.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
