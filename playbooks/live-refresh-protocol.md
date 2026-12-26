---
status: ADOPT
verification: L3-Live-Verified
leverage: High
mobile_risk: None
last_verified: 2026-12-26
replaces: "Static point-in-time documentation, unverified wiki edits"
---

# Playbook: Living Knowledge Base Refresh Protocol

> **Purpose:** A self-contained, repeatable refresh runbook that any AI agent executes—on demand or via weekly Antigravity Scheduled Automation—to keep this repository eternally synchronized with Roblox's weekly engine releases, Open Cloud updates, GitHub toolchain releases, benchmarks, and arXiv research without ever introducing hallucinated URLs or `L0` hype into `ADOPT`.
>
> **Governed By:** [AGENTS.md](../AGENTS.md) · **Updates:** [Tech Radar](../radar/tech-radar.md) · [Sources Matrix](../radar/sources-matrix.md) · [Changelog](../radar/changelog.md) · [Router Skill](../.agents/skills/roblox-ai-gamedev/SKILL.md)

---

## 0. When to Trigger a Living Refresh

- **Weekly Scheduled Run (Optional):** Every Monday morning via Antigravity `/automation` (see [Section 5](#5-optional-weekly-automation-prompt-template)).
- **Event-Driven Run (High Priority):**
  - Before starting a new production Roblox game repository.
  - Around major calendar watch triggers logged in [radar/changelog.md](../radar/changelog.md) (**2027-01-19 / 2027-02-17** Asset Versioning, **2027-02-18** mandatory R15 `AnimationConstraint` cutoff, post-RDC announcements).
  - Whenever `Roblox_Studio:get_best_practices` returns a newer `updated` timestamp than `last_verified` in [kb/01-engine-2026-radar-and-paradigms.md](../kb/01-engine-2026-radar-and-paradigms.md).

---

## Step 0: Live `Roblox_Studio` MCP Ground-Truth Diff (`L3-Live-Verified`)

Before touching web search, pull fresh live truth from the locally attached `Roblox_Studio` MCP (if Studio is open):

1. Call in parallel:
   - `Roblox_Studio:get_best_practices` (all areas)
   - `Roblox_Studio:list_roblox_skills`
   - `Roblox_Studio:get_permissions`
2. Diff against [research/raw/phase0-local-baseline.md](../research/raw/phase0-local-baseline.md) and [kb/01-engine-2026-radar-and-paradigms.md](../kb/01-engine-2026-radar-and-paradigms.md):
   - Did any new engine area appear in `get_best_practices`, or did a `BETA` feature graduate to GA (e.g., `Orthographic` Camera, `SLIM`, `Server Authority`, `ControlState`, `Automated RTBF`)?
   - Did new built-in `rbx-*` skills appear beyond the baseline 17?
   - Did new Open Cloud permission scopes or Studio MCP tools appear beyond the baseline 51 tools?
3. If `blender_blender` is updated, note any newly added headless or baking tools.

---

## Step 1: Parallel 6-Channel Delta Scan

Run focused delta queries filtered strictly to the window **since the last entry date in [radar/changelog.md](../radar/changelog.md)**. Never re-scrape the entire internet from scratch; scan strictly for **changes, bug fixes, deprecations, archival flags, and new empirical benchmarks**:

| Channel | Target Sources / Endpoints | High-Priority Delta Checks |
| :--- | :--- | :--- |
| **1. Roblox Release Notes & Open Cloud Weekly Recaps** | `create.roblox.com/docs/release-notes`, `devforum.roblox.com` (`Weekly Recap`, Open Cloud updates) | New Open Cloud endpoints (especially missing Icon write, Ads Analytics, Creator Rewards payout APIs); changes to the undocumented `~30 tasks/hr` Luau Execution cap (`#4890044`); Asset Versioning rollout milestones (`#4977769`). |
| **2. DevForum `#updates` & `#resources:community-resources`** | `site:devforum.roblox.com` | Status of tracked production bugs: `#5011479` (`UseFixedSimulation` + `AnimationConstraint.Transform`), `#4592233` (`TextGenerator` `JSONSchema`), `#5038555` (Headless Studio MCP Linux / Device Emulator / `video_capture` limit), `#5035614` (`ControlState` SA instance & `ClampMagnitudeToOne` server fix), `#4739840` (`AnimationGraph` `Blend2D` negative-Y fix). |
| **3. GitHub Repos & `open-game-eval` Leaderboard** | `github.com/Roblox/open-game-eval/blob/main/LLM_LEADERBOARD.md` + core OSS repos | Check **`archived` flags**, major releases, and new Pass@1/Pass@5/All@5 leaders on `open-game-eval`. Check releases for `Intelfy-Co/rbx-headless`, `Chrrxs/robloxstudio-mcp`, `Ransomwave/azul`, `rojo-rbx/rojo`, `lune-org/lune`, `1Axen/blink`, `red-blox/zap`, `Ukendio/jecs`, `Roblox/roblox-studio-agent-plugin`, `MaximumADHD/Roblox-Client-Tracker`. |
| **4. Reddit Production Ground Truth** | `r/robloxgamedev`, `r/aigamedev`, `r/ROBLOXStudio`, `r/ROBLOXBans`, `r/LLMDevs` | New moderation/account-ban patterns, real token-cost optimizations, shipped game retention/CTR benchmarks, discovery algorithm shifts, commercial license changes on AI vendors. |
| **5. YouTube Official RDC & Technical Creator Workflows** | Official `Roblox` & `Roblox Creators` channels + high-signal MCP/Blender/VFX creators | New RDC keynote/technical session uploads, Studio MCP + Script Sync / Rojo patterns, Blender / Cascadeur / Figma / VFX breakthroughs. |
| **6. arXiv 3D/4D, World Models, Safety & Game-Agent Papers** | `site:arxiv.org` (`Roblox`, `CubePart`, `Roblox Guard`, `OpenGameEval`, `3D Gaussian Splatting game engine`, `autonomous game testing VLM`) | New Roblox Foundation AI / Safety weights on `huggingface.co/Roblox`, exportable mesh bridges from world models, advances in VLM+Oracle QA or economy ABM. |

> **Platform Boundary Discipline (`AGENTS.md`):** Never attempt to bypass login walls or CAPTCHAs on X, Instagram, or TikTok. If a social trend is relevant, corroborate via public press, DevForum, GitHub, or YouTube and document any indexing boundary transparently in [radar/sources-matrix.md](../radar/sources-matrix.md).

---

## Step 2: Verification & Promotion Gate (`L0`–`L3` Discipline)

Evaluate every candidate delta against the strict four-tier evidence scale defined in [AGENTS.md](../AGENTS.md):

| Level | Criteria | Permitted Tech Radar Rings |
| :---: | :--- | :--- |
| **`L3-Live-Verified`** | Observed directly on local machine via live `Roblox_Studio` or `blender_blender` MCP. | `ADOPT`, `TRIAL`, `ASSESS`, `HOLD` |
| **`L2-Primary-Docs-Code`** | Official Roblox Creator Docs, Staff DevForum post, arXiv paper, or live GitHub code/release. | `ADOPT`, `TRIAL`, `ASSESS`, `HOLD` |
| **`L1-Multi-Source`** | Corroborated independently across >= 2 practitioner threads, postmortems, or audits. | `TRIAL`, `ASSESS`, `HOLD` *(or `ADOPT` only when paired with `L2`/`L3` confirmation)* |
| **`L0-Claimed`** | Single social clip, vendor marketing page, or uncorroborated anecdote. | **`ASSESS` ONLY — NEVER `ADOPT`!** |

### Mandatory Gate Checks
1. **Zero `L0` in `ADOPT`:** Reject any attempt to place a single-source claim or vendor marketing promise into `ADOPT`.
2. **GitHub Archival Check:** Any repo flagged `archived: true` on GitHub MUST immediately move to `HOLD` with its verified active replacement.
3. **API Rate-Card Drift Check:** If external LLM or Cloudflare Workers pricing shifted by `> 15%`, recompute the 50,000 CCU Unit Economics table in [kb/06-runtime-ai-economics-and-safety.md](../kb/06-runtime-ai-economics-and-safety.md) explicitly from published rates.
4. **Calendar Cutoff Check:** Update any passed deadline from *"upcoming"* to *"enforced / active"* across [kb/01-engine-2026-radar-and-paradigms.md](../kb/01-engine-2026-radar-and-paradigms.md) and [playbooks/feb-2027-migration-audit.md](./feb-2027-migration-audit.md).

---

## Step 3: Atomic Vault Updates

Apply all verified deltas cleanly in one cohesive pass—**never silently delete superseded techniques** (preserve institutional memory by moving them to `HOLD` with exact replacements):

1. **[radar/tech-radar.md](../radar/tech-radar.md):** Move promoted/demoted tools across `ADOPT` / `TRIAL` / `ASSESS` / `HOLD` with exact replacement links and updated `last_verified` date.
2. **Affected `kb/01`..`08` & `playbooks/*.md`:** Update changed technical specs, bug statuses, benchmark numbers, and YAML frontmatter (`last_verified`, `status`, `verification`, `replaces`).
3. **[radar/sources-matrix.md](../radar/sources-matrix.md):** Append newly verified canonical URLs (verbatim, never invented!) into the appropriate channel table and update coverage counts.
4. **[radar/changelog.md](../radar/changelog.md):** Prepend a new dated release block (`## [v1.x.y] — YYYY-MM-DD`) listing:
   - Live MCP diffs
   - Radar promotions (`ASSESS`/`TRIAL` -> `ADOPT`)
   - Radar demotions (`-> HOLD` + exact replacements)
   - Resolved vs. remaining engine bugs
   - Next upcoming calendar watch triggers
5. **[.agents/skills/roblox-ai-gamedev/SKILL.md](../.agents/skills/roblox-ai-gamedev/SKILL.md):** Update the Turn-1 Kill-List or Intent Router **ONLY** if a hard cutoff, fatal trap, or pillar file changed—and verify it remains **strictly under 180 lines**!

---

## Step 4: Automated Broken-Link, Frontmatter & `SKILL.md` Line-Count Check

Run this **Windows PowerShell 5.1-safe** integrity gate after every refresh (must exit `0` before closing the refresh):

```powershell
# Verify zero broken relative links, valid YAML headers, and SKILL.md < 180 lines (PowerShell 5.1 Safe)
$ErrorActionPreference = "Stop"
$Root = (Get-Location).Path
$Failures = 0

# 1. SKILL.md strict <180 line budget check
$SkillPath = Join-Path $Root ".agents\skills\roblox-ai-gamedev\SKILL.md"
$SkillLines = (Get-Content -Path $SkillPath).Count
if ($SkillLines -ge 180) {
    Write-Host "[FAIL] SKILL.md has $SkillLines lines (must be strictly < 180)" -ForegroundColor Red
    $Failures++
} else {
    Write-Host "[PASS] SKILL.md line count: $SkillLines / 179 max" -ForegroundColor Green
}

# 2. Check all relative Markdown links across KB, playbooks, radar, root & skill
$MdFiles = Get-ChildItem -Path $Root -Recurse -Filter *.md -File |
    Where-Object { $_.FullName -notmatch "\\research\\raw\\" }

$LinkRegex = '\[[^\]]+\]\(([^)]+)\)'
foreach ($file in $MdFiles) {
    $raw = Get-Content -Path $file.FullName -Raw
    $matches = [regex]::Matches($raw, $LinkRegex)
    foreach ($m in $matches) {
        $target = $m.Groups[1].Value.Trim()
        if ($target -match '^(https?://|mailto:|#|file://)') { continue }
        $cleanTarget = ($target -split '#')[0]
        if ([string]::IsNullOrWhiteSpace($cleanTarget)) { continue }
        $resolved = Join-Path $file.DirectoryName ($cleanTarget -replace '/', '\')
        if (-not (Test-Path -LiteralPath $resolved)) {
            Write-Host "[FAIL] Broken link in $($file.FullName): ($target) -> $resolved" -ForegroundColor Red
            $Failures++
        }
    }
}
if ($Failures -eq 0) {
    Write-Host "[PASS] Zero broken relative Markdown links across $($MdFiles.Count) vault files." -ForegroundColor Green
}

# 3. Verify YAML metadata headers exist on all kb/*.md and playbooks/*.md
$YamlTargets = Get-ChildItem -Path (Join-Path $Root "kb"), (Join-Path $Root "playbooks") -Filter *.md -File -ErrorAction SilentlyContinue
foreach ($yf in $YamlTargets) {
    $head = (Get-Content -Path $yf.FullName -TotalCount 12) -join "`n"
    if ($head -notmatch '(?ms)^---\s*.*status:.*verification:.*last_verified:.*---') {
        Write-Host "[FAIL] Missing required YAML frontmatter keys in $($yf.FullName)" -ForegroundColor Red
        $Failures++
    }
}

# 4. Verify changelog top version header exists
$Changelog = Get-Content -Path (Join-Path $Root "radar\changelog.md") -Raw
if ($Changelog -notmatch '## \[v\d+\.\d+\.\d+\] — \d{4}-\d{2}-\d{2}') {
    Write-Host "[FAIL] radar/changelog.md missing standard dated version header" -ForegroundColor Red
    $Failures++
}

if ($Failures -gt 0) {
    Write-Error "Vault integrity check failed with $Failures error(s)."
    exit 1
}
Write-Host "[ALL VAULT INTEGRITY CHECKS PASSED]" -ForegroundColor Green
exit 0
```

---

## 5. Optional Weekly Automation Prompt Template

To automate this refresh weekly via Antigravity `/automation` (e.g., cron `0 9 * * 1`), use this prompt verbatim:

```text
Execute playbooks/live-refresh-protocol.md in this repository root.
1. Read radar/changelog.md to find the last_verified date and active calendar watch triggers.
2. Run Step 0 (live Roblox_Studio:get_best_practices + list_roblox_skills diff if Studio is active) and Step 1 (parallel 6-channel delta scan since the last changelog date).
3. Apply Step 2 (L0-L3 gate: zero L0 promoted to ADOPT; move archived GitHub repos to HOLD with exact replacements).
4. Execute Step 3 atomic updates across radar/tech-radar.md, affected kb/0x & playbooks/*.md files, radar/sources-matrix.md, and append a dated entry to radar/changelog.md. Keep .agents/skills/roblox-ai-gamedev/SKILL.md strictly <180 lines.
5. Run Step 4 PowerShell 5.1 integrity check (zero broken links, valid YAML headers, SKILL.md <180 lines) and summarize only material deltas.
```
