# Bar Text Processing System

How a bar text entry goes from the template a user typed to the font string on screen in Twintop's Resource Bar. The engine lives in `Core/Functions/BarText.lua` and is the same for every game the addon supports (Live, Forever, Classic, and TBC). Each flavor supplies the inputs: its stats (`Flavors/<Flavor>/Stats.lua`), its feature flags on `TRB.Flavor` (Skyriding, swing timers, the Five Second Rule, totem elements, secret values), its global anchor frames (`Flavors/<Flavor>/Resources.lua`), and each specialization's variables, lookup refresh, and validator in its class modules.

For the variables themselves, see [List of Bar Text Variables](Bar-Text-Variables).

## High-Level Overview

```mermaid
flowchart TB
    subgraph "📝 Settings"
        BTS[("specCache[key].settings.displayText<br/>• default (font, color, outline, shadow)<br/>• barText[] (Global Bar Text entries first,<br/>  then the spec's own)<br/>• globalBarTextCount")]
    end

    subgraph "📦 Variable Definitions"
        BTV[("TRB.Data.barTextVariables<br/>• values[] • icons[]<br/>• pipe[] (||n ||c ||r) • percent[]")]
        AV[("TRB.Data.activeVariables<br/>$vars / #icons the enabled entries use")]
    end

    subgraph "💾 Lookup Tables"
        LU[("TRB.Data.lookup<br/>display strings (may be secret)")]
        LL[("TRB.Data.lookupLogic<br/>plain values for conditions")]
        PS[("TRB.Data.prevLookupState<br/>LookupChanged memo")]
    end

    subgraph "🚦 Refresh Gates"
        LD[("TRB.Data.lookupDirty")]
        VR[("TRB.Data.barTextVisibilityRefreshNeeded")]
        TM["Combat tick · self-driven bar in use ·<br/>Class:HasActiveTimers()"]
    end

    subgraph "⚙️ Render"
        ENG["RenderBarTextEntry()<br/>signature-keyed render plans"]
        LEG["GetReturnText()<br/>legacy resolver (fallback)"]
    end

    subgraph "🖼️ Frames"
        TF[("TRB.Frames.textFrames[i]<br/>• frame • frame.font")]
    end

    BTS --> URBT["BarText:UpdateResourceBarText(settings, refreshText)"]
    LD --> URBT
    VR --> URBT
    TM --> URBT
    URBT --> RL["RefreshLookupDataBase() +<br/>TRB.Functions.RefreshLookupData()"]
    RL --> LU
    RL --> LL
    AV --> RL
    URBT --> ENG
    ENG -.->|"throws 3 times"| LEG
    BTV --> ENG
    LU --> ENG
    LL --> ENG
    ENG --> TF
    LEG --> TF
```

`UpdateResourceBarText` runs at the end of every class module's `UpdateResourceBar` (the 20 Hz tick), with `refreshText` true when any of the spec's bars rendered that tick. `BarText:RenderNow()` runs the same pipeline immediately for a self-driven bar that comes on screen mid-tick, and a few options paths (Custom Bars) call it directly after an edit.

## Where Variables Come From

```mermaid
flowchart TB
    subgraph "📋 Load Time"
        FLV["Flavors/*/Stats.lua<br/>TRB.Flavor.stats"]
        MCL["Mainline: ClassModules/Classes/*Classes.lua<br/>SpecSpells.FillBarTextVariables"]
        TPL["Forever / Classic / TBC:<br/>Templates/Archetypes.lua DefineClass<br/>(Druid: its own DruidClasses.lua)"]
        MCL --> REG[("TRB.Data.barTextVariablesRegistry<br/>[compositeKey] → FillBarTextVariables")]
        TPL --> REG
    end

    subgraph "🔧 FillBarTextVariables(specCacheEntry)"
        FBV["FillBarTextVariables()"] --> GCI["BarText:GetCommonIcons(specIcons)"]
        FBV --> GCV["BarText:GetCommonValues(specValues)"]
        GCI --> SI["#casting, #targetCasting, #focusCasting, #petCasting,<br/>#item_ITEMID_, #spell_SPELLID_,<br/>Skyriding icons (if TRB.Flavor.skyriding),<br/>totem icons per slot"]
        GCV --> SV["$gcd, flavor stats (after $gcd), health,<br/>combat and speed, cast bars, timer bars,<br/>Five Second Rule and swing timers (if the flavor has them),<br/>pet, totems, $ability*, Skyriding"]
        FLV --> GCV
        SI --> STI[("specCacheEntry.barTextVariables.icons")]
        SV --> STV[("specCacheEntry.barTextVariables.values")]
    end

    subgraph "📌 Invocation"
        INV1["SwitchSpec → FillSpellData_Spec (Mainline)<br/>or runtime.FillSpellData[spec] (templates)"] -->|active spec| FBV
        INV2["Character:EnsureSpecCache(compositeKey)<br/>(options panel for any spec)"] -->|via registry| FBV
        INV3["Bar Text Variables panel<br/>(fills an empty list on demand)"] -->|via registry| FBV
    end

    subgraph "➕ Runtime Additions"
        CB["CustomBars → BarText:SetBoundBarVariables(bars)"] --> INJ["InjectBoundBarVariables()<br/>adds unlisted $barKeyTime / Stacks / StacksMax"]
        INJ --> STV
    end
```

`Character:LoadFromSpecializationCache` points `TRB.Data.barTextVariables` at the active spec's lists on every spec switch.

Each entry is a table such as `{ variable = "$insanity", description = L[...], printInSettings = true, secret = true, category = varCategory.RESOURCES }`. The fields the engine and options read:

| Field | Meaning |
| - | - |
| `printInSettings` | Listed in the Bar Text Variables panel. Unlisted entries are aliases or hidden variables. |
| `secret` | The display value can be a secret value. Only counts where `TRB.Flavor.secretValues` is true (Live and Forever). |
| `color` | `true` appends the entry's color after its value (`"color"` slot in the format). |
| `pet` / `totem` | Dropped from parsing and the panel for a spec without a pet or the Totems bar. |
| `category` | The panel's group: Resources, Abilities, Stats, Cast Bars, Pet, Totems, or Other. |
| `logicType`, `renderType`, `booleanCheck`, `comparisonUsable` | Explicit metadata; when absent, `BarText:GetVariableMetadata` infers it from the name. |
| `cdm` | `"required"`: the value is read from the Cooldown Manager. |

`GetVariableMetadata(entry, sectionKey)` returns `{ secret, logicType, comparisonUsable, booleanCheck, logicOnly, renderType, cdm }`, which drives the panel's badge columns.

## Active Variable Set

`BuildActiveVariableSet(settings)` scans every enabled entry's resolved text (Custom Bar text is rewritten first, see [Custom Bar Text](#custom-bar-text)) and records:

| Result | Used by |
| - | - |
| `TRB.Data.activeVariables` (`$var` and `#icon` set) | Spec `RefreshLookupData` blocks skip work for variables no entry shows |
| Refresher groups in use | Each shared refresher (cast bars, target/focus, timer bars, pet, totems, Custom Bars) runs only if one of its variables is shown |
| Self-driven variable in use | Whether a running cast bar, timer, totem, Skyriding bar, or Custom Bar timer forces a refresh |
| Skyriding and speed text off a Skyriding bar | Keeps the Skyriding readers running while those bars are hidden |
| `$inCombatTime` used only in bare checks | The combat timer then only forces a refresh once per whole second |

The set is rebuilt lazily whenever `activeVariables` is `nil`: after a settings edit, a spec switch, Custom Bar registration, or `ApplyDisplayedBoundText` changing the drawn list.

## Lookup Refresh

```mermaid
flowchart TB
    RLDB["BarText:RefreshLookupDataBase(settings)"] --> ST["Stats and health<br/>(rewritten only when Character's<br/>statsValuesVersion / healthValuesVersion move)"]
    RLDB --> SP["$movementSpeed / $skyridingSpeed<br/>(read every refresh that shows them)"]
    RLDB --> MISC["$gcd, pipe and percent codes,<br/>$inCombat, $inCombatTime, #casting"]
    RLDB --> SAT["Shared refreshers, each gated by<br/>IsRefresherInUse + an idle latch"]
    SAT --> R1["RefreshCastbarLookupData (player, pet)"]
    SAT --> R2["RefreshTargetCastbarLookupData (target, focus)"]
    SAT --> R3["RefreshOtherBarsLookupData (GCD, mirror timers,<br/>Five Second Rule, swing timers)"]
    SAT --> R4["RefreshPetLookupData"]
    SAT --> R5["RefreshTotemLookupData"]
    SAT --> R6["RefreshCustomBarLookupData"]
    SAT --> R7["RefreshSkyridingLookupData"]
    RLDB --> GL["Global_TwintopResourceBar<br/>(resource and casting, for other addons)"]
    RLDB --> RLD["TRB.Functions.RefreshLookupData()<br/>Mainline: RefreshLookupData_Spec<br/>Templates: archetype refresh + runtime.RefreshClassLookupData"]
    ST --> LU[("lookup / lookupLogic")]
    SP --> LU
    MISC --> LU
    R1 --> LU
    R2 --> LU
    R3 --> LU
    R4 --> LU
    R5 --> LU
    R6 --> LU
    R7 --> LU
    RLD --> LU
```

- `lookup[var]` holds the display string. It can be a secret string: secret numbers only ever go through `string.format`, `BarText:TimerPrecision` (one precision for a bare secret), or `BarText:DurationTimerPrecision` (a duration object formatted by the engine's rule formatter, keeping the precision threshold and `m:ss`).
- `lookupLogic[var]` holds the plain value conditions read. A secret never belongs there; a spec that has to fill the slot stores a presence boolean instead.
- `BarText.LookupChanged(prevState, key, rawValue, color, isSecret)` skips reformatting a value whose raw value and color didn't change. A secret value always counts as changed.
- The shared refreshers write only what an enabled entry shows:
  - A stat is read on its event, but formatted only while an entry shows one of its variables (`UpdateStatsSnapshot` in `Core/Functions/Character.lua`). Formatting is most of a stat's cost.
  - Health, max health, absorb, incoming heal, and heal absorb are read on their events, but abbreviated only while an entry shows that piece (`ReadHealthValues` in `Core/Functions/Character.lua`). The pet's health and resource, and their maximums, are the same in `RefreshPetLookupData`. One abbreviation costs about 3.7 µs in game.
  - An Other Bars timer is skipped while neither of its variables is shown.
  - The cast bar's remaining time is written on every pass. Its other values (length, pushback, latency, spell, and interruptibility) hold through a cast, so they are written when one of their inputs changes.
- `BuildActiveVariableSet` re-arms every shared refresher, marks both stat buckets for another read, and reads health again, so a variable an entry starts showing is written on the next pass. The `bartext-refresh` harness driver checks that.
- A Cooldown Manager value that can't be read renders `BarText:UnknownValue()` (or `UnknownTimerValue()`): nothing, `??`, or zero, per Global Options.

## Update Entry Point

```mermaid
flowchart TB
    START["UpdateResourceBarText(settings, refreshText)"] --> GATE{"visibility refresh?<br/>lookupDirty?<br/>combat needs a tick?<br/>self-driven variable in use (or just ended)?<br/>class timers active (or just ended)?"}
    GATE -->|"none"| EARLY["Return (custom threshold lines<br/>still update in combat)"]
    GATE -->|"any"| CLEAR["lookupDirty = false<br/>refreshText also true while a<br/>self-driven variable is in use"]
    CLEAR --> AVS{"activeVariables nil?"}
    AVS -->|yes| BAVS["BuildActiveVariableSet"]
    AVS -->|no| RL
    BAVS --> RL["RefreshLookupDataBase +<br/>TRB.Functions.RefreshLookupData"]
    RL --> DL{"Display list still<br/>matches the entries?"}
    DL -->|no| BDL["BuildDisplayList<br/>(enabled entries grouped by anchor)"]
    DL -->|yes| WC
    BDL --> WC["Re-apply width constraints<br/>(entries with one; memoized on the font)"]
    WC --> LOOP["For each anchor in the display list"]
    LOOP --> NEED{"refreshText, Screen anchor,<br/>or visibility refresh?"}
    NEED -->|no| NEXT["Next anchor"]
    NEED -->|yes| GRP{"Bar group missing<br/>or hidden?"}
    GRP -->|yes| HID["Mark its entries unwritten<br/>(once, when it goes hidden)"]
    GRP -->|no| AST["ResolveAnchorState(plan, name)"]
    AST -->|FADING| HOLD["Keep last text while the bar fades"]
    AST -->|HIDDEN| HID
    AST -->|SHOWN| PREV{"For each of its entries:<br/>Preview or Edit Mode?"}
    PREV -->|yes| NAME["Write the entry's name"]
    PREV -->|no| REN["pcall RenderBarTextEntry(state, text, colorCode, force)"]
    REN -->|"error (3 in a row latches)"| LEGACY["GetReturnText(entry)"]
    REN -->|"rendered"| SET["font:SetText(result)"]
    REN -->|"unchanged"| NEXTE["Next entry"]
    LEGACY --> SET
    NAME --> SET
    HID --> STRATA["Frame level / strata if changed"]
    SET --> STRATA
```

The early-out conditions in detail:

| Condition | Source |
| - | - |
| Visibility refresh | `barTextVisibilityRefreshNeeded`, set by `BarText:Show` when a text frame goes from hidden to shown |
| `lookupDirty` | `MarkLookupDirty()`, `InvalidateLookupMemoization()`, and the many event handlers that change something bar text shows |
| Combat tick | In combat, every tick unless the spec's `Class:HasEventDrivenCombatText()` is true (the default); then only when `$inCombatTime` is shown, and once per second if it is only used in bare checks |
| Self-driven variable in use | A shown variable whose bar is running: a cast bar (or one fading out), a timer bar, Skyriding, speed while moving, a totem, or a Custom Bar timer. The tick it stops forces one more pass to blank it. |
| Class timers | `Class:HasActiveTimers()`, a spec's own `$...Time` variables counting down. The tick they end forces one more pass. |

## Display List

A pass doesn't walk the entry list. `BuildDisplayList` groups the enabled entries by anchor (`position.relativeToFrame`) once, and each pass walks the anchors.

- An anchor record holds its name, its anchor plan, the bar group its plan names (if any), and its entries. An entry record holds its index (also its text frame's), its settings, its frame cache, and its resolved text.
- The list is rebuilt on the next pass after `BuildActiveVariableSet` (an Enabled toggle, a text edit, a profile or spec change, Custom Bar registration), `CreateBarTextFrames`, or `RepositionBarTextEntry`. It is also rebuilt when the drawn list, its length, or the frame cache table is a different one, as after a recomposed display text or a Druid form change.
- Anchor visibility is not part of the list. Every pass resolves each anchor against the live bars, so a bar showing or hiding needs no rebuild.
- An anchor whose bar group is missing or hidden is decided without a call, ahead of the fade check. Its entries are marked unwritten once, so they are rewritten when it shows, and they cost nothing until then.
- Entries are drawn grouped by anchor, not in list order. An entry's color is read on every pass, because the color picker writes it without a rebuild.

Code that changes which entries are enabled, or which anchor one is bound to, has to end in one of those three calls. It already must, for the text frames and the active variables to be right. The `bartext-display-list` harness driver checks each case.

## Render Engine

`RenderBarTextEntry` renders each entry from a cached plan, so a steady tick does no parsing or string building:

```mermaid
flowchart TB
    IN["RenderBarTextEntry(state, text, colorCode, force)"] --> SIG{"Signature function for text?"}
    SIG -->|"compile once"| CODEGEN["CompileEntrySignatureFn(tree)<br/>generated Lua: evaluates every conditional,<br/>returns a base-4 integer (T/F/Invalid per node,<br/>up to 26 conditionals)"]
    SIG -->|"no conditionals"| ZERO["signature = 0"]
    SIG -->|"codegen impossible"| INTERP["AppendTreeSignature()<br/>string of T / F / I"]
    CODEGEN --> PLAN
    ZERO --> PLAN
    INTERP --> PLAN
    PLAN{"barTextRenderPlans[text][signature]?"}
    PLAN -->|miss| BUILD["Built once by the legacy path:<br/>GetFromBarTextCache(RemoveInvalidVariablesFromBarText(tree))"]
    PLAN -->|hit| ARGS
    BUILD --> ARGS["Read lookup[var] for each plan variable"]
    ARGS --> CHG{"Forced, new plan, new color,<br/>or any value changed?<br/>(a secret value always counts)"}
    CHG -->|no| SKIP["return false"]
    CHG -->|yes| FMT["pcall(string.format, plan.stringFormat, args...)"]
    FMT --> OUT["return true, colorCode .. text"]
```

- A plan is the legacy resolver's output for one combination of branch outcomes, so the engine always renders exactly what `GetReturnText` would. The `bartext-conformance` harness driver checks that equivalence.
- Per-entry state (`barTextEntryStates[i]`) holds the last plan, color, argument values, and which arguments were secret. It is keyed by entry index and drops its plan when that index's text changes.
- `force` is set for a visibility refresh or a frame that was never written. `CreateBarTextFrames` wipes every entry state, since new font strings start empty.

## Conditional Logic

### Tokenization: `ScanForLogicSymbols()`

```mermaid
flowchart TB
    subgraph "🔍 Symbol Scanning"
        INPUT["Input: '{$insanity > 50}[High][Low]'"]
        INPUT --> ITER["Find the next of each symbol"]
        ITER --> DETECT{"Symbol type"}
        DETECT -->|"{"| LBRACE["Logic block start<br/>level++"]
        DETECT -->|"}"| RBRACE["Logic block end<br/>level--"]
        DETECT -->|"["| LBRACKET["Result block start"]
        DETECT -->|"]"| RBRACKET["Result block end"]
        DETECT -->|"$"| DOLLAR["Variable marker"]
        DETECT -->|"||"| OR["OR operator"]
        DETECT -->|"&"| AND["AND operator"]
        DETECT -->|"!"| NOT["NOT operator"]
        DETECT -->|"==, ~=, >=, <=, >, <"| COMPARE["Comparison operator"]
        DETECT -->|"+, -, *, /"| MATH["Math operator"]
        DETECT -->|"(, )"| PAREN["Parenthesis<br/>parenLevel++/--"]
        LBRACE --> SYMBOLS
        RBRACE --> SYMBOLS
        LBRACKET --> SYMBOLS
        RBRACKET --> SYMBOLS
        DOLLAR --> SYMBOLS
        OR --> SYMBOLS
        AND --> SYMBOLS
        NOT --> SYMBOLS
        COMPARE --> SYMBOLS
        MATH --> SYMBOLS
        PAREN --> SYMBOLS
        SYMBOLS[("symbols.all[]<br/>• symbol • position<br/>• index • level • parenLevel")]
    end
```

### Tree: `CreateBarTextTree()`

```mermaid
flowchart TB
    subgraph "🌲 Parsed Tree Structure"
        ROOT["CreateBarTextTree() result"]
        ROOT --> SYMBOLS2[("symbols (cached per string)")]
        ROOT --> BARTEXT["barText[]"]
        BARTEXT --> PLAIN["'plain text string'"]
        BARTEXT --> LOGIC["Logic block"]
        LOGIC --> LOGICSTR["logic: 'condition expression'"]
        LOGIC --> LOGICVARS["logicVariables[]"]
        LOGIC --> TRUE2["trueResult: { barText = [...] }"]
        LOGIC --> FALSE2["falseResult: { barText = [...] } (optional)"]
        LOGIC --> CE["compiledExpression (added on first evaluation)"]
        LOGICVARS --> VARENTRY["{ variable, beforeVar, beforeVarIsNot,<br/>prevSymbol, nextSymbol, variableEnd }"]
        TRUE2 -->|"Recursive"| BARTEXT
        FALSE2 -->|"Recursive"| BARTEXT
    end
```

Malformed blocks (no matching `}`, no `[` right after it, no closing `]`) are kept as literal text.

### Compilation and Evaluation

```mermaid
flowchart TB
    NODE["Logic block"] --> TPL["BuildConditionalTemplate(node)<br/>• each variable → parameter v1, v2, …<br/>• useLookupLogic per occurrence<br/>• lowercase, then = → ==, != → ~=,<br/>  ! → not, & → and, || → or"]
    TPL --> COMP["CompileConditionalExpression(node)<br/>loadstring once → fn(v1, …)<br/>or { invalid = true }"]
    COMP --> RES["ResolveConditionalValues(ce)"]
    RES --> V{"Per variable"}
    V -->|"useLookupLogic and lookupLogic[var] is set"| LV["lookupLogic[var]<br/>(a stray secret becomes false)"]
    V -->|"bare check, or no logic value"| VAL["Class:IsValidVariableForSpec(var)"]
    LV --> CALL["pcall(ce.fn, args…)"]
    VAL --> CALL
    CALL -->|"truthy"| T["trueResult"]
    CALL -->|"false"| F["falseResult (or nothing)"]
    CALL -->|"error / invalid"| I["{INVALID IF/ELSE LOGIC}"]
```

A variable occurrence is a **bare check** (`useLookupLogic = false`) when it sits between `{`, `(`, `&`, `|`, or `!` on the left and `}`, `)`, `&`, or `|` on the right. Anywhere else (next to a comparison or arithmetic) it reads `lookupLogic`.

### Variable Validation: `IsValidVariableForSpec()`

```mermaid
flowchart TB
    VAR["Class:IsValidVariableForSpec(var)"] --> BASE["BarText:IsValidVariableBase(var)<br/>baseVariableResolvers[var]: true or a function"]
    BASE -->|"true"| YES["true"]
    BASE -->|"false / none"| SPEC["The active class module"]
    SPEC --> ML["Mainline: specValidVars[specId][var]<br/>true or a function returning a boolean"]
    SPEC --> TP["Templates: archetype rules ($resourceMax,<br/>$casting, $inStealth, the secondary) then<br/>runtime.IsValidClassVariable(var)"]
    SPEC --> DR["Forever / Classic / TBC Druid:<br/>its own rules"]
```

The base resolvers answer the shared variables: stats (always true), speed (is it known), `$inCombat` / `$inCombatTime` (in combat), the player and pet cast bars (casting), their interruptibility booleans, target and focus (that unit casting), timer bars (that timer running), pet (a pet out), totems (that slot's totem up), Skyriding (a value, recharge, or buff present), and each Custom Bar's own variables (registered by `SetBoundBarVariables`).

## Token Replacement: `AddToBarTextCache()`

The text that survives conditional evaluation is turned into a `string.format` template once:

```mermaid
flowchart LR
    subgraph "🏷️ Token Types"
        DOLLAR["$ Variable<br/>longest name first"]
        HASH["# Icon<br/>longest name first"]
        PIPE["|| Pipe<br/>||n ||c ||r"]
        PERCENT["Percent sign"]
    end

    subgraph "🔄 Each match becomes %s"
        DOLLAR -->|"lookup[$var]<br/>(+ color slot if entry.color)"| D2["display string"]
        HASH -->|"#spell_ID_ / #item_ID_:<br/>texture written into lookup"| H2["|T...:0|t"]
        HASH -->|"spec icon"| H3["lookup[#icon]"]
        PIPE --> P2["newline, |c, |r"]
        PERCENT --> P3["%"]
    end
```

Pet and totem variables are only matched for a spec with a pet (`BarTypeRegistry:SpecHasPet`) or the Totems bar (`SpecHasTotems`); elsewhere they stay as plain text. The result, `{ cleanedText, stringFormat, variables[] }`, is appended to `TRB.Data.cache.barText` and indexed by `barTextCacheHash`.

## Anchors

Each entry's `position.relativeToFrame` names what it is bound to. `GetAnchorPlan` classifies a name once and caches the plan; `ResolveAnchorPlan` reads the live bar groups every time, so plans never go stale.

| Plan kind | Names | Resolves to |
| - | - | - |
| Screen | `UIParent` | `UIParent`, always shown |
| Self-driven bar | `CastBar`, `TargetCastBar`, `FocusCastBar`, `PetCastBar` (each with an `...Icon` variant), `GcdBar`, `FatigueBar`, `BreathBar`, `FeignDeathBar`, `FiveSecondRuleBar`, `MainHandSwingBar`, `OffHandSwingBar`, `RangedSwingBar`, `PetHealthBar`, `PetPowerBar`, the Skyriding bars | That group's node (or side icon); text holds its last value while the bar fades out |
| Recharging charge | `SkyridingChargesRecharging`, `SecondWindRecharging`, `CustomBarRecharging::<key>` | The group's charge tracker frame, shown only while a charge refills |
| Totem slot | `TotemSlot1` and up | The Totems bar node showing that slot |
| Container | `Container::<barGroupKey>` | A multi-node bar's container frame |
| Bar group | `CustomBar::<key>` | A Custom Bar's container or single node |
| Class | Anything else (`Resource`, `HealthBar`, `ComboPoint3`, `StaggerBar`, …) | `Class:GetBarTextFrame(name)` in the active class module |

- A container anchor exists for a spec's bar when its `BarGroupsFactory:GetSpecConfiguration` entry has `maxNodes > 1`, doesn't set `allowContainerAnchor = false`, and its resource type in the flavor's `TRB.Flavor.resourceTypes` has a `containerLabel`.
- `ResolveAnchorState` turns the plan into one of three states per pass: fading (hold the text), hidden (skip and mark unwritten), or shown (render). A self-driven anchor's plan holds its own bar's fade check.
- `BarText:GetAnchorCatalog(classId, specId)` builds the editor's Bound to Bar list: Screen, the main bar, containers, the spec's `SpecDescriptor.barTextAnchorFrames` (or `TRB.Flavor.globalBarTextAnchorFrames` for Global Bar Text), health, cast bars, timer bars, pet bars, totem slots, Skyriding, and the spec's Custom Bars. Each anchor is tagged with its options grouping (`screen`, `spec`, `castbar`, `otherBars`, `petBars`, `totems`, `skyriding`, `customBars`), which decides which Bar Text tab lists the entry.
- `IsEntryInScope(entry, classId, specId)` drops Global Bar Text entries bound to a bar the spec can't have.

### Custom Bar Text

Text bound to a Custom Bar uses `$abilityTime`, `$abilityStacks`, and `$abilityStacksMax`. `ResolveEntryText` rewrites them, per entry, to that bar's own `$<barKey>Time`, `$<barKey>Stacks`, and `$<barKey>StacksMax` (cached in `boundTexts`). Unbound, the `$ability*` variables read blank. While a Druid form shows another specialization's Custom Bars, `ApplyDisplayedBoundText` appends that spec's bound entries to the drawn list.

## Text Frame Creation

```mermaid
sequenceDiagram
    participant Caller as SwitchSpec / options edit
    participant CBTF as CreateBarTextFrames
    participant GAF as GetAnchorFrame
    participant WoW as WoW API
    participant TF as textFrames

    Caller->>CBTF: CreateBarTextFrames(classId, specId)
    Note over CBTF: Not the live spec: return,<br/>unless a form shows that spec's Custom Bars
    CBTF->>CBTF: wipe(barTextEntryStates)<br/>ApplyDisplayedBoundText
    loop For each barText entry
        CBTF->>CBTF: Resolve font (LibSharedMedia:Resolve, default fallback),<br/>size, outline, shadow
        alt UIParent
            CBTF->>CBTF: parent = UIParent
        else Other anchors
            CBTF->>GAF: GetAnchorFrame(relativeToFrame, classId, specId)
            GAF-->>CBTF: (frame, isEnabled, isVisible)
            Note over CBTF: nil frame: _G["TwintopResourceBarFrame_" .. name]
        end
        CBTF->>WoW: CreateFrame("Frame", "TwintopResourceBarFrame_TextFrame" .. i) (first time only)
        CBTF->>WoW: frame:CreateFontString(nil, "BACKGROUND") (first time only)
        alt Anchor found, entry enabled
            CBTF->>WoW: SetFont, shadow, SetText(""), SetPoint, width constraint, SetParent(anchor)
            Note over CBTF: Hidden during a render transition
        else
            CBTF->>WoW: SetText(""), Hide
        end
        CBTF->>TF: textFrames[i]
    end
    CBTF->>CBTF: Hide extra frames, lookupDirty = true
```

`RepositionBarTextEntry(entryIndex)` moves one existing frame after a position or anchor edit without rebuilding the rest.

## Show and Hide

- `BarText:Show(settings)` runs on a `BarVisibility:ProcessBars` full pass. It shows each enabled entry whose anchor is shown and hides the rest. When a frame goes from hidden to shown it calls `InvalidateLookupMemoization` and sets `barTextVisibilityRefreshNeeded`, because the skipped entry has stale or empty text.
- `BarText:Hide(settings)` hides everything except enabled Screen (`UIParent`) entries, which stay at full opacity.
- Both keep text hidden during a render transition (`Bar:IsRenderTransitionActive()`).
- Preview Mode and Edit Mode write each entry's name instead of its text so its position is visible.

## Caches

| Cache | Key | Stores | Cleared |
| - | - | - | - |
| `TRB.Data.cache.symbols` | Raw text | `ScanForLogicSymbols` output | Never (text-keyed) |
| `TRB.Data.cache.barTextTree` | Raw text | Parsed tree, with `compiledExpression` added to nodes lazily | Never (text-keyed) |
| `TRB.Data.cache.barText` + `barTextCacheHash` | Text after conditionals | `{ cleanedText, stringFormat, variables }` | `ClearBarTextCacheHash()` (hash) |
| `barTextSignatureFns` | Raw text | Compiled signature function, `0`, or `false` | `ClearBarTextCacheHash()` |
| `barTextRenderPlans` | Raw text, then signature | The format plan for that branch combination | `ClearBarTextCacheHash()` |
| `barTextEntryStates` | Entry index | Last plan, color, args, secret flags, engine failures | `ClearBarTextCacheHash()`, `CreateBarTextFrames()` |
| `displayAnchors`, `displayConstrained` | Anchor, then entry | The [display list](#display-list): enabled entries grouped by anchor, and the entries with a width limit | Rebuilt on the next pass after `BuildActiveVariableSet()`, `CreateBarTextFrames()`, or `RepositionBarTextEntry()`, or for a different list, length, or frame cache |
| `boundTexts` | Custom Bar key, then text | Rewritten Custom Bar text | `SetBoundBarVariables()` |
| `anchorPlans`, `normalizedAnchorKeys`, `anchorKeyMatches` | Anchor name | Plan, normalized name, pattern captures | Never (name-keyed) |
| `colorCodes` | Color string | `"\|c" .. color` | `ClearColorCodes()` |
| `TRB.Data.cache.values.frame` | `"textFrames" .. i` | `written`, `level` | With the cache values |
| `TRB.Data.prevLookupState` | Variable | Last raw value and color | `InvalidateLookupMemoization()` |

`ClearBarTextCacheHash()` must run whenever the variable list or settings change in a way that could change a parse: a spec switch, a bar text edit, or Custom Bar registration.

## Bar Text Settings Structure

```mermaid
classDiagram
    class DisplayText {
        +default: DisplayTextDefault
        +barText: DisplayTextEntry[]
        +globalBarTextCount: integer
    }

    class DisplayTextDefault {
        +fontFace: string
        +fontFaceName: string
        +fontJustifyHorizontal: string
        +fontJustifyHorizontalName: string
        +fontSize: integer
        +color: ColorEntry
        +fontOutline: string
        +fontShadow: FontShadow
    }

    class DisplayTextEntry {
        +enabled: boolean
        +name: string
        +text: string
        +guid: string
        +useDefaultFontFace: boolean
        +useDefaultFontSize: boolean
        +useDefaultFontColor: boolean
        +useDefaultFontOutline: boolean
        +useDefaultFontShadow: boolean
        +constrainToParent: boolean
        +maxWidthPercent: number
        +position: DisplayTextPosition
    }

    class DisplayTextPosition {
        +xPos: number
        +yPos: number
        +relativeTo: string
        +relativeToName: string
        +relativeToFrame: string
        +relativeToFrameName: string
    }

    class FontShadow {
        +enabled: boolean
        +color: string
        +xOffset: number
        +yOffset: number
    }

    DisplayTextEntry --|> DisplayTextDefault
    DisplayText --> DisplayTextDefault
    DisplayText --> DisplayTextEntry
    DisplayTextEntry --> DisplayTextPosition
    DisplayTextDefault --> FontShadow
```

The saved settings keep a spec's own `displayText` and the global `core.displayText` apart. `Character:FillSpecializationCacheSettings` composes the runtime copy: Global Bar Text entries in scope come first when the spec's Include Global Bar Text is on (`globalBarTextCount` of them), then the spec's own, and `default` comes from Global Options when the spec uses the global font settings.

## Key Function Reference

| Function | File | Purpose |
| - | - | - |
| `UpdateResourceBarText()` | Core/Functions/BarText.lua | Entry point: early-out gates, lookup refresh, per-entry render |
| `RenderNow()` | Core/Functions/BarText.lua | Runs visibility and bar text immediately for a self-driven bar that comes on screen mid-tick |
| `RefreshLookupDataBase()` | Core/Functions/BarText.lua | Shared lookup values and the shared refreshers |
| `RefreshCastbarLookupData()`, `RefreshTargetCastbarLookupData()`, `RefreshOtherBarsLookupData()`, `RefreshPetLookupData()`, `RefreshTotemLookupData()`, `RefreshCustomBarLookupData()`, `RefreshSkyridingLookupData()` | Core/Functions/BarText.lua | Shared refreshers for the self-driven and shared bars |
| `TRB.Functions.RefreshLookupData()` | Class modules | The active spec's lookup refresh, assigned in `SwitchSpec` |
| `BuildActiveVariableSet()` | Core/Functions/BarText.lua | Which variables, refresher groups, and self-driven variables enabled entries use |
| `BuildDisplayList()` | Core/Functions/BarText.lua | Groups the enabled entries by anchor for the passes that follow |
| `LookupChanged()` | Core/Functions/BarText.lua | Memoizes a lookup value and color; secrets always change |
| `MarkLookupDirty()` / `InvalidateLookupMemoization()` | Core/Functions/BarText.lua | Force the next refresh (and clear the memo) |
| `RenderBarTextEntry()` | Core/Functions/BarText.lua | Signature-keyed plan render with an unchanged-skip |
| `CompileEntrySignatureFn()` / `AppendTreeSignature()` | Core/Functions/BarText.lua | Branch-outcome signature, compiled or interpreted |
| `GetReturnText()` | Core/Functions/BarText.lua | Legacy resolver; builds plans and is the fallback |
| `CreateBarTextTree()` / `ScanForLogicSymbols()` | Core/Functions/BarText.lua | Parse text into a conditional tree |
| `BuildConditionalTemplate()` / `CompileConditionalExpression()` | Core/Functions/BarText.lua | Normalize and compile a condition once |
| `ResolveConditionalValues()` | Core/Functions/BarText.lua | Argument values: logic value or validator answer |
| `RemoveInvalidVariablesFromBarText()` | Core/Functions/BarText.lua | Evaluate conditions and return the surviving text |
| `AddToBarTextCache()` / `GetFromBarTextCache()` | Core/Functions/BarText.lua | Build and fetch the `string.format` template |
| `ClearBarTextCacheHash()` | Core/Functions/BarText.lua | Wipe the template hash, plans, signature functions, and entry states |
| `IsValidVariableBase()` | Core/Functions/BarText.lua | Bare checks of the shared variables |
| `IsValidVariableForSpec()` | Class modules | Bare checks of the spec's variables, after the base |
| `SetBoundBarVariables()` | Core/Functions/BarText.lua | Registers the live spec's Custom Bar variables and bare checks |
| `GetCommonIcons()` / `GetCommonValues()` | Core/Functions/BarText.lua | Shared icon and value entries, shaped by the flavor |
| `FillBarTextVariables()` | Flavor `*Classes.lua` / `Templates/Archetypes.lua` | Fills a spec cache's `barTextVariables` |
| `GetVariableMetadata()` / `GetVariableCategory()` | Core/Functions/BarText.lua | Panel badges and groups |
| `GetAnchorFrame()` | Core/Functions/BarText.lua | Resolves an anchor name through its cached plan |
| `GetAnchorCatalog()` / `GetEntryGroupKey()` | Core/Functions/BarText.lua | Bound to Bar list and each entry's options grouping |
| `GetContainerAnchorOptions()` | Core/Functions/BarText.lua | A spec's `Container::*` anchors |
| `IsEntryInScope()` / `IsEntryAnchoredToBarGroup()` | Core/Functions/BarText.lua | Whether a spec can show an entry; whether it rides a bar group |
| `GetBarTextFrame()` | Class modules | Class-specific anchors |
| `CreateBarTextFrames()` / `RepositionBarTextEntry()` | Core/Functions/BarText.lua | Build all text frames; move one |
| `ApplyDisplayedBoundText()` | Core/Functions/BarText.lua | Adds the bound text of the Custom Bars a Druid form shows |
| `Show()` / `Hide()` | Core/Functions/BarText.lua | Bulk visibility from `ProcessBars`; Screen text stays |
| `TimerPrecision()` / `DurationTimerPrecision()` | Core/Functions/BarText.lua | Format a time with the Timer Precision settings; the duration-object version keeps the threshold and `m:ss` for secret times |
| `ZeroTimerText()` / `UnknownValue()` / `UnknownTimerValue()` | Core/Functions/BarText.lua | Cached zero time; the unreadable Cooldown Manager value |

## Data Store Summary

| Store | Location | Purpose |
| - | - | - |
| `TRB.Data.lookup` | Global | Display strings, possibly secret |
| `TRB.Data.lookupLogic` | Global | Plain values for conditions |
| `TRB.Data.prevLookupState` | Global | `LookupChanged` memo |
| `TRB.Data.barTextVariables` | Global | The active spec's `{ icons, values, pipe, percent }` |
| `TRB.Data.barTextVariablesRegistry` | Global | `compositeKey` → `FillBarTextVariables` |
| `TRB.Data.activeVariables` | Global | Variables and icons enabled entries use; `nil` means rebuild |
| `TRB.Data.lookupDirty` | Global | Forces the next refresh past the early-out |
| `TRB.Data.barTextVisibilityRefreshNeeded` | Global | Forces one refresh after a text frame is shown |
| `specCache[compositeKey].barTextVariables` | Per spec | That spec's `{ icons, values }` |
| `specCache[compositeKey].settings.displayText` | Per spec | Composed entries and defaults |
| `TRB.Data.cache.*` | Global | Symbols, trees, templates, and frame state (see [Caches](#caches)) |
| `TRB.Frames.textFrames` | Global | Text frames, each with `.font` |
| `Global_TwintopResourceBar` | Global | Resource and casting values for other addons |
