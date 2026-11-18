# Caching Systems

Every cache, memo, and "last written" record in Twintop's Resource Bar, what it saves, and what clears it. All of them live in `Core/` and work the same on every flavor (Live, Forever, Classic, and TBC); flavors only add their own data to the registries.

What the caches are for, from measurements on a live client: the 20 Hz tick is mostly Lua work in WoW's VM, API calls cost 0.1 to 0.3 µs, and one color curve evaluation (`UnitPowerPercent` with a curve) costs about 7 µs. Reading a widget property costs about as much as writing it, so a cache only pays off when it removes Lua work or calls, not when it swaps a write for a read.

## Cache Architecture Overview

```mermaid
flowchart TB
    subgraph TDC["TRB.Data.cache"]
        subgraph "📝 Bar Text Parsing"
            BT["barText[]<br/>format templates"]
            SYM["symbols{}<br/>token positions"]
            BTT["barTextTree{}<br/>conditional trees<br/>(node.compiledExpression)"]
        end
        subgraph "🎨 Widget Color Records"
            CB["colors.bar{}"]
            CBD["colors.border{}"]
            CBK["colors.backdrop{}"]
            CG["colors.gradient{}<br/>two-color fill gradients"]
        end
        subgraph "📊 Value Records"
            VB["values.bar{}<br/>node value inputs"]
            VT["values.threshold{}<br/>line and icon state"]
            VR["values.resource{}<br/>spell costs"]
            VCT["values.castTime{}<br/>spell cast times"]
            VFR["values.frame{}<br/>text frame state"]
            VRG["values.range{} · rangeInfo{}<br/>spell range"]
        end
        subgraph "🌈 Color Curves"
            SCC["stepColorCurves{}"]
            TCC["thresholdCurves{}"]
            CTC["customThresholdCurves{}"]
            IVCC["iconVertexColorCurves{}"]
            HC["healthCurves{}"]
        end
        TS["thresholdSpells[] · thresholdSpellsByKey{}<br/>thresholdStealthGated"]
    end

    subgraph "🧠 Module-Scoped Caches"
        BTX["BarText.lua: template hash, render plans,<br/>signature functions, entry states, anchor plans, display list, …"]
        COL["Color.lua: RGBA parses, fast curve tries,<br/>health curve records, curve metadata"]
        CM["CurveMemo.lua: per-tick curve results"]
        CDMC["CooldownManager.lua: index, per-time reads, quarantine"]
        SELF["OtherBars / TargetCastbar / Skyriding:<br/>per-tick visibility and alpha"]
        MISC["Castbar tick profiles, spell data; CustomBars;<br/>AudioCues; Item set counts; Profiles lists;<br/>spec bar group configs"]
    end

    subgraph "🔢 Version Counters and Dirty Flags"
        VER["Character: statsValuesVersion,<br/>healthValuesVersion, petValuesVersion"]
        NODE["BarNode: valueEpoch, fillWrites,<br/>borderWrites, appearanceVersion"]
        VIS["BarVisibility: dirtyToken, curveDirty,<br/>curveReplay"]
        LD["TRB.Data.lookupDirty · activeVariables ·<br/>barTextVisibilityRefreshNeeded · prevLookupState"]
    end

    subgraph "💾 Per-Spec State"
        SC["TRB.Data.specCache[compositeKey]"]
    end

    subgraph "🗂 Registries (Load Time)"
        REG["specRegistry · specRegistryByIds ·<br/>barTextVariablesRegistry · BarTypeRegistry · …"]
    end
```

---

## 1. TRB.Data.cache

Created in `Core/Init.lua`; the color curve tables are added by `Core/Functions/Color.lua` and `Core/Classes/BarVisibility.lua` as they load.

### 1.1 Bar Text Parsing

These three are keyed by text and cleared together by `Character:ResetCaches()`. The render engine's own caches are in [section 3.1](#31-bar-text-corefunctionsbartextlua).

| Cache | Key | Stores | Built by |
| - | - | - | - |
| `cache.symbols` | Raw text | `{ all = { { symbol, position, index, level, parenthesisLevel }, … } }` | `GetFromSymbolsCache` → `ScanForLogicSymbols` |
| `cache.barTextTree` | Raw text | `{ symbols, barText = { "text" or logic block } }`; a logic block holds `logic`, `logicVariables`, `trueResult`, optional `falseResult`, and gains `compiledExpression` on first evaluation | `GetFromBarTextTreeCache` → `CreateBarTextTree` |
| `cache.barText` | Array (indexed by the module hash `barTextCacheHash`) | `{ cleanedText, stringFormat, variables }` | `AddToBarTextCache`, through `GetFromBarTextCache` |

```mermaid
flowchart LR
    INPUT["Raw bar text"] --> CHECK1{"symbols?"}
    CHECK1 -->|"Miss"| SCAN["ScanForLogicSymbols()"]
    SCAN --> STORE1["cache.symbols"]
    CHECK1 -->|"Hit"| SYMBOLS["Cached symbols"]
    STORE1 --> SYMBOLS
    SYMBOLS --> CHECK2{"barTextTree?"}
    CHECK2 -->|"Miss"| PARSE["CreateBarTextTree()"]
    PARSE --> STORE2["cache.barTextTree"]
    CHECK2 -->|"Hit"| TREE["Cached tree"]
    STORE2 --> TREE
    TREE --> EVAL["Evaluate conditions<br/>(node.compiledExpression)"]
    EVAL --> CHECK3{"barTextCacheHash?"}
    CHECK3 -->|"Miss"| ADD["AddToBarTextCache()"]
    ADD --> STORE3["cache.barText + hash"]
    CHECK3 -->|"Hit"| FORMAT["Cached template"]
    STORE3 --> FORMAT
```

`node.compiledExpression` is `{ fn, varCount, varInfos = { { variable, useLookupLogic } }, args }` or `{ invalid = true }`, built once by `CompileConditionalExpression`. `args` is reused on every evaluation. It goes away with its tree.

### 1.2 Widget Color Records

Each record is the last color written to one widget, so the setter can return early. A record is only valid while every write to that widget goes through its setter; code that writes the widget directly clears the record.

| Cache | Key | Stores | Setters |
| - | - | - | - |
| `colors.bar` | A node's `resourceKey` or a frame key | `{ r, g, b, a, source }` (`source` is the hex string last parsed) | `Color:SetStatusBarColor`, `SetStatusBarColorFromRGBAString` |
| `colors.border` | `borderKey` | `{ r, g, b, a, source }` | `Color:SetBackdropBorderColor`, `SetBackdropBorderColorFromRGBAString` |
| `colors.backdrop` | `backgroundKey` | `{ r, g, b, a, source }` | `Color:SetBackdropColor` |
| `colors.gradient` | A node's `gradientKey` or a frame key | `{ color1, color2, direction }` of a two-color fill gradient | `BarNode:SetColorGradient`, `Color:ApplyFillColorToStatusBar` |

- A secret color is never recorded: the setter writes it and drops the record.
- A write that leaves no record (a color curve, a gradient, a texture swap) clears the flat record and bumps the node's `fillWrites` or `borderWrites` instead (see [section 4](#4-version-counters-and-write-records)).
- Cleared by `ResetColorCaches()`. Some options paths (color pickers, Custom Bar colors, Druid form options) also replace a table outright.

### 1.3 Value Records

| Cache | Key | Stores | Written by | Cleared by |
| - | - | - | - | - |
| `values.bar` | Node cache key | `{ value, maxResource, epoch }`: the plain inputs last passed and the node's `valueEpoch` then | `Bar:SetBarNodeValue` (skips when all three match); secrets clear the record | `ResetCaches()`; `SetBarNodeTimerDuration` drops its key |
| `values.threshold` | Threshold frame key | Last position inputs (value, max, size, fill direction) and icon state (`icon`, `texture`, `iconShown`, cooldown) | `Threshold.lua` reposition and icon helpers | `ResetCaches()`; `Threshold:RedrawThresholdLines()` replaces it; a custom line moving to another node drops its key |
| `values.resource` | `SpellBase` cache key (ranked id) | A spell's primary resource cost, `0` when free, `false` when the API had no matching cost | `SpellBase:GetPrimaryResourceCost` | `ResetCaches()`; every player `UNIT_AURA`; a cast's cost refresh drops its key |
| `values.castTime` | Spell id | Cast time in seconds | `SpellBase:GetCastTime` | Every player `UNIT_AURA` (haste and procs change cast times) |
| `values.frame` | `"textFrames" .. i` | `written` (the entry's text is on screen) and `level` (the strata last applied) | `BarText:UpdateResourceBarText` | Replaced on a Druid form change and by the Druid form options |
| `values.range` | Ranked spell id | `true`, `false`, or `constants.rangeInvalid` (no check possible, counts as out of range) | `SpellBase:UpdateIsSpellInRange`, `SPELL_RANGE_CHECK_UPDATE` | `Character:InvalidateSpellRanges()` on a target change; `DisableSpellRangeCheckUpdate()` |
| `values.rangeInfo` | Ranked spell id | `{ hasRange, harmful }`, static spell data | `GetRangeInfo` in `Spell.lua` | `DisableSpellRangeCheckUpdate()`; a spellbook change (`RefreshSpellRangeChecksForSpellbook`) |

`SpellBase` also keeps per-spell fields in front of these: `GetPrimaryResourceCost` and `GetCastTime` reuse their last answer for 0.05 s, and `IsUsable` reuses `C_Spell.IsSpellUsable` for up to 1 s unless `SPELL_UPDATE_USABLE` bumped the shared generation (`SpellBase.InvalidateSpellUsable()`).

### 1.4 Threshold Spells

| Field | Purpose | Built by |
| - | - | - |
| `thresholdSpells` | The spec's threshold lines that are valid and talented (PvP lines stay listed while inactive) | `Character:GetThresholdSpells(spells, talents)`, called from `ResetCaches()` |
| `thresholdSpellsByKey` | `settingKey` → line, for lines that count as learned (PvP active, and known on flavors with `thresholdsRequireKnown`) | `Character:RefreshThresholdSpellsLearned()` on a list, PvP, or spellbook change |
| `thresholdStealthGated` | Whether any line depends on stealth, so the threshold pass skips the stealth check otherwise | `GetThresholdSpells` |

`RefreshThresholdSpellsLearned` also resyncs `ThresholdCooldowns`, and `GetThresholdSpells` rebuilds the threshold audio list and icon priorities.

### 1.5 Color Curves

Color curves (`C_CurveUtil`) are what let the game color a bar from a secret value, so the addon builds each distinct curve once and keeps it.

| Cache | Holds | Built by |
| - | - | - |
| `stepColorCurves` | Two-color step curves: named step curves, resource threshold (overcap) curves, End Cap companion curves, and visibility threshold curves | `Color:GetStepColorCurve`, `BuildResourceThresholdCurve`, `EvaluateEndCapCurve`; `BarVisibility` |
| `thresholdCurves` | Threshold line curves: multicast and split-cost lines, and remaining-time curves | `Color:BuildThresholdCurve`, `BuildRemainingTimeCurve` |
| `customThresholdCurves` | Custom threshold line curves | `Color:BuildThresholdValueCurve` |
| `iconVertexColorCurves` | Threshold icon desaturation curves | `Color:BuildIconVertexColorCurve` |
| `healthCurves` | Player and pet health color curves (Low, Medium, High, or class color) | `Color:GetHealthColorCurve` |

- Keys contain every input, so an entry never goes stale. `ResetColorCaches()` clears them only to bound memory; a curve in use is rebuilt on its next request.
- Each string-keyed cache also holds a raw-input trie (`Color:GetFastCurve` / `SetFastCurve`, and a separate trie for resource curves) so a hit builds no string key. The trie lives inside the cache table, so clearing the cache clears it.
- `healthCurves` is set to `nil` rather than wiped; each health colors table also keeps a weak record of the curve it last got, which only counts while it points at the current `healthCurves`.

---

## 2. TRB.Data.specCache

Per-specialization state, keyed by composite key (`"priest_shadow"`, or `"priest_general"` on Forever, Classic, and TBC). Each entry is a `TRB.Classes.SpecCache` (`Core/Classes/SpecCache.lua`):

| Field | Contents |
| - | - |
| `settings` | The composed settings: spec pieces, Global Options pieces for sections that use Use Global, Global Bar Text merged ahead of the spec's |
| `spellsData` | The spec's spell set (`spells`, `spellsById`) |
| `snapshotData` | Live state: buffs, cooldowns, casting, attributes, formatted strings |
| `talents` | Talent ranks, read through `TRB.Flavor.ReadTalentRanks` |
| `barTextVariables` | `{ icons, values }` |
| `character` | The spec's character table, swapped into `TRB.Data.character` |
| `Global_TwintopResourceBar` | Values exported for other addons |

### Population

- **The player's class:** its runtime module creates an entry for each of its specs at load (a hand-written `specCache` table on Live, `Templates/Runtime.lua` `Install` on the other flavors).
- **Any other spec:** `Character:EnsureSpecCache(compositeKey)` creates it on demand for the options: `EnsureSpecSettings(className)` loads defaults if needed, `SpecCache:New()`, `FillSpecializationCacheSettings`, then `barTextVariablesRegistry[compositeKey](entry)`.
- **Switching:** `Character:LoadFromSpecializationCache(entry)` points `TRB.Data.character`, `spellsData`, `talents`, `barTextVariables`, and `snapshotData` at the entry, bumps the stats, health, and pet versions, and calls `ResetCaches()`.

### Settings Composition

`Character:FillSpecializationCacheSettings(className, specName)` rebuilds `settings` whenever an option changes what a spec draws. Entries persist until `/reload`.

---

## 3. Module-Scoped Caches

Local tables inside a file, cleared by that file's helpers.

### 3.1 Bar Text (`Core/Functions/BarText.lua`)

See [Bar Text Processing System](Bar-Text-Processing-System) for how these fit the pipeline.

| Cache | Key | Stores | Cleared by |
| - | - | - | - |
| `barTextCacheHash` | Text after conditions | Its `cache.barText` entry | `ClearBarTextCacheHash()` |
| `barTextSignatureFns` | Raw text | Compiled branch-signature function, `0` (no conditions), or `false` (interpreted) | `ClearBarTextCacheHash()` |
| `barTextRenderPlans` | Raw text, then signature | The `cache.barText` template for that branch combination | `ClearBarTextCacheHash()` |
| `barTextEntryStates` | Entry index | Last plan, color, argument values, secret flags, engine failure count | `ClearBarTextCacheHash()`, `CreateBarTextFrames()` |
| `anchorPlans` | Anchor name | How the name resolves (screen, self-driven bar, recharge, totem slot, container, bar group, class), and a self-driven bar's fade check | Never; a plan reads live bars every time |
| `displayAnchors`, `displayConstrained` (the display list) | Anchor, then entry | The enabled entries grouped by anchor, each with its frame cache and resolved text; the entries with a width limit | Rebuilt on the next pass after `BuildActiveVariableSet()`, `CreateBarTextFrames()`, or `RepositionBarTextEntry()`, or when the drawn list, its length, or `values.frame` is a different table |
| `normalizedAnchorKeys`, `anchorKeyMatches` | Anchor name, pattern | Underscore-free name; pattern captures | Never |
| `containerAnchorValid` | Class, spec, bar group | Whether that container anchor exists (spec configs are code data) | Never |
| `boundTexts` | Custom Bar key, then text | Text with `$ability*` rewritten to the bar's own variables | `SetBoundBarVariables()` |
| `colorCodes` | Color string | `"\|c" .. color` | `ClearColorCodes()`, from `ResetColorCaches()` |
| `precisionFormatCache`, `minutesFormatCache`, `zeroTimerTexts` | Precision | `"%.Nf"`, `m:ss` formats, the zero time | Never (keyed by input) |
| `timerFormatter` | Timer Precision settings | The engine's numeric rule formatter for duration objects | Rebuilt when the settings change |
| `anchorsShown` | Anchor name | Whether `Show` found the anchor enabled and visible | Every `Show` call |

Records of what was last written into the lookup tables, so an idle refresh writes nothing:

| Record | Skips |
| - | - |
| `TRB.Data.prevLookupState` (`LookupChanged`) | Reformatting a value whose raw value and color didn't change; a secret always counts as changed. Cleared by `InvalidateLookupMemoization()` |
| `baseWritten` | Copying stats and health until `statsValuesVersion` / `healthValuesVersion` move, or the lookup tables are replaced |
| `petWrittenVersion`, `totemWrittenVersions`, `skyridingWritten` | Pet, totem, and Skyriding text until their values change |
| Idle latches (`wasActive` per cast bar; target, timer bar, pet, totem, Skyriding) | Rewriting a refresher's blank idle values; re-armed when `lookupLogic` is replaced or the active variables are rebuilt |
| `written` per cast bar | Rewriting the cast bar values that hold through a cast (length, pushback, latency, spell, and interruptibility); the remaining time is written every pass. Cleared with the idle latches |

### 3.2 Color (`Core/Functions/Color.lua`)

| Cache | Stores | Cleared by |
| - | - | - |
| `rgbaCacheNormalized`, `rgbaCacheRaw` | `GetRGBAFromString` results by 8-digit hex string, one table per normalize flag; a malformed string returns a fallback uncached | `ClearRGBACache()`, from `ResetColorCaches()` |
| `healthCurveRecords` (weak) | Per health colors table, the curve last returned and its inputs | Retired when `healthCurves` is replaced |
| `curveThresholdMeta` (weak) | Per curve object, its base color and step points, so an End Cap can derive a companion curve | Garbage collection |
| `playerClassColorHex` | The player's class color | Never |

### 3.3 Per-Tick Memos

| Cache | Stores | Valid until |
| - | - | - |
| `CurveMemo.lua` `powerResults`, `healthResults` | `UnitPowerPercent` / `UnitHealthPercent` curve results for the player and pet, by power type, unmodified flag, and curve | The next power or health event for that unit; only active inside the tick (`CurveMemo:SetActive`) |
| `SpellBase` tick time | `GetTime()` for the whole tick | The end of the tick |
| `CooldownManager.lua` `caches` | Each signal's read per spell (`ok`, `value`, `secret`), stamped with `GetTime()` | A new `GetTime()`, so at most one read per spell per frame |

### 3.4 Cooldown Manager (`Core/Functions/CooldownManager.lua`)

| Cache | Stores | Cleared by |
| - | - | - |
| Viewer index | Spell → Blizzard viewer item frame | Rebuilt when marked dirty (`MarkIndexDirty`, `CooldownViewerSettings.OnDataChanged`, `COOLDOWN_VIEWER_*` events) or a viewer's shown state changes |
| `viewerShown`, `viewerLastShown` | Polled viewer visibility, and when each was last seen shown (for the grace period) | Polled; `viewerLastShown` survives rebuilds |
| `quarantined` | Item frames whose read threw, skipped from then on | `CDM:ResetCaches()`, from `Character:ResetCaches()` (item frames are pooled and reused for other spells) |

### 3.5 Self-Driven Bars

The cast bars, timer bars, and Skyriding bars run their own OnUpdate. Settings are resolved on their 20 Hz throttle tick and reused by the frames in between:

| File | Caches |
| - | - |
| `OtherBars.lua` | `cachedVisibility`, `cachedIdleAlpha`, `cachedBarSettings` per bar |
| `TargetCastbar.lua` | `cachedVisibility`, `cachedActiveAlpha`, `cachedIdleAlpha` per bar; `colorCache` (color objects by hex); `shieldOpaqueCache`. `ClearColorCache()` runs from `ResetColorCaches()` |
| `Skyriding.lua` | `cachedVisibility` per bar |
| `Castbar.lua` | `tickProfilesCache`, `tickModifiersCache` per spec (code data); `previousChargedPoints` |
| `Classes/Castbar.lua` | `spellCache`: spell id → cast bar spell data, shared by the player and pet models |

### 3.6 Other Data Caches

| Cache | File | Stores | Cleared by |
| - | - | - | - |
| `specBarGroupConfigs` | `Character.lua` | Each spec's `BarGroupsFactory:GetSpecConfiguration()` | Never (code data) |
| `formatted.additionalPower[token]` | `snapshotData` | Pre-formatted values of another power (e.g. Shadow's mana) | Marked `dirty` by its power event; all marked by `InvalidateAdditionalPowerValues()` on registration |
| Health dirty pieces | `Character.lua` | Which of health, absorb, incoming heal, and heal absorb changed | Read back by `FlushHealthValues()` before anything renders them |
| `runtime`, `runtimeByKey`, `knownMax` | `CustomBars.lua` | The live spec's Custom Bars; a count bar's last plain maximum | Rebuilt with the bar list |
| `counterCache`, `buffCueCache` (weak) | `AudioCues.lua` | Sorted counter cues and enabled Buff Alerts per settings table | Dropped with the settings table; `InvalidateCache` |
| `setPieceCounts` | `Item.lua` | Equipped pieces per registered set | Recomputed on a gear change |
| `lastKnownDimensions` | `EditMode.lua` | Size of each frame a bar anchors to, for change detection | Updated on size change |
| `Profiles.listCache` | `Profiles.lua` | Profile names per spec and for Global Options | `Profiles:InvalidateCache()` on save, delete, rename, import, and export |
| Media lists | `OptionsUiMedia.lua`, `OptionsUiTextureDropdowns.lua` | LibSharedMedia lists for the dropdowns | `RefreshCaches()` when new media registers |

---

## 4. Version Counters and Write Records

Values that can be secret can't be compared, so instead of remembering the value, the code counts writes and compares the count.

| Counter | Bumped by | Read by |
| - | - | - |
| `Character.statsValuesVersion` | Each stat read; `RecomputeFormattedValues()`; a spec cache load | Bar text, to copy stats only after a read |
| `Character.healthValuesVersion` | Each health read; `RecomputeFormattedValues()`; a spec cache load | Bar text, health fills and overlays |
| `Character.petValuesVersion` | Each pet read; a spec cache load | Pet bar text and fills |
| `BarNode.valueEpoch` | Every write to the node's value, range, timer, or texture | `values.bar` records, `appliedValueEpoch` |
| `BarNode.fillWrites`, `borderWrites` | Fill or border writes that leave no color record (curves, gradients, textures, border size) | Node color skips |
| `BarNode.appearanceVersion` | Writes to the fill texture, direction, flat color, gradient, or border width | Appearance skips |
| `BarNode.appliedValuesVersion`, `appliedValueEpoch`, `appliedFillWrites` | Set right after a health or pet fill draw | Skipping a redraw when nothing changed |
| `BarNode.rangeMax` | `SetMinMax` with a plain max (`nil` when secret) | `SetBarNodeValue`, instead of reading `GetMinMaxValues` |
| `BarGroup.hideVersion` | Every write that can hide the group or a node, or change its alpha | `healedHideVersion`: a self-driven bar re-asserts its own display only after another writer touched it |

Smaller per-widget records do the same for single setters: a node's last icon texture and icon colors, its End Cap inputs (`_ec*`), threshold line frames (`trbShown`, `trbCurveLevel`, `trbCurveIconLevel`, `trbDesaturated`), icon cooldowns (`trbStart`, `trbDuration`), and an icon's `borderColorCache`. Each only holds while every write goes through its helper.

---

## 5. Dirty Flags

Not caches, but they decide when cached results get recomputed.

| Flag | Set by | Consumed by |
| - | - | - |
| `TRB.Data.lookupDirty` | `MarkLookupDirty()`, `InvalidateLookupMemoization()`, combat start and end, target changes, usable changes, range changes, many class events | `UpdateResourceBarText`, to refresh past its early-out |
| `TRB.Data.activeVariables` (`nil` = rebuild) | `ResetCaches()`, Custom Bar registration, bar text edits, a Druid form showing another spec's Custom Bars | `BuildActiveVariableSet` on the next refresh |
| `TRB.Data.barTextVisibilityRefreshNeeded` | `BarText:Show` when a text frame goes from hidden to shown | One forced refresh |
| `BarVisibility.dirtyToken` | `BarVisibility:MarkDirty()` from events that can change visibility | `ProcessBars` re-evaluates conditions only when it moved; the pooled visibility context is refilled only then |
| `BarVisibility.curveDirty` + `curveReplay` | A resource or health change while a bar has a visibility threshold curve | `NeedsFullPass`: re-applies the recorded curve alphas instead of a full pass when nothing else changed |
| `attributes[bucket .. "Refresh"]` | A stat event (`TRB.Data.statEventBuckets`) for that stat bucket | `RefreshLookupDataBase` reads that bucket's stats again |
| `CooldownManager` `indexDirty` | Cooldown Manager data changes, `ResetCaches()` | The next read rebuilds the index |

`attributes.cacheRefresh` is still set by stat reads and the precision options, but nothing reads it any more.

---

## 6. Cache Invalidation Summary

```mermaid
flowchart TB
    subgraph "Events"
        SS["Spec switch, talent change,<br/>loading screen"]
        BTE["Bar text edit"]
        APP["Appearance or color edit"]
        AUR["Player UNIT_AURA"]
        TGT["Target change"]
        RNG["Range checks off / spellbook change"]
        PWR["Power or health event"]
        FORM["Druid form change"]
        PRO["Profile change"]
    end

    subgraph "Caches"
        ALL["ResetCaches()<br/>bar text parsing, values.bar /<br/>resource / threshold, CDM reads,<br/>thresholdSpells, activeVariables"]
        COLR["ResetColorCaches()<br/>color records, color curves,<br/>RGBA parses, color codes"]
        BTH["ClearBarTextCacheHash()<br/>templates, plans, signatures,<br/>entry states"]
        CT["values.resource, values.castTime"]
        RG["values.range"]
        RI["values.range, values.rangeInfo"]
        CMEM["CurveMemo results, health pieces,<br/>additional power entries"]
        FR["values.frame, bar text frames"]
        PL["Profiles.listCache"]
    end

    SS --> ALL
    ALL --> COLR
    ALL --> BTH
    BTE --> ALL
    APP --> COLR
    AUR --> CT
    TGT --> RG
    RNG --> RI
    PWR --> CMEM
    FORM --> FR
    PRO --> PL
```

| Event | Cleared |
| - | - |
| Spec switch, talent change, loading screen | Everything in `ResetCaches()` (via `LoadFromSpecializationCache`) |
| Bar text edit | `ResetCaches()` or `ClearBarTextCacheHash()` plus `activeVariables`, then `CreateBarTextFrames()` (entry states, display list) |
| Appearance, texture, or color edit | `ResetColorCaches()`; layout passes also replace `values.threshold` |
| Player `UNIT_AURA` | `values.resource`, `values.castTime`; `lookupDirty` |
| Target change | `values.range` (`InvalidateSpellRanges`) |
| Range checks turned off | `values.range`, `values.rangeInfo` |
| Spellbook change | `values.rangeInfo`, then range checks re-registered |
| `SPELL_UPDATE_USABLE` | `SpellBase` usable generation |
| Power or health event | That unit's `CurveMemo` results; health pieces marked dirty; additional power entry marked dirty |
| Druid form change | `values.frame`, bar text frames rebuilt (and with them the display list), lookup memo |
| Cooldown Manager data change | CDM index |
| Gear change | `Item` set piece counts |
| Profile save, delete, rename, import, or export | `Profiles.listCache` |
| Custom Bar list change | Custom Bar runtime, bound bar variables, `ClearBarTextCacheHash()`, `activeVariables` |

---

## 7. ResetCaches() and ResetColorCaches()

Both are in `Core/Functions/Character.lua`.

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
	TRB.Functions.CooldownManager:ResetCaches()
	TRB.Functions.CooldownManager:MarkIndexDirty()
	TRB.Functions.Character:ResetColorCaches()
	TRB.Functions.Character:GetThresholdSpells(TRB.Data.spellsData.spells, TRB.Data.talents)
end

function TRB.Functions.Character:ResetColorCaches()
	wipe(TRB.Data.cache.colors.border)
	wipe(TRB.Data.cache.colors.bar)
	wipe(TRB.Data.cache.colors.backdrop)
	wipe(TRB.Data.cache.colors.gradient)
	TRB.Data.cache.healthCurves = nil
	TRB.Functions.Color:ClearRGBACache()
	wipe(TRB.Data.cache.stepColorCurves)
	wipe(TRB.Data.cache.thresholdCurves)
	wipe(TRB.Data.cache.customThresholdCurves) -- when present
	wipe(TRB.Data.cache.iconVertexColorCurves) -- when present
	TRB.Functions.TargetCastbar:ClearColorCache()
	TRB.Functions.BarText:ClearColorCodes()
end
```

**Callers of `ResetCaches()`:** `LoadFromSpecializationCache` (every spec switch and loading screen), each class runtime's deferred step after `SwitchSpec`, the options' layout, texture, and visibility handlers, Use Global toggles and copies, and a few class paths (Druid forms, the Holy Words bar).

**Callers of `ResetColorCaches()` alone:** `Bar:ApplyBarGroupsLayout` and the color options (the Druid form options most of all).

**Not cleared by `ResetCaches()`**, each with its own path:

- `values.castTime`: player `UNIT_AURA`.
- `values.frame`: Druid form changes and the Druid form options.
- `values.range`, `values.rangeInfo`: target changes and range check registration.
- `thresholdSpellsByKey`: rebuilt by `GetThresholdSpells`, PvP, and spellbook changes.
- `TRB.Data.prevLookupState`: `InvalidateLookupMemoization()`.
- Module caches keyed by every input (anchor plans, format strings, spec bar group configs, cast bar tick profiles): never stale, kept until `/reload`.
- `Profiles.listCache`: `Profiles:InvalidateCache()`.

---

## 8. Registries (Load Time)

Built once at load from flavor data and never invalidated. See [Addon Architecture Diagram](Addon-Architecture-Diagram#registries) for details.

| Registry | Key → value |
| - | - |
| `TRB.Data.specRegistry` | `compositeKey` → spec entry (`classId`, `specId`, `specGlobalId`, names, `resources`, `descriptor`) |
| `TRB.Data.specRegistryByIds` | `[classId][specId]` → the same entry |
| `TRB.Data.classRegistry*`, `specRegistryOrder` | Classes and specs in manifest order |
| `TRB.Data.barTextVariablesRegistry` | `compositeKey` → `FillBarTextVariables(specCacheEntry)` |
| `TRB.Classes.BarTypeRegistry` | Bar key → `BarTypeDefinition`; Custom Bars are synced in and out at runtime |
| `TRB.Data.audioCueRegistry`, `castbarTickProfilesRegistry`, `castbarTickModifiersRegistry`, `itemSetRegistry` | Flavor-registered cues, cast bar ticks, and class sets |

Helpers in `Core/Functions/Character.lua`: `GetCompositeKey(className, specName)`, `GetCompositeKeyFromIds(classId, specId)`, `ParseCompositeKey(compositeKey)`, `GetSpecRegistryEntry(compositeKey)`.

---

## 9. Performance Considerations

| Cache type | Saves |
| - | - |
| Bar text parsing and render plans | All string parsing and building on a steady tick; a refresh with no changed value formats nothing |
| Lookup memo and written records | Reformatting values that didn't change, and copying idle values |
| Color curves | Building curve objects; `CurveMemo` saves repeat evaluations, the one expensive call |
| Widget color and value records | Lua work in the setters; little GPU work, since reads cost about what writes do |
| Spell costs, cast times, usability, range | API calls, re-checked on the events that change them |
| Visibility dirty token and curve replay | Re-evaluating every visibility condition each tick |
| Self-driven bar caches | Resolving settings every frame between 20 Hz ticks |

```mermaid
sequenceDiagram
    participant Update as UpdateResourceBar()
    participant Record as cache.colors / values
    participant Frame as WoW widget

    Update->>Record: Same plain inputs as last write?
    alt Unchanged (and no other writer since)
        Record-->>Update: Skip
    else Changed, secret, or record cleared
        Update->>Frame: Write
        Update->>Record: Store plain inputs (nothing for a secret)
    end
```

Memory: the bar text and curve caches grow with each distinct text and color combination until a reset or `/reload`; the widget records are bounded by the number of frames.
