# Track D Dossier: Reddit & Indie Developer Ground Truth on AI-Assisted Roblox Development

**Research Track:** Track D — Reddit & Indie Developer Truth-Seeker Specialist  
**Compiled:** December 2026  
**Scope:** Forensic synthesis of 14+ targeted `search_web` queries across `r/robloxgamedev`, `r/ROBLOXStudio`, `r/RobloxDevelopers`, `r/roblox`, `r/ROBLOXBans`, `r/RobloxAiDevelopers`, `r/aigamedev`, `r/vibecoding`, `r/ClaudeAI`, `r/ClaudeCode`, `r/LLMDevs`, `r/TopologyAI`, `r/generativeAI`, and `r/playmygame`.  
**Verification Standard:** Zero fabricated threads, quotes, or figures. Every cited URL was resolved directly from live search grounding redirects to its canonical `reddit.com` thread URL. Exact posting dates are stated only where explicitly surfaced in search results; otherwise marked as *"2025–2026 index (exact timestamp to verify in live browser)"*.  
**Evidence Grading Key:**
- **`L1` (Corroborated Pattern):** Independently reported and confirmed across multiple distinct Reddit threads, authors, or subreddits.
- **`L0` (Single-Source Anecdote):** Reported by one developer or thread (high signal for edge cases/benchmarks, but not yet multi-thread corroborated).

---

## 1. Executive Discovery Summary & Top 5 Paradigm-Shifting Findings

Reddit's developer communities in 2025–2026 reveal a sharp split between **viral "one-prompt" hype** and **brutal production economics**. AI coding agents (Claude Code, Cursor, Windsurf) linked to Roblox Studio via **Rojo + Model Context Protocol (MCP)** have genuinely collapsed initial prototype timelines from months to **19 hours–7 days**, generating anywhere from thousands to **66,000–170,000 lines of Luau**. However, shipping a playable prototype is no longer the moat—**architecture, first-30-second onboarding UX, cross-platform mobile polish, token economics, and surviving automated moderation** are where AI-assisted Roblox projects live or die.

### Top 5 Paradigm-Shifting Findings

1. **The "Hybrid Rojo + Studio MCP" Architecture Has Ended the Sync Debate (`L1`):**
   Advanced Roblox AI builders do **not** choose between Rojo and Roblox Studio's native/community MCP servers—they stack them. **Rojo + Git** serves as the immutable local source of truth (version control, linting via Selene/StyLua, unit tests via TestEZ, safe rollbacks), while **Studio MCP** attaches on top as the agent's live eyes and hands (inspecting DataModel state, scraping Studio Output console logs in real time, and driving automated playtests). Using either alone hits severe walls: MCP-only sacrifices version control and invites destructive overwrites; Rojo-only leaves the AI blind to runtime Studio errors.
2. **Token Economics Are a Hidden Wall—And AST Slicing Cuts Costs by ~93% (`L0`–`L1`):**
   Serious agentic Roblox development burns staggering token volumes. One developer building a ~170,000-line Luau project over one month under Claude Max logged **6.7 billion tokens** (heavily cache-read driven) and **21 million output tokens** (`L0`, `r/aigamedev/1ypkbnt`), while multiple `r/vibecoding` threads report unexpected $100+/month bills and rapid weekly quota lockouts (`L1`). The breakthrough countermeasure emerging on Reddit is **Tree-sitter AST symbol retrieval via MCP** instead of whole-file dumps, cutting usage by **2.1 million tokens (~93%)** on a 164k-token Roblox codebase (`L0`, `r/LLMDevs/1vnlihu`).
3. **The "AI Slop" Backlash Is Demographically Bifurcated, Not Universal (`L1`):**
   Reddit exposes a stark contradiction in player psychology. Older Gen Z and adult Roblox players treat obvious AI thumbnails as an **instant red flag / click-away trigger**—causing catastrophic front-end rejection even when the underlying game retains well (e.g., an `r/aigamedev` dev with ~63% D1 / >35% D7 retention got rejected pre-play purely over AI art; adult players explicitly warned the *Pet Farm Tycoon* dev away from AI thumbnails). Yet hard counter-evidence from `r/robloxgamedev` (`exorific`, *100 Nights in Dino World*) logged a **9.4% CTR and 12,000 peak CCU** using AI thumbnails (`L0`). The ground truth: **younger/mainstream Roblox cohorts optimize for visual hook and gameplay loop, whereas older/niche/core-gamer audiences harshly punish obvious AI branding**.
4. **Roblox Studio's Own Built-In AI Generator Can Permanently Terminate Your Developer Account (`L1`):**
   Corroborated across **four independent threads** in `r/ROBLOXBans`, `r/ROBLOXStudio`, and `r/RobloxDevelopers`, using Roblox Studio's native AI mesh/image tools silently auto-uploads background `"Studio Assistant Source Image"` and generated mesh assets to the developer's account. If the AI glitches or renders innocuous classical anatomy (e.g., prompting a *"classical Greek marble statue of an athlete"*), Roblox's automated moderation AI flags it for **Sexual Content**. Because automated asset flags accumulate permanently, developers have escalated from 7-day bans to **permanent account termination**, with automated appeals rejected within minutes.
5. **High Playtime Means Nothing Without First-30-Second Conversion & Ad-to-Algorithm Escape Velocity (`L1`):**
   AI makes it trivial to build massive content, yet AI-shipped games repeatedly die at 0–3 CCU because of terrible onboarding UX. Telemetry from *Sunny Farm* (built with Claude, Nov 2026) showed **7 of the first 15 players never cleared tutorial step 1 and 4 bounced within 25 seconds** (`L0`). Another 19-hour AI-shipped game achieved **90+ minutes average playtime** among active users yet stalled at **2–3 CCU despite 51,000 ad impressions yielding 0 new players** (`L0`). Across `r/robloxgamedev` retention audits (`L1`), cutting spawn friction (dropping 30-second churn from **45% to 18%**) and shortening tutorials (jumping D1 from **6% to 15%**) matters exponentially more than raw script volume.

---

## 2. The "Vibe-Coding Wall" in Roblox (Where Projects Collapse & How Top Devs Break Through)

### A. Real Shipped AI Roblox Case Studies & Postmortem Evidence

| Project / Thread | Subreddit | Stack & Timeline | Observed Scale / Metrics | Where AI Broke / Friction Points | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Unnamed Roblox Roguelite** (`1y5w6yp`) | `r/aigamedev` | Non-coder + Claude Code; **4 days** | **66,000 lines of code**; spider mechanics & multiple biomes | Heavy community scrutiny on long-term maintainability and architectural soundness of non-coder 66k-line output | `L0` |
| **170k-Line Luau Project** (`1ypkbnt`) | `r/aigamedev` | Claude Max + Rojo + Studio MCP; **1 month** | **~170,000 lines of Luau**; **6.7B tokens** (mostly cache reads) + **21M output tokens** | Extreme token volume requiring aggressive caching and hybrid Rojo+MCP architecture | `L0` |
| **Haunted Haul & Claude MCP Builds** (`1xa6z2w`, `1wweee9`) | `r/ClaudeAI`, `r/robloxgamedev` | Claude Code + Studio MCP + sub-agent playtesters | Complete creature-collection game (servers, saving, shops, UI) | Overlapping UI on small screens; **duplicate-save exploits** (required DataStore session locking); randomly disappearing items | `L0` |
| **Sunny Farm: Grow, Sell & Relax** (`1y4n6x4`, `1yhskhp`) | `r/playmygame`, `r/aigamedev` | Almost entirely Claude (code, builds, copy); **late Nov 2026** | **~20 initial visits**; Robux coin packs & guard dog/boost monetization | **7 of first 15 accounts never passed tutorial step 1; 4 bounced within 25s** due to plain text buttons, confusing UI, and pricing friction | `L0` |
| **19-Hour AI Game Experiment** (`1wuq3di`, `1wuq1rf`, `1ycq6xj`) | `r/vibecoding`, `r/robloxgamedev`, `r/RobloxDevelopers` | Rapid AI generation; **19 hours** continuous build | **90+ min avg playtime** among active users, but stuck at **2–3 CCU** | **51,000 ad impressions yielded 0 new users**; severe discovery/conversion mismatch & "AI slop" scrutiny | `L0` |
| **3-Day Vibecoded Party Game** (`1v2172b`) | `r/vibecoding` | **GPT-5.6 + Studio MCP** (zero manual Lua); **3 days** | 3 minigames (color survival, FPS maze, platform race) | Post-launch maintenance wall for non-coder; server limits, Cmdr admin setup, mobile UI layout bugs | `L0` |
| **1-Week Claude Clicker** (`1slld76`) | `r/robloxgamedev` | Human spec + Claude AI; **1 week** | Complete clicker/simulator loop | Only succeeded because creator explicitly wrote pseudo-code/specs mapping UI actions to data structures | `L0` |
| **AST-Optimized Claude Code Build** (`1vnlihu`) | `r/LLMDevs` | Claude Code + custom Tree-sitter AST MCP | **164k-token codebase**; saved **2.1M tokens (~93%)** vs whole-file reads | Standard MCP whole-file reading wasted massive context tokens per iteration | `L0` |

### B. Exactly Where & Why AI Roblox Projects Collapse (`L1` Corroborated Failure Modes)

Across `r/robloxgamedev`, `r/ROBLOXStudio`, `r/ClaudeAI`, and `r/vibecoding`, pure "vibe coding" in Roblox is consistently described as **harder than web/SaaS vibe coding** (`L1`) and collapses at seven distinct failure points:

1. **Client-Server Replication & Authority Blindness (`L1`):**
   LLMs trained heavily on single-process Python/JS routinely violate Roblox's strict **Client-Server security boundary**. Agents dump sensitive economy/combat logic onto `LocalScripts` (exposing games to trivial exploits), miswire `RemoteEvent` / `RemoteFunction` lifecycles, fail to enforce server-side validation/rate limits, or introduce **DataStore duplicate-save bugs** (forcing manual implementation of session locking, as seen in *Haunted Haul*).
2. **Spaghetti Collapse & The "Sledgehammer Effect" (`L1`):**
   Because LLMs generate scripts in isolation without holistic state awareness, non-coders hit a hard architectural ceiling once systems interlock across multiple scripts. Worse, as codebases mature, agents exhibit the **"Sledgehammer Effect"** (`r/robloxgamedev`, `r/RobloxAiDevelopers`): writing sprawling, over-engineered workarounds to patch tiny bugs, breaking adjacent systems in cascading regression loops.
3. **Subtle Luau Idiom & Execution-Order Timing Bugs (`L1`):**
   AI models perform noticeably worse in Luau than TypeScript/Python (`1uwdo1m`, `1ifjpsc`), frequently hallucinating deprecated Roblox APIs (`1rwhy8o`) or introducing subtle logic-order bugs that pass syntax checks—for example, applying camera recoil *before* bullet-firing math executes (`1m7cbb0`).
4. **Runtime Console Blindness (`L1`):**
   Unlike web stacks with crisp CLI test feedback, Roblox runtime errors often occur silently inside Studio Play mode. When an agent cannot directly inspect live **Studio Output** logs, devs fall into blind copy-paste guessing loops (`1m7cbb0`, `1yegta2`).
5. **Multi-Agent Parallel Edit Race Conditions (`L0`–`L1`):**
   Devs attempting sophisticated multi-agent pipelines (e.g., separate mapper, implementer, and QA sub-agents) hit severe race conditions when parallel agents edit the same scripts or Studio place hierarchy simultaneously, corrupting state (`1yegta2`).
6. **Spatial, Animation & Responsive Mobile UI Blind Spots (`L1`):**
   Reddit devs bluntly describe LLMs as **"abysmal" at responsive Roblox UI layouts, 3D spatial placement, and character animations** (`1uwdo1m`, `1xg5wgm`). AI-generated UIs routinely clip or overlap the mobile thumbstick, jump button, and chat box on small screens, directly causing 25–30 second player abandonment.
7. **Hierarchy Desync Between Disk and Studio (`L1`):**
   Without strict project discipline, bridging local editors (Cursor/Claude Code) with Studio causes folder/instance drift where Studio's DataModel diverges from disk files (`1xf9nbs`, `1yegta2`).

### C. How Top Solo Devs Break Past the Vibe-Coding Wall (`L1` Playbook)

Successful AI-assisted Roblox creators consistently report the same architectural pivots:
- **Architect First, Prompt Second (`L1`):** Write a granular Game Design Document (GDD), data schema, and strict module boundary spec (often maintained in a living **`CLAUDE.md`** / architectural notes file) *before* letting any agent write Luau (`1xivmfa`, `1slld76`, `1ylkipp`).
- **Standardized Professional Toolchain (`L1`):** Treat Roblox code like a real software repo using **Rojo + Wally + Selene (linter) + StyLua (formatter) + `luau-lsp` + TestEZ (automated tests) + Open Cloud API** (`r/RobloxAiDevelopers`, `1yhskhp`).
- **Attach Studio MCP Specifically for Live Feedback & QA (`L1`):** Keep code generation in Rojo/Git, and use **Roblox Studio's native MCP** (*Assistant → `…` → Manage MCP Servers → Enable Studio as MCP server*) or community bridges (`Studio Bridge`, Rust MCP variants) to read live DataModel state, scrape Output logs, and run automated playtest loops (`1ypkbnt`, `1yfopcc`, `1yegta2`).
- **Scope-Isolated Sessions + AST Slicing (`L1`):** Start fresh agent sessions per isolated game system (combat, inventory, saving, shop) rather than one giant polluted chat (`1ylkipp`), and use AST/symbol-level retrieval to avoid feeding full files on every turn (`1vnlihu`).
- **Multi-Agent Adversarial Playtesting (`L0`):** Use specialized sub-agents with different player personas/playstyles in *sequential* (non-racing) QA loops to uncover edge-case bugs like item loss and save duplication before publishing (`1xa6z2w`).

---

## 3. The Anatomy of "AI Slop" vs. "Invisible High-Craft AI"

### A. Player Psychology: The Demographic Schism (`L1`)

Reddit discussions across `r/roblox`, `r/robloxgamedev`, `r/ROBLOXStudio`, `r/RobloxAiDevelopers`, and `r/aigamedev` reveal that **there is no single Roblox player reaction to AI**—instead, there are two sharply diverging audiences:

1. **The High-Skepticism Cohort (Older Gen Z, Adult Players, Core Genre Fans, Fellow Devs):**
   - Treat obvious AI thumbnails as an **instant signal of laziness and a "lie"** that hides low-effort gameplay (`1y8ktrb`, `1m150mz`, `1xb4i6h`).
   - In `r/RobloxAiDevelopers` (`1yrvgzt`), two independent adult Roblox players explicitly told the creator of *Pet Farm Tycoon: Stack & Run!* that **an AI-made thumbnail causes them to click away immediately** without ever launching the game.
   - In `r/aigamedev` (`1wjm00u`), a dev proved that **front-end aesthetic rejection destroys even sticky games**: players who got past the first screen retained at **~63% D1 and >35% D7**, yet listing sites and cold players preemptively rejected the game as "AI slop" purely on visual presentation.
   - Side effect (`L0`): Anti-AI paranoia has escalated to false-positive witch hunts against human low-poly/indie creators (`r/YouTubeCreators` / `r/aigamedev` cross-reports).
2. **The Hook-First Cohort (Younger Casual Players & Mainstream Algorithm Traffic):**
   - Multiple devs on `r/RobloxDevelopers` (`1vo9482`) and `r/robloxgamedev` (`1ysk916`) argue that younger casual players **do not care how art was produced if the thumbnail triggers curiosity and the core loop is fun**.
   - **Hard Counter-Data (`L0`, `1ysk916`):** Solo dev `exorific` (*100 Nights in Dino World*) posted analytics showing an **AI-assisted thumbnail hit a 9.4% CTR and peaked at 12,000 CCU**, bluntly concluding: *"Who cares if your thumbnail is the prettiest-looking if its CTR is 1%?"*

**Strategic Takeaway:** Code-level AI is universally invisible and widely accepted if the game runs smoothly (`1y8ktrb`). **Visual AI on thumbnails/UI is a calculated risk**: it can still win high CTR in young mainstream simulator/survival niches if visually legible, **but it actively repels older/core audiences and invites dislike-ratio bombing when the thumbnail misrepresents in-game graphics**.

### B. The 5 Telltale Signatures of "AI Slop" (`L1`)

| Slop Category | Exact Telltales Flagged by Reddit Players & Devs | Impact on Metrics |
| :--- | :--- | :--- |
| **1. Thumbnails & Branding** | Hyper-rendered glossy portraits that look nothing like actual Roblox gameplay ("the lie"); cliché fonts (e.g., **Cinzel**); generic red exclamation-point hype markers; cluttered floating elements (`1m150mz`, `1y8ktrb`, `1xb4i6h`). | Instant skip by older players; dislike-ratio punishment upon spawn if gameplay doesn't match the thumbnail. |
| **2. Environment & 3D Meshes** | **"The Blob Effect"** (whole-scene AI environments look like unstructured piles of foliage/buildings rather than intentional worldbuilding, `1x5h87z`); mismatched art styles across props; bloated unoptimized meshes (**~66k faces** on Hunyuan, **>4,300 open edges** on Tripo hard-surface exports). | Thermal throttling, battery drain, and FPS collapse on low-end Android/iOS devices (`1vw81zo`). |
| **3. Performance Bottlenecks** | Importing dozens of *unique* AI meshes instead of instancing shared Asset IDs; developers fixate on the 10k-tri upload limit while ignoring **draw calls, overdraw, and GPU instancing** (`1vw81zo`, `1qc9c6e`). | Smooth 60 FPS on dev PC, unplayable slideshow on mobile (where Roblox's highest payer conversion often lives). |
| **4. UI & First-30s UX** | Visually noisy, "ugly as sin" convoluted AI menus lacking iterative UX (`1x5xzug`); plain text buttons; overlapping the mobile movement thumbstick, jump button, or chat (`1xg5wgm`, `1ka8b0a`, `1y4n6x4`). | **45%+ 30-second bounce rates** (`1sakqj4`, `1yhskhp`), starving QPTR and killing Home Recommendations. |
| **5. Audio & Dialogue** | Repetitive, recognizable **Suno-style generic BGM** saturating Creator Hub (`1n2kzmm`); raw AI music lacking clean loop seams; unstyled default dialogue walls that don't scale on mobile viewports. | Subconscious "asset-flip" feel; players mute or bounce early. |

### C. The "Invisible High-Craft AI" Playbook (`L1` Verified Counter-Strategies)

How top indie devs use AI heavily while earning praise as high-craft creators:
1. **Use Raw In-Engine Renders for Thumbnails (`L1`):** Even when 90% of Luau is AI-written, swap glossy AI thumbnails for **actual posed Roblox Studio renders or clean in-engine screenshots**—or use AI only for subtle lighting/background touch-ups (`1y8ktrb`, `1x0rbsu`). Minimalist "reverse-slop" thumbnails also stand out against hyper-saturated AI noise.
2. **Granular "Lego" Generation, Never Whole-Scene Prompts (`L1`):** Never prompt an entire level or scene. Generate isolated props, icons, or texture fixes with AI, then **manually assemble, scale, light, and color-grade** them inside Studio (`1x5h87z`, `1vynlef`).
3. **Use Grounded Material Palettes for UI (`L0`–`L1`):** Replace sterile AI gradients and default fonts with grounded, cohesive textures—**parchment, dark iron, carved wood, or crisp pixel art**—and design device-aware layouts using `UserInputService.TouchEnabled`, collapsible menus, and top/right button anchoring away from the mobile joystick (`1x5xzug`, `1xg5wgm`, `1ka8b0a`).
4. **Enforce GPU Instancing & Retopology Hygiene (`L1`):** Keep individual meshes lean via quad-preserving generators or Blender/retopo cleanup, and **aggressively reuse identical Mesh/Asset IDs** across foliage/props to unlock GPU instancing and keep draw calls low on mobile (`1vw81zo`, `1qc9c6e`).
5. **Post-Process Audio in a DAW (`L1`):** Use ElevenLabs for crisp reactive SFX and Suno for musical ideation, but **manually edit loop points, EQ, and loudness** in a DAW before uploading so tracks never exhibit abrupt AI cutoffs (`1ysl6x6`).

---

## 4. Real Economics, Tool Consensus, Discovery Algorithm & Moderation Pitfalls

### A. Real Roblox DevEx & Indie Economics (2025–2026)

* **The Brutal Funnel (`L1`):** Across `r/robloxgamedev` (`1lx23lb`, `1xabmvg`, `1wfb70c`), the vast majority of solo-published Roblox games earn **fewer than 50 total visits** and negligible Robux. Oversaturation means *"if you build it, they will not come"* without external traffic (TikTok/YouTube) or ad spend.
* **Modest Solo Earnings (`L1`):** Solo developers who manage to sustain a small niche player base report monthly incomes from a few hundred dollars up to **$2,500–$3,000/month** (`1lpn29k`). Top-end full-time solo/small-team devs DevEx millions of Robux monthly, but emphasize that a large portion is continuously reinvested into sponsored ads and contractors.
* **DevEx Rates, Effective Take-Home & Nov 2026 Tax Shift (`L1` + platform docs cited on Reddit):**
  * **Exchange Rate:** **$0.0038 USD per Earned Robux** (minimum **30,000 Robux** per cash-out; max 20B Robux) (`1udproi`, `rocode.app`).
  * **Effective Creator Share:** After Roblox's **30% marketplace/in-game cut** (leaving 70% Earned Robux) and DevEx conversion, developers effectively net **~10.5% to 24.5%** of gross cash spent by players depending on in-game vs. marketplace splits.
  * **Nov 1, 2026 Royalty Tax Rule:** Effective **November 1, 2026**, DevEx payouts are classified as **royalties**, subjecting international creators to **0%–30% U.S. withholding tax** depending on bilateral tax treaties.
  * **Post-Premium-Payouts Reality (`L1`):** The removal/alteration of legacy Premium Payouts eroded passive engagement revenue for small devs (`1lpn29k`), forcing solo games to build intentional in-game monetization (gamepasses, dev products, boosts) while staying **Free-to-Play** (Paid Access offers a 70% share but starves the player volume required to trigger Home Recommendations, `1lx23lb`).
* **AI Tool & Token Spend Reality (`L1`):**
  * Entry tier ($20/month Claude Pro or ChatGPT Plus) works for structured solo projects if sessions are scoped per system (`1ylkipp`).
  * Heavy autonomous MCP/vibe-coding runs rapidly blow past $20 tiers into **$100+/month** plans (Claude Max) or runaway API bills (`1s370zp`, `1vj8xk2`, `1ypkbnt`) unless paired with prompt caching and AST symbol slicing (`1vnlihu`).

### B. Real Tool Wars Consensus on Reddit (2025–2026)

#### 1. Luau Coding & Agentic Workflows (`L1`)
| Tool | Reddit Consensus Role | Strengths for Roblox / Luau | Verified Weaknesses / Limits |
| :--- | :--- | :--- | :--- |
| **Claude Code (CLI / Opus / Sonnet)** | **King of complex architecture, logic & refactoring** | Strongest Luau reasoning, cleaner client-server structure, excels with `CLAUDE.md` + Rojo + Studio MCP (`1ypifjs`, `1qzkwav`, `1ypkbnt`). | High token burn on unoptimized repos; hits weekly caps on heavy loops without AST slicing. |
| **Cursor** | **Top daily driver IDE (with Rojo)** | Fast inline edits and **Composer mode** for multi-file module updates synced via Rojo (`1ifjpsc`, `1qzkwav`). | Requires external Rojo workflow; less autonomous than CLI agents for deep architectural refactors. |
| **Windsurf** | **Cursor's main IDE rival (with Rojo)** | Praised for agentic **"Flows"** and cross-repo context tracking (`1qzkwav`). | Same Rojo setup dependency; smaller Roblox-specific community template ecosystem than Cursor/Claude Code. |
| **ChatGPT / OpenAI (GPT-5.x)** | **Beginner helper & fast prototyping** | Accessible for design brainstorming and breaking tasks down; used in 3-day MCP party-game sprints (`1wwfavo`, `1v2172b`). | Consistently ranked below Claude for raw Luau logic quality; prone to suggesting older/deprecated Roblox APIs (`1rwhy8o`, `1ypifjs`). |
| **Roblox Assistant (Built-in)** | **Zero-setup beginner / quick syntax helper** | Lives natively inside Studio; zero Rojo/MCP setup; supports native Studio MCP toggle. | Tight daily usage limits; lags far behind Claude/Cursor on multi-script context and complex refactoring (`1rwhy8o`, `1ynxksr`). |

#### 2. Sync & Editor Control (`L1`)
* **Rojo vs. Studio MCP:** **False dichotomy.** Reddit power users run **Rojo** for deterministic disk-to-Studio Git source control (`src/` `.luau` files, branching, rollbacks) **AND** **Roblox Studio MCP** (native or open-source Rust/Bridge servers) for live runtime inspection, console output scraping, and playtest automation (`1ypkbnt`, `1yegta2`, `1yfopcc`, `1ym2zci`).

#### 3. 3D AI Asset Generation (`L1` benchmarked on `r/TopologyAI`, `r/aigamedev`, `r/robloxgamedev`)
| Tool | Topology / Poly Benchmark | Best Use Case | Major Failure Mode / Trade-off |
| :--- | :--- | :--- | :--- |
| **Meshy (v7 / T3 / v7.5)** | **82%–86% quads**; fewest open edges & UV islands (`1ym2pil`) | Best all-around production prop generator for game engines. | Still benefits from Blender decimation/LOD tuning for mobile Roblox scenes. |
| **Tripo (v3.1 / P2 / H3.1)** | Heavily triangulated; **~46k faces** on test character; **>4,300 open edges** on hard-surface sawmill (`1ym2pil`, `1vmmuk1`) | Fastest tool for rapid prototyping and greybox blockouts (`1ucippr`). | Fragmented UV islands & messy triangulation require heavy cleanup; **free tier bans commercial use**. |
| **Hyper3D Rodin (Gen-2.5)** | Aggressive optimization (**~35k faces** on test character, `1vmmuk1`) | High-fidelity hero assets & architectural centerpieces (`1ucippr`). | Strips secondary details; higher failure/reroll rate burns credits; hyper-real look clashes with stylized Roblox worlds. |
| **Hunyuan 3D** | **~66k faces** on identical test character (`1vmmuk1`) | Preserving intricate raw surface detail for later manual baking. | Fails to optimize—keeps micro-details as heavy raw geometry instead of normal maps (mobile lag bomb). |
| **Roblox Cube 3D** | Native Studio / parametric `CubePart` workflow (`1kxgppp`) | Fast native in-Studio props & parametric modular objects. | Over-detailed prompts break outputs—works best with simple prompts or clean 3/4 white-background reference images; **watch for Studio AI auto-upload moderation risk!** |

#### 4. AI Audio & Music (`L1` — including `r/aigamedev` 53-export DSP audit)
* **ElevenLabs:** Ranked **#1 for crisp sound effects (SFX), UI clicks, weapons, and ambience loops** in Reddit DSP audits (`1ysl6x6`) with clear commercial ownership on paid tiers. Music generation feels less seamless for looping than Suno. **Free tier prohibits commercial use (`1xc252o`).**
* **Suno:** Ranked **#1 for full-track game music, lobby BGM, and boss themes** (`1ysl6x6`). **Caveats:** raw exports rarely loop cleanly without DAW editing; growing Roblox player/dev fatigue over generic Suno tracks flooding Creator Hub (`1n2kzmm`); **free tier prohibits commercial use (`1xc252o`)**.
* **Roblox Audio Creator Store:** Essential final compliance gateway, but plagued by upload limits, legacy audio privacy restrictions, and false-positive copyright bots.

### C. Roblox Discovery Algorithm & Retention Benchmarks (2025–2026) (`L1`)

* **Two-Stage Architecture:** **Retrieval** (seeding eligible games via sponsored ads, social links, search, or direct visits) → **Ranking** (promoting winners into the **Home Recommendations / "Recommended For You"** sort).
* **The 7–14 Day "Black Box" Warmup (`L1`):** Organic Home Recommendations rarely trigger immediately. Devs consistently report a **7–10 day (up to 2–3 week)** data-gathering delay after launching continuous low-budget ad tests—typically **$5–$16/day** (or 16 ad credits/day) over 2–7 days (`1t7lku6`, `1y3o7c8`, `1rq7jp1`, `1nxnqb8`). Ads **cannot** sustain CCU permanently; they only buy enough sample traffic to prove metrics to the algorithm (`1lxj6o4`).
* **2025–2026 Algorithm Volatility:** Roblox's weighting toward **28-day long-term retention** caused abrupt CCU swings for indie titles (`1u574wp`, `1lu296f`).
* **Hard Metric Benchmarks Reported by Reddit Devs:**
  * **First-30-Second Churn:** Default onboarding loses **~45% of players in 30 seconds**; redesigning spawn to force a single clear first action within **15–20 seconds** cut churn to **18%** (`1sakqj4`).
  * **QPTR (Qualified Play-Through Rate):** Primary quality gate (tied to meaningful early engagement / ~10-min thresholds or completing early funnel steps). A single confusing tutorial interaction can trigger a **30% funnel cliff** (leaving ~24–25% conversion, `1tl6sho`).
  * **D1 & D7 Retention:** Below **3%–5% D1**, devs warn that ad spend is *"lighting Robux on fire"* (`1y3o7c8`). Trimming a tutorial from **5 steps to 3 steps** lifted one dev's D1 from **6% to 15%** (`1sakqj4`). Daily rewards, streaks, and offline progression loops are standard D1/D7 levers (`1wv6okv`).
  * **Playtime & Platform Split:** Average sessions under **3–4 minutes** kill algorithmic momentum; healthy loops hit **8–10+ minutes** (or 10–40 min post-tutorial). Crucially, **mobile sessions are ~40% shorter than desktop, yet mobile players convert to payers at a higher rate** (`1sakqj4`).

### D. Moderation War Stories, False-Positive AI Bans & Licensing Traps (`L1`)

1. **The Roblox Studio Built-In AI Permanent Ban Trap (`L1` — CRITICAL HAZARD):**
   * Corroborated independently across `r/ROBLOXBans` (`1xc9xjc`, `1yobq4s`), `r/ROBLOXStudio` (`1xq5evk`), and `r/RobloxDevelopers` (`1xop59o`).
   * **Mechanism:** Generating 3D meshes or textures via Roblox Studio's built-in AI Assistant automatically uploads hidden reference/output assets (e.g., `"Studio Assistant Source Image"`) directly to the creator's account inventory.
   * **Trigger:** Unintended AI glitches—or benign prompts like *"classical Greek marble statue of an athlete"* rendering anatomical details (buttocks/abdominals)—get automatically flagged as **Sexual Content**. Bulk-importing sprite sheets with minor prohibited motifs (smoking, stylized violence) triggers identical cascading strikes.
   * **Escalation:** Automated moderation stacks strikes permanently, jumping from 7-day bans to **permanent account termination**, with automated ban-screen appeals rejected in minutes. Recovery requires bypassing automated appeal buttons via manual support tickets citing exact Asset IDs from Violation History.
   * **Defensive Best Practice:** Never run experimental AI asset generation directly on a main studio/DevEx-linked account; use isolated sandboxed testing practices and inspect every external asset carefully before uploading.
2. **Retroactive Strikes & Weaponized DMCA Bots (`L1`):**
   * Roblox's automated enforcement never forgets old uploads: assets uploaded years earlier can retroactively trigger copyright/content strikes and push an active dev over the termination threshold (`1mrlm6d`). Bad actors also abuse automated DMCA bots to strike rival indie games, forcing lengthy counter-notice fights.
3. **The 30-Tool AI Commercial License Minefield (`L0` Audit, `L1` Warning):**
   * An exhaustive `r/aigamedev` legal review of **30 AI gamedev tools** (`1xc252o`) revealed that **almost no major free tier permits shipping a monetized game**. Specifically, free tiers of **Tripo, Sloyd, Scenario, Luma, Cascadeur, Recraft, Suno, AIVA, Soundful, ElevenLabs, WellSaid, and Rosebud** are restricted to non-commercial/personal use—meaning solo Roblox devs monetizing via Gamepasses/DevEx *must* budget for paid commercial tiers (and verify commercial rights thresholds) before shipping.

---

## 5. Verified Source Table & Top 3 Threads for Live Browser Inspection

### A. Verified Reddit Source Table (38 Canonical Threads)

| # | Subreddit | Canonical URL | Core Topic / Verified Signal | Observed Date Context | Tier |
| :- | :--- | :--- | :--- | :--- | :-: |
| 1 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1yegta2/discussion_wiring_ai_coding_agents_into_roblox/ | Wiring AI coding agents into Studio; multi-agent file race conditions; MCP vs Rojo architecture | 2026 index *(verify exact date in browser)* | `L1` |
| 2 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1ypkbnt/claude_max_connects_to_roblox_studio_through_mcp/ | ~170k-line Luau game in 1 month; 6.7B tokens + 21M output tokens; Rojo + MCP hybrid workflow | 2026 index *(verify exact date in browser)* | `L0`/`L1` |
| 3 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1ysk916/for_those_who_doubted_me_about_using_ai_for/ | `exorific` (*100 Nights in Dino World*): 9.4% CTR & 12,000 peak CCU using AI thumbnails | 2026 index *(verify exact date in browser)* | `L0` |
| 4 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1y5w6yp/i_cant_code_claude_code_wrote_all_66000_lines_of/ | Non-coder built 66,000-line Roblox roguelite in 4 days with Claude Code | 2026 index *(verify exact date in browser)* | `L0` |
| 5 | `r/LLMDevs` | https://www.reddit.com/r/LLMDevs/comments/1vnlihu/i_built_a_roblox_game_with_claude_code_and/ | Tree-sitter AST MCP saved 2.1M tokens (~93%) on 164k-token Roblox codebase | 2026 index *(verify exact date in browser)* | `L0` |
| 6 | `r/ClaudeAI` | https://www.reddit.com/r/ClaudeAI/comments/1xa6z2w/i_built_a_roblox_game_with_claude_code/ | *Haunted Haul*: DataStore session locking fix, small-screen UI overlap, multi-agent playtesters | 2026 index *(verify exact date in browser)* | `L0`/`L1` |
| 7 | `r/playmygame` | https://www.reddit.com/r/playmygame/comments/1y4n6x4/sunny_farm_a_small_cozy_roblox_farm_where_you_run/ | *Sunny Farm* built with Claude; ~20 initial visits; Robux monetization & early UI friction | Late Nov 2026 | `L0` |
| 8 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1yhskhp/a_calm_roblox_farm_game_built_almost_entirely_by/ | *Sunny Farm* telemetry: 7/15 failed tutorial step 1; 4 bounced in 25s; automated pipeline | Late Nov 2026 | `L0` |
| 9 | `r/vibecoding` | https://www.reddit.com/r/vibecoding/comments/1wuq3di/built_shipped_a_roblox_game_in_19_hours_is_it_ai/ | Built & shipped Roblox game in 19 hours with AI — "is it slop?" debate | 2026 index *(verify exact date in browser)* | `L0` |
| 10 | `r/RobloxDevelopers` | https://www.reddit.com/r/RobloxDevelopers/comments/1ycq6xj/my_aibuilt_roblox_game_has_90_min_avg_playtime/ | Follow-up: 90+ min avg playtime yet stuck at 2–3 CCU; 51k ad impressions -> 0 new users | 2026 index *(verify exact date in browser)* | `L0` |
| 11 | `r/vibecoding` | https://www.reddit.com/r/vibecoding/comments/1v2172b/i_vibecoded_a_roblox_party_game_in_3_days_with/ | Vibecoded 3-minigame Roblox party game in 3 days using GPT-5.6 + MCP; mobile UI & post-launch walls | 2026 index *(verify exact date in browser)* | `L0` |
| 12 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1slld76/clicker_game_me_and_claude_ai_made_in_a_week/ | 1-week Claude clicker; worked via explicit pseudo-code/UI-to-data spec discipline | 2025–2026 index | `L0`/`L1` |
| 13 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1ytfh5r/shipped_a_roblox_socialdeduction_horror_game/ | Shipped AI-assisted Roblox social-deduction horror game; onboarding & cold-audience friction | Late Dec 2026 | `L0` |
| 14 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1xivmfa/anyone_here_building_roblox_games_with_an_mcp/ | Community MCP + Rojo workflows; warning on client-side logic dumps & API hallucinations | 2026 index | `L1` |
| 15 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1uwdo1m/how_good_is_vibe_coding_for_building_a_roblox_game/ | Why Roblox vibe coding is harder than web apps; Luau, UI, & animation blind spots | 2026 index | `L1` |
| 16 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1m7cbb0/my_personal_experience_with_using_ai_for_roblox/ | Subtle Luau timing bugs (recoil before bullet fire) & Studio Output monitoring gap | 2025–2026 index | `L1` |
| 17 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1ifjpsc/developing_roblox_games_with_ai_in_cursor/ | Cursor + Rojo workflow & client-server replication/RemoteEvent limitations | 2025 index | `L1` |
| 18 | `r/RobloxDevelopers` | https://www.reddit.com/r/RobloxDevelopers/comments/1yfopcc/i_built_a_free_open_mcp_server_studio_plugin_that/ | Open-source MCP server + Studio plugin for live DataModel/playtest control | 2026 index | `L1` |
| 19 | `r/ROBLOXStudio` | https://www.reddit.com/r/ROBLOXStudio/comments/1y8ktrb/stop_using_ai_thumbnails_even_if_your_coding_is_ai/ | Strong consensus: AI coding is fine, AI thumbnails signal laziness & "lie" about gameplay | 2026 index | `L1` |
| 20 | `r/RobloxAiDevelopers` | https://www.reddit.com/r/RobloxAiDevelopers/comments/1yrvgzt/two_adult_roblox_players_told_me_aimade/ | *Pet Farm Tycoon* dev: two adult players confirmed AI thumbnails trigger instant click-away | 2026 index | `L1` |
| 21 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1wjm00u/my_game_gets_called_ai_slop_before_anyone_plays/ | Front-end drop-off paradox: ~63% D1 & >35% D7 retention still rejected pre-play over AI look | 2026 index | `L0`/`L1` |
| 22 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1x5h87z/opinion_your_game_does_not_have_to_look_like_ai/ | "The Blob Effect" telltale & fixing AI aesthetics via granular "Lego" manual composition | 2026 index | `L1` |
| 23 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1xb4i6h/ai_slop_thumbnails/ | Cliché AI thumbnail traits (Cinzel font, low contrast, over-rendered mismatch) | 2026 index | `L1` |
| 24 | `r/roblox` | https://www.reddit.com/r/roblox/comments/1m150mz/ai_roblox_thumbnails_are_so_dumb_im_glad_people/ | Mainstream player backlash against AI thumbnails & red-exclamation hype markers | 2025 index | `L1` |
| 25 | `r/roblox` | https://www.reddit.com/r/roblox/comments/1xk6yqg/do_you_guys_think_that_vibe_coding_ruined_roblox/ | Player debate over wave of uniform simulator "vibe-coded slop" flooding Roblox | 2026 index | `L1` |
| 26 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1vw81zo/is_2m_visible_triangles_actually_too_much_for/ | Mobile thermal throttling; draw calls, overdraw, and GPU instancing > raw tri counts | 2026 index | `L1` |
| 27 | `r/ROBLOXStudio` | https://www.reddit.com/r/ROBLOXStudio/comments/1xg5wgm/how_would_you_fix_this_mobile_ui/ | Mobile UI clutter, `TouchEnabled` dynamic scaling, collapsible menus, joystick clearance | 2026 index | `L1` |
| 28 | `r/TopologyAI` | https://www.reddit.com/r/TopologyAI/comments/1ym2pil/i_compared_the_latest_lowpoly_3d_generators_which/ | Meshy (82–86% quads) vs Tripo (>4,300 open edges on hard-surface sawmill) topology test | 2026 index | `L1` |
| 29 | `r/TopologyAI` | https://www.reddit.com/r/TopologyAI/comments/1vmmuk1/ai_retopology_is_getting_insane_i_compared_3/ | Poly benchmarks: Rodin (~35k faces) vs Tripo (~46k) vs Hunyuan (~66k bloated geometry) | 2026 index | `L1` |
| 30 | `r/generativeAI` | https://www.reddit.com/r/generativeAI/comments/1ucippr/meshy_vs_tripo_vs_rodin_in_2026_where_each_text/ | 2026 workflow verdicts: Meshy (balanced), Tripo (speed/blockout), Rodin (hero assets/rerolls) | 2026 | `L1` |
| 31 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1kxgppp/is_anyone_using_cube_3d_in_their_roblox_games/ | Native Roblox Cube 3D adoption & parametric `CubePart` workflow discussion | 2025–2026 index | `L1` |
| 32 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1ysl6x6/we_ran_a_dsp_audit_on_53_ai_game_audio_exports/ | DSP audit of 53 AI audio exports: ElevenLabs wins SFX/ambience; Suno wins BGM | 2026 index | `L0`/`L1` |
| 33 | `r/ClaudeCode` | https://www.reddit.com/r/ClaudeCode/comments/1qzkwav/i_spent_the_last_month_rotating_between_windsurf/ | Windsurf vs Cursor vs Claude Code real-world comparison (Flows vs Composer vs Architecture) | 2025–2026 index | `L1` |
| 34 | `r/aigamedev` | https://www.reddit.com/r/aigamedev/comments/1xc252o/i_read_the_license_terms_of_30_ai_gamedev_tools/ | License audit of 30 AI tools: free tiers of Tripo, Suno, ElevenLabs, etc. ban commercial use | 2026 index | `L0`/`L1` |
| 35 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1sakqj4/i_tracked_retention_on_my_roblox_game_for_3/ | 30s drop-off cut 45%→18%; D1 6%→15% (5→3 tutorial steps); mobile 40% shorter yet pays more | 2025–2026 index | `L0`/`L1` |
| 36 | `r/RobloxDevelopers` | https://www.reddit.com/r/RobloxDevelopers/comments/1y3o7c8/whats_good_day_1_retention_doing_16_a_day_ads_for/ | $16/day ad benchmark; <3–5% D1 = "lighting Robux on fire" | 2026 index | `L1` |
| 37 | `r/robloxgamedev` | https://www.reddit.com/r/robloxgamedev/comments/1udproi/how_much_do_you_devex/ | DevEx cash-out schedules, $0.0038/Robux conversion, net payout splits | 2025–2026 index | `L1` |
| 38 | `r/ROBLOXBans` | https://www.reddit.com/r/ROBLOXBans/comments/1xc9xjc/permanently_banned_after_roblox_studios_ai/ | Permanent ban triggered by Roblox Studio AI auto-uploading source/statue assets (corroborated by `1xq5evk`, `1xop59o`, `1yobq4s`) | 2026 index | `L1` |

*(Additional corroborated threads referenced in synthesis: `r/ROBLOXStudio/1xq5evk`, `r/RobloxDevelopers/1xop59o`, `r/ROBLOXBans/1yobq4s`, `r/ROBLOXBans/1mrlm6d`, `r/robloxgamedev/1lpn29k`, `r/robloxgamedev/1lx23lb`, `r/robloxgamedev/1t7lku6`, `r/robloxgamedev/1lu296f`, `r/robloxgamedev/1tl6sho`, `r/robloxgamedev/1wv6okv`, `r/robloxgamedev/1ypifjs`, `r/aigamedev/1ylkipp`, `r/vibecoding/1s370zp`, `r/roblox/1n2kzmm`, `r/godot/1x5xzug`, `r/aigamedev/1x0rbsu`.)*

---

### B. Top 3 High-Value Reddit Thread URLs Recommended for Live Browser Inspection (Step 3)

1. **`https://www.reddit.com/r/robloxgamedev/comments/1yegta2/discussion_wiring_ai_coding_agents_into_roblox/`**
   - **Why Inspect Live:** Ground-zero engineering thread on connecting Claude Code / Cursor / MCP / Rojo to Roblox Studio. Live inspection will capture exact architecture diagrams/snippets, specific MCP plugin benchmarks, multi-agent file-collision workarounds, and uncensored senior-dev critiques in the comment tree.
2. **`https://www.reddit.com/r/aigamedev/comments/1ypkbnt/claude_max_connects_to_roblox_studio_through_mcp/`**
   - **Why Inspect Live:** Highest-scale concrete production postmortem uncovered (~170,000 lines of Luau, 6.7B tokens / 21M output tokens over 1 month). Live inspection will verify exact posting date, exact prompt/caching/Rojo+MCP config, real bugs encountered, and whether the shipped experience generated visits/DevEx revenue.
3. **`https://www.reddit.com/r/robloxgamedev/comments/1ysk916/for_those_who_doubted_me_about_using_ai_for/`**
   - **Why Inspect Live:** The single sharpest empirical flashpoint on the "AI Slop vs. Commercial Reality" divide (*100 Nights in Dino World* hitting 9.4% CTR and 12,000 peak CCU with AI thumbnails). Live inspection will reveal the exact thumbnail A/B numbers, like/dislike ratio, player/dev backlash comments, and exact audience demographics.

*(Optional High-Impact Runner-Ups for Step 3 if browser budget allows: `https://www.reddit.com/r/ROBLOXBans/comments/1xc9xjc/permanently_banned_after_roblox_studios_ai/` for the Studio AI ban screenshot/appeal blueprint, and `https://www.reddit.com/r/robloxgamedev/comments/1sakqj4/i_tracked_retention_on_my_roblox_game_for_3/` for the complete 3-month retention/funnel chart.)*
