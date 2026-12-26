---
status: ADOPT
verification: L3-Live-Verified / L2-Primary-Docs-Code
leverage: Critical
mobile_risk: Medium
last_verified: 2026-12-26
replaces: "Manual Studio click-testing, blind single-shot agent edits, unbatched Open Cloud CI tasks, zero-shot VLM-only QA"
---

# Playbook: Closed-Loop Autonomous QA & Self-Healing Verification Runbook

> **Purpose:** Eliminate the ~48% single-shot failure rate documented in `Roblox/open-game-eval` by chaining **Dependency-Targeted Read-First Exploration**, **34 ms Headless Chaos CI**, **Live/Headless/Multi-Peer Studio Playtesting**, **Dual-Oracle Visual QA**, and **Batched Open Cloud Verification** into one repeatable self-healing loop.
>
> **Companion Knowledge Base:** [KB 02 — Agentic Coding, MCP & Sync](../kb/02-agentic-coding-mcp-and-sync.md) · [KB 07 — Autonomous QA, Testing & LiveOps](../kb/07-autonomous-qa-testing-and-liveops.md) · [Tech Radar](../radar/tech-radar.md) · [Workspace Rules](../AGENTS.md)

---

## 0. Closed-Loop Self-Healing Architecture

```mermaid
flowchart TD
    A["Phase A: Scoped Read-First (+9.8pp to +17.8pp OpenGameEval lift)"] --> B["Phase B: Track-1 CLI & Chaos Gate (Blink -> luau-lsp -> Selene -> rbx-headless 34ms)"]
    B -->|exit != 0: pipe stderr to Fixer Agent| A
    B -->|exit == 0| C["Phase C: Track-2 Studio, Headless MCP (-58% RAM), or Chrrxs (1-8 peers)"]
    C --> D["Phase D: Dual-Oracle Visual QA (VLM candidate -> Luau Oracle -> $0 HTN script)"]
    D -->|Defect Confirmed| A
    D -->|All Oracles Green| E["Phase E: Batched Open Cloud (1 task/commit) + Physical Mobile Smoke Test"]
```

---

## Phase A: Dependency-Targeted Read-First (Never Mutate Blind)

Empirical fixed-effects regressions in `Roblox/open-game-eval` (`arXiv:2610.02563v1`) prove that observing target instances and reading reference scripts *before* the first mutation lifts pass rates by **`+9.8pp` to `+17.8pp`**—whereas generic undirected exploration adds only `+1.2pp`.

### Exact Pre-Edit Checklist
1. **Bind Target Session:** Call `Roblox_Studio:list_roblox_studios` -> `get_studio_state` (route explicitly via `studio_id` whenever multiple Studio places are open; never mutate an unknown session).
2. **Scope All Discovery Strictly to User Code:**
   - Call `search_game_tree`, `script_grep`, `script_read`, and `inspect_instance` strictly inside `ServerScriptService`, `ReplicatedStorage`, and `StarterPlayer`.
   - **Hard Rule (`#3707071`):** NEVER run an unscoped "list/read all scripts" dump—it pulls Roblox's built-in `CoreScripts` and destroys the LLM context window.
   - On large repos (>50k LOC), prefer Tree-sitter AST symbol retrieval over whole-file reads (`-93%` token burn demonstrated on a 164k-token Roblox codebase, `r/LLMDevs/1vnlihu`).
3. **Separate Read-Only QA Audit From Write-Enabled Fixing (`r/robloxgamedev/1yegta2`):**
   - Never attach >1 write-enabled agent to the same place or Team Create session.
   - Pattern: **QA/Audit Agent** (read-only) inspects `get_console_output`, broken references, and profiling metrics -> hands crisp defect list to **Fixer Agent** (sole disk writer via Rojo / Script Sync) -> QA Agent re-verifies.

---

## Phase B: Track-1 Deterministic CLI & Chaos Gate (`34 ms` Median)

Pass **100% of static checks and headless logic/chaos tests** before opening or playtesting Studio. Run `.\scripts\check.ps1` (from [Solo MVP Sprint Playbook](./solo-mvp-sprint.md#32-windows-powershell-51-safe-track-1-gate-scriptscheckps1)):

1. **Compile & Lint Pipeline:** `Blink`/`Zap` IDL -> `rojo sourcemap` -> `luau-lsp analyze` (add `--!nocheck` atop massive static data/localization tables to avoid Studio's 14 GB RAM New Type Solver crash!) -> `selene` -> `stylua --check`.
2. **Pure Logic Unit Tests (`Lune`):** Run pure economy, combat, and `Jecs` ECS math specs in milliseconds via `lune run tests/unit/init.luau`.
3. **Multi-Client Chaos & Fault-Injection Gate (`Intelfy-Co/rbx-headless` `v0.6.1`, MIT, Rust):**
   - **Why Mandatory:** Runs in **`34 ms` median** (vs `2.80 s` Studio launch), zero Studio login/GUI, 100% API surface parity against Studio `0.751.0` (`1602/1602` methods/events, `2477/2477` readable props, `3684/3684` enums), builds `default.project.json` natively (`--check` for compile-only), and runs parallel Rayon workers (`--jobs 8 --json`).
   - **Mandatory Chaos Tests to Write:**
     - **DataStore Fault Injection:** Test ProfileStore session locking and item-duplication immunity under `errorRate`, `latencyMs`, `outage`, `budget`, `failNext(method, count)`, `60 + 40/player` rate limits, 30-item FIFO queue, and 4s virtual read cache.
     - **MemoryStore Quota Enforcement:** Verify graceful degradation against exact `100k` / `30k` / `100 MB` quotas + `failNext`.
     - **External AI / Webhook Mocks:** Assert exact payload structure and circuit-breaker behavior via `headless.http`, `headless.httpRequests` audit logs, and `headless.secrets`.
   - **Interactive Time-Travel Debugging (`rbx-headless mcp`):** Exposes 18 local MCP tools supporting up to **8 concurrent sessions**, **`snapshot_state` / `restore_state`** (**16 named snapshots & 1,024 steps/branch**), `spawn_player`, `disconnect_player`, `simulate_action`, `advance_time`, `configure_datastore`, `take_screenshot`, `record_sound`, and `get_errors`.

---

## Phase C: Track-2 Live Studio MCP, Headless Studio MCP & `Chrrxs` Multi-Peer Playtesting

Select the exact runtime harness matching the bug class:

| Harness | Best Used For | Key Tools / Native Skills | Hard Operational Constraints |
| :--- | :--- | :--- | :--- |
| **Official Built-In Studio MCP** | Interactive 3D inspection, GUI device emulation, single-player playtest, profiling, Open Cloud | `start_stop_play`, `character_navigation`, `user_keyboard_input`, `user_mouse_input`, `get_console_output`, `screen_capture`, `video_capture`; Native Skills: **`rbx-network-simulator`**, **`rbx-perf-profiling`**, **`rbx-scene-analysis`**, **`rbx-device-simulator-lua`**, **`rbx-debug`** | Single local Studio GUI (~3.4 GB RAM); single-client playtest; do not edit Rojo-synced scripts via MCP. |
| **Headless Studio MCP** (`ZHeadlessDaemon`, `0.752.400.7521754+`, `#5038555`) | Parallel multi-place agent loops, low-RAM automated runs (**58–59% lower peak RAM**: ~1,405–1,436 MiB vs ~3,431–3,445 MiB) | Launch via `--headless -placeId <ID>` or `-localPlaceFile <path>` bridged over `StudioMCP --stdio`; **1 process = 1 `studio_id`**; Team Create publish via `AssetService:SavePlaceAsync({SaveWithoutPublish = false})` in `Edit` mode (`@DevOdysseus`) | **Windows/Mac only** (no Linux yet); fixed **`1920×1080`** viewport (no `DeviceEmulators`); `video_capture` caps at **`30s`**; disabled: `ChangeHistoryService` (no undo), `TeleportService`, `StudioTestService`, `HttpService:GetSecret`, plugin UI prompts; attribute-only edits return `NotNeeded` on `save_place`; wait **30s** before reopening Team Create; ALWAYS call `close_place` (killing process loses edits!). |
| **`Chrrxs/robloxstudio-mcp`** (MIT, 51 tools) | Multiplayer replication bugs, 2–8 player Server Authority desync, per-peer runtime debugging, Wine/Linux | `multiplayer_playtest` (**1–8 clients** with OS PID/window teardown), `eval_server_runtime` / `eval_client_runtime` (shared live `require` cache + `wait_until` polling), conditional non-pausing `breakpoints`/logpoints on `edit`/`server`/`client-N`, `get_runtime_logs`, `capture_script_profiler`, `capture_micro_profiler`, `get_memory_breakdown`, `set_network_profile`, `capture_device_matrix` | Local HTTP/WS bridge (`127.0.0.1:58741`, auth token); pass `--compact` / `--defer-tools` (`<26,000` chars vs `53,552`) to protect LLM context; inspect read-only via `@chrrxs/robloxstudio-mcp-inspector`. |

### Standard Track-2 Profiling Sequence (Load Native Skills via `get_roblox_skill`)
1. **Network & Server Authority Stress (`rbx-network-simulator`):** Inject `150 ms` latency + `5%` packet loss (3G/4G profile). On Server Authority games, check client **`CTRL + SHIFT + F6`** Visualizer: verify `Resim Steps < Max Resim Steps`, `Input Latency == 0`, server clamping on spoofed `InputAction:Fire(Vector2.new(999, -999))` (`#5035614`), and receive rate below `50 KB/s` (tune `Workspace.ReplicationFrequency` `15/30/60Hz` and `Workspace.ReplicationThroughput` `50/100/200 KB/s`).
2. **CPU/GPU & Audio Profiling (`rbx-perf-profiling`):** Capture MicroProfiler dump during peak combat/spawning. Flag any `FMOD` / Sound spike (indicates unpooled `AudioEmitter`s, `#3928632`), frame-time p99 > `16.6 ms` (desktop) / `33.3 ms` (low-end mobile), or runaway `RunService` connections.
3. **Memory & Leak Audit (`rbx-scene-analysis`):** Check `SceneAnalysisService` instance counts, `GraphicsTexture` / `GraphicsMeshParts` budgets, and verify instance count returns to baseline after spawning and destroying 50 entities/NPCs (zero `Trove` leaks!).
4. **Device & Safe-Area Matrix (`rbx-device-simulator-lua`):** Verify portrait phone, landscape phone, tablet, and console aspect ratios—zero clipped buttons, zero overlap on mobile thumbstick/jump/chat zones.

---

## Phase D: Dual-Oracle Visual QA & `$0` HTN Regression Distillation

Academic QA benchmarks (*VideoGameQA-Bench*, `arXiv:2505.15952`; *Celemin et al.*, `arXiv:2607.25921`) prove that zero-shot VLMs achieve high recall on visual defects but suffer **high false-positive rates**. Never trigger automated code rewrites from a VLM screenshot alone—always run a **Dual-Oracle Check**:

### Step 1: VLM Candidate Filter (`screen_capture` / `video_capture`)
- Capture targeted views using `Roblox_Studio:screen_capture(camera_position=..., look_at_position=...)` and `video_capture` (`<= 30s`).
- Ask the VLM critic strictly for **localized candidate hypotheses** (with approximate world coordinates or UI element names): Z-fighting, mesh clipping through floors, floating props, grey-box lighting blowouts, overlapping mobile HUDs, or missing textures.

### Step 2: Deterministic Luau Confirmation Oracle (`execute_luau` + `get_console_output`)
Confirm every candidate mathematically before patching:
1. **Geometry Clipping & Floating Props:** Verify overlaps with `Workspace:GetPartsInPart(part, overlapParams)` and floor grounding with downward `Workspace:Raycast(origin, Vector3.new(0, -10, 0), rayParams)`.
2. **Spawn-to-Objective Softlock Check:** Run `PathfindingService:CreatePath():ComputeAsync(spawnPos, objectivePos)` and assert `path.Status == Enum.PathStatus.Success`.
3. **UI Overlap Assertion:** Compare `AbsolutePosition` / `AbsoluteSize` rectangles of interactive buttons against each other and against mobile thumbstick/jump/chat safe rects.
4. **Console, Camera & Runtime AI Safety Invariants:**
   - Assert `get_console_output()` contains **zero unhandled Server or Client errors/warnings**.
   - Assert `workspace.CurrentCamera.CameraType` is restored cleanly (guards against Codex/MCP camera-lock bugs, `#4998177`).
   - If testing runtime AI NPCs, assert `TextService:FilterStringAsync` returned zero crashes on rapid player disconnects and `<= 20%` `#`-hash ratio.

### Step 3: Distill Exploratory Wins into `$0` HTN Regression Scripts (*Buddy* / *TITAN* Pattern)
Whenever an LLM playtest discovers and verifies a real bug fix, **distill the exact action sequence into a deterministic Luau / `rbx-headless` regression test** committed under `tests/regressions/`. Nightly CI then re-executes 100% of historical bug checks in milliseconds at **`$0` LLM token cost**.

---

## Phase E: Batched Open Cloud Execution, Physical Mobile Test & Studio MCP Recovery

### 1. Batched Open Cloud Luau Execution (Bypassing the Undocumented `30 Tasks/Hr` Cap)
- **Verified Limits (`#4890044`, `#4889837`):** Official docs list `5 req/min`, `10 concurrent tasks/place`, `5 min` max timeout, `4 MB` payload, and `450 KB` logs—**but Roblox enforces an undocumented ~30 task creations per rolling hour cap across ALL universes/places owned by the API-key holder** (`429 RESOURCE_EXHAUSTED`).
- **Mandatory CI Architecture:**
  - **NEVER** spawn 1 Open Cloud task per test file or per Jest suite.
  - Pack **all** server regression checks, economy ticks (500–1,000 simulated rounds), and DataModel integrity assertions into **1 single consolidated 5-minute Open Cloud Luau Execution task per commit** (invoked via `open_cloud_invoke` or CI).
  - Run **95%+** of rapid commit-by-commit tests locally on **`rbx-headless` (`34 ms`) + `Lune`**.
  - Isolate dedicated CI service accounts per repository so parallel repos do not starve one owner's 30/hr pool.

### 2. Mid-Build Physical Mobile Smoke Test (Mandatory Before Launch)
Studio and Headless Studio cannot catch every live-client trap (`EditableMesh` ~8-mesh client wall `#4219561`, Server Authority live-only seat desyncs `#4738901`, real touch ergonomics, and mobile thermal throttling). Mid-build, publish to an isolated staging place and test on a real **2–4 GB mobile phone**:
- Open Developer Console (`F9`) -> verify `GraphicsTexture` and `GraphicsMeshParts` stay flat across 10 minutes of play (no mipmap blur lock, no OOM).
- Verify first-action completion under **20 seconds** on touch controls with zero UI overlap.
- Verify `Player.Presence == Connected` handles pre-roll loading cleanly.

### 3. Studio MCP Failure & OTA `Assistant.rbxm` Corruption Recovery Runbook

When Studio MCP throws `name: null`, `Target is not reachable`, or fails to attach on huge places, apply these Roblox Staff-verified fixes:

| Symptom / Failure Mode | Root Cause (Verified DevForum Thread) | Exact Recovery Procedure |
| :--- | :--- | :--- |
| `name: null`, `Target is not reachable`, `Failed to load plugin Assistant.rbxm OTA` on huge places | Corrupted Over-The-Air Assistant plugin cache (`#4849787`, Staff `@yohooyohoo`) | **Windows PowerShell 5.1:**<br>`Remove-Item "$env:LOCALAPPDATA\Roblox\OTAPlugins\Deployed\BuiltInStandalonePlugins\Assistant.rbxm" -Force`<br>**macOS:**<br>`rm -f ~/Library/Roblox/OTAPlugins/Deployed/BuiltInStandalonePlugins/Assistant.rbxm`<br>Then **restart Roblox Studio TWICE** (first launch redownloads clean OTA binary; second launch binds MCP). |
| Place opens (~1.2s) faster than `sabuiltin_Assistant.rbxm` (~1.8s) and MCP silently misses attach | Studio startup race condition (`#4858349`, Staff `@Urukeli`) | Quit all Studio instances (`Stop-Process -Name RobloxStudioBeta` on Windows or `killall RobloxStudio` on macOS), wipe `~/Library/Roblox/AssistantSettings/` (macOS) / reset Assistant MCP toggle, open Studio Start Page first, wait 3s, then open place. |
| Claude Code `2.1.281+` MCP handshake suddenly fails | MCP protocol negotiation mismatch (`#4896239`, Staff `@yipiokay`) | Launch Claude Code with legacy negotiation fallback:<br>PowerShell: `$env:MCP_PROTOCOL_NEGOTIATION="legacy"; claude`<br>Bash/Zsh: `MCP_PROTOCOL_NEGOTIATION=legacy claude` |
| `mcp.bat` crashes on Windows startup | Special character (`&`) in Windows username/path (`#4998177`) | Relocate MCP working directory / wrapper script to a clean ASCII path without `&` or spaces (e.g., `C:\RobloxDev\mcp\`). |
| Headless Studio MCP Team Create reopening fails immediately after close | Server-side Team Create lock cooldown (`#5038555`) | Call `close_place` cleanly (never force-kill) and wait **30 seconds** before re-opening the same Team Create place. |

---

## Cross-Links
- Need the Track-1 `scripts/check.ps1` and `rokit.toml`? See [Solo MVP Sprint Playbook](./solo-mvp-sprint.md).
- Need pre-2027 deprecation & compliance grep checks? Run [Feb 2027 Migration Audit Playbook](./feb-2027-migration-audit.md).
- Need full academic VLM/ABM/LiveOps context? Read [KB 07 — Autonomous QA, Testing & LiveOps](../kb/07-autonomous-qa-testing-and-liveops.md).
