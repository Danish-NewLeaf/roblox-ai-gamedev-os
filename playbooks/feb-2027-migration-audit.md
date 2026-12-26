---
status: ADOPT
verification: L3-Live-Verified / L2-Primary-Docs-Code
leverage: Critical
mobile_risk: High
last_verified: 2026-12-26
replaces: "R15 Motor6D C0/C1 hacks, bare v1 rbxassetid:// dynamic loads, GenerateMeshAsync, ContextActionService, PlayerAdded round starts, TeleportPartyAsync, Chat:FilterStringForBroadcast, opaque loot boxes, username DataStore keys"
---

# Playbook: Pre-Feb 2027 Engine Migration & Compliance Audit

> **Purpose:** An immediately executable grep-and-refactor runbook protecting every Roblox experience from **February 2027 breaking cutoffs** (`AnimationConstraint` R15 no-opt-out migration and Asset Versioning v1 freeze) as well as active 2026 API deprecations, throttling takedowns, and compliance violations.
>
> **Companion Knowledge Base:** [KB 01 — Engine 2026 Radar & Paradigms](../kb/01-engine-2026-radar-and-paradigms.md) · [KB 03 — Luau Architecture Exoskeleton](../kb/03-luau-architecture-exoskeleton.md) · [KB 05 — Animation, Audio, UI & VFX](../kb/05-animation-audio-ui-vfx-polish.md) · [KB 06 — Runtime AI Economics & Safety](../kb/06-runtime-ai-economics-and-safety.md) · [Tech Radar](../radar/tech-radar.md)

---

## 0. Hard Deadline & Enforcement Calendar

| Audit # | System / API Change | Hard Cutoff / Status | Consequence of Ignoring |
| :---: | :--- | :--- | :--- |
| **1** | **R15 Avatar Joint Upgrade (`Motor6D` -> `AnimationConstraint`)** | **Feb 18, 2027 (NO OPT-OUT)** (`#5011479`) | All engine-spawned R15 avatars lose `Motor6D`; custom aim/look-at/ragdoll/weapon/VR scripts break silently or throw `nil` errors. |
| **2** | **Asset Versioning v1 Freeze (`rbxassetid://` -> `&version=N`)** | **Jan 19 / Feb 17, 2027** (`#4977769`) | Bare `rbxassetid://1234` stays **frozen to version 1 forever**; live asset updates stop propagating unless versioned or queried dynamically. |
| **3** | **`GenerateMeshAsync` -> `GenerateModelAsync`** | **Deprecated Early 2026** (Mar 18, 2026 cutoff, `#4331818`) | Legacy runtime 3D calls fail or miss 4D part schemas. |
| **4** | **`ContextActionService` & `TouchEnabled` -> Input Action System & `PreferredInput`** | **CAS Sunsetting; IAS Full Release Jun 2026** (`#3890979`) | Fragmented touch/gamepad/keyboard UX; broken hybrid touch-laptop detection. |
| **5** | **`PlayerAdded` Round Starts -> `Player.Presence == Connected` + `LoadCharacterAsync()`** | **Active (2026 Pre-Roll Video Ads)** | Mobile F2P players spawn/die or miss tutorials while watching skippable pre-roll ads (`Loading` state). |
| **6** | **`TeleportPartyAsync` -> `Player.PartyId` + `TeleportAsync`** | **Deprecated (`TeleportPartyAsync`)** | Friends split across match servers/teams; deprecated teleport calls fail. |
| **7** | **`Chat:FilterStringForBroadcast` / Unfiltered Text -> `TextService:FilterStringAsync`** | **Active Enforcement (`⏱️⏱️⏱️` Throttle / Ban Risk)** | Unthrottled custom text UIs trigger **1/player/60s Temporary Text Limit** or experience moderation takedowns; offline `fromUserId` throws runtime crashes. |
| **8** | **Paid Random Items (`PolicyService` + 100% Odds) & RTBF DataStore Keys** | **Active Policy / GDPR RTBF Beta** | Regional policy violations (BE/NL/etc.) risk takedown; username/GUID keys require manual GDPR deletion. |

---

## 1. Audit 1 — Feb 18, 2027 Mandatory R15 `AnimationConstraint` Cutoff

- **Scope (`#5011479`, `#4700211`, `#4298561`):** Applies to **all engine-spawned R15 avatars** (`StarterPlayer.AvatarJointUpgrade` opt-out permanently removed Feb 18, 2027). R6 avatars and custom non-avatar `Motor6D` models are untouched.
- **Scan Patterns:**
  - Studio MCP `script_grep` (scoped to `ServerScriptService`, `ReplicatedStorage`, `StarterPlayer`): `Motor6D|\.C0\b|\.C1\b|RigAttachment|CharacterBreakJointsOnDeath|UseFixedSimulation`
  - Local `rg`: `rg -n "Motor6D|\.C0\b|\.C1\b|RigAttachment|BreakJointsOnDeath|UseFixedSimulation" src/`

### Before (Breaks on Feb 18, 2027)
```lua
-- BROKEN ON R15 AFTER FEB 18, 2027: assumes Motor6D exists on R15 Neck & swaps for ragdoll
local head = character:FindFirstChild("Head")
local neck = head and head:FindFirstChild("Neck")
if neck and neck:IsA("Motor6D") then
    neck.C0 = originalC0 * CFrame.Angles(pitch, yaw, 0)
end

-- Legacy ragdoll swap (obsolete)
for _, desc in character:GetDescendants() do
    if desc:IsA("Motor6D") then
        local socket = Instance.new("BallSocketConstraint")
        socket.Attachment0 = desc.Part0 and desc.Part0:FindFirstChild(desc.Name .. "RigAttachment")
        socket.Attachment1 = desc.Part1 and desc.Part1:FindFirstChild(desc.Name .. "RigAttachment")
        socket.Parent = desc.Parent
        desc.Enabled = false
    end
end
```

### After (2027 Compliant: `AnimationConstraint` + `ImprovedAnimationConstraint` + `IKControl`)
```lua
--!strict
-- 1. Enable Workspace.ImprovedAnimationConstraint = Enum.ImprovedAnimationConstraint.Enabled in Studio
-- 2. Set StarterPlayer.CharacterBreakJointsOnDeath = false for instant physics ragdolls
local RunService = game:GetService("RunService")

-- A. Ragdoll: simply disable/soften existing AnimationConstraints (BallSocketConstraints already exist!)
local function setRagdoll(character: Model, enabled: boolean): ()
    for _, desc in character:GetDescendants() do
        if desc:IsA("AnimationConstraint") then
            desc.Enabled = not enabled
        end
    end
end

-- B. Procedural joint offset on RunService.PreSimulation (never move RigAttachment CFrames!)
--    Prefer IKControl for aiming/head-look/foot-planting whenever possible.
local function applyProceduralOffset(joint: AnimationConstraint, offset: CFrame): ()
    joint.Transform = offset
end

-- C. Exact inertia-scaled damping using ImprovedAnimationConstraint (Staff @eronaught, #4700211)
local function tuneJointStrength(joint: AnimationConstraint, part: BasePart, angularAccel: Vector3): ()
    local torqueVec = part:AngularAccelerationToTorque(angularAccel)
    joint.MaxTorque = torqueVec.Magnitude
end
```

> **CRITICAL ENGINE BUG WARNING (`#5011479`):**
> 1. **`Workspace.UseFixedSimulation = true` Silent Failure (`@Noble_Draconian`):** A 6+ month unpatched bug causes per-frame `AnimationConstraint.Transform` writes to silently fail when `Workspace.UseFixedSimulation = true`. Do **not** combine `UseFixedSimulation = true` with per-frame `Transform` overrides—use `IKControl` or disable `UseFixedSimulation` until Roblox ships the fix.
> 2. **`IKControl` Order Interference (`@TheNexusAvenger`):** Writing `AnimationConstraint.Transform` on the same joint driven by an active `IKControl` can fight update order; pick one owner per joint.
> 3. **Upstream `IsKinematic = true` Freeze (`#2509868`):** Avoid setting upstream joints kinematic while expecting downstream interpolation to replicate smoothly.

---

## 2. Audit 2 — Jan 19 / Feb 17, 2027 Asset Versioning v1 Freeze

- **Scope (`#4977769`, Staff `@bballerblox`):** Asset Versioning rolls out to Meshes, Images, Audio, and Video on **Jan 19 / Feb 17, 2027**. Bare `rbxassetid://1234` stays **permanently pinned to version 1** for backwards compatibility!
- **Scan Patterns:**
  - Studio MCP `script_grep`: `rbxassetid://|LoadAssetVersion|InsertService`
  - Local `rg`: `rg -n "rbxassetid://|LoadAssetVersion|InsertService" src/`

### Before (Frozen to v1 Forever After Rollout)
```lua
-- If you upload v2/v3 of asset 123456789, bare rbxassetid:// NEVER pulls v2/v3!
imageLabel.Image = "rbxassetid://123456789"
local legacyModel = InsertService:LoadAssetVersion(987654321)
```

### After (Explicit Pinned Version OR Dynamic Latest Resolution)
```lua
--!strict
local AssetService = game:GetService("AssetService")

-- Option A: Deterministic pinned version URI (recommended for immutable production builds)
local pinnedContent = Content.fromUri("rbxassetid://123456789&version=3")
imageLabel.ImageContent = pinnedContent

-- Option B: Live-updated asset that must pull the newest published version at runtime
local function resolveLatestUri(baseAssetUri: string): string
    local ok, latestUri = pcall(function()
        return AssetService:GetLatestVersionUriAsync(baseAssetUri)
    end)
    if ok and typeof(latestUri) == "string" and #latestUri > 0 then
        return latestUri
    end
    return baseAssetUri -- Safe fallback to v1 on transient error
end
```

---

## 3. Audit 3 — `GenerateMeshAsync` -> `GenerateModelAsync` (4D Schema API)

- **Scope (`#4331818`, Track A):** `GenerationService:GenerateMeshAsync` and `LoadGeneratedMeshAsync` were deprecated in early 2026 in favor of `GenerateModelAsync(inputs, schema)`.
- **Scan Patterns:**
  - Studio MCP `script_grep`: `GenerateMeshAsync|LoadGeneratedMeshAsync`
  - Local `rg`: `rg -n "GenerateMeshAsync|LoadGeneratedMeshAsync" src/`

### Before (Deprecated)
```lua
local ok, meshId = pcall(function()
    return GenerationService:GenerateMeshAsync({ Prompt = "sci-fi hover car" })
end)
```

### After (2026 4D Schema Contract with Mobile Triangle Cap)
```lua
--!strict
local GenerationService = game:GetService("GenerationService")

local function generateVehicle(prompt: string): Model?
    local ok, result = pcall(function()
        return GenerationService:GenerateModelAsync(
            {
                TextPrompt = prompt,
                MaxTriangles = 4500, -- Enforce mobile budget explicitly!
                GenerateTextures = true,
            },
            {
                PredefinedSchema = "Car5", -- "Car5" (chassis + 4 wheels), "Body1", or custom SchemaDefinition
            }
        )
    end)
    if ok and typeof(result) == "Instance" and result:IsA("Model") then
        result.Parent = workspace
        return result
    end
    return nil -- Gracefully handle Moderation failed / HTTP 429 rate limits
end
```

---

## 4. Audit 4 — `ContextActionService` & `TouchEnabled` -> Input Action System & `PreferredInput`

- **Scope (`#3890979`, `#3897882`, Phase 0):** `ContextActionService` (CAS) is officially sunsetting; `TouchEnabled` / `LastInputTypeChanged` checks break on touch-screen laptops and docked tablets. (`UserInputService` remains supported for low-level input & local co-op.)
- **Scan Patterns:**
  - Studio MCP `script_grep`: `ContextActionService|BindAction|TouchEnabled|LastInputTypeChanged|GamepadEnabled`
  - Local `rg`: `rg -n "ContextActionService|BindAction|TouchEnabled|LastInputTypeChanged|GamepadEnabled" src/`

### Before (Legacy CAS + Fragile Device Sniffing)
```lua
local ContextActionService = game:GetService("ContextActionService")
local UserInputService = game:GetService("UserInputService")

ContextActionService:BindAction("Sprint", handleSprint, true, Enum.KeyCode.LeftShift, Enum.KeyCode.ButtonL3)
if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
    mobileHud.Visible = true
end
```

### After (Input Action System + `PreferredInput` + Server Vector Clamp)
```lua
--!strict
local UserInputService = game:GetService("UserInputService")

-- 1. Use PreferredInput for adaptive HUD hints (reacts dynamically when user plugs in controller/keyboard)
local function syncHudToInput(): ()
    local preferred = UserInputService.PreferredInput
    mobileHud.Visible = (preferred == Enum.PreferredInput.Touch)
    gamepadPrompts.Visible = (preferred == Enum.PreferredInput.Gamepad)
end
UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(syncHudToInput)
syncHudToInput()

-- 2. Bind cross-platform InputContext / InputAction / InputBinding (with Sink + Priority for menus)
-- Inside Server Authority / server handler: ALWAYS clamp Vector2/Vector3 input server-side!
-- CRITICAL BUG (#5035614): InputAction ClampMagnitudeToOne is NOT enforced server-side!
local function sanitizeMoveVector(rawDir: Vector2): Vector2
    if rawDir.Magnitude > 1 then
        return rawDir.Unit
    end
    return rawDir
end
```

---

## 5. Audit 5 — `PlayerAdded` Round Starts -> `Player.Presence` + `LoadCharacterAsync()`

- **Scope (Phase 0 `get_best_practices`):** Mobile F2P users may watch a skippable pre-roll video ad (`Enum.PlayerPresence.Loading`). Starting rounds, countdowns, or spawning vulnerable characters on `PlayerAdded` or `game:IsLoaded()` RemoteEvents causes invisible deaths and high 30s churn. Also replace deprecated `player:LoadCharacter()` with `player:LoadCharacterAsync()`.
- **Scan Patterns:**
  - Studio MCP `script_grep`: `PlayerAdded|LoadCharacter\s*\(|IsLoaded`
  - Local `rg`: `rg -n "PlayerAdded|LoadCharacter\s*\(|IsLoaded" src/`

### Before (Breaks During Pre-Roll Ads & Deprecated LoadCharacter)
```lua
Players.PlayerAdded:Connect(function(player)
    player:LoadCharacter()
    startTutorialTimer(player) -- Fires while mobile player is still watching pre-roll ad!
end)
```

### After (Gated on `Enum.PlayerPresence.Connected` + `LoadCharacterAsync()`)
```lua
--!strict
local Players = game:GetService("Players")

local function onPlayerReady(player: Player): ()
    if player.Parent ~= Players then
        return
    end
    player:LoadCharacterAsync()
    startTutorialTimer(player) -- Player is actively in-experience!
end

Players.PlayerAdded:Connect(function(player: Player)
    if player.Presence == Enum.PlayerPresence.Connected then
        onPlayerReady(player)
        return
    end
    local conn: RBXScriptConnection? = nil
    conn = player:GetPropertyChangedSignal("Presence"):Connect(function()
        if player.Presence == Enum.PlayerPresence.Connected then
            if conn then conn:Disconnect() end
            onPlayerReady(player)
        end
    end)
end)
```

---

## 6. Audit 6 — `TeleportPartyAsync` -> `Player.PartyId` + `TeleportAsync`

- **Scope (Phase 0 `get_best_practices`):** `TeleportService:TeleportPartyAsync` is deprecated. Use native Party APIs (`Player.PartyId`, `SocialService:GetPlayersByPartyId()`, `GetPartyAsync()`) with `TeleportService:TeleportAsync()` + `ReservedServerId` so friends stay on the same match server and team.
- **Scan Patterns:**
  - Studio MCP `script_grep`: `TeleportPartyAsync|TeleportToPrivateServer`
  - Local `rg`: `rg -n "TeleportPartyAsync|TeleportToPrivateServer" src/`

### Before (Deprecated)
```lua
TeleportService:TeleportPartyAsync(MATCH_PLACE_ID, squadPlayers)
```

### After (Native Party API + `TeleportAsync` + Reserved Server)
```lua
--!strict
local SocialService = game:GetService("SocialService")
local TeleportService = game:GetService("TeleportService")

local function teleportPartyToMatch(leader: Player, matchPlaceId: number): boolean
    local partyMembers: { Player } = { leader }
    if leader.PartyId ~= "" then
        local sameServerParty = SocialService:GetPlayersByPartyId(leader.PartyId)
        if #sameServerParty > 0 then
            partyMembers = sameServerParty
        end
    end

    local options = Instance.new("TeleportOptions")
    options.ShouldReserveServer = true -- Or assign options.ReservedServerAccessCode from ReserveServer

    local ok, err = pcall(function()
        TeleportService:TeleportAsync(matchPlaceId, partyMembers, options)
    end)
    if not ok then
        warn("TeleportAsync failed:", err)
    end
    return ok
end
```

---

## 7. Audit 7 — `Chat:FilterStringForBroadcast` / Unfiltered Text -> `TextService:FilterStringAsync`

- **Scope (Phase 0, Track H):** Every player-authored or external-AI string (signs, pet names, clan tags, LLM NPC responses) MUST pass `TextService:FilterStringAsync()` server-side, enforce **max 1 submission/player/60s** (prevents `⏱️⏱️⏱️` Temporary Text Limit takedown), guard against **offline `fromUserId` crashes**, NEVER wrap in manual retry loops, and apply a **`> 20% '#'` hash killswitch** for AI/dynamic text. Refilter saved player text on join!
- **Scan Patterns:**
  - Studio MCP `script_grep`: `FilterStringForBroadcast|FilterStringAsync|GetNonChatString`
  - Local `rg`: `rg -n "FilterStringForBroadcast|FilterStringAsync|GetNonChatString" src/`

### Before (Deprecated, Crash-Prone & Unthrottled)
```lua
-- DEPRECATED + crashes if player disconnects + triggers ⏱️⏱️⏱️ 1/60s takedown!
local filtered = game:GetService("Chat"):FilterStringForBroadcast(rawText, player)
signLabel.Text = filtered
```

### After (Throttled, Offline-Safe, Hash-Killswitched Server Filter)
```lua
--!strict
local Players = game:GetService("Players")
local TextService = game:GetService("TextService")

local lastEditByUser: { [number]: number } = {}
local COOLDOWN_SECONDS = 60

local function filterBroadcastSafe(player: Player, rawText: string, fallback: string): string?
    local now = os.clock()
    if lastEditByUser[player.UserId] and (now - lastEditByUser[player.UserId]) < COOLDOWN_SECONDS then
        return nil -- Enforce <= 1 submission/player/60s to prevent ⏱️⏱️⏱️ throttling
    end
    if player.Parent ~= Players then
        return nil -- CRITICAL: FilterStringAsync throws if fromUserId left server!
    end
    lastEditByUser[player.UserId] = now

    -- Single pcall ONLY (official docs warn against manual retry loops around FilterStringAsync)
    local ok, result = pcall(function()
        local filterObj = TextService:FilterStringAsync(rawText, player.UserId)
        return filterObj:GetNonChatStringForBroadcastAsync()
    end)
    if not ok or typeof(result) ~= "string" then
        return fallback
    end

    -- Hash-ratio killswitch (>20% '#' -> reject whole string & substitute safe fallback)
    local _, hashCount = string.gsub(result, "#", "")
    if #result > 0 and (hashCount / #result) > 0.20 then
        return fallback
    end
    return result
end
```

---

## 8. Audit 8 — Paid Random Items (`PolicyService` + 100% Odds) & Automated RTBF DataStore Keys

- **Scope (Phase 0 `get_best_practices`):**
  1. **Paid Random Items:** Must check `PolicyService:GetPolicyInfoForPlayerAsync(player)` (`ArePaidRandomItemsRestricted`, `IsPaidItemTradingAllowed`), display exact numeric `%` odds summing to **`100.0%`** (recalculated live for luck boosts), and verify via Studio **Player Emulator** (`BE`/`NL` regions).
  2. **Automated RTBF DataStore Keys (BETA):** Use deterministic **`User_{UserId}`** key naming + pass `{ player.UserId }` in the `userIds` metadata argument on every `SetAsync`/`UpdateAsync`, and register the key pattern in **Creator Hub -> Data Stores Manager -> RTBF Deletion**.
- **Scan Patterns:**
  - Studio MCP `script_grep`: `PromptProductPurchase|ArePaidRandomItemsRestricted|GetAsync|SetAsync|UpdateAsync`
  - Local `rg`: `rg -n "PromptProductPurchase|ArePaidRandomItemsRestricted|SetAsync|UpdateAsync" src/`

### Before (Policy Violation & Manual GDPR Nightmare)
```lua
-- Non-compliant: no PolicyService gate, username key, no userIds metadata
DataStore:SetAsync(player.Name .. "_Save", data)
MarketplaceService:PromptProductPurchase(player, EGG_PRODUCT_ID)
```

### After (Policy-Gated + 100% Exact Odds + Automated RTBF Key Template)
```lua
--!strict
local PolicyService = game:GetService("PolicyService")

local function canPurchasePaidEgg(player: Player): (boolean, boolean)
    local ok, policy = pcall(function()
        return PolicyService:GetPolicyInfoForPlayerAsync(player)
    end)
    if not ok or not policy then
        return false, false -- Fail closed on policy query error!
    end
    return not policy.ArePaidRandomItemsRestricted, policy.IsPaidItemTradingAllowed
end

-- Exact numeric odds summing strictly to 100.0% (recalculate dynamically whenever luck boosts change)
local function computeNormalizedOdds(weights: { [string]: number }): { [string]: number }
    local total = 0
    for _, w in weights do
        total += w
    end
    local odds: { [string]: number } = {}
    for rarity, w in weights do
        odds[rarity] = (w / total) * 100
    end
    return odds
end

-- Automated RTBF-compliant DataStore key + userIds tagging (register "User_{UserId}" in Creator Hub)
local function savePlayerData(store: DataStore, player: Player, payload: any): boolean
    local key = string.format("User_%d", player.UserId)
    local ok, err = pcall(function()
        store:UpdateAsync(key, function()
            return payload, { player.UserId } -- Tags key for automated GDPR/RTBF deletion!
        end)
    end)
    if not ok then
        warn("DataStore save failed:", err)
    end
    return ok
end
```

---

## 9. Copy-Paste Repository Migration Scanner (PowerShell 5.1 Safe)

Save as `scripts/audit-2027.ps1` and run against any local Rojo or Script Sync codebase (`powershell -ExecutionPolicy Bypass -File .\scripts\audit-2027.ps1`):

```powershell
# scripts/audit-2027.ps1 — Pre-Feb 2027 Roblox API & Compliance Scanner (PowerShell 5.1 Safe)
param([string]$SourceDir = "src")

$ErrorActionPreference = "Stop"
$files = Get-ChildItem -Path $SourceDir -Recurse -Include *.luau, *.lua -File
if (-not $files) {
    Write-Warning "No .luau/.lua files found under $SourceDir"
    exit 0
}

$checks = @(
    @{ Name = "1. Feb 18 2027 R15 Motor6D/FixedSim"; Pattern = "Motor6D|\.C0\b|\.C1\b|RigAttachment|UseFixedSimulation" },
    @{ Name = "2. Jan-Feb 2027 Bare rbxassetid/LoadAssetVersion"; Pattern = "rbxassetid://\d+(?!&version=)|LoadAssetVersion" },
    @{ Name = "3. Deprecated GenerateMeshAsync"; Pattern = "GenerateMeshAsync|LoadGeneratedMeshAsync" },
    @{ Name = "4. Legacy CAS / TouchEnabled"; Pattern = "ContextActionService|BindAction|TouchEnabled|LastInputTypeChanged" },
    @{ Name = "5. PlayerAdded / LoadCharacter()"; Pattern = "LoadCharacter\s*\(" },
    @{ Name = "6. Deprecated TeleportPartyAsync"; Pattern = "TeleportPartyAsync|TeleportToPrivateServer" },
    @{ Name = "7. Legacy Chat Filter"; Pattern = "FilterStringForBroadcast" },
    @{ Name = "8. Legacy wait()/spawn()/Humanoid:LoadAnimation"; Pattern = "\b(wait|spawn|delay)\s*\(|Humanoid:LoadAnimation" }
)

$totalHits = 0
foreach ($check in $checks) {
    $hits = $files | Select-String -Pattern $check.Pattern
    if ($hits) {
        Write-Host "`n[AUDIT HIT] $($check.Name) — $($hits.Count) match(es)" -ForegroundColor Yellow
        foreach ($h in $hits) {
            Write-Host "  $($h.Path):$($h.LineNumber): $($h.Line.Trim())"
        }
        $totalHits += $hits.Count
    } else {
        Write-Host "[CLEAN] $($check.Name)" -ForegroundColor Green
    }
}

Write-Host "`nTotal migration hits: $totalHits" -ForegroundColor Cyan
if ($totalHits -gt 0) { exit 1 } else { exit 0 }
```

---

## Post-Migration Verification
After resolving all audit hits, run [Playbook: Autonomous QA Loop](./autonomous-qa-loop.md) (`scripts/check.ps1` + Studio Player Emulator + R15 `AnimationConstraint` test copy + physical mobile staging smoke test).
