# Bar Text Processing System

This document provides a detailed diagram of how bar text processing works in the Twintop's Resource Bar addon.

## High-Level Overview

```mermaid
flowchart TB
    subgraph "📝 Bar Text Settings"
        BTS[("displayText.barText[]<br/>• enabled<br/>• text<br/>• font settings<br/>• position")]
    end

    subgraph "💾 Data Sources"
        LU[("TRB.Data.lookup<br/>Formatted strings<br/>$insanity → '|cFF00FF00150|r'")]
        LL[("TRB.Data.lookupLogic<br/>Raw values<br/>$insanity → 150")]
        BTV[("barTextVariables<br/>• icons[]<br/>• values[]")]
    end

    subgraph "📦 barTextVariables Provenance"
        GCI["GetCommonIcons(additional)"] --> BTV
        GCV["GetCommonValues(additional)"] --> BTV
        FBVR[("barTextVariablesRegistry<br/>[compositeKey] → FillBarTextVariables()")]
        FBVR -->|"Invoked by<br/>EnsureSpecCache()"| BTV
    end

    subgraph "🖼️ Frame Infrastructure"
        TF[("TRB.Frames.textFrames[]<br/>• frame<br/>• frame.font (FontString)")]
    end

    BTS --> URBT["UpdateResourceBarText()"]
    LU --> URBT
    LL --> URBT
    BTV --> URBT
    URBT --> TF
```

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

## Complete Processing Flow

```mermaid
flowchart TB
    subgraph "🔄 Update Entry Point"
        START["UpdateResourceBarText(settings, refreshText)"] --> RLDB["RefreshLookupDataBase(settings)"]
        RLDB -->|"Stats, health, GCD"| LU1[("lookup")]
        RLDB -->|"Raw values"| LL1[("lookupLogic")]
        START --> RLD["TRB.Functions.RefreshLookupData()"]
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

    subgraph "⚖️ Conditional Evaluation"
        RIVFBT --> FOREACH["For each logic block"]
        FOREACH --> GETVAR["Get logicVariables[]"]
        GETVAR --> IVFS["IsValidVariableForSpec(var)"]
        IVFS -->|"Invalid"| INVALID["Mark block INVALID"]
        IVFS -->|"Valid"| GETRAW["Get lookupLogic[var]"]
        GETRAW --> BUILD["Build evaluable string"]
        BUILD -->|"! → not<br/>& → and<br/>|| → or"| EVAL["loadstring('return (...)')()"]
        EVAL -->|"true"| TRUE["Return trueResult branch"]
        EVAL -->|"false"| FALSE["Return falseResult branch"]
        TRUE --> RECURSE["Recurse into child barText[]"]
        FALSE --> RECURSE
        INVALID --> RECURSE
    end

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

## Frame Resolution: `GetBarTextFrame()` and `CreateBarTextFrames()`

Frame resolution is split across two functions:

- **`GetBarTextFrame()`** (in each ClassModule) resolves class-specific bar frames (primary, health, mana, combo points, stagger, defensives, etc.).
- **`CreateBarTextFrames()`** (in Functions/BarText.lua) handles special cases (`UIParent`, `AllComboPoints`) and the `_G` fallback **before** calling `GetBarTextFrame()`.

```mermaid
flowchart TB
    subgraph "📍 CreateBarTextFrames() — Special Cases"
        INPUT["relativeToFrame string<br/>e.g., 'Resource', 'UIParent', 'ComboPoint1'"]
        INPUT --> SPECIAL{"Special case?"}
        SPECIAL -->|"'UIParent'"| UI["UIParent frame<br/>(always valid, always visible)"]
        SPECIAL -->|"'AllComboPoints'"| ALLCP["Skip (no single frame)"]
        SPECIAL -->|"Other"| GBTF["GetBarTextFrame(relativeToFrame)"]
        GBTF --> RESULT{"frame returned?"}
        RESULT -->|"nil"| GLOBAL["Fallback: _G['TwintopResourceBarFrame_'..name]"]
        RESULT -->|"frame"| RETURN["Use returned frame"]
    end

    subgraph "🔍 GetBarTextFrame() — Class-Specific Resolution"
        STRIP["Strip underscores"] --> MATCH{"Match frame type"}
        
        MATCH -->|"'Resource' / 'ResourceBar'"| PRI["barGroups.primary:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'HealthBar'"| HEALTH["barGroups.health:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'ManaBar'"| MANA["barGroups.mana:GetNode(1):GetResourceFrame()"]
        MATCH -->|"'ComboPointN'"| CP["barGroups.secondary/defensives:GetNode(N):GetResourceFrame()"]
        MATCH -->|"Class-specific frames"| CUSTOM["e.g. 'StaggerBar' (Monk)<br/>'IgnorePain*', 'ShieldBlock*' (Warrior)"]
        MATCH -->|"No match"| NIL["Return nil, true, false"]
        
        PRI --> RET["Return (frame, isEnabled, isVisible)"]
        HEALTH --> RET
        MANA --> RET
        CP --> RET
        CUSTOM --> RET
    end
```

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
        
        STORETREE --> EVALUATE["Evaluate conditionals"]
        USETREE --> EVALUATE
        
        EVALUATE --> PROCESSED2["Processed text (conditionals resolved)"]
        
        PROCESSED2 --> TEXTCACHE{"barText cache?"}
        TEXTCACHE -->|"Miss"| PARSETEXT["Parse with AddToBarTextCache()"]
        PARSETEXT --> STORETEXT["Store in TRB.Data.cache.barText[text]"]
        TEXTCACHE -->|"Hit"| USETEXT["Use cached format"]
        
        STORETEXT --> CACHEENTRY
        USETEXT --> CACHEENTRY
        
        CACHEENTRY[("Cache Entry<br/>• cleanedText<br/>• stringFormat<br/>• variables[]")]
        
        CACHEENTRY --> FORMAT["string.format(stringFormat, ...)"]
    end
```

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
    participant GetBarTextFrame
    participant WoW API
    participant textFrames

    SwitchSpec->>CreateBarTextFrames: CreateBarTextFrames(classId, specId)
    
    loop For each barText entry
        CreateBarTextFrames->>GetBarTextFrame: GetBarTextFrame(relativeToFrame)
        GetBarTextFrame-->>CreateBarTextFrames: (frame, isEnabled, isVisible)
        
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
| `UpdateResourceBarText()` | Functions/BarText.lua | Main entry point, orchestrates full update |
| `RefreshLookupDataBase()` | Functions/BarText.lua | Populates base stats in lookup tables |
| `GetReturnText()` | Functions/BarText.lua | Processes conditionals and returns final text |
| `CreateBarTextTree()` | Functions/BarText.lua | Parses text into conditional tree structure |
| `ScanForLogicSymbols()` | Functions/BarText.lua | Tokenizes symbols for parsing |
| `RemoveInvalidVariablesFromBarText()` | Functions/BarText.lua | Evaluates conditionals, returns processed text |
| `AddToBarTextCache()` | Functions/BarText.lua | Tokenizes variables, creates format string |
| `GetFromBarTextCache()` | Functions/BarText.lua | Retrieves cached parse result |
| `GetFromBarTextTreeCache()` | Functions/BarText.lua | Retrieves cached tree structure |
| `IsValidVariableForSpec()` | ClassModules/*.lua | Validates variable for current spec |
| `IsValidVariableBase()` | Functions/BarText.lua | Validates common base variables |
| `GetBarTextFrame()` | ClassModules/*.lua | Resolves frame reference to actual Frame |
| `CreateBarTextFrames()` | Functions/BarText.lua | Creates text frame infrastructure |
| `GetCommonIcons()` | Functions/BarText.lua | Returns base icon entries shared by all specs |
| `GetCommonValues()` | Functions/BarText.lua | Returns base value entries shared by all specs |
| `FillBarTextVariables()` | ClassModules/Classes/*.lua | Populates specCacheEntry.barTextVariables |

## Data Store Summary

| Store | Location | Purpose |
| - | - | - |
| `TRB.Data.lookup` | Global | Formatted colored strings for display |
| `TRB.Data.lookupLogic` | Global | Raw numeric values for conditional evaluation |
| `TRB.Data.barTextVariablesRegistry` | Global | Maps compositeKey → `FillBarTextVariables()` function |
| `specCache[compositeKey].barTextVariables` | Per-spec | Valid variable definitions `{ icons = {}, values = {} }` |
| `TRB.Data.cache.barText` | Global | Cached parsed text with format strings |
| `TRB.Data.cache.barTextTree` | Global | Cached conditional tree structures |
| `TRB.Data.cache.symbols` | Global | Cached tokenized symbol positions |
| `TRB.Frames.textFrames` | Global | Array of text Frame objects |
| `settings.displayText.barText` | Spec settings | User-configured bar text entries |
