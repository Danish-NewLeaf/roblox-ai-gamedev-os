# Step 3: Host-Verified Live Browser Extractions (2026-12-26)

All 4 parallel live browser subagents completed HTTP 200 extractions with `blocked_origins: none`, verified against `BROWSER_HOST_FACTS` across `devforum.roblox.com`, `github.com`, `raw.githubusercontent.com`, `arxiv.org`, `www.reddit.com`, and `www.bloxclips.com`.

---

## 1. DevForum Staff Threads (`https://devforum.roblox.com`)

### A. Dec 2026 Open Cloud API Expansion (`#5035761`)
- **Scope (`LeafGreen888`, Roblox Staff)**: **350+ new endpoints across 27 categories** since Oct 2026: Assets (89), Groups (39), Localization (34), Analytics (29), Accounts (27), Matchmaking (23), Studio (20), Avatars (13), Advertising (12), Affiliate Links (12), Creator Store (10), Notifications (9), Badges (8), Friends (8), Interactions (8), Commerce (7), Metadata (7), Universes (7), Data & Memory Stores (6), Inventories (6), Observability (5), Generative AI (4), Research (4), Team Create (4), Places (3), Service Efficiency (3), Thumbnail Personalization (2).
- **CI/CD & MCP Fixes/Gaps**: Dec 18, 2026 patch fixed `open_cloud_invoke` 4,480-char `x-api-key` header overflow. Cookie-based Web APIs are explicitly unsupported; API keys prioritized over OAuth. `itsFrank17` confirmed upcoming `Content.FromUri("rbxassetid://1234&version=3")` asset version loading replacement for `LoadAssetVersion`.

### B. Headless Roblox Studio MCP Early Access (`#5038555`)
- **Specs (`ThisMightGetLoud`, Roblox Staff)**: `ZHeadlessDaemon` channel, build `0.752.400.7521754+`, `--headless` with `-placeId` or `-localPlaceFile`, connects via `StudioMCP --stdio` using desktop Studio login. **1 headless process = 1 place (`studio_id`)**, enabling parallel local multi-place agent builds. Windows & Mac only (no Linux yet).
- **Benchmarks (`MorningForge` #78, confirmed by `crowsegg`)**: On-demand rendering yields **58–59% lower peak RAM** (~1,405–1,436 MiB vs ~3,431–3,445 MiB; ~1,014–1,027 MiB play RAM before capture), lower CPU render snapshot (~0.81–1.00 ms vs ~3.34–3.80 ms), ~3× slower first capture (~1.30–1.40 s), flatter Neon bloom.
- **Hard Operational Limits**: Disabled: `ChangeHistoryService` (no undo), `TeleportService`, `StudioTestService`, `DeviceEmulators`, `HttpService:GetSecret`, plugin UI prompts. Fixed **1920×1080** viewport (device emulation planned per `crowsegg`); **`video_capture` caps at 30s**; attribute-only edits return `NotNeeded` on `save_place`; must wait **30 seconds** before reopening Team Create after close; killing process instead of `close_place` loses unsaved edits.
- **Hidden Team Create Publish (`DevOdysseus`, Dec 25, 2026)**: Run `game:GetService("AssetService"):SavePlaceAsync({SaveWithoutPublish = false})` via `execute_luau` in `Edit` datamodel.

### C. Server Authority Improvements & What's Next (`#5035614`)
- **Live Client Visualizer (`Climber`)**: Press **`CTRL + SHIFT + F6`** in live Roblox client to monitor `Resim Steps >= Max Resim Steps` and `Input Latency = 0`.
- **Bandwidth Controls (`Khanovich`, Roblox Staff)**: `Workspace.ReplicationFrequency` (**15, 30, 60Hz**) and `Workspace.ReplicationThroughput` (**50, 100, 200 KB/s**) belong to `Workspace.NextGenerationReplication` (auto-enabled by SA). 60Hz vs legacy 15Hz physics replication causes up to **4× bandwidth increase** unless tuned.
- **Attribute Architecture (`DustMage1337`, Roblox Staff)**: Keep predicted instances (`HumanoidRootPart`, physics objects) strictly on small (<50-char), static-schema attributes; move large attributes to non-predicted instances. Experimental `ControlState` instance in development for batched input dicts.
- **Critical Production Bugs Flagged by Devs**: (1) `stepAnimation` moved *before* `BindToSimulation` (breaking same-frame hitbox rewind by +1 frame); (2) `InputAction` **`ClampMagnitudeToOne` is NOT sanitized server-side** (`:Fire(Vector2.new(999, -999))` passes through unless server validates!); (3) `AnimationTrack` state replicates beyond streaming radius.

---

## 2. GitHub Live Benchmarks & Breakthrough Repos (`https://github.com`)

### A. `Roblox/open-game-eval` (`LLM_LEADERBOARD.md`)
- **Expanded Code-Gen Eval Set (87 Evals)**:
  - `Claude Fable 5`: **50.34%** Pass@1 | 62.07% Pass@5 | 51.09% Cons@5 | **39.52%** All@5 | 1.40% tool err
  - `Claude Opus 4.6`: 48.05% Pass@1 | 59.77% Pass@5 | 48.05% Cons@5 | 38.28% All@5 | **0.71%** tool err
  - `Gemini 3.5 Flash`: 48.05% Pass@1 | **63.22%** Pass@5 | 49.03% Cons@5 | 33.86% All@5 | 3.30% tool err
  - `Gemini 3 Flash Preview`: 47.82% Pass@1 | 60.92% Pass@5 | 48.84% Cons@5 | 35.12% All@5 | 5.51% tool err
  - `Claude Opus 4.7`: 43.45% Pass@1 | 58.62% Pass@5 | 43.45% Cons@5 | 32.18% All@5 | 1.33% tool err
  - `GPT-5.5 (M)`: 40.69% Pass@1 | 56.32% Pass@5 | 40.13% Cons@5 | 30.62% All@5 | 0.91% tool err
  - `GPT-5.4 (M)`: 40.23% Pass@1 | 55.17% Pass@5 | 40.00% Cons@5 | 29.02% All@5 | 1.81% tool err
- **Debug Eval Set (30 Evals)**:
  - `Claude Fable 5`: **64.67%** Pass@1 | **73.33%** Pass@5 | **66.09%** Cons@5 | **54.66%** All@5
  - `Gemini 3.1 Pro`: 56.67% Pass@1 | 70.00% Pass@5 | 58.36% Cons@5 | 42.68% All@5
  - `GLM 5`: 56.00% Pass@1 | **73.33%** Pass@5 | 59.87% Cons@5 | 33.98% All@5
  - `Claude Opus 4.7`: 52.67% Pass@1 | 63.33% Pass@5 | 53.14% Cons@5 | 43.57% All@5

### B. `Intelfy-Co/rbx-headless` (`v0.6.1`, MIT, Rust)
- **Speed & Parity**: No Studio install/login needed; **34 ms median** vs 2.80 s Studio launch (M4 Pro). 100% API surface coverage against Studio `0.751.0` dump (Dec 22, 2026): `1602/1602` methods/events/callbacks across 473 classes, `2477/2477` readable properties, `3684/3684` enum items.
- **Rojo Integration**: Builds `default.project.json` once per invocation (or `--check` compile-only, or `.rbxl`/`.rbxlx`).
- **Fault Injection**: Full `DataStoreService` (`errorRate`, `latencyMs`, `outage`, `budget`, `failNext(method, count)`, 60+40/player rate limits, 30-item FIFO queue, 4s virtual read cache), `MemoryStoreService` (exact 100k/30k/100MB quotas + `failNext`), and `HttpService` (`headless.http` local mock + `headless.httpRequests` audit log + `headless.secrets`).
- **Built-in 18-Tool Local MCP (`rbx-headless mcp`)**: Up to 8 concurrent sessions, **16 named snapshots & 1,024 steps/branch** (`snapshot_state` / `restore_state` time-travel debugging!), `spawn_player`, `disconnect_player`, `simulate_action`, `advance_time`, `configure_datastore`, `take_screenshot`, `record_sound`, `get_errors`.

### C. `Chrrxs/robloxstudio-mcp` (MIT, 51 Tools)
- Local HTTP/WebSocket bridge (`127.0.0.1:58741`, auth token), based on `boshyxd/robloxstudio-mcp` v2.7.0.
- **Key Differentiators over Official Built-In Studio MCP**: 1–8 client `multiplayer_playtest` with OS-level PID/window teardown tracking; live `eval_server_runtime` / `eval_client_runtime` sharing the game's live `require` cache (with `wait_until` polling); non-pausing conditional `breakpoints`/logpoints on `edit`/`server`/`client-N`; per-peer `get_runtime_logs`, `capture_script_profiler`, `capture_micro_profiler`, `get_memory_breakdown`, `set_network_profile`, `capture_device_matrix`; Native Linux under Wine; `--compact` & `--defer-tools` (<26,000 chars vs 53,552); read-only `@chrrxs/robloxstudio-mcp-inspector`.

---

## 3. arXiv Primary Papers (`https://arxiv.org`)

### A. `CubePart` (`arXiv:2605.28763v1`, SIGGRAPH 2026 — Roblox, CMU, Stanford)
- **Architecture**: 3DShape2VecSet VAE + 1.9B flow-matching MM-DiT (21 layers, Qwen-VL text encoder) + **4 zero-initialized Cross-Part Attention blocks at layers 1, 5, 9, 17**. Trained on **462K assets / 2.02M parts** (11× PartVerse-XL). Inference: 2–3s Stage 1 + 3–4s Stage 2 on H200.
- **Benchmarks (PartObjaverse-Tiny)**: Part F-score **0.743** (vs SAM3+OmniPart 0.630, PatchAlign3D+HoloPart 0.549, PartPacker 0.475, PartCrafter 0.290); Holistic F-score **0.974**.
- **Hard Limitations**: **Rigid-body only** (no skinned vertex weights for deformable characters); residual boundary interpenetration; occasional left/right spatial mirroring swaps. Project page: `https://cubepart.github.io/`.

### B. `Roblox Guard 1.0` (`arXiv:2512.05339v1`, AAAI-26 PerFM — Roblox)
- **Model**: `Llama-3.1-8B-Instruct` LoRA (`r=16`) trained on 384,233 examples + DeepSeek-R1 CoT rationales + Input Inversion across **25 Roblox Content Safety Categories**.
- **Bombshell Benchmark (`RobloxGuard-Eval`, 2,872 human-labeled examples)**: **Roblox Guard 1.0 = 79.6% F1** vs **GPT-4o 66.3%**, **ShieldGemma-7B 55.5%**, **BingoGuard 25.9%**, **NemoGuard 23.6%**, **WildGuard-7B 15.1%**, **Llama Guard 3-8B 3.5% F1**! Standard safety models miss >75–96% of Roblox-specific policy violations (off-platform steering, paid random items, tipping, jailbreaks).
- **Serving Latency**: **869.9 ms** avg via vLLM on AWS `g6.12xlarge` (790-token payload).

### C. `OpenGameEval` (`arXiv:2610.02563v1`, Oct 1, 2026 — Roblox)
- **Disjoint Model Strengths**: Top 5 models (Pass@1 ~50.6–51.7% on 84 core tasks) solve **disjoint subsets** (union **58/84** vs intersection **27/84**). `Gemini 3.1 Pro` ranks **#1 script / #8 scene**; `Claude Opus 4.8` ranks **#1 scene / #5 script**.
- **Proven Context-Engineering Gains (Fixed-Effects Regressions)**:
  - Reading reference scripts before editing: **+17.8pp** (`none -> full`, +8.3pp/SD).
  - Observing target instances before first mutation: **+13.4pp** scene (+6.4pp/SD), **+9.8pp** script (+4.3pp/SD).
  - Generic undirected exploration fails (+1.2pp when controlling for dependency coverage vs +3.9pp for targeted coverage).
- **31pp Consistency Gap**: Top model drops from 63.7% Pass@5 to 39.4% All@5; 6/84 complex multi-system tasks scored 0% across all 13 models × 16 attempts.

---

## 4. Reddit Postmortems & Short-Form Growth (`reddit.com`, `bloxclips.com`)
- **Multi-Agent MCP Collision Control (`r/robloxgamedev/1yegta2`)**: Read-only QA/audit agent inspects Output & broken references without mutating -> separate fixer agent edits -> re-verify via playtest; open challenge remains multi-`studio_id` routing and save-gate authority.
- **Large-Scale Production Reality (`r/aigamedev/1ypkbnt`, *Eternal Blossom*)**: ~225 scripts / ~170,000 lines of Luau in 1 month on Claude Max consuming **~6.7B tokens** (mostly cache reads) + **~21M output tokens**, using Git + Rojo + Studio MCP + **~130 automated cloud tests on every push**. (Game gated to **16+** initially under Roblox's new-game policy.)
- **Short-Form Seeding Playbook (`bloxclips.com`, Aug 2026)**: Zero-intro peak-action hook; 4-part edit (Hook, Pacing, Vertical Framing, Mute Captions); **5 distinct angles** (*clutch moment, rare find, fail, hot take, first impressions*) cross-posted across TikTok/Shorts/Reels/X; conversion occurs on **3rd–4th touch from different warmed-up creators**; *Kill Streak* ran 3,000+ creators / 11,153 clips -> **10M+ views in 10 days** -> **5,000 pre-release Discord members**.
