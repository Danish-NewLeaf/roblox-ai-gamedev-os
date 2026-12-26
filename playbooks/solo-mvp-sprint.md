---
status: ADOPT
verification: L3-Live-Verified / L2-Primary-Docs-Code
leverage: Critical
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Pure-MCP unversioned scripting, blind vibe-coding, unpinned Wally-only templates"
---

# Playbook: Solo MVP Sprint (Day-1 Tier 1) to Commercial Indie Upgrade (Week-2 Tier 2)

> **Purpose:** An immediately executable, YAGNI-disciplined engineering runbook that takes a solo developer or small AI-native team from zero to a published, mobile-safe playable MVP in **48 hours (Tier 1)**—and then upgrades proven retention winners into a deterministic, CI-gated commercial architecture in **Week 2 (Tier 2)** without throwing away code.
>
> **Companion Knowledge Base:** [KB 02 — Agentic Coding, MCP & Sync](../kb/02-agentic-coding-mcp-and-sync.md) · [KB 03 — Luau Architecture Exoskeleton](../kb/03-luau-architecture-exoskeleton.md) · [KB 08 — Anti-Slop, Growth & Monetization](../kb/08-anti-slop-growth-monetization-and-matrices.md) · [Tech Radar](../radar/tech-radar.md) · [Workspace Rules](../AGENTS.md)

---

## 0. YAGNI Stage Gate: Do Not Over-Engineer Day 1

A fatal failure mode in 2026 AI Roblox development is installing Rojo, Jecs, Blink, SLIM, and Server Authority on Hour 1—only to discover at Hour 48 that players bounce in 25 seconds because the core loop isn't fun.

| Stage | Target Goal | Toolchain Enabled | Explicitly Skipped (YAGNI) | Graduation Trigger |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1: 48-Hour Solo MVP** | Ship a clean vertical slice and validate first-60s fun & D1 retention | Antigravity / Cursor / Claude Code + **Native Script Sync** + **Built-In Studio MCP** + Git + plain `--!strict` ModuleScripts + `ProceduralModel` + Unified Lighting + `UDim2.fromScale` | Rojo, Rokit, Pesde/Wally, Blink/Zap, Jecs/ECS, SLIM, Server Authority, external LLM NPCs | `< 25%` 30s bounce rate, `> 5%` D1 retention, `>= 8 min` avg playtime |
| **Tier 2: Week-2 Commercial Indie** | Harden persistence, networking, mobile perf & CI for paid traffic & scaling | **Rojo** + **Rokit** + `luau-lsp` + `Selene` + `StyLua` + `Lune` + **`rbx-headless`** + **Blink** + **ProfileStore** + **Trove** + Blender MCP + `AnalyticsService` + `ConfigService` | Headless Studio MCP, SLIM (until >50 players/large map), Server Authority (unless competitive PvP/physics), 4-tier Runtime AI | Ready for `$5–$16/day` ad seeding, Moments & 5-angle creator bursts |

---

## 1. Part 1 — Day-1 / 48-Hour Solo MVP Sprint (Tier 1)

### Hours 0–2: Zero-Friction Environment & Single-Writer Sync Setup
1. **Create an Isolated Git Repo & Place Folder:**
   - Initialize a clean repo on disk (`git init`) alongside your local `.rbxl` working place.
   - Copy the **Starter `AGENTS.md`** from [Section 3.3](#33-starter-repo-agentsmd-single-writer--read-first--20262027-guardrails) into the repo root *before* prompting any agent. *(If a teammate uses Claude Code, mirror or copy it as `CLAUDE.md`.)*
2. **Enable Native Script Sync (Disk = Sole Code Writer):**
   - In Roblox Studio, enable **Script Sync** so Studio mirrors `ServerScriptService`, `ReplicatedStorage`, and `StarterPlayer` scripts directly to local `.luau` files on disk.
   - *Why Script Sync beats pure-MCP on Tier 1:* Pure-MCP script editing burns massive tokens reading/rewriting large files over tool calls. Native Script Sync gives Antigravity / Cursor / Claude Code instant disk I/O and Git rollback with zero Rojo boilerplate.
3. **Enable Roblox Studio Built-In MCP Server (Eyes & Playtester Only):**
   - In Roblox Studio: **Assistant** -> `...` -> **MCP Servers** -> toggle **Enable Studio as MCP server** -> connect your client (Antigravity / Cursor / Claude Code) or install `Roblox/roblox-studio-agent-plugin`.
   - **Enforce the Single-Writer Sync Law:** Configure `AGENTS.md` so the agent NEVER calls Studio MCP `multi_edit` or `execute_luau` to rewrite disk-synced `.luau` scripts. Studio MCP is strictly for `search_game_tree`, `inspect_instance`, 3D scene edits, `start_stop_play`, `get_console_output`, and `screen_capture`.
4. **Enforce the Account Air-Gap Firewall:**
   - Do **not** run experimental `generate_mesh`, `generate_texture`, or `store_image` calls on your primary DevEx or Group-owner account (corroborated permanent termination trap via hidden auto-uploads—see [Asset Factory Playbook](./asset-factory-pipeline.md#0-mandatory-pre-flight-account-air-gap--license-firewall)).

### Hours 2–6: Spec-First Architecture & `< 20s` Onboarding Funnel
Before writing gameplay code, lock a 1-page `DESIGN.md` covering:
- **Core Loop (1 sentence):** Action -> Reward -> Upgrade -> Prestige/Rebirth or Social Flex.
- **Data Schema:** Plain typed Luau `export type PlayerData = { ... }` stored under RTBF-compliant keys (`User_{UserId}` with `{ player.UserId }` metadata).
- **Mandatory `< 20s` First-Action Spawn Funnel:**
  - *Empirical Ground Truth (`r/robloxgamedev` `#1sakqj4`, *Sunny Farm* `#1yhskhp`):* Default spawns lose **~45% of players in 30 seconds**; forcing one unmistakable action within **15–20 seconds** cuts 30s drop-off to **18%** and trimming tutorials from **5 steps to 3 steps** lifts D1 from **6% to 15%**.
  - **Pre-Roll Ad Safety Gate:** NEVER start round timers, spawn vulnerable characters, or fire tutorials on `PlayerAdded`! Mobile F2P players may be watching a skippable pre-roll video ad (`Enum.PlayerPresence.Loading`). Gate spawn/tutorial strictly on `player.Presence == Enum.PlayerPresence.Connected` + `player:LoadCharacterAsync()` (see [Feb 2027 Migration Audit](./feb-2027-migration-audit.md#5-audit-5-playeradded-round-starts--playerpresence--loadcharacterasync)).

### Hours 6–20: Atomic System Implementation (Read-First Discipline)
Build **one isolated module per agent session** (fresh session per system prevents context decay and the "Sledgehammer Effect"):
1. **Prompt Order (Always Invoke Read-First):**
   - Force the agent to inspect target DataModel folders (`search_game_tree` scoped to `ServerScriptService`/`ReplicatedStorage`/`StarterPlayer`—never dump CoreScripts!) and read existing reference modules before creating files (`+9.8pp` to `+17.8pp` verified pass-rate lift on `OpenGameEval`).
2. **Modern 2026 APIs Only from Hour 1 (Zero Migration Debt):**
   - Put `--!strict` at the top of every gameplay script (`--!nocheck` atop any huge static catalog/localization table to prevent Studio's 14 GB RAM New Type Solver crash).
   - Use **Input Action System** (`InputContext`, `InputAction`, `InputBinding`) + `UserInputService.PreferredInput` (never `ContextActionService` or `TouchEnabled` UI hacks).
   - Use **`AnimationConstraint`** / `IKControl` for R15 character logic (zero `Motor6D` `C0`/`C1` or `IsA("Motor6D")` checks ahead of the **Feb 18, 2027** no-opt-out cutoff).
   - Keep **100% of economy, currency, hit validation, and Game Pass ownership checks server-authoritative** (*"the client asks; the server decides"*).
   - Bind every `:Connect()` inside a lightweight cleanup table (upgraded to `Trove` in Week 2) and clean up on `PlayerRemoving` / `Destroying`.
3. **Commit Every Green Vertical Slice:**
   - After each atomic system (Currency/Save -> Core Action -> Upgrade Shop -> HUD -> Audio/VFX), verify via Studio MCP `start_stop_play` + `get_console_output` (0 errors) and run `git commit`.

### Hours 20–36: Anti-Slop Visual Pass, Responsive Mobile UI & Mid-Build Staging Publish
1. **Destroy the "Monochromatic Grey-Box" Trap:**
   - Use `ProceduralModel` (`Generator` ModuleScript + `OnGenerate`) for stylized architectural shells and modular props (zero runtime script overhead, crisp silhouettes).
   - Configure **Unified Lighting** (`Lighting.LightingStyle = Enum.LightingStyle.Realistic`), add **`Atmosphere`** (`Density`, `Haze`, palette-locked `Color`/`Decay`), subtle **`BloomEffect`** (`Threshold >= 1.0`), and **`ColorCorrectionEffect`** (`Contrast` `0.1–0.25`).
   - Run a **Screenshot-in-the-Loop Visual Critique**: capture 3 angles via `Roblox_Studio:screen_capture` and critique lighting contrast, sightlines, and scale before proceeding.
2. **Zero-Break Mobile HUD:**
   - Use strictly `UDim2.fromScale(...)` + `UIAspectRatioConstraint` + `UIStroke` + `UIGradient` (zero pixel `Offset`, zero full-screen `CanvasGroup`s).
   - Keep interactive buttons away from bottom-left (mobile thumbstick), bottom-right (jump button), and top-left (chat/menu bar).
   - Validate across phone portrait/landscape and tablet layouts using the built-in `rbx-device-simulator-lua` skill + `screen_capture`.
3. **Mid-Build Staging Publish Smoke Test (Hour 28 — Mandatory):**
   - Publish to a private staging place early (catches publish-blocking runtime generation bugs like *Scuppy*'s Hour-23 freeze and client-only `EditableMesh` non-serialization traps before launch night).
   - Open on an actual mobile phone (2–4 GB RAM) and check Developer Console (`F9`) memory (`GraphicsTexture`, `GraphicsMeshParts`) and touch ergonomics.

### Hours 36–48: Launch Readiness & Organic Validation
1. **Compliance & Discovery Gate:**
   - Complete the **IARC / Content Maturity Questionnaire** in Creator Hub (missing questionnaires suppress Home Recommendations).
   - Verify `TextService:FilterStringAsync` on any player-editable text and `PolicyService` + exact 100% numeric odds on any paid random items.
2. **Minimal Telemetry Hook:**
   - Instrument `AnalyticsService:LogOnboardingFunnelStepEvent` (Steps 1–3) and `LogEconomyEvent` (keeping `<= 100` canonical SKUs and `<= 8,000` field combinations).
3. **High-Trust Thumbnail & Seeding Launch:**
   - Capture a dramatic, posed **in-engine Studio render** (`1920×1080`) matching actual gameplay—avoid misleading glossy AI thumbnails that trigger dislike bombing among older players.
   - Record 3–5 **Zero-Intro** (`0.0–1.5s` peak action) vertical clips for **Roblox Moments** (1-tap Join) and TikTok/Shorts/Reels.

---

## 2. Part 2 — Week-2 Commercial Indie Upgrade (Tier 2 Exoskeleton)

Once your Tier-1 MVP crosses `< 25%` 30s churn and `> 5%` D1 retention, execute this 1-day upgrade so AI agents and human teammates can scale to 50k–170k lines of Luau without regression spirals.

### Step 1: Pin Toolchain Binaries with `Rokit`
Install [Rokit](https://github.com/rojo-rbx/rokit) and bootstrap deterministic tool binaries using the `rokit.toml` template in [Section 3.1](#31-ready-to-copy-rokittoml--bootstrap-commands). Pinning exact versions prevents agent/CI drift across Windows and macOS.

### Step 2: Switch Sole Code Sync from Script Sync -> `Rojo`
1. **Disable native Script Sync** in Roblox Studio first (never run Script Sync and Rojo concurrently—Single-Writer Sync Law!).
2. Map `src/ServerScriptService`, `src/ReplicatedStorage`, and `src/StarterPlayer` inside `default.project.json`.
3. Generate `sourcemap.json` via `rojo sourcemap default.project.json --output sourcemap.json` so `luau-lsp` understands every Studio `Instance` path.
4. Keep **Studio MCP** restricted to read-only inspection, playtests, profiling, and 3D scene edits. *(Team Create alternative: if your studio is heavily 3D/Studio-first and wants Studio as sole truth with Git JSON diffs, use [`Ransomwave/azul`](https://github.com/Ransomwave/azul) instead of Rojo—never both.)*

### Step 3: Replace Raw Remotes, Raw DataStores & Naked Connections
- **Networking (`Blink` or `Zap`):** Replace untyped `RemoteEvent:FireServer(...)` calls with a single `.blink` (pure Luau compiler, top benchmark throughput) or `.zap` (Rust CLI) IDL schema. Compiling `.blink` emits strictly typed `Server.luau` and `Client.luau` buffer modules—turning argument-order drift and missing server payload validation into instant `luau-lsp` compile errors while slashing bandwidth `10x–1000x`.
- **Persistence (`ProfileStore`):** Replace raw `DataStoreService` wrappers with session-locked **ProfileStore** using `User_{UserId}` keys + `{ player.UserId }` metadata (eliminates item-duplication exploits on rapid server hops and automates GDPR/RTBF deletion).
- **Lifecycle (`Trove`):** Ban naked `:Connect()` in gameplay systems; bind every `RBXScriptConnection`, task thread, and ephemeral `Instance` to a scoped `Trove` cleaned on state exit or `PlayerRemoving`.
- **Optional Cross-Runtime Packages (`Pesde`) & ECS (`Jecs`):** If adopting complex multi-system simulations (100+ entities/items), add `pesde` (native Roblox + Lune package targets) and `Ukendio/jecs` (zero-dependency pure-Luau ECS testable in milliseconds in `Lune`/`rbx-headless`).

### Step 4: Enforce the Deterministic Track-1 Gate (`scripts/check.ps1`)
Copy [Section 3.2](#32-windows-powershell-51-safe-track-1-gate-scriptscheckps1) into `scripts/check.ps1` and require every coding agent to pass `.\scripts\check.ps1` (`exit 0`) *before* touching Studio MCP or opening a PR.
- Pure-Luau logic tests run in **`Lune`** (`lune run tests/unit/init.luau`).
- Multi-client DataStore/MemoryStore/Http fault-injection integration tests run in **`Intelfy-Co/rbx-headless`** (`34 ms` median, zero Studio GUI launch—see [Autonomous QA Loop Playbook](./autonomous-qa-loop.md#phase-b-track-1-deterministic-cli--chaos-gate-34-ms-median)).

### Step 5: Upgrade Assets & LiveOps for Paid Traffic
- Route hero props and creatures through the [Asset Factory Playbook](./asset-factory-pipeline.md) (Paid Meshy 7.x -> `blender_blender` MCP decimation & OpenGL `+Y` 512/1024px baking -> Open Cloud `"Model"`/`"Image"` -> `AssetCatalog` `MeshId` instancing).
- Wire **`ConfigService`** for zero-restart live balance tuning and A/B experiments (`rbx-configs-experimentation`), plus Open Cloud **Thumbnail Personalization** (always call **`update`**, NEVER `create`, or A/B experiment statistics reset!).

---

## 3. Ready-to-Copy Starter Artifacts

### 3.1 Ready-to-Copy `rokit.toml` & Bootstrap Commands

Run these Windows PowerShell 5.1 commands once in your project root to let Rokit resolve and pin the exact latest verified GitHub release tags into `rokit.toml`:

```powershell
# Bootstrap Tier-2 toolchain (Windows PowerShell 5.1 safe)
rokit init
rokit add rojo-rbx/rojo
rokit add lune-org/lune
rokit add Kampfkarren/selene
rokit add JohnnyMorganz/StyLua
rokit add JohnnyMorganz/luau-lsp
rokit add 1Axen/blink
rokit add pesde-pkg/pesde
rokit add Intelfy-Co/rbx-headless@0.6.1
rokit install
```

Resulting `rokit.toml` layout (replace `<pinned-release-tag>` with the exact tags written by `rokit add`—never commit unpinned floating versions in CI):

```toml
# rokit.toml — Deterministic Tier-2 Roblox AI Reliability Exoskeleton
[tools]
rojo = "rojo-rbx/rojo@<pinned-release-tag>"
lune = "lune-org/lune@<pinned-release-tag>"
selene = "Kampfkarren/selene@<pinned-release-tag>"
stylua = "JohnnyMorganz/StyLua@<pinned-release-tag>"
luau-lsp = "JohnnyMorganz/luau-lsp@<pinned-release-tag>"
blink = "1Axen/blink@<pinned-release-tag>"          # Or swap for red-blox/zap
pesde = "pesde-pkg/pesde@<pinned-release-tag>"      # Or UpliftGames/wally for Roblox-only
rbx-headless = "Intelfy-Co/rbx-headless@0.6.1"
```

---

### 3.2 Windows PowerShell 5.1-Safe Track-1 Gate (`scripts/check.ps1`)

> **Windows PowerShell 5.1 Compatibility Note:** Uses explicit `;` separation and `$LASTEXITCODE` checks (zero `&&` / `||` syntax, zero POSIX utilities) so it executes reliably on stock Windows 10/11 PowerShell 5.1 and CI runners.

```powershell
# scripts/check.ps1 — Deterministic Track-1 AI Verification Gate (PowerShell 5.1 Safe)
param(
    [string]$ProjectFile = "default.project.json",
    [string]$BlinkFile = "net/events.blink",
    [string]$SourceDir = "src",
    [string]$UnitEntry = "tests/unit/init.luau",
    [string]$HeadlessDir = "tests/headless",
    [switch]$SkipHeadless
)

$ErrorActionPreference = "Stop"

function Invoke-GateStep {
    param(
        [Parameter(Mandatory = $true)][string]$Label,
        [Parameter(Mandatory = $true)][scriptblock]$Action
    )
    Write-Host "`n==> [GATE] $Label" -ForegroundColor Cyan
    $global:LASTEXITCODE = 0
    & $Action
    if ($LASTEXITCODE -ne 0) {
        Write-Error "[FAIL] $Label exited with code $LASTEXITCODE"
        exit $LASTEXITCODE
    }
    Write-Host "[PASS] $Label" -ForegroundColor Green
}

# 1. Compile typed networking IDL (Blink) if present
if (Test-Path $BlinkFile) {
    Invoke-GateStep "Blink IDL compile ($BlinkFile)" {
        blink $BlinkFile
    }
}

# 2. Refresh Rojo sourcemap for full DataModel + Instance type awareness
if (Test-Path $ProjectFile) {
    Invoke-GateStep "Rojo sourcemap ($ProjectFile)" {
        rojo sourcemap $ProjectFile --output sourcemap.json
    }
}

# 3. Static type check under Luau New Type Solver
Invoke-GateStep "luau-lsp analyze ($SourceDir)" {
    $lspArgs = @("analyze")
    if (Test-Path "sourcemap.json") {
        $lspArgs += @("--sourcemap", "sourcemap.json")
    }
    if (Test-Path ".vscode/settings.json") {
        $lspArgs += @("--settings", ".vscode/settings.json")
    }
    $lspArgs += $SourceDir
    & luau-lsp @lspArgs
}

# 4. Lint for globals, shadowed variables, and deprecated Roblox APIs
Invoke-GateStep "Selene lint ($SourceDir)" {
    selene $SourceDir
}

# 5. Enforce deterministic Luau formatting
Invoke-GateStep "StyLua format check ($SourceDir)" {
    stylua --check $SourceDir
}

# 6. Pure-Luau unit tests via Lune (milliseconds, zero Studio overhead)
if (Test-Path $UnitEntry) {
    Invoke-GateStep "Lune pure-Luau unit tests ($UnitEntry)" {
        lune run $UnitEntry
    }
}

# 7. Headless multi-client & DataStore/Http chaos tests via rbx-headless (34ms median)
if ((-not $SkipHeadless) -and (Test-Path $HeadlessDir)) {
    Invoke-GateStep "rbx-headless integration & fault-injection suite ($HeadlessDir)" {
        rbx-headless $HeadlessDir --jobs 8 --json
    }
}

Write-Host "`n[ALL TRACK-1 GATES PASSED] Safe to sync and run Studio MCP verification." -ForegroundColor Green
exit 0
```

---

### 3.3 Starter Repo `AGENTS.md` (Single-Writer + Read-First + 2026/2027 Guardrails)

Copy this concise `AGENTS.md` into the root of every new Roblox repository—**Antigravity, Codex, and Cursor** auto-load it out of the box *(friends using Claude Code can copy/symlink the exact same file as `CLAUDE.md`)*:

```markdown
# Project Engineering Rules (AGENTS.md)

## 1. Single-Writer Sync Law (CRITICAL)
- **Disk (`src/` + Git) is the SOLE source of truth for all `.luau` and `.blink` code** (synced via Script Sync in Tier 1, or Rojo in Tier 2).
- **NEVER** call Roblox Studio MCP `multi_edit` or `execute_luau` to rewrite disk-synced scripts. Use Studio MCP strictly for read-only inspection (`search_game_tree`, `inspect_instance`), 3D/UI scene inspection, playtesting (`start_stop_play`, `get_console_output`), and `screen_capture`.
- Never attach more than one write-enabled AI agent to the same Studio place or Team Create session.

## 2. Dependency-Targeted Read-First Protocol (+9.8pp to +17.8pp Proven Lift)
- Before modifying ANY script or DataModel subtree, inspect the exact target instances (`search_game_tree`, `inspect_instance`) and read referenced modules (`script_grep`, `script_read`) scoped strictly to `ServerScriptService`, `ReplicatedStorage`, and `StarterPlayer`.
- **NEVER** dump all scripts in the place (pulls Roblox CoreScripts and overflows context).
- Propose a concise step-by-step plan before multi-file edits. Keep modules modular (<300 lines) and work one system per session.

## 3. Mandatory Verification Gate Before Reporting Done
- On Tier-2 repos, run `powershell -ExecutionPolicy Bypass -File .\scripts\check.ps1` and pass with `exit 0` BEFORE triggering Studio MCP playtesting.
- Confirm zero unhandled Server/Client errors in `get_console_output` and reset `workspace.CurrentCamera.CameraType` if altered during capture.

## 4. Security, Architecture & Mobile Performance Laws
- **Server Authority:** The client asks; the server decides. Validate every purchase, currency mutation, cooldown, and hit server-side. Never trust client-supplied prices, ownership flags, or unclamped `InputAction` vectors.
- **Typing:** Use `--!strict` in gameplay modules; ban `:: any` escape hatches. Place `--!nocheck` at the top of massive generated/static data or localization tables (prevents Studio's 14 GB RAM New Type Solver crash).
- **Lifecycle:** Never leave naked `:Connect()` calls—bind all connections/tasks/instances to a scoped `Trove` (or `Vide` scope) and clean on `PlayerRemoving`/`Destroying`.
- **Mobile UI & Assets:** Use strictly `UDim2.fromScale` + `UIAspectRatioConstraint` (zero pixel `Offset`, zero full-screen `CanvasGroup`s). Keep props `<= 4k` tris (`256–512px`), hero `<= 15k` (`1024px` max), `Box`/`Hull` colliders (ban `PreciseConvexDecomposition` on props), and pooled/destroyed `AudioEmitter`s.
- **Account Firewall:** NEVER invoke `generate_mesh`, `generate_texture`, or `store_image` on a DevEx/Group-owner account.

## 5. Banned Legacy APIs (Use Modern 2026/2027 Replacements)
| BANNED Legacy Pattern | REQUIRED 2026/2027 Replacement |
| :--- | :--- |
| `Motor6D` `C0`/`C1` or `IsA("Motor6D")` on R15 | `AnimationConstraint` + `BallSocketConstraint` + `IKControl` (**Hard cutoff Feb 18, 2027**) |
| Bare `rbxassetid://` for dynamically updated assets | Explicit `&version=N` (`Content.fromUri`) or `AssetService:GetLatestVersionUriAsync()` (**Jan–Feb 2027**) |
| `GenerationService:GenerateMeshAsync` | `GenerationService:GenerateModelAsync(inputs, schema)` |
| `ContextActionService:BindAction` / `TouchEnabled` UI sniff | `InputContext` + `InputAction` + `InputBinding` + `UserInputService.PreferredInput` |
| Starting rounds/tutorials on `PlayerAdded` / `LoadCharacter()` | Gate on `Player.Presence == Enum.PlayerPresence.Connected` + `Player:LoadCharacterAsync()` |
| `TeleportService:TeleportPartyAsync` | `Player.PartyId` + `SocialService:GetPlayersByPartyId()` + `TeleportAsync` (`ReservedServerId`) |
| `Chat:FilterStringForBroadcast` / unfiltered signs | `TextService:FilterStringAsync` (check `player.Parent == Players`, max 1/player/60s, `>20% '#'` killswitch) |
| Legacy `Sound` / `SoundGroup` for 3D acoustic spaces | Modular Audio API (`AudioPlayer` -> `Wire` -> pooled `AudioEmitter`) |
| `wait()` / `spawn()` / `delay()` / `Humanoid:LoadAnimation()` | `task.wait()` / `task.spawn()` / `task.delay()` / `Animator:LoadAnimation()` or `AnimationGraph` |
| Username/GUID DataStore keys / unguarded loot boxes | `User_{UserId}` RTBF template + `{player.UserId}` metadata; `PolicyService` + 100% numeric odds |
```

---

## 4. Next Steps After Completing This Sprint
- Need clean 3D props, rigged characters, Figma HUDs, or spatial SFX? Execute [Playbook: Asset Factory Pipeline](./asset-factory-pipeline.md).
- Ready to automate multi-client chaos tests and dual-oracle visual QA? Execute [Playbook: Autonomous QA Loop](./autonomous-qa-loop.md).
- Upgrading an existing pre-2026 place file? Run [Playbook: Feb 2027 Migration Audit](./feb-2027-migration-audit.md) first.
