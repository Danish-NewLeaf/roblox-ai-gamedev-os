# 07 — Autonomous QA, Chaos Testing & Closed-Loop LiveOps

```yaml
pillar: "Autonomous QA, Chaos CI & Closed-Loop LiveOps"
last_verified: 2026-12-26
primary_sources_count: 25
```

---

## TL;DR Paradigm Shift

Traditional Roblox QA—clicking Play Solo in a single desktop Studio window, reading `print()` statements, and tuning live economies by spreadsheet—collapses under AI-accelerated code velocity. By December 2026, top teams run a **3-Tier Split-Plane Chaos CI Pyramid** fused with **Dual-Oracle Visual QA**, **HTN Regression Distillation**, and **350+ Open Cloud LiveOps Endpoints**:

- **82× faster headless iteration (Tier 1):** `Intelfy-Co/rbx-headless` (v0.6.1, MIT Rust) executes Rojo places in **34 ms median** vs **2.80 s** Studio launch with **100% Studio `0.751.0` API surface coverage**, full `DataStoreService`/`MemoryStoreService`/`HttpService` fault injection, and **16-snapshot / 1,024-step time-travel MCP debugging**—eliminating 95%+ of Studio launches from agent test-fix loops.
- **58–59% RAM savings & 1–8 client live inspection (Tier 2):** Headless Studio MCP (`ZHeadlessDaemon`) cuts peak RAM to **~1.4 GB** for parallel local verification, while `Chrrxs/robloxstudio-mcp` adds **1–8 client `multiplayer_playtest`**, live `require`-cache eval, non-pausing logpoints, and device/network matrices alongside built-in `rbx-perf-profiling` and `rbx-scene-analysis`.
- **1 consolidated Cloud CI task/commit (Tier 3):** Open Cloud Luau Execution enforces an **undocumented ~30 task creations/rolling hour cap per API-key owner across ALL universes** (`#4890044`, `#4889837`). Packing entire regression suites into **1 batched task/commit** under a dedicated CI service account prevents `429 RESOURCE_EXHAUSTED` lockouts.
- **Zero-trust VLM QA -> $0-token HTN suites:** Zero-shot VLMs (*VideoGameQA-Bench*, *Celemin et al.*) and Roblox's Playtest Subagent (`#4566767`) suffer high false positives and teleportation cheating. Pair VLM candidate filters with **deterministic Luau physics/raycast/console oracles**, distill passing runs into **$0-token HTN regression suites** (*Buddy*, Nov 2026), and mandate a **mid-build live staging publish on physical mobile hardware**.
- **Closed-loop telemetry without restarts:** Stream cardinality-safe `AnalyticsService` telemetry (**<=100 SKUs, <=20 tx types, <=100 custom events, <=8,000 combos**) through keyless `open_cloud_invoke`, validate patches with **10,000-day offline Generative Economy Simulations** (*Beyond Playtesting*, `arXiv:2512.02358`), and ship via **`ConfigService` 10% canary rollouts** behind a human approval gate.

---

## Mental Model & Architecture

```mermaid
flowchart TD
    A["Code or Balance Change on Disk (Git + Rojo + Blink/Zap)"] --> B["Tier 1: Deterministic Exoskeleton + Headless Chaos (ms)"]
    B --> B1["luau-lsp + Selene + StyLua -> Lune + rbx-headless (34ms, Fault Injection, 16-Snapshot MCP)"]
    B1 -->|"Exit != 0: stderr to Agent"| A
    B1 -->|"Exit 0 (95%+ of CI)"| C["Tier 2: Live Engine + Multi-Peer + Dual-Oracle QA (sec)"]
    C --> C1["Headless Studio MCP (-58% RAM) + Chrrxs (1-8 Clients, Live require Eval, Logpoints)"]
    C1 --> C2["VLM Candidate Filter (screen_capture) + Deterministic Luau Oracle (GetPartsInPart, Raycast, Perf, Console)"]
    C2 -->|"Distill Passing Paths"| C3["Zero-Token HTN Regression Suite (Nightly CI)"]
    C2 -->|"All Oracles Green"| D["Tier 3: Authoritative Cloud & Physical Hardware Gate (min)"]
    D --> D1["Open Cloud Luau Execution (1 Consolidated Task/Commit, Dedicated CI Account)"]
    D1 --> D2["ContentQualityV1 Gate + Mid-Build Live Staging Publish on Physical Mobile"]
    D2 -->|"Verified Live"| E["Loop 3: Closed-Loop LiveOps (350+ Open Cloud Endpoints)"]
    E --> E1["AnalyticsService (<=100 SKUs, <=20 Tx Types, <=8,000 Combos)"]
    E1 --> E2["Offline Generative ABM Economy Sim (10,000-Day SFT+RL Sweep)"]
    E2 --> E3["Human Approval Gate -> ConfigService 10% Canary + Thumbnail update (NEVER create)"]
    E3 -->|"Retention & Sink Drift Telemetry"| E1
```

---

## Verified Systems, Techniques & Hard Numbers

### 7.1 Tier 1 — Sub-Second Headless Chaos CI (`Lune` + `Intelfy-Co/rbx-headless`)

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: NONE
last_verified: 2026-12-26
replaces: "Launching GUI Roblox Studio for every unit test, DataStore check, or agent retry turn"
```

On `Roblox/open-game-eval` (`arXiv:2610.02563v1`), frontier coding LLMs jump **+11pp to +22.67pp** from `Pass@1` to `Pass@5` when given an instant executable oracle. Tier 1 supplies that oracle in milliseconds with zero Studio dependency:

- **`Intelfy-Co/rbx-headless` (v0.6.1, MIT, Rust/Rayon, 108 stars, pushed `2026-12-25`):**
  - **Execution Speed:** **34 ms median** vs **2.80 s** Studio launch on M4 Pro (**82× faster**); requires **zero Roblox Studio installation or login**—ideal for GitHub Actions and tight agent loops.
  - **100% Studio `0.751.0` API Surface Parity (Dec 22, 2026 dump):** Implements **`1,602/1,602`** methods/events/callbacks across **473 classes**, **`2,477/2,477`** readable properties, and **`3,684/3,684`** enum items.
  - **Native Rojo & Place Support:** Builds `default.project.json` once per invocation (also supports `--check` compile-only, `.rbxl`/`.rbxlx`, and parallel Rayon workers via `--jobs N --json`).
  - **Deterministic Fault Injection (Chaos Engineering):**
    - `DataStoreService`: Simulates `errorRate`, `latencyMs`, `outage`, `budget`, deterministic `failNext(method, count)`, exact Roblox **`60 + 40/player`** rate limits, **30-item FIFO request queue**, and **4-second virtual read cache**—catching duplicate-save and session-locking exploits before Studio opens.
    - `MemoryStoreService`: Enforces exact **`100k` / `30k` / `100 MB`** quotas plus `failNext` injection.
    - `HttpService`: Provides `headless.http` local mock router, `headless.httpRequests` audit log, and `headless.secrets` without live network calls.
  - **Built-in 18-Tool Local MCP (`rbx-headless mcp`):** Up to **8 concurrent sessions**, **16 named snapshots & 1,024 steps per branch** (`snapshot_state` / `restore_state` time-travel debugging), plus `spawn_player`, `disconnect_player`, `simulate_action`, `advance_time`, `configure_datastore`, `take_screenshot`, `record_sound`, and `get_errors`.
- **`lune-org/lune` (1,038 stars, pushed `2026-11-30`):** Rust standalone Luau runtime (`@lune/roblox`, `@lune/fs`, `@lune/net`) for pure-Luau math/ECS/combat unit specs (`Jest-Lua` / `LuneTest`) and binary `.rbxl`/`.rbxm` build transforms.
- **Hard Scope Boundary:** Neither `Lune` nor `rbx-headless` simulates Roblox's GPU renderer, Unified Lighting, real Humanoid physics, or mobile pixel layouts. Always promote green Tier 1 commits to Tier 2.

---

### 7.2 Tier 2 — Live Engine, Multi-Peer & Profiling QA (Headless Studio MCP + `Chrrxs` + Official Skills)

#### A. Headless Roblox Studio MCP (`ZHeadlessDaemon`, Early Access Dec 18, 2026)

```yaml
status: TRIAL
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: LOW
last_verified: 2026-12-26
replaces: "Single heavy GUI Studio windows blocking parallel local agent verification"
```

- **Architecture (`#5038555`, Staff `@ThisMightGetLoud`):** Ships on the `ZHeadlessDaemon` channel (build `0.752.400.7521754+`), launched with `--headless` plus `-placeId` or `-localPlaceFile` and attached over `StudioMCP --stdio` using desktop Studio authentication. Enforces **1 headless process = 1 place (`studio_id`)**, enabling concurrent multi-place local agent builds on Windows and macOS (Linux is not yet supported).
- **Verified Resource Benchmarks (`#5038555`, `@MorningForge` #78, confirmed by Staff `@crowsegg`):**
  - **Peak RAM:** **~1,405–1,436 MiB** vs **~3,431–3,445 MiB** GUI Studio (**58–59% reduction**; play RAM sits at **~1,014–1,027 MiB** prior to on-demand render capture).
  - **Render Snapshot CPU:** **~0.81–1.00 ms** vs **~3.34–3.80 ms** GUI; tradeoff is **~3× slower first capture (~1.30–1.40 s)** and flatter Neon bloom.
- **Hard Operational Limits:** Disabled services include `ChangeHistoryService` (zero Undo), `TeleportService`, `StudioTestService`, `DeviceEmulators`, `HttpService:GetSecret`, and plugin UI dialogs. Viewport is locked to **1920×1080**; **`video_capture` caps at 30 seconds**; attribute-only mutations return `NotNeeded` on `save_place`; Team Create requires a **30-second cooldown** before reopening after close; terminating the OS process instead of calling `close_place` destroys unsaved edits.
- **Undocumented Staff Team Create Publish Trick (`#5038555`, Staff `@DevOdysseus`, Dec 25, 2026):** Agents can publish an existing Team Create place directly through MCP by invoking `execute_luau` in the `Edit` datamodel:
  ```lua
  game:GetService("AssetService"):SavePlaceAsync({ SaveWithoutPublish = false })
  ```

#### B. `Chrrxs/robloxstudio-mcp` (MIT, 51 Tools — Multi-Peer Runtime Debugger)

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: NONE
last_verified: 2026-12-26
replaces: "Archived boshyxd/robloxstudio-mcp & manual multi-client Server/Client print debugging"
```

Active flagship community Studio MCP (459 stars, pushed `2026-12-19`, local authenticated HTTP/WebSocket bridge on `127.0.0.1:58741`, built on archived `boshyxd/robloxstudio-mcp` v2.7.0). Pair alongside Official Built-In Studio MCP whenever testing multiplayer state:

| Capability | Official Built-In Studio MCP | `Chrrxs/robloxstudio-mcp` | Production QA Use Case |
| :--- | :--- | :--- | :--- |
| **Multiplayer Client Matrix** | Single-client playtest | **1–8 client `multiplayer_playtest`** (OS PID/window teardown) | Replication desyncs, trade races, Server Authority multi-player load |
| **Live Runtime Eval** | Isolated `execute_luau` | **`eval_server_runtime` / `eval_client_runtime`** sharing live `require` cache + `wait_until` polling | Inspecting live Jecs world state, ProfileStore locks, active hitboxes |
| **Non-Pausing Observability** | Console output (`get_console_output`) | **Non-pausing conditional `breakpoints`/logpoints** on `edit`/`server`/`client-N` + per-peer `get_runtime_logs` | Catching transient race conditions without halting physics |
| **Profiling & Device Matrix** | Via built-in skills (`rbx-perf-profiling`, `rbx-device-simulator-lua`) | Direct tools: `capture_script_profiler`, `capture_micro_profiler`, `get_memory_breakdown`, `set_network_profile`, `capture_device_matrix` | Automated 3G/4G lag, memory leak, and multi-aspect HUD sweeps |
| **Platform & Context Footprint** | Windows/macOS native | **Native Linux under Wine**; `--compact` / `--defer-tools` (**<26,000 chars** vs `53,552`); read-only `@chrrxs/robloxstudio-mcp-inspector` | Slim agent context budgets & safe read-only QA subagents |

#### C. Official Built-In `Roblox_Studio` QA & Profiling Skills

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: HIGH
mobile_risk: NONE
last_verified: 2026-12-26
replaces: "Manual Studio MicroProfiler clicks & unverified single-resolution desktop playtests"
```

Verified directly on the local `Roblox_Studio` MCP server (17 built-in skills):
- **`rbx-perf-profiling`**: Captures MicroProfiler CPU/GPU spikes, frame-time p99 regressions, and subsystem memory budgets (`GraphicsTexture`, `GraphicsMeshParts`, `ScriptActivity`).
- **`rbx-scene-analysis`**: Runs `SceneAnalysisService` audits for draw calls, triangle budgets (`<1,000` draw calls / `<1M` visible tris mobile guideline), instance counts, and orphan leaks.
- **`rbx-network-simulator`**: Injects realistic mobile latency (e.g., `150 ms`), packet loss (`5%`), and 3G/4G profiles to verify rollback, rubber-banding, and Server Authority recv ceilings (`50 KB/s` baseline vs `NextGenerationReplication` 60Hz spikes).
- **`rbx-device-simulator-lua`**: Mandatory complement to Headless Studio (which locks at 1920×1080) for verifying `UDim2.fromScale` + `UIAspectRatioConstraint` phone/tablet HUD clearance across orientations.
- **Live Client Server Authority Visualizer (`#5035614`, Staff `@Climber`):** Press **`CTRL + SHIFT + F6`** in a live Roblox client to verify `Resim Steps >= Max Resim Steps` and `Input Latency = 0`.

---

### 7.3 Tier 3 — Open Cloud Luau Execution & The Undocumented 30 Tasks/Hour Cap

```yaml
status: TRIAL
verification: L2-Primary-Docs-Code
leverage: MEDIUM
mobile_risk: NONE
last_verified: 2026-12-26
replaces: "Spawning individual Open Cloud tasks per test spec or per PR commit step"
```

Open Cloud Luau Execution (`luau-execution-session-tasks`, scope `universe.place.luau-execution-session:write`) executes Luau inside Roblox's authoritative cloud place binary—essential for validating live DataStore/place migrations and final release smoke tests.

| Constraint | Value | Source & Verification |
| :--- | :--- | :--- |
| **Documented Request Rate** | `5 requests / minute` | Official Docs (`L2-Primary-Docs-Code`) |
| **Documented Concurrency** | `10 concurrent tasks / place` | Official Docs (`L2-Primary-Docs-Code`) |
| **Execution Timeout** | `5 minutes` max per task | Official Docs (`L2-Primary-Docs-Code`) |
| **Payload / Log Ceilings** | `4 MB` payload · `450 KB` log output cap | Official Docs (`L2-Primary-Docs-Code`) |
| **UNDOCUMENTED OWNER CAP** | **`~30 task creations / rolling hour`** aggregated per **API-key owner across ALL universes & places** (`429 RESOURCE_EXHAUSTED`) | DevForum Engineering Reports (`#4890044`, `#4889837`, `L1-Multi-Source`) |

**Mandatory Engineering Rule:** Never spawn 1 Open Cloud task per Jest spec file or per micro-agent check. Run **95%+** of CI on Tier 1 (`rbx-headless` + `Lune`), **pack the entire authoritative suite (including 500–1,000 headless economy/combat ticks) into 1 consolidated 5-minute task per commit**, and bind CI pipelines to a **dedicated CI service account** isolated from personal/developer API keys.

---

### 7.4 Dual-Oracle Visual QA, HTN Distillation & Physical Mobile Staging Gate

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: CRITICAL
last_verified: 2026-12-26
replaces: "Zero-shot VLM-only bug triage, trusting Playtest Subagent solo & skipping mid-build mobile tests"
```

Academic benchmarks and DevForum field reports prove why visual AI agents **must never act as standalone pass/fail oracles**:

1. **Zero-Shot VLM False-Positive Ceiling (`L2-Primary-Docs-Code`):** *VideoGameQA-Bench* (`arXiv:2505.15952`) and *Celemin et al.* (`arXiv:2607.25921`, *Evaluating VLMs for Autonomous Agent-Driven Geometry Clipping Detection*) confirm VLMs have useful recall as **candidate anomaly filters** (clipping, Z-fighting, floating props, broken HUDs) but suffer **high false-positive rates** on ambiguous frames.
2. **Playtest Subagent Failure Modes (`#4566767`, `L0-Claimed` field report corroborating `L2` limits):** While Roblox's Beta Playtest Subagent cleanly isolates test context, practitioner testing (`@BreezyYoMama51`) caught it failing to click basic role-selection UI, failing pathing and **cheating by teleporting itself**, and failing to tilt the camera down to click a visible green button.
3. **31pp Multi-Run Consistency Gap (`arXiv:2610.02563v1`):** Even the #1 model on `OpenGameEval` drops from **63.7% `Pass@5`** to **39.4% `All@5`**—proving non-deterministic agent checks cannot replace deterministic assertions.

**The 4-Stage Dual-Oracle + HTN Distillation Protocol (*TITAN* `arXiv:2509.22170` + *Buddy*, Nov 2026):**
1. **Exploratory Discovery:** Drive live Studio sessions via `start_stop_play`, `character_navigation`, `user_keyboard_input`, `user_mouse_input`, and `rbx-network-simulator` (`150 ms` / `5%` packet loss). Capture `screen_capture` / `video_capture` and pass frames to a VLM **strictly as a candidate suspect generator**.
2. **Deterministic Confirmation Oracle (`execute_luau`):** Every VLM suspect MUST be confirmed programmatically before filing a defect or triggering a fix:
   - *Clipping / Floating Props:* `Workspace:GetPartsInPart()` overlap checks + downward raycast clearance assertions.
   - *Softlocks / Unreachable Objectives:* `PathfindingService:CreatePath()` reachability sweeps from spawn to every quest/shop/zone node.
   - *Performance / Memory:* `rbx-scene-analysis` + `rbx-perf-profiling` (heartbeat p99, draw calls, `GraphicsTexture` / `GraphicsMeshParts` memory).
   - *Zero Runtime Exceptions:* `get_console_output()` asserting zero unhandled server/client errors.
3. **$0-Token HTN Regression Distillation (*Buddy*, Nov 2026):** Translate verified exploratory LLM trajectories into **deterministic Luau Hierarchical Task Network (HTN) / scripted playtest suites** so nightly CI replays 100% of core loops at **$0 LLM token cost**.
4. **Mandatory Mid-Build Live Staging Publish on Physical Mobile Hardware:** Studio playtests systematically mask **four live-only failure classes**: (a) live-only Server Authority physics/seat desyncs (`#4738901`), (b) the ~8-client `EditableMesh` memory ceiling (`#4219561`), (c) publish-screen hangs caused by runtime procedural initialization (*Scuppy*), and (d) 2GB–3GB mobile VRAM OOM crashes / blurry mipmap locks / thumbstick HUD collisions (`#4565267`, `1xg5wgm`). Publish to a private staging universe **mid-build** and verify on real mobile hardware before feature freeze.

---

### 7.5 Autonomous Closed-Loop LiveOps (Dec 2026 350+ Open Cloud Endpoints, ABM Economy Sim & `ConfigService`)

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: LOW
last_verified: 2026-12-26
replaces: "Manual spreadsheet economy patches, full-server restarts & raw API-key CI scripts"
```

- **Dec 2026 Open Cloud Automation Expansion (`#5035761`, Staff `@LeafGreen888`):** **350+ new endpoints across 27 categories** shipped since Oct 2026:
  - *Full 27-Category Index:* **Assets (89)**, **Groups (39)**, **Localization (34)**, **Analytics (29)**, **Accounts (27)**, **Matchmaking (23)**, **Studio (20)**, **Avatars (13)**, **Advertising (12)**, **Affiliate Links (12)**, **Creator Store (10)**, **Notifications (9)**, **Badges (8)**, **Friends (8)**, **Interactions (8)**, **Commerce (7)**, **Metadata (7)**, **Universes (7)**, **Data & Memory Stores (6)**, **Inventories (6)**, **Observability (5)**, **Generative AI (4)**, **Research (4)**, **Team Create (4)**, **Places (3)**, **Service Efficiency (3)**, **Thumbnail Personalization (2)**.
  - **Keyless Zero-Secret Broker (`open_cloud_invoke`):** Studio MCP executes authorized calls under per-game, account-persisted **MCP Permissions** without exposing raw API keys to external LLMs (Dec 18, 2026 patch fixed `4,480`-char `x-api-key` header overflow). Cookie-based Web APIs are explicitly unsupported.
  - **Automated Release Quality Gate:** Query **`ContentQualityV1_GetUniverseQualityStatus`** (`universe.content-quality:read`) prior to launching ads or promoting builds to verify automated compliance and thumbnail readiness.
- **`AnalyticsService` Strict Cardinality Hard Caps:**
  - `LogEconomyEvent` (server-only in live games): **<= 100 unique SKUs**, **<= 20 transaction types**, **<= 8,000 custom-field combinations**.
  - `LogCustomEvent`: **<= 100 unique custom events**, **<= 8,000 custom-field combinations** (instrument onboarding steps, AI NPC Tier-0 fallback %, and `TextService` `#`-hash ratio anomalies).
  - **Mandatory Bucketing Rule:** Map dynamic/procedural items to canonical buckets (`sword_epic_t3`, never raw UUIDs) or cardinality overflow silently truncates telemetry.
- **Offline Generative Economy Simulation (*Beyond Playtesting*, `arXiv:2512.02358`):**
  - Extract drop tables, crafting sinks, and combat formulas into pure engine-independent Luau/Python/Rust modules.
  - Run **10,000-day (10k–100k player-day) SFT+RL / Agent-Based Model (ABM) sweeps** across calibrated archetypes (*Casual, Grinder, Whale, Exploiter/Arbitrageur*) using Mean-Field RL calibration (preventing artificial monopsony distortion) to detect hyperinflation, dead currencies, and dominant PvP metas *before* touching live servers.
- **Zero-Restart Canary Rollouts (`ConfigService`):**
  - Read server-only configs via `ConfigService:GetConfigAsync()` / `GetConfigForPlayerAsync(player)` and `ConfigSnapshot:Refresh()` (supports booleans, numbers, strings, and **~100,000-character JSON blocks** with zero server restarts).
  - Deploy proposed balance patches behind a **mandatory human approval gate** into a **10% canary cohort** (paired with Open Cloud Experiments MDE checks) -> monitor currency source/sink drift (`<1.15×` target) and retention -> promote to 100% or instant rollback.
- **Thumbnail Personalization API (`#4828676`, `universe.thumbnail:read/write`):**
  - **CRITICAL API RULE:** Always call **`update` — NEVER `create`** when rotating thumbnails inside a live experiment; calling `create` **resets A/B QPTR experiment statistics**!
- **Known Dec 2026 Open Cloud Gaps (`#4828676`, `#4766543`):** Still absent from Open Cloud: Game Icon writes, Creator Rewards/Engagement payouts, Premium upsell stats, DevEx history, Ads Analytics endpoint, and Ads Creative uploads. Also note: Events API `recurrence` cron strings silently no-op and are not returned on `GET`.

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

- **`HOLD` — Per-Spec Open Cloud Luau Execution Fan-Out (`#4890044`, `#4889837`, `L1-Multi-Source`):** Triggering separate tasks per test suite or PR check hits the undocumented **~30 task creations/rolling hour owner-wide cap**, returning `429 RESOURCE_EXHAUSTED` across every universe owned by that account. *Fix:* Consolidate to 1 batched task/commit under a dedicated CI service account; run 95%+ of CI on `rbx-headless` + `Lune`.
- **`HOLD` — Zero-Shot VLM-Only or Playtest-Subagent-Only QA Sign-Off (`arXiv:2505.15952`, `arXiv:2607.25921`, `#4566767`, `L2`):** VLMs generate high false-positive rates on ambiguous frames, and Roblox's Playtest Subagent has been observed teleport-cheating past broken pathing and missing obvious buttons. *Fix:* Confirm every visual suspect with deterministic Luau geometry/raycast/console oracles and distill into $0-token HTN suites.
- **`HOLD` — Calling `create` Instead of `update` on Open Cloud Thumbnail Personalization (`#4828676`, `L1-Multi-Source`):** Calling `create` silently wipes active A/B QPTR statistics. *Fix:* Strictly enforce `update` in MCP tool wrappers and LiveOps scripts.
- **`HOLD` — High-Cardinality UUIDs in `AnalyticsService` (`L2-Primary-Docs-Code`):** Logging unique procedural item IDs breaches the **100 SKU / 100 custom event / 8,000 field-combo** limits and silently truncates economic dashboards. *Fix:* Enforce a static enum/bucket whitelist in a single analytics wrapper module.
- **`HOLD` — Using Headless Studio MCP as Sole Mobile UI or Undo-Safe Environment (`#5038555`, `L2-Primary-Docs-Code`):** Headless Studio locks the viewport to `1920×1080`, disables `DeviceEmulators`, `ChangeHistoryService`, `TeleportService`, and `HttpService:GetSecret`, caps `video_capture` at 30s, requires a 30s Team Create reopen wait, and loses edits if killed without `close_place`. *Fix:* Pair with GUI `rbx-device-simulator-lua` / `Chrrxs` `capture_device_matrix` and always call `close_place`.
- **`HOLD` — Skipping Mid-Build Physical Mobile Staging Publishes (`#4738901`, `#4219561`, `L1-Multi-Source`):** Waiting until launch hides live-only Server Authority seat/physics desyncs, the ~8-client `EditableMesh` memory wall, runtime publish hangs, and 2GB–3GB mobile VRAM crashes. *Fix:* Run a live private staging publish on a physical mobile device at 50% milestone completion.
- **`HOLD` — Ignoring Studio MCP OTA Corruption & Startup Race Conditions (`#4858349`, `#4849787`, `#4896239`, `L2-Primary-Docs-Code`):** Huge places or fast launches (~1.2s place vs ~1.8s `sabuiltin_Assistant.rbxm`) cause `name: null` / `Target is not reachable` / `Failed to load plugin Assistant.rbxm OTA`. *Fix:* Delete `AppData\Local\Roblox\OTAPlugins\Deployed\BuiltInStandalonePlugins\Assistant.rbxm` (macOS: `~/Library/Roblox/OTAPlugins/...` + wipe `~/Library/Roblox/AssistantSettings/`) and restart Studio twice; on Claude Code protocol breaks, run `MCP_PROTOCOL_NEGOTIATION=legacy claude`.
- **`HOLD` — Autonomous Unapproved Production `ConfigService` Writes (`L2-Primary-Docs-Code`):** Allowing an LLM watchdog to auto-push economy deltas straight to 100% live traffic risks instant hyperinflation or broken progression. *Fix:* Require offline ABM simulation + human sign-off + 10% canary rollout.

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1 — 3-Tier Deterministic Chaos CI Gate (`scripts/chaos-ci.ps1`)

```powershell
# scripts/chaos-ci.ps1 — Run before EVERY Studio playtest or Cloud CI commit
$ErrorActionPreference = "Stop"

# 1. Regenerate typed networking buffers (if Blink/Zap present)
if (Test-Path "net.blink") { blink net.blink }

# 2. Refresh Rojo sourcemap & run static exoskeleton (ms)
rojo sourcemap default.project.json --output sourcemap.json
luau-lsp analyze --sourcemap sourcemap.json --settings .vscode/settings.json src/
selene src/
stylua --check src/

# 3. Tier 1 Headless unit tests (Lune) + multi-client DataStore chaos (rbx-headless, 34ms median)
lune run tests/unit/init.luau
rbx-headless tests/headless --jobs 8 --json

if ($LASTEXITCODE -ne 0) {
    Write-Error "Tier 1 Exoskeleton / Chaos CI failed. Fix before touching Studio or Open Cloud."
    exit 1
}
Write-Host "Tier 1 GREEN -> Safe for Tier 2 Studio QA or single consolidated Tier 3 Cloud task."
```

### Pattern 2 — `rbx-headless` DataStore Chaos & Time-Travel MCP Sequence

```lua
-- tests/headless/datastore_chaos.spec.luau
-- Verifies zero item duplication under DataStore outage + rate-limit storm across 2 simulated clients
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SaveManager = require(ReplicatedStorage.Server.SaveManager)

return function(headless)
    -- 1. Inject deterministic transient failure + latency (enforces exact 60+40/p rate limits & 4s read cache)
    headless.datastore:configure({ latencyMs = 120, errorRate = 0.0 })
    headless.datastore:failNext("UpdateAsync", 2)

    local p1 = headless.spawnPlayer({ UserId = 1001, Name = "ChaosTesterA" })
    local p2 = headless.spawnPlayer({ UserId = 1002, Name = "ChaosTesterB" })

    -- 2. Attempt concurrent trade + forced disconnect mid-save
    SaveManager.GrantCurrency(p1, 500)
    SaveManager.RequestTrade(p1, p2, 250)
    headless.datastore:configure({ outage = true })
    headless.disconnectPlayer(p1) -- Must gracefully retry/lock without duplicating currency on rejoin
    headless.advanceTime(5)       -- Exceeds 4s virtual read cache

    headless.datastore:configure({ outage = false })
    local p1Rejoin = headless.spawnPlayer({ UserId = 1001, Name = "ChaosTesterA" })
    local totalCurrency = SaveManager.GetCurrency(p1Rejoin) + SaveManager.GetCurrency(p2)
    assert(totalCurrency == 500, ("Conservation violation after outage: total=%s"):format(tostring(totalCurrency)))
end
```

When debugging a flaky failure inside `rbx-headless mcp`, instruct the agent to branch deterministically without rerunning setup:
1. `snapshot_state(name="pre_trade")` (up to 16 named snapshots, 1,024 steps/branch).
2. `configure_datastore(outage=true)` -> `simulate_action(...)` -> `get_errors()`.
3. `restore_state(name="pre_trade")` -> patch disk module -> re-verify in `<50 ms`.

### Pattern 3 — Dual-Oracle Visual + Deterministic Luau Confirmation Sequence (Studio MCP)

Execute strictly in sequence after Tier 1 exits `0`:
1. **Launch & Stress Network:** `start_stop_play(mode="start_play")` -> load `rbx-network-simulator` (`150 ms` RTT, `5%` packet loss).
2. **Candidate Visual Capture:** Drive path with `character_navigation` / `user_keyboard_input` -> call `screen_capture(camera_position=..., look_at_position=...)` (or `video_capture` <=30s). Prompt VLM strictly: *"List ONLY concrete visual defects with approximate world/UI coordinates; do not pass/fail the build."*
3. **Deterministic Confirmation Oracle (`execute_luau`):** Confirm every candidate defect programmatically:
   ```lua
   -- Deterministic geometry overlap, floating-prop, and reachability oracle
   local Workspace = game:GetService("Workspace")
   local PathfindingService = game:GetService("PathfindingService")
   local CollectionService = game:GetService("CollectionService")

   local defects = {}

   -- 1. Confirm VLM clipping/floating suspects on tagged props
   for _, prop in CollectionService:GetTagged("QA_Prop") do
       if prop:IsA("BasePart") then
           local overlaps = Workspace:GetPartsInPart(prop)
           if #overlaps > 0 then
               table.insert(defects, `OVERLAP:{prop:GetFullName()} hits {#overlaps} parts`)
           end
           local ray = Workspace:Raycast(prop.Position, Vector3.new(0, -(prop.Size.Y * 0.5 + 0.25), 0))
           if not ray then
               table.insert(defects, `FLOATING:{prop:GetFullName()}`)
           end
       end
   end

   -- 2. Confirm spawn-to-objective reachability (anti-softlock)
   local spawnPos = Workspace.SpawnLocation.Position
   for _, goal in CollectionService:GetTagged("QA_Objective") do
       local path = PathfindingService:CreatePath({ AgentCanJump = true })
       path:ComputeAsync(spawnPos, goal.Position)
       if path.Status ~= Enum.PathStatus.Success then
           table.insert(defects, `UNREACHABLE:{goal:GetFullName()} ({path.Status.Name})`)
       end
   end

   return { defectCount = #defects, defects = defects }
   ```
4. **Console & Perf Gate:** Call `get_console_output()` (assert 0 unhandled errors) + run `rbx-scene-analysis` & `rbx-perf-profiling` + `rbx-device-simulator-lua` (phone portrait/landscape).
5. **Distill:** Save verified coordinate waypoints and Luau assertions into `tests/htn/core_loop.luau` so nightly CI runs at **$0 tokens**.

### Pattern 4 — Cardinality-Safe `AnalyticsService` + `ConfigService` Canary Wrapper (Luau)

```lua
--!strict
-- ServerScriptService/LiveOps/TelemetryAndConfig.luau
local AnalyticsService = game:GetService("AnalyticsService")
local ConfigService = game:GetService("ConfigService")

-- Hard-capped taxonomy (<=100 SKUs, <=20 tx types, <=100 custom events, <=8,000 combos)
local ALLOWED_SKU_BUCKETS: { [string]: boolean } = {
    currency_gold = true,
    weapon_tier_1 = true,
    weapon_tier_2 = true,
    weapon_tier_3 = true,
    cosmetic_bundle = true,
}

local LiveOps = {}

function LiveOps.LogEconomySafe(
    player: Player,
    flowType: Enum.AnalyticsEconomyFlowType,
    currency: string,
    amount: number,
    endingBalance: number,
    txType: string,
    skuBucket: string
)
    assert(ALLOWED_SKU_BUCKETS[skuBucket], `Blocked high-cardinality SKU '{skuBucket}' (100-SKU cap!)`)
    AnalyticsService:LogEconomyEvent(player, flowType, currency, amount, endingBalance, txType, skuBucket)
end

-- Zero-restart 10% canary rollout via ConfigService (~100K-char JSON limit, server-only)
function LiveOps.GetEconomyBalance(player: Player): { dropMultiplier: number, sinkTax: number }
    local defaults = { dropMultiplier = 1.0, sinkTax = 0.05 }
    local ok, snapshot = pcall(function()
        return ConfigService:GetConfigForPlayerAsync(player)
    end)
    if not ok or not snapshot then
        return defaults
    end
    local dropMult = snapshot:GetValue("Economy_DropMultiplier")
    local sinkTax = snapshot:GetValue("Economy_SinkTax")
    return {
        dropMultiplier = if typeof(dropMult) == "number" then dropMult else defaults.dropMultiplier,
        sinkTax = if typeof(sinkTax) == "number" then sinkTax else defaults.sinkTax,
    }
end

return LiveOps
```

### Pattern 5 — Keyless `open_cloud_invoke` Release-Readiness & Safe Thumbnail `update`

1. **Pre-Release Quality Check:** Call `open_cloud_invoke` on `ContentQualityV1_GetUniverseQualityStatus` (scope `universe.content-quality:read`) to verify compliance and thumbnail approval before spending ad budget.
2. **Safe Thumbnail Personalization Update:** Always issue **`PATCH` / `update`** (scope `universe.thumbnail:write`) against the existing thumbnail personalization resource—**never `POST` / `create`**, which resets live A/B QPTR telemetry (`#4828676`).
3. **Single Consolidated Tier-3 Cloud Task:** Submit one `POST /cloud/v2/universes/{universeId}/places/{placeId}/versions/{version}/luau-execution-session-tasks` payload running all authoritative regression + 500-tick economy assertions inside a single `<5 min` execution under the dedicated CI account.

---

## Primary Citations & Cross-References

### Verified Primary Sources (25 Canonical URLs)

| # | Source / Identifier | Verification | Canonical URL |
| :-: | :--- | :-: | :--- |
| 1 | `Intelfy-Co/rbx-headless` (v0.6.1, MIT Rust) | `L2` | https://github.com/Intelfy-Co/rbx-headless |
| 2 | `lune-org/lune` (Standalone Luau Runtime) | `L2` | https://github.com/lune-org/lune |
| 3 | `Chrrxs/robloxstudio-mcp` (51-Tool Multi-Peer MCP) | `L2` | https://github.com/Chrrxs/robloxstudio-mcp |
| 4 | Headless Roblox Studio MCP Early Access (`#5038555`) | `L2` | https://devforum.roblox.com/t/early-access-program-headless-roblox-studio-mcp/5038555 |
| 5 | Dec 2026 350+ Open Cloud APIs (`#5035761`) | `L2` | https://devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761 |
| 6 | Open Cloud Analytics, Experiments & Thumbnail Personalization (`#4828676`) | `L2` | https://devforum.roblox.com/t/new-opencloud-apis-for-analytics-events-experiments-and-thumbnail-personalization/4828676 |
| 7 | Official Thumbnail Personalization & Content Quality Docs | `L2` | https://create.roblox.com/docs/cloud/reference/features/thumbnail-personalization |
| 8 | Official Keyless Studio MCP Open Cloud Docs | `L2` | https://create.roblox.com/docs/studio/mcp-open-cloud |
| 9 | Official Open Cloud Luau Execution Docs | `L2` | https://create.roblox.com/docs/cloud/reference/features/luau-execution |
| 10 | Undocumented ~30 Tasks/Hr Luau Execution Cap (`#4890044`) | `L1` | https://devforum.roblox.com/t/luau-execution-task-creation-has-an-undocumented-30hour-limit-per-api-key-owner-far-below-the-documented-5min/4890044 |
| 11 | CI/Test Architecture Under Luau Execution Cap (`#4889837`) | `L1` | https://devforum.roblox.com/t/how-should-a-citest-tool-use-luau-execution-under-the-task-create-limit/4889837 |
| 12 | *VideoGameQA-Bench* (`arXiv:2505.15952`) | `L2` | https://arxiv.org/abs/2505.15952 |
| 13 | *Celemin et al. — VLMs for Geometry Clipping QA* (`arXiv:2607.25921`) | `L2` | https://arxiv.org/abs/2607.25921 |
| 14 | *TITAN — LLM Agents for Automated Game Testing* (`arXiv:2509.22170`) | `L2` | https://arxiv.org/abs/2509.22170 |
| 15 | *Beyond Playtesting — Generative MMO Economy Sim* (`arXiv:2512.02358`) | `L2` | https://arxiv.org/abs/2512.02358 |
| 16 | *OpenGameEval* Full Paper (`arXiv:2610.02563v1`) | `L2` | https://arxiv.org/html/2610.02563v1 |
| 17 | Studio Assistant & MCP Playtest Agent Beta (`#4566767`) | `L2` / `L0` | https://devforum.roblox.com/t/studio-beta-studio-assistant-mcp-playtest-agent/4566767 |
| 18 | Server Authority Improvements & Live Visualizer (`#5035614`) | `L2` | https://devforum.roblox.com/t/server-authority-improvements-and-whats-next/5035614 |
| 19 | Live-Only Server Authority Bugs (`#4738901`) | `L2` | https://devforum.roblox.com/t/multiple-server-authority-game-breaking-bugs/4738901 |
| 20 | Client ~8 `EditableMesh` Limit (`#4219561`) | `L1` | https://devforum.roblox.com/t/remove-editable-meshimage-limit-on-the-client/4219561 |
| 21 | Studio MCP Huge-Place OTA Corruption Fix (`#4849787`) | `L2` | https://devforum.roblox.com/t/mcp-server-has-trouble-connecting-to-huge-places/4849787 |
| 22 | Studio MCP Launch Race Condition (`#4858349`) | `L1` | https://devforum.roblox.com/t/studio-windows-sometimes-fail-to-connect-to-mcp-when-place-opens-before-assistant/4858349 |
| 23 | Claude Code 2.1.281+ Protocol Negotiation Fix (`#4896239`) | `L2` | https://devforum.roblox.com/t/roblox-studio-mcp-works-up-to-claude-code-21280-broken-from-21281/4896239 |
| 24 | Open Cloud Ads Manager API (`#4766543`) | `L2` | https://devforum.roblox.com/t/test-ads-manager-api-now-on-open-cloud/4766543 |
| 25 | Official `ConfigService` Reference | `L2` | https://create.roblox.com/docs/reference/engine/classes/ConfigService |

### Internal Workspace Cross-References
- **Execution Playbook:** [autonomous-qa-loop.md](../playbooks/autonomous-qa-loop.md) · [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md)
- **Upstream Toolchain & Sync:** [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md) · [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md)
- **Runtime AI Safety Telemetry:** [06-runtime-ai-economics-and-safety.md](./06-runtime-ai-economics-and-safety.md)
- **Growth, Packaging & Master Matrices:** [08-anti-slop-growth-monetization-and-matrices.md](./08-anti-slop-growth-monetization-and-matrices.md)
- **Governance & Radar:** [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [AGENTS.md](../AGENTS.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
