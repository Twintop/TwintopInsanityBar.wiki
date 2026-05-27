# Addon Architecture Diagram

This document illustrates the system architecture of the Twintop's Resource Bar (TRB) addon. Shadow Priest is used as the running example, but the diagrams cover the systems that apply to all 40 supported specs.

## High-Level Component Map

```mermaid
flowchart LR
    subgraph "🧠 Core"
        INIT["Init.lua<br/>(namespace, registries,<br/>BarTypeRegistry seed)"]
        CHAR["Functions/Character.lua<br/>(state, generic events,<br/>RecreateThresholds)"]
        SETTINGS["Functions/Settings.lua<br/>(defaults, migrations,<br/>EnsureSpecSettings)"]
        PROFILES["Functions/Profiles.lua<br/>(multi-profile,<br/>per-character defaults)"]
        IO["Functions/IO.lua<br/>(export/import strings)"]
    end

    subgraph "🎨 Bar Infrastructure"
        BARCLS["Classes/Bar.lua<br/>BarNode · BarGroup<br/>BarTypeDefinition<br/>BarTypeRegistry"]
        BARFN["Functions/Bar.lua<br/>ConstructAnchoredBarGroup<br/>ConstructSecondaryBarGroup<br/>ApplyBarGroupsLayout/Appearance"]
        VIS["Classes/BarVisibility.lua<br/>(context + entries)"]
        OVL["Classes/OverlaySlot.lua<br/>(casting/absorb overlays)"]
        THR["Functions/Threshold.lua<br/>(threshold lines)"]
        BTXT["Functions/BarText.lua<br/>($variable rendering)"]
    end

    subgraph "🧩 Per-Spec Code"
        CMOD["ClassModules/*.lua<br/>40 spec implementations:<br/>Setup_X / FillSpellData_X<br/>RefreshLookupData_X<br/>UpdateSnapshot_X / UpdateResourceBar"]
        CCLS["ClassModules/Classes/*Classes.lua<br/>SpecializationSpellsBase subclasses<br/>+ BarGroupsFactory"]
        COPT["ClassModules/Options/*Options.lua<br/>Per-spec defaults + panel constructors"]
    end

    subgraph "🛠️ Options UI"
        OUI["Options/Options.lua<br/>+ ~22 Options/OptionsUi*.lua modules<br/>(tabs, color pickers, bar text editor,<br/>profiles, indicators, etc.)"]
        EM["Functions/EditMode.lua<br/>+ Libs/LibEditMode"]
    end

    subgraph "🔌 Integrations"
        WAGO["Functions/WagoCreator.lua<br/>TwintopsResourceBarAPI"]
        MIN["Functions/MinimapButton.lua"]
        NEWS["Functions/News.lua"]
        LOC["Localization/*"]
    end

    INIT --> CHAR
    INIT --> BARCLS
    INIT --> CMOD
    CMOD --> CCLS
    CMOD --> BARFN
    CMOD --> BTXT
    BARFN --> BARCLS
    BARFN --> VIS
    BARFN --> OVL
    BARFN --> THR
    CHAR --> SETTINGS
    SETTINGS --> PROFILES
    PROFILES --> IO
    OUI --> COPT
    OUI --> EM
    OUI --> PROFILES
    WAGO --> PROFILES
    WAGO --> IO
```

## Initialization Flow

```mermaid
flowchart TB
    A["🎮 PLAYER_SPECIALIZATION_CHANGED<br/>or Addon Load"] --> B["SwitchSpec()"]
    B --> B1["talents:GetTalents()"]
    B1 --> C["FillSpellData_Shadow()<br/>(populates spec spell tree<br/>+ barTextVariables)"]
    C --> D["LoadFromSpecializationCache()<br/>(merges profile + defaults into specCache)"]
    D --> D1["TargetData:New()"]
    D1 --> E["Assign RefreshLookupData_Shadow<br/>→ TRB.Functions.RefreshLookupData"]
    E --> E1["Initialize lookup / lookupLogic tables"]
    E1 --> F["Class:EventRegistration()<br/>⚠ MUST run before ConstructResourceBar"]
    F --> G["Character:EventRegistration()<br/>(generic events + UpdateResourceValues)"]
    G --> H["📡 Register WoW Events"]
    G --> I["Enable timerFrame OnUpdate"]
    F --> J["ConstructResourceBar()"]
    J --> JF["BarGroupsFactory:Create(specId)<br/>(per-class factory)"]
    JF --> JG["Populate TRB.Frames.barGroups<br/>(primary, secondary?, health,<br/>+ BarTypeRegistry custom bars)"]
    J --> K["RecreateThresholds()"]
    J --> L["ApplyBarGroupsLayout / Appearance"]
    L --> M["HideResourceBar()<br/>(sets isTracking)"]
    M --> N["TriggerResourceBarUpdates()"]
```

## Registries (Load-Time)

```mermaid
flowchart TB
    INIT["Init.lua load order"] --> R1
    INIT --> R2
    INIT --> R3
    INIT --> R4

    R1[("🗂 specRegistry<br/>compositeKey → entry<br/>e.g. 'priest_shadow'")]
    R2[("🗂 specRegistryByIds<br/>[classId][specId] → entry")]
    R3[("🗂 barTextVariablesRegistry<br/>compositeKey → FillBarTextVariables()")]
    R4[("🗂 BarTypeRegistry (singleton)<br/>key → BarTypeDefinition")]

    R4 --- TYPES["Registered bar types:<br/>• stagger (Brewmaster)<br/>• mana (Shadow, Balance, Elemental)<br/>• defensives (Prot Warrior)<br/>• holyWords (Holy Priest)<br/>• boneShield (Blood DK, stepped)<br/>• … extensible"]
```

| Registry | Source | Consumers |
| - | - | - |
| `specRegistry` / `specRegistryByIds` | `Init.lua` | Profile resolution, nav entries, validation |
| `barTextVariablesRegistry` | `ClassModules/Classes/*Classes.lua` | `EnsureSpecCache` for cross-spec editing |
| `BarTypeRegistry` (singleton) | `Init.lua` → `RegisterBuiltInTypes` | `BarGroupsFactory`, `ApplyBarGroupsLayout/Appearance`, options panels |

## Data Stores

```mermaid
flowchart LR
    subgraph "💾 Runtime State"
        SD[("snapshotData<br/>• snapshots[spellId]<br/>  • buff (SnapshotBuff)<br/>  • cooldown (SnapshotCooldown)<br/>• auraInstanceIds<br/>• casting<br/>• audio<br/>• attributes (resource,<br/>  resourceModified, isTracking…)")]
        L1[("lookup<br/>$insanity → 'cFF..150 r' (color-formatted)")]
        L2[("lookupLogic<br/>$insanity → 150")]
    end

    subgraph "💾 Per-Spec Cache"
        SC[("specCache[compositeKey]<br/>• talents<br/>• settings (profile-merged)<br/>• spellsData<br/>• snapshotData ref<br/>• barTextVariables<br/>  { icons, values }")]
    end

    subgraph "💾 Frames"
        BG[("TRB.Frames.barGroups<br/>• primary<br/>• secondary (combo points,<br/>  soul fragments, etc.)<br/>• health<br/>• mana? · stagger?<br/>• defensives? · holyWords?<br/>• boneShield? · …<br/>(dynamic, keyed by BarTypeRegistry)")]
    end

    subgraph "💾 Persisted (SavedVariables)"
        PROF[("settings.profiles<br/>• list[name][class][spec]<br/>• default { core, class.spec }<br/>• character[PlayerName-Realm]")]
        CORE[("settings.core<br/>(global addon settings,<br/>editMode.layouts)")]
    end

    PROF -->|Activate profile| SC
    CORE --> SC
    SD --> L1
    SD --> L2
```

## Indicator Color System

```mermaid
flowchart TB
    subgraph "💾 Per-Spec colors.shared"
        IC[("indicatorColors[key]<br/>• color (hex)<br/>• enabled<br/>• isGradient<br/>• targets[barKey] =<br/>  { bar, border, background }")]
        NO[("nodeOrder[]<br/>(flat indicator priority,<br/>last-writer-wins via reverse iter)")]
        GO[("gradientOrder[]<br/>(gradient indicators,<br/>always override flats)")]
    end

    subgraph "🛠 Options"
        PANEL["GenerateIndicatorColorsPanel()<br/>(spec-agnostic shared builder)"]
        CFG["IndicatorColorsPanelConfig<br/>• indicatorDefs / gradientDefs<br/>• barTargetDefs / elementDefs<br/>• endOfConfigs / overcapConfig"]
        CFG --> PANEL
        PANEL -->|Edit| IC
        PANEL -->|Reorder| NO
        PANEL -->|Reorder| GO
    end

    subgraph "🔁 Migration"
        MIG["Functions/Settings.lua<br/>Migrates legacy colors.bar.* /<br/>colors.border.* into colors.shared"]
        MIG -->|Backfill once| IC
    end

    subgraph "🎨 Runtime"
        UR["UpdateResourceBar()<br/>per class module"]
        UR -->|Reverse iter nodeOrder| RES["Resolve color per<br/>(bar, element)"]
        UR -->|Then gradientOrder| RES
        RES -->|Apply| BARGROUPS["TRB.Frames.barGroups<br/>(SetColor on BarNode /<br/>border / background)"]
    end
```

Notes:

- Each indicator can target **any combination** of `barKey + element` (bar fill, border, background).
- "Last-writer-wins via reverse iteration" means: the option list is shown top-down by priority, but the runtime iterates the list in reverse and overwrites — so the top entry of `nodeOrder` is the highest-priority indicator that "wins" when multiple are active.
- Gradients (e.g., overcap warning) iterate after flat indicators and always override.
- Specs without `colors.shared` get backfilled by the migration block in `Functions/Settings.lua`; missing the backfill causes `attempt to index local 'sharedSettings' (a nil value)`.

## Bar Infrastructure (OOP)

```mermaid
classDiagram
    class BarTypeDefinition {
        +string key
        +bool isMultiNode
        +int maxNodes
        +string minMaxMode
        +string colorCurveType
        +table thresholdLevels
        +table nodeColors
        +string visibilityKey
    }

    class BarTypeRegistry {
        <<singleton>>
        +Register(def)
        +Get(key)
        +RegisterBuiltInTypes()
    }

    class BarGroup {
        +Frame containerFrame
        +BarNode[] nodes
        +int maxNodes
        +bool isPrimary
        +GetNode(i)
        +Show()
        +Hide()
        +RebuildNodes()
        +SetMaxNodes(n)
        +ShowNodes(n)
    }

    class BarNode {
        +StatusBar frame
        +int width
        +int height
        +Frame border
        +table overlaySlots
        +table thresholds
        +bool isVisible
        +bool smooth
        +string fillDirection
        +SetValue(v)
        +SetMinMax(min, max)
        +SetColor(r,g,b,a)
        +SetColorCurve(curve)
        +GetOverlaySlot(name)
        +GetResourceFrame()
    }

    class OverlaySlot {
        +string name
        +string type
        +SetFullHeight()
        +CreateOverlay()
        +SetColor()
        +GetVerticalAnchorOffsets()
    }

    BarTypeRegistry "1" o-- "*" BarTypeDefinition
    BarGroup "1" o-- "*" BarNode
    BarNode "1" o-- "*" OverlaySlot
```

```mermaid
flowchart TB
    F["BarGroupsFactory:Create(specId)<br/>(per-class, in ClassModules/Classes/*Classes.lua)"] -->|new| BG["BarGroup"]
    F -->|new per node| BN["BarNode"]
    BG -->|stored on| FRAMES["TRB.Frames.barGroups[key]"]
    REG[("BarTypeRegistry")] -->|metadata for custom bars| F
    APL["ApplyBarGroupsLayout()"] --> FRAMES
    APP["ApplyBarGroupsAppearance()"] --> FRAMES
    APL -->|stepped mode| SMM["SetMinMax(i-1, i)<br/>per node"]
```

### Stepped Multi-Node Bars

Used for resources that come from `C_Spell.GetSpellCastCount` (a "secret value"), where every node receives the same raw count and clamps individually:

- **Soul Fragments** (Vengeance DH) — 6 nodes via secondary bar with `minMaxModeOverride = "stepped"` on `ConstructSecondaryBarGroup`.
- **Bone Shield** (Blood DK) — up to 12 nodes via BarTypeRegistry with `minMaxMode = "stepped"`.

Infrastructure (`ConstructAnchoredBarGroup`) sets `SetMinMax(i-1, i)` on every layout pass — class code must NOT manually call `SetMinMax` for stepped bars.

## WoW Event Handlers (Active Spec)

```mermaid
flowchart LR
    EV1["UNIT_POWER_UPDATE"] --> UP1["UpdateResourceValues()"]
    UP1 -->|"Write resource / mana / secondary"| SD[("snapshotData")]
    EV2["UNIT_AURA"] --> AU1["AuraUpdateEvent()"]
    AU1 -->|"Update SnapshotBuff via<br/>auraInstanceIds map"| SD
    EV3["UNIT_SPELLCAST_*"] --> SC1["SpellCastEvent()"]
    SC1 --> SC2["Class:SpellCast()"]
    SC2 -->|Track casting| SD
    EV4["PLAYER_REGEN_*"] --> CB1["Combat state change"]
    CB1 --> VIS["BarVisibility:ProcessBars()"]
    EV5["COMBAT_LOG_EVENT_UNFILTERED"] --> CL1["Combat log parser"]
    CL1 -->|"DoTs, charges,<br/>secret counts"| SD
    EV6["UNIT_HEALTH /<br/>UNIT_ABSORB_AMOUNT_CHANGED"] --> HP1["Health/Absorb handler"]
    HP1 --> SD
    EV7["EDIT_MODE_LAYOUTS_UPDATED"] --> EM1["EditMode handler"]
    EM1 -->|Anchor wrapper frame| BG[("TRB.Frames.barGroups")]
```

## Per-Tick Update Cycle (~0.05s)

```mermaid
flowchart TB
    TF["timerFrame:onUpdate()"] --> TR["TriggerResourceBarUpdates()"]
    TR --> UR["UpdateResourceBar()<br/>(spec-specific)"]
    UR --> US["UpdateSnapshot_Shadow()<br/>(refresh buff timers, cooldowns)"]
    US --> SD[("snapshotData")]
    UR --> HRB["HideResourceBar()<br/>⚠ must run OUTSIDE isTracking gate<br/>(it SETS isTracking)"]
    HRB --> VIS["BarVisibility:ProcessBars()"]
    VIS -->|"Show/Hide"| BG[("TRB.Frames.barGroups")]
    UR -->|isTracking only| UVAL["Update node values<br/>+ apply indicatorColors<br/>+ refresh thresholds + overlays"]
    UVAL --> BG
    UR --> URBT["BarText:UpdateResourceBarText()"]
    URBT --> RLDB["RefreshLookupDataBase()<br/>(stats, health, GCD)"]
    URBT --> RLD["RefreshLookupData_Shadow()<br/>(spec resources/buffs)"]
    RLD --> L1[("lookup (formatted strings)")]
    RLD --> L2[("lookupLogic (raw numbers)")]
    URBT --> PARSE["Parse $variables /<br/>conditionals → textFrames"]
    PARSE --> L1
    PARSE --> L2
```

### Key Loops

| Loop | Path | Purpose |
| - | - | - |
| **Event → Snapshot** | `UNIT_POWER_UPDATE` → `UpdateResourceValues()` → `snapshotData` | Capture resource changes from WoW API |
| **Snapshot → Lookup** | `RefreshLookupData_X()` reads `snapshotData` → writes `lookup` + `lookupLogic` | Transform raw data into bar-text variables |
| **Timer → Render** | `timerFrame:onUpdate` → `TriggerResourceBarUpdates` → `UpdateResourceBar` | Continuous polling drives all UI updates |
| **Indicator Resolution** | `nodeOrder` (reverse) → `gradientOrder` → `BarNode:SetColor` | Compute per-bar/element color each tick |
| **Visibility** | Combat/raid/mounted state → `BarVisibilityContext` → `BarGroup:Show/Hide` | Respect user visibility rules + EditMode |

## Options Infrastructure

```mermaid
flowchart TB
    subgraph "🔧 Panel Registration (Load-Time)"
        OI["ConstructOptionsPanel()"] --> RACNE["RegisterAllClassSpecNavEntries()"]
        RACNE --> ACS[("ALL_CLASS_SPECS<br/>13 classes × specs<br/>(40 entries, sorted)")]
        ACS --> RCH["RegisterClassHeader(classKey)"]
        ACS --> RSP["RegisterSpecPanel(classKey,<br/>compositeKey, label, nil, builder)"]
        RSP -->|"panel = nil<br/>(lazy)"| NAV[("navEntries[]")]
    end

    subgraph "🖱 First Click → Lazy Build"
        CLICK["User clicks spec in nav"] --> SC2["SelectCategory(compositeKey)"]
        SC2 --> CHECK{"panel == nil?"}
        CHECK -->|Yes| BUILD["builder() → BuildClassPanels(classKey)"]
        BUILD --> ENSURE["EnsureSpecCache(compositeKey)"]
        ENSURE --> ENSSET["EnsureSpecSettings(className)<br/>(load defaults if missing,<br/>backfill indicatorColors)"]
        ENSSET --> SETS[("TRB.Data.settings")]
        ENSURE --> NEWSC["SpecCache:New()"]
        ENSURE -->|Invoke| BTV[("barTextVariablesRegistry[compositeKey]()")]
        BTV --> POP["Populate barTextVariables<br/>(icons, values)"]
        BUILD --> PANEL["Build options panel<br/>via BuildTabGroup + per-spec<br/>tab constructors"]
        CHECK -->|No| SHOW["Show cached panel"]
    end

    subgraph "🛡 Live Preview Guard"
        CB["Options control callback"] --> IEAS{"IsEditingActiveSpec?"}
        IEAS -->|Yes| UPDATE["TriggerResourceBarUpdates +<br/>ApplyBarGroupsLayout/Appearance"]
        IEAS -->|No| SKIP["Save only, skip bar refresh"]
    end
```

### Tabs (Multi-Row Wrapping)

`OptionsUiTabs:BuildTabGroup(parent, namePrefix, tabDefinitions, yCoord)` measures `parent:GetWidth()` and wraps tabs to new rows (20px per row) automatically.

Standard tab keys (post-`barDisplay` split):

| Group | Keys |
| - | - |
| Per-bar | `<resource>Bar` (e.g., `energyBar`, `insanityBar`), `healthBar`, `staggerBar`, `manaBar`, `defensivesBar`, … |
| Cross-cutting | `indicatorColors` (must follow `healthBar`), `barTextures`, `barVisibility` |
| Structural | `thresholds`, `fontText`, `audioTracking`, `barText`, `resetDefaults` |

### Options Module Layout

```text
Options/
  Options.lua                    -- core/global panel, edit mode, reset
  OptionsFrame.lua               -- frame setup / category registration
  OptionsUi.lua                  -- shared layout helpers
  OptionsUiTabs.lua              -- BuildTabGroup (multi-row)
  OptionsUiColors.lua / OptionsUiColorPickers.lua
  OptionsUiIndicators.lua        -- GenerateIndicatorColorsPanel
  OptionsUiThresholds.lua
  OptionsUiBarText.lua / OptionsUiBarTextVariables.lua / OptionsUiBarTextEditor.lua
  OptionsUiProfiles.lua          -- profile dropdown UI
  OptionsUiProfilePopups.lua     -- import/export, copy, collision
  OptionsUiGlobalCopy.lua
  …  (~22 files total)
ClassModules/Options/<Class>Options.lua    -- per-spec defaults + tab constructors
```

## Profiles

```mermaid
flowchart TB
    subgraph "💾 settings.profiles"
        LIST[("list[profileName]<br/>= { core, class.spec, … }")]
        DEFL[("default<br/>{ core, class.spec }")]
        CHAR[("character[PlayerName-Realm]<br/>{ core, class.spec }")]
    end

    USER["User selects profile<br/>(spec or core scope)"] --> RESOLVE["Profiles:Resolve(scope)"]
    RESOLVE -->|"character override?"| CHAR
    RESOLVE -->|otherwise| DEFL
    RESOLVE --> ACTIVE["Active profile name"]
    ACTIVE --> COPY["Copy from LIST into TRB.Data.settings"]
    COPY --> SC[("specCache / settings")]

    IO_OUT["IO:ExportConfiguration()"] -->|encode| STR1["Export string"]
    IO_IN["IO:ImportConfiguration()"] -->|decode| LIST

    WAGOAPI["TwintopsResourceBarAPI<br/>(WagoUI hook)"] -->|"SetProfile / GetProfileKeys"| RESOLVE
```

Highlights:

- Per-character defaults (`character[...]`) override the global default for that specific char.
- Profile manager UI: copy whole class or single spec, rename, delete, import/export.
- Profile activation flushes settings, suppresses logout save, then reloads UI.

## EditMode + Visibility

```mermaid
flowchart TB
    EM["Functions/EditMode.lua<br/>(wraps LibEditMode-1.0)"] --> WRAP["Wrapper Frame<br/>(parent of barGroups)"]
    EM -->|Per-layout| LAYOUTS[("core.editMode.layouts[layoutId]<br/>{ anchor, x, y, … }")]
    WRAP --> BG[("TRB.Frames.barGroups")]

    VIS["BarVisibility:ProcessBars()"] --> CTX["BarVisibilityContext<br/>(inCombat, inRaid, mounted,<br/>vehicle, dragonriding, …)"]
    CTX --> ENTRY["BarVisibilityEntry<br/>per (settings, frame, rules)"]
    ENTRY -->|Evaluates| BG
    VIS --> BEM["BuildEditModeEntries()<br/>(forces all bars visible in EditMode)"]
```

## Bar Text System

```mermaid
flowchart TB
    REG_BTV["barTextVariablesRegistry[compositeKey]<br/>(load-time, in *Classes.lua)"] --> FBV["FillBarTextVariables(specCacheEntry)"]
    FBV --> GCI["GetCommonIcons(extra)"]
    FBV --> GCV["GetCommonValues(extra)"]
    GCI --> ICONS[("specCacheEntry.barTextVariables.icons")]
    GCV --> VALS[("specCacheEntry.barTextVariables.values")]

    EDIT["OptionsUiBarTextEditor"] -->|Read| ICONS
    EDIT --> VALS
    EDIT -->|Save user template| TEMPL[("settings.bars.X.text")]

    TICK["Per-tick UpdateResourceBarText()"] --> PARSE["Parse template:<br/>replace $variables,<br/>evaluate conditionals"]
    PARSE --> L1[("lookup")]
    PARSE --> L2[("lookupLogic")]
    PARSE --> TF["BarNode text frames<br/>(via Class:GetBarTextFrame)"]
```

Notes:

- Variables come from two layers: a common base (`GetCommonValues`) and spec extras passed by `FillBarTextVariables`.
- The bar text editor only sees variables already in `specCacheEntry.barTextVariables`, which is why cross-spec editing requires `EnsureSpecCache` to invoke the registry.
- Class modules implement `Class:GetBarTextFrame(relativeToFrame)` so the editor knows where each text frame anchors (primary node, secondary node N, etc.).

## Snapshot System

```mermaid
classDiagram
    class SnapshotData {
        +table snapshots
        +table auraInstanceIds
        +SnapshotCasting casting
        +table audio
        +Attributes attributes
        +table formatted
    }
    class Snapshot {
        +int spellId
        +SnapshotBuff buff
        +SnapshotCooldown cooldown
    }
    class SnapshotBuff {
        +bool isActive
        +number duration
        +number remaining
        +number applications
        +int auraInstanceId
    }
    class SnapshotCooldown {
        +bool onCooldown
        +int charges
        +int maxCharges
        +number rechargeTime
    }
    class SnapshotCasting {
        +int spellId
        +number startTime
        +number endTime
        +bool isChannel
    }

    SnapshotData "1" o-- "*" Snapshot
    Snapshot "1" o-- "1" SnapshotBuff
    Snapshot "1" o-- "1" SnapshotCooldown
    SnapshotData "1" o-- "1" SnapshotCasting
```

## Data Store Reference

### `TRB.Data.specRegistry` / `specRegistryByIds`

Canonical list of all 40 supported specializations, built at load time in `Init.lua`. Each entry is a `SpecRegistryEntry` with `{ classId, specId, className, specName, compositeKey }`. `specRegistryByIds[classId][specId]` provides an integer-index lookup.

### `TRB.Data.barTextVariablesRegistry`

Maps `compositeKey` → `FillBarTextVariables()` function. Populated by `ClassModules/Classes/*Classes.lua` at load time and consumed by `EnsureSpecCache` to lazily populate bar-text variables for non-active specs (needed for cross-spec editing).

### `TRB.Classes.BarTypeRegistry` (singleton)

Registry of `BarTypeDefinition`s describing custom (non–combo-point) secondary bars: `stagger`, `mana`, `defensives`, `holyWords`, `boneShield`, … . Provides metadata (max nodes, color curves, thresholds, stepped vs. continuous min/max) consumed by both runtime layout/appearance and the options panels.

### `TRB.Data.snapshotData`

The central runtime state object:

- `attributes.resource` / `resourceModified` — primary resource, raw and display-normalized.
- `attributes.mana` / `manaMax` — secondary mana for DPS specs (Shadow, Balance, Elemental).
- `attributes.isTracking` — set by `HideResourceBar` each tick; gates value updates in `UpdateResourceBar`.
- `snapshots[spellId].buff` / `.cooldown` — per-spell tracking.
- `auraInstanceIds` — fast map from WoW aura instance ID → `SnapshotBuff`.
- `casting` — current spellcast (start/end, channel).

### `TRB.Data.lookup` / `lookupLogic`

Two parallel tables produced by `RefreshLookupData_X()`:

- `lookup` — color-formatted strings (`"|cFF00FF00150|r"`) for bar text rendering.
- `lookupLogic` — raw numbers for conditional evaluation in bar text and indicator logic.

Both must be populated by every spec implementation (see `RefreshLookupDataBase` for shared base entries).

### `TRB.Data.specCache[compositeKey]`

Per-spec cache merging profile + defaults at switch time: `talents`, `settings`, `spellsData`, a reference to `snapshotData`, and `barTextVariables`. Created eagerly for the active class's specs and lazily for others via `EnsureSpecCache`.

### `TRB.Frames.barGroups`

OOP frame hierarchy keyed by bar key. Always contains `primary` and `health`. `secondary`, `mana`, `stagger`, `defensives`, `holyWords`, `boneShield`, etc. appear only for specs that need them. Replaces the legacy `barContainerFrame` / `resource2ContainerFrame` system entirely.

### `TRB.Data.character`

Character identity and state: `classId`, `specId`, `className`, `specName`, `compositeKey`, `inCombat`, `maxResource`, `resourceType`, etc. Used everywhere as the "what spec are we currently on" source of truth.

### `TRB.Data.settings.profiles`

SavedVariable structure storing profile data: a `list` of named profiles, a `default` map for global defaults, and a `character` map for per-character overrides. See the Profiles section above.

## Event Registration Summary (Active Spec)

| Event | Handler | Effect |
| - | - | - |
| `UNIT_POWER_UPDATE` | `UpdateResourceValues()` | Writes `snapshotData.attributes.resource` / `mana` / secondary |
| `UNIT_AURA` | `AuraUpdateEvent()` | Updates `SnapshotBuff` via `auraInstanceIds` |
| `UNIT_SPELLCAST_START/STOP/SUCCEEDED/CHANNEL_*` | `SpellCastEvent()` → `Class:SpellCast()` | Tracks `snapshotData.casting`, triggers ad-hoc snapshot refreshes |
| `PLAYER_REGEN_DISABLED/ENABLED` | Combat state | Toggles `inCombat` and runs `BarVisibility:ProcessBars()` |
| `COMBAT_LOG_EVENT_UNFILTERED` | Combat log parser | DoT/HoT tracking, secret-value counters (Soul Fragments, Bone Shield), spec-specific events |
| `UNIT_HEALTH` / `UNIT_ABSORB_AMOUNT_CHANGED` | Health/absorb handler | Drives the health bar + absorb overlays |
| `EDIT_MODE_LAYOUTS_UPDATED` | EditMode handler | Re-anchors `TRB.Frames.barGroups` wrapper frame |
| `PLAYER_SPECIALIZATION_CHANGED` / `PLAYER_ENTERING_WORLD` | `SwitchSpec()` | Full spec re-init |

## Update Cycle Summary

The addon uses a hybrid event-driven + polling architecture:

1. **Event-Driven** — WoW events write into `snapshotData` immediately.
2. **Polling** — `timerFrame:onUpdate()` runs ~every 0.05s.
3. **Visibility & Tracking** — `HideResourceBar` evaluates `BarVisibilityContext`, sets `isTracking`.
4. **Lookup Refresh** — `RefreshLookupData[Base|_Spec]` repopulates `lookup` / `lookupLogic`.
5. **Bar Rendering** — Node values, indicator colors, thresholds, and overlays applied to `barGroups`.
6. **Bar Text** — Template parsing rewrites text frames from the lookup tables.

This keeps the UI responsive while keeping event handlers narrow and well-defined.
