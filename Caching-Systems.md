# Caching Systems

This document provides comprehensive documentation of all caching systems in the Twintop's Resource Bar addon.

## Cache Architecture Overview

```mermaid
flowchart TB
    subgraph "TRB.Data.cache"
        subgraph "📝 Bar Text Parsing"
            BT["barText[]<br/>Parsed format strings"]
            SYM["symbols{}<br/>Tokenized positions"]
            BTT["barTextTree{}<br/>Conditional trees<br/>(node.compiledExpression)"]
        end

        subgraph "🎨 Color Cache"
            CB["colors.bar{}<br/>Status bar colors"]
            CBD["colors.border{}<br/>Border colors"]
            CBK["colors.backdrop{}<br/>Background colors"]
            CG["colors.gradient{}<br/>Gradient indicator colors"]
        end

        subgraph "📊 Value Cache"
            VB["values.bar{}<br/>Bar position/value"]
            VT["values.threshold{}<br/>Threshold positions"]
            VR["values.resource{}<br/>Resource-specific"]
            VCT["values.castTime{}<br/>Spell cast times"]
            VFR["values.frame{}<br/>Text frame state"]
            VRG["values.range{}<br/>Spell range checks"]
        end

        subgraph "🌈 Color Curve Caches"
            SCC["stepColorCurves{}<br/>Step gradient curves"]
            TCC["thresholdCurves{}<br/>Threshold color curves"]
            IVCC["iconVertexColorCurves{}<br/>Threshold icon vertex colors"]
            HC["healthCurve / healthCurveKey<br/>Health-bar color curve + key"]
        end

        TS["thresholdSpells[]<br/>Filtered threshold list"]
    end

    subgraph "TRB.Data.specCache"
        SC["[compositeKey]<br/>e.g. 'priest_shadow'"]
        SC --> SETS["settings"]
        SC --> SD["spellsData"]
        SC --> SND["snapshotData"]
        SC --> TAL["talents"]
        SC --> BTV["barTextVariables"]
        SC --> CHAR["character"]
    end

    subgraph "Registries (Load-Time)"
        SREG["specRegistry<br/>compositeKey → entry"]
        SREGID["specRegistryByIds<br/>[classId][specId] → entry"]
        BTVR["barTextVariablesRegistry<br/>compositeKey → FillBarTextVariables()"]
        BTR["BarTypeRegistry singleton<br/>(Classes/Bar.lua)"]
    end

    subgraph "Local Upvalues (Module-Scoped)"
        BTCH["barTextCacheHash<br/>(Functions/BarText.lua)"]
        SFC["showFrameCache<br/>(Functions/BarText.lua)"]
        RGBA["rgbaCache<br/>(Functions/Color.lua)"]
        AURA["auraCacheBuffer / auraRequests / allBuffsCache<br/>(Functions/Aura.lua)"]
        PLC["Profiles.listCache<br/>(Functions/Profiles.lua)"]
    end

    subgraph "Refresh Flags (Not Caches)"
        LD["TRB.Data.lookupDirty"]
        AV["TRB.Data.activeVariables"]
        VRN["TRB.Data.barTextVisibilityRefreshNeeded"]
    end

    subgraph "Live Data (Not Cached)"
        LU["TRB.Data.lookup<br/>Formatted strings"]
        LL["TRB.Data.lookupLogic<br/>Raw values"]
    end
```

---

## 1. TRB.Data.cache - Main Runtime Cache

The primary runtime cache for performance optimization. Defined in `Init.lua`.

### 1.1 Bar Text Caches

These three caches work together for bar text processing and are always cleared together.

#### cache.barText

| Property | Value |
| - | - |
| **Purpose** | Caches parsed bar text strings with format placeholders for variable substitution |
| **Location** | `TRB.Data.cache.barText = {}` |
| **Population** | `AddToBarTextCache()` in Functions/BarText.lua |
| **Access** | `GetFromBarTextCache()` in Functions/BarText.lua |
| **Structure** | Array of `{ cleanedText, stringFormat, variables[] }` objects |

**Invalidation Points:**

- `ResetCaches()` in Functions/Bar.lua
- Bar text editor `OnTextChanged` in Options/OptionsUi.lua
- Reset defaults in ClassModules/Options/*.lua

#### cache.symbols

| Property | Value |
| - | - |
| **Purpose** | Caches tokenized logic symbol positions (e.g., `{`, `}`, `\|`, `&`, `$`) for conditional parsing |
| **Location** | `TRB.Data.cache.symbols = {}` |
| **Population** | `GetFromSymbolsCache()` → `ScanForLogicSymbols()` in Functions/BarText.lua |
| **Access** | `GetFromSymbolsCache(inputString)` |
| **Structure** | `{ [inputString]: { all: [{ position, level, parenthesisLevel, index, symbol }] } }` |

#### cache.barTextTree

| Property | Value |
| - | - |
| **Purpose** | Caches parsed conditional tree structures for bar text if/else logic |
| **Location** | `TRB.Data.cache.barTextTree = {}` |
| **Population** | `GetFromBarTextTreeCache()` → `CreateBarTextTree()` in Functions/BarText.lua |
| **Access** | `GetFromBarTextTreeCache(input)` |
| **Structure** | `{ [inputString]: { symbols, barText[], logic, logicVariables[], trueResult, falseResult? } }` |

```mermaid
flowchart LR
    INPUT["Raw bar text"] --> CHECK1{"symbols cache?"}
    CHECK1 -->|"Miss"| SCAN["ScanForLogicSymbols()"]
    SCAN --> STORE1["Store in cache.symbols"]
    CHECK1 -->|"Hit"| SYMBOLS["Use cached symbols"]
    STORE1 --> SYMBOLS
    
    SYMBOLS --> CHECK2{"barTextTree cache?"}
    CHECK2 -->|"Miss"| PARSE["CreateBarTextTree()"]
    PARSE --> STORE2["Store in cache.barTextTree"]
    CHECK2 -->|"Hit"| TREE["Use cached tree"]
    STORE2 --> TREE
    
    TREE --> CHECK3{"barText cache?"}
    CHECK3 -->|"Miss"| ADD["AddToBarTextCache()"]
    ADD --> STORE3["Store in cache.barText"]
    CHECK3 -->|"Hit"| FORMAT["Use cached format"]
    STORE3 --> FORMAT
```

---

### 1.2 Color Caches

Prevent redundant frame color updates for performance.

#### cache.colors.bar

| Property | Value |
| - | - |
| **Purpose** | Caches status bar fill colors to skip redundant `SetStatusBarColor()` calls |
| **Location** | `TRB.Data.cache.colors.bar = {}` |
| **Population** | `SetStatusBarColor()` / `SetStatusBarVertexColor()` in Functions/Bar.lua |
| **Access** | Checked before applying color to determine if update is needed |
| **Structure** | `{ [frameKey]: { r, g, b, a } }` |

#### cache.colors.border

| Property | Value |
| - | - |
| **Purpose** | Caches frame border colors |
| **Location** | `TRB.Data.cache.colors.border = {}` |
| **Population** | `SetBackdropBorderColor()` in Functions/Bar.lua |
| **Access** | Also accessed in Classes/Bar.lua for BarNode border restoration |
| **Structure** | `{ [frameKey]: { r, g, b, a } }` |

#### cache.colors.backdrop

| Property | Value |
| - | - |
| **Purpose** | Caches frame background colors |
| **Location** | `TRB.Data.cache.colors.backdrop = {}` |
| **Population** | `SetBackdropColor()` in Functions/Bar.lua |
| **Structure** | `{ [frameKey]: { r, g, b, a } }` |

#### cache.colors.gradient

| Property | Value |
| - | - |
| **Purpose** | Caches resolved gradient indicator colors (e.g. overcap gradients) so each tick can skip the lerp math when inputs are unchanged |
| **Location** | `TRB.Data.cache.colors.gradient = {}` |
| **Population** | Indicator color resolution paths in Functions/Bar.lua / Functions/Color.lua |
| **Structure** | `{ [gradientKey]: { r, g, b, a } }` (varies by call site) |

**Invalidation Points (all color caches):**

- `ResetColorCaches()` in Functions/Character.lua (wipes all four)
- `ResetCaches()` (which calls `ResetColorCaches()`)
- `ApplyBarGroupsAppearance()` in Functions/Bar.lua
- `ConstructBarGroups()` in Functions/Bar.lua
- Options panel texture/color changes

---

### 1.3 Value Caches

Prevent redundant frame value updates.

#### cache.values.bar

| Property | Value |
| - | - |
| **Purpose** | Caches bar fill values to skip redundant `SetValue()` calls |
| **Location** | `TRB.Data.cache.values.bar = {}` |
| **Population** | `SetBarNodeValue()` in Functions/Bar.lua |
| **Access** | Checked before setting bar value |
| **Structure** | `{ [nodeKey]: { value, maxResource } }` |

#### cache.values.threshold

| Property | Value |
| - | - |
| **Purpose** | Caches threshold line positions and icon states |
| **Location** | `TRB.Data.cache.values.threshold = {}` |
| **Population** | `RepositionThreshold()` in Functions/Threshold.lua |
| **Access** | Checked before repositioning thresholds |
| **Structure** | `{ [thresholdKey]: { value, maxResource, icon, texture, iconShown } }` |

**Invalidation Points:**

- `ResetCaches()` in Functions/Bar.lua
- `ApplyBarGroupsLayout()` in Functions/Bar.lua

#### cache.values.resource

| Property | Value |
| - | - |
| **Purpose** | Class-specific resource value caching |
| **Location** | `TRB.Data.cache.values.resource = {}` |
| **Population** | Used by class modules for resource-specific caching |
| **Structure** | Varies by class module |

#### cache.values.castTime

| Property | Value |
| - | - |
| **Purpose** | Caches spell cast time calculations to skip redundant API calls |
| **Location** | `TRB.Data.cache.values.castTime = {}` |
| **Population** | `Spell:GetCastTime()` in Classes/Spell.lua |
| **Access** | Checked before recalculating cast times |
| **Structure** | `{ [cacheKey]: number }` |

**Invalidation Points:**

- Cleared in Functions/Aura.lua on haste-affecting aura changes (`UNIT_AURA`, spell cast events)

#### cache.values.frame

| Property | Value |
| - | - |
| **Purpose** | Caches text frame state (rendered text, frame level) to skip redundant updates |
| **Location** | `TRB.Data.cache.values.frame = {}` |
| **Population** | `UpdateResourceBarText()` in Functions/BarText.lua |
| **Access** | Checked before setting text or frame level |
| **Structure** | `{ ["textFramesN"]: { text: string, level: string } }` |

**Invalidation Points:**

- Cleared on spec switch (Druid) and bar text editor changes

#### cache.values.range

| Property | Value |
| - | - |
| **Purpose** | Caches spell range check results for threshold display |
| **Location** | `TRB.Data.cache.values.range = {}` |
| **Population** | `UpdateIsSpellInRange()` in Functions/Threshold.lua, `SpellRangeCheckUpdateEvent()` in Functions/Character.lua |
| **Access** | `GetIsSpellInRange()` in Functions/Threshold.lua |
| **Structure** | `{ [spellId]: boolean }` |

**Invalidation Points:**

- `DisableSpellRangeCheckUpdate()` in Functions/Character.lua

---

### 1.4 Threshold Spells Cache

| Property | Value |
| - | - |
| **Purpose** | Caches the filtered list of threshold spells for the current spec/talents |
| **Location** | `TRB.Data.cache.thresholdSpells = {}` |
| **Population** | `GetThresholdSpells()` in Functions/Threshold.lua |
| **Access** | Iterated in class modules' `UpdateResourceBar()` functions |
| **Structure** | `TRB.Classes.SpellThreshold[]` |

**Invalidation Points:**

- Repopulated on talent/spec change via `ResetCaches()`

---

### 1.5 Color Curve Caches

Memoization for the expensive `C_CurveUtil`-backed color curves used by the health bar, gradient indicators, and threshold lines/icons. These caches live directly under `TRB.Data.cache` (alongside `colors` and `values`), not inside them.

#### cache.stepColorCurves

| Property | Value |
| - | - |
| **Purpose** | Memoizes step-based color curves (e.g. multi-stop gradients) so curve objects are not rebuilt every frame |
| **Location** | `TRB.Data.cache.stepColorCurves = {}` |
| **Population** | `Functions/Color.lua` (line ~323) on first request for a given key |
| **Invalidation** | `TRB.Functions.Color:ClearStepColorCurveCache()` (Color.lua ~394) — **not** called from `ResetCaches`; must be invoked explicitly when stop definitions change |

#### cache.thresholdCurves

| Property | Value |
| - | - |
| **Purpose** | Memoizes threshold-line color curves |
| **Location** | `TRB.Data.cache.thresholdCurves = {}` |
| **Population** | `Functions/Color.lua` (line ~466) |
| **Invalidation** | `TRB.Functions.Color:ClearThresholdCurveCache()` (Color.lua ~502) — **not** called from `ResetCaches`; invoked when threshold color settings change |

#### cache.iconVertexColorCurves

| Property | Value |
| - | - |
| **Purpose** | Per-threshold cached icon vertex colors |
| **Location** | `TRB.Data.cache.iconVertexColorCurves = {}` |
| **Population** | `Functions/Color.lua` (line ~553) |
| **Invalidation** | Wiped in-place at Color.lua ~555 when an upstream input changes |

#### cache.healthCurve / cache.healthCurveKey

| Property | Value |
| - | - |
| **Purpose** | Caches the active `C_CurveUtil` health-color curve object together with a composite key used to detect when settings have changed |
| **Location** | `TRB.Data.cache.healthCurve`, `TRB.Data.cache.healthCurveKey` |
| **Population** | `Functions/Character.lua` (lines ~213, ~263) — rebuilt when `healthCurveKey` no longer matches the current settings hash |
| **Invalidation** | Set to `nil` by `ResetColorCaches()` (Character.lua ~1011) so the next health update rebuilds from fresh settings |

---

## 2. TRB.Data.specCache - Per-Specialization Cache

Long-lived cache that persists settings and state per specialization. Defined in `Init.lua` as empty table, populated by class modules. Keyed by **composite keys** of the form `"className_specName"` (e.g., `"priest_shadow"`, `"warrior_arms"`).

### Structure

Defined via `TRB.Classes.SpecCache` in Classes/SpecCache.lua:

```lua
---@class TRB.Classes.SpecCache
---@field public Global_TwintopResourceBar table
---@field public barTextVariables table       -- { icons = {}, values = {} }
---@field public character table              -- Character-specific state
---@field public settings SpecializationSettingsBase  -- Merged settings
---@field public spellsData TRB.Classes.SpellsData
---@field public snapshotData TRB.Classes.SnapshotData
---@field public talents TRB.Classes.Talents
```

### Properties

| Property | Description |
| - | - |
| `settings` | Merged global + spec-specific settings |
| `spellsData` | Spell definitions and tracking for the spec |
| `snapshotData` | Live state snapshots (buffs, resources, etc.) |
| `talents` | Current talent configuration |
| `barTextVariables` | Variable definitions `{ icons = {}, values = {} }` |
| `character` | Spec-specific character data |
| `Global_TwintopResourceBar` | Reference to saved variables |

### Population Pattern

For the **active class**, each class module creates its specCache entries in `Setup_[Spec]()` using composite keys:

```lua
local specCache = {
    priest_discipline = TRB.Classes.SpecCache:New(),
    priest_holy = TRB.Classes.SpecCache:New(),
    priest_shadow = TRB.Classes.SpecCache:New()
}
TRB.Data.specCache = specCache
```

For **non-active classes** (cross-class options editing), entries are created lazily by `EnsureSpecCache(compositeKey)`.

### Access Pattern

```lua
-- Access via composite key from character data
local settings = TRB.Data.specCache[TRB.Data.character.compositeKey].settings

-- Or via LoadFromSpecializationCache()
TRB.Functions.Character:LoadFromSpecializationCache(specCache.priest_shadow)

-- Cross-class: lazily ensure the entry exists first
local entry = TRB.Functions.Character:EnsureSpecCache("warrior_arms")
if entry then
    local variables = entry.barTextVariables
end
```

### EnsureSpecCache (Lazy Creation)

`EnsureSpecCache(compositeKey)` in `Functions/Character.lua` creates specCache entries on demand for non-active specs. Steps:

1. Returns existing entry if already populated
2. Calls `EnsureSpecSettings(className)` to load defaults if needed
3. Creates `TRB.Classes.SpecCache:New()`
4. Calls `FillSpecializationCacheSettings()` to merge settings
5. Invokes `barTextVariablesRegistry[compositeKey]()` to populate bar text variables

This supports cross-class options panels where a user edits settings for a spec they are not currently playing.

### Settings Merge

`FillSpecializationCacheSettings()` in Functions/Settings.lua merges:

1. Global settings (`TRB.Data.settings.global`)
2. Spec-specific settings
3. Into `specCache.[spec].settings`

### Invalidation

- Recreated on spec switch in `SwitchSpec()`
- Settings re-merged when options change
- Lazily created entries persist until `/reload`

---

## 2a. TRB.Data.specRegistry - Spec Identity Registry

Canonical registry of all 40 supported specializations, populated at load time in `Init.lua`.

| Property | Value |
| - | - |
| **Purpose** | Maps composite keys and numeric IDs to spec identity data |
| **Location** | `TRB.Data.specRegistry[compositeKey]` and `TRB.Data.specRegistryByIds[classId][specId]` |
| **Population** | `Init.lua` at addon load via `reg()` helper |
| **Structure** | `{ classId, specId, className, specName, compositeKey }` |

Helper functions in `Functions/Character.lua`:

- `GetCompositeKey(className, specName)` → `"className_specName"`
- `GetCompositeKeyFromIds(classId, specId)` → looks up via `specRegistryByIds`
- `ParseCompositeKey(compositeKey)` → returns `className, specName`

---

## 2b. TRB.Data.barTextVariablesRegistry - Bar Text Variable Registration

Maps composite keys to `FillBarTextVariables()` functions for lazy population of bar text variable definitions.

| Property | Value |
| - | - |
| **Purpose** | Allows non-active specs to have their bar text variables populated on demand |
| **Location** | `TRB.Data.barTextVariablesRegistry[compositeKey]` |
| **Population** | Each `ClassModules/Classes/*Classes.lua` registers at load time |
| **Access** | `EnsureSpecCache()` in `Functions/Character.lua` |
| **Structure** | `{ [compositeKey]: function(specCacheEntry) }` |

```lua
-- Registration (bottom of each *Classes.lua file)
TRB.Data.barTextVariablesRegistry = TRB.Data.barTextVariablesRegistry or {}
TRB.Data.barTextVariablesRegistry["priest_discipline"] = TRB.Classes.Priest.DisciplineSpells.FillBarTextVariables
TRB.Data.barTextVariablesRegistry["priest_shadow"] = TRB.Classes.Priest.ShadowSpells.FillBarTextVariables
```

Each `FillBarTextVariables(specCacheEntry)` uses `GetCommonIcons()` and `GetCommonValues()` from `Functions/BarText.lua` to build a merged list of base + spec-specific variable definitions.

---

## 3. TRB.Data.lookup / TRB.Data.lookupLogic

**Important:** These are NOT traditional caches - they are **live data tables** rebuilt every frame.

| Table | Purpose | Example |
| - | - | - |
| `lookup` | Formatted strings with color codes | `"$insanity"` → `"\|cFF00FF00150\|r"` |
| `lookupLogic` | Raw numeric values for conditionals | `"$insanity"` → `150` |

### Population

Called every frame by `RefreshLookupData_[Spec]()` in each class module, triggered by `UpdateResourceBarText()`.

### Access

`GetReturnText()` in Functions/BarText.lua uses both tables:

- `lookup` for variable replacement in display text
- `lookupLogic` for conditional evaluation

### Why Not Cached?

Values change constantly (resources, buffs, stats) so caching would be counterproductive.

---

## 4. node.compiledExpression - Compiled Conditional Cache

Replaces the old `processedLogicStrings` per-node cache. Each bar text tree node now stores a **compiled Lua function** for its conditional expression so the `loadstring()` + operator-normalisation work happens once per node, not once per frame.

| Property | Value |
| - | - |
| **Purpose** | Caches a one-shot compilation of a node's conditional expression for reuse on every subsequent tick |
| **Location** | `node.compiledExpression` on each tree node inside `TRB.Data.cache.barTextTree` |
| **Population** | `CompileConditionalExpression(node)` in Functions/BarText.lua (called lazily when `node.compiledExpression == nil`) |
| **Access** | `ResolveConditionalValues(ce)` resolves `lookupLogic[var]` per `varInfo`, then calls `ce.fn(unpack(args))` |
| **Structure** | `{ fn = function, varCount = number, varInfos = { { var, IsValidVariableForSpec } } }` or `{ invalid = true }` |

**Invalidation:** Cleared transitively when `cache.barTextTree` is wiped (e.g. via `ResetCaches()` or bar text editor changes). Individual nodes also rebuild automatically when `compiledExpression` is `nil`.

> The legacy `processedLogicStrings` field is **gone** — do not look for `"TRUE"`/`"FALSE"`/`"NONE"`/`"INVALID"` string sentinels.

---

## 4a. Local Upvalue Caches (Module-Scoped)

Several caches live as `local` variables inside `Functions/*.lua` rather than under `TRB.Data.cache`. They are not visible globally and are managed by dedicated clear helpers.

### barTextCacheHash (Functions/BarText.lua ~L210)

| Property | Value |
| - | - |
| **Purpose** | O(1) `cleanedText` → `TRB.Data.cache.barText` index, avoiding linear scans of the array cache |
| **Population** | `AddToBarTextCache()` |
| **Invalidation** | `TRB.Functions.BarText:ClearBarTextCacheHash()` — called by `ResetCaches()` |

### showFrameCache (Functions/BarText.lua ~L1431)

| Property | Value |
| - | - |
| **Purpose** | Per-frame show/visibility state for bar text frames, so `Show()`/`Hide()` don't re-issue identical visibility calls |
| **Invalidation** | Wiped at the start of every `UpdateResourceBarText()` call (~L1485) |

### rgbaCache (Functions/Color.lua ~L9)

| Property | Value |
| - | - |
| **Purpose** | Memoizes `GetRGBAFromString(s, normalize)` for the common case (no color/alpha adjustment). A given hex string always maps to the same RGBA, so the cache never *needs* invalidation — it is cleared only to bound memory. |
| **Key** | `hexString .. (normalize and "T" or "F")` |
| **Population** | First call to `GetRGBAFromString` with `canCache = true` |
| **Invalidation** | `TRB.Functions.Color:ClearRGBACache()` — called from `ResetColorCaches()` |

### Aura System Caches (Functions/Aura.lua)

Independent lifecycle from `ResetCaches()`. Enabled/disabled per-spec by `Aura:EnableUnitAuraCache()` / `Aura:DisableUnitAuraCache()` (currently used by Warrior, Paladin, Priest, Evoker modules).

| Cache | Purpose | Lifecycle |
| - | - | - |
| `auraCacheBuffer` | Buffer of `AuraData[]` indexed by unit ID | Wiped on `UNIT_AURA` events |
| `auraRequests` | Pending `SnapshotBuff` requests keyed by `auraInstanceID` with optional `positionHint` | Drained as `UNIT_AURA` events resolve them |
| `allBuffsCache` | Snapshot of the player's full buff list | Expires after `AURA_CACHE_MAX_DURATION = 1` second |

---

## 5. snapshotData.attributes.cacheRefresh - Stats Refresh Flag

Not a cache itself, but a flag signaling when stat values need to be re-fetched.

| Property | Value |
| - | - |
| **Location** | `TRB.Data.snapshotData.attributes.cacheRefresh` |
| **Set to `true`** | `UpdatePrimaryStatsSnapshot()`, `UpdateSecondaryStatsSnapshot()` in Functions/Character.lua, various options panel callbacks |
| **Set to `false`** | After bar text update in Functions/BarText.lua |
| **Check** | `RefreshLookupDataBase()` in Functions/BarText.lua |

### Related Flags

| Flag | Purpose |
| - | - |
| `attributes.primaryRefresh` | Primary stats (Int/Agi/Str) need update |
| `attributes.secondaryRefresh` | Secondary stats (Haste/Crit/etc.) need update |

---

## 5a. Lookup / Bar Text Refresh Flags

Not caches themselves, but coordination flags that gate the per-frame refresh path. See [docs/bar-text-processing.md](docs/bar-text-processing.md) for full details.

| Flag | Location | Purpose |
| - | - | - |
| `TRB.Data.lookupDirty` | Global | Set by `MarkLookupDirty()` / `LookupChanged()`; consumed by the next `UpdateResourceBarText()` to force a refresh |
| `TRB.Data.activeVariables` | Global | Set of `$var` / `#icon` tokens actually referenced by enabled bar text. Built by `BuildActiveVariableSet()`. Set to `nil` by `ResetCaches()` so it is rebuilt on next refresh |
| `TRB.Data.barTextVisibilityRefreshNeeded` | Global | Set by `BarVisibility:ProcessBars()` on a hidden→visible transition; forces one refresh |

---

## 5b. Profiles.listCache (Functions/Profiles.lua)

The Profiles module memoises its enumerated profile-name lists to avoid re-walking `SavedVariables` on every options panel render.

| Property | Value |
| - | - |
| **Purpose** | Caches per-spec and global profile-name lists for the Profiles options UI |
| **Location** | `TRB.Functions.Profiles.listCache` (instance property) |
| **Structure** | `{ spec = { [className] = { [specName] = string[] } }, core = string[] }` |
| **Population** | `EnsureSpecList(className, specName)` / `EnsureCoreList()` (Profiles.lua ~L1045–1063) |
| **Invalidation** | `Profiles:InvalidateCache()` (sets `listCache = nil`) — called from Save/Delete/Rename/Import/Export paths in Profiles.lua and from `WagoCreator.lua` |

---

## 6. Cache Invalidation Summary

```mermaid
flowchart TB
    subgraph "Invalidation Events"
        SS["Spec Switch"]
        BTE["Bar Text Edit"]
        BC["Bar Construction"]
        BA["Bar Appearance Change"]
        TC["Talent Change"]
        TGT["Target Change"]
        SD["Spec Disable"]
        HA["Haste/Aura Change"]
    end

    subgraph "Caches Affected"
        ALL["All caches<br/>(ResetCaches)"]
        BTG["barText, symbols,<br/>barTextTree"]
        COLB["colors.border,<br/>colors.backdrop"]
        THV["values.threshold"]
        THS["thresholdSpells"]
        RNG["values.range"]
        CT["values.castTime"]
        FR["values.frame"]
    end

    SS --> ALL
    BTE --> BTG
    BTE --> FR
    BC --> COLB
    BC --> THV
    BA --> COLB
    TC --> THS
    TGT -->|"Partial"| RNG
    SD -->|"Full clear"| RNG
    HA --> CT
```

### Event → Cache Clearing Matrix

| Event | Caches Cleared |
| - | - |
| **Spec Switch** | All caches via `ResetCaches()` + `activeVariables = nil` |
| **Bar Text Edit** | `barText` + `barTextCacheHash`, `symbols`, `barTextTree` (→ also clears `node.compiledExpression`), `values.frame`, `activeVariables` |
| **Bar Construction** | `colors.{bar,border,backdrop,gradient}`, `healthCurve`, `rgbaCache`, `values.threshold` |
| **Bar Appearance Change** | `colors.{bar,border,backdrop,gradient}`, `healthCurve`, `rgbaCache` (via `ResetColorCaches`) |
| **Talent Change** | `thresholdSpells` |
| **Target Change** | `values.range` (partial - specific spells) |
| **Spec Disable** | `values.range` (full clear) |
| **Haste/Aura Change** | `values.castTime` |
| **UNIT_AURA (when aura cache enabled)** | `auraCacheBuffer`, `allBuffsCache` (1s expiry) |
| **Threshold color settings change** | `thresholdCurves` (manual `ClearThresholdCurveCache()`) |
| **Step color stop definitions change** | `stepColorCurves` (manual `ClearStepColorCurveCache()`) |
| **Profile save/delete/rename/import/export** | `Profiles.listCache` (via `InvalidateCache()`) |

---

## 7. ResetCaches() Function

Located in Functions/Character.lua, this is the primary cache clearing function:

```lua
function TRB.Functions.Character:ResetCaches()
    wipe(TRB.Data.cache.barText)
    TRB.Functions.BarText:ClearBarTextCacheHash()
    wipe(TRB.Data.cache.symbols)
    wipe(TRB.Data.cache.barTextTree)
    TRB.Data.activeVariables = nil
    wipe(TRB.Data.cache.values.bar)
    wipe(TRB.Data.cache.values.resource)
    wipe(TRB.Data.cache.values.threshold)
    TRB.Functions.Character:ResetColorCaches()
    -- Range check cache is NOT reset here; it tracks enabled state across spec changes
    --TRB.Data.cache.values.range = {}
    TRB.Functions.Character:GetThresholdSpells(TRB.Data.spellsData.spells, TRB.Data.talents)
end
```

`ResetColorCaches()` (also in Functions/Character.lua) clears the color caches and color curves separately:

```lua
function TRB.Functions.Character:ResetColorCaches()
    wipe(TRB.Data.cache.colors.border)
    wipe(TRB.Data.cache.colors.bar)
    wipe(TRB.Data.cache.colors.backdrop)
    wipe(TRB.Data.cache.colors.gradient)
    TRB.Data.cache.healthCurve = nil
    TRB.Data.cache.healthCurveKey = nil
    TRB.Functions.Color:ClearRGBACache()
end
```

**Note:** The following are NOT cleared by `ResetCaches()` — each has its own invalidation path:

- `cache.values.castTime` — cleared from `Functions/Aura.lua` on haste-affecting aura changes
- `cache.values.frame` — cleared on bar text editor edits and Druid spec switches
- `cache.values.range` — lifecycle tied to spell range check enable/disable
- `cache.stepColorCurves` — cleared via `Color:ClearStepColorCurveCache()` when stop definitions change
- `cache.thresholdCurves` — cleared via `Color:ClearThresholdCurveCache()` when threshold color settings change
- `cache.iconVertexColorCurves` — wiped in-place when its upstream input changes
- Aura caches in `Functions/Aura.lua` — managed by `Aura:EnableUnitAuraCache()` / `DisableUnitAuraCache()` and `UNIT_AURA` events
- `Profiles.listCache` — cleared via `Profiles:InvalidateCache()` on profile mutations

### When ResetCaches() is Called

1. **Spec Switch** - `SwitchSpec()` in each class module
2. **Bar Construction** - `ConstructResourceBar()` in each class module
3. **Options Apply** - When settings change requires full refresh
4. **Reset Defaults** - When user resets to default settings
5. **Bar Text Editor** - Font/position/text changes in options panels

---

## 8. Performance Considerations

### Why These Caches Exist

| Cache Type | Problem Solved |
| - | - |
| **barText** | Parsing bar text strings is expensive; cache the parsed format |
| **colors** | Frame color updates cause GPU work; skip if unchanged |
| **values** | Frame value updates cause layout recalc; skip if unchanged |
| **thresholdSpells** | Filtering spells by talent is expensive; cache the result |
| **range** | Spell range checks are API calls; cache the result |

### Cache Hit Patterns

```mermaid
sequenceDiagram
    participant Update as UpdateResourceBar()
    participant ColorCache as cache.colors
    participant Frame as WoW Frame

    Update->>ColorCache: Check if color changed
    alt Color unchanged
        ColorCache-->>Update: Cache hit, skip
    else Color changed
        Update->>Frame: SetStatusBarColor()
        Update->>ColorCache: Store new color
    end
```

### Memory vs CPU Tradeoff

- **Bar text caches** can grow large with many unique strings
- **Color/value caches** are bounded by number of frames
- Trade memory for CPU cycles (avoid redundant parsing/updates)
