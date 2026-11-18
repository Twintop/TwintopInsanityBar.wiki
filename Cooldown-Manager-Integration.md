# Cooldown Manager Integration

How Twintop's Resource Bar (TRB) reads Blizzard's Cooldown Manager on Live and Forever: the player's layout, the live values on its viewer frames, what those values can drive in TRB, and where they stop. It is written for addon authors who want the same data and for TRB contributors. How secret values behave in general is on [Secret Values: What We've Measured](Secret-Values). Adding an indicator or a bar from the Cooldown Manager is on [Color Indicators](Color-Indicators) and [Custom Bars](Custom-Bars).

## Contents

- [The Cooldown Manager](#the-cooldown-manager)
- [Reading the Player's Layout](#reading-the-players-layout)
- [Keeping Up With Changes](#keeping-up-with-changes)
- [Reading Viewer Frames](#reading-viewer-frames)
- [What Each Kind of Entry Can Drive](#what-each-kind-of-entry-can-drive)
- [What It Can't Do](#what-it-cant-do)
- [Finding Charges and Stacks](#finding-charges-and-stacks)
- [When the Cooldown Manager Is Off, Unavailable, or Not Ready](#when-the-cooldown-manager-is-off-unavailable-or-not-ready)
- [Diagnostics](#diagnostics)

## The Cooldown Manager

Blizzard's Cooldown Manager (the `Blizzard_CooldownViewer` addon) shows the player's abilities and auras in four viewers. In its settings the player chooses, per specialization, which entries each viewer shows; the rest are Not Displayed. Blizzard's untainted code keeps each viewer's item frames current, including values an addon can't read for itself in combat, such as a secret aura's remaining time and stacks. Reading those frames back is the one way TRB has to follow many auras live.

| Viewer | Global frame | Layout category | Shows |
| - | - | - | - |
| Essential Cooldowns | `EssentialCooldownViewer` | Essential (0) | Abilities |
| Utility Cooldowns | `UtilityCooldownViewer` | Utility (1) | Abilities |
| Tracked Buffs | `BuffIconCooldownViewer` | TrackedBuff (2) | Auras, as icons |
| Tracked Bars | `BuffBarCooldownViewer` | TrackedBar (3) | Auras, as bars |
| Not Displayed | none | HiddenActive (-1), HiddenPassive (-2) | Entries the player hasn't placed |

The Hidden values are Lua-side pseudo-categories from Blizzard's `CooldownViewerSettingsConstants.lua`. TRB also reads SpecAgnosticTracked (6) and EquipSlotTracked (8) as passive entries that aren't displayed. It looks every category up by name in `Enum.CooldownViewerCategory`, since the passive ones differ between client builds.

| Flavor | Cooldown Manager | Notes |
| - | - | - |
| Live | Yes | |
| Forever | Yes | Blizzard's data provider code is the same as Live's. Its data has no trinket-buff or potion-buff entries. |
| Classic | No | A probe found all four categories empty, and `CooldownViewerSettings` and `EssentialCooldownViewer` absent (1.15.9, 2026-10-28). |
| TBC | No | Blizzard's TBC UI has no viewers. |

TRB's flavor manifests declare this as `cooldownManager` (`TRB.Flavor.cooldownManager`). Where it is false, TRB never registers the Cooldown Manager's events, and its options leave out everything that reads it: the Cooldown Manager options in Global Options, Edit Mode's four viewer anchor targets, the Cooldown Manager pickers on the Color Indicators and Audio Cues tabs, and the Custom Bars source. Classic and TBC follow a buff by spell ID instead, since their aura data is never secret.

The reader is [`Core/Functions/CooldownManager.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/CooldownManager.lua) (`TRB.Functions.CooldownManager`). Its consumers are `Color:ApplyCustomIndicatorConditions`, `AudioCues:UpdateBuffCues`, the Cooldown Manager provider in `CustomBars.lua`, some Live class modules (Death Knight, Evoker, Mage, Shaman, Warlock, and Warrior), the anchor targets in `EditMode.lua`, and the shared picker in `OptionsUiPrimitives.lua`.

TRB reads two separate things, and each answers different questions:

```mermaid
flowchart LR
    LAYOUT["Layout<br/>GetDataProvider():GetDisplayData()"] --> OPTS["Pickers, names,<br/>and Not Tracked states"]
    VIEW["Viewer item frames<br/>(shown viewers only)"] --> INDEX["Index by spell ID<br/>and cooldownID"]
    INDEX --> READS["Active, remaining time,<br/>stacks, and time text"]
    READS --> IND["Custom Color Indicators"]
    READS --> CUE["Buff Alerts"]
    READS --> BARS["Custom Bars and spec bars"]
    READS --> TEXT["Bar text"]
    CSPELL["C_Spell duration objects<br/>(abilities)"] --> BARS
    ENGINE["Aura engine<br/>(by spell ID)"] --> BARS
```

## Reading the Player's Layout

The layout says what the player put where. TRB reads it to fill pickers, to name entries, and to judge whether an entry can be followed.

- The source is `CooldownViewerSettings:GetDataProvider():GetDisplayData()`. Its `orderedCooldownIDs` lists every entry, and `cooldownInfoByID[cooldownID]` holds each entry's `category`, `isKnown`, `spellID`, `overrideSpellID`, `charges`, and, for item entries, `equipSlot`, `buffSlot`, or `spellCategoryID`. `C_CooldownViewer.GetCooldownViewerCooldownInfo(cooldownID)` adds the `linkedSpellIDs`.
- Read the display data in place. The provider's getters `GetOrderedCooldownIDsForCategory` and `GetCooldownInfoForID` call `CheckBuildDisplayData`, which can rebuild Blizzard's table from tainted code.
- `C_CooldownViewer.GetCooldownViewerCategorySet(category)` returns Blizzard's static defaults, not the player's arrangement.
- The layout can be read while the viewers are hidden, such as with the options panel open out of combat, so the options read it instead of the viewer frames.
- It is the played specialization's layout only. A panel for another specialization can't pick entries, and shows the names cached in its settings.

Measured on Live 12.1 (2026-10-12, Holy and Shadow Priest), and the same day on Forever 1.60.1.70338 (a low-level Priest, in combat):

- The layout was readable from addon code in and out of combat, with `displayDataDirty` false throughout. It was the player's own: moving an entry to Not Displayed changed the counts read.
- Overrides matter for display: the Holy Fire entry is spell 589 (Shadow Word: Pain) overridden to 14914.
- The passive categories hold the player's debuffs on enemies too (Holy Fire, Psychic Scream, and Mind Soothe), and no field (`hasAura`, `selfAura`) tells them from buffs.
- Trinkets are six static entries every Live character has, whatever its level or gear: Essential 198603 and 198604 for slots 13 and 14, and Tracked 198697 and 198698 (slot 13) and 198703 and 198704 (slot 14). Each kept its slot when trinkets were swapped. A slot's two Tracked entries are its first and second buff (`buffSlot` 1 and 2), whose auras come from `linkedSpellIDs` filled from the equipped item.
- Consumable entries key on `spellCategoryID` (4 is the combat potion, 30 healing potions, and 1711 Healthstone). Their spell IDs follow what was last used: the potion entry read Light's Potential (1236616), then nil, then secret.
- A layout Blizzard rebuilt in combat, by opening its settings in combat, carries secret spell IDs.
- Blizzard drops saved layout IDs that aren't in its static data, so an entry a patch removes vanishes from the layout.
- On Forever, ranks appear as linked IDs (Renew's entry links all nine), and racials appear in the normal sections.

### Layout Status

`CDM:GetLayoutStatus()` checks these in order. On the played specialization's panel, a picker that can't be used shows the first that holds as its tooltip:

| Status | When | Picker tooltip |
| - | - | - |
| Unavailable | The flavor has no Cooldown Manager, or `C_CooldownViewer.IsCooldownViewerAvailable()` returns false | "The Cooldown Manager isn't available." followed by Blizzard's own reason, such as "Requires level 10" |
| Disabled | The `cooldownViewerEnabled` CVar is off | The Cooldown Manager is turned off in the game's options (each feature words it for itself) |
| Not Ready | No display data, the provider's `displayDataDirty` is set, or the passive categories are missing | "The Cooldown Manager's data isn't ready yet. Try again in a moment." |
| Ready | None of the above | |

On Live (2026-10-12), a level 2 character read unavailable with "Requires level 10" and the CVar off, and a low-level character with no trinkets read dirty data with only spare frames in the viewers.

### Entries

`CDM:GetLayoutEntries()` describes the passive entries, in layout order:

- Name: the override spell's name, else the spell's. A trinket is "Trinket 1: <item>" or "Trinket 2: <item>", with " (Second Buff)" for a slot's second buff and "Empty" for an empty slot. The combat potion is "Combat Potion". An entry whose spell ID reads secret has no name, and shows a cached one or "Unknown entry".
- Picker heading, by whether the character has it (`isKnown`) and whether it's in Tracked Buffs or Tracked Bars: Buffs (Displayed), Buffs (Inactive), Buffs (Not Displayed), or Buffs (Inactive and Not Displayed). Empty headings are left out, and nothing is grayed: an entry that can't be followed yet is still a valid pick.
- State: Tracked, Not Displayed, Not Learned (a talent not taken), No Trinket Buff (the equipped trinket has none in that position), or Unavailable (a consumable entry the layout marks unknown).

An entry can be followed (`CDM:IsEntryTracked`) when it's displayed, or when it's the aura of a known ability that the player displays in Essential or Utility Cooldowns, since that ability's item follows the aura. Shadow Word: Pain's debuff under Not Displayed, for one, is followed from the ability's Essential Cooldowns item.

`CDM:GetAbilityEntries()` describes the abilities: Essential and Utility Cooldowns (displayed) and HiddenActive (Not Displayed), with `isKnown` and the `charges` flag. Trinket on-use and consumable cooldowns aren't offered.

### Keys and Re-linking

Every saved reference to an entry keys on its `cooldownID`, which stays plain in combat and doesn't change when a talent overrides the spell. It also caches the entry's spell ID (spell entries only, since item entries follow gear and bags) and its name. When a `cooldownID` leaves the layout, TRB re-points the reference to the one passive entry with the same cached spell ID, and only when exactly one exists. It does this for the played specialization's custom Color Indicators and Buff Alerts a frame after Blizzard's layout data changes and after each specialization switch, with or without the options open. Otherwise the reference stays, marked Not Tracked.

## Keeping Up With Changes

The frame index goes stale in two ways, and each has its own fix: push where Blizzard announces a change, poll where it doesn't.

| Signal | What TRB does |
| - | - |
| `EventRegistry` callback `CooldownViewerSettings.OnDataChanged` | Marks the index dirty and re-links a frame later. It fires when the player edits the layout, and Blizzard also routes `SPELLS_CHANGED`, equipment and PvP talent changes, and hotfixes into it. |
| `COOLDOWN_VIEWER_DATA_LOADED`, `COOLDOWN_VIEWER_TABLE_HOTFIXED` | The same |
| `COOLDOWN_VIEWER_SPELL_OVERRIDE_UPDATED`, `PLAYER_SPECIALIZATION_CHANGED`, `PLAYER_ENTERING_WORLD` | Marks the index dirty |

Registering the callback before `Blizzard_CooldownViewer` loads is supported, and the callback registry dispatches through `securecallfunction`, so TRB's taint can't follow the return path into Blizzard's layout code. Blizzard's viewers rebuild off the same callback, synchronously, so marking the index dirty is enough: it rebuilds at the next read.

Nothing announces a viewer showing or hiding. A viewer set to show only in combat flips at every pull, and the `cooldownViewerEnabled` CVar flips all four. So at the first read in a frame, and at most once a frame, TRB compares each viewer's usable state with the one recorded at the last rebuild, and rebuilds on any change. The state is recorded before the availability check, so an unavailable Cooldown Manager doesn't read as a change every frame.

A hidden viewer unregisters its events and serves stale values. Hidden Viewer Grace Period (seconds) (Global Options > Miscellaneous > Cooldown Manager; 10 by default, 0 to 60) keeps a viewer that hid within that time in the index, so its values don't flicker to unknown and back, such as when a combat-only viewer hides as combat ends.

One change goes unseen. Blizzard's data provider refreshes on talent and specialization changes, `COOLDOWN_VIEWER_TABLE_HOTFIXED`, `PLAYER_PVP_TALENT_UPDATE`, `SPELLS_CHANGED`, and `PLAYER_EQUIPMENT_CHANGED`, but not on a potion switch. After the player used a different potion, its entry read inactive until the Cooldown Manager's settings were opened and closed (Live 12.1, 2026-10-12). Forcing a refresh from TRB would taint Blizzard's data, so potion entries carry a tooltip caveat instead: "The Cooldown Manager may not notice a different potion type until it refreshes. Opening its settings refreshes it."

## Reading Viewer Frames

The frames carry the live values. TRB indexes them and reads them back, and never writes to them.

The index (`CDM:RebuildIndex`):

- Walks each usable viewer's `GetItemFrames()` in a fixed order: Tracked Bars, Tracked Buffs, Essential, then Utility. The buff viewers come first because they follow the aura's real expiry, while a cooldown viewer reports every spell it holds as active.
- Keys each item frame by `GetSpellID()`, `GetBaseSpellID()`, and the override and linked spell IDs `GetCooldownViewerCooldownInfo` lists. Linked IDs matter because an aura often has no entry of its own and rides on the ability that applies it: Blood's Coagulating Blood is a linked aura of Death Strike, and its stacks are the applications on Death Strike's item.
- Keeps a list of sources per spell, since a spell can sit in a cooldown viewer and a buff viewer at once, holding different things in each. A read names its source: any viewer, the buff viewers, the cooldown viewers, or one viewer.
- Also keys buff viewer frames by `GetCooldownID()`, which custom Color Indicators, Buff Alerts, and Custom Bars read by.
- Remembers each frame's last plain spell IDs. Spell IDs read secret in combat, so without this a rebuild mid-combat would lose the frame. Spare pooled frames carry no `cooldownID` and are skipped.

Reads (`CDM:Read(spellId, signal, source)`):

- Are memoized for the frame, by signal and source.
- Run every widget call in `pcall`. A frame that throws is dropped until the next rebuild, because item frames are pooled and reassigned to other entries. Reads of the aura record are exempt, since that record is absent whenever the aura is down.
- Only read. Calling an item's setters or refresh methods would run Blizzard's code under TRB's taint, where it errors on secrets.
- Only reach entries the player placed, in a viewer that is shown (or inside the grace period).

| Signal | Viewers | Read | Notes |
| - | - | - | - |
| Active | Tracked Buffs, Tracked Bars | `frame:IsActive()` | Always true on Essential and Utility, where it only means a `cooldownID` is assigned. An inactive buff item returns nil, not false, so "no data" comes from whether the read succeeded, never from the value. |
| Remaining, Duration | Tracked Bars | `frame.Bar:GetValue()`, `frame.Bar:GetMinMaxValues()` | The only live remaining time: Blizzard subtracts the current time from the expiry on this bar every frame. Secret in combat. |
| Cooldown start and duration | Any with a Cooldown | `frame.Cooldown:GetCooldownTimes()` | Secret in combat, and they can't be subtracted. A plain 0 means nothing is running. |
| Remaining text | Tracked Bars; the others | `frame.Bar.Duration:GetText()`; `frame.Cooldown:GetCountdownFontString():GetText()` | Blizzard's formatted countdown, secret in combat. Empty while that viewer's timers are off. |
| Stacks | Tracked Buffs, Tracked Bars | The applications font string | Blank below 2. |
| Charges | Essential, Utility | `frame.ChargeCount.Current:GetText()` | |
| Icon | Any | `frame:GetIconTexture():GetTexture()` | Follows the aura the entry shows. Secret in combat. |
| Applications | Any | `frame.auraDataCached.applications` | The raw count, present whenever the aura is. Secret in combat. |

The aura record's effect values (`frame.auraDataCached.points`) never resolved once on the 12.1 PTR, even where `applications` did.

### Plain Answers From Secret Frames

- `frame.auraDataCached ~= nil` is a plain up or down test for the aura, and it holds in combat. On Live it followed Power Infusion, a trinket buff, and the potion; on Forever it read Renew up and Spirit Tap down (2026-10-12). Every item kind refreshes an aura record, cooldown viewer items included, so an ability's item also follows its DoT on the target.
- `cooldownID` stayed plain in combat on every real frame, including frames whose spell ID read secret (Live and Forever, 2026-10-12).
- `value ~= nil` turns a secret into "there is a value": `CDM:HasSignal` and `CDM:HasTimer` (a countdown is running) are built on it.
- `CDM:IsLive(spellId, source)` picks the test by the viewer the read landed on: Active for a buff viewer, a running countdown for a cooldown viewer. It answers true when the value can't be read, so the caller's own event-driven state decides.
- `CDM:ReadPlain`, `FeedLogic`, and `FeedIndicatorCondition` pass a value on only when it is plain, and `CDM:FeedLookup` passes a formatted string, secret or not, to bar text.

Pitfalls in the data, measured on Live:

- `hasAura` is unreliable: Death Strike's entry reports false while its applications resolve (12.1 PTR, July 2026).
- Ignore Pain's applications carry its absorb pool, already as a 0 to 100 percentage, not a stack count. The viewers print it on the icon although the buff doesn't stack.
- A count read while the aura is down is junk. Devastating Power's segments showed 20 of 20 before the buff was first gained and 1 of 20 after it dropped, and Ignore Pain lit all 10 segments with the buff down (12.1.5, 2026-11-13). Write 0 unless the aura is up.
- An enemy debuff in Tracked Bars read active with its applications secret; inactive bar entries read no applications (2026-10-12).

### Fills and Duration Objects

- The Cooldown Manager itself uses no duration objects (Blizzard's 12.1 source), so its frames offer none.
- `CDM:ApplyToBarNode` draws a Tracked Bars value on a TRB bar: `SetMinMaxValues(0, duration)` and `SetValue(remaining)`, two secrets the bar normalizes with no arithmetic in Lua. In two 30-second fights every value was secret and none was rejected, with Smooth on, and a marker anchored to the fill edge rode it (Live 12.1.5, 2026-11-13). So a bar fed from Tracked Bars keeps its End Cap and Smooth.
- An aura anywhere else is filled by TRB's [aura engine](Secret-Values#the-aura-engine), which finds the aura by spell ID on its own, whether or not the Cooldown Manager holds it.
- Ability cooldowns and charges come from `C_Spell.GetSpellCooldownDuration` and `C_Spell.GetSpellChargeDuration` duration objects, read by spell ID at `SPELL_UPDATE_COOLDOWN` and `SPELL_UPDATE_CHARGES` ([Cooldowns and Charges](Secret-Values#cooldowns-and-charges)). For abilities the Cooldown Manager is only the picker, so a Not Displayed ability works like a displayed one.

## What Each Kind of Entry Can Drive

| Entry | Color Indicators | Buff Alerts (Audio Cues) | Custom Bars | Bar text |
| - | - | - | - | - |
| A buff on you | "<Name> is active" | Plays once when it becomes active, then stays silent until it ends | Duration, and Stacks when it stacks | The bar's `$abilityTime`, `$abilityStacks`, and `$abilityStacksMax` |
| Your debuff on an enemy, listed with the buffs | "<Name> is active" | The same, and plays again on switching to an enemy that has it from one that doesn't | Duration, filled from the target (`HARMFUL\|PLAYER`), and Stacks when it stacks | The same |
| A trinket buff (Live) | "<Name> is active" | The same as a buff | Duration, with a fill only from Tracked Bars, since it has no spell of its own | The same |
| The combat potion buff (Live) | "<Name> is active", with the potion caveat | The same as a buff | Duration, like a trinket buff | The same |
| An ability (Essential, Utility, or Not Displayed) | No; a Threshold Line source covers a line's states, such as On Cooldown | No | Cooldown, or Charges and Recharge | The same |

- Custom Color Indicators and Buff Alerts from the Cooldown Manager have one condition: the entry is active. A Color Indicator row can add Not Active and Only In Combat. Each row is listed with the specialization's own indicators and takes the same priority, targets, and colors.
- Custom Bars on a buff draw the Tracked Bars value when the buff is in Tracked Bars, and use the aura engine anywhere else, which costs the End Cap and Smooth. The bar's options say which one applies.
- Custom Bars on an ability read `C_Spell`, so they keep working whether or not the ability is displayed, or the Cooldown Manager is shown at all.

On Live, some specializations' own bars, bar text variables, and audio cues also read the Cooldown Manager, on Death Knight, Evoker, Mage, Shaman, Warlock, and Warrior. The options mark each with a CDM badge ("Needs the Cooldown Manager"), and the Bar Text Variables panel has a C column for it ([Bar Text Variables](Bar-Text-Variables#variable-properties)). No Forever class module reads it.

Edit Mode can also anchor any bar to a viewer: its Anchor To setting offers CDM - Essential Cooldowns, CDM - Tracked Buffs, CDM - Utility Cooldowns, and CDM - Tracked Bars on Live and Forever.

## What It Can't Do

- Icon viewers can't fill bars. On Live 12.1 (2026-08-16, Ebon Might in Tracked Buffs) every route failed. Only Tracked Bars has a subtracted remaining time; icon frames have no bar. `GetCooldownTimes` returns secret start and duration, which can't be subtracted, and `SetCooldownFromDurationObject` has no getter. The `C_UnitAuras` duration getters refuse the secret `auraInstanceID` from the aura record. A duration object built in Lua rejects secret spans. TRB fills such a bar from the aura engine instead, or from Tracked Bars.
- Time text from the viewers is Blizzard's. The countdown string is secret, can't be parsed, follows Blizzard's formatting instead of TRB's Timer Precision, and is empty while that viewer's timers are off. A Custom Bar on a Cooldown Manager buff shows that string from either viewer. A specialization's variable formats a Tracked Bars remaining time itself, but that is a bare secret number, so it gets one format, with the below-threshold precision.
- A remaining time can't drive an Ending color or any comparison. An Ending color is a `remaining <= window` test, and the Tracked Bars value is a bare secret number with no engine object to evaluate a curve against. A buff that needs an Ending color is timed in Lua from its cast instead, with its spell description parsed where a secret changes its duration, and the Cooldown Manager only shows its time as text. For the same reason, bar text comparisons on a Cooldown Manager variable show `{INVALID IF/ELSE LOGIC}`, while bare checks work.
- No aura effect values: the aura record's `points` never resolved.
- Only what the player placed, in a viewer that's shown, for the played specialization. TRB never adds entries to the player's layout.
- Potion switches go unnoticed until something refreshes Blizzard's data.

## Finding Charges and Stacks

The Custom Bars picker offers only the kinds the client confirms for an entry, so the player never types a maximum:

| Question | Source | Notes |
| - | - | - |
| Does the ability have charges? | `C_Spell.GetSpellCharges(id) ~= nil`, or the layout's `charges` flag | Offers Charges and Recharge. |
| Does it have a cooldown? | `GetSpellBaseCooldown(id) > 0` | Offers Cooldown. A charge spell reads 0 here, and an ability with neither isn't offered. |
| How many charges? | `C_Spell.GetSpellCharges(id).maxCharges` | Plain in combat. |
| Is it off the GCD? | `GetSpellBaseCooldown`'s second return is 0 | Marks the cooldown tracker `offGcd`, since such a spell never reads `isOnGCD == false` at its cast. |
| Which spell does it cast? | `C_Spell.GetOverrideSpell(spellID)` | A talent can replace the ability. The bar reads and names the replacement, resolved again after talent changes. |
| Does the buff stack, and how high? | `C_Spell.GetSpellMaxCumulativeAuraApplications(auraId)` above 1 | Offers Stacks. It reads 0 for a buff that doesn't stack, and for Ignore Pain, whose applications carry its absorb, which keeps it off the Stacks list. Secret in combat. |
| Which spell is the aura? | `CDM:GetAuraSpellIds`: linked spell IDs first, then the override, then the entry's spell | The first ID also picks the side: `C_Spell.IsSpellHarmful` means a debuff on the target. |

The probe behind these numbers is in [Spell Data Reads](Secret-Values#spell-data-reads). A maximum is read whenever TRB rebuilds the bar's definition and saved on the bar as its last plain value, so a login in combat, when the maximum reads secret, still shapes the bar. The live count is the aura record's applications, written to the segments every tick because the viewer changes it without a signal: 0 unless the aura is up, and 1 for an aura that is up with no count.

## When the Cooldown Manager Is Off, Unavailable, or Not Ready

In the options:

- The Color Indicators "Buffs (CDM)" source and the Audio Cues "New Buff Alert" entry are grayed, with the [layout status](#layout-status) as their tooltip. Custom Bars lists no Cooldown Manager sources.
- When it is Unavailable or Disabled, existing custom Color Indicator rows show "Custom - Not Tracked" with the reason. When it is Not Ready, or on another specialization's panel, rows aren't judged at all, so a login before Blizzard builds its data doesn't mark every row Not Tracked.

At runtime, an entry is unknown when no usable viewer holds it or a read failed:

| Feature | When unknown |
| - | - |
| Custom Color Indicator | Off, and Not Active keeps it off too. |
| Buff Alert | Unchanged: it neither plays nor re-arms, so a viewer that hides mid-buff doesn't replay the alert when it returns. |
| Custom Bar on a buff | Its time and stacks text render the "Cooldown Manager value when unavailable" choice, as a Needs Cooldown Manager variable does, and it can't tell the buff is up, so it needs Always Show or another condition to be seen. Its fill still follows the buff through the aura engine when the entry has a spell. |
| Custom Bar on an ability | Unaffected: it reads `C_Spell`. |
| A specialization's Needs Cooldown Manager variable (Live) | Renders the "Cooldown Manager value when unavailable" choice in Global Options > Miscellaneous > Bar Settings: Nothing (the default), `??`, or Zero (0, 0.0, 00:00, etc.). Its bare check is false. |

The three states stay apart. A buff that is down is a known zero (or an empty time), a buff that is up shows its value, and an unknown one shows the unknown treatment. Bar text caches on the rendered string, not the value, since zero and unknown are both nil underneath.

## Diagnostics

- `/trb cdm` prints whether the Cooldown Manager is available, each viewer's state (exists, shown, usable inside the grace period, frames walked and indexed), every frame the index skipped and why, and each indexed spell's signals per source, as values or `SECRET`.
- `/trb cdm <spellId>` reports one spell across the three layers: TRB's index, the item frames that exist, and Blizzard's configured categories. The configured layer reads `GetCooldownViewerCategorySet`, so it shows Blizzard's defaults, not the player's layout.
- `/trb auraengine` reports each node's aura engine binding.
