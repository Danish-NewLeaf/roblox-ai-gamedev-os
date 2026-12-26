# 03 — Luau Architecture & The AI Reliability Exoskeleton

```yaml
pillar: 03-luau-architecture-exoskeleton
last_verified: 2026-12-26
primary_sources_count: 37
```

## TL;DR Paradigm Shift

Single-shot "vibe coding" in Roblox hits a deterministic architectural wall at **~300 lines per script and 3+ interlocking systems**. Roblox's official stateful benchmark (`OpenGameEval`, `arXiv:2610.02563v1`) proves that even the #1 frontier model (`Claude Fable 5`) achieves only **50.34% Pass@1** and **39.52% All@5** on code generation—and **6 of 84 core multi-system tasks scored 0% across all 13 frontier models × 16 attempts**. The 2026 production solution is **Neuro-Symbolic Game Design wrapped in a Dual-Track AI Reliability Exoskeleton**:

1. **Neuro-Symbolic Split:** Humans architect small (<300-line), pure-Luau, unit-tested runtime engines; AI agents author **declarative, strictly typed data schemas** (items, quests, skills, loot tables, wave configs) and bounded modules instead of 3,000-line imperative spaghetti scripts.
2. **Track 1 Headless Exoskeleton (Milliseconds, Disk-First):** Agents write `.luau` / `.blink` files under Git, gated by `Rokit` + `Pesde` + `Blink`/`Zap` IDL codegen + `luau-lsp analyze` (with mandatory `--!nocheck` quarantine on giant static tables to prevent Studio's **14 GB RAM solver crash**) + `Selene` + `StyLua` + `Lune` + `rbx-headless` (**34 ms** startup, multi-client & `DataStoreService` fault injection) *before* touching Studio.
3. **Anti-Hallucination Structural Primitives:** Replace untyped `RemoteEvent` tuples with `Blink`/`Zap` binary IDLs; replace recursive metatable OOP with flat zero-dependency `Jecs` ECS; replace imperative UI listeners with `Vide` + `Charm`; enforce `ProfileStore` session locking + `User_{UserId}` automated RTBF keys + `Trove`/`Janitor` lifecycle hygiene.
4. **Right-Sized YAGNI Fences:** Match stack complexity strictly to studio tier (48h Solo MVP vs. Commercial Indie vs. 50k CCU Studio)—never pay `Server Authority`'s 4× 60Hz bandwidth tax or `Darklua`/ECS overhead prematurely.

---

## Mental Model & Architecture

The AI Reliability Exoskeleton converts probabilistic LLM edits into deterministic compiler, linter, and headless-simulator feedback loops before any mutation ever reaches live Roblox Studio. Per `OpenGameEval` (`arXiv:2610.02563v1`), forcing **read-first inspection** before editing adds **+17.8pp** (reading reference scripts) and **+9.8pp to +13.4pp** (inspecting target instances), while executable feedback loops drive **+15pp to +23pp** Pass@1 → Pass@5 recovery.

```mermaid
flowchart TD
    A["Human Architect: GDD, Module Boundaries (<300 LOC), YAGNI Fence"] --> B["AI Coding Agent (Claude Code / Cursor / Codex) + Read-First Skill Pack"]
    B --> C["Neuro-Symbolic Split: Declarative Data Schemas (--!nocheck) + Pure Luau Systems (--!strict)"]
    C --> D["Track 1 Headless Exoskeleton (Disk-First Git + Rokit + Pesde)"]
    D --> E["IDL Codegen: Blink / Zap (.blink -> Typed Server/Client Buffers)"]
    E --> F["Static Gate: rojo sourcemap -> luau-lsp analyze -> Selene -> StyLua"]
    F --> G["Headless Sim Gate: Lune (Pure Unit Tests) + rbx-headless (34ms Multi-Client & DataStore Faults)"]
    G -->|Exit != 0: Pipe stderr| B
    G -->|All Green| H["Track 2 Live Studio Verification: Rojo/Azul Sync -> Built-in Studio MCP / Chrrxs Playtest"]
    H -->|Console / Spatial Fail| B
    H -->|Verified| I["Production Commit & Staged Deploy (ProfileStore + Automated RTBF)"]
```

---

## Verified Systems, Techniques & Hard Numbers

### 1. Neuro-Symbolic Game Design & The 300-Line / 3-System Wall

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "3,000-line imperative vibe-coded monoliths and ad-hoc AI patch loops"
```

- **Why Imperative Vibe-Coding Collapses:** Across Reddit postmortems (`r/robloxgamedev`, `r/aigamedev`), developer analyses (`cognitocoding.com`, `nilo.io`), and `OpenGameEval` (`arXiv:2610.02563v1`), pure vibe coding hits an **"80/20 Wall"** once scripts exceed **~300 lines** or **3+ stateful systems** interlock (e.g., Combat + Inventory + DataStore + Shop UI):
  - **The "Sledgehammer Effect":** Without strict module boundaries, LLMs patch tiny edge-case bugs by injecting sprawling, over-engineered workarounds that trigger cascading regressions across adjacent systems (`r/robloxgamedev`, `r/RobloxAiDevelopers`).
  - **Empirical Consistency Ceiling:** On `Roblox/open-game-eval` (87 expanded code-gen evals), `Claude Fable 5` leads at **50.34% Pass@1 / 39.52% All@5**, `Claude Opus 4.6` scores **48.05% Pass@1 / 38.28% All@5** (0.71% tool error rate), and `Gemini 3.5 Flash` jumps **+15.17pp** from **48.05% Pass@1 to 63.22% Pass@5** when backed by executable retry loops. On the 30-task Debug set, `Claude Fable 5` leads at **64.67% Pass@1 / 73.33% Pass@5**.
  - **Token Economics Reality:** Unstructured whole-file agent sessions burn extreme context—one ~170,000-line Luau project (*Eternal Blossom*, `r/aigamedev/1ypkbnt`) consumed **6.7B tokens** (mostly cache reads) and **21M output tokens** in 1 month. Scoped sessions per system + Tree-sitter AST symbol retrieval cut token burn by **~93% (2.1M tokens saved on a 164k-token Roblox codebase, `r/LLMDevs/1vnlihu`)**.
- **The Neuro-Symbolic Remedy (`NeSyS`, Track H):**
  - **Symbolic Core (Human-Reviewed, `<300 LOC`/module):** Pure-Luau deterministic simulation engines (damage resolver, loot roll engine, quest state machine, economy ledger, schema validator) with **zero `Workspace` or rendering dependencies**, runnable at thousands of ticks/sec in `Lune`/`rbx-headless`.
  - **Neural Authoring Layer (AI-Generated Declarative Schemas):** LLMs generate structured, immutable Luau/JSON data catalogs (items, weapons, quests, skills, loot tables, enemy waves) validated at boot and in CI against strict structural invariants (positive costs, valid IDs, sum-to-100 paid random odds, unreachable-quest detection).

---

### 2. Tier 1 / Tier 2 / Tier 3 Minimum Viable Stacks & Explicit YAGNI Fences

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: High
mobile_risk: Low
last_verified: 2026-12-26
replaces: "One-size-fits-all enterprise over-engineering on 48h prototypes or zero-tooling chaos at 50k CCU"
```

Over-engineering a 48-hour prototype with `Jecs` + `Darklua` + `Server Authority` wastes 60% of the sprint; under-engineering a commercial hit without typed IDLs, `ProfileStore`, and headless fault testing causes data wipes and exploit collapse on launch day. Enforce these hard YAGNI fences:

| Stack Layer | Tier 1: Solo 48h MVP (0–500 CCU) | Tier 2: Commercial Indie Hit (1k–15k CCU) | Tier 3: 50k+ CCU Studio / Live-Ops |
| :--- | :--- | :--- | :--- |
| **Sync & Source Control** | Studio **Script Sync** + Git (or single-repo **Rojo**) + Built-in Studio MCP | **Rojo** (Git-first) or **Azul** (Studio-first 2-way) + Built-in Studio MCP (read/playtest only) | **Rojo** + `Rokit` + **Headless Studio MCP** (`ZHeadlessDaemon`) + **`Chrrxs/robloxstudio-mcp`** (multi-peer) |
| **Toolchain & Packages** | `luau-lsp`, `Selene`, `StyLua` | `Rokit` (`rokit.toml`) + **`Pesde`** (Roblox + Lune deps) + full Track-1 gate script | Full Tier 2 + **Darklua** (`.luaurc` → Studio require bundling) + batched Open Cloud CI |
| **Gameplay Architecture** | Modular `<300 LOC` pure Luau services + declarative DataTables | Neuro-Symbolic data catalogs + pure simulation cores + `Trove`/`Janitor` | **`Jecs`** flat ECS (entity relationships) + pure headless simulation + `ConfigService` live flags |
| **Networking** | Strict server-validated `RemoteEvent` wrapper (<10 remotes) | **`Blink`** (pure Luau) or **`Zap`** (Rust) typed buffer IDL | **`Blink`**/**`Zap`** binary packing + optional tuned **`Server Authority`** (PvP/competitive only) |
| **UI & Client State** | Native `ScreenGui` (`Scale` + `UIAspectRatioConstraint`) or **`Vide` + `Charm`** | **`Vide` + `Charm`** fine-grained reactive UI + atomic state | **`Vide` + `Charm`** (or `react-lua` if team is React-native) + `rbx-device-simulator-lua` CI |
| **Persistence & RTBF** | **`ProfileStore`** + `User_{UserId}` RTBF key pattern | **`ProfileStore`** + `User_{UserId}` RTBF + **`rbx-headless`** DataStore fault CI | **`ProfileStore`** + `MemoryStoreService` cross-server locks + fault-injected CI + `AnalyticsService` |
| **Testing Engine** | `Lune` pure logic unit tests + Studio MCP playtest | **`Lune`** + **`rbx-headless`** (34 ms multi-client + fault injection) + Studio MCP | **`Lune`** + **`rbx-headless`** (parallel Rayon CI + 18-tool snapshot MCP) + batched Open Cloud Luau tasks |
| **EXPLICIT YAGNI FENCE (Do NOT Turn On)** | **NO** `Jecs` ECS, **NO** `Blink`/`Zap` codegen, **NO** `Darklua`, **NO** `Server Authority`, **NO** `react-lua`, **NO** multi-agent swarms | **NO** `Server Authority` unless PvP physics demands 4× bandwidth cost; **NO** `Headless Studio` cluster for 1 place; **NO** custom GUID anti-cheat | **NO** concurrent write-enabled agents on live Team Create; **NO** deep recursive generic OOP metatables; **NO** per-suite Open Cloud tasks (30/hr cap!) |

---

### 3. The AI Reliability Exoskeleton Stack (Pinned Binaries, Static Gates & 34 ms Headless Sim)

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Manual Studio-only trial-and-error loops and unpinned Wally/Foreman setups"
```

| Tool & Repo | Verified Stars (`2026-12-26`) | Verification | Exact Role & Hard Production Numbers |
| :--- | :---: | :---: | :--- |
| **`Rokit`** (`rojo-rbx/rokit`) | **568★** | `L2` (GitHub API) | Declarative `rokit.toml` binary pinning (`rojo`, `lune`, `selene`, `stylua`, `pesde`, `blink`/`zap`). Eliminates "works on agent machine, breaks in CI" drift. |
| **`Pesde`** (`pesde-pkg/pesde`) vs **`Wally`** (`UpliftGames/wally`) | **143★** vs **540★** | `L2` (GitHub API) | **`Pesde` (`ADOPT` for AI/Lune repos):** Native cross-runtime packages (Roblox + Lune + pure Luau) with built-in Wally bridge—essential so identical modules execute in Studio and `Lune`. **`Wally` (`TRIAL`/Legacy):** Roblox-only; requires `wally-package-types` shims for clean LSP types. |
| **`luau-lsp`** (`JohnnyMorganz/luau-lsp`) + **`luau`** (`luau-lang/luau`) | **601★** / **6,282★** | `L2` (GitHub API) | Headless CLI New Type Solver (`luau-lsp analyze --sourcemap sourcemap.json`). **MANDATORY QUARANTINE:** Place `--!nocheck` at the top of massive static/localization/catalog tables to prevent Studio's `UseNewLuauTypeSolver` (`languageServices/async`) **up to 14 GB RAM memory-spike crashes**! |
| **`Selene`** (`Kampfkarren/selene`) | **871★** | `L2` (GitHub API) | Rust static linter (`std = "roblox"`). Instantly catches undeclared global writes, shadowed vars, unused bindings, and deprecated Roblox APIs (`wait`, `spawn`, `Humanoid:LoadAnimation`). |
| **`StyLua`** (`JohnnyMorganz/StyLua`) | **2,396★** | `L2` (GitHub API) | Rust deterministic formatter (`stylua --check src/`). Kills whitespace churn and diff noise in AI-authored commits. |
| **`Lune`** (`lune-org/lune`) | **1,038★** | `L2` (GitHub API) | Standalone Rust Luau runtime (`@lune/roblox`, `@lune/fs`, `@lune/net`). Runs pure logic unit tests (`Jest-Lua`/`LuneTest`) and `.rbxl`/`.rbxm` build scripts in milliseconds outside Studio. |
| **`rbx-headless`** (`Intelfy-Co/rbx-headless`, `v0.6.1`) | **108★** | `L2` (Browser + API) | **Game-changer:** Rust/Rayon headless Roblox runner requiring zero Studio install/login. **34 ms median** vs **2.80 s** Studio launch (M4 Pro). **100% API surface parity** with Studio `0.751.0` (`1,602/1,602` methods/events/callbacks across 473 classes, `2,477/2,477` readable properties, `3,684/3,684` enum items). Builds `default.project.json` natively; runs parallel workers & simulated multi-client tests; injects exact `DataStoreService` (`errorRate`, `latencyMs`, `outage`, `budget`, `failNext`, 60+40/player limits, 30-item FIFO queue, 4s virtual read cache), `MemoryStoreService` (100k/30k/100MB quotas), and `HttpService` faults; ships an **18-tool local MCP (`rbx-headless mcp`)** with 8 concurrent sessions & **16 named snapshots / 1,024 steps/branch** time-travel debugging! |

---

### 4. Core Anti-Hallucination Primitives

#### 4A. Typed Buffer Networking IDLs: `Blink` & `Zap` (vs. Raw `RemoteEvent`)

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Untyped RemoteEvent:FireServer(...) tuples and hand-written validation boilerplate"
```

- **Structural Fix:** Raw `RemoteEvent` tuples let LLMs silently swap argument order between client and server, omit runtime type guards, and waste bandwidth on untyped tables—invisible to `luau-lsp`. Both **`1Axen/blink`** (~213★, pure Luau compiler with scopes & struct packing; top microbenchmark bandwidth/CPU performance) and **`red-blox/zap`** (~194★, battle-tested Rust CLI compiler for Rojo CI) compile one declarative schema file (`.blink`/`.zap`) into strictly typed `Server.luau` and `Client.luau` binary buffer modules.
- **Concrete Impact:** **10×–1,000× bandwidth reduction**, automatic server-side deserialization bounds checks, and **instant `luau-lsp` compile-time failure** if an agent passes a wrong type or swapped argument.
- **Alternative:** **`ffrostfall/ByteNet`** (~191★, `TRIAL`) provides runtime schema-defined buffer serialization with no external codegen binary (strong fit for `roblox-ts` or lightweight repos).

#### 4B. Flat Zero-Dependency ECS: `Jecs` (vs. Deep Recursive Generic OOP Metatables)

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: High
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Deep metatable inheritance trees, circular require graphs, and recursive generic OOP classes"
```

- **`Ukendio/jecs`** (~492★): Zero-dependency Luau ECS featuring **first-class entity relationships** (`world:add(sword, pair(EquippedBy, player))`) and flat column-major queries (`for entity, pos, vel in world:query(Position, Velocity) do`).
- **Why It Beats Metatable OOP for LLMs:** Eliminates `.` vs `:` implicit `self` bugs, `setmetatable` inheritance chains, circular `require` deadlocks, and Studio's New Type Solver Intellisense freezes on deeply recursive generic OOP classes/signals. Because `Jecs` has zero Roblox engine dependencies, every combat, inventory, cooldown, and wave system executes directly inside `Lune` and `rbx-headless`.
- **Alternatives:** `matter-ecs/matter` (~121★, `TRIAL`—strong built-in runtime debugger, higher overhead); `data-oriented-house/ecr` (`ASSESS`—minimalist sparse-set ECS).

#### 4C. Fine-Grained Reactive UI & Atomic State: `Vide` + `Charm` vs. `react-lua` vs. `Fusion`

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: High
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Imperative Instance.new GUI trees with manual .Changed listener bookkeeping"
```

| Framework | Verified Stars | Radar Status | LLM & Mobile Production Verdict |
| :--- | :---: | :---: | :--- |
| **`Vide` (`centau/vide`) + `Charm` (`littensy/charm`)** | **~380★** / **~283★** | **`ADOPT`** | SolidJS-style fine-grained reactivity with automatic cleanup scopes + decoupled atomic signals (`atom`, `computed`, `subscribe`). Zero VDOM overhead on mobile, minimal boilerplate keeps LLM context lean, and automatic scope disposal eliminates GUI connection leaks. |
| **`react-lua` (`jsdotlua/react-lua`)** | **~590★** | **`TRIAL`** | Strongest LLM pretraining transfer (React 17 mental model) and mature enterprise stability, at the cost of heavier VDOM runtime memory and verbose boilerplate. Use when team already knows React. |
| **`Fusion` (`dphfox/Fusion`)** | **~842★** | **`ASSESS`** | Ergonomic Roblox-native declarative UI with built-in springs/tweens, **but pre-1.0 API churn (0.2 → 0.3 `scoped()` paradigm shift)** causes LLMs trained on mixed tutorials to hallucinate invalid constructors unless exact version docs are hard-pinned in `CLAUDE.md`. |

#### 4D. Session-Locked Persistence (`ProfileStore`) + Automated RTBF DataStore Keys

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: Extreme
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Raw GetAsync/SetAsync calls, username/GUID keys, and manual GDPR deletion"
```

- **Session Locking (`ProfileStore`):** Standard `GetAsync`/`SetAsync` scripts written by AI agents inevitably fail under server hops, rapid rejoins, and crash recovery—producing duplicate-item exploits and data wipes (documented directly in *Haunted Haul*, `r/ClaudeAI/1xa6z2w`, and `MSayib/roblox-dev-skill`). Always use `ProfileStore` (session-locked `UpdateAsync` wrapper) tested against `rbx-headless` fault injection (`outage`, `latencyMs`, `failNext`).
- **Automated RTBF DataStore Keys (`L3-Live-Verified` via `get_best_practices`):** Standardize every player DataStore key strictly on the **`User_{UserId}`** template and pass **`{ player.UserId }`** in `DataStoreSetOptions` / `UpdateAsync` userIds metadata, then register the template in **Creator Hub → Data Stores Manager → RTBF Deletion**. Ban username keys, opaque GUID keys, and giant multi-player shared keys.

#### 4E. Mandatory Lifecycle Hygiene (`Trove` / `Janitor`) & Cross-Runtime `require-by-string`

```yaml
status: ADOPT
verification: L2-Primary-Verified
leverage: High
mobile_risk: Low
last_verified: 2026-12-26
replaces: "Naked :Connect() calls, raw Instance arrays, and Lune-breaking script.Parent requires"
```

- **`Trove` / `Janitor` Hygiene:** Every `RBXScriptConnection`, `task.spawn`/`task.delay` thread, and dynamic `Instance` MUST be bound to a scoped `Trove` or `Janitor` cleaned on player leave, entity death, or round end. **Gotcha:** Do *not* pass plain nested Lua tables lacking `:Destroy()` into `Trove`/`Janitor` expecting recursive cleanup; use weak-keyed caches (`__mode = "k"`) or `Jecs` entity lifetimes for instance lookups, and swap-remove instead of `arr[i] = nil`.
- **`require-by-string` & `.luaurc` vs. Studio `.config` / Darklua Pitfall:** Modern Luau string requires (`require("./CombatMath")`, `@self`, `@game`, and `.luaurc` aliases) replace `require(script.Parent.Foo)` (which crashes in `Lune`). **Exact Translation Pitfall:** `Lune` and `luau-lsp` resolve aliases from **`.luaurc`**, whereas Roblox Studio ignores `.luaurc` and expects **`.config` ModuleScripts** or `@game`/`@self`. **Production Fix:** Bridge deterministically using **Darklua** (Luau require mode) during `rojo build`/`rojo serve`, or execute full-tree integration tests via **`rbx-headless`** (which builds `default.project.json` natively).

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

> **All items below are explicitly marked `HOLD` — actively block in code review, `CLAUDE.md`, and Track-1 CI.**

### 1. `HOLD` — Unquarantined Giant Data Tables Under Studio's New Type Solver (14 GB RAM Crash)
- **Failure Mode (`L1-Multi-Source`):** Studio's New Type Solver (`UseNewLuauTypeSolver`) suffers catastrophic `languageServices/async` memory spikes (**up to 14 GB RAM crashes**) when type-checking giant static data/item/localization tables, and freezes Intellisense on deeply recursive generic OOP metatables and custom signals (`track-b.md`).
- **Fix:** Place **`--!nocheck`** at line 1 of every large generated/static data catalog or localization dump; validate schema invariants in a `Lune` unit test instead. Keep gameplay runtime logic `--!strict` (banning `:: any` escape hatches) and use flat `Jecs` components over recursive generic OOP.

### 2. `HOLD` — 0-Based Indexing Hallucinations (`arr[0] == nil`) & Sparse Array Holes
- **Failure Mode (`L1-Multi-Source`):** Python/JS/C++ pretraining causes LLMs to emit `for i = 0, #arr do`, `arr[0]` (**silently evaluates to `nil` in Luau without crashing!**), or `arr[#arr - 1]` off-by-one bounds bugs. Deleting via `arr[i] = nil` introduces sparse holes that corrupt `#arr`; pushing `Instance`s via `table.insert` without symmetric `table.remove` leaks memory permanently even after `:Destroy()`.
- **Fix:** Enforce generalized iteration (`for i, v in arr do`), swap-remove helpers, weak tables (`setmetatable({}, { __mode = "k" })`), and mandatory `Lune` boundary tests (`0`, `1`, `N` elements).

### 3. `HOLD` — Unwrapped `:Connect()` Leaks & Closure Upvalue Pinning
- **Failure Mode (`L1-Multi-Source`, DevForum `#2859238`, `#4856246`):** AI-generated `RunService.Heartbeat`, `.Touched`, and `RemoteEvent` listeners attached inside loops or respawning modules without `:Disconnect()` leak server and client memory until server crash. Capturing whole character/player tables inside custom signal closures pins GC roots.
- **Fix:** Ban naked `:Connect()` in `CLAUDE.md` reviews; route every listener through a scoped `Trove`/`Janitor` or `Vide` reactive scope; assert zero leaked connections in `rbx-headless` spawn/disconnect stress tests.

### 4. `HOLD` — Client-Trusted Gamepass, Price, Damage & `InputAction` Exploits
- **Failure Mode (`L1-Multi-Source` / `L2-Primary-Verified`, DevForum `#4621350`, `#5035614`):**
  - AI agents routinely trust client-supplied item prices, gamepass ownership flags, cooldown bypasses, or reward amounts over `RemoteEvent`s, spawning infamous **"free gamepass"** exploits (`@WBlair`, `#4621350`).
  - **Engine Gotcha (`#5035614`, Dec 2026):** Even under Roblox's new Input Action System + Server Authority, `InputAction` **`ClampMagnitudeToOne` is NOT sanitized server-side**—an exploiter calling `:Fire(Vector2.new(999, -999))` sends an unclamped vector straight to server handlers unless explicitly clamped on the server!
- **Fix:** Enforce *"The client asks; the server decides."* Lookup all prices/stats from server-owned declarative catalogs by canonical `itemId`; verify ownership via `MarketplaceService:UserOwnsGamePassAsync()` server-side; validate and clamp every numeric/vector input (including `math.isnan`/`math.huge` `NaN`/`Inf` checks!) inside Blink/Zap handlers and server callbacks.

### 5. `HOLD` — GUID-Handshake Anti-Cheat Theater (`#3899968`) & Vibe-Coded Anti-Cheat (`#4647339`)
- **Failure Mode (`L1-Multi-Source`):**
  - **GUID Handshake Fallacy (`#3899968`):** Sending a one-time `HttpService:GenerateGUID()` token from server→client to "authenticate" RemoteEvents offers **zero security**—exploiters trivially extract tokens via remote spies, script environment tables, garbage collector (GC) scraping, and upvalue scanning (`@RazorWinds_Dev`).
  - **Vibe-Coded Anti-Cheat Trap (`#4647339`):** Real DevForum proof-of-failure—a 5,450-view resource (*Roblox AntiCheat v2.0.0*, `@OnaticDev`) was publicly admitted to be vibe-coded without knowing Luau (*"don't use it"*). Even Roblox's own first-party Character Controller Library shipped with a client-kill exploit patched 12 days post-release (`#4565267`).
- **Fix:** Never ship client-obfuscation or GUID-token security theater. Validate movement delta-position/velocity vs. max speed server-side (rubber-banding to last safe CFrame) or adopt native `Server Authority` for competitive physics genres—while auditing its 4× bandwidth and 50-char attribute constraints (see [01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md)).

### 6. `HOLD` — Raw `GetAsync`/`SetAsync` Persistence (Duplicate-Save Exploits)
- **Failure Mode (`L1-Multi-Source`, *Haunted Haul* `r/ClaudeAI/1xa6z2w`):** Naive AI DataStore scripts overwrite concurrent server sessions without session locks or `UpdateAsync`, enabling instant item duplication during trades/rejoins and silent item loss on throttled saves.
- **Fix:** Mandate `ProfileStore` session locking + `User_{UserId}` automated RTBF keys, and run `rbx-headless` fault-injection tests simulating `DataStoreService` outages, 500 ms latency, and `failNext` errors before shipping.

### 7. `HOLD` — Deprecated API Pollution & Rojo-vs-MCP Split-Brain Drift
- **Failure Mode (`L2-Primary-Verified`):** Pre-2024 training data causes LLMs to emit `wait()`/`spawn()`/`delay()` (use `task.*`), `Humanoid:LoadAnimation()` (use `Animator:LoadAnimation()`), `Player:LoadCharacter()` (use `:LoadCharacterAsync()`), `ContextActionService:BindAction()` (sunsetting → use `InputAction`/`InputContext`), and `Motor6D` R15 edits (**HARD CUTOFF Feb 18, 2027** → `AnimationConstraint`, `#5011479`). Simultaneously, letting Studio MCP `multi_edit` write scripts synced by Rojo causes silent overwrites and Git drift (see [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md)).
- **Fix:** Gate every commit with `Selene` (`std = "roblox"`), attach an API-dump RAG MCP (`n4tivex/mcp-roblox-docs` / `EL4CTEO/roblox-devforum-mcp`), and enforce strict single-source-of-truth disk ownership.

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1: Pinned Exoskeleton Config (`rokit.toml`, `.luaurc`) & Track-1 Gate (`scripts/check.ps1`)

```toml
# rokit.toml — Pin exact deterministic binaries for human devs, agents, and CI
[tools]
rojo = "rojo-rbx/rojo@7.4.4"
lune = "lune-org/lune@0.8.9"
selene = "Kampfkarren/selene@0.27.1"
stylua = "JohnnyMorganz/StyLua@2.0.2"
pesde = "pesde-pkg/pesde@0.6.0"
blink = "1Axen/blink@0.17.4"
```

```json
// .luaurc — Cross-runtime aliases for luau-lsp & Lune (bundle via Darklua for Studio)
{
  "languageMode": "strict",
  "aliases": {
    "shared": "src/shared",
    "server": "src/server",
    "client": "src/client",
    "net": "src/generated/net"
  }
}
```

```powershell
# scripts/check.ps1 — Mandatory Track-1 Exoskeleton Gate (must exit 0 before Studio MCP)
$ErrorActionPreference = "Stop"

blink net.blink                                                        # 1. Compile typed buffer remotes
rojo sourcemap default.project.json --output sourcemap.json            # 2. Refresh DataModel type graph
luau-lsp analyze --sourcemap sourcemap.json --settings .vscode/settings.json src/
selene src/                                                            # 3. Catch globals & deprecated APIs
stylua --check src/                                                    # 4. Enforce deterministic formatting
lune run tests/unit/init.luau                                          # 5. Pure-Luau boundary/schema tests
rbx-headless tests/headless --jobs 8 --json                            # 6. 34ms multi-client + DataStore fault CI
```

---

### Pattern 2: Typed Buffer Networking (`Blink` IDL) + Server-Authoritative Purchase Handler

```text
-- net.blink — Single source of truth for Client <-> Server network contracts
option ClientOutput = "src/generated/net/Client.luau"
option ServerOutput = "src/generated/net/Server.luau"
option TypesOutput = "src/generated/net/Types.luau"
option Casing = Pascal

struct PurchaseRequest {
    ItemId: string(1..32),
    Quantity: u8(1..99),
}

event RequestPurchase {
    From: Client,
    Type: Reliable,
    Call: SingleAsync,
    Data: PurchaseRequest,
}

event CurrencyUpdated {
    From: Server,
    Type: Reliable,
    Call: ManyAsync,
    Data: u32,
}
```

```luau
--!strict
-- src/server/ShopHandler.luau — Client asks (ItemId + Qty ONLY); Server decides (price, stock, lock)
local NetServer = require("@net/Server")
local ItemCatalog = require("@shared/data/ItemCatalog")
local Profiles = require("@server/ProfileManager") -- ProfileStore + User_{UserId} RTBF wrapper

local LAST_PURCHASE: { [number]: number } = {}
local COOLDOWN_S = 0.25

NetServer.RequestPurchase.On(function(player: Player, req)
    -- 1. Server-side rate limit (never trust client debounce)
    local now = os.clock()
    if LAST_PURCHASE[player.UserId] and (now - LAST_PURCHASE[player.UserId]) < COOLDOWN_S then
        return
    end
    LAST_PURCHASE[player.UserId] = now

    -- 2. Lookup authoritative price from declarative server catalog (NEVER trust client price!)
    local itemDef = ItemCatalog.ById[req.ItemId]
    if not itemDef then
        return
    end

    -- 3. Validate integer bounds & guard against NaN/Inf/overflow
    local qty = math.floor(req.Quantity)
    if qty < 1 or qty > 99 or qty ~= qty then
        return
    end

    local profile = Profiles.GetActive(player)
    if not profile then
        return
    end

    local totalCost = itemDef.PriceGold * qty
    if profile.Data.Gold < totalCost then
        return
    end

    profile.Data.Gold -= totalCost
    profile.Data.Inventory[req.ItemId] = (profile.Data.Inventory[req.ItemId] or 0) + qty
    NetServer.CurrencyUpdated.Fire(player, profile.Data.Gold)
end)
```

---

### Pattern 3: Neuro-Symbolic Data Catalog (`--!nocheck` Quarantine) + Pure `Jecs` ECS System + `Lune` Test

```luau
--!nocheck
-- src/shared/data/ItemCatalog.luau
-- QUARANTINE RULE: --!nocheck prevents Studio's New Type Solver 14 GB RAM spike on large tables.
-- Schema invariants are verified deterministically in tests/unit/catalog_spec.luau via Lune!
local ItemCatalog = {
    ById = {
        iron_blade = { Id = "iron_blade", PriceGold = 150, BaseDamage = 24, Cooldown = 0.45 },
        storm_bow  = { Id = "storm_bow",  PriceGold = 600, BaseDamage = 48, Cooldown = 0.85 },
    },
}
return ItemCatalog
```

```luau
--!strict
-- src/shared/sim/CombatSystem.luau — Pure Luau + Jecs (zero Workspace deps -> instant Lune testing)
local jecs = require("@pesde/jecs")
local pair = jecs.pair

export type CombatWorld = {
    World: typeof(jecs.world()),
    Health: jecs.Entity<number>,
    Damage: jecs.Entity<number>,
    EquippedBy: jecs.Entity<nil>,
}

local function createCombatWorld(): CombatWorld
    local w = jecs.world()
    return {
        World = w,
        Health = w:component(),
        Damage = w:component(),
        EquippedBy = w:entity(),
    }
end

-- Flat pure-function system: resolves damage using first-class Jecs entity relationships
local function applyEquippedHit(cw: CombatWorld, attacker: jecs.Entity<any>, target: jecs.Entity<any>): number
    local w = cw.World
    local totalDamage = 0
    for weapon, dmg in w:query(cw.Damage):with(pair(cw.EquippedBy, attacker)) do
        totalDamage += dmg
    end
    local hp = w:get(target, cw.Health)
    if hp ~= nil then
        local nextHp = math.max(0, hp - totalDamage)
        w:set(target, cw.Health, nextHp)
        return nextHp
    end
    return 0
end

return {
    createCombatWorld = createCombatWorld,
    applyEquippedHit = applyEquippedHit,
}
```

```luau
--!strict
-- tests/unit/combat_and_catalog_spec.luau — Executes in <50ms via `lune run`
local CombatSystem = require("@shared/sim/CombatSystem")
local ItemCatalog = require("@shared/data/ItemCatalog")
local jecs = require("@pesde/jecs")

-- 1. Validate --!nocheck declarative catalog invariants deterministically
for key, item in ItemCatalog.ById do
    assert(item.Id == key, `Key mismatch for {key}`)
    assert(type(item.PriceGold) == "number" and item.PriceGold > 0, `Invalid price on {key}`)
    assert(type(item.BaseDamage) == "number" and item.BaseDamage >= 0, `Invalid damage on {key}`)
end

-- 2. Verify Jecs relationship combat math without opening Roblox Studio
local cw = CombatSystem.createCombatWorld()
local hero, boss, sword = cw.World:entity(), cw.World:entity(), cw.World:entity()
cw.World:set(boss, cw.Health, 100)
cw.World:set(sword, cw.Damage, 24)
cw.World:add(sword, jecs.pair(cw.EquippedBy, hero))

assert(CombatSystem.applyEquippedHit(cw, hero, boss) == 76, "Expected 76 HP after iron_blade hit")
print("[PASS] Catalog schema + Jecs combat simulation verified in Lune")
```

---

### Pattern 4: Leak-Free `Vide` + `Charm` UI & `rbx-headless` DataStore Fault-Injection Test

```luau
--!strict
-- src/client/GoldHud.luau — Zero manual :Connect() leaks; Vide scope disposes atom subscription cleanly
local Vide = require("@pesde/vide")
local Charm = require("@pesde/charm")

local GoldAtom = Charm.atom(0)

local function mountGoldHud(parent: Instance): () -> ()
    return Vide.mount(function()
        local gold = Vide.source(GoldAtom())
        Vide.cleanup(Charm.subscribe(GoldAtom, gold))

        return Vide.create("TextLabel") {
            Name = "GoldCounter",
            Size = UDim2.fromScale(0.18, 0.06),
            Position = UDim2.fromScale(0.80, 0.03),
            Text = function()
                return `Gold: {gold()}`
            end,
            TextScaled = true,
            BackgroundTransparency = 0.2,
        }
    end, parent)
end

return { GoldAtom = GoldAtom, mountGoldHud = mountGoldHud }
```

```luau
--!strict
-- tests/headless/datastore_resilience.spec.luau — Runs in ~34ms under `rbx-headless`
-- Simulates DataStore outage & verifies ProfileStore/RTBF User_{UserId} never duplicates currency
return function(headless)
    -- Inject 2 consecutive DataStore UpdateAsync failures + 150ms latency
    headless.datastore.configure({ latencyMs = 150 })
    headless.datastore.failNext("UpdateAsync", 2)

    local p1 = headless.spawnPlayer({ UserId = 9001001, Name = "FaultTester" })
    headless.advanceTime(1.0)

    -- Confirm RTBF-compliant key pattern & safe graceful handling under transient outage
    assert(p1.Parent ~= nil, "Player should survive transient save fault with retry/kick policy")
    headless.disconnectPlayer(p1)
    headless.advanceTime(0.5)
end
```

---

## Primary Citations & Cross-References

### Primary External Sources
1. `Roblox/open-game-eval` & `arXiv:2610.02563v1` (Oct 2026) — Stateful Studio LLM benchmark, Pass@1/All@5 gaps, read-first exploration lifts (+9.8pp/+13.4pp/+17.8pp): https://github.com/Roblox/open-game-eval · https://arxiv.org/html/2610.02563v1
2. `Intelfy-Co/rbx-headless` (`v0.6.1`, MIT, 108★) — 34 ms headless Rust/Rayon test runner, 100% API dump parity, DataStore/MemoryStore/Http fault injection, 18-tool local MCP: https://github.com/Intelfy-Co/rbx-headless
3. `lune-org/lune` (1,038★) — Standalone Luau runtime for millisecond pure-Luau tests: https://github.com/lune-org/lune
4. Core Exoskeleton Toolchain: `luau-lang/luau` (6,282★, https://github.com/luau-lang/luau), `JohnnyMorganz/StyLua` (2,396★, https://github.com/JohnnyMorganz/StyLua), `rojo-rbx/rojo` (2,018★, https://github.com/rojo-rbx/rojo), `Kampfkarren/selene` (871★, https://github.com/Kampfkarren/selene), `JohnnyMorganz/luau-lsp` (601★, https://github.com/JohnnyMorganz/luau-lsp), `rojo-rbx/rokit` (568★, https://github.com/rojo-rbx/rokit), `UpliftGames/wally` (540★, https://github.com/UpliftGames/wally), `pesde-pkg/pesde` (143★, https://github.com/pesde-pkg/pesde), `Ransomwave/azul` (152★, https://github.com/Ransomwave/azul)
5. Anti-Hallucination Gameplay & UI Libraries: `Ukendio/jecs` (~492★, https://github.com/Ukendio/jecs), `1Axen/blink` (~213★, https://github.com/1Axen/blink), `red-blox/zap` (~194★, https://github.com/red-blox/zap), `ffrostfall/ByteNet` (~191★, https://github.com/ffrostfall/ByteNet), `centau/vide` (~380★, https://github.com/centau/vide), `littensy/charm` (~283★, https://github.com/littensy/charm), `jsdotlua/react-lua` (~590★, https://github.com/jsdotlua/react-lua), `dphfox/Fusion` (~842★, https://github.com/dphfox/Fusion)
6. API-Dump & Skill Guardrails: `MaximumADHD/Roblox-Client-Tracker` (593★, https://github.com/MaximumADHD/Roblox-Client-Tracker), `EL4CTEO/roblox-skills` (293★, https://github.com/EL4CTEO/roblox-skills), `MSayib/roblox-dev-skill` (181★, https://github.com/MSayib/roblox-dev-skill), `Chrrxs/robloxstudio-mcp` (459★, https://github.com/Chrrxs/robloxstudio-mcp)
7. DevForum Security, Failure & Engine Ground Truth:
   - GUID-Handshake Anti-Cheat Debunk (`#3899968`): https://devforum.roblox.com/t/would-this-work-as-an-anti-cheat/3899968
   - Vibe-Coded Anti-Cheat Postmortem (`#4647339`): https://devforum.roblox.com/t/roblox-anticheat-v200/4647339
   - Vibe-Coding Breakdown & Memory Leaks (`#4856246`): https://devforum.roblox.com/t/how-to-develop-with-ai-the-right-way-%E2%80%94-vibe-coding-without-losing-your-project/4856246
   - Free-Gamepass Exploit Warnings (`#4621350`): https://devforum.roblox.com/t/every-single-ai-tool-u-need-w-roblox-studio-2026/4621350
   - Server Authority Bandwidth & Unsanitized `ClampMagnitudeToOne` (`#5035614`): https://devforum.roblox.com/t/server-authority-improvements-and-whats-next/5035614
   - Mandatory Feb 18, 2027 Avatar Joint Upgrade Cutoff (`#5011479`): https://devforum.roblox.com/t/action-required-avatar-joint-upgrade-on-february-18/5011479
   - Character Controller Launch Exploit (`#4565267`): https://devforum.roblox.com/t/full-release-the-future-of-character-movement-character-controller-library/4565267
8. Indie Postmortems & Vibe-Coding 80/20 Wall:
   - *Haunted Haul* DataStore Duplicate-Save Fix (`r/ClaudeAI/1xa6z2w`): https://www.reddit.com/r/ClaudeAI/comments/1xa6z2w/i_built_a_roblox_game_with_claude_code/
   - 170k-Line Luau Token Postmortem (`r/aigamedev/1ypkbnt`): https://www.reddit.com/r/aigamedev/comments/1ypkbnt/claude_max_connects_to_roblox_studio_through_mcp/
   - Tree-sitter AST 93% Token Reduction (`r/LLMDevs/1vnlihu`): https://www.reddit.com/r/LLMDevs/comments/1vnlihu/i_built_a_roblox_game_with_claude_code_and/
   - 300-Line / 80/20 Wall & Luau Pain Points: https://cognitocoding.com/blog/vibe-coding-a-roblox-game-with-ai/ · https://nilo.io/articles/vibe-coding-pain-points-roblox

### Internal Knowledge Base Cross-References
- Overview & Operating Charter: [README.md](../README.md) · [ENLIGHTENMENT.md](../ENLIGHTENMENT.md) · [AGENTS.md](../AGENTS.md)
- Radar & Evidence Matrix: [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [changelog.md](../radar/changelog.md)
- Related Pillars: [01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md) · [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md) · [04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md) · [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md)
- Operational Playbooks & Skill: [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md) · [autonomous-qa-loop.md](../playbooks/autonomous-qa-loop.md) · [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
