# Addon Architecture Diagram

The system architecture of Twintop's Resource Bar (TRB). One repository builds four addons, one per game: Live (World of Warcraft: Midnight), Forever (World of Warcraft: Forever), Classic (World of Warcraft Classic), and TBC (The Burning Crusade Classic). They share everything under `Core/` and differ only in what each `Flavors/<Flavor>/` folder declares. Live's Shadow Priest is the running example; the diagrams cover the systems every specialization of every flavor uses.

## Flavors

| | Live | Forever | Classic | TBC |
| - | - | - | - | - |
| Folder | `Flavors/Mainline` | `Flavors/Forever` | `Flavors/Classic` | `Flavors/TBC` |
| TOC | `TwintopInsanityBar.toc` (root) | `Flavors/Forever/TwintopInsanityBar.toc` | `Flavors/Classic/TwintopInsanityBar.toc` | `Flavors/TBC/TwintopInsanityBar.toc` |
| Interface | 120105 | 16001 | 11509 | 20506 |
| SavedVariables | `TwintopInsanityBarSettings` | `TwintopInsanityBarForeverSettings` | `TwintopInsanityBarClassicSettings` | `TwintopInsanityBarTBCSettings` |
| Class namespace | `TRB.Classes.Mainline` | `TRB.Classes.Forever` | `TRB.Classes.Classic` | `TRB.Classes.TBC` |
| Specializations | 40 (13 classes) | 9 (one `general` spec per class) | 9 (one `general` per class) | 9 (one `general` per class) |
| Class modules | Hand-written per class | Templates (Druid hand-written) | Templates (Druid hand-written) | Templates (Druid hand-written) |
| Secret values, Cooldown Manager, PvP talents | Yes | Yes | No | No |
| Flavor-only features | Skyriding | Swing timers (`PLAYER_SWING`), Five Second Rule, totem elements | Swing timers (combat log), Five Second Rule, totem elements, talent tabs | As Classic |

**Rule:** Core never names a flavor, class, spec, spell, or bar. A flavor declares what it has (its manifest, `Resources.lua`, `Stats.lua`, spec descriptors, and bar types) and Core reads it generically. `build/lint-core.ps1` checks part of this.

### Load Order

Every TOC loads the same interleaved stages; each XML file says why it sits where it does.

```mermaid
flowchart LR
    LIBS["Libs<br/>(LibStub, LibSharedMedia,<br/>LibEditMode, LibCustomGlow, …)"] --> MAN["Flavor Manifest.lua<br/>+ Stats.lua<br/>(sets TRB.Flavor)"]
    MAN --> S1["Core/Stage1.xml<br/>FlavorRegistry, Localization,<br/>VersionGate, CurveMemo,<br/>Core/Classes/*, Init.lua,<br/>AudioCues"]
    S1 --> FC["Flavor Classes.xml<br/>Resources.lua, Skyriding.lua (Live),<br/>Templates/Archetypes.lua (others),<br/>ClassModules/Classes/*Classes.lua"]
    FC --> S2["Core/Stage2.xml<br/>Core/Functions/*<br/>(Bootstrap last),<br/>Core/Options/*"]
    S2 --> FR["Flavor Runtime.xml<br/>Templates/Runtime.lua (others),<br/>ClassModules/BarTypes/*,<br/>Migrations, News,<br/>ClassModules/*.lua"]
    FR --> S3["Core/Stage3.xml<br/>Core News"]
    S3 --> FO["Flavor Options.xml<br/>Templates/Options.lua (others),<br/>ClassModules/Options/*Options.lua"]
```

- Class definitions and options load for every class (the options panel can edit any class). A class runtime module returns early unless it is the player's class.
- `Core/FlavorRegistry.lua` validates the manifest, fills defaults, and builds the class and spec registries from `TRB.Flavor.classes`.
- `Core/Functions/VersionGate.lua` blocks the addon when the client doesn't match the TOC's `X-TargetInterface` or the manifest's `IsClientMatch()`. Bootstrap, Init, and Profiles check `IsBlocked()`, and a blocked load leaves the saved variables untouched.

### What a Flavor Declares (`TRB.Flavor`)

| Group | Fields |
| - | - |
| Identity | `id`, `nameKey`, `classNamespace`, `savedVariablesName`, `IsClientMatch`, `coreNewsLabel`, `newsContent` |
| Classes and specs | `classes` (class id, token, module name, specs with `specGlobalId` and max `resources`), `GetSpecializationIndex`, `ReadTalentRanks`, `talentEvents`, `pvpTalents` |
| Data | `stats` and `statEvents` (`Stats.lua`), `resourceTypes` and `globalBarTextAnchorFrames` (`Resources.lua`), `gcdSpellId`, `manaVisibilityMax`, `ResolveSpellRankId`, `DefaultCastbarTickProfiles` |
| Capabilities | `secretValues`, `cooldownManager`, `auraContainersInCombat`, `playerAuras`, `skyriding`, `swingTimers`, `blizzardSwingTimer`, `swingSpells`, `fiveSecondRule`, `totemElements`, `specOwnedTotems`, `blizzardTotemFrame`, `thresholdsRequireKnown`, `unavailableVisibilityConditions` |
| Migrations | `PortForwardSettings`, `DefaultManualUpdateChecks`, `RunManualUpdateChecks`, `OnBarTextSeeded` (`Migrations.lua`) |

`TRB.Flavor.GetSavedVariables()` / `SetSavedVariables()` and `TRB.Flavor.GetClassModule(name)` (which returns `TRB.Classes[classNamespace][name]`) are the only ways Core reaches a flavor's saved variables and class tables.

## High-Level Component Map

```mermaid
flowchart LR
    subgraph FLV["🧭 Flavor (Flavors/Flavor)"]
        MAN["Manifest.lua · Stats.lua<br/>Resources.lua · Skyriding.lua"]
        CCL["ClassModules/Classes/*Classes.lua<br/>spells, BarGroupsFactory,<br/>SpecDescriptor, FillBarTextVariables"]
        BT["ClassModules/BarTypes/*<br/>class bar types"]
        CMOD["ClassModules/*.lua<br/>runtime per class"]
        COPT["ClassModules/Options/*Options.lua<br/>defaults + panels"]
        TPL["Templates/Archetypes, Runtime, Options<br/>(Forever, Classic, TBC)"]
        MIG["Migrations.lua · News.lua"]
    end

    subgraph CORE["🧠 Core Foundation"]
        REG["FlavorRegistry.lua<br/>registries"]
        INIT["Init.lua<br/>TRB.Data, frames, tick,<br/>BarTypeRegistry built-ins"]
        BOOT["Functions/Bootstrap.lua<br/>load, deferred setup,<br/>spec switch events"]
        CHAR["Functions/Character.lua<br/>state, generic events,<br/>spec cache composition"]
        SET["Functions/Settings.lua<br/>defaults, cleanup, reconcile"]
        PROF["Functions/Profiles.lua · IO.lua"]
    end

    subgraph BARS["🎨 Bars"]
        BARCLS["Classes/Bar.lua<br/>BarNode · BarGroup<br/>BarTypeDefinition · BarTypeRegistry"]
        BARFN["Functions/Bar.lua<br/>ConstructBarGroups, layout,<br/>appearance, pet and totem updates"]
        OVL["Classes/OverlaySlot.lua"]
        VIS["Classes/BarVisibility.lua"]
        THR["Functions/Threshold.lua<br/>ThresholdCooldowns.lua<br/>Classes/ThresholdLine.lua"]
        COL["Functions/Color.lua · Glow.lua<br/>CurveMemo.lua"]
        BTXT["Functions/BarText.lua"]
    end

    subgraph SELF["⏱️ Shared Bars"]
        CAST["Castbar.lua<br/>TargetCastbar.lua"]
        OTH["OtherBars.lua<br/>(timer bars)"]
        SKY["Skyriding.lua"]
        TOT["Totems.lua"]
        CUS["CustomBars.lua"]
    end

    subgraph READ["📡 Game Data"]
        SC["SpellCast.lua"]
        AUR["Aura.lua · AuraEngine.lua"]
        CDM["CooldownManager.lua"]
        MISC["Talent.lua · Item.lua"]
        SNAP["Classes/Snapshot.lua · Spell.lua<br/>Target.lua · Talent.lua"]
    end

    subgraph UI["🛠️ Options and Integrations"]
        OUI["Core/Options/*<br/>(33 files)"]
        EM["EditMode.lua · Preview.lua"]
        INT["WagoCreator.lua · MinimapButton.lua<br/>News.lua · AudioCues.lua · Localization"]
    end

    MAN --> REG
    REG --> INIT
    CCL --> REG
    TPL --> CCL
    TPL --> CMOD
    TPL --> COPT
    BT --> BARCLS
    BOOT --> CMOD
    CMOD --> CHAR
    CMOD --> BARFN
    CMOD --> BTXT
    CMOD --> SNAP
    CHAR --> SET
    SET --> MIG
    SET --> PROF
    BARFN --> BARCLS
    BARFN --> OVL
    BARFN --> VIS
    BARFN --> THR
    BARFN --> COL
    BARFN --> SELF
    READ --> SNAP
    OUI --> COPT
    OUI --> EM
    OUI --> PROF
    INT --> PROF
```

## Class Modules: Hand-Written and Templates

| | Live | Forever, Classic, and TBC |
| - | - | - |
| Spells and bar text variables | `<Class>Classes.lua`: one `SpecializationSpellsBase` subclass per spec, with `FillBarTextVariables` | `Templates/Archetypes.lua` `DefineClass(className, { general = archetype })` generates them from an archetype (mana, rage, energy, or energy with combo points) |
| Bar groups | `<Class>.BarGroupsFactory:CreateForSpec(specId, parent)` and `GetSpecConfiguration(specId)` | Generated: primary, optional secondary, health |
| Runtime | `<Class>.lua`: `Setup_<Spec>`, `FillSpellData_<Spec>`, `RefreshLookupData_<Spec>`, `UpdateSnapshot_<Spec>`, `UpdateResourceBar`, `SwitchSpec`, `ConstructResourceBar`, `specValidVars` | `Templates/Runtime.lua` `Install(className)`; a class adds tracking through hooks: `UpdateClassSnapshot`, `RefreshClassLookupData`, `IsValidClassVariable`, `HasClassTimers`, `OnSpellCastSucceeded`, `CheckClassCharacter` |
| Options | `<Class>Options.lua`: `LoadDefaultSettings`, `<Spec>LoadDefaultBarTextSettings`, `ConstructOptionsPanel` | `Templates/Options.lua` `Install(className)`; most files are one line |

Druid is hand-written in every flavor (forms change the resource and the bars). Classes that track something specific on Forever, Classic, or TBC (Priest Inner Fire, Rogue Slice and Dice, Mage Arcane Blast, Shaman Elemental Shield, Warrior stances) extend the template through its hooks.

Every class runtime overrides the same `TRB.Functions.Class` methods Core calls: `CheckCharacter`, `EventRegistration`, `HideResourceBar`, `TriggerResourceBarUpdates`, `SpellCast`, `IsValidVariableForSpec`, `GetBarTextFrame`, and `HasActiveTimers`, with optional ones such as `RecreateThresholds`, `HasEventDrivenCombatText`, and `OnPlayerUnitAura`. It registers itself with `Bootstrap:RegisterClassModule`.

### Spec Descriptors

`Core/Classes/SpecDescriptor.lua` holds what a specialization declares so Core never has to name it: its mana bar, secondary bar (and its `minMaxMode`), Druid forms, talent-gated bars, bar text anchor frames, cooldown spells, Custom Bar defaults, empowered casts, pet, totems, timer bars, ranged attacks, threshold categories, export extras, and slash commands. Descriptors are declared in the flavor's `*Classes.lua` (or by `DefineClass`) and stored on the spec's registry entry. Core reads them with `Character:GetSpecDescriptor` and `GetActiveSpecDescriptor`.

## Initialization Flow

```mermaid
flowchart TB
    A["ADDON_LOADED"] --> GATE{"VersionGate:IsBlocked()?"}
    GATE -->|yes| STOP["Popup / chat message,<br/>saved variables untouched"]
    GATE -->|no| LS["Bootstrap LoadSettings<br/>• Profiles:ReplaceSavedWithResolvedPieces<br/>• Settings:PortForwardSettings (flavor Migrations)<br/>• Class LoadDefaultSettings + seed bar text<br/>• Table:Merge, CleanupSettings, manual update checks<br/>• visibility presets, FillSpecializationCache"]
    LS --> PL["PLAYER_LOGIN<br/>Profiles: EnsureStructure, PortForwardAll,<br/>ApplyToRuntime, normalize"]
    PL --> DEF["StartDeferredSetup<br/>(next frame + 1 s, so other addons' media registers)"]
    DEF --> FSD["fillSpellData for every spec"]
    FSD --> SW["SwitchSpec()"]
    SW --> REL["CooldownManager:RelinkActiveConditions<br/>Aura:RefreshConditionSpells"]
    REL --> OPT["Class ConstructOptionsPanel(specCache)"]
    OPT --> CRB["ConstructResourceBar (again)"]
    CRB --> ER["Class:EventRegistration()"]
    ER --> NEWS["News:Init, Skyriding / Totems<br/>enable prompts, OnReady"]

    EV["PLAYER_ENTERING_WORLD · PLAYER_SPECIALIZATION_CHANGED<br/>TRAIT_CONFIG_UPDATED · flavor talentEvents"] --> RT["Bar:QueueRenderTransition<br/>(hide during the switch)"]
    RT --> SW2["SwitchSpec() ~0.1 s later"]
    LO["PLAYER_LOGOUT"] --> FL["Profiles:FlushActive<br/>Flavor.SetSavedVariables(settings)"]
```

### `SwitchSpec` (Shadow Priest)

```mermaid
flowchart TB
    S["SwitchSpec()"] --> T0["prevLookupState = {}, lookupDirty = true<br/>QueueRenderTransition('switchSpec')"]
    T0 --> T1["specId = TRB.Flavor.GetSpecializationIndex()<br/>talents:GetTalents() (Flavor.ReadTalentRanks)"]
    T1 --> T2["FillSpellData_Shadow()"]
    T2 --> T2a["Setup_Shadow: FillSpecializationCacheSettings;<br/>on a spec change, DestroyBarGroups +<br/>BarGroupsFactory:CreateForSpec(3, UIParent)<br/>→ TRB.Frames.barGroups"]
    T2 --> T2b["spellsData:FillSpellData()<br/>ShadowSpells.FillBarTextVariables()"]
    T2a --> T3
    T2b --> T3["Character:LoadFromSpecializationCache()<br/>(character, spellsData, talents,<br/>barTextVariables, snapshotData)"]
    T3 --> T4["TargetData:New()<br/>TRB.Functions.RefreshLookupData = RefreshLookupData_Shadow<br/>lookup / lookupLogic reset"]
    T4 --> T5["Class:EventRegistration()<br/>specSupported, resource, resource2"]
    T5 --> T6["Character:EventRegistration()<br/>combat events, Aura, CooldownManager, SpellCast,<br/>shared bars, character events, range checks,<br/>ThresholdCooldowns, timer OnUpdate"]
    T6 --> T7["EditMode:Initialize, RecreateThresholds,<br/>ApplyBarGroupsLayout / Appearance,<br/>RegisterAllTreeRoots, CreateBarTextFrames,<br/>HideResourceBar"]
    T7 --> T8["ConstructResourceBar()<br/>→ Bar:ConstructBarGroups()"]
    T8 --> T9["Ensure shared groups (cast bars, timer bars, pet,<br/>totems, Skyriding, Custom Bars),<br/>layout, appearance, bar text frames,<br/>BarVisibility:MarkDirty"]
    T9 --> T10["After 0.05 s: CheckCharacter, ResetCaches,<br/>UpdateHealthValues, TriggerResourceBarUpdates"]
```

The template runtime's `SwitchSpec` runs the same steps, rebuilding the bars only when `barConstructedForSpec` changes.

## Registries

| Registry | Built by | Read by |
| - | - | - |
| `TRB.Data.classRegistry*`, `specRegistryOrder`, `specRegistry` (`compositeKey`, e.g. `priest_shadow`), `specRegistryByIds[classId][specId]` | `Core/FlavorRegistry.lua` from `TRB.Flavor.classes` | Everything that names a spec; entries carry `classId`, `specId`, `specGlobalId`, names, `compositeKey`, `resources`, and `descriptor` |
| `TRB.Data.barTextVariablesRegistry` (`compositeKey` → `FillBarTextVariables`) | Flavor `*Classes.lua`, `Templates/Archetypes.lua` | `Character:EnsureSpecCache`, the Bar Text Variables panel |
| `TRB.Classes.BarTypeRegistry` (singleton, key → `BarTypeDefinition`) | `RegisterBuiltInTypes()` from `Init.lua` for shared bars; `Flavors/*/ClassModules/BarTypes/*` for class bars; `CustomBars:SyncRegistry` for Custom Bars | Layout, appearance, visibility, options, bar text anchors |
| `audioCueRegistry` | `AudioCues:Register` from flavor class files | Audio cue options and firing |
| `castbarTickProfilesRegistry`, `castbarTickModifiersRegistry`, `itemSetRegistry` | Flavor `*Classes.lua` | Cast bar ticks, set bonuses |
| `TRB.Data.statsByBucket`, `statEventBuckets` | `FlavorRegistry.lua` from `TRB.Flavor.stats` | Stat reads and their events |

Registered bar types:

| Source | Keys |
| - | - |
| Core built-ins | `mana`, `utility`, `castbar`, `targetCastbar`, `focusCastbar`, `petCastbar`, `gcd`, `fatigue`, `breath`, `feignDeath`, `petHealth`, `petPower`, `totems`; `fiveSecondRule` and `mainHandSwing` / `offHandSwing` / `rangedSwing` where the flavor has them; `skyridingSpeed`, `skyridingCharges`, `whirlingSurge`, `secondWind` with Skyriding |
| Live class bars | Warrior `defensives`, `whirlwind`, `enrage`; Priest `holyWords`, `lightweaver`; Death Knight `boneShield`, `coagulatingBlood`; Mage `fireBlastCharges`, `shatter`, `arcaneSalvo`; Monk `brews`, `stagger`; Druid `ironfur`; Evoker `ebonMight`, `dragonrage`; Shaman `elementalBlastBuffs` |
| Forever class bars | Druid `eclipse`, `rage`, and `energy` (plus template secondaries such as Arcane Blast and Elemental Shield) |
| Classic and TBC class bars | Druid `rage` and `energy` |
| Custom Bars | `custom_<id>`, per spec |

## Data Stores

```mermaid
flowchart LR
    subgraph "💾 Runtime State"
        SD[("TRB.Data.snapshotData<br/>• snapshots[spellId] { spell, buff, cooldown }<br/>• targetData • casting • audio<br/>• attributes (resource, isTracking, gcdDuration, …)<br/>• formatted (display strings, additionalPower)<br/>• auraInstanceIds")]
        L1[("TRB.Data.lookup<br/>$insanity → display string")]
        L2[("TRB.Data.lookupLogic<br/>$insanity → plain value")]
        CB[("TRB.Data.castbar / petCastbar<br/>targetCastbar / focusCastbar")]
        RI[("TRB.Data.resolvedIndicators<br/>shared bars' colors, end caps, glows")]
    end

    subgraph "💾 Per-Spec Cache"
        SC[("TRB.Data.specCache[compositeKey]<br/>• character • talents • settings (composed)<br/>• spellsData • snapshotData<br/>• barTextVariables { icons, values }")]
    end

    subgraph "💾 Frames"
        BG[("TRB.Frames.barGroups[key]<br/>primary, secondary, health, class bar types,<br/>castbar, targetCastbar, focusCastbar, petCastbar,<br/>timer bars, petHealth, petPower, totems,<br/>Skyriding bars, custom_*")]
        TXT[("TRB.Frames.textFrames[]")]
    end

    subgraph "💾 Saved (one global per flavor)"
        PROF[("settings.profiles<br/>list · default · character")]
        CORE[("settings.core<br/>Global Options, global bar text,<br/>editMode.layouts, visibilityPresets,<br/>glows, global[class][spec] Use Global flags")]
        SPEC[("settings.class.spec<br/>per-spec settings")]
    end

    PROF -->|"resolve + merge"| CORE
    PROF -->|"resolve + merge"| SPEC
    CORE -->|"FillSpecializationCacheSettings"| SC
    SPEC -->|"FillSpecializationCacheSettings"| SC
    SC -->|"LoadFromSpecializationCache"| SD
    SD --> L1
    SD --> L2
```

`Character:FillSpecializationCacheSettings` composes a spec's runtime settings: each section that follows Global Options (Use Global) takes the core piece, Global Bar Text entries are merged ahead of the spec's own, and the bars, colors, and thresholds come from the spec.

## Indicator Color System

```mermaid
flowchart TB
    subgraph "💾 Per-Spec colors.shared"
        IC[("indicatorColors[key]<br/>• color / color2 / gradientDirection<br/>• enabled • isGradient<br/>• targets[barKey] = { bar, channel, border,<br/>  background, tick, endCap, glows }<br/>• modifiers { notActive, onlyInCombat }<br/>• custom { conditions } (CDM, aura, threshold)<br/>• copyOf (built-in copies, copy_n)")]
        NO[("nodeOrder[]<br/>flat priority, top wins")]
        GO[("gradientOrder[]<br/>first met wins")]
        RM[("removed[builtInKey]")]
    end

    subgraph "🛠 Options"
        PANEL["GenerateIndicatorColorsPanel()<br/>(OptionsUiIndicators.lua)"]
        CFG["IndicatorColorsPanelConfig<br/>indicatorDefs, gradientDefs, barTargetDefs,<br/>elementDefs, endOfConfigs, overcapConfig,<br/>stacksConfigs, thresholdLabels"]
        CFG --> PANEL
        PANEL -->|"edit, add built-in copy,<br/>add custom, Edit menu"| IC
        PANEL -->|reorder| NO
        PANEL -->|reorder| GO
    end

    subgraph "🔁 Load and Import"
        REC["Settings:ReconcileSharedIndicators<br/>(missing built-ins appended, copies kept,<br/>deleted built-ins stay out)"]
        REC --> IC
    end

    subgraph "🎨 Runtime (each tick, isTracking)"
        UR["UpdateResourceBar()<br/>builds conditionMap"] --> AIC["Color:ApplyIndicatorColors(shared, conditionMap,<br/>barColorMap, overrides)"]
        AIC --> C1["1. Custom and copy conditions<br/>into conditionMap"]
        C1 --> C2["2. gradientOrder forward:<br/>first met gradient per element"]
        C2 --> C3["3. nodeOrder in reverse:<br/>flat colors, top entry wins; glows"]
        C3 --> OUT["Spec bars: barColorMap<br/>Shared bars: resolvedIndicators<br/>End caps, glows"]
        OUT --> NODE["BarNode SetColor / SetColorCurve,<br/>border, background, ApplyNodeIndicators<br/>(glow, gradient, end cap)"]
    end
```

- An indicator can target any combination of bar and element, including the shared bars (health, cast bars, pet bars, totems).
- Modifiers flip or gate a condition where it is tested: **Not Active** inverts it, **Only In Combat** keeps it off out of combat.
- Flat colors are the base; a met gradient builds a color curve from that base to its own color at its threshold, evaluated by the game (`UnitPowerPercent(…, curve)`), so it only shows above the threshold.
- On Classic and TBC, Overcap is a flat indicator in the priority list instead of a gradient.

## Bar Infrastructure (OOP)

```mermaid
classDiagram
    class BarTypeDefinition {
        +string key
        +string displayName
        +bool isMultiNode
        +int maxNodes
        +string minMaxMode
        +string colorCurveType
        +table thresholdLevels
        +table nodeColors
        +string visibilityKey
        +string settingsPath
        +bool isSelfDriven
        +bool usesSecretValue
        +string endCapMode
        +bool isUserBar
        +GetSettings()
        +GetColors()
        +GetTextures()
        +GetOrderedNodeKeys()
    }

    class BarTypeRegistry {
        <<singleton>>
        +Register(def)
        +Get(key)
        +RegisterBuiltInTypes()
        +GetBarTypesForSpec(classId, specId)
        +GetBarGroup(barKey, classId, specId)
        +IsBarInScope(barKey, classId, specId)
        +SpecHasPet(classId, specId)
        +IsSelfDriven(key)
    }

    class BarGroup {
        +Frame containerFrame
        +BarNode[] nodes
        +int nodeCount
        +int maxNodes
        +bool isPrimary
        +bool isVisible
        +number targetAlpha
        +table chargeTracker
        +GetNode(i)
        +SetMaxNodes(n)
        +ShowNodes(n)
        +RebuildNodes()
        +Show()
        +Hide()
        +UpdateFade()
        +ApplyLayout()
        +EnableChargeTracker()
    }

    class BarNode {
        +StatusBar frame
        +number border
        +table overlaySlots
        +table thresholds
        +string fillDirection
        +bool smooth
        +table endCapConfig
        +int appearanceVersion
        +SetValue(v)
        +SetMinMax(min, max)
        +SetTimerDuration(durationObject)
        +SetColor(argb)
        +SetColorCurve(result)
        +SetBorderColorCurve(result)
        +GetOrCreateOverlaySlot(name)
        +ApplyEndCap(entry)
        +GetFrame()
    }

    class OverlaySlot {
        +string slotName
        +BarNode parentNode
        +bool fullHeight
        +CreateOverlay()
        +CreateAppendedOverlay()
        +CreateInsetOverlay()
        +CreateRangeOverlays()
        +CreateEndCap()
        +GetFillEdgeAnchorOffsets()
    }

    class ThresholdLine {
        +Over()
        +Under()
        +Unusable()
        +ColorByUsable()
        +ColorByCooldown()
        +ApplyCostCurve()
    }

    BarTypeRegistry "1" o-- "*" BarTypeDefinition
    BarGroup "1" o-- "*" BarNode
    BarNode "1" o-- "*" OverlaySlot
    BarNode "1" o-- "*" ThresholdLine
```

```mermaid
flowchart TB
    F["Spec BarGroupsFactory:CreateForSpec(specId, parent)<br/>(flavor *Classes.lua or Templates/Archetypes)"] -->|"primary, secondary?, health,<br/>class bar types"| BG[("TRB.Frames.barGroups")]
    REG[("BarTypeRegistry")] -->|"GetBarTypesForSpec reads the<br/>factory's GetSpecConfiguration"| F
    CBG["Bar:ConstructBarGroups()"] -->|"Ensure cast bars, timer bars, pet bars,<br/>totems, Skyriding, Custom Bars"| BG
    APL["Bar:ApplyBarGroupsLayout()"] --> BG
    APP["Bar:ApplyBarGroupsAppearance()"] --> BG
    APL -->|"stepped mode"| SMM["SetMinMax(i-1, i) per node"]
```

Each bar belongs to one options grouping, from `BarTypeRegistry:GetBarGroup`: `spec`, `castbar` (all four cast bars), `otherBars` (the timer bars, shown in the options as Timer Bars), `petBars`, `totems` (Global Options only; a spec's Totems bar follows its placement into `spec` or `otherBars`), `skyriding`, or `customBars`.

### Overlays and End Caps

`OverlaySlot` draws everything layered on a node: full-height overlays, appended overlays (a cast's incoming gain past the fill edge), inset overlays (a spend inside the fill), range overlays (recoloring a value range), and the End Cap. Overlays anchor to the raw fill edge and clip on both axes.

### Stepped Multi-Node Bars

For counts the game only gives as a secret value, every node receives the same raw count and clamps itself with `SetMinMax(i-1, i)`:

- **Bone Shield** (Blood, Live): `minMaxMode = "stepped"`, 12 nodes, from `C_Spell.GetSpellCastCount`.
- **Soul Fragments** (Vengeance, Live): the spec descriptor declares `secondary = { minMaxMode = "stepped" }`, passed to `ConstructSecondaryBarGroup` as the override.
- Also Fire's secondary, Shatter, Skyriding Charges, and Second Wind.

Layout sets the per-node range on every pass (`ConstructAnchoredBarGroup`, `ApplySecondaryNodeMinMax`); class code never calls `SetMinMax` for stepped bars.

## Shared Bars and Their Updaters

| Bars | Code | Driven by |
| - | - | - |
| Player and pet cast bars | `Castbar.lua` (`CastbarRenderer`), models in `Classes/Castbar.lua` | Own per-frame OnUpdate (self-driven) |
| Target and Focus cast bars | `TargetCastbar.lua` | Own updater frame (self-driven) |
| Timer bars: GCD, Fatigue, Breath, Feign Death, swing timers, Five Second Rule | `OtherBars.lua` | Own updater frame (self-driven) |
| Skyriding bars | `Skyriding.lua` + `Flavors/Mainline/Skyriding.lua` | Own updater frame (self-driven) |
| Pet Health and Pet Power | `Bar:UpdatePetBars` | The class update in the tick |
| Totems | `Totems.lua` (`Render`), `PLAYER_TOTEM_UPDATE` | The class update in the tick |
| Custom Bars | `CustomBars.lua` (`Render`); sources: snapshot, spell, Cooldown Manager, aura | The tick, before the class update |

Self-driven bars draw themselves, set their own visibility (counted as showing by `ProcessBars`), and park in their placement while Preview Mode or Edit Mode shows every bar.

## WoW Event Handlers (Active Spec)

```mermaid
flowchart LR
    EV1["UNIT_POWER_UPDATE / FREQUENT / MAXPOWER"] --> UP1["Character:UpdateResourceValues()<br/>(other powers marked dirty)"]
    UP1 --> SD[("snapshotData")]
    EV2["UNIT_AURA (player)"] --> AU1["Aura:AuraUpdateEvent()<br/>secret payload → deferred RefreshAllBuffs"]
    AU1 --> SD
    EV3["UNIT_SPELLCAST_*"] --> SC1["SpellCast: UpdateGCD,<br/>Castbar:OnSpellCastEvent,<br/>Class:SpellCast()"]
    SC1 --> SD
    EV4["PLAYER_REGEN_* · ENCOUNTER_*"] --> CB1["inCombat, combatStartTime,<br/>lookupDirty, BarVisibility:MarkDirty"]
    EV5["UNIT_HEALTH / ABSORB / HEAL_PREDICTION"] --> HP1["MarkHealthDirty<br/>(flushed in the tick)"]
    EV6["SPELL_UPDATE_COOLDOWN / CHARGES"] --> TC["ThresholdCooldowns, OtherBars (GCD),<br/>Skyriding, some classes"]
    EV7["SPELL_ACTIVATION_OVERLAY_*"] --> PROC["Class proc tracking"]
    EV8["PLAYER_TARGET_CHANGED · SPELL_UPDATE_USABLE"] --> DIRTY["Range and usable caches,<br/>MarkDirty, lookupDirty"]
    EV9["Mount, zone, group, vehicle,<br/>pet battle, stealth, death"] --> VIS["BarVisibility:MarkDirty"]
    EV10["COOLDOWN_VIEWER_*"] --> CDM["CooldownManager index"]
    EV11["PLAYER_TOTEM_UPDATE"] --> TOT["Totems"]
    EV12["PLAYER_SWING (Forever)<br/>COMBAT_LOG_EVENT_UNFILTERED (Classic, TBC)"] --> SWG["OtherBars swing timers"]
    EV13["UNIT_COMBAT (Forever)"] --> CHG["Inner Fire and<br/>Elemental Shield charges"]
    EV14["LibEditMode callbacks<br/>layout · enter · exit"] --> EM1["EditMode"]
    EM1 --> BG[("barGroups")]
```

Live registers no combat log events. Combat events are read only for Classic's and TBC's swing timers and Forever's charge counters.

## Per-Tick Update Cycle (20 Hz)

```mermaid
flowchart TB
    TF["timerFrame:onUpdate() every 0.05 s"] --> PRE["Latency refresh, CurveMemo on,<br/>SpellBase tick time, FlushHealthValues,<br/>AudioCues:UpdateBuffCues,<br/>CustomBars:Render()"]
    PRE --> TR["Class:TriggerResourceBarUpdates()"]
    TR -->|"render transition"| HRB0["Bar:HideResourceBar(true)"]
    TR --> UR["UpdateResourceBar()"]
    UR --> HRB["Bar:HideResourceBar()<br/>Edit Mode / Preview: BuildEditModeEntries + ProcessBars<br/>else Class:HideResourceBar()"]
    HRB --> NFP{"BarVisibility:NeedsFullPass()?"}
    NFP -->|"no: values only"| RC["ReplayCurves (curve alphas)"]
    NFP -->|yes| PB["BarVisibility:ProcessBars()<br/>conditions → fade → Show / alpha<br/>sets isTracking, BarText:Show / Hide"]
    UR --> US["UpdateSnapshot_Shadow()"]
    US --> SD[("snapshotData")]
    UR -->|"isTracking"| UVAL["conditionMap → Color:ApplyIndicatorColors<br/>node values, colors, overlays, End Caps,<br/>thresholds, UpdateHealthBar, UpdatePetBars,<br/>UpdateTotemBars"]
    UVAL --> BG[("barGroups")]
    UR --> URBT["BarText:UpdateResourceBarText(settings, refreshText)<br/>(early-out when nothing changed)"]
    URBT --> RLD["RefreshLookupDataBase + RefreshLookupData_Shadow"]
    RLD --> LU[("lookup / lookupLogic")]
    URBT --> TXT[("textFrames")]
```

### Key Loops

| Loop | Path | Purpose |
| - | - | - |
| Event → Snapshot | Game events → `Character`, `Aura`, `SpellCast`, class handlers → `snapshotData` | Capture changes when they happen; secret values are formatted then |
| Snapshot → Lookup | `RefreshLookupData_<Spec>` and `RefreshLookupDataBase` → `lookup` + `lookupLogic` | Bar text values, only for variables in use |
| Tick → Render | `timerFrame` → `TriggerResourceBarUpdates` → `UpdateResourceBar` | Spec bars, colors, thresholds, and bar text |
| Self-driven | Each shared bar's own OnUpdate | Cast bars, timer bars, and Skyriding at their own rate |
| Indicator resolution | Custom conditions → gradients → flats → node setters | Each bar element's color, End Cap, and glow |
| Visibility | Dirty flags → `ProcessBars` (or curve replay) → alpha and fade | Visibility conditions, presets, Edit Mode, and Preview Mode |

## Visibility, Edit Mode, and Preview Mode

```mermaid
flowchart TB
    VIS["BarVisibility:ProcessBars()"] --> CTX["BarVisibilityContext<br/>combat, vehicle, pet battle, taxi, dead, target,<br/>mounted (any, ground, flying), Skyriding,<br/>group / raid / instance types, delve, PvP, War Mode,<br/>pet, totems, Druid form"]
    CTX --> ENTRY["BarVisibilityEntry per bar<br/>(barGroup, settings, enabled, nodes)"]
    ENTRY --> SSB["ShouldShowBar: Never Show → hide conditions →<br/>Always Show → any show condition"]
    SSB --> FADE["Fade (active / inactive alpha, delay, duration)"]
    FADE --> BG[("barGroups: Show, alpha")]
    PRESET[("core.visibilityPresets[guid]<br/>linked by entry.presetId")] --> ENTRY
    UG[("Use Global: core.global[class][spec]")] --> ENTRY

    EM["EditMode.lua (LibEditMode)"] --> WRAP["One wrapper frame per anchor-tree root"]
    EM --> LAY[("core.editMode.layouts[name].bars[root]<br/>{ enabled, position, anchor { frameKey, point, offsets, match size } }")]
    PRV["Preview.lua (session only)"] --> ALL["EditMode:IsShowingAllBars()"]
    EM --> ALL
    ALL --> BEM["BuildEditModeEntries + ProcessBars:<br/>every bar that isn't Never Show"]
```

- Visibility is dirty-flag driven: events call `BarVisibility:MarkDirty()`, and a tick without a dirty flag or a fade only replays the recorded alpha curves.
- Bars anchor to one another in trees (each bar names a target bar, the points that meet, offsets, and whether to match its size); Edit Mode positions each tree's root, and can attach it to a Cooldown Manager viewer or a named frame.
- Preview Mode shows every bar with drag handles while the options are open, turns off with the options or in combat, and can't run during Edit Mode.

## Options Infrastructure

```mermaid
flowchart TB
    subgraph "🔧 Registration (Load Time)"
        OI["Options:ConstructOptionsPanel()"] --> GLOB["Global Options, Cast Bars, Timer Bars,<br/>Pet Bars, Totems, Skyriding,<br/>Import / Export, Profile Defaults"]
        OI --> RACNE["RegisterAllClassSpecNavEntries()<br/>over TRB.Data.allClassSpecs"]
        RACNE --> RCH["RegisterClassHeader(classKey)"]
        RACNE --> RSP["RegisterSpecPanel(classKey, compositeKey,<br/>label, nil, builder)"]
        RSP -->|"panel = nil (lazy)"| NAV[("Nav tree:<br/>Class → Spec → Section<br/>(one-spec classes skip the spec tier)")]
    end

    subgraph "🖱 First Click → Lazy Build"
        CLICK["SelectCategory / ToggleHeader"] --> CHECK{"panel nil?"}
        CHECK -->|yes| BUILD["BuildClassPanels(classKey)"]
        BUILD --> ENSURE["Character:EnsureSpecCache(compositeKey)<br/>→ EnsureSpecSettings → SpecCache:New →<br/>FillSpecializationCacheSettings → barTextVariablesRegistry"]
        BUILD --> CONS["TRB.Options.Class.ConstructOptionsPanel(specCache)"]
        CONS --> BTG["Tabs:BuildTabGroup → BuildSpecSections →<br/>BuildSectionedTabGroup (RegisterSection per section)"]
        BTG --> ESB["EnsureSectionBuilt on first show;<br/>tabs built by EnsureTabConstructed"]
        CHECK -->|no| SHOW["Show the last section shown"]
    end

    subgraph "🛡 Live Preview Guard"
        CB["Options control callback"] --> IEAS{"IsEditingActiveSpec?"}
        IEAS -->|yes| UPDATE["TriggerResourceBarUpdates,<br/>layout / appearance"]
        IEAS -->|no| SKIP["Save only"]
    end
```

### Sections

A specialization's tabs are split into nav sections by `tabSectionByKey` in `OptionsUiTabs.lua`, in `sectionOrder`:

| Section | Tabs |
| - | - |
| General | Every bar tab (`resourceBar`, `healthBar`, `comboPoints`, class bars, Totems when spec-owned) |
| Visibility and Behavior | `barVisibility`, `presets`, `barTextures`, `glows`, `indicatorColors`, `audioCues`, `fontText`, `barText`, `miscellaneous` |
| Thresholds | `thresholdSettings`, `thresholds`, `customThresholds` |
| Custom Bars, Cast Bars, Timer Bars, Pet Bars, Skyriding | That grouping's bars, with its own Visibility, Textures, and Bar Text tabs (Pet Bars only for a spec with a pet, Skyriding only on Live) |
| Reset to Defaults | `resetDefaults` |

Global Options uses the same sections through `BuildSectionedTabGroup(..., "global")`. A tab strip still wraps to new 20 px rows when it is wider than its panel.

### Options Module Layout

```text
Core/Options/
  Options.lua                     -- Global Options and shared screens; nav bootstrap
  OptionsFrame.lua                -- standalone frame, nav tree, Preview checkbox
  OptionsUiTabs.lua               -- tab strips and nav sections
  OptionsUiPrimitives.lua         -- shared widgets
  OptionsUiColorPickers.lua / OptionsUiColors.lua / OptionsUiCustomBarColors.lua
  OptionsUiIndicators.lua         -- GenerateIndicatorColorsPanel
  OptionsUiThresholds.lua / OptionsUiThresholdList.lua / OptionsUiCustomThresholds.lua
  OptionsUiBarText.lua / OptionsUiBarTextInput.lua / OptionsUiBarTextVariables.lua
  OptionsUiVisibility.lua         -- conditions and presets
  OptionsUiTextures.lua / OptionsUiTextureDropdowns.lua / OptionsUiMedia.lua
  OptionsUiCastbar.lua / OptionsUiTargetCastbar.lua / OptionsUiOtherBars.lua
  OptionsUiPetBars.lua / OptionsUiTotems.lua / OptionsUiSkyriding.lua / OptionsUiCustomBars.lua
  OptionsUiProfiles.lua / OptionsUiProfilePopups.lua
  OptionsUiGlobalSettings.lua / OptionsUiGlobalCopy.lua
  …  (33 files)
Core/Classes/OptionsUi.lua                  -- OptionsUi classes and panel configs
Flavors/<Flavor>/ClassModules/Options/      -- per-class defaults + panel constructors
```

## Profiles

```mermaid
flowchart TB
    subgraph "💾 settings.profiles"
        LIST[("list[profileName]<br/>{ core, class = { spec = … } }")]
        DEFL[("default<br/>{ core = name, class = { spec = name } }")]
        CHAR[("character['Name-Realm']<br/>{ core = name, spec = name }")]
    end

    RES["ResolveCoreProfileName /<br/>ResolveSpecProfileName"] -->|"character override?"| CHAR
    RES -->|otherwise| DEFL
    RES --> ACTIVE["Active profile names"]
    ACTIVE --> LOAD["ADDON_LOADED: ReplaceSavedWithResolvedPieces<br/>PLAYER_LOGIN: ApplyToRuntime"]
    LOAD --> SET[("TRB.Data.settings")]
    SET -->|"PLAYER_LOGOUT"| FLUSH["FlushActive → LIST"]

    EXP["IO: export a spec, class, core,<br/>or full profile (flavor-stamped)"] --> STR["Export string"]
    STR --> IMP["IO: import<br/>(another flavor's string is refused)"]
    IMP --> LIST
    WAGO["TwintopsResourceBarAPI<br/>(WagoUI)"] -->|"ExportProfile, ImportProfile,<br/>SetProfile, GetProfileKeys, …"| RES
```

- Per-character assignments override the defaults for that character.
- The profile manager copies a whole class or a single spec, renames, deletes, imports, and exports.
- Switching profiles flushes the settings, suppresses the logout flush, and reloads the UI.

## Bar Text System

```mermaid
flowchart TB
    REG_BTV["barTextVariablesRegistry[compositeKey]"] --> FBV["FillBarTextVariables(specCacheEntry)"]
    FBV --> GCI["GetCommonIcons(spec icons)"]
    FBV --> GCV["GetCommonValues(spec values)<br/>+ TRB.Flavor.stats"]
    GCI --> ICONS[("barTextVariables.icons")]
    GCV --> VALS[("barTextVariables.values")]

    EDIT["Bar text editor + Variables panel"] -->|read| VALS
    EDIT -->|"save"| TEMPL[("displayText.barText (spec)<br/>core.displayText.barText (global)")]

    TICK["UpdateResourceBarText()"] --> REN["RenderBarTextEntry<br/>(compiled conditions, cached plans)"]
    REN --> L1[("lookup")]
    REN --> L2[("lookupLogic")]
    REN --> TF["Text frames on their anchors<br/>(GetAnchorFrame / Class:GetBarTextFrame)"]
```

See [Bar Text Processing System](Bar-Text-Processing-System) for the pipeline and [List of Bar Text Variables](Bar-Text-Variables) for every variable.

## Snapshot System

```mermaid
classDiagram
    class SnapshotData {
        +TargetData targetData
        +table snapshots
        +table auraInstanceIds
        +SnapshotCasting casting
        +table audio
        +table attributes
        +SnapshotFormatted formatted
        +RefreshAllBuffs()
        +UpdateGCD()
    }
    class Snapshot {
        +SpellBase spell
        +SnapshotBuff buff
        +SnapshotCooldown cooldown
        +table attributes
    }
    class SnapshotBuff {
        +bool isActive
        +number duration
        +number endTime
        +number remaining
        +number applications
        +int auraInstanceId
        +Refresh()
        +RefreshWithAuraData()
        +InitializeCustom()
    }
    class SnapshotCooldown {
        +bool onCooldown
        +int charges
        +int maxCharges
        +number remaining
        +durationObject
        +rechargeDurationObject
        +Refresh()
        +SpendCharge()
        +GainCharge()
    }
    class SnapshotCasting {
        +int spellId
        +number startTime
        +number endTime
        +number resourceRaw
        +number resourceFinal
        +string icon
    }

    SnapshotData "1" o-- "*" Snapshot
    Snapshot "1" o-- "1" SnapshotBuff
    Snapshot "1" o-- "1" SnapshotCooldown
    SnapshotData "1" o-- "1" SnapshotCasting
```

`snapshotData.casting` tracks the resource a cast will gain or spend; the cast bar's own model (`TRB.Data.castbar`) tracks the cast itself, including channels and empowers. `Classes/Spell.lua` defines `SpellBase` and its threshold and combo point subclasses, which every spell definition uses.

## Secret Values

On Live and Forever the game hides many values from addons (`TRB.Flavor.secretValues`). Classic and TBC have none. TRB keeps them on screen without ever reading them:

- **Widgets take them directly.** `SetValue`, `SetMinMaxValues`, `SetTimerDuration(durationObject)`, `SetAlpha`, and font strings accept secrets; bar fills, timers, and visibility alphas go straight in.
- **Curves replace comparisons.** Colors and alphas come from color curves evaluated by the game (`UnitPowerPercent(unit, power, curve)`); stepped nodes clamp a secret count themselves.
- **Text is formatted once.** Secrets reach bar text only through `string.format` or a duration object's `FormatRemainingDuration`, and never through `lookupLogic`.
- **Other sources.** The Cooldown Manager's viewers supply durations and stacks for abilities in them, the aura engine lets an aura button write a secret aura's fill, and spell descriptions and casts supply what auras no longer do.

## Data Store Reference

### `TRB.Data.specRegistry` / `specRegistryByIds`

The flavor's specializations, built by `Core/FlavorRegistry.lua` from the manifest: 40 on Live, 9 on each of the other flavors. Each entry has `classId`, `specId`, `specGlobalId`, `className`, `classToken`, `classModuleName`, `specName`, `compositeKey`, `resources`, and its `descriptor`.

### `TRB.Data.barTextVariablesRegistry`

`compositeKey` → `FillBarTextVariables()`, written by the flavor's class definitions. `EnsureSpecCache` and the Bar Text Variables panel use it to fill any spec's variables without switching to it.

### `TRB.Classes.BarTypeRegistry` (singleton)

Every bar type a flavor can draw: Core's shared bars, the flavor's class bars, and the user's Custom Bars. It answers which bars a spec has, which options grouping each belongs to, and each bar's defaults, colors, textures, and node ordering.

### `TRB.Data.snapshotData`

The central runtime state:

- `attributes.resource` and friends: the main resource (possibly secret), `isTracking` (set by `ProcessBars` when any bar shows), `gcdDuration`, pet and stat values.
- `formatted`: display strings formatted at event time, including other powers (`additionalPower`, e.g. Shadow's mana).
- `snapshots[spellId]`: per-spell `buff` and `cooldown`.
- `targetData`, `casting`, `audio`, and `auraInstanceIds`.

### `TRB.Data.lookup` / `lookupLogic`

Filled by `RefreshLookupDataBase` and the spec's `RefreshLookupData`: display strings (possibly secret) and plain values for bar text conditions.

### `TRB.Data.specCache[compositeKey]`

A spec's composed settings, `talents`, `spellsData`, `snapshotData`, `character`, and `barTextVariables`. Created eagerly for the player's class by its runtime module and lazily for any other spec by `EnsureSpecCache`.

### `TRB.Frames.barGroups`

The live spec's bar groups by key. Always `primary` and `health`; `secondary` and class bar types when the spec has them; the shared bars added by `ConstructBarGroups`.

### `TRB.Data.character`

Who and what the player is right now: `guid`, `classId`, `specId`, `className`, `specName`, `compositeKey`, `maxResource`, `talents`, `items`, `inCombat`, `combatStartTime`, and `latency`. `LoadFromSpecializationCache` swaps it on every spec switch.

### `TRB.Data.settings.profiles`

The saved profiles: `list` of named profiles, `default` assignments, and per-character `character` overrides. See [Profiles](#profiles).

## Event Registration Summary (Active Spec)

| Event | Handler | Effect |
| - | - | - |
| `UNIT_POWER_UPDATE` / `FREQUENT` / `MAXPOWER` | `Character:UpdateResourceValues()` | Main resource into `snapshotData`; other powers marked dirty |
| `UNIT_AURA` | `Aura:AuraUpdateEvent()` | Deferred buff refresh; condition auras |
| `UNIT_SPELLCAST_*` (incl. channel and empower) | `SpellCast` → `Castbar:OnSpellCastEvent`, `Class:SpellCast()` | GCD, cast bar model, casting resource |
| `PLAYER_REGEN_DISABLED` / `ENABLED`, `ENCOUNTER_START` / `END` | Combat handler (`Init.lua`) | `inCombat`, combat timer, visibility and bar text refresh |
| `UNIT_HEALTH`, `UNIT_MAXHEALTH`, absorbs, heal prediction | Character | Health dirty, flushed in the tick |
| `SPELL_UPDATE_COOLDOWN` / `CHARGES` | `ThresholdCooldowns`, `OtherBars`, `Skyriding`, classes | Threshold line cooldowns, GCD, charges |
| `SPELL_UPDATE_USABLE`, `PLAYER_TARGET_CHANGED` | Character | Usable and range caches, visibility, bar text |
| `SPELL_ACTIVATION_OVERLAY_*` | Class modules | Proc tracking |
| `COOLDOWN_VIEWER_*` | `CooldownManager` | Viewer index for Cooldown Manager values |
| `PLAYER_TOTEM_UPDATE` | `Totems` | Totems bar |
| `PLAYER_SWING` (Forever), `COMBAT_LOG_EVENT_UNFILTERED` (Classic, TBC) | `OtherBars` | Swing timers |
| `UNIT_COMBAT` (Forever) | Priest, Shaman | Inner Fire and Elemental Shield charges |
| `PLAYER_ENTERING_WORLD`, `PLAYER_SPECIALIZATION_CHANGED`, `TRAIT_CONFIG_UPDATED`, flavor `talentEvents` | `Bootstrap` | Render transition, then `SwitchSpec()` |
| LibEditMode `layout`, `enter`, `exit`, `rename`, `delete` | `EditMode` | Re-anchors bar trees, Edit Mode display |

## Update Cycle Summary

The addon is event-driven with a 20 Hz render tick:

1. **Events** write into `snapshotData` (or mark it dirty) and set dirty flags.
2. **Tick:** `timerFrame` runs every 0.05 s while a supported spec is active.
3. **Visibility:** `ProcessBars` runs on a dirty flag or fade; otherwise recorded curve alphas replay. It sets `isTracking`.
4. **Bar rendering:** while tracking, node values, indicator colors, End Caps, thresholds, and overlays are applied to `barGroups`.
5. **Bar text:** skipped when nothing it shows changed; otherwise the lookup tables refresh and each entry renders from its cached plan.
6. **Self-driven bars** (cast bars, timer bars, Skyriding) update on their own frames, outside the tick.
