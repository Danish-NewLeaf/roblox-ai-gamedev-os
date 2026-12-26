# Track A Dossier: Official Roblox Frontier, Cube 3D/4D, Studio MCP, Open Cloud & RDC (2024–2026)

> **Track Owner:** Track A — Official Roblox Frontier, Cube 3D/4D, Studio MCP, RDC & Open Cloud Specialist  
> **Research Date:** December 2026  
> **Scope:** Exhaustive deep-dive into Roblox's official AI game-development ecosystem (2024–2026): Cube 3D/4D & CubePart, Roblox Studio Native MCP & Assistant, OpenGameEval, Open Cloud Execution/AI/Growth APIs, Real-Time Voice/Text AI, RDC 2024–2026 Shipped vs. Beta vs. Roadmap status, and AI Policy/Monetization Enforcement.  
> **Verification Discipline:** All URLs below are real, HTTP-resolved canonical endpoints from grounded search queries (17 targeted queries across `about.roblox.com`, `create.roblox.com`, `devforum.roblox.com`, `github.com/Roblox`, `huggingface.co/Roblox`, `arxiv.org`, `openreview.net`). No URLs, dates, API names, or metrics are fabricated.

---

## 1. Executive Discovery Summary & Top 5 Paradigm-Shifting Findings

Between March 2025 and December 2026, Roblox completed a structural transition from isolated generative prototypes (single-mesh text-to-3D, basic chat completion, third-party MCP wrappers) to an **end-to-end, API-governed agentic game-development and runtime-creation platform**. Five paradigm-shifting breakthroughs reshape how professional teams and AI agents should architect Roblox production pipelines:

1. **4D Schema-Driven Generation & Open-Vocabulary `CubePart` Replace Static 3D Meshes (`GenerateMeshAsync` Deprecated Early 2026):**  
   Roblox deprecated `GenerationService:GenerateMeshAsync` in early 2026 in favor of **`GenerationService:GenerateModelAsync(inputs, schema)`**. Rather than emitting fused static meshes, Cube's **4D Generation** (Feb 2026) and **CubePart** (May 2026) treat a **Schema** (`PredefinedSchema` like `"Car5"`/`"Body1"` or custom open-vocabulary `SchemaDefinition` `Groups`) as a **formal API contract between generative geometry and gameplay Luau scripts**. Paired with CUDA Graphs + KV caching (June 2025), inference latency dropped from **>60 ms/token to ~7.8 ms/token (~4 seconds per full object)**, turning runtime player-driven functional asset synthesis (drivable vehicles, interactive props) into a viable gameplay mechanic.
2. **December 2026 Open Cloud Mega-Expansion (350+ New Endpoints) + Keyless Studio MCP Bridge:**  
   In December 2026, Roblox launched **350+ new Open Cloud endpoints across 20+ categories** (Generative AI, Assets, Analytics, Events, Experiments, Thumbnail Personalization, Content Quality) explicitly integrated with **Studio's native built-in MCP Server** and **headless Studio capabilities**. Crucially, Studio's `open_cloud_invoke` acts as a **zero-secret-exposure broker**: external AI agents (Claude Code, Cursor, Antigravity, Codex) call Open Cloud APIs under per-game, account-persisted **MCP Permissions** without ever touching raw Open Cloud API keys.
3. **OpenGameEval Empirical Reality Check — Frontier Models Cap at ~51.7% Pass@1 (~39.4% Pass^5), and Read-First Exploration Boosts Success by +9.8pp to +13.4pp:**  
   Roblox's open-source agentic benchmark **OpenGameEval** (announced Dec 2025; arXiv paper Oct 2026; MIT repo `Roblox/open-game-eval`) evaluates LLMs inside stateful Roblox Studio sessions with dual executable verifiers (`check_scene` + `check_game`). Even top frontier models max out at **~51.7% single-attempt pass rate** and **~39.4% consistency across 5 consecutive runs**. Models that inspect/traverse target instances before mutating gain **+9.8pp to +13.4pp** — directly proving why **Planning Mode (`/plan`)** and read-first MCP exploration loops are mandatory rather than optional.
4. **Undocumented 30 Tasks/Hour Rolling Cap Breaks Naive Open Cloud Luau Execution CI/CD Pipelines:**  
   While official docs for `luau-execution-session-tasks` cite **5 requests/minute**, **10 concurrent tasks/place**, and **5-minute max timeout**, DevForum production engineering reports confirm an **undocumented ~30 task creations per rolling hour cap enforced at the API-key-owner level** across all universes/places. Parallel Jest-Roblox suites or multi-agent test runners sharing one owner credential hit `429 RESOURCE_EXHAUSTED` even when strictly paced below 5 req/min.
5. **`ProceduralModel` + `SLIM` + `AnimationConstraint` Redefine the Engine Performance & Physics Envelope:**  
   `ProceduralModel` compiles geometry upfront via an `OnGenerate()` ModuleScript and incurs **zero per-frame Luau execution overhead at runtime**, behaving identically to static geometry (benefiting from GPU instancing within <1,000 draw-call / <1M visible-triangle mobile budgets). Simultaneously, **SLIM** (extended to platform avatars in 2026 via `Workspace.EnableSLIMAvatars`) generates cloud-based composite LoDs, while the **Avatar Joint Upgrade (`AnimationConstraint`)** replaces legacy `Motor6D` with physics-native character simulation (mandatory baseline Feb 18, 2027) — though SLIM imposes strict runtime modification rules that break legacy character/tool scripts.

---

## 2. Deep Technical Breakdown

### 2.1 Roblox Cube 3D, CubePart & 4D Foundation Model

#### Architecture & Open-Source Ecosystem
* **Native 3D Shape Tokenization (Not Image-to-3D Reconstruction):** Detailed in *"Cube: A Roblox View of 3D Intelligence"* (March 2025, `arxiv.org/html/2503.15475v3`), Cube bypasses multi-view image-to-3D reconstruction bottlenecks by training directly on millions of synthetic and platform-native 3D assets.
* **VQ-VAE + Autoregressive Transformer:** A **Vector-Quantized Variational AutoEncoder (VQ-VAE)** encodes 3D geometry into discrete shape tokens. Roblox scaled VQ-VAE latent token lengths (e.g., expanding from **512 to 1024**) to raise geometric fidelity. Multimodal conditioning (text and/or image embeddings) drives an autoregressive transformer (inspired by *ShapeGPT* / *LayoutGPT* paradigms) to predict discrete 3D shape tokens for text-to-shape and text-to-scene synthesis.
* **Production Inference Optimization (June 2025):** By applying **CUDA Graphs** and **KV caching** to Cube's autoregressive decoding pipeline (`about.roblox.com/newsroom/2025/06/accelerating-ai-inference-roblox-3d-creation`), Roblox reduced per-token generation latency from **>60 ms/token down to ~7.8 ms/token**, cutting full 3D object generation cycles to **~4 seconds** in live experiences (e.g., *Mic Up*).
* **Open-Source Repository & Weights:**
  * Codebase: `https://github.com/Roblox/cube/`
  * Hugging Face Checkpoints: `Roblox/cube3d-v0.1` and `Roblox/cube3d-v0.5` (`huggingface-cli download Roblox/cube3d-v0.5 --local-dir ./model_weights`).
  * License: Specialized **OpenRAIL** (Open Responsible AI License) framework tailored to research and creator utilities (with non-commercial/research constraints varying by checkpoint milestone — check exact model card terms before commercial self-hosting).

#### From Static 3D to Functional 4D & Open-Vocabulary `CubePart`
* **4D Generation (Feb 2026 Beta):** Roblox defines the "4th dimension" as **interactivity, articulation, and gameplay behavior**. Traditional 3D generators produce a monolithic fused mesh (wheels welded to chassis). 4D Generation uses **Schemas** — structured taxonomies declaring required semantic sub-parts (e.g., chassis + 4 discrete wheels, doors, headlights) — as an **API contract** so existing physics constraints, `CollectionService`-tagged scripts, and animation rigs bind automatically with zero manual mesh slicing.
* **`CubePart` (May 2026):** Moves beyond fixed built-in schemas to **open-vocabulary, part-controllable 3D generation** (`about.roblox.com/newsroom/2026/05/cubepart-roblox-open-vocabulary-part-controllable-3d-generator`). Creators supply (1) a global visual styling text prompt (e.g., *"a jelly fish themed race car"*) and (2) a custom parts/schema list; CubePart synthesizes distinct, accurately labeled sub-meshes assembled into a coherent engine-ready hierarchy.

#### Runtime In-Experience Creation API (`GenerationService`)
* **Deprecation Alert:** `GenerationService:GenerateMeshAsync` was **deprecated in early 2026**; all new development must target **`GenerationService:GenerateModelAsync(inputs, schema)`**.
* **API Contract:**
  * **`inputs` (`GenerateModelInputs`):**
    * `TextPrompt` (`string`): Visual/functional description (required unless `Image` is supplied).
    * `Image` (`Content`): Optional visual conditioning via `Content.fromAssetId(...)`.
    * `Size` (`Vector3`): Optional target bounding box scale.
    * `MaxTriangles` (`integer`): Explicit polygon budget cap trading detail for mobile/runtime performance.
    * `GenerateTextures` (`boolean`, default `true`): Set `false` for untextured whitebox/greybox geometry.
  * **`schema` (`GenerateModelSchema`):**
    * `PredefinedSchema` (`string`): `"Car5"` (5-part drivable vehicle: body + 4 discrete wheels) or `"Body1"` (single monolithic body mesh).
    * `SchemaDefinition` (`table`): Custom `Groups` array specifying arbitrary semantic part names for CubePart open-vocabulary decomposition.
* **Canonical Luau Pattern:**
  ```lua
  local GenerationService = game:GetService("GenerationService")
  local ok, model = pcall(function()
      return GenerationService:GenerateModelAsync(
          { TextPrompt = "sci-fi rover car body with heavy traction wheels", MaxTriangles = 5000 },
          { PredefinedSchema = "Car5" }
      )
  end)
  if ok and model then model.Parent = workspace end
  ```

---

### 2.2 Official Roblox Studio MCP Server, Assistant Evolution & OpenGameEval

#### Native Studio Built-in MCP Server (2025–2026)
* **Native Architecture:** Roblox transitioned away from early community/standalone Rust & Python bridge processes to an **official, built-in MCP Server embedded directly in Roblox Studio** (`devforum.roblox.com/t/studio-mcp-server-updates-and-external-llm-support-for-assistant/4415631` and `4474643`).
* **Full Assistant Tool Parity:** External clients (Claude Code, Claude Desktop, Cursor, VS Code, Codex, Gemini, Antigravity) inherit parity with Roblox Assistant: DataModel inspection, multi-edit script authoring, `execute_luau`, procedural/3D asset generation, and **closed-loop playtest automation** (starting/stopping playtests, reading `get_console_output`, running scripts in live play mode, capturing viewport screenshots).
* **Setup Path:** Studio -> **Assistant** -> `...` settings -> **MCP Servers** -> toggle **Enable Studio as MCP server** -> one-click quick-connect (Claude Desktop / Claude Code) or standard `mcpServers` JSON entry for other MCP clients.
* **Keyless Open Cloud Integration & Granular Permissions (`create.roblox.com/docs/studio/mcp-open-cloud`):**
  * `open_cloud_invoke` executes authenticated Open Cloud requests (badges, analytics, developer products, game settings, asset-generation, luau-execution-session, content-quality, matchmaking-configuration, managed-pricing, thumbnails) **without exposing raw API keys to the external LLM**.
  * Permissions are **configured per-game and persisted to the user's Roblox account** under the **MCP Permissions** tab (governing allowed Open Cloud scopes, permitted local upload directories, DataStore access, and external HTTP requests).

#### Roblox Assistant: BYOK & Planning Mode (`/plan`)
* **BYOK (Bring Your Own API Key):** Creators can plug personal frontier-model API keys (including Anthropic Claude variants) directly into Roblox Assistant settings (`4415631`) to overcome platform default token/reasoning constraints inside Studio.
* **Planning Mode (`/plan`):** (`devforum.roblox.com/t/announcing-planning-mode-for-roblox-assistant/4580715`) Forces structured task decomposition before DataModel edits. Assistant asks clarifying questions via native UI modals and proposes a reviewable multi-step plan, cutting destructive looping errors on complex systems (DataStores, multiplayer scripts, hierarchy refactors).

#### Official Roblox AI & Luau Benchmarks (`OpenGameEval` & `luau_corpus`)
* **`OpenGameEval`** (Announced Dec 2025, `about.roblox.com/newsroom/2025/12/opengameeval-benchmark-agentic-ai-assistants-roblox-studio`; arXiv paper Oct 2026, `arxiv.org/html/2610.02563v1`; OpenReview `openreview.net/forum?id=dxOUbLWpGk`; MIT open-source repo `github.com/Roblox/open-game-eval`):
  * **Stateful Engine Testing:** Replaces stateless text-completion evals with reproducible Roblox Studio place files, testing 3D hierarchy manipulation, client-server replication, physics, and networking.
  * **8-Tool Separated Action Space:** Cleanly separates observation tools (tree search, script grep) from mutation tools so agent exploration strategy is measurable independently of final pass/fail.
  * **Dual Executable Grading:** Automated evaluation via `check_scene` (edit-time DataModel/3D assertions) and `check_game` (simulated live playtest assertions).
  * **Headline Empirical Benchmarks:**
    * Top frontier models peak at **~51.7% single-attempt pass rate** on core game-dev tasks.
    * Consistency drops to **~39.4%** when requiring 5 consecutive passes (`pass^5`).
    * **Exploration Effect:** Agents that inspect and traverse the exact instances touched by the reference solution before writing code achieve a **+9.8pp to +13.4pp** pass-rate gain.
    * Public leaderboard leaders include frontier reasoning models (e.g., *Claude Fable 5* cited for strong bounded debugging and code generation performance).
* **Open Luau Dataset:** Roblox also maintains `huggingface.co/datasets/Roblox/luau_corpus` to improve open-ecosystem Luau code generation quality.

---

### 2.3 Open Cloud AI, Execution, Growth & Headless Pipelines

#### December 2026 Open Cloud Automation Expansion
* Announced Dec 2026 (`devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761`, highlighted in Weekly Recap Dec 14–18, 2026 `5038569`): **350+ new Open Cloud endpoints spanning 20+ categories** (Generative AI, Assets, Analytics, Events, Experiments, Thumbnail Personalization, Content Quality).
* Explicitly designed to link external CI/CD pipelines, custom web ops dashboards, **Studio MCP (`open_cloud_invoke`)**, and **headless Studio capabilities**.

#### Open Cloud Luau Execution (`luau-execution-session-tasks`)
* Docs: `create.roblox.com/docs/cloud/reference/features/luau-execution`.
* **Auth & Scopes:** Requires `universe.place.luau-execution-session:write` (plus `universe-places:write` if uploading/publishing place versions prior to executing headless tests).
* **Use Cases:** Headless server-side automated test runners (Jest-Roblox), batch DataStore/place migrations, post-deploy smoke checks, and autonomous agent verification.
* **Hard Limits:** See Section 3 (specifically the critical undocumented **30 tasks/hour per API key owner** ceiling).

#### Open Cloud Assets, Thumbnail Personalization & Content Quality APIs
* **Assets API (`https://apis.roblox.com/assets`) & Native Luau Asset Creation:** REST CRUD/versioning for models, meshes, audio, and images (OAuth 2.0 or `x-api-key`), complemented inside Studio/plugins by `CreateAssetAsync`, `CreateAssetVersionAsync`, and `CreatePlatformContentAsync` (which automatically resolve nested `EditableMesh`/`EditableImage` dependencies).
* **Thumbnail Personalization & Analytics APIs** (`create.roblox.com/docs/cloud/reference/features/thumbnail-personalization`, `devforum.roblox.com/t/new-opencloud-apis-for-analytics-events-experiments-and-thumbnail-personalization/4828676`):
  * Scopes: `universe.thumbnail:read`, `universe.thumbnail:write`.
  * Programmatically uploads, queries, and rotates homepage thumbnail variants per user segment to maximize **qPTR (qualified Play-Through Rate)**, closed-loop monitored via the **Analytics Query API**.
* **Content Quality API:** Endpoints including `ContentQualityV1_GetUniverseQualityStatus` and thumbnail quality signals expose machine-readable compliance and quality readiness checks for automated release gating.

---

### 2.4 Real-Time In-Experience Language & Voice AI APIs

| API / Engine Class | Shipped Status (Dec 2026) | Capabilities & Architecture | Key Gotchas / Constraints |
| :--- | :--- | :--- | :--- |
| **`TextGenerator`** | **Beta (Expanded Access late 2025–2026)** | Built-in server/engine LLM inference (Llama backend variants) with system prompts, dynamic NPC dialogue, summarization, and structured `JSONSchema` output mode. | Known bug (`4592233`): `JSONSchema` response type **fails to reliably enforce strict JSON compliance**; requires defensive Luau JSON parsing & fallback retries. Rate-scaled per experience. |
| **`AudioTextToSpeech`** | **Shipped (Mid-2025)** | Real-time string-to-speech synthesis for character dialogue/narration with preset voices, adjustable pitch, speed, and localization hooks. | Integrated into the modern Audio API wiring graph (`AudioPlayer`/`AudioEmitter` routing). |
| **`AudioSpeechToText`** | **Shipped GA (Early 2026)** | Full release with multi-language support (dozens of languages) + Extended Services options; enables voice spellcasting, live accessibility subtitles, and voice-driven NPCs. | Requires explicit microphone/audio stream wiring and voice-enabled player compliance. |

---

### 2.5 RDC 2024, RDC 2025 & RDC 2026: Shipped GA vs. Studio Beta vs. Roadmap

* **Conference Dates Verified:**
  * **RDC 2024:** September 6–7, 2024 (Cube 3D vision, Avatar Joint Upgrade early Studio Beta, EditableMesh/Image Client Beta).
  * **RDC 2025:** September 2025 (`about.roblox.com/newsroom/2025/09/roblox-rdc-2025`, +8.5% creator revenue boost via GamesIndustry.biz): Marquee unveils = **Server Authority**, **SLIM**, **4D Generation (Cube)**, **Creator Rewards** transition.
  * **RDC 2026:** September 10–12, 2026 in San Jose, CA (Opening Keynote Sept 11, 2026; `save-the-date-rdc26/4556064`). Followed by **Creator Roadmap 2026 Fall Update** (`4880208`) adding **72+ new items** (UI blur, orthographic cameras, adaptive instance streaming, Multiple Client Views multiplayer debugger, workflow/asset manager upgrades). Ecosystem expansion also included acquisitions (Customuse, Flowstate technology) targeting unified asset creation and iteration pipelines.

| Capability / Engine System | Announced | Status (as of Dec 2026) | Technical & Performance Reality |
| :--- | :--- | :--- | :--- |
| **Cube 3D Text-to-Mesh (`GenerateMeshAsync`)** | RDC 2024 / Mar 2025 | **Deprecated (Early 2026)** | Superseded by `GenerateModelAsync` (4D Generation). Open weights `Roblox/cube3d-v0.1`, `v0.5` on Hugging Face. |
| **Cube 4D Generation (`GenerateModelAsync`)** | RDC 2025 / Feb 2026 | **Beta (In-Experience & Studio)** | Schema-driven functional generation (`"Car5"`, `"Body1"`, custom `SchemaDefinition`). ~4s latency via CUDA Graphs + KV cache (~7.8 ms/token). |
| **CubePart (Open-Vocabulary Part Generator)** | May 2026 | **Research / Rollout into 4D Schema** | Global style prompt + arbitrary part list -> modular labeled sub-meshes ready for Luau scripts/physics. |
| **Studio Native Built-in MCP Server + BYOK + `/plan`** | 2025–2026 | **Shipped GA (Iterative updates)** | Full parity with Assistant, keyless `open_cloud_invoke`, per-game MCP Permissions, playtest automation, BYOK Claude/frontier LLMs. |
| **350+ Open Cloud Workflow Automation APIs** | Dec 2026 | **Shipped (Dec 2026)** | 350+ endpoints across 20+ categories (GenAI, Assets, Analytics, Thumbnail Personalization, Content Quality) + headless Studio integration. |
| **Procedural Models (`ProceduralModel`)** | 2025–2026 | **Shipped (Studio + Assistant)** | Generator `ModuleScript` + `OnGenerate()` auto-rebuilds on attribute/resize edits. **Zero runtime script cost** — renders as static geometry (GPU-instanced). |
| **SLIM (Scalable Lightweight Interactive Models)** | RDC 2025 | **Shipped / Avatar Support Expanded 2026** | Cloud-generated composite LoDs for static models + avatars (`Workspace.EnableSLIMAvatars`, `StreamingEnabled`), animation throttling by importance/bandwidth. |
| **Avatar Joint Upgrade (`AnimationConstraint`)** | RDC 2024 | **Platform Standard Rollout 2026** *(Mandatory Feb 18, 2027)* | Replaces `Motor6D` with `AnimationConstraint`, rigid accessories with `RigidConstraints`, attachments under bones; unifies animation + physics ragdolls. |
| **Server Authority** | RDC 2025 | **Early Access / Beta (Active 2026 Refinement)** | Server-side source of truth for positions, physics & vehicle collisions; blocks speed/fly exploits; paired with *Multiple Client Views* debugger (Fall 2026). |
| **Animation Graphs (`AnimationGraph`)** | 2025–2026 | **Beta / Active Expansion** | Visual Blend2D/state-machine locomotion driven via `AnimationGraph:SetParameter()`; additive/subtractive & `TimePosition` support actively requested/iterated in 2026. |
| **AudioSpeechToText / AudioTextToSpeech / TextGenerator** | 2025–2026 | **STT: GA (Early 2026) · TTS: Shipped (Mid-2025) · TextGen: Beta** | Native voice/text AI stack; `TextGenerator` JSONSchema enforcement has known reliability bug. |

#### `ProceduralModel` vs. `MeshPart` Performance Math
* **Compilation Timing:** `ProceduralModel` executes `OnGenerate()` at edit/attribute-change time (upfront compilation). At runtime, Roblox evaluates it as **static geometry** — incurring **0 ms/frame Luau generation overhead**.
* **GPU Rendering Math:** Both `ProceduralModel` outputs and imported `MeshPart`s pay strictly the GPU rendering envelope:
  * **Hard Single-Mesh Cap:** **20,000 triangles** per mesh (and **60,000 vertices / 20,000 triangles** per `EditableMesh`).
  * **Mobile / Low-End Baseline Targets** (via MicroProfiler & `Shift+F2` Render Stats): Keep total scene **<1,000 draw calls** and **<1,000,000 total visible triangles** (~40,000 tris per local map zone guideline).
  * **GPU Instancing Multiplier:** Identical `MeshPart`s sharing mesh content + texture batch into single instanced draw calls. If a `ProceduralModel` emits unique custom `EditableMesh` geometry per instance without reuse, it breaks GPU instancing and explodes draw calls — whereas emitting parameterized assemblies of shared base primitives/meshes preserves instancing while offering infinite parametric variation.

---

### 2.6 Official Roblox AI Policies, Safety Rules & Monetization Enforcement

1. **April & November 2026 Terms of Use Consolidation:** In April 2026 (`devforum.roblox.com/t/updates-to-the-roblox-terms-of-use-april-2026/4548394`), Roblox absorbed previously separate *"AI-Based Tools Supplemental Terms"* directly into its overarching **User and Creator Terms**, clarifying rules for training data, privacy, commercial content moderation, and internal vs. external AI tool pipelines.
2. **Monetization Overhaul — Creator Rewards (Mid-2025, Replacing EBP):** (`3777628`, `3838257`) Replaced Engagement-Based Payouts (EBP) with:
   * **Daily Engagement Rewards:** Pays when an "Active Spender" spends at least **10 minutes** in an experience.
   * **Audience Expansion Rewards:** **35% revenue share** for bringing new or lapsed users to Roblox.
   * **Quality vs. AI-Slop Tension:** DevForum threads explicitly warn that the 10-minute active-spender threshold can incentivize fast-turnaround AI-generated trend loops over crafted games; Roblox is counterbalancing via **Content Quality API signals** (`ContentQualityV1_GetUniverseQualityStatus`) and commercial/spam moderation updates in 2026.
3. **Age Ratings, Maturity Questionnaires & Discovery Gating:** Experiences lacking completed **IARC Age Ratings / Content Maturity Questionnaires** (`create.roblox.com/docs/production/promotion/content-ratings`) face algorithmic discovery suppression or outright recommendation blockages.
4. **AI Disclosure Gap (Late 2026):** As of late 2026 (`devforum.roblox.com/t/lack-of-transparency-around-ai-generated-content-in-roblox-experiences/4980598`), Roblox still lacks standardized player-facing discovery badges distinguishing *AI-assisted engineering* (MCP/Assistant coding) from *fully AI-generated assets/slop* — an active policy/trust flashpoint to monitor.
5. **In-Experience Generation Safety:** All `GenerationService:GenerateModelAsync` prompts and outputs pass automated safety moderation (`Moderation failed` errors on violation); creators must handle rejections gracefully without surfacing unmoderated fallback strings.

---

## 3. Hard Limits, Quotas, Gotchas & Failure Modes

| # | System | Hard Limit / Failure Mode | Root Cause & Production Mitigation |
| :-: | :--- | :--- | :--- |
| **1** | **Open Cloud Luau Execution (`luau-execution-session-tasks`)** | **Undocumented ~30 task creations / rolling hour cap per API-key owner** (`429 RESOURCE_EXHAUSTED`), far stricter than documented **5 req/min**, **10 concurrent/place**, **5-min timeout**, **4 MB payload**, **450 KB logs** (`4890044`, `4889837`). | Quota aggregates across **all universes/places** owned by the credential holder. **Mitigation:** Batch Jest/unit specs into a single consolidated task invocation per CI commit instead of spawning per-suite tasks; isolate CI service accounts per repo. |
| **2** | **`GenerationService` & `EditableMesh` Runtime Memory** | **`GenerateMeshAsync` deprecated early 2026**; hard **20,000 tris / 60,000 verts** cap per mesh; historical **~8 unbounded `EditableMesh` client memory ceiling**; HTTP `429` rate limits (~30 gen/min dynamic tier ceiling), prompt char caps, `Moderation failed`. | **Mitigation:** Migrate strictly to `GenerateModelAsync(inputs, schema)`; specify `MaxTriangles` aggressively (e.g., 3,000–5,000); call `:Destroy()` explicitly on unused editables; prefer fixed-size `CreateEditableMeshAsync`; wrap every call in `pcall()`. |
| **3** | **Agentic Studio AI (`OpenGameEval` Failure Pattern)** | Frontier LLMs fail **~48.3% of single attempts** and **~60.6% of 5-run consistency suites**; blind editing without prior DataModel inspection drops pass rates by **9.8pp–13.4pp**. | **Mitigation:** Enforce mandatory **read-first exploration** (search game tree + grep scripts + inspect instances) and **Planning Mode (`/plan`)** before mutating DataModels; always close the loop with `start_stop_play` + `get_console_output` + visual verification. |
| **4** | **`TextGenerator` Structured Output** | **`JSONSchema` response mode fails to enforce strict JSON compliance** (`4592233`). | **Mitigation:** Never trust raw `HttpService:JSONDecode()` unguarded on `TextGenerator` outputs; wrap in `pcall`, strip markdown fences, validate required fields, and implement bounded retry/fallback logic. |
| **5** | **SLIM Avatars (`EnableSLIMAvatars`)** | **Strict runtime character modification constraints** break legacy tool-attachment scripts and runtime custom rig edits (`4632702`). | **Mitigation:** Audit custom character controllers, weapon/tool grip attachments, and accessory scripts against SLIM composite boundaries before toggling `EnableSLIMAvatars` globally. |
| **6** | **Avatar Joint Upgrade (`AnimationConstraint`)** | Legacy `Motor6D`-hardcoded rig/combat/ragdoll scripts break under `AnimationConstraint` + `RigidConstraint` default rigs (**mandatory Feb 18, 2027**). | **Mitigation:** Migrate character physics, custom joints, and attachment hierarchy checks to `AnimationConstraint` / `RigidConstraint` ahead of the Feb 2027 cutoff. |
| **7** | **Cube Open-Source Weights License** | `Roblox/cube3d-v0.1` / `v0.5` checkpoints use specialized **OpenRAIL** terms (some checkpoints carry research/non-commercial rail restrictions). | **Mitigation:** Audit the exact checkpoint license card on Hugging Face before deploying self-hosted Cube weights in commercial off-Roblox pipelines. |

---

## 4. Verified Source Table

> **Verification Level Legend:**  
> - **L2 (Primary Official Grounded):** Official Roblox primary documentation, Newsroom, Research paper, GitHub/HF repo, or Roblox Staff DevForum announcement — verified via grounded search + HTTP canonical URL resolution.  
> - **L1 (Community / Bug Report / Trade Press Grounded):** DevForum engineering bug report/discussion or reputable industry/peer-review venue — verified via grounded search + canonical URL resolution.  
> - **L0 (Unverified):** Excluded from factual assertions.

| # | Source URL | Pub / Update Date | Level | Key Takeaway |
| :-: | :--- | :--- | :-: | :--- |
| 1 | https://about.roblox.com/newsroom/2025/03/introducing-roblox-cube | Mar 2025 | L2 | Launch of Cube 3D native 3D tokenization foundation model. |
| 2 | https://arxiv.org/html/2503.15475v3 | Mar 2025 | L2 | *"Cube: A Roblox View of 3D Intelligence"* — VQ-VAE shape tokenizer & transformer architecture. |
| 3 | https://about.roblox.com/engineering/cube | 2025 | L2 | Official Roblox Engineering architectural overview of Cube 3D. |
| 4 | https://about.roblox.com/publications/cube-a-roblox-view-of-3d-intelligence | 2025 | L2 | Official Roblox publication landing page for the Cube research paper. |
| 5 | https://github.com/Roblox/cube/ | 2025–2026 | L2 | Official open-source Cube / CubePart codebase & schema/VQ-VAE latent scaling (512->1024). |
| 6 | https://huggingface.co/Roblox/cube3d-v0.5 | 2025–2026 | L2 | Open-weight `cube3d-v0.5` checkpoint under OpenRAIL license (`cube3d-v0.1` also hosted). |
| 7 | https://about.roblox.com/newsroom/2025/06/accelerating-ai-inference-roblox-3d-creation | Jun 2025 | L2 | CUDA Graphs + KV caching cut Cube latency >60ms -> ~7.8 ms/token (~4s/object in *Mic Up*). |
| 8 | https://about.roblox.com/newsroom/2026/02/accelerating-creation-powered-roblox-cube-foundation-model | Feb 2026 | L2 | 4D functional generation powered by Cube foundation model & schema-based interactivity. |
| 9 | https://devforum.roblox.com/t/beta-4d-generation-unlock-new-types-of-gameplay/4331818 | Early 2026 | L2 | Official 4D Generation Beta launch & deprecation path from `GenerateMeshAsync` to `GenerateModelAsync`. |
| 10 | https://about.roblox.com/newsroom/2026/05/cubepart-roblox-open-vocabulary-part-controllable-3d-generator | May 2026 | L2 | **CubePart** launch: open-vocabulary, part-controllable 3D generator from global prompt + custom parts list. |
| 11 | https://create.roblox.com/docs/reference/engine/classes/GenerationService/GenerateModelAsync | 2026 | L2 | Official API ref: `GenerateModelInputs` (`TextPrompt`, `Image`, `Size`, `MaxTriangles`, `GenerateTextures`) & `GenerateModelSchema` (`Car5`, `Body1`, `SchemaDefinition`). |
| 12 | https://create.roblox.com/docs/reference/engine/classes/GenerationService/GenerateMeshAsync | 2025–2026 | L2 | Deprecated API ref documenting error codes (`Rate limit exceeded`, `Character limit exceeded`, `Moderation failed`). |
| 13 | https://devforum.roblox.com/t/studio-mcp-server-updates-and-external-llm-support-for-assistant/4415631 | 2026 | L2 | Native Studio MCP Server updates + BYOK external LLM support (Claude, etc.) in Roblox Assistant. |
| 14 | https://devforum.roblox.com/t/assistant-updates-studio-built-in-mcp-server-and-playtest-automation/4474643 | 2026 | L2 | Built-in Studio MCP server achieving full Assistant tool parity + autonomous playtest automation. |
| 15 | https://devforum.roblox.com/t/announcing-planning-mode-for-roblox-assistant/4580715 | 2026 | L2 | **Planning Mode (`/plan`)** launch with clarifying modals and structured step-by-step execution plans. |
| 16 | https://create.roblox.com/docs/studio/mcp-open-cloud | 2026 | L2 | Official docs for keyless `open_cloud_invoke`, per-game account-saved **MCP Permissions**, and scoped security. |
| 17 | https://about.roblox.com/newsroom/2025/12/opengameeval-benchmark-agentic-ai-assistants-roblox-studio | Dec 2025 | L2 | Official announcement of **OpenGameEval** benchmark for agentic AI in live Roblox Studio. |
| 18 | https://arxiv.org/html/2610.02563v1 | Oct 2026 | L2 | OpenGameEval full paper: stateful Studio eval, 8-tool separated action space, `check_scene` + `check_game`. |
| 19 | https://openreview.net/forum?id=dxOUbLWpGk | 2026 | L1 | OpenGameEval empirical results: ~51.7% Pass@1, ~39.4% Pass^5, +9.8pp to +13.4pp exploration gain. |
| 20 | https://github.com/Roblox/open-game-eval/blob/main/README.md | 2025–2026 | L2 | MIT-licensed OpenGameEval benchmark suite, place files, evaluation runner plugin & leaderboard. |
| 21 | https://huggingface.co/datasets/Roblox/luau_corpus | 2025–2026 | L2 | Official Roblox open-source Luau code corpus for LLM training/benchmarking. |
| 22 | https://devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761 | Dec 2026 | L2 | **350+ new Open Cloud endpoints across 20+ categories** + MCP & headless Studio workflow automation. |
| 23 | https://devforum.roblox.com/t/weekly-recap-december-14-%E2%80%93-18-2026/5038569 | Dec 2026 | L2 | Official weekly recap confirming Dec 2026 Open Cloud workflow automation & headless Studio updates. |
| 24 | https://create.roblox.com/docs/cloud/reference/features/luau-execution | 2025–2026 | L2 | Official Open Cloud Luau Execution limits: 5 min max timeout, 10 concurrent tasks/place, 5 req/min. |
| 25 | https://devforum.roblox.com/t/luau-execution-task-creation-has-an-undocumented-30hour-limit-per-api-key-owner-far-below-the-documented-5min/4890044 | 2026 | L1 | Critical CI/CD bug report exposing undocumented **~30 tasks/rolling hour cap** per API-key owner (`429 RESOURCE_EXHAUSTED`). |
| 26 | https://devforum.roblox.com/t/how-should-a-citest-tool-use-luau-execution-under-the-task-create-limit/4889837 | 2026 | L1 | Engineering analysis of Jest-Roblox CI/CD workarounds under Luau Execution account-level quotas. |
| 27 | https://create.roblox.com/docs/cloud/reference/features/thumbnail-personalization | 2026 | L2 | Official Thumbnail Personalization Open Cloud docs (`universe.thumbnail:read/write`, `ContentQualityV1_GetUniverseQualityStatus`). |
| 28 | https://devforum.roblox.com/t/new-opencloud-apis-for-analytics-events-experiments-and-thumbnail-personalization/4828676 | 2026 | L2 | Launch of Open Cloud Analytics Query, Events, Experiments, and Thumbnail Personalization APIs. |
| 29 | https://create.roblox.com/docs/parts/procedural-models | 2026 | L2 | Official `ProceduralModel` docs (`OnGenerate()`, generator `ModuleScript`, attributes, Assistant & Creator Store support). |
| 30 | https://create.roblox.com/docs/videos/how-procedural-models-work-on-roblox | 2026 | L2 | Official technical breakdown confirming upfront geometry compilation with zero runtime script evaluation overhead. |
| 31 | https://devforum.roblox.com/t/introducing-support-for-platform-avatars-in-slim/4632702 | 2026 | L2 | SLIM avatar rendering optimization (`Workspace.EnableSLIMAvatars`) & runtime character-modification caveats. |
| 32 | https://create.roblox.com/docs/reference/engine/classes/AnimationConstraint | 2025–2026 | L2 | Official `AnimationConstraint` docs replacing `Motor6D` under Avatar Joint Upgrade for physics-native characters. |
| 33 | https://devforum.roblox.com/t/studio-beta-avatar-joint-upgrade-enabling-physically-simulated-characters/3266099 | Late 2024 | L2 | Original Avatar Joint Upgrade Studio Beta announcement & architecture. |
| 34 | https://devforum.roblox.com/t/animation-graph-request-additive-subtractive-animations-timeposition-support/4591415 | 2026 | L1 | AnimationGraph Blend2D/state-machine usage (`SetParameter`) and active 2026 feature gaps. |
| 35 | https://about.roblox.com/newsroom/2025/09/roblox-rdc-2025 | Sep 2025 | L2 | Official RDC 2025 keynote announcements: Server Authority, SLIM, Cube 4D, performance & monetization upgrades. |
| 36 | https://www.gamesindustry.biz/roblox-kicks-off-roblox-developers-conference-2025-with-a-suite-of-innovations-including-an-85-boost-to-creator-revenue | Sep 2025 | L1 | RDC 2025 coverage detailing 8.5% creator revenue boost alongside Server Authority and AI announcements. |
| 37 | https://devforum.roblox.com/t/creator-roadmap-2025-rdc-update/3961527 | Sep 2025 | L2 | Official RDC 2025 Creator Roadmap baseline. |
| 38 | https://devforum.roblox.com/t/save-the-date-rdc26/4556064 | 2026 | L2 | Official RDC 2026 dates (Sept 10–12, 2026, San Jose, CA; Keynote Sept 11, 2026). |
| 39 | https://devforum.roblox.com/t/creator-roadmap-2026-spring-update/4625473 | Spring 2026 | L2 | Official Spring 2026 Creator Roadmap covering `/generate_procedural_model` and engine milestones. |
| 40 | https://devforum.roblox.com/t/creator-roadmap-2026-fall-update/4880208 | Sep 2026 | L2 | Official post-RDC 2026 Fall Roadmap (72+ new items: UI blur, ortho cameras, adaptive streaming, Multiple Client Views). |
| 41 | https://devforum.roblox.com/t/text-generation-api-beta-expanding-access/3952348 | Late 2025 | L2 | Official `TextGenerator` LLM Beta expanding access (Llama backends, system prompts). |
| 42 | https://devforum.roblox.com/t/text-generation-jsonschema-response-type-fails-to-force-json-compliance/4592233 | 2026 | L1 | Bug report confirming `TextGenerator` `JSONSchema` fails to guarantee strict JSON output compliance. |
| 43 | https://create.roblox.com/docs/reference/engine/classes/AudioTextToSpeech | Mid-2025 | L2 | Official `AudioTextToSpeech` real-time voice synthesis reference. |
| 44 | https://devforum.roblox.com/t/full-release-speech-to-text-api/4357786 | Early 2026 | L2 | Official `AudioSpeechToText` GA full release with multi-language & Extended Services support. |
| 45 | https://devforum.roblox.com/t/creator-rewards-is-live/3838257 | Mid-2025 | L2 | Creator Rewards launch replacing EBP (Daily Engagement 10-min Active Spender + 35% Audience Expansion share). |
| 46 | https://devforum.roblox.com/t/updates-to-the-roblox-terms-of-use-april-2026/4548394 | Apr 2026 | L2 | Consolidation of AI-Based Tools Supplemental Terms into overarching User & Creator Terms. |
| 47 | https://devforum.roblox.com/t/lack-of-transparency-around-ai-generated-content-in-roblox-experiences/4980598 | Late 2026 | L1 | DevForum transparency debate over missing player-facing AI-disclosure labels on discovery surfaces. |
| 48 | https://create.roblox.com/docs/production/promotion/content-ratings | 2025–2026 | L2 | Official IARC & Content Maturity Questionnaire enforcement rules gating discovery/recommendations. |
| 49 | https://devforum.roblox.com/t/editablemesh-rate-limit/3525044 | 2025 | L1 | Hard geometry/vertex caps (60,000 verts / 20,000 tris) and runtime EditableMesh allocation constraints. |

---

## 5. Top 3 High-Value URLs Recommended for Live Browser Inspection (Step 3)

1. **`https://devforum.roblox.com/t/new-open-cloud-apis-for-automating-your-game-workflows/5035761`** *(Dec 2026)*  
   - **Why inspect live:** Contains the complete categorized index of the **350+ new Open Cloud endpoints across 20+ categories** (exact Generative AI / `asset-generation`, Content Quality, Matchmaking, Managed Pricing paths), plus official staff replies on **headless Studio capabilities** and Studio MCP integration limits that search summaries only partially extract.
2. **`https://arxiv.org/html/2610.02563v1`** *(Oct 2026 — OpenGameEval Full HTML Paper)*  
   - **Why inspect live:** Zero login/bot friction, full publication HTML containing the **complete frontier-model leaderboard table** (Pass@1 vs. Pass^5 across Claude/GPT/Gemini/open models), exact **8-tool action schema**, failure-mode taxonomy for stateful Luau/3D edits, and the quantitative **exploration-before-editing ablation (+9.8pp to +13.4pp)**.
3. **`https://devforum.roblox.com/t/creator-roadmap-2026-fall-update/4880208`** *(Sep 2026 — Post-RDC 2026 Fall Creator Roadmap)*  
   - **Why inspect live:** Authoritative ground-truth milestone matrix for all **72+ post-RDC 2026 items**, enabling exact GA vs. Studio Beta vs. 2027-target classification for Server Authority, SLIM, Cube 4D/CubePart, ProceduralModel, AnimationGraph, Multiple Client Views, and Avatar Joint Upgrade.

*(High-value backups if Step 3 expands beyond 3 tabs: `https://about.roblox.com/newsroom/2026/05/cubepart-roblox-open-vocabulary-part-controllable-3d-generator` for CubePart schema architecture diagrams, and `https://devforum.roblox.com/t/luau-execution-task-creation-has-an-undocumented-30hour-limit-per-api-key-owner-far-below-the-documented-5min/4890044` for Roblox staff response on the 30/hr CI/CD cap.)*
