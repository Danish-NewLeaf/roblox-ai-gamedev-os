# 08 — Anti-Slop Craft, Discovery Growth, Monetization & Master Decision Matrices

```yaml
pillar: "Anti-Slop Craft, Discovery Growth, Monetization & Master Decision Matrices"
last_verified: 2026-12-26
primary_sources_count: 30
```

---

## TL;DR Paradigm Shift

AI coding agents collapsed initial Roblox prototype timelines from months to **19 hours–7 days**, flooding the catalog with 66,000–170,000-line Luau builds while active player attention remained concentrated. **Code and asset volume are no longer a competitive moat.** Survival in late 2026 is decided across four ruthless chokepoints:

1. **RDC 2026 28-Day Discovery & First-30s Survival:** Roblox replaced the 7-day spike window with a **28-day retention window** driven by **per-player QPTR**, **First Play Bounce Rate (`<60s` vs `1–3m`)**, **Play Days**, and **Session Length**. Cutting 30s churn (**45% -> 18%** via `<20s` first action) and trimming tutorials (**5 -> 3 steps**, lifting D1 **6% -> 15%**) clears the **3–5% D1** floor required before spending **`$5–$16/day`** on **7–14 day warmup ads**.
2. **Demographically Bifurcated "AI Slop" Psychology:** Younger casual cohorts reward curiosity hooks regardless of origin (*100 Nights in Dino World*: **9.4% CTR, 12,000 peak CCU** with AI thumbs), whereas older Gen Z and core players reject obvious AI art pre-play even at **~63% D1 / >35% D7** retention (`1wjm00u`, `1yrvgzt`). Match packaging truthfully to cohort expectations and never mismatch thumbnails against in-game visuals.
3. **Short-Form Distribution & Zero-Moderation Escape Hatches:** Combine **Roblox Moments** (30s clips with **1-tap Join** + Captures/Recommendation APIs), **Roblox Everywhere** (zero-install Chrome launching), **BloxClips 5-Angle Multi-Creator Seeding** (`0.5–1.5s` zero-intro hooks, 3rd–4th touch conversion), and the **`EditableImage` + Orthographic 2D/2.5D** zero-moderation escape hatch.
4. **Net DevEx, Tax & Compliance Realism:** Net creator take-home is **~10.5%–24.5%** of gross player spend (`$0.0038/Robux`), subject to the **Nov 1, 2026 royalty tax classification** (0–30% U.S. withholding). Ship strictly with **Creator Rewards** (10-min Active Spender + **35% Audience Expansion share**), **`PolicyService`** Paid Random Items (exact **100%-summing numeric `%` odds**), **Automated RTBF DataStores** (`User_{UserId}`), and paid commercial tiers for AI art/audio tools.

Section 8.5 consolidates the **4 Master Decision Matrices** spanning the entire Knowledge Base: Frontier LLMs (`OpenGameEval`), 3D/4D Asset Generators, Sync & MCP Architectures, and Genre-by-Genre AI Leverage.

---

## Mental Model & Architecture

```mermaid
flowchart TD
    A["External & Native Seeding (BloxClips 5-Angle Creators + Roblox Moments 1-Tap Join + Chrome Web Launch)"] --> B["Packaging & Discovery Gate (Cohort-Truthful 16:9 + Video Thumb + IARC Questionnaire)"]
    A2["Warmup Ads ($5-$16/day x 7-14d ONLY after >=3-5% D1)"] --> B
    B --> C["Join & Pre-Roll Gate (Wait for Player.Presence == Connected)"]
    C --> D["First-20s Onboarding (<20s First Action, <=3 Tutorial Steps, Mobile Thumbstick Clearance)"]
    D --> E["RDC 2026 28-Day Ranking Engine (Per-Player QPTR, Bounce <60s vs 1-3m, Play Days, Session Length)"]
    E -->|"Small Game Equity Rule"| F["Recommended For You Scaling"]
    F --> G["Compliant Monetization (PolicyService 100% Odds + Creator Rewards 10m/35% + RTBF User_UserId)"]
    G --> H["Net DevEx Economics (~10.5%-24.5% Gross @ $0.0038/R$ + Nov 2026 Royalty Tax)"]
```

---

## Verified Systems, Techniques & Hard Numbers

### 8.1 RDC 2026 Discovery Algorithm & First-30s Survival

```yaml
status: ADOPT
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: CRITICAL
last_verified: 2026-12-26
replaces: "7-day spike farming, PlayerAdded-triggered tutorials & pre-PMF ad spend"
```

- **Official RDC 2026 Algorithm Architecture (*What Drives Discovery*, `bkRZeTZAvLw`; Roblox Newsroom Jun 2026):**
  - **Two-Stage Funnel:** **Retrieval** (sponsored ads, Roblox Moments, external links, search) feeds **Ranking** (*Recommended For You*).
  - **28-Day Retention Window:** Replaced the legacy 7-day spike window—exposing shallow 48-hour trend clones to abrupt CCU cliffs (`1u574wp`, `1lu296f`).
  - **Tiered Ranking Signals:** *Primary:* **per-player QPTR** (Qualified Play-Through Rate), **First Play Bounce Rate** (strictly bucketed at **`<60 seconds`** vs **`1–3 minutes`**), **Play Days (D1/D7/D28)**, and **Session Length / Playtime**. *Secondary:* co-play, sessions, monetization.
  - **Small Game Equity Rule:** Normalizes performance on **per-player averages**, enabling small studios with strong early retention to break into Home Recommendations without pre-existing mega-CCU.
- **Hard Indie / Reddit Conversion & Retention Telemetry:**
  - *Sunny Farm* (`1y4n6x4`, `1yhskhp`, late Nov 2026, `L0-Claimed`): Built almost entirely with Claude (~20 visits); **7 of the first 15 players never passed tutorial step 1**, and **4 bounced within 25 seconds** due to plain text buttons, confusing UI, and pricing friction.
  - *19-Hour AI Build* (`1wuq3di`, `1ycq6xj`, `L0-Claimed`): Active players logged **90+ minutes average playtime**, yet the game stalled at **2–3 CCU** with **51,000 ad impressions yielding 0 new users**—proving deep late-game content cannot rescue broken front-end packaging or first-minute conversion.
  - *Onboarding & Retention Benchmarks (`1sakqj4`, `1tl6sho`, `1y3o7c8`, `L1-Multi-Source`)*:
    - Forcing a single intuitive first action within **<20 seconds** (15–20s) slashed **30-second churn from 45% -> 18%**.
    - Cutting a tutorial from **5 steps -> 3 steps** lifted **D1 retention from 6% -> 15%** (single confusing interactions trigger **~30% funnel cliffs**).
    - **Session Floor:** Average sessions under **3–4 minutes** stall ranking; sustainable loops target **8–10+ minutes**.
    - **The Mobile Monetization Paradox:** **Mobile sessions are ~40% shorter than desktop, yet mobile players convert to payers at a higher rate** (`1sakqj4`)—making mobile HUD clearance (`TouchEnabled`), 60 FPS VRAM budgets, and instant `<20s` loops directly tied to revenue.
    - **Ad Warmup Floor:** Never buy ads below **3–5% D1** (*"lighting Robux on fire"*, `1y3o7c8`). Once D1 >= 3–5%, run continuous **`$5–$16/day`** (or ~16 ad credits/day) across a **7–14 day** (up to 2–3 week) calibration window (`1t7lku6`, `1nxnqb8`) to seed Home Recommendations.
- **Pre-Roll Ad Gating (`Player.Presence == Connected`, `L3-Live-Verified`):** Mobile F2P users may watch skippable pre-roll video ads before entering gameplay. Starting tutorials, cinematics, or round timers on `PlayerAdded` or `game:IsLoaded()` burns the player's first 30 seconds before they even see the viewport. Start gameplay **strictly** when `Player.Presence == Enum.PlayerPresence.Connected`.

---

### 8.2 Demographically Bifurcated "AI Slop" Psychology & Cohort-Truthful Packaging

```yaml
status: ADOPT
verification: L1-Multi-Source
leverage: HIGH
mobile_risk: MEDIUM
last_verified: 2026-12-26
replaces: "Generic glossy AI thumbnails, whole-scene AI blob levels & default unlit grey-box aesthetics"
```

- **The Empirical Demographic Schism:**
  - **Younger / Mainstream Casual Cohort (`L0-Claimed` counter-evidence, `1ysk916`):** Solo dev `exorific` (*100 Nights in Dino World*) achieved **9.4% CTR and 12,000 peak CCU** with AI-assisted thumbnails—proving curiosity-gap clarity and gameplay hook dominate for young casual traffic.
  - **Older Gen Z / Adult / Core Cohort (`L1-Multi-Source`, `1wjm00u`, `1yrvgzt`, `1y8ktrb`, `1m150mz`):** Obvious AI branding triggers immediate pre-play rejection ("the lie"). One `r/aigamedev` title with **~63% D1 and >35% D7** retention was dismissed as "AI slop" before players even clicked play (`1wjm00u`); two independent adult players explicitly warned the *Pet Farm Tycoon* creator that AI thumbnails cause instant skips (`1yrvgzt`).
- **Cohort-Truthful Packaging Playbook:**
  1. **Code AI is invisible; visual AI is a cohort bet (`1y8ktrb`):** Players judge frame rate and polish, not who wrote the Luau. Never ship glossy hyper-rendered thumbnails that misrepresent blocky/stylized in-engine gameplay (triggers spawn dislike-bombing).
  2. **Swap AI Slop Signals for Studio Craft (`1xb4i6h`, `1x5h87z`, `RUtg5Kw0oIY`):** Ban cliché Cinzel fonts, red exclamation hype overlays, sterile AI gradients, and whole-scene **"Blob Effect"** prompts. Instead, shoot **posed in-engine Studio renders**, attach **Native Video Thumbnails** (`create.roblox.com/docs/production/publishing/thumbnails`), assemble props granularly ("Lego" composition), and grade every scene with Unified `Realistic`/`Future` Lighting + `Atmosphere` + `Bloom` + `ColorCorrection`.
  3. **Mandatory Discovery Eligibility Gates (`L2-Primary-Docs-Code`):** Complete the **IARC Age Rating / Content Maturity Questionnaire** (`create.roblox.com/docs/production/promotion/content-ratings`) or face silent recommendation suppression; avoid unreviewed **Roblox Build** 16+ defaults (`ai-game.dev`) and **Extended Interactions** 17+ Restricted chatbot traps.

---

### 8.3 Short-Form Viral Distribution & 2026 Escape Hatches

```yaml
status: TRIAL
verification: L2-Primary-Docs-Code
leverage: HIGH
mobile_risk: LOW
last_verified: 2026-12-26
replaces: "Passive Roblox catalog discovery & single-account solo devlogs"
```

- **Roblox Moments (`L2-Primary-Docs-Code`, Sept 2025):** Native 13+ **30-second vertical clip feed** inside Roblox featuring **1-tap Join** directly into the experience (zero app-switch drop-off), backed by **Captures, Upload, and Recommendation APIs** to display player highlight walls inside your game (`about.roblox.com/newsroom/2025/09/roblox-moments-user-generated-discovery`).
- **Roblox Everywhere (`L2-Primary-Docs-Code`, RDC 2026 Keynote `3a2RbLOAl4A`):** Zero-install **in-browser Chrome play** plus standalone app packaging—turning external TikTok/Shorts/X links into frictionless instant plays.
- **BloxClips 5-Angle Creator Seeding Framework (`L1-Multi-Source` format mechanics; agency figures explicitly `L0-Claimed`, `bloxclips.com` Aug 2026):**
  - **0.5–1.5s Zero-Intro Hook:** Cut straight to peak visual chaos (explosion, physics fling, ultra-rare pull) on frame 1—zero logos, zero walking intros.
  - **4-Part Vertical Format:** Hook + Pacing (zero dead air) + Tight 9:16 Framing + Mute-First Dynamic Captions.
  - **5 Distinct Angles:** *(1) Clutch moment, (2) Rare find, (3) Fail, (4) Hot take, (5) First impressions*—cross-posted across TikTok, YouTube Shorts, Instagram Reels, and X.
  - **3rd–4th Touch Conversion:** Viewers convert after encountering clips **3–4 times from different warmed-up creators**, not a single developer account.
  - **Reported Launch Benchmark (`L0-Claimed`):** *Kill Streak* coordinated **3,000+ creators** / **11,153 clips** -> **10M+ views in 10 days** -> **5,000 pre-release Discord members**.
  - **Creator-Code Flywheel (`L1-Multi-Source`):** Embed trackable creator redemption codes (`TIKTOK` / `[CREATORNAME]`) + early update previews for 500–5,000 follower micro-creators.
- **`EditableImage` + Orthographic 2D/2.5D Escape Hatch (`L2-Primary-Docs-Code` / `L1-Multi-Source`, `#4988062`, `#4578818`, RDC 2026):**
  - Roblox removed publishing requirements for `EditableImage` (1024×1024px cap in experiences; lifted for Studio plugins; group/shared assets enabled, excluding public Marketplace decals) and introduced **Orthographic Camera (Studio Beta)** (`Camera.ProjectionType = Orthographic`, `OrthographicSize`, `OrthographicMode`, `ViewStretch`—Studio beta, not yet in published games).
  - Solo developers pair Claude Code + `EditableImage` pixel/buffer rendering to ship ultra-fast 2D games with **zero image-moderation queue delays** and instant visual differentiation from 3D AI-slop clones.

---

### 8.4 Monetization, DevEx Economics, `PolicyService` & Automated RTBF

```yaml
status: ADOPT
verification: L3-Live-Verified
leverage: HIGH
mobile_risk: NONE
last_verified: 2026-12-26
replaces: "Legacy EBP assumptions, raw Paid Random Item crates & manual GDPR/RTBF DataStore cleanup"
```

- **DevEx Unit Economics & Nov 1, 2026 Tax Shift (`L1-Multi-Source`):**
  - **DevEx Rate:** **`$0.0038` USD per Earned Robux** (minimum **30,000 Robux** cash-out; max 20B Robux) (`1udproi`).
  - **Effective Creator Take-Home:** After Roblox's **30% cut** (70% Earned Robux) and DevEx conversion, developers net **~10.5% to 24.5%** of gross player cash spend depending on in-game vs marketplace splits.
  - **Nov 1, 2026 Royalty Tax Classification:** DevEx payouts are classified as **royalties**, subjecting international creators to **0%–30% U.S. withholding tax** depending on bilateral tax treaties.
  - **Commercial AI License Floor (`1xc252o`, `L1-Multi-Source`):** A 30-tool legal audit confirmed free tiers of **Tripo, Sloyd, Scenario, Luma, Cascadeur, Recraft, Suno, AIVA, Soundful, ElevenLabs, WellSaid, and Rosebud** ban commercial use—budget for paid tiers before monetizing via Gamepasses/DevEx.
- **Creator Rewards (Replacing EBP, Mid-2025, `#3838257`, `L2-Primary-Docs-Code`):**
  - **Daily Engagement Rewards:** Pays when an **Active Spender** plays **>= 10 minutes**.
  - **Audience Expansion Rewards:** **35% revenue share** for acquiring new or lapsed Roblox users.
  - Stay **Free-to-Play** (Paid Access pays 70% upfront but starves Retrieval traffic needed for Home Recommendations, `1lx23lb`).
- **`PolicyService` Paid Random Items (`L3-Live-Verified`):**
  - Call `PolicyService:GetPolicyInfoForPlayerAsync(player)` server-side on join (`pcall`).
  - Gate paid eggs/crates/gacha strictly on `not policy.ArePaidRandomItemsRestricted` and gate paid item trading on `policy.IsPaidItemTradingAllowed`.
  - Display **exact numeric `%` odds summing to `100%`**, dynamically recalculated whenever luck boosts apply—never bare rarity labels. Verify via Studio **Player Emulator**.
- **Automated RTBF DataStore Keys (BETA, `L3-Live-Verified`):**
  - Standardize every player key as **`User_{UserId}`** and pass `{ player.UserId }` in the `userIds` metadata argument on all `SetAsync`/`UpdateAsync` calls.
  - Register the key template in **Creator Hub > Data Stores Manager > RTBF Deletion** for automated GDPR/RTBF erasure.

---

### 8.5 MASTER DECISION MATRICES

#### Matrix 1 — Frontier Coding LLMs on `Roblox/open-game-eval` (Dec 2026 Verified Leaderboard)

*Sources: `Roblox/open-game-eval` `LLM_LEADERBOARD.md` (87-eval Expanded Code-Gen & 30-eval Debug sets) + `arXiv:2610.02563v1` (84-task core study, `L2-Primary-Docs-Code`). Exact per-token API rates vary by subscription tier (`$20/mo` Pro/Plus vs `$100+/mo` Claude Max / API; Tree-sitter AST slicing cuts token burn by **~93%**, `1vnlihu`).*

| Model | Cost / Subscription Tier | Code-Gen `Pass@1` (87) | Code-Gen `Pass@5` | Code-Gen `All@5` | Debug `Pass@1` (30) | Debug `Pass@5` | Tool Error Rate (Gen / Dbg) | Best Production Role |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Claude Fable 5** | Frontier / High | **50.34%** | 62.07% | **39.52%** | **64.67%** | **73.33%** | 1.40% / 1.01% | Primary architecture, complex Luau & debugging lead |
| **Claude Opus 4.6** | Frontier / High (`$100+/mo` Max) | 48.05% | 59.77% | 38.28% | 50.67% | 66.67% | **0.71% / 0.96%** | Lowest-error MCP orchestrator & high-stakes refactors |
| **Gemini 3.5 Flash** | Budget / High-Speed | 48.05% | **63.22%** | 33.86% | 49.33% | 70.00% | 3.30% / 3.37% | Best Track-1 retry-loop (`Pass@5`) & budget multi-attempt agent |
| **Gemini 3 Flash Preview** | Budget / High-Speed | 47.82% | 60.92% | 35.12% | 51.33% | 63.33% | 5.51% / 4.58% | Fast exploratory drafts behind strict `luau-lsp`/`Selene` gates |
| **Gemini 3.1 Pro** | Mid–High | *(Core 84-set: #1 Script / #8 Scene)* | — | — | 56.67% | 70.00% | — / 5.97% | Pure Luau script synthesis & debug (do NOT use solo on 3D scenes) |
| **GLM 5** | Value / Open-Ecosystem | — | — | — | 56.00% | **73.33%** | — / 2.39% | High-upside iterative debug specialist |
| **Claude Opus 4.7** *(Opus 4.8 core)* | Frontier / High | 43.45% | 58.62% | 32.18% | 52.67% | 63.33% | 1.33% / 4.26% | 3D scene edits (`Opus 4.8` ranked **#1 Scene / #5 Script** on core 84-set) |
| **GPT-5.5 (Reasoning: M)** | Mid–High | 40.69% | 56.32% | 30.62% | 50.00% | 66.67% | 0.91% / 1.54% | Ultra-clean tool-calling (`0.91%` error) & spec reviews |
| **GPT-5.4 (Reasoning: M)** | Mid | 40.23% | 55.17% | 29.02% | 51.33% | 63.33% | 1.81% / 2.98% | Dual-agent secondary verifier |
| **GPT Codex 5.3** | Mid (Coding CLI) | — | — | — | 47.33% | 70.00% | — / 3.21% | Iterative debug loops (`+22.67pp` Pass@1 -> Pass@5 jump) |
| **Claude Sonnet 4.6** | Mid (`$20/mo` Pro) | — | — | — | 46.00% | 60.00% | — / 6.47% | Scoped boilerplate & isolated module sprints |

> **Disjoint Ensemble & Read-First Law (`arXiv:2610.02563v1`):** The top 5 models solve **disjoint task subsets** (union **58/84** vs intersection **27/84**), and reading reference scripts/target instances before mutating adds **+17.8pp** (reference scripts), **+13.4pp** (scene), and **+9.8pp** (script)—outweighing almost any single model upgrade.

---

#### Matrix 2 — 3D & 4D Asset Generators for Roblox Production

*Sources: Tracks A, D, E, G, H (`L3` Studio MCP schemas, `L2` Roblox/arXiv/GitHub docs, `L1` `r/TopologyAI` & 30-tool license audits).*

| Generator | Cost / Pricing Model | Topology / Quads / Tris | Mobile Risk | Commercial Free Tier? | Best Roblox Use Case |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Roblox `ProceduralModel`** | Free native Studio | Clean native primitives (0 ms runtime script cost) | **LOW** | **Yes** (Studio native) | Parametric buildings, trees, fences & stylized prop families preserving GPU instancing |
| **Roblox Cube 3D / `CubePart` (4D)** | Free in Studio quotas; OpenRAIL HF weights | `12–20,000` tris (`~10k` default); up to **8 explicit parts** (rigid-body only, F-score `0.743`) | **MEDIUM** | **Yes in Studio** *(audit HF OpenRAIL card externally)* | Interactive 4D objects (`Car5`, doors, chests), greyboxing, runtime player creation *(isolate from main DevEx account!)* |
| **Meshy (v7 / v7.5)** | Credit SaaS subscription | **82–86% quads**; fewest open edges & UV islands (`1ym2pil`) | **HIGH if raw** (4K–8K maps -> bake 256–512px) | **No** (paid tier for commercial) | Best all-around stylized props & rune/decal weapons (after Blender cleanup) |
| **Tripo3D (v3.1 / H3.5)** | Credit SaaS subscription | Triangulated (`~46k` char faces; `>4,300` hard-surface open edges, `1ym2pil`, `1vmmuk1`) | **HIGH** | **No** (`1xc252o`) | Fast silhouette greyboxing & organic creature/pet bases -> Blender retopo |
| **Tencent Hunyuan3D (v3.x / 3.6 Pro)** | Open-weight local GPU or pay-per-call API | Strong hard-surface edge flow; **~66k faces** unoptimized micro-geo (`1vmmuk1`) | **CRITICAL if raw** | **Audit open-weight card** (API for commercial) | Hard-surface machinery, sci-fi props & self-hosted batch pipelines -> mandatory Blender decimate + UV repack |
| **Hyper3D Rodin (Gen-2.5)** | High credit/compute SaaS | Dense high-poly (`~35k` faces aggressive opt, `1vmmuk1`), higher reroll rate | **CRITICAL if raw** | **No** | Hero centerpiece statues/weapons -> mandatory Blender high-to-low `<=12k` tris / `1024px` bake |
| **Microsoft TRELLIS / TRELLIS.2** | Open-source local GPU (`~$0` marginal) | SLAT / O-Voxel dual-grid sharp edges; softer base PBR | **MEDIUM** | **Yes** (MIT OSS) | Zero-recurring-cost local prototyping & IP-private studios |
| **World Labs Marble / HunyuanWorld 1.0** | Marble SaaS / HunyuanWorld OSS | `600k–1M` tri `.GLB` + collider `.GLB` + `.SPZ`/`.PLY` splats *(splats incompatible natively)* | **CRITICAL if raw** | **No (Marble)** / audit HunyuanWorld | Offline biome vistas & arenas via Blender `64×64` stud `<=18k` tri chunking |
| **Kaedim** | `$150–$400+/mo` (`~$3–$10`/model) | Human-QA watertight topology, clean UVs, exact tri budgets | **LOW** | **No** | Funded studios outsourcing hero props/characters with zero internal 3D artists |

---

#### Matrix 3 — Sync & MCP Architectures

##### 3A. File-to-Studio Sync Layer (Enforce Single-Writer Law!)

| Sync Tool | Source of Truth | Key Strengths | Known Failure Modes / Limits | Best Role |
| :--- | :--- | :--- | :--- | :--- |
| **`Rojo`** (`rojo-rbx/rojo`, 2,018 stars) | **Disk / Git** | Gold-standard CI, `sourcemap.json`, full Blink/Zap/Pesde/`luau-lsp` exoskeleton | Split-brain if MCP mutates synced scripts; partially-managed mini-place friction (`#4711504`) | **Production Tier 2+ & multi-dev teams** (Disk owns 100% of `.luau`) |
| **Roblox `Script Sync`** (Official Native) | **Disk Mirror** | Zero third-party setup; eliminates MCP script token burn; clean pairing with Built-in MCP | Lighter monorepo/CI hooks than Rojo; still requires Single-Writer discipline | **Fast solo/small-team Claude Code, Cursor & Antigravity workflows** |
| **`Azul`** (`Ransomwave/azul`, 152 stars) | **Studio-First (2-Way)** | Studio = single truth mirrored to disk; Git-mergeable JSON (`azul pack`) + Rojo `sourcemap.json` | Younger ecosystem; **NEVER** run concurrently with Rojo/Argon | **3D/level-heavy teams editing scripts & worlds directly inside Studio** |
| **`Argon`** (`argon-rbx/argon`, 158 stars) | **Hybrid 2-Way** | Syncback rules + mesh/asset syncing | Reported Team Create multi-user character truncation (`#3775272`, `L0`) | **Solo devs wanting syncback/asset QoL** (avoid shared Team Create) |

##### 3B. MCP Execution & Testing Layer

| MCP Server | Runtime Model | Differentiating Strengths | Hard Limits / Tradeoffs | Best Role |
| :--- | :--- | :--- | :--- | :--- |
| **Official Built-In Studio MCP** (51 tools, 17 skills) | GUI Studio stdio | 1:1 Assistant parity, keyless `open_cloud_invoke`, `studio_id` routing, native gen/capture tools | `~3.4 GB` RAM; single-client playtest; OTA corruption bug (`#4849787`) | **Default live Studio inspection, 3D/UI editing & keyless Open Cloud** |
| **Headless Studio MCP** (`ZHeadlessDaemon`, EA) | Windowless Studio (`1 place/proc`) | **-58–59% RAM** (`~1.4 GB`), parallel multi-place agents, hidden `SavePlaceAsync` TC publish | Locked `1920×1080`, no Undo/`DeviceEmulators`/`GetSecret`, 30s video cap, Win/Mac only | **Parallel local agent builds & low-RAM automated playtesting** |
| **`Chrrxs/robloxstudio-mcp`** (MIT, 51 tools) | Local HTTP/WS (`127.0.0.1:58741`) | **1–8 client `multiplayer_playtest`**, live `require`-cache eval, non-pausing logpoints, `capture_device_matrix`, Linux Wine, `--compact` | Extra plugin maintenance vs weekly Studio updates | **Multiplayer replication debugging, live state inspection & Linux/Wine** |
| **`Intelfy-Co/rbx-headless`** (v0.6.1, MIT Rust, 18 tools) | Standalone Rust Engine | **34 ms** (82× faster), 100% `0.751.0` API surface, DataStore/MemoryStore/Http chaos injection, **16 snapshots / 1,024 steps time-travel** | Zero 3D GPU rendering, Lighting, Humanoid physics, or GUI pixels | **Mandatory Tier 1 CI, DataStore chaos & millisecond agent TDD** |

*(Explicitly `HOLD` archived legacy MCPs `Roblox/studio-rust-mcp-server` and `boshyxd/robloxstudio-mcp`, plus closed-source/obfuscated paid plugins such as Hawknet `#4308613`.)*

---

#### Matrix 4 — Genre-by-Genre AI Leverage Matrix

| Genre | AI Leverage Multiplier | Highest-ROI AI Wins | Biggest Production Trap | Recommended Tier Stack |
| :--- | :---: | :--- | :--- | :--- |
| **Anime / Action RPG** | **Medium–High (`3×–5×`)** | `Jecs` combat/status ECS, `Blink` skill/hit packets, Cascadeur + `AnimationGraph` locomotion, ElevenLabs SFX + `Grid4x4` Flipbook VFX | **Feb 18, 2027 `Motor6D -> AnimationConstraint`** rig/combat breakage + `UseFixedSimulation` bug (`#5011479`); `Blend2D` negative-Y bug (`#4739840`); core audience rejects AI thumbs (`1wjm00u`) | **Tier 2–3:** Rojo + `Blink` + `Jecs` + `rbx-headless` + Blender MCP (`<=512px` PBR, Cascadeur R15) + Studio render thumbs + `Roblox Moments` clutch clips |
| **Simulator / Tycoon** | **Very High (`6×–10×`)** | `ProceduralModel` parametric zones, `ConfigService` live balancing, 10k-day ABM economy sweeps (`arXiv:2512.02358`), fast loop scaffolding | **45% 30s churn & step-1 tutorial cliffs** (*Sunny Farm* 7/15 lost); duplicate-save DataStore exploits (*Haunted Haul*); 28-day retention drop; `PolicyService` egg violations | **Tier 2:** Script Sync/Rojo + `rbx-headless` DataStore chaos + `AnalyticsService` funnel + `PolicyService` 100% odds + `$5–$16/day` warmup ads (post-5% D1) + BloxClips 5-angle seeding |
| **Horror / Social-Deduction** | **High (`4×–7×`)** | Unified `Realistic` Lighting + `Atmosphere` + `AcousticSimulationEnabled` audio, ElevenLabs foley, bounded 3-turn `TextGenerator` clue NPCs (`Roblox Guard 1.0`) | Silent `AudioEmitter` CPU tax (5k emitters = 12ms, `#3928632`) & `StreamingEnabled` ear-blast bug (`#3619949`); unbounded NPC chat triggers **17+ Restricted** rating; dark mobile readability | **Tier 2:** Rojo + pooled `AudioEmitter` + bounded `TextGenerator` (`TextService` hash killswitch) + Marble/Blender chunked vistas + fail/clutch Moments & TikTok hooks |
| **Competitive PvP / FPS** | **Medium (`2×–4×`)** | `Blink` buffer networking, `Chrrxs` 1–8 client replication debug, `rbx-network-simulator` lag tests, Custom Matchmaking API, ABM weapon TTK sweeps | **Server Authority 4× bandwidth bomb** (`150+ KB/s` recv in 12p FPS, `#4728153`); 50-char Attribute cap (`#5035614`); `InputAction` `ClampMagnitudeToOne` unsanitized server-side; `+1 frame` `stepAnimation` rewind bug; vibe-coded anti-cheat (`#4647339`) | **Tier 3:** Strict Rojo + `Blink` + Server Authority (tuned `ReplicationFrequency`/`Throughput`, `CTRL+SHIFT+F6`) + `Chrrxs` multi-peer + `rbx-headless` + in-engine render thumbs |
| **Open-World / Sandbox** | **Medium–High (`3×–6×`)** | `ProceduralModel` architecture, **`SLIM`** (93% tri / 60% RAM cut), instanced `EditableMesh` batching (`640k` grass @ 105 FPS, `#4779401`), runtime 4D `GenerateModelAsync("Car5")`, 62 `Terrain` slots | **Mobile OOM from 4K PBR (`89.5 MB`/asset) & unique `MeshId` spam**; ~8 client `EditableMesh` cap (`#4219561`); `SLIM` silently skipping script-mutated avatars (`#4632702`); non-serialization of `EditableMesh`/`GeometryService` | **Tier 3:** Rojo + `SLIM` (`StarterCharacter` + `StreamingEnabled`) + Blender MCP (`256–512px` atlases, `MeshId` reuse) + client `ForceGenerate` + mid-build physical mobile staging test |
| **2D / Social / UGC** | **Very High (`5×–8×`)** | **`EditableImage` zero-moderation 2D engine** (`#4988062`), Figma MCP -> `upload_image` (`SliceCenter` 9-slice), `Vide`+`Charm` reactive UI, `auto_setup_avatar` + `AvatarCreationService` UGC, `AudioSpeechToText` | **Studio AI auto-upload permanent ban trap** (`1xc9xjc`); full-screen `CanvasGroup` mobile VRAM blur/blanking; 4,000-tri rigid UGC cap; mobile thumbstick/chat UI overlap (`1xg5wgm`) | **Tier 1–2:** Script Sync/Rojo + `Vide`+`Charm` + Figma MCP (`UDim2.fromScale` + `UIAspectRatioConstraint`) + isolated staging account for AI ideation + `rbx-device-simulator-lua` + Moments & Chrome web links |

---

## Lethal Anti-Patterns, Engine Bugs & Failure Modes

- **`HOLD` — Running Sponsored Ads Before Proving 3–5% D1 & <20s Onboarding (`1y3o7c8`, `1ycq6xj`, `1sakqj4`, `L1-Multi-Source`):** Spending ads on broken first-minute funnels produced **0 new users from 51,000 impressions** (*"lighting Robux on fire"*). *Fix:* Hit `<20%` 30s churn, `<=3` tutorial steps, `>=8 min` session length, and `>=3–5%` D1 organically first.
- **`HOLD` — Starting Gameplay / Tutorials on `PlayerAdded` (`L3-Live-Verified`):** Mobile F2P pre-roll ads cause players to miss onboarding cues and bounce `<60s`. *Fix:* Gate strictly on `Player.Presence == Enum.PlayerPresence.Connected`.
- **`HOLD` — Misleading Glossy AI Thumbnails on Core / Older-Cohort Games (`1wjm00u`, `1yrvgzt`, `1y8ktrb`, `L1-Multi-Source`):** Destroys pre-play CTR even on games with `~63%` D1 / `>35%` D7 retention and provokes spawn dislike-bombing. *Fix:* Use Studio in-engine renders + Video Thumbnails aligned truthfully with live visuals.
- **`HOLD` — Shipping Commercial Experiences With Free-Tier AI Art/Audio Assets (`1xc252o`, `L1-Multi-Source`):** Free tiers of Tripo, Suno, ElevenLabs, Scenario, Cascadeur, Recraft, and Luma prohibit commercial monetization—exposing DevEx games to DMCA/ToS strikes. *Fix:* Upgrade to commercial tiers before generation (Suno free tracks stay locked at birth even after upgrading) and retain receipts.
- **`HOLD` — Paid Random Item Crates Without `PolicyService` + Exact 100%-Summing Numeric Odds (`L3-Live-Verified`):** Violates regional monetization law and triggers automated experience takedowns. *Fix:* Gate via `ArePaidRandomItemsRestricted` / `IsPaidItemTradingAllowed` and render dynamically calculated numeric `%` odds summing to `100.00%`.
- **`HOLD` — Running Studio Built-In AI Generation on Main DevEx / Group-Owner Accounts (`1xc9xjc`, `1xq5evk`, `1xop59o`, `1yobq4s`, `L1-Multi-Source`):** Silent auto-upload of `"Studio Assistant Source Image"` and generated meshes can trigger automated Sexual Content strikes escalating to **permanent account termination**. *Fix:* Ideate offline or via an isolated staging workflow and visually inspect clean binaries before committing to the owning Group.
- **`HOLD` — Shared / Username DataStore Keys Without Automated RTBF Pattern (`L3-Live-Verified`):** Causes manual GDPR deletion failures and compliance risk. *Fix:* Mandate `User_{UserId}` keys + `{ player.UserId }` metadata registered in Creator Hub RTBF Deletion.
- **`HOLD` — Blind Single-Shot Agent Edits Without Read-First Exploration (`arXiv:2610.02563v1`, `L2-Primary-Docs-Code`):** Sacrifices **+9.8pp to +17.8pp** pass rate and triggers cascading "Sledgehammer Effect" regressions (`1uwdo1m`). *Fix:* Enforce dependency-targeted reads and AST symbol slicing (`~93%` token reduction, `1vnlihu`) before every edit.

---

## Concrete Usage Patterns (Code, Prompts & MCP Sequences)

### Pattern 1 — Pre-Roll-Safe First-20s Onboarding Gate (`Player.Presence == Connected`)

```lua
--!strict
-- ServerScriptService/Onboarding/PresenceGate.luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local StartFirstActionRemote = ReplicatedStorage.Remotes.StartFirstAction

local function waitForConnectedAndStart(player: Player)
    -- Mobile F2P players may see a skippable pre-roll video ad; NEVER start timers on PlayerAdded!
    while player.Parent == Players and player.Presence ~= Enum.PlayerPresence.Connected do
        player:GetPropertyChangedSignal("Presence"):Wait()
    end
    if player.Parent ~= Players then
        return
    end

    -- Spawn character & immediately surface single <20s first action (max 3 tutorial steps total)
    player:LoadCharacterAsync()
    StartFirstActionRemote:FireClient(player, {
        step = 1,
        maxSteps = 3,
        objectivePrompt = "Tap glowing crate to claim starter gear",
    })
end

Players.PlayerAdded:Connect(function(player: Player)
    task.spawn(waitForConnectedAndStart, player)
end)
```

### Pattern 2 — Compliant `PolicyService` Paid Random Items & Exact 100% Odds Module

```lua
--!strict
-- ServerScriptService/Monetization/CrateCompliance.luau
local PolicyService = game:GetService("PolicyService")

export type LootEntry = { id: string, baseWeight: number, isRare: boolean }
export type PolicyFlags = { canBuyPaidRandom: boolean, canTradePaidItems: boolean }

local CrateCompliance = {}

function CrateCompliance.GetPlayerPolicy(player: Player): PolicyFlags
    local ok, info = pcall(function()
        return PolicyService:GetPolicyInfoForPlayerAsync(player)
    end)
    if not ok or not info then
        -- Fail closed on PolicyService outage to prevent regional compliance violations
        return { canBuyPaidRandom = false, canTradePaidItems = false }
    end
    return {
        canBuyPaidRandom = not info.ArePaidRandomItemsRestricted,
        canTradePaidItems = info.IsPaidItemTradingAllowed == true,
    }
end

-- Computes exact numeric % odds summing strictly to 100.00 (dynamically adjusted for luck boosts!)
function CrateCompliance.ComputeDisplayOddsPct(entries: { LootEntry }, luckMultiplier: number): { [string]: number }
    local totalWeight = 0
    local adjusted: { { id: string, weight: number } } = {}
    for _, entry in entries do
        local w = if entry.isRare then entry.baseWeight * luckMultiplier else entry.baseWeight
        totalWeight += w
        table.insert(adjusted, { id = entry.id, weight = w })
    end
    assert(totalWeight > 0, "Loot table totalWeight must be > 0")

    local odds: { [string]: number } = {}
    local runningSum = 0
    for i, item in adjusted do
        if i == #adjusted then
            odds[item.id] = math.round((100 - runningSum) * 100) / 100 -- Guarantees exact 100.00% sum
        else
            local pct = math.round((item.weight / totalWeight) * 10000) / 100
            odds[item.id] = pct
            runningSum += pct
        end
    end
    return odds
end

return CrateCompliance
```

### Pattern 3 — Automated RTBF-Compliant DataStore Save Pattern (`User_{UserId}`)

```lua
--!strict
-- ServerScriptService/Data/RTBFSave.luau
local DataStoreService = game:GetService("DataStoreService")
local PlayerStore = DataStoreService:GetDataStore("PlayerProfiles_v1")

local function savePlayerProfile(userId: number, profile: { [string]: any }): boolean
    local key = `User_{userId}` -- Register "User_{UserId}" in Creator Hub > Data Stores Manager > RTBF Deletion
    local ok, err = pcall(function()
        PlayerStore:UpdateAsync(key, function(_oldData)
            -- Returning (data, userIds) tags ownership metadata for automated GDPR/RTBF erasure
            return profile, { userId }
        end)
    end)
    if not ok then
        warn(`[RTBFSave] Failed saving {key}: {err}`)
    end
    return ok
end

return { SavePlayerProfile = savePlayerProfile }
```

### Pattern 4 — Pre-Ad Launch Readiness & Anti-Slop Checklist

Execute in order before committing sponsored ad budget:
1. **Onboarding Telemetry Gate:** First action achievable in **`<20 seconds`** (`Player.Presence == Connected`), tutorial strictly **`<=3` steps**, 30-second churn **`<20%`**, average session **`>=8 minutes`**, and **D1 retention `>=3–5%`** (ideally `>=10%`).
2. **Mobile & Compliance Gate:** Verified on a physical mobile device (60 FPS, zero HUD overlap with thumbstick/jump/chat), IARC Content Maturity Questionnaire submitted, `ContentQualityV1_GetUniverseQualityStatus` green, `PolicyService` verified via Player Emulator, RTBF `User_{UserId}` registered, and all third-party AI asset tiers on paid commercial plans.
3. **Packaging & Warmup Gate:** Cohort-truthful `16:9` thumbnail + Native Video Thumbnail uploaded -> launch continuous **`$5–$16/day`** warmup ads for **7–14 days** while deploying **Roblox Moments** Captures/Recommendation hooks, **Roblox Everywhere** Chrome links, and a **5-angle micro-creator seeding burst** with custom creator promo codes.

---

## Primary Citations & Cross-References

### Verified Primary Sources (30 Canonical URLs)

| # | Source / Identifier | Verification | Canonical URL |
| :-: | :--- | :-: | :--- |
| 1 | *What Drives Discovery: Understanding the Algorithm* (RDC 2026) | `L2` | https://www.youtube.com/watch?v=bkRZeTZAvLw |
| 2 | *Opening Keynote \| RDC 2026* (`Roblox Everywhere`, >80% AI adoption) | `L2` | https://www.youtube.com/watch?v=3a2RbLOAl4A |
| 3 | *Optimizing Discovery so Great Games Reach Millions* (Jun 2026) | `L2` | https://about.roblox.com/newsroom/2026/06/optimizing-discovery-great-games-reach-millions-players-roblox |
| 4 | *Roblox Moments: User-Generated Short-Form Video Discovery* (Sept 2025) | `L2` | https://about.roblox.com/newsroom/2025/09/roblox-moments-user-generated-discovery |
| 5 | Creator Rewards Launch (`#3838257` — 10-min Active Spender + 35% Expansion) | `L2` | https://devforum.roblox.com/t/creator-rewards-is-live/3838257 |
| 6 | Official IARC Content Ratings & Maturity Questionnaire Docs | `L2` | https://create.roblox.com/docs/production/promotion/content-ratings |
| 7 | Official Experience Thumbnails & Video Thumbnails Docs | `L2` | https://create.roblox.com/docs/production/publishing/thumbnails |
| 8 | `Roblox/open-game-eval` Official Leaderboard & Repo | `L2` | https://github.com/Roblox/open-game-eval |
| 9 | *OpenGameEval* Paper (`arXiv:2610.02563v1` — Disjoint Models & Exploration Lift) | `L2` | https://arxiv.org/html/2610.02563v1 |
| 10 | `CubePart` Paper (`arXiv:2605.28763` — Rigid 4D Part Generation) | `L2` | https://arxiv.org/abs/2605.28763 |
| 11 | `EditableImage` Shared Assets & Cap Update (`#4578818`) | `L2` | https://devforum.roblox.com/t/editablemesh-and-editableimage-now-support-shared-assets/4578818 |
| 12 | Late-2026 AI Stack & `EditableImage` 2D Wave (`#4988062`) | `L1` | https://devforum.roblox.com/t/claude-optimization/4988062 |
| 13 | AI Transparency & Disclosure Debate (`#4980598`) | `L1` | https://devforum.roblox.com/t/lack-of-transparency-around-ai-generated-content-in-roblox-experiences/4980598 |
| 14 | 3-Month Retention Audit (30s 45%->18%, D1 6%->15%, Mobile Payers) | `L1` | https://www.reddit.com/r/robloxgamedev/comments/1sakqj4/i_tracked_retention_on_my_roblox_game_for_3/ |
| 15 | `$16/day` Ad Benchmark & 3–5% D1 Floor (`1y3o7c8`) | `L1` | https://www.reddit.com/r/RobloxDevelopers/comments/1y3o7c8/whats_good_day_1_retention_doing_16_a_day_ads_for/ |
| 16 | *Sunny Farm* Onboarding Telemetry (7/15 Failed Step 1, 4 in 25s) | `L0` | https://www.reddit.com/r/aigamedev/comments/1yhskhp/a_calm_roblox_farm_game_built_almost_entirely_by/ |
| 17 | 19-Hour AI Game (90+ min Playtime, 2–3 CCU, 51k Ads -> 0 Users) | `L0` | https://www.reddit.com/r/RobloxDevelopers/comments/1ycq6xj/my_aibuilt_roblox_game_has_90_min_avg_playtime/ |
| 18 | *100 Nights in Dino World* (9.4% CTR, 12k CCU with AI Thumbs) | `L0` | https://www.reddit.com/r/robloxgamedev/comments/1ysk916/for_those_who_doubted_me_about_using_ai_for/ |
| 19 | Pre-Play AI Slop Rejection Despite ~63% D1 / >35% D7 (`1wjm00u`) | `L1` | https://www.reddit.com/r/aigamedev/comments/1wjm00u/my_game_gets_called_ai_slop_before_anyone_plays/ |
| 20 | Adult Players Rejecting AI Thumbnails (*Pet Farm Tycoon*, `1yrvgzt`) | `L1` | https://www.reddit.com/r/RobloxAiDevelopers/comments/1yrvgzt/two_adult_roblox_players_told_me_aimade/ |
| 21 | Consensus Against AI Thumbnails (`1y8ktrb`) | `L1` | https://www.reddit.com/r/ROBLOXStudio/comments/1y8ktrb/stop_using_ai_thumbnails_even_if_your_coding_is_ai/ |
| 22 | "The Blob Effect" & Granular Lego Composition (`1x5h87z`) | `L1` | https://www.reddit.com/r/aigamedev/comments/1x5h87z/opinion_your_game_does_not_have_to_look_like_ai/ |
| 23 | BloxClips 5-Angle TikTok & Creator Seeding Playbook | `L1` / `L0` | https://www.bloxclips.com/articles/how-to-promote-a-roblox-game-on-tiktok |
| 24 | DevEx Cash-Out & `$0.0038/Robux` Economics (`1udproi`) | `L1` | https://www.reddit.com/r/robloxgamedev/comments/1udproi/how_much_do_you_devex/ |
| 25 | 30-Tool AI Gamedev Commercial License Audit (`1xc252o`) | `L1` | https://www.reddit.com/r/aigamedev/comments/1xc252o/i_read_the_license_terms_of_30_ai_gamedev_tools/ |
| 26 | Studio Built-In AI Permanent Ban Trap (`1xc9xjc`) | `L1` | https://www.reddit.com/r/ROBLOXBans/comments/1xc9xjc/permanently_banned_after_roblox_studios_ai/ |
| 27 | Tree-Sitter AST MCP Cutting Token Burn by ~93% (`1vnlihu`) | `L0` | https://www.reddit.com/r/LLMDevs/comments/1vnlihu/i_built_a_roblox_game_with_claude_code_and/ |
| 28 | Low-Poly 3D Generator Topology Benchmark (Meshy vs Tripo, `1ym2pil`) | `L1` | https://www.reddit.com/r/TopologyAI/comments/1ym2pil/i_compared_the_latest_lowpoly_3d_generators_which/ |
| 29 | Polycount Benchmark (Rodin 35k vs Tripo 46k vs Hunyuan 66k, `1vmmuk1`) | `L1` | https://www.reddit.com/r/TopologyAI/comments/1vmmuk1/ai_retopology_is_getting_insane_i_compared_3/ |
| 30 | *The Straits Times* — Roblox AI Creation Surge vs Player Attention | `L1` | https://www.straitstimes.com/life/entertainment/robloxs-new-ai-game-tool-pits-quality-against-quantity |

### Internal Workspace Cross-References
- **All Sibling KB Manuals:** [01-engine-2026-radar-and-paradigms.md](./01-engine-2026-radar-and-paradigms.md) · [02-agentic-coding-mcp-and-sync.md](./02-agentic-coding-mcp-and-sync.md) · [03-luau-architecture-exoskeleton.md](./03-luau-architecture-exoskeleton.md) · [04-generative-3d-4d-and-blender-pipeline.md](./04-generative-3d-4d-and-blender-pipeline.md) · [05-animation-audio-ui-vfx-polish.md](./05-animation-audio-ui-vfx-polish.md) · [06-runtime-ai-economics-and-safety.md](./06-runtime-ai-economics-and-safety.md) · [07-autonomous-qa-testing-and-liveops.md](./07-autonomous-qa-testing-and-liveops.md)
- **Playbooks:** [solo-mvp-sprint.md](../playbooks/solo-mvp-sprint.md) · [asset-factory-pipeline.md](../playbooks/asset-factory-pipeline.md) · [autonomous-qa-loop.md](../playbooks/autonomous-qa-loop.md) · [feb-2027-migration-audit.md](../playbooks/feb-2027-migration-audit.md) · [live-refresh-protocol.md](../playbooks/live-refresh-protocol.md)
- **Governance, Radar & Skill:** [README.md](../README.md) · [ENLIGHTENMENT.md](../ENLIGHTENMENT.md) · [AGENTS.md](../AGENTS.md) · [tech-radar.md](../radar/tech-radar.md) · [sources-matrix.md](../radar/sources-matrix.md) · [changelog.md](../radar/changelog.md) · [SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md)
