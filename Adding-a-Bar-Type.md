# Adding a Bar Type

How to add a bar to Twintop's Resource Bar (TRB): choosing what kind of bar it is, registering it, building its bar group, feeding it at runtime, and wiring its bar text, options, defaults, export, strings, visibility, Color Indicator targets, and harness driver. It covers Live's hand-written class modules (folder `Flavors/Mainline`) and the class templates Forever, Classic, and TBC share, then walks through two real commits and ends with a checklist. This page is for contributors. Read the [Addon Architecture Diagram](Addon-Architecture-Diagram) first: this page links its sections instead of repeating them. The general rules are on [Coding Conventions](Coding-Conventions), and the checks to run are on [Developer Tooling](Developer-Tooling).

- [Choose the Shape](#choose-the-shape)
- [Bar Type Definitions](#bar-type-definitions)
- [Bar Groups](#bar-groups)
- [Runtime on Live](#runtime-on-live)
- [Bar Text Variables and Anchors](#bar-text-variables-and-anchors)
- [The Options Panel](#the-options-panel)
- [Defaults and Migrations](#defaults-and-migrations)
- [Export and Import](#export-and-import)
- [Localization](#localization)
- [Visibility](#visibility)
- [Color Indicator Targets](#color-indicator-targets)
- [Harness Driver](#harness-driver)
- [Live and the Template Flavors](#live-and-the-template-flavors)
- [Node Ordering](#node-ordering)
- [Self-Driven Shared Bars](#self-driven-shared-bars)
- [Worked Examples](#worked-examples)
- [Checklist](#checklist)

## Choose the Shape

Ask first whether the bar needs code at all.

| Shape | Pick it when | Settings it owns | Examples |
| - | - | - | - |
| A Custom Bar | The bar shows a duration, stacks, a cooldown, charges, or a recharge of something the spec already tracks, or of an ability by spell ID, a Cooldown Manager entry, or an aura. Players add it themselves in the spec's Custom Bars section. | `customBars.bars[guid]`, registered as `custom_<id>` | Any |
| The spec's secondary bar | One node per point, charge, or stack of the spec's second resource, laid out with the main bar, and the spec has no secondary yet. | `comboPoints`, `colors.comboPoints` (or a class bar type's colors), `displayBar.secondary`, `textures.comboPoints*` | Runes, Chi, and Fury's Whirlwind charges on Live; Arcane Blast and Elemental Shield on the template flavors |
| A class bar type | The bar needs its own position, size, visibility, colors, textures, and tab, or the spec's secondary is taken. | `bars.<key>`, `colors.bars.<key>`, `displayBar.<visibilityKey>`, `textures.<key>*` | Enrage, Stagger, Brews, and Bone Shield on Live; Eclipse on Forever's Druid |
| A self-driven shared bar | A Core bar for every spec, or for each spec of a class that claims it, that draws itself from a timeline outside the tick. | As a class bar type, injected into every spec | Cast bars, the GCD bar, mirror timers, swing timers, Five Second Rule, Skyriding |

A Snapshot is often the only code a request needs. Every snapshot whose spell sets `duration`, `maxStacks`, `hasCharges`, or `hasCooldown` is offered under Tracked by This Specialization in the Add Bar menu (`snapshotProvider.GetSources` in `Core/Functions/CustomBars.lua`). See [Custom Bars](Custom-Bars).

Something drawn on the main bar itself, such as the resource a cast will gain, is an overlay on the primary node, not a bar ([Overlays and End Caps](Addon-Architecture-Diagram#overlays-and-end-caps)).

Core also registers two generic slots: `mana`, for a spec that tracks mana beside another main resource, and `utility`, a three-node discrete bar. Live's Priest shows Angelic Feather on `utility` by setting the shared definition's `displayName`, `nodeColors`, and `defaultColorsFunc` in `PriestClasses.lua`. The definition is shared, so that rename applies wherever `utility` appears.

The rest of this page is mostly about class bar types and the secondary bar. Self-driven bars have [their own section](#self-driven-shared-bars).

## Bar Type Definitions

A `BarTypeDefinition` (in `Core/Classes/Bar.lua`) describes one kind of bar: its nodes, how they range, its colors and options, and its defaults. `BarTypeRegistry` is the singleton that holds them by key. See [Bar Infrastructure](Addon-Architecture-Diagram#bar-infrastructure-oop) and [Registries](Addon-Architecture-Diagram#registries).

### Where a Definition Lives

| Bars | Registered in |
| - | - |
| A class's bars | `Flavors/<Flavor>/ClassModules/BarTypes/<Class>BarTypes.lua`. Live has one for Death Knight, Druid, Evoker, Hunter, Mage, Monk, Priest, Shaman, and Warrior; Forever, Classic, and TBC each have `DruidBarTypes.lua`. |
| Core's shared bars | `BarTypeRegistry:RegisterBuiltInTypes` in `Core/Classes/Bar.lua`, run from `Core/Init.lua`. Core never registers a class's bar. |
| Custom Bars | `CustomBars:SyncRegistry` in `Core/Functions/CustomBars.lua` |

A BarTypes file is listed in the flavor's `Runtime.xml` ahead of `Migrations.lua` and the class runtime modules. It loads after Core's Stage 2, so it can define its default factories on `TRB.Functions.Settings`, and before the options modules that call them ([Load Order](Addon-Architecture-Diagram#load-order)). A class without one gets a new file and a `Runtime.xml` line. The factories live there, not in `Core/Functions/Settings.lua`, because Core never names a bar ([Core and Flavors](Coding-Conventions#core-and-flavors)).

The Enrage bar's file, [WarriorBarTypes.lua](https://github.com/Twintop/TwintopInsanityBar/blob/main/Flavors/Mainline/ClassModules/BarTypes/WarriorBarTypes.lua), shows the whole shape:

```lua
---Gets default Enrage bar dimensions
---@param classic boolean?
---@return TRB.Classes.Settings.SecondaryBar
function TRB.Functions.Settings:DefaultEnrageBarDimensions(classic)
	local dims = self:DefaultCustomBarDimensions(classic)
	dims.anchor.barKey = "secondary"
	return dims
end

---Gets default Enrage bar colors (light orange bar, dark orange border)
---@return table
function TRB.Functions.Settings:DefaultEnrageBarColors()
	return self:DefaultCustomBarColors("FFFFCC55", "FFAA7711", "66000000")
end

do
	local registry = TRB.Classes.BarTypeRegistry:GetInstance()

	registry:Register(TRB.Classes.BarTypeDefinition:New({
		key = "enrage",
		displayName = L["ResourceWarriorEnrage"],
		isMultiNode = false,
		maxNodes = 1,
		hasSameColor = false,
		minMaxMode = "custom",
		hasSpacing = false,
		hasThresholds = false,
		hasCustomThresholds = false,
		colorCurveType = nil,
		visibilityKey = "enrage",
		cdm = TRB.Data.constants.cdmDependency.REQUIRED,
		defaultDimensionsFunc = function(classic)
			return TRB.Functions.Settings:DefaultEnrageBarDimensions(classic)
		end,
		defaultColorsFunc = function()
			return TRB.Functions.Settings:DefaultEnrageBarColors()
		end,
		defaultTexturesFunc = function()
			return TRB.Functions.Settings:DefaultCustomBarTextures()
		end
	}))
end
```

### Keys

The key names every piece of the bar's settings:

| Settings path | Holds |
| - | - |
| `bars.<key>` | Width, height, border, spacing, fill and growth direction, and the anchor |
| `colors.bars.<key>` | Bar, border, background, End Cap, per-node colors, node order, and threshold colors |
| `displayBar.<visibilityKey>` | Visibility; `visibilityKey` defaults to the key |
| `textures.<key>Bar`, `<key>Border`, `<key>Background`, each with a `Name` twin | Textures (`GetTextures` and `SetTextures`) |
| `barGroups.<key>` | The bar group layout and appearance look up |

`Register` stores definitions by key in one table per flavor, and every class's BarTypes file loads whichever class the player is. A key must be unique across the flavor's classes and Core's built-ins. `primary`, `secondary`, and `health` are bar groups, not registry types, and the `custom_` prefix belongs to Custom Bars.

### Fields

| Field | Set it when |
| - | - |
| `displayName` | Always. A resolved `L["..."]` string, shown on tabs, lists, and targets. |
| `isMultiNode`, `maxNodes`, `hasSpacing` | The bar has more than one node. `maxNodes` is the most it can ever show. |
| `minMaxMode` | `"discrete"` (the default: each node 0 to 1), `"stepped"` (node i spans i-1 to i, and every node gets the same raw, possibly secret, count), `"percentage"`, `"mana"`, `"health"`, or `"custom"` (the class sets each node's range). See [Stepped Multi-Node Bars](Addon-Architecture-Diagram#stepped-multi-node-bars). |
| `colorCurveType`, `thresholdLevels`, `maxThresholdPercent`, the `colorType*Label` strings | The fill recolors by value in steps or a gradient, as Stagger's does. The constructor asserts `thresholdLevels` with `"step"` or `"linear"`. |
| `nodeColors`, `hasSameColor`, `sameColorNodeKey` | Per-node colors and enable boxes. `hasSameColor` (the use-highest-color box) defaults to true. |
| `hasOrdering`, `orderUpTooltip`, `orderDownTooltip`, `getNodeCountForKey` | Players reorder the nodes ([Node Ordering](#node-ordering)). |
| `isAmalgamation` | Each node is a different ability, so custom thresholds offer one sub-target per node (Warrior Defensives, Holy Words). |
| `endCapMode` | A multi-node bar's End Caps: `"highest"` (the default), `"segments"` (one per run the bar sets), or `"all"` (independent nodes). |
| `usesSecretValue` | The count is secret (Bone Shield, Fire Blast charges). Custom thresholds on it are static color only, and a multi-node one gets no End Cap. |
| `hasCustomThresholds = false` | The bar's maximum is secret or unknown, so no threshold line can be placed (Enrage, Brews, Ebon Might). |
| `thresholdMax`, `thresholdMin`, `thresholdDecimals`, `thresholdScaleFromLiveMax`, `thresholdRuntimeMaxFunc`, `powerType` | Custom threshold slider ranges and line placement. |
| `timerDrivenFill` | The fill is bound to a duration object, so Smooth has nothing to act on. |
| `rangeSlots` | The whole fill recolors by value range. |
| `fillDirection`, `growthDirection` | Default directions. |
| `cdm` | The bar relies on the Cooldown Manager. Only the options badge reads it. |
| `defaultDimensionsFunc`, `defaultColorsFunc`, `defaultTexturesFunc` | Always (below). |
| `isSelfDriven`, `environmentShowConditions`, `classScoped`, `globalScope`, `liveNodeCountFunc`, `onLayout` | Core's shared bars and Custom Bars. |

### Defaults

- `defaultDimensionsFunc(classic)`: start from `Settings:DefaultCustomBarDimensions(classic)` and change only what differs, as Enrage moves its anchor onto the secondary bar. That base sits above the main bar, matches its width, and has no gaps: node spacing 0, `collapseBorderWidth = true`, and zero anchor offsets. Keep it that way.
- `classic` picks the compact Classic layout that Reset to Classic builds. It has nothing to do with the Classic flavor.
- `defaultColorsFunc`: `Settings:DefaultCustomBarColors(bar, border, background)` for one fill color. A multi-node bar returns `nodeColors`, plus `nodeOrder` when ordered.
- `defaultTexturesFunc`: `Settings:DefaultCustomBarTextures()`.
- Without these, the definition falls back to the secondary bar's dimensions, a plain blue bar, and the standard textures.

The spec's `LoadDefaultSettings` calls the same factories ([Defaults and Migrations](#defaults-and-migrations)).

### Where It Sorts

`Bar:GetBarTargetRank` orders the anchor target lists, the bar text anchors, and the custom threshold targets: Screen, the main bar, the secondary bar, the spec's class bars by name, Health, the cast bars, the timer bars, the pet bars, then Skyriding. A class bar needs no rank of its own.

## Bar Groups

A spec's bar groups come from its class's `BarGroupsFactory:CreateForSpec(specId, parentFrame)` in `<Class>Classes.lua`. Add the group inside the spec's existing branch, under the registry key:

```lua
-- Fury has Whirlwind stacks bar (4 nodes) via secondary, plus a stand-alone Enrage bar
if specId == 2 then
    barGroups.secondary = TRB.Classes.BarGroup:New(
        UIParent,
        "TwintopResourceBarFrame_Secondary",
        4,
        false
    )
    barGroups.enrage = TRB.Classes.BarGroup:New(
        UIParent,
        "TwintopResourceBarFrame_Enrage",
        1,
        false -- not primary
    )
end
```

- `BarGroup:New(parent, name, maxNodes, isPrimary)`. Parent it to `UIParent`, name it `TwintopResourceBarFrame_<Name>`, and give it the definition's `maxNodes`.
- Nothing else registers it for layout. `Bar:ApplyCustomBarGroupsLayout` and `ApplyCustomBarGroupsAppearance` walk every registered definition and lay out `barGroups[key]` wherever it exists.
- `Setup_<Spec>` destroys and rebuilds every bar group when the spec changes (`TRB.Data.barConstructedForSpec`), Core's shared ones included. A module-level cache of what was written to a node (its range, a timer binding, a color) outlives the node, and the new node keeps its StatusBar defaults. Clear such a cache in `ConstructResourceBar`, declaring it above that function, or keep the state on the group or node. Death Knight's `coagulatingBloodAppliedMax` and Mage's `arcaneSalvoAppliedMax` are the examples.

`BarGroupsFactory:GetSpecConfiguration(specId)` can also list the bar, as `{ maxNodes = 6, isPrimary = false, resourceType = "Brews" }`. Listing it does this:

| Effect | Through |
| - | - |
| A multi-node bar gets a whole-bar bar text anchor | The `resourceType`'s `containerLabel`; `allowContainerAnchor = false` opts out |
| Custom threshold targets name the bar after its resource | The `resourceType`'s `name` |
| Custom threshold sub-targets and secret handling | `subTargets`, `usesSecretValue` |
| Export carries the bar | `BarTypeRegistry:GetBarTypesForSpec` |

Resource type names live in the flavor's `Resources.lua` (`TRB.Flavor.resourceTypes`, each with a `name` and an optional `containerLabel`), never in Core. `Character:GetSpecBarGroupConfig` reads the configuration for any spec without switching to it.

The spec descriptor, declared at the end of `<Class>Classes.lua`, holds the rest of what Core needs to know ([Spec Descriptors](Addon-Architecture-Diagram#spec-descriptors)). Fury's:

```lua
SpecDescriptor:Declare("warrior_fury", {
	secondary = { exportable = true, colorsBarKey = "whirlwind" },
	talentGatedBars = { secondary = "improvedWhirlwind" },
	customBars = { "whirlwind", "enrage" },
	barTextAnchorFrames = {
		secondary = {
			{ label = L["WhirlwindCharge1"], frame = "Whirlwind_Charge_1" }, { label = L["WhirlwindCharge2"], frame = "Whirlwind_Charge_2" }, { label = L["WhirlwindCharge3"], frame = "Whirlwind_Charge_3" }, { label = L["WhirlwindCharge4"], frame = "Whirlwind_Charge_4" },
		},
		enrage = { { label = L["EnrageBar"], frame = "EnrageBar" } },
	},
})
```

| Trait | For a bar |
| - | - |
| `customBars` | Bar keys export always carries, for a bar `GetSpecConfiguration` doesn't list |
| `barTextAnchorFrames` | Bar text anchors, keyed by the bar group they sort with |
| `talentGatedBars` | Bar key to the spell key that must be talented, or learned when it is no talent |
| `cooldownSpells` | Cooldown snapshots kept tracked for bar text without a threshold line |
| `secondary` | The secondary bar's `minMaxMode`, `colorsBarKey`, `exportable`, and threshold attributes |
| `formIndependentBars` | Druid bars that keep the spec's own layout while a form lays out with another spec's settings |

## Runtime on Live

Live's class modules (`Flavors/Mainline/ClassModules/<Class>.lua`) are hand-written, and each function branches on `specId`. Put the bar's code inside the branch that already exists; never append a second block for the same spec. The flow is in [Per-Tick Update Cycle](Addon-Architecture-Diagram#per-tick-update-cycle-20-hz) and [Snapshot System](Addon-Architecture-Diagram#snapshot-system).

| Step | Where | What |
| - | - | - |
| Spell | The spec's spells class in `<Class>Classes.lua` | A `TRB.Classes.SpellBase:New({...})` entry with its `---@field` annotation ([Spells](Coding-Conventions#spells)). Runtime code reads `spells.<name>.id`, never a literal spell ID. |
| Snapshot | `FillSpecializationCache` | `snapshotData.snapshots[spells.x.id] = TRB.Classes.Snapshot:New(spells.x)`. `SnapshotBuff` and `SnapshotCooldown` already read auras, cooldowns, charges, and duration objects, so add no direct `C_Spell` or `C_UnitAuras` reads. |
| Events | `SpellCast`, the class's event handlers, `EventRegistration` | Core's `UNIT_AURA` dispatch (`Core/Functions/Aura.lua`) refreshes buff snapshots. Where the class's `EnableEvents` registers its spell event frame, a spec with no event tracking yet needs `TRB.Functions.Class:EnableEvents()` in its `EventRegistration` branch (Warrior's Fury branch has none), or the handler never fires. |
| State | `UpdateSnapshot_<Spec>` | Advance timers (`buff:GetRemainingTime(currentTime)`), derive plain flags into `snapshotData.attributes` (Fury's `enrageActive`), and set `TRB.Data.lookupDirty = true` when one flips. |
| Bar text values | `RefreshLookupData_<Spec>` | [Below](#bar-text-variables-and-anchors). |
| Paint | `UpdateResourceBar`, inside `isTracking` | Build `conditionMap` and `barColorMap`, call `Color:ApplyIndicatorColors`, then, unless `displayBar.<visibilityKey>.neverShow`, set `refreshText = true` and write the node: its range and value (`Bar:SetBarNodeValue`, `node:SetMinMax` and `SetValue`, `Bar:SetBarNodeTimerDuration`, the Cooldown Manager's `ApplyToBarNode`, or `AuraEngine:Attach`), its colors (`Color:ApplyFillColor`, `SetBorderColor`, `SetBackgroundColorFromString`), and `Bar:ApplyNodeIndicators(node, "<targetKey>")`. |
| Visibility | `HideResourceBar` | A `BarVisibility:AddEntry` call ([Visibility](#visibility)). |
| Bar text frames | `GetBarTextFrame` | Resolve the bar's frame keys ([Anchors](#anchors)). |
| Bare checks and timers | `specValidVars`, `HasActiveTimers` | [Below](#variables). |
| Construction | `ConstructResourceBar` | Clear applied-state caches, and fill any node mapping bar text needs before `Bar:ConstructBarGroups`, which creates the bar text frames. |
| Talents | `CheckCharacter` | Recount talent-dependent nodes. |

A glow proc with no aura is a plain flag in `snapshotData.attributes`, not a Snapshot: `RefreshAllBuffs` runs on every `UNIT_AURA`, and a custom snapshot with no end time reads as expired there and resets.

On Live and Forever many values are secret. They go only to widget setters (fill, range, timer duration, alpha) and to `lookup` through `string.format`, never into a comparison, `lookupLogic`, or `conditionMap`. Use `minMaxMode = "stepped"` for a secret count, a color curve for a color that follows a secret value, and a plain flag set where the event arrives for anything that branches. See [Secret Values](Secret-Values) and [Cooldown Manager Integration](Cooldown-Manager-Integration).

Derive state in the event that changes it and keep the 20 Hz tick to writes ([Performance Principles](Performance-Principles)).

## Bar Text Variables and Anchors

### Variables

Declare each variable in the spec's `FillBarTextVariables` (registered in `TRB.Data.barTextVariablesRegistry`, so the options can show any spec's list): icons through `BarText:GetCommonIcons` and values through `BarText:GetCommonValues`.

```lua
{ variable = "#enrage", icon = spells.enrage.icon, description = spells.enrage.name, printInSettings = true },
```

```lua
{ variable = "$enrageTime", description = L["WarriorFuryBarTextVariable_enrageTime"], printInSettings = true, color = false, secret = true, logicType = "number", booleanCheck = true, cdm = TRB.Data.constants.cdmDependency.REQUIRED },
```

An alias is a second entry with `printInSettings = false` and an empty description. Then:

- `RefreshLookupData_<Spec>` writes `lookup["$x"]`, the shown string (which may be secret), and `lookupLogic["$x"]`, the plain value conditions compare. Skip the work when `activeVars` doesn't name the variable, and write `lookup` only when `lookupChanged(prevState, key, value)` reports a change.
- A bare check such as `{$enrageTime}[...]` goes through `IsValidVariableForSpec`, which reads `specValidVars[specId]["$x"]`: `true`, or a function returning a plain boolean, usually whether the thing is up. A variable missing there renders, but its bare check is false forever.
- A countdown (`$...Time`) makes `HasActiveTimers` return true while it runs. Out of combat the bar text skips its refresh otherwise, and the countdown freezes ([Performance Principles](Performance-Principles)).
- Add the variables to [Bar Text Variables](Bar-Text-Variables). The rendering pipeline is on [Bar Text Processing System](Bar-Text-Processing-System).

### Anchors

- The descriptor's `barTextAnchorFrames` offers the bar's frames in the bar text editor, keyed by the bar group they sort with: `enrage = { { label = L["EnrageBar"], frame = "EnrageBar" } }`.
- The class's `GetBarTextFrame(relativeToFrame)` turns each frame key into the node's frame, and returns whether the frame is enabled and whether it is visible. An ordered bar resolves its keys through its node mapping.
- A multi-node bar listed in `GetSpecConfiguration` also gets a whole-bar anchor ([Bar Groups](#bar-groups)).
- `BarText:CreateBarTextFrames` builds the text frames from the active spec's composed bar text list.

Default text is an entry in the spec's `<Spec>LoadDefaultBarTextSettings` whose `position.relativeToFrame` is the frame key. Existing saves need a seed ([Defaults and Migrations](#defaults-and-migrations)).

## The Options Panel

A Live spec's tabs come from `tabDefinitions` in its `ConstructOptionsPanel`:

```lua
{ "enrageBar", L["TabEnrage"], oUi.tabWidth.small, FuryConstructEnrageBarPanel, visibilityKey = "enrage" },
```

- A tab key `tabSectionByKey` (`Core/Options/OptionsUiTabs.lua`) doesn't list lands in the General section with the other bar tabs ([Sections](Addon-Architecture-Diagram#sections)). `visibilityKey` turns the tab's label red while the bar is Never Show.
- The panel calls `OptionsUi.Layout:GenerateCustomBarDimensionsOptions(parent, controls, spec, classId, specId, yCoord, barTypeDef, resourceString)` and then `OptionsUi.CustomBarColors:GenerateCustomBarColorOptions(parent, controls, spec, classId, specId, yCoord, barTypeDef)`. The color generator builds simple colors, per-node rows with enable boxes and Move Up and Move Down arrows, or step and gradient threshold colors, from the definition.
- The Textures and Visibility tabs list the bar once its definition is in the `customBars` list the spec passes to `OptionsUi.Textures:GenerateBarTexturesOptions` and `OptionsUi.Visibility:GenerateBarVisibilityOptions`.
- The Color Indicators tab offers it as a target through `barTargetDefs` ([Color Indicator Targets](#color-indicator-targets)).
- Copy a sibling panel's structure and the row offsets on [Options UI](Coding-Conventions#options-ui). A section rebuilt in place under the same frame names shows blank labels unless `OptionsUi.Primitives:ReleaseFrameNames(oldFrame)` runs first.

Options panels build lazily, on first click ([Options Infrastructure](Addon-Architecture-Diagram#options-infrastructure)). On the template flavors the options are generated ([Live and the Template Flavors](#live-and-the-template-flavors)).

## Defaults and Migrations

`Character:EnsureSpecSettings` loads the class's `LoadDefaultSettings(false)` and runs `Table:Merge(specDefaults, savedSpec)` once per class per session. The merge adds every key a save lacks and keeps every value it has. The rules behind that are on [Settings and Migrations](Coding-Conventions#settings-and-migrations); for a bar it works out like this:

| Change | Does the merge carry it? | What to do |
| - | - | - |
| The bar's `bars.<key>`, `colors.bars.<key>`, `displayBar.<visibilityKey>`, and textures | Yes: keys the save lacks | Put them in the spec's `LoadDefaultSettings`. No migration. |
| `targets.<targetKey>` on a default Color Indicator | Yes: a key under a table | As above. |
| A default Color Indicator | Yes. `ReconcileSharedIndicators` also repairs the order lists and appends a missing indicator at the lowest priority. | Migrate only when it must rank above existing ones. |
| A node key added to `nodeOrder` | It lands last: `SanitizeNodeOrder` appends missing keys as settings compose | Nothing, unless it must sit elsewhere. |
| Default bar text | No. Specs a save already has merge their defaults without bar text, because an array merge can't drop entries a player deleted. | Seed it in `PortForwardSettings`. |
| A different default for a key saves already hold | No: the saved value wins | Leave it, or migrate only the values still at the old default, as `MigrateTotemBarAnchors` does. |
| Data the addon owns and keeps tuning | It freezes once saved | Resolve it from code where it is used. |
| A top-level spec key | Yes | Export drops it ([Export and Import](#export-and-import)). |

A bar text seed goes at the end of the flavor's `PortForwardSettings` in `Flavors/<Flavor>/Migrations.lua`. Fury's Enrage step is the model: it skips when `displayText.migrations.enrageBarTextSeeded` is set, otherwise inserts the default entry only if no entry anchors to `EnrageBar`, then sets the flag. Fury's `LoadDefaultSettings` presets that flag (`migrations = { enrageBarTextSeeded = true }`), since `PortForwardSettings` runs before the merge. The flag keeps a deleted entry deleted; the scan keeps an entry from going in twice. A seed in a class module's `OnSettingsLoaded` runs after the merge instead, so its flag is preset only when `includeBarText` is set (Fury's Whirlwind text).

Every step runs on every login, so each is idempotent. Forever, Classic, and TBC call shared seed helpers in `Core/Functions/Settings.lua` (`SeedPetBarsText`, `SeedTotemBarsText`, and others) from their own `PortForwardSettings`.

To ask existing players whether to turn a bar on, the Brews bar adds `manualUpdateChecks.brewsBarPrompt`: answered for fresh installs in `DefaultManualUpdateChecks`, unanswered for existing saves in `PortForwardSettings`, and shown from the class module's `OnReady`.

## Export and Import

`ExportConfigurationSections` (`Core/Functions/IO.lua`) copies named keys per section. With the bar display section, a bar listed in `GetSpecConfiguration` (other than primary, secondary, and health) or in the descriptor's `customBars` takes `bars.<key>`, `colors.bars.<key>`, `displayBar.<visibilityKey>`, and its textures. The secondary bar goes when the configuration lists one or the descriptor sets `secondary.exportable`. `colors.shared`, and with it every Color Indicator target, rides the same section; bar text and audio cues ride theirs.

A top-level spec key never reaches an export. Put an indicator option under `endOf.<key>`, an audio option in its cue's `configuration`, or name the key in the descriptor's `exportExtras` (carried with Font and Text).

Import needs nothing per bar. It merges whatever the string carries, replaces bar text lists whole, and reconciles the Color Indicator lists against the defaults.

## Localization

Every flavor's strings are in `Core/Localization/`; strings for one flavor's classes carry its prefix (Forever's start with `Forever`). The Enrage bar's set:

| Key | Used as |
| - | - |
| `ResourceWarriorEnrage` | `displayName` |
| `TabEnrage` | Tab label |
| `EnrageBar` | Bar text anchor label |
| `BarNameEnrage` | Color Indicator target label |
| `WarriorFuryBarTextVariable_enrageTime` | Variable description |

Append them at the end of `Core/Localization/enUS.lua`. A string with a US spelling (color, customize) also gets a British override inside the `if locale == "enGB" then` block of `Core/Localization/enGB.lua`. Other locales belong to translators ([Translating](Translating)). Run `build/locale-check.ps1`.

## Visibility

- Default: `displayBar.<visibilityKey>` in the spec's `LoadDefaultSettings`, in the full shape. Fury's Enrage bar starts as Never Show:

  ```lua
  enrage = { neverShow = true, alwaysShow = false, conditions = {}, hideConditions = TRB.Functions.Settings:LoadDefaultBarVisibilityHideConditions(), smooth = true, activeAlpha = 100, inactiveAlpha = 0, fadeDuration = 0, fadeDelay = 0 },
  ```

- Runtime: `HideResourceBar` adds an entry per bar, `BarVisibility:AddEntry(entries, barGroup, visibilitySettings, enabled, showNodesCount, setMaxNodes)`. Pass `enabled = false` while the spec can't have the bar (a missing talent, or no enabled nodes). `ProcessBars` handles the conditions, fades, and `isTracking`.
- `talentGatedBars` in the descriptor also collapses the bar at layout, so a layout pass between visibility passes can't show it.
- Edit Mode and Preview Mode build an entry for every bar group (`BarVisibility:BuildEditModeEntries`), so they need nothing.

What players see is on [Bar Visibility](Bar-Visibility); the machinery is in [Visibility, Edit Mode, and Preview Mode](Addon-Architecture-Diagram#visibility-edit-mode-and-preview-mode).

## Color Indicator Targets

A target key names the bar in a Color Indicator's `targets`, conventionally `<name>Bar` (`enrageBar`, `rageBar`, `whirlwindBar`). It is not the registry key. On Live:

1. The spec's Color Indicators panel lists it in `barTargetDefs`: `{ key = "enrageBar", label = L["BarNameEnrage"] }`.
2. `UpdateResourceBar` puts the bar's own `bar`, `border`, and `background` colors in `barColorMap.<targetKey>` before `Color:ApplyIndicatorColors(sharedColors, conditionMap, barColorMap)`, and paints the node from that table afterward.
3. `Bar:ApplyNodeIndicators(node, targetKey)` applies Border Glow and the End Cap color.

A default indicator lists `targets.<targetKey>` only where it should paint the bar by default; the panel creates a missing entry when a player ticks one. Fury lists `enrageBar` with every element off on each of its indicators. On the template flavors the targets (`resourceBar` and `comboPointsBar`) are generated, and built-in indicators come from the spec declaration's `indicators`. Adding an indicator, as opposed to a target, is on [Color Indicators](Color-Indicators).

## Harness Driver

A bar gets a driver: `build/harness/drivers/<name>.lua`, returning `afterInstall`, `afterLoad`, and `afterEvents` hooks that print `PASS` and `FAIL` lines. `drivers/parity.lua` supplies the client behavior past smoke-loading, and the driver stubs only what the bar reads (the Elemental Shield driver replaces `GetTime`, `C_SpellBook.IsSpellKnown`, `C_UnitAuras.GetPlayerAuraBySpellID`, `InCombatLockdown`, and `issecretvalue`).

- Register it in `build/drivers.ps1`: the `$drivers` list (`Name`, `EveryClass`), the description paragraph, and the `-Driver` list. Add a row to the Drivers table in `build/harness/README.md`.
- `drivers.ps1` runs every flavor, so the driver gates on `TRB.Flavor.id` and `ctx.classId`. A template change's regression check covers every template flavor, as the Arcane Blast driver's check of the Rogue's combo points does.
- Bar drivers check the gate, the tracking, the nodes, the bar text, the Color Indicator targets, and any audio counter (`brews.lua`, `elemental-shield.lua`).

Writing and running drivers is on [Developer Tooling](Developer-Tooling#writing-a-driver).

## Live and the Template Flavors

Forever, Classic, and TBC give each class one `general` spec and build it from a class template in `Flavors/<Flavor>/ClassModules/Templates/` ([Class Modules](Addon-Architecture-Diagram#class-modules-hand-written-and-templates)).

| Piece | Live | Forever, Classic, and TBC |
| - | - | - |
| Spells | The spec's spells class in `<Class>Classes.lua` | A `spells` function in the spec declaration given to `DefineClass` (`Archetypes.lua`) |
| Bar groups | `CreateForSpec` and `GetSpecConfiguration` | Generated: primary, the spec's `secondary` when declared, and health |
| Snapshots | `FillSpecializationCache` | Generated for the declaration's `buffs` and every spell with `hasCooldown` |
| Bar text variables | `FillBarTextVariables` | Generated from the archetype, plus `icons` and `barTextValues` |
| Bar text values | `RefreshLookupData_<Spec>` | `runtime.RefreshClassLookupData` |
| Bare checks | `specValidVars` | `runtime.IsValidClassVariable` |
| Timers | `HasActiveTimers` | `runtime.HasClassTimers` |
| Paint, visibility, bar text frames | Hand-written | Generated by `Runtime.lua` `Install` |
| Defaults and options | `<Class>Options.lua` | Generated by `Options.lua` `Install`; most classes' options files are one line |

A template spec gets a bar by declaring `secondary`, a buff-stack bar on the secondary group. Elemental Shield's, from Forever's `ShamanClasses.lua`:

```lua
TRB.Forever.Templates.Classes:DefineClass("shaman", {
	general = {
		archetype = "mana",
		spells = FillSpells,
		icons = { "lightningShield", "waterShield" },
		buffs = { "lightningShield" },
		barTextValues = BarTextValues,
		secondary = {
			buff = "lightningShield",
			resourceType = "ElementalShield",
			name = L["ResourceShamanElementalShield"],
			colorLabels = { ... },
			nodeLabels = { L["ForeverShamanElementalShield1"], L["ForeverShamanElementalShield2"], L["ForeverShamanElementalShield3"] },
			maxNodes = 3,
			colors = { ... },
			audioCueSource = { ... },
		},
	},
})
```

| `secondary` field | Meaning |
| - | - |
| `buff` | The `buffs` entry whose stacks fill the nodes. `DefineClass` asserts it is in `buffs`, and declares it as the bar's talent gate: the bar shows once the spell is talented, or learned when it is no talent. |
| `resourceType` | A key in the flavor's `Resources.lua`, whose `containerLabel` names the whole-bar anchor |
| `name` | The bar's name on its tab and in lists |
| `colorLabels` | `header`, `penultimate`, `final`, `sameColor`, `sameColorTooltip`, `border`, `background` |
| `nodeLabels` | One bar text anchor label per node (frames `ComboPoint_1` and up) |
| `maxNodes` | Node count |
| `colors` | Default `colors.comboPoints` |
| `audioCueSource` | The Audio Cues counter the node count feeds |
| `powerType`, `variable` | A power fills the nodes instead of a buff (the combo point archetype) |

The class's runtime file calls `TRB.<Flavor>.Templates.Runtime:Install(className)` and sets hooks on the table it returns:

| Hook | Runs |
| - | - |
| `CheckClassCharacter(spells)` | At the end of `CheckCharacter`: re-read talent-dependent values |
| `OnSpellCastSucceeded(spellId, castGuid)` | The player's `UNIT_SPELLCAST_SUCCEEDED` |
| `UpdateClassSnapshot(currentTime)` | Every bar update: advance the class's timers |
| `RefreshClassLookupData(lookup, lookupLogic, prevState, activeVars)` | The class's own bar text values |
| `IsValidClassVariable(var)` | Bare checks of those values |
| `HasClassTimers()` | Whether a class timer is counting down |

The runtime fills the nodes from the buff snapshot's `applications`, so the class only keeps that snapshot right (`InitializeCustom`, `AddStackOrInitializeCustom`, `RemoveStack`, `Reset`). Any other event takes a frame of the class's own, as Forever's Shaman registers `UNIT_COMBAT` for orb spends. The Forever Mage and Shaman modules read their buff's aura only out of combat, through `TRB.Classes.AuraSync`, which corrects the hand-counted stacks after a loading screen and on leaving combat.

The three templates differ only where the flavors do (flavor names, Forever's gradient Overcap indicator, and Echoing Reprimand's color). A template change goes into all three, and a class's own files stay per flavor ([Core and Flavors](Coding-Conventions#core-and-flavors)).

The templates have no hook for another bar group. Druid is hand-written in every flavor because its forms change the bars, and Forever's Eclipse bar is a class bar type on that hand-written module. Its runtime follows Live's shape with the same functions, minus the spec suffix (`RefreshLookupData`, `UpdateSnapshot`).

## Node Ordering

A multi-node bar of different abilities can let players hide and reorder its nodes: Warrior Defensives, Holy Words, Elemental Blast buffs, and Brews.

- Definition: `nodeColors` entries `{ key, displayName, colorLabel, tooltip, hasEnabled = true }` (plus optional per-node `thresholdMax`, `thresholdDecimals`, and `cdm`), with `hasOrdering = true`, `orderUpTooltip = L["NodeOrderMoveUpTooltip"]`, and `orderDownTooltip = L["NodeOrderMoveDownTooltip"]`.
- Default colors: a `nodeOrder` list and a `nodeColors[key]` entry each, as Defensives':

  ```lua
  nodeOrder = { "ignorePain", "ignorePainAbsorb", "shieldBlock" },
  nodeColors = {
  	ignorePain = { color = "FFFFD000", color2 = "FFFFD000", gradientDirection = "disabled", enabled = true },
  	ignorePainAbsorb = { color = "FFFF9800", color2 = "FFFF9800", gradientDirection = "disabled", enabled = true },
  	shieldBlock = { color = "FF0099FF", color2 = "FF0099FF", gradientDirection = "disabled", enabled = true }
  }
  ```

- Saved order: `colors.bars.<key>.nodeOrder`. `Settings:SanitizeNodeOrders` runs `SanitizeNodeOrder` while `FillSpecializationCacheSettings` composes the spec: unknown and duplicate keys drop, and missing keys append. Per-tick `GetOrderedNodeKeys` reads need no checks.
- Layout: the node count is `GetEnabledNodeCount(colorSettings)`, and the enabled nodes spread over the bar's width. A key worth more than one node (charges) sets `getNodeCountForKey`, which the class assigns where it can read talents: Monk at file load, Priest in `SwitchSpec`.
- Runtime: walk `GetOrderedNodeKeys(colorSettings)`, skip a node that is disabled or untalented, give each remaining one the next physical node, and record `mapping[key] = index` for `GetBarTextFrame`. Skipping disabled nodes matters: a disabled node that takes a slot pushes the rest past the end of the bar. Fill the mapping in `ConstructResourceBar` before `Bar:ConstructBarGroups`, so the first build's text frames find their nodes. Warrior's `defensiveNodeMapping` and Monk's `MapBrewNodes` are the examples.
- Options: `GenerateCustomBarColorOptions` builds the rows and arrows. A swap saves `nodeOrder`, re-lays out and repaints the bars, rebuilds the bar text frames, and repaints the text.
- `endCapMode = "all"` gives each active node an End Cap, and `isAmalgamation` gives custom thresholds a sub-target per node.

## Self-Driven Shared Bars

Core's cast bars, timer bars, and Skyriding bars draw themselves from a timeline on their own OnUpdate and set their own visibility ([Shared Bars and Their Updaters](Addon-Architecture-Diagram#shared-bars-and-their-updaters)). A bar that can be a `ProcessBars` entry should be one, as the pet bars and Totems are (`BarVisibility:AppendPetEntries`, `AppendTotemEntries`). A bar for one class's specs joins an existing family through a descriptor claim where it can: Feign Death and Five Second Rule are class-scoped timer bars (`classScoped`, and `globalScope` for Five Second Rule) that a spec claims with the descriptor's `otherBars`.

Because these bars bypass `ProcessBars`, every list it would have covered is joined by hand. Copy `Core/Functions/OtherBars.lua` and its wiring:

- `Core/Classes/Bar.lua`: the definitions with `isSelfDriven = true`, a key list and scope helpers on `BarTypeRegistry`, and the keys in `GetBarTypesForSpec` where the spec's export should carry them.
- `Core/Stage2.xml`: the updater and options files.
- `Core/Functions/Settings.lua`: defaults, a visibility entry, and an `Inject*Defaults` called from `Character:EnsureSpecSettings` and the core defaults.
- The updater: its own OnUpdate, `IsEnabled`, `IsRendering`, and `RefreshVisibility`, parked in its placement while Preview Mode or Edit Mode shows every bar.
- `Core/Functions/Bar.lua`: an `Ensure*BarGroups` call in both `ConstructBarGroups` and `ApplyBarGroupsLayout`, a branch in `IsBarVisibleForLayout`, and a rank in `GetBarTargetRank`.
- `Core/Classes/BarVisibility.lua`: the family's `IsRendering()` in the `anyShowing` check, or anchored bar text goes dark when every resource bar is hidden.
- `Core/Functions/BarText.lua`: the anchor keys in `castbarAnchorGroupKeys` and the variables in `selfDrivenBarVariables`.
- `Core/Functions/EditMode.lua`: a default position for the family's root in `GetOrCreateWrapperFrame`.
- The options: the family's tabs, visibility rows, texture lists, and Color Indicator targets.

## Worked Examples

### Live: the Enrage Bar

[#808](https://github.com/Twintop/TwintopInsanityBar/issues/808), commit `72f0cbab` ("Add Dedicated Enrage Bar"): a single-node Fury Warrior bar filled from the Cooldown Manager. The Enrage spell, `#enrage`, and `$enrageTime` were already defined for a Color Indicator, so the commit doesn't touch them; a bar for something untracked adds those too ([Runtime on Live](#runtime-on-live)). The commit's paths are from before the `Core/` and `Flavors/` split, so the second column names the file that holds that code in the current tree.

| File in the commit | File in the current tree | What the bar needed there |
| - | - | - |
| `Classes/Bar.lua` | `Flavors/Mainline/ClassModules/BarTypes/WarriorBarTypes.lua` | The `enrage` definition |
| `Functions/Settings.lua` | `WarriorBarTypes.lua` and `Flavors/Mainline/Migrations.lua` | `DefaultEnrageBarDimensions` and `DefaultEnrageBarColors`; the bar text seed in `PortForwardSettings`, which carries the `enrageBarTextSeeded` flag in the current tree |
| `ClassModules/Classes/WarriorClasses.lua` | `Flavors/Mainline/ClassModules/Classes/WarriorClasses.lua` | `barGroups.enrage` in `CreateForSpec` |
| `Functions/IO.lua` | The Fury descriptor's `customBars` in `WarriorClasses.lua` | Export |
| `Options/OptionsUiBarText.lua` | The Fury descriptor's `barTextAnchorFrames` | The Enrage Bar anchor |
| `ClassModules/Warrior.lua` | `Flavors/Mainline/ClassModules/Warrior.lua` | `attributes.enrageActive`, the paint and the `enrageBar` target in `UpdateResourceBar`, the visibility entry, `EnrageBar` in `GetBarTextFrame`, and Enrage in `HasActiveTimers` |
| `ClassModules/Options/WarriorOptions.lua` | `Flavors/Mainline/ClassModules/Options/WarriorOptions.lua` | Defaults (`bars`, `colors.bars`, `displayBar`, textures, indicator targets, default bar text), the Enrage tab, the Textures and Visibility lists, and the Color Indicators target |
| `Localization/enUS.lua` | `Core/Localization/enUS.lua` | The four strings in [Localization](#localization) |
| `Functions/News.lua` | `Flavors/Mainline/News.lua` | The News entry |
| `TwintopInsanityBar.toc` | | A release version bump, not part of the bar |

For an ordered multi-node bar written in the current layout, read the Brews bar ([#721](https://github.com/Twintop/TwintopInsanityBar/issues/721), commit `23506162`): `MonkBarTypes.lua`, `MonkClasses.lua`, `Monk.lua`, `MonkOptions.lua`, Live's `Migrations.lua` (a bar text seed and an enable prompt), `enUS.lua`, Live's `News.lua`, and the `brews` driver, plus the Core changes the bar needed.

### Template Flavor: the Elemental Shield Bar

[#1000](https://github.com/Twintop/TwintopInsanityBar/pull/1000), commits `91a47694` (the bar), `43f78392` (News links), `b4f9f518` (review fixes), and `e56b49df` (the Totems bar moved onto it): Lightning Shield and Water Shield orbs on Forever Shaman's secondary bar, counted from casts and hits taken. It needed no template change and no options code.

| File | What the bar needed there |
| - | - |
| `Flavors/Forever/ClassModules/Classes/ShamanClasses.lua` | The two spells, `icons`, `buffs`, `barTextValues` (`$shieldOrbs`, `$shieldOrbsMax`, `$shieldTime`), the `secondary` declaration, and `anchorBarKey = "secondary"` on the Totems trait |
| `Flavors/Forever/ClassModules/Shaman.lua` | The runtime hooks, a `UNIT_COMBAT` frame that spends orbs, and a `TRB.Classes.AuraSync` |
| `Flavors/Forever/Resources.lua` | The `ElementalShield` resource type, with its container label |
| `Core/Classes/Snapshot.lua` | `SyncCustomFromPlayerAura` reads a charge buff's count from `charges` |
| `Core/Classes/SpecDescriptor.lua`, `Core/Functions/Settings.lua`, `Flavors/Forever/Migrations.lua` | `totems.anchorBarKey` and `MigrateTotemBarAnchors`, which moves a Totems bar still at its old default anchor onto the shield bar |
| `Core/Localization/enUS.lua`, `Core/Localization/enGB.lua` | Strings and their British overrides |
| `Flavors/Forever/News.lua` | The News entry |
| `build/harness/drivers/elemental-shield.lua`, `build/drivers.ps1`, `build/harness/README.md` | The driver and its registration |
| `build/harness/drivers/totems.lua` | The Totems driver's check of the moved anchor |

When the template itself has to grow, read the Arcane Blast bar ([#981](https://github.com/Twintop/TwintopInsanityBar/pull/981), commits `05b51244` and `0f150180`). It gave the templates their spec-level `secondary`, so it changed `Archetypes.lua`, `Runtime.lua`, and `Options.lua` in Forever, Classic, and TBC alike, though only Forever's and TBC's Mage use the bar.

## Checklist

"Druid" means each template flavor's hand-written Druid, which follows the Live column.

| Step | File | Flavor |
| - | - | - |
| Check that a Custom Bar can't do it | | All |
| Spell definitions | `Flavors/<Flavor>/ClassModules/Classes/<Class>Classes.lua` (spells class, or the declaration's `spells`, `icons`, and `buffs`) | All |
| Bar type definition and default factories | `Flavors/<Flavor>/ClassModules/BarTypes/<Class>BarTypes.lua`, listed in `Runtime.xml` | Live, Druid |
| Resource type name and container label | `Flavors/<Flavor>/Resources.lua` | All |
| Bar group | `CreateForSpec` and `GetSpecConfiguration` in `<Class>Classes.lua` | Live, Druid |
| Template secondary | `secondary` in the spec declaration | Forever, Classic, TBC |
| Descriptor traits (`customBars`, `barTextAnchorFrames`, `talentGatedBars`) | The end of `<Class>Classes.lua` | Live, Druid (generated for a template secondary) |
| Snapshot | `FillSpecializationCache` in `<Class>.lua` | Live, Druid (generated from `buffs`) |
| Event tracking, `EnableEvents` | `<Class>.lua` | Live, Druid; template: hooks or the class's own frame |
| State and bar text values | `UpdateSnapshot_<Spec>` and `RefreshLookupData_<Spec>`, or `UpdateClassSnapshot` and `RefreshClassLookupData` | All |
| Paint and Color Indicator target colors | `UpdateResourceBar` | Live, Druid |
| Visibility entry | `HideResourceBar` | Live, Druid |
| Bar text frames | `GetBarTextFrame` | Live, Druid |
| Bare checks | `specValidVars`, or `IsValidClassVariable` | All |
| Running timers | `HasActiveTimers`, or `HasClassTimers` | All |
| Applied-state caches and node mappings | `ConstructResourceBar` | Live, Druid |
| Bar text variables | `FillBarTextVariables`, or `barTextValues` | All |
| Defaults: bar, colors, visibility, textures, indicator targets, seed flag | `<Spec>LoadDefaultSettings` in `<Class>Options.lua` | Live, Druid |
| Default bar text and its seed | `<Spec>LoadDefaultBarTextSettings`, and `PortForwardSettings` in `Flavors/<Flavor>/Migrations.lua` | Live, Druid |
| Tab, panel, Textures and Visibility lists, `barTargetDefs` | `<Class>Options.lua` | Live, Druid |
| A template change in all three flavors | `Flavors/Forever`, `Flavors/Classic`, and `Flavors/TBC`: `ClassModules/Templates/*.lua` | Forever, Classic, TBC |
| Strings | `Core/Localization/enUS.lua`, `Core/Localization/enGB.lua` | All |
| News | `Flavors/<Flavor>/News.lua` ([News.lua](Coding-Conventions#newslua)) | All |
| Driver | `build/harness/drivers/<name>.lua`, `build/drivers.ps1`, `build/harness/README.md` | All |
| Variables on the wiki | [Bar Text Variables](Bar-Text-Variables) | All |
| Checks | `build/smoke.ps1`, `build/drivers.ps1`, `build/luals-check.ps1`, `build/locale-check.ps1`, `build/lint-core.ps1` ([Which Checks for Which Change](Developer-Tooling#which-checks-for-which-change)) | All |
