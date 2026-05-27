# Bar Text Processing System

This document provides a detailed diagram of how bar text processing works in the Twintop's Resource Bar addon.

## High-Level Overview

```mermaid
flowchart TB
    subgraph "📝 Bar Text Settings"
        BTS[("displayText.barText[]<br/>• enabled<br/>• text<br/>• font settings<br/>• position (relativeToFrame)")]
    end

    subgraph "💾 Data Sources"
        LU[("TRB.Data.lookup<br/>Formatted strings<br/>$insanity → colorized text")]
        LL[("TRB.Data.lookupLogic<br/>Raw values<br/>$insanity → 150")]
        BTV[("barTextVariables<br/>• icons[]<br/>• values[]")]
        AV[("TRB.Data.activeVariables<br/>Set of $vars / #icons<br/>actually referenced by enabled<br/>bar text entries")]
    end

    subgraph "📦 barTextVariables Provenance"
        GCI["GetCommonIcons(additional)"] --> BTV
        GCV["GetCommonValues(additional)"] --> BTV
        FBVR[("barTextVariablesRegistry<br/>[compositeKey] → FillBarTextVariables()")]
        FBVR -->|"Invoked by<br/>EnsureSpecCache()"| BTV
    end

    subgraph "🚦 Refresh Gates"
        LD[("TRB.Data.lookupDirty<br/>(MarkLookupDirty / LookupChanged)")]
        VR[("TRB.Data.barTextVisibilityRefreshNeeded<br/>(set by ProcessBars on hidden→visible)")]
    end

    subgraph "🖼️ Frame Infrastructure"
        TF[("TRB.Frames.textFrames[]<br/>• frame<br/>• frame.font (FontString)")]
    end

    BTS --> URBT["UpdateResourceBarText()"]
    LU --> URBT
    LL --> URBT
    BTV --> URBT
    AV --> URBT
    LD --> URBT
    VR --> URBT
    URBT --> TF
```

The two refresh-gate flags allow `UpdateResourceBarText` to early-exit when nothing has changed:

- **`lookupDirty`** — set by `MarkLookupDirty()` or `LookupChanged()` whenever lookup-affecting state changes. Cleared once consumed.
- **`barTextVisibilityRefreshNeeded`** — set by `BarVisibility:ProcessBars()` on a hidden→visible transition so newly-shown bars get a forced repaint.

When `not visibilityRefresh and not lookupDirty and not inCombat and not HasActiveTimers()`, the function returns immediately without any string work.

## Bar Text Variables Provenance

Bar text variables (`barTextVariables.icons` and `barTextVariables.values`) define which `$variable` and `#icon` tokens are valid for each specialization. These are populated via a centralized registration system:

```mermaid
flowchart TB
    subgraph "📋 Load-Time Registration"
        CLS["ClassModules/Classes/*Classes.lua"] --> DEF["Define FillBarTextVariables()"]
        DEF --> REG["barTextVariablesRegistry[compositeKey]<br/>= FillBarTextVariables"]
    end

    subgraph "🔧 FillBarTextVariables(specCacheEntry)"
        FBV["FillBarTextVariables()"] --> GCI["GetCommonIcons(additionalIcons)"]
        FBV --> GCV["GetCommonValues(additionalValues)"]
        GCI --> BASE_I["~3 base icons:<br/>#casting, #item_ITEMID_, #spell_SPELLID_"]
        GCV --> BASE_V["~30 base values:<br/>$gcd, $haste, $crit, $mastery,<br/>$vers, $health, $inCombat, etc."]
        BASE_I --> MERGE_I["+ spec-specific icons"]
        BASE_V --> MERGE_V["+ spec-specific values<br/>($mana, $insanity, etc.)"]
        MERGE_I --> STORE_I["specCacheEntry.barTextVariables.icons"]
        MERGE_V --> STORE_V["specCacheEntry.barTextVariables.values"]
    end

    subgraph "📌 Invocation Points"
        INV1["SwitchSpec() → FillSpellData_[Spec]()"] -->|"Active spec"| FBV
        INV2["EnsureSpecCache(compositeKey)"] -->|"Cross-class editing<br/>(lazy, on first panel open)"| FBV
    end
```

The `GetCommonIcons()` and `GetCommonValues()` functions in `Functions/BarText.lua` provide the base set of icons and values shared across all specializations. Each spec's `FillBarTextVariables()` passes spec-specific additions that get appended to the common set.

## Active Variable Set (Per-Spec Filter)

Not every variable in `barTextVariables` is actually used by the user's current bar text templates. `BuildActiveVariableSet(settings)` scans all enabled `displayText.barText[i].text` strings and extracts the set of `$variable` and `#icon` tokens actually referenced. The result lives at `TRB.Data.activeVariables`.

```mermaid
flowchart LR
    SETTINGS[("settings.displayText.barText[]")] --> SCAN["BuildActiveVariableSet()"]
    SCAN -->|"%$[%a_][%w_]*"| VARS["$variable matches"]
    SCAN -->|"#[%a_][%w_]*"| ICONS["#icon matches"]
    VARS --> AV[("TRB.Data.activeVariables")]
    ICONS --> AV
    AV -->|"Read by"| RLD["RefreshLookupData_X()<br/>(spec implementations)"]
    RLD -->|"Skip work for unused vars"| LU[("lookup / lookupLogic")]
```

Spec `RefreshLookupData` implementations consult `activeVariables` to skip computing values that no enabled bar text entry references. The set is rebuilt when it is `nil` (after settings changes that invalidate it).

## Complete Processing Flow

```mermaid
flowchart TB
    subgraph "🔄 Update Entry Point"
        START["UpdateResourceBarText(settings, refreshText)"] --> GATE{"visibilityRefresh<br/>OR lookupDirty<br/>OR inCombat<br/>OR HasActiveTimers?"}
        GATE -->|"No"| EARLY["Early return (no work)"]
        GATE -->|"Yes"| CLEAR["Clear lookupDirty"]
        CLEAR --> AVCHECK{"activeVariables nil?"}
        AVCHECK -->|"Yes"| BAVS["BuildActiveVariableSet(settings)"]
        AVCHECK -->|"No"| RLDB
        BAVS --> RLDB["RefreshLookupDataBase(settings)"]
        RLDB -->|"Stats, health, GCD"| LU1[("lookup")]
        RLDB -->|"Raw values"| LL1[("lookupLogic")]
        RLDB --> RLD["TRB.Functions.RefreshLookupData()"]
        RLD -->|"Spec variables"| LU1
        RLD -->|"Spec raw values"| LL1
    end

    subgraph "📋 Per-Entry Processing"
        START --> LOOP["For each barText[i] where enabled=true"]
        LOOP --> GBTF["GetBarTextFrame(relativeToFrame)"]
        GBTF -->|"frame, isEnabled, isVisible"| VIS{"isVisible?"}
        VIS -->|"No"| SKIP["Skip this entry"]
        VIS -->|"Yes"| GRT["GetReturnText(barText.text)"]
    end

    subgraph "🌲 Conditional Tree Processing"
        GRT --> GFBTTC["GetFromBarTextTreeCache(text)"]
        GFBTTC -->|"Cache miss"| CBT["CreateBarTextTree(text)"]
        CBT --> SLS["ScanForLogicSymbols(text)"]
        SLS -->|"Tokenize { } [ ] operators"| TREE[("Parsed Tree<br/>• symbols[]<br/>• barText[]<br/>• logic blocks")]
        GFBTTC -->|"Cache hit"| TREE
        TREE --> RIVFBT["RemoveInvalidVariablesFromBarText(tree)"]
    end

    subgraph "⚖️ Conditional Evaluation (Compiled)"
        RIVFBT --> FOREACH["For each logic node"]
        FOREACH --> COMPCHECK{"node.compiledExpression nil?"}
        COMPCHECK -->|"Yes — first run"| COMP["CompileConditionalExpression(node)<br/>• Normalize ! & || → not / and / or<br/>• Build varInfos { var, IsValidVariableForSpec }<br/>• loadstring once → fn(v1, v2, …)"]
        COMP --> CACHE_CE[("node.compiledExpression<br/>{ fn, varCount, varInfos }<br/>or { invalid = true }")]
        COMPCHECK -->|"No — cached"| CACHE_CE
        CACHE_CE --> CHECK_INV{"invalid?"}
        CHECK_INV -->|"Yes"| INVALID["Mark block INVALID"]
        CHECK_INV -->|"No"| RESOLVE["ResolveConditionalValues(ce)<br/>(read lookupLogic[var] per varInfo)"]
        RESOLVE --> CALL["ce.fn(unpack(args))"]
        CALL -->|"true"| TRUE["Return trueResult branch"]
        CALL -->|"false"| FALSE["Return falseResult branch"]
        TRUE --> RECURSE["Recurse into child barText[]"]
        FALSE --> RECURSE
        INVALID --> RECURSE
    end

    %% Compiled expressions eliminate per-frame loadstring + string.find +
    %% operator normalization. Each conditional is compiled once on first hit
    %% and reused on every subsequent UpdateResourceBarText call.

    subgraph "🔤 Token Replacement"
        RIVFBT -->|"Processed text"| GFBTC["GetFromBarTextCache(text)"]
        GFBTC -->|"Cache miss"| ABTC["AddToBarTextCache(text)"]
        ABTC --> SCAN["Scan for # $ | % tokens"]
        SCAN --> MATCH["Match against barTextVariables"]
        MATCH --> FORMAT["Build stringFormat with %s placeholders"]
        FORMAT --> CACHE[("Cache Entry<br/>• cleanedText<br/>• stringFormat<br/>• variables[]")]
        GFBTC -->|"Cache hit"| CACHE
    end

    subgraph "🎨 Final Rendering"
        CACHE --> MAPPING["Build mapping[] from lookup[var]"]
        MAPPING --> SPRINTF["string.format(stringFormat, unpack(mapping))"]
        SPRINTF --> SETTEXT["textFrame.font:SetText(result)"]
    end

    RECURSE --> GFBTC
```

## Frame Resolution: `GetAnchorFrame()`, `GetBarTextFrame()`, and `CreateBarTextFrames()`

Frame resolution is now layered across three functions:

1. **`GetAnchorFrame(relativeToFrame, classId, specId)`** (in Functions/BarText.lua) — the unified entry point. Handles `UIParent`, the `Container::<barGroupKey>` prefix, and otherwise delegates to `Class:GetBarTextFrame()`.
2. **`GetBarTextFrame()`** (in each ClassModule) — resolves class-specific bar frames (primary, health, mana, combo-point nodes, stagger, defensives, etc.).
3. **`CreateBarTextFrames()`** (in Functions/BarText.lua) — creates the text frames using the resolver above, with `_G["TwintopResourceBarFrame_" .. name]` as a final fallback.

```mermaid
flowchart TB
    subgraph "📍 GetAnchorFrame() — Unified Entry"
        INPUT["relativeToFrame string<br/>e.g. 'Resource', 'UIParent',<br/>'ComboPoint1', 'Container::comboPoints'"]
        INPUT --> SPECIAL{"Match prefix?"}
        SPECIAL -->|"'UIParent'"| UI["return UIParent, true, true"]
        SPECIAL -->|"'Container::<key>'"| CONT["GetContainerAnchorDefinition(classId, specId, key)"]
        CONT --> CFR["BarGroup:GetContainerFrame()<br/>+ barGroup.isVisible"]
        SPECIAL -->|"Other"| GBTF["Class:GetBarTextFrame(relativeToFrame)"]
        GBTF --> RET["Return (frame, isEnabled, isVisible)"]
        UI --> RET
        CFR --> RET
    end

    subgraph "🔍 GetBarTextFrame() — Class-Specific"
        STRIP["Strip underscores"] --> MATCH{"Match frame type"}
        MATCH -->|"'Resource' / 'ResourceBar'"| PRI["barGroups.primary:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'HealthBar'"| HEALTH["barGroups.health:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'ManaBar'"| MANA["barGroups.mana:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'ComboPointN'"| CP["barGroups.secondary/defensives:GetNode(N):GetResourceFrame()"]
        MATCH -->|"Class-specific frames"| CUSTOM["e.g. 'StaggerBar' (Monk)<br/>'IgnorePain*', 'ShieldBlock*' (Warrior)"]
        MATCH -->|"No match"| NIL["Return nil, true, false"]
        PRI --> RET2["(frame, isEnabled, isVisible)"]
        HEALTH --> RET2
        MANA --> RET2
        CP --> RET2
        CUSTOM --> RET2
    end

    subgraph "🏗 CreateBarTextFrames() — Frame Creation"
        CBTF["For each barText entry"] --> CALL["GetAnchorFrame(relativeToFrame)"]
        CALL --> CHECK{"frame returned?"}
        CHECK -->|"nil"| FALLBACK["_G['TwintopResourceBarFrame_' .. name]"]
        CHECK -->|"frame"| MAKE["CreateFrame('Frame', name, parent)<br/>+ CreateFontString"]
        FALLBACK --> MAKE
    end
```

### Container Anchors (`Container::<barGroupKey>`)

The `Container::` prefix lets bar text anchor to an entire multi-node bar's **container frame** instead of an individual node. Useful for labels that should follow the whole row of combo points / runes / soul fragments rather than a single charge.

- Supported resource types (from `containerAnchorLabelByResourceType`): `AngelicFeather`, `ArcaneCharges`, `BoneShield`, `Chi`, `ComboPoints`, `Essence`, `HolyPower`, `Icicles`, `Lightweaver`, `MaelstromWeapon`, `Runes`, `SoulFragments`, `SoulShards`, `TipOfTheSpear`, `WhirlwindCharges`.
- A bar type opts in by setting `allowContainerAnchor = true` (default) and having `maxNodes > 1` in its `BarGroupsFactory:GetSpecConfiguration(specId)` entry.
- `GetContainerAnchorOptions(classId, specId)` returns the list of valid container anchors for a spec's anchor dropdown.
- `IsEntryAnchoredToBarGroup(entry, barGroupKey, classId, specId)` answers "is this bar text entry anchored to this bar group?" — used when a layout pass needs to reposition all bar text attached to a given group.

> **Note:** Each class module implements its own `GetBarTextFrame()` with only the frame types that class uses. For example, Priest handles `Resource`, `HealthBar`, and `ManaBar`; Warrior handles `Resource`, `HealthBar`, `IgnorePain*`, `ShieldBlock*`, and `ComboPointN` (for defensives); Monk handles `Resource`, `HealthBar`, and `StaggerBar`.

## Variable Validation: `IsValidVariableForSpec()`

```mermaid
flowchart TB
    subgraph "✅ Variable Validation Flow"
        VAR["Input: '$variableName'"]
        VAR --> BASE["IsValidVariableBase(var)"]
        
        BASE --> BASEMATCH{"Is base variable?"}
        BASEMATCH -->|"Yes"| BASEVALID["Return true"]
        BASEMATCH -->|"No"| SPEC["Spec-specific check"]
        
        subgraph "📊 Base Variables (Always Valid)"
            BASEVARS["$crit, $critPercent, $critRating<br/>$mastery, $masteryPercent, $masteryRating<br/>$haste, $hastePercent, $hasteRating<br/>$vers, $versatility, $oVers,<br/>$versPercent, $versatilityPercent, $oVersPercent<br/>$dVers, $dversPercent<br/>$versRating, $versatilityRating, $dVersRating<br/>$gcd<br/>$int, $intellect, $agi, $agility,<br/>$str, $strength, $stam, $stamina<br/>$inCombat, $inCombatTime"]
        end
        
        BASE --> BASEVARS
        
        SPEC --> SPECID{"Check specId"}
        SPECID -->|"Shadow (3)"| SHADOW["Check Shadow variables"]
        SPECID -->|"Discipline (1)"| DISC["Check Discipline variables"]
        SPECID -->|"Holy (2)"| HOLY["Check Holy variables"]
        
        SHADOW --> SHADOWCHECK{"Variable type?"}
        SHADOWCHECK -->|"$insanity, $mana"| ALWAYS["Always valid"]
        SHADOWCHECK -->|"$vfTime"| CONDITIONAL["Valid if buff active<br/>Check snapshotData"]
        SHADOWCHECK -->|"Unknown"| NOTFOUND["Return false"]
        
        ALWAYS --> RAWVAL["Return lookupLogic[var]"]
        CONDITIONAL --> RAWVAL
    end
```

## Conditional Logic Tokenization: `ScanForLogicSymbols()`

```mermaid
flowchart TB
    subgraph "🔍 Symbol Scanning"
        INPUT["Input: '{$insanity > 50}[High][Low]'"]
        INPUT --> ITER["Iterate character by character"]
        
        ITER --> DETECT{"Detect symbol type"}
        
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
        
        SYMBOLS[("symbols[]<br/>• symbol<br/>• position<br/>• level<br/>• parenLevel")]
    end
```

## Conditional Tree Structure

```mermaid
flowchart TB
    subgraph "🌲 Parsed Tree Structure"
        ROOT["CreateBarTextTree() result"]
        ROOT --> SYMBOLS2[("symbols[]<br/>Tokenized positions")]
        ROOT --> BARTEXT["barText[]"]
        
        BARTEXT --> PLAIN["'plain text string'"]
        BARTEXT --> LOGIC["Logic Block Object"]
        
        LOGIC --> LOGICSTR["logic: 'condition expression'"]
        LOGIC --> LOGICVARS["logicVariables[]"]
        LOGIC --> PROCESSED["processedLogicStrings[]<br/>(evaluation cache)"]
        LOGIC --> TRUE2["trueResult: { barText: [...] }"]
        LOGIC --> FALSE2["falseResult: { barText: [...] }"]
        
        LOGICVARS --> VARENTRY["{ variable, beforeVar,<br/>prevSymbol, nextSymbol }"]
        
        TRUE2 -->|"Recursive"| BARTEXT
        FALSE2 -->|"Recursive"| BARTEXT
    end
```

## Token Types and Replacement

```mermaid
flowchart LR
    subgraph "🏷️ Token Types"
        DOLLAR["$ Variable<br/>$mana, $insanity"]
        HASH["# Icon<br/>#casting, #spell_12345_"]
        PIPE["|| Pipe<br/>||n (newline)<br/>||c, ||r (color)"]
        PERCENT["%% Percent<br/>%% → literal %"]
    end

    subgraph "🔄 Replacement Process"
        DOLLAR -->|"lookup[$mana]"| DOLLAROUT["'|cFF0000FF5000|r'"]
        HASH -->|"GetSpellInfo / barTextVariables.icons"| HASHOUT["'|Tpath/icon.blp:0|t'"]
        PIPE -->|"Direct replacement"| PIPEOUT["'\\n' or '|c' / '|r'"]
        PERCENT -->|"Direct replacement"| PERCENTOUT["'%'"]
    end
```

## Cache Structure

```mermaid
flowchart TB
    subgraph "💾 Caching Layers"
        INPUT2["Raw bar text string"]

        INPUT2 --> TREECACHE{"barTextTree cache?"}
        TREECACHE -->|"Miss"| PARSETREE["Parse with CreateBarTextTree()"]
        PARSETREE --> STORETREE["Store in TRB.Data.cache.barTextTree[text]"]
        TREECACHE -->|"Hit"| USETREE["Use cached tree"]

        STORETREE --> EVALUATE["Evaluate conditionals<br/>(via node.compiledExpression)"]
        USETREE --> EVALUATE

        EVALUATE --> PROCESSED2["Processed text (conditionals resolved)"]

        PROCESSED2 --> TEXTCACHE{"barTextCacheHash hit?"}
        TEXTCACHE -->|"Miss"| PARSETEXT["Parse with AddToBarTextCache()"]
        PARSETEXT --> STORETEXT["Append TRB.Data.cache.barText<br/>+ update barTextCacheHash"]
        TEXTCACHE -->|"Hit"| USETEXT["Use cached format"]

        STORETEXT --> CACHEENTRY
        USETEXT --> CACHEENTRY

        CACHEENTRY[("Cache Entry<br/>• cleanedText<br/>• stringFormat<br/>• variables[]")]

        CACHEENTRY --> FORMAT["string.format(stringFormat, ...)"]
    end
```

Three complementary caches keep per-frame string work near-zero:

| Cache | Key | Stores |
| - | - | - |
| `TRB.Data.cache.symbols[text]` | Raw text | Tokenized symbol positions from `ScanForLogicSymbols` |
| `TRB.Data.cache.barTextTree[text]` | Raw text | Parsed conditional tree (with compiled expressions attached to nodes lazily) |
| `TRB.Data.cache.barText[]` + `barTextCacheHash[cleanedText]` | Cleaned text | Format string + variable list for `string.format` |

`ClearBarTextCacheHash()` wipes the hash whenever settings changes might invalidate the cached format strings. Compiled expressions live on tree nodes (`node.compiledExpression`) and are rebuilt automatically the next time the node is evaluated.

## Bar Text Settings Structure

```mermaid
classDiagram
    class DisplayText {
        +default: DefaultSettings
        +barText: DisplayTextEntry[]
    }
    
    class DefaultSettings {
        +fontFace: string
        +fontFaceName: string
        +fontJustifyHorizontal: string
        +fontJustifyHorizontalName: string
        +fontSize: number
        +color: ColorTable
    }
    
    class DisplayTextEntry {
        +enabled: boolean
        +name: string
        +text: string
        +guid: string
        +fontFace: string
        +fontFaceName: string
        +fontJustifyHorizontal: string
        +fontJustifyHorizontalName: string
        +fontSize: number
        +color: ColorTable
        +useDefaultFontFace: boolean
        +useDefaultFontSize: boolean
        +useDefaultFontColor: boolean
        +position: Position
    }
    
    class ColorTable {
        +color: string  (e.g. "FFFFFFFF")
    }
    
    class Position {
        +xPos: number
        +yPos: number
        +relativeTo: string
        +relativeToName: string
        +relativeToFrame: string
        +relativeToFrameName: string
    }
    
    DisplayText --> DefaultSettings
    DisplayText --> DisplayTextEntry
    DisplayTextEntry --> ColorTable
    DefaultSettings --> ColorTable
    DisplayTextEntry --> Position
```

## Text Frame Creation

```mermaid
sequenceDiagram
    participant SwitchSpec
    participant CreateBarTextFrames
    participant GetAnchorFrame
    participant GetBarTextFrame
    participant WoW API
    participant textFrames

    SwitchSpec->>CreateBarTextFrames: CreateBarTextFrames(classId, specId)

    loop For each barText entry
        CreateBarTextFrames->>GetAnchorFrame: GetAnchorFrame(relativeToFrame, classId, specId)
        alt UIParent
            GetAnchorFrame-->>CreateBarTextFrames: (UIParent, true, true)
        else Container::barGroupKey
            GetAnchorFrame->>GetAnchorFrame: GetContainerAnchorDefinition()
            GetAnchorFrame-->>CreateBarTextFrames: (BarGroup:GetContainerFrame(), true, isVisible)
        else Class-specific
            GetAnchorFrame->>GetBarTextFrame: Class:GetBarTextFrame(relativeToFrame)
            GetBarTextFrame-->>GetAnchorFrame: (frame, isEnabled, isVisible)
            GetAnchorFrame-->>CreateBarTextFrames: (frame, isEnabled, isVisible)
        end

        alt Frame found
            CreateBarTextFrames->>WoW API: CreateFrame("Frame", name, parentFrame)
            WoW API-->>CreateBarTextFrames: newFrame
            CreateBarTextFrames->>WoW API: newFrame:CreateFontString(nil, "BACKGROUND")
            WoW API-->>CreateBarTextFrames: fontString
            CreateBarTextFrames->>textFrames: Store {frame, frame.font}
        else Frame not found
            CreateBarTextFrames->>WoW API: _G["TwintopResourceBarFrame_"..name]
            WoW API-->>CreateBarTextFrames: globalFrame (or nil)
        end
    end
```

## Key Function Reference

| Function | File | Purpose |
| - | - | - |
| `UpdateResourceBarText()` | Functions/BarText.lua | Main entry point, orchestrates full update with early-out gates |
| `RefreshLookupDataBase()` | Functions/BarText.lua | Populates base stats in lookup tables |
| `GetReturnText()` | Functions/BarText.lua | Processes conditionals and returns final text |
| `CreateBarTextTree()` | Functions/BarText.lua | Parses text into conditional tree structure |
| `ScanForLogicSymbols()` | Functions/BarText.lua | Tokenizes symbols for parsing |
| `RemoveInvalidVariablesFromBarText()` | Functions/BarText.lua | Evaluates conditionals, returns processed text |
| `CompileConditionalExpression()` | Functions/BarText.lua | Compiles a node's condition into a reusable Lua function (one-shot `loadstring`) |
| `ResolveConditionalValues()` | Functions/BarText.lua | Reads `lookupLogic[var]` for each `varInfo` and returns the argument list |
| `AddToBarTextCache()` | Functions/BarText.lua | Tokenizes variables, creates format string |
| `GetFromBarTextCache()` | Functions/BarText.lua | Retrieves cached parse result |
| `GetFromBarTextTreeCache()` | Functions/BarText.lua | Retrieves cached tree structure |
| `ClearBarTextCacheHash()` | Functions/BarText.lua | Wipes the `barTextCacheHash` lookup (e.g. after settings edits) |
| `BuildActiveVariableSet()` | Functions/BarText.lua | Scans enabled bar text and populates `TRB.Data.activeVariables` |
| `LookupChanged()` / `MarkLookupDirty()` | Functions/BarText.lua | Sets `TRB.Data.lookupDirty` to force a refresh next tick |
| `InvalidateLookupMemoization()` | Functions/BarText.lua | Clears any cached lookup-derived memoization |
| `GetAnchorFrame()` | Functions/BarText.lua | Unified frame resolver (UIParent / `Container::*` / class delegate) |
| `GetContainerAnchorOptions()` | Functions/BarText.lua | Returns valid `Container::*` anchors for a spec's anchor dropdown |
| `IsEntryAnchoredToBarGroup()` | Functions/BarText.lua | Tests if a bar text entry is anchored to a specific BarGroup |
| `RepositionBarTextEntry()` | Functions/BarText.lua | Repositions a single text frame after position/anchor edits |
| `IsValidVariableForSpec()` | ClassModules/*.lua | Validates variable for current spec |
| `IsValidVariableBase()` | Functions/BarText.lua | Validates common base variables |
| `GetBarTextFrame()` | ClassModules/*.lua | Resolves class-specific frame reference |
| `CreateBarTextFrames()` | Functions/BarText.lua | Creates text frame infrastructure |
| `Show()` / `Hide()` | Functions/BarText.lua | Bulk show/hide of bar text frames (used by `HideResourceBar`); honors `UIParent`-anchored entries during transitions |
| `TimerPrecision()` | Functions/BarText.lua | Helper for formatting timer values with consistent precision |
| `GetCommonIcons()` | Functions/BarText.lua | Returns base icon entries shared by all specs |
| `GetCommonValues()` | Functions/BarText.lua | Returns base value entries shared by all specs |
| `FillBarTextVariables()` | ClassModules/Classes/*.lua | Populates specCacheEntry.barTextVariables |

## Data Store Summary

| Store | Location | Purpose |
| - | - | - |
| `TRB.Data.lookup` | Global | Formatted colored strings for display |
| `TRB.Data.lookupLogic` | Global | Raw numeric values for conditional evaluation |
| `TRB.Data.barTextVariables` | Global | Effective `{ icons, values }` for the active spec (populated via `FillBarTextVariables`) |
| `TRB.Data.barTextVariablesRegistry` | Global | Maps compositeKey → `FillBarTextVariables()` function |
| `TRB.Data.activeVariables` | Global | Set of `$var` / `#icon` tokens actually referenced by enabled bar text entries (built by `BuildActiveVariableSet`) |
| `TRB.Data.lookupDirty` | Global | Boolean flag; when `true` the next `UpdateResourceBarText` will refresh the lookup tables |
| `TRB.Data.barTextVisibilityRefreshNeeded` | Global | Boolean flag set by `BarVisibility:ProcessBars()` on a hidden→visible transition; forces one refresh |
| `specCache[compositeKey].barTextVariables` | Per-spec | Per-spec variable definitions `{ icons = {}, values = {} }` |
| `TRB.Data.cache.barText` | Global | Cached parsed text with format strings |
| `TRB.Data.cache.barTextTree` | Global | Cached conditional tree structures (with `node.compiledExpression`) |
| `TRB.Data.cache.symbols` | Global | Cached tokenized symbol positions |
| `barTextCacheHash` | Local upvalue (BarText.lua) | O(1) `cleanedText` → `cache.barText` index; cleared by `ClearBarTextCacheHash` |
| `TRB.Frames.textFrames` | Global | Array of text Frame objects |
| `settings.displayText.barText` | Spec settings | User-configured bar text entries |
