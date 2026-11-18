# Secret Values: What We've Measured

On Live and Forever, World of Warcraft hides many values from addons as secret values. This page records what Twintop's Resource Bar (TRB) has measured about them in game: which APIs return secrets and when, what addon code can still do with one, and how TRB keeps its bars, colors, and text working anyway. It is written for other addon authors working under the same limits, and for TRB contributors.

Each finding names the flavor, the patch or build, and the date it was measured. A fact read from Blizzard's generated API documentation instead of measured says so. How TRB reads Blizzard's Cooldown Manager, which is the richest source of live secret values, is on [Cooldown Manager Integration](Cooldown-Manager-Integration).

## Contents

- [What a Secret Value Is](#what-a-secret-value-is)
- [Working With a Secret](#working-with-a-secret)
- [Measured Findings](#measured-findings)
- [How TRB Copes](#how-trb-copes)
- [Measuring It Yourself](#measuring-it-yourself)

## What a Secret Value Is

A secret is an ordinary Lua value (a number, string, boolean, or table) that the client marks as unreadable by addon code. An addon can hold it, pass it along, and hand it to some widget setters, but any operation that would let Lua learn what it holds raises an error. `issecretvalue(value)` and `issecrettable(table)` tell a secret from a plain value, and both return plain booleans.

| Flavor | Secrets | Notes |
| - | - | - |
| Live (12.1.x) | Yes | Contextual and per spell (below). |
| Forever (1.60.1) | Yes | The player's `UnitPower` and `UnitHealth` are secret even out of combat (1.60.1 beta; Mana read secret on 2026-11-05). Spell costs stay plain. Combo Points are plain: an early beta build marked them secret, and Blizzard fixed it by 2026-09-26. |
| Classic (1.15.9) | No | `issecretvalue` and `C_Secrets` exist, but the generated API docs carry no secret annotations (Forever's carry about 3,900), and a probe read health and power plain (2026-10-28). |
| TBC (2.5.6) | No | Its generated API docs are identical to Classic's. Not probed. |

TRB's flavor manifests declare this as `secretValues` (read as `TRB.Flavor.secretValues`). Where it is false, bar text marks nothing secret.

### When Values Turn Secret

Blizzard's generated API documentation ties each secret return to a restriction predicate, such as `SecretWhenUnitAuraRestricted` (auras), `SecretWhenCooldownsRestricted` (`C_Spell.GetSpellCooldown` and `C_Spell.GetSpellCharges`), `SecretWhenTotemSlotSecret` (totems), `SecretWhenUnitStatsRestricted` (`UnitAttackSpeed` and `GetMeleeHaste`), and `SecretWhenUnitPowerRestricted` (`UnitPower`). The 12.1 documentation lists the restriction states as combat, a boss encounter, a Mythic+ keystone (the whole active key, even between pulls), and a PvP match (the whole match). A dungeon or raid out of combat and outside an encounter stays plain. This paragraph is read from the documentation; the findings below are measured.

Secrecy is also per spell. `C_Secrets.GetSpellAuraSecrecy(spellID)` answers NeverSecret, AlwaysSecret, or ContextuallySecret, and `C_Secrets.ShouldSpellAuraBeSecret(spellID)` says whether a spell's aura is secret right now. TRB branches on `C_Secrets.ShouldAurasBeSecret()` and `C_Secrets.ShouldUnitSpellCastingBeSecret(unit)`, which return plain booleans, and the totem probe read `ShouldTotemSlotBeSecret(slot)` and `ShouldTotemSpellBeSecret(spellID)` plain too.

Measured examples of per-spell secrecy:

- Live 12.1 PTR, 2026-07-25: Power Word: Shield's Cooldown Manager values stayed plain in combat while Mind Blast's went secret.
- Live: some player auras still read back plain through `C_UnitAuras` in combat, such as Enhancement's Maelstrom Weapon (344179).
- Forever 1.60.1, November 2026: `ShouldSpellAuraBeSecret` was false for all 24 stack and charge auras tested out of combat, and true for all of them in combat. None of them is exempt.

## Working With a Secret

### Taint Is the Barrier

The errors name taint, not the secret. Two measured on Live 12.1 (2026-08-14, Augmentation Evoker):

- `curve:Evaluate(secret)`: `Secret values are only allowed during untainted execution for this argument.`
- `secret - 1`: `attempt to perform arithmetic on upvalue 'remaining' (a secret number value, while execution tainted by 'TwintopInsanityBar')`

Blizzard's own untainted code can compare and evaluate secrets; addon code can't. So addon code gets results only from APIs where the engine owns the value and does the work: the addon hands in a curve, a formatter, or two colors, and gets back something only a widget can use. The evaluators TRB uses:

| Evaluator | What the engine owns |
| - | - |
| `UnitPowerPercent(unit, powerType, unmodified, curve)` | The unit's power |
| `UnitHealthPercent(unit, usePredicted, curve)` | The unit's health |
| `DurationObject:EvaluateRemainingDuration(curve)`, `:IsZero()`, `:GetRemainingDuration()`, `:FormatRemainingDuration(formatter)` | The duration |
| `C_CurveUtil.EvaluateColorFromBoolean(value, colorA, colorB)` | The boolean |

A bare secret number, such as a Cooldown Manager bar's remaining time or `C_Spell.GetSpellCastCount`, has no engine object behind it, so no curve or formatter can reach it.

### What Works

All of these accept a secret from addon code. "Totem probe" is Live 12.1.5.70575 on 2026-10-30, where every call ran on six occupied totem slots in combat with no Lua error (its widgets were invisible, so nothing was checked by eye).

| Call | Measured |
| - | - |
| `StatusBar:SetMinMaxValues(0, secret)` and `SetValue(secret)` | Totem probe. Also two 30-second fights writing Cooldown Manager bar values with `Enum.StatusBarInterpolation.ExponentialEaseOut`: 497 and 486 values, every one secret, none rejected (Live 12.1.5, 2026-11-13). |
| `StatusBar:SetTimerDuration(durationObject, interpolation, direction)` with an engine-built object holding secrets | Totem probe (`GetTotemDuration`); enemy casts (`UnitCastingDuration`, Live, July 2026). |
| `Cooldown:SetCooldownFromDurationObject(durationObject)` | `OnCooldownDone` fires at the true end, in and out of combat (Live 12.1.5, 2026-10-27). |
| `string.format("%.1f", durationObject:GetRemainingDuration())` into `FontString:SetText` | Totem probe; enemy casts, where the text ticked down each frame. |
| `durationObject:FormatRemainingDuration(formatter)` | Totem probe, with `C_StringUtil.CreateSecondsFormatter()`. TRB ships it with `C_StringUtil.CreateNumericRuleFormatter()`. |
| `C_DurationUtil.CreateDurationTextBinding()` with `SetFontString` and `SetDuration` | Totem probe. |
| `Texture:SetVertexColor(durationObject:EvaluateRemainingDuration(colorCurve):GetRGBA())` | Totem probe; TRB's threshold line cooldown windows, in combat. |
| `Region:SetAlphaFromBoolean(durationObject:IsZero())` | Totem probe. |
| `Texture:SetTexture(secretIcon)` and `FontString:SetText(secretName)` | Totem probe; enemy casts. |
| `C_Spell.GetSpellInfo(secretSpellId)` | Accepts the secret and returns a secret name, icon, and cast time (Live, July 2026). |
| `C_CurveUtil.EvaluateColorFromBoolean(secretBoolean, a, b)` into a color setter | Enemy cast interruptible color (Live, July 2026). |
| `AbbreviateNumbers(secret, data)` and `BreakUpLargeNumbers(secret)` | Shipped for secret resource and health text. |
| `secret ~= nil` | Returns a plain boolean. Shipped in TRB's Cooldown Manager reads. |
| Anchoring a region to a texture whose size a secret set, such as a bar's fill texture | A marker anchored to the fill edge rode it while the value was secret (Live 12.1.5, 2026-11-13). |

### What Fails

| Operation | What happens | Measured |
| - | - | - |
| Arithmetic | The error above. | Live 12.1, 2026-08-14 |
| `ColorCurve:Evaluate(secret)` | Untainted only, the error above. | Live 12.1, 2026-08-14 |
| `if secret then` on a secret boolean | Throws. | `UnitAuraUpdateInfo.isFullUpdate`, Live 12.1, 2026-10-11 |
| `pairs(secretTable)` | `table expected, got secret` | `UNIT_AURA` payload, 12.1 PTR, July 2026 |
| Comparing to a number (`==`, `<`, and the rest) | Raises an error rather than returning false, so TRB's ID checks test `issecretvalue` first. | Code |
| Using a secret as a table key | TRB never does: a secret spell ID is dropped before it can key a table. | Code |
| Filling a duration object yourself: `C_DurationUtil.CreateDuration()` then `SetTimeSpan`, `SetTimeFromStart`, or `SetTimeFromEnd` with secrets | Untainted only. An empty object binds to `SetTimerDuration`, so the object isn't the problem; the secret inputs are. | 12.1 PTR, 2026-07-26 |
| A `C_UnitAuras` call given a secret `auraInstanceID`, or `C_UnitAuras.GetAuraSlots` while auras are secret | `Auras cannot be accessed when secret while tainted by 'TwintopInsanityBar'` | 12.1 PTR, 2026-07-26; Live 12.1, 2026-08-16 |
| Reading a region an aura button drives (`FontString:GetText`, `StatusBar:GetTimerDuration`) | `Attempt to access forbidden object` | Live 12.1, 2026-08-16 |
| A duration object's getters in combat | `IsZero`, `HasExpired`, `GetRemainingDuration`, and curve results all return secrets: a plain curve doesn't make a plain result. | Live 12.1.5, 2026-10-27 |
| Parsing a secret string | There are no characters to match. TRB's string parsers return nil for one. | Code |
| `table.concat` with a secret string | Rejected. The probe addon reports secrets by type only for this reason. | Probe addon |

Visibility can't follow a secret through `Show` and `Hide`, which take no value. Alpha can: `SetAlphaFromBoolean`, or the alpha of a color a curve returned.

Calling Blizzard's own code from addon code runs it tainted, where its comparisons on secrets error. TRB's Cooldown Manager reader never calls a viewer item's setters or refresh methods for this reason.

## Measured Findings

### Cooldowns and Charges

Measured on Live 12.1.5 (2026-10-27) with a temporary `/trb cdprobe` diagnostic, Outlaw Rogue on a target dummy, unless noted.

| Read | Out of combat | In combat |
| - | - | - |
| `C_Spell.GetSpellCooldown`: `startTime`, `duration` | Plain | Secret |
| `C_Spell.GetSpellCooldown`: `isActive`, `isOnGCD` | Plain | Plain, at every event |
| `C_Spell.GetSpellCooldownDuration(id, ignoreGCD)` | Plain. `EvaluateRemainingDuration` with an identity curve read 44.90 against a true end of 44.97. | `HasSecretValues()` is true. Its getters and curve results are secret. |
| `C_Spell.GetSpellCharges`: `isActive` (recharging) and `maxCharges` | Plain | Plain (`maxCharges` confirmed on 2026-11-13) |
| `C_Spell.GetSpellCharges`: `currentCharges` | Plain | Secret |

`isOnGCD` has three states, and only one of them means the spell's own cooldown started:

| `isOnGCD` | Meaning |
| - | - |
| `true` | The global cooldown. At a cast, the first `SPELL_UPDATE_COOLDOWN` naming the spell reads `isActive` true and `isOnGCD` true. The event of a reduction that finishes a cooldown also reads true, and reads of the spell during other spells' events turn true at its end. |
| `false` | The spell's own cooldown. The second event naming the spell, in the same frame as the first, reads false. A charge spell reads false once it has no charges left, in or out of combat. |
| `nil` | Says nothing. Reductions mid-cooldown read nil, as do reads of the spell during other spells' events. A state that is only the GCD can read nil too: Feint with charges left read `isActive` true, `isOnGCD` nil, duration 1. |

So `isOnGCD ~= true` mistakes a GCD for a cooldown; a real start is `isOnGCD == false`. `GetSpellCooldownDuration(id, true)` still returned Feint's 1-second GCD with charges left, so `ignoreGCD` doesn't hide that state.

Spells off the global cooldown never read false (Live 12.1.5, 2026-11-11, Brewmaster Monk): Fortifying Brew, with no charges, read `isActive` true and `isOnGCD` nil at its cast and at every reduction. Off-GCD spells never read the GCD as active either: Purifying Brew stayed inactive while an on-GCD spell read `isOnGCD` true. TRB marks such spells `offGcd`, from its spell data or from `GetSpellBaseCooldown`'s second return (the spell's GCD, 0 for none).

Events:

- `SPELL_UPDATE_COOLDOWN` in combat came about 3.7 times a second, up to 8 in one frame. Every spell ID was plain. Events with no spell ID: none in two 40-second fights, one in a 5-second fight.
- Each cooldown reduction (Restless Blades) fires an event naming the reduced spell.
- The payload's category is no use as a filter: Roll the Bones' category matched 102 events for other spells in one fight.
- `SPELL_UPDATE_CHARGES` fires on every spend and every return, in and out of combat.

No event marks a cooldown's natural end; Blizzard's Cooldown Manager says so in a comment and watches a Cooldown widget instead. A hidden Cooldown frame loaded with `SetCooldownFromDurationObject` fires `OnCooldownDone` at the true end, in and out of combat: 0.01 to 0.07 seconds before the measured end for Roll the Bones, Kidney Shot, and a Feint GCD. Its traps:

- A loaded duration object never changes. After reductions cut Roll the Bones' cooldown to about 15 seconds, a frame loaded once fired at the original end, 29.05 seconds late. Reload it at each reduction's event.
- A frame loaded with a zero span never fires. One loaded after the reduction that finished the cooldown never fired, so that event (`isOnGCD` true) has to end the cooldown itself.
- `CooldownFrameTemplate` anchors itself to fill its parent, and loading a cooldown shows the frame. An invisible end widget needs `ClearAllPoints`, a size, alpha 0, and swipe, edge, bling, and countdown numbers off.
- Anchoring a frame to `WorldFrame` errors in 12.x: `SetPoint would result in anchor family connection`.

TRB's [`ThresholdCooldowns.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/ThresholdCooldowns.lua) applies all of this: it reads a tracked spell only in a `SPELL_UPDATE_COOLDOWN` or `SPELL_UPDATE_CHARGES` naming it. `isOnGCD == false` (or any active read for an `offGcd` spell not yet on cooldown) starts the cooldown and loads its end widget. `isActive` false ends it, and so does `true` (for a charge spell, anything but `false`), except in the same frame as the start. `nil` re-reads it a frame later and reloads the widget. An event with a secret spell ID updates every tracked cooldown, like one with none. Nothing polls.

### Spell Data Reads

Live 12.1.5, 2026-11-13, Shadow Priest:

| Spell | Max stacks, out / in combat | Charges, out / in combat | Base cooldown |
| - | - | - | - |
| Devastating Power (stacking buff) | 20 / secret | none | 0 |
| Twist of Fate (buff, doesn't stack) | 0 / secret | none | 0 |
| Tentacle Slam (2 charges) | 0 / secret | 2 of 2 / secret of 2 | 0 |
| Halo (cooldown) | 0 / secret | none | 60,000 ms |

Max stacks is `C_Spell.GetSpellMaxCumulativeAuraApplications`, charges `C_Spell.GetSpellCharges`, and base cooldown `GetSpellBaseCooldown`.

- Read max stacks out of combat and keep it. 0 means the aura doesn't stack.
- A charge spell's base cooldown is 0, so "has a cooldown" is `GetSpellCharges(id) ~= nil or GetSpellBaseCooldown(id) > 0`.

Outside this probe, `C_Spell.GetSpellCastCount` returns a bare secret number in combat; TRB's Blood Death Knight Bone Shield bar reads its stacks from it.

### Range

Live 12.1.5, 2026-10-27, Kidney Shot (408):

- `C_Spell.IsSpellInRange` read plain: nil with no target, a friendly target, or a dead enemy, in and out of combat, and true for a live enemy. Helpful or rangeless spells (Roll the Bones, Feint) read nil for every target.
- `SPELL_RANGE_CHECK_UPDATE` (turned on per spell with `C_Spell.EnableSpellRangeCheck`) fires in the same frame as a target change when validity or range changes. For an invalid target its `checksRange` is false, and `isInRange` means nothing. It doesn't fire between two invalid targets, such as a dead enemy to none.

TRB caches each spell's answer, updates it from the event, treats nil as "no valid target", and counts a spell with no range as in range, as the Cooldown Manager shows it.

### Totems

Live 12.1.5.70575, 2026-10-30: five probe runs on Restoration and Elemental Shaman and Shadow and Discipline Priest (Voidweaver). Out of combat every read was plain, a slot's spell ID matched its cast (Healing Stream, 5394), and durations included talents. In combat:

| Read | Empty slot | Occupied slot |
| - | - | - |
| `GetTotemDuration(slot)` | `nil` (the docs say it can't be) | A duration object, `HasSecretValues()` true |
| `GetTotemTimeLeft(slot)` | Plain 0 | Secret |
| `GetTotemInfo(slot)` | All seven values secret | All seven values secret |
| `C_Secrets.ShouldTotemSlotBeSecret(slot)` | false | true |

- Occupancy is plain: test `GetTotemDuration(slot) == nil`. A false `ShouldTotemSlotBeSecret` doesn't make `GetTotemInfo` safe to compare; test `issecretvalue(haveTotem)`.
- `GetNumTotemSlots()` is 8 on Live, and a summon takes the lowest free slot. Blizzard's `TotemFrame` shows at most 4 (`MAX_TOTEMS`).
- Every display call in [What Works](#what-works) accepted a secret totem.
- At the pull, inside the combat-start dispatch, an occupied slot read plain ("Healing Stream Totem 13.6s"). On the next frame it read secret. A Shadowfiend summoned in the pull's own frame read its name as nil.
- `PLAYER_TOTEM_UPDATE`:
  - Natural expiry fires it late, 0.10 to over 1.0 seconds after the end, with the slot already empty. A Cooldown widget loaded once from `GetTotemDuration` fired `OnCooldownDone` at the exact end every time (18.00, 30.00, 3.00, and 5.90 seconds).
  - A dismiss fires it at once.
  - A summon's update came after `UNIT_SPELLCAST_SUCCEEDED` in the same frame, or up to about 0.2 seconds later.
  - Extensions fire it (Inescapable Torment, Darkening Horizon), usually before `UNIT_SPELLCAST_SUCCEEDED` in the same frame, with every field still secret.
  - Totemic Projection fires none.
- The first duration object loaded never moves, but a fresh one does: each Inescapable Torment hit moved the end 0.66 to 0.68 seconds, and Entropic Rift's ended 4.93 seconds past its first object. Re-fetch and rebind on every update.
- A pet can outlive its object's end and still be extended: a Shadowfiend's end fired, a Mind Blast 0.37 seconds later found it with time left, and the slot emptied 1.28 seconds after the first end.
- Earth Elemental's slot reports the summon (188616, Greater Earth Elemental), not the cast (198103). Entropic Rift always takes slot 4.

Forever and Classic weren't probed. None of this supports a comparison, so a secret totem can't drive an Ending Color Indicator, a threshold line, or a sort. The user side is on [Totems](Totems).

### Player Auras and UNIT_AURA

- 12.1 PTR, July 2026: the player's whole `UNIT_AURA` payload is secret: `isFullUpdate`, `addedAuras`, `updatedAuraInstanceIDs`, and `removedAuraInstanceIDs`. `pairs()` on its tables errors.
- Live 12.1, 2026-10-11 (Retribution Paladin): `if info.isFullUpdate then` throws in combat. Guard every field with `issecretvalue` or `issecrettable` before any test.
- Live 12.1, 2026-08-17 (Fingers of Frost, 44544): `C_UnitAuras.GetPlayerAuraBySpellID` returns readable `applications`, `expirationTime`, and `duration` out of combat, and plain `nil` in combat, not a secret. Both were logged within the same second as combat began. A nil in combat doesn't mean the buff is down.
- Forever 1.60.1, 2026-11-17 (Inner Fire): a read at `PLAYER_ENTERING_WORLD` right after a zone's loading screen returned nil for a buff that was up. A read a moment later found it.
- Classic and TBC: aura data and the `UNIT_AURA` payload are plain.

### Enemy Casts

Target and focus casts, Live, July 2026, unless noted:

- `UnitCastingInfo(unit)` on an enemy returns 11 values, all secret except the 6th (`isTradeSkill`), 10th, and 11th. `notInterruptible` (the 8th) is a secret boolean. `UnitChannelInfo` returns nothing during a cast.
- `C_Secrets.ShouldUnitSpellCastingBeSecret(unit)` is a plain boolean, true for the enemy casts probed. TRB captures it at each cast's start.
- `UnitCastingDuration(unit)` is callable from addon code. Its object has `HasSecretValues()` true, and `GetRemainingDuration` returns live secret seconds. `UnitChannelDuration` and `UnitEmpoweredChannelDuration` work the same way.
- `notInterruptible` reads false for friendly casts that can't be interrupted, so color for interruptibility only on enemies.
- Empowered casts: `isEmpowered` and the stage count are plain. `UnitEmpoweredStagePercentages(unit)` returned plain fractions on a cast whose times were all secret, so stage marks can still be placed. `UnitEmpoweredStageDurations` returns secret duration objects, which can't place anything.

The end events, Live 12.1, 2026-08-06, against a raid boss:

- A hardcast on a secret enemy often fires no `UNIT_SPELLCAST_STOP`. It ends with `UNIT_SPELLCAST_SUCCEEDED`, 3.00 seconds after START for a 3-second cast.
- Channels get `UNIT_SPELLCAST_CHANNEL_STOP` reliably.
- `UNIT_SPELLCAST_STOP` also arrives with nothing casting, and again right after every `UNIT_SPELLCAST_INTERRUPTED`.
- Some hardcasts get neither SUCCEEDED nor STOP, and `UNIT_SPELLCAST_FAILED` and `UNIT_SPELLCAST_FAILED_QUIET` didn't fire for the target either. This is unresolved.
- For the player's own casts, STOP is reliable.

TRB's target and focus cast bars end a hardcast at SUCCEEDED (casts only: a unit can cast an instant while channeling) and ignore a STOP when nothing is tracked.

### Spell Descriptions

`C_Spell.GetSpellDescription(spellID)` returns plain, server-computed text in combat (Live 12.1, 2026-09-01). With 3 Spellfire Spheres banked, Arcane Surge (365350) read "For the next 17.4 sec": its 15 seconds plus Savor the Moment's 0.8 seconds per sphere. The sphere count itself can't be read in combat, so the description is the only route to the real duration.

- A description reflects the moment it's read. TRB samples Arcane Surge's at `UNIT_SPELLCAST_START`, at each player `UNIT_AURA` during the cast, and at `UNIT_SPELLCAST_SUCCEEDED`, and keeps the longest.
- `TRB.Functions.String:ParseDurationSeconds` keeps the decimal part and anchors on the client's own seconds unit, built from `SPELL_DURATION_SEC`. It allows a non-breaking space (frFR, ruRU) or no space (zhCN, koKR) between value and unit, and requires a word boundary after a bare `s` unit, so "5 s" in "5 sorts" (esES, itIT, ptBR, and frFR) doesn't match. Its siblings `ParseFirstNumber` and `ParseLastNumber` treat `.` as a thousands separator, so they read "17.4" as 174.
- Protection Warrior reads a number from Shield Slam's description the same way.

### Swing Timers

| Flavor | Signal | Measured |
| - | - | - |
| Live | None. The 12.1 API docs and Blizzard's UI hold no swing event, `C_CombatLogSecure` is secure-only, and `UnitAttackSpeed` and `GetMeleeHaste` are `SecretWhenUnitStatsRestricted`. | Docs, 12.1.0 (69189), 2026-08-08; still none in 12.1.5 (70391) |
| Forever | `PLAYER_SWING(swingDuration, swingType)`, with a plain payload (2.091 and 2 for Auto Shot; 2.1 and 0 for melee). It fires for every swing of both hands, misses included; special attacks don't fire it. Auto Shot and Raptor Strike fire it in the same frame as their `UNIT_SPELLCAST_SUCCEEDED`. Swings land up to about 0.09 seconds after the reported length. `UnitAttackSpeed`'s main hand and ranged values read secret while attacking. | 1.60.1 beta, 2026-10-05 (Hunter); Rogue, November 2026 |
| Classic, TBC | No `PLAYER_SWING`. TRB registers `COMBAT_LOG_EVENT_UNFILTERED` and times swings from `SWING_DAMAGE` and `SWING_MISSED`. | Classic 1.15.9, 2026-10-28 (Main Hand and Ranged) |

Forever has no `CombatLogGetCurrentEventInfo` (1.60.1 beta, 2026-09-20). A Forever swing can't be paired with its result on the target, which drifted from 0.1 seconds after the swing event to before it.

### Other Signals

From the probe addon's logs, November 2026:

- Forever: `C_Spell.GetSpellInfo(id).castTime` and `C_Spell.GetSpellPowerCost(id)` are plain in combat and include talents and an active haste buff. Mind Blast read 1,304 ms: 4.0 seconds base, 2.5 seconds off from talents, then about 13% haste.
- Forever: `UNIT_COMBAT` on `"target"` carries the result (`CRITICAL`, `BLOCK_REDUCED`, and so on) but not its source. For instant melee abilities the result landed in the same frame as `UNIT_SPELLCAST_SUCCEEDED` (27 of 28); Throw's came about 1.1 seconds later.
- Live (Restoration Shaman): mana gains never appear as `UNIT_COMBAT` `ENERGIZE` (57 hits and 41 critical heals). They appear as `COMBAT_TEXT_UPDATE` `ENERGIZE` once the addon calls `C_CombatText.SetActiveUnit("player")`, with the amount and type secret.

## How TRB Copes

The overview is in [Addon Architecture Diagram](Addon-Architecture-Diagram#secret-values). The parts that matter to anyone writing the same kind of code:

### Guard, Then Decide

- Test `issecretvalue` (or `issecrettable`, then each field) before any comparison, test, or table key. Spell IDs pass through `TRB.Functions.Number:IsPlainNumber` before they key anything; a secret one is treated like a missing one.
- Keep "unreadable" apart from "absent". `ParseBuffData` in [`Snapshot.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Classes/Snapshot.lua) returns an `isSecret` flag, and callers leave their event-driven state alone on it instead of resetting the buff. Only an aura that is really gone resets it.

### Track From Events

Most of what TRB shows for a buff or proc comes from events, which stay plain, rather than from aura reads:

- The player's `UNIT_SPELLCAST_SUCCEEDED` spell IDs are plain, so a cast starts a timer or adds a stack, with durations and maximum stacks from the spell's definition.
- `SPELL_ACTIVATION_OVERLAY_GLOW_SHOW` and `HIDE` mark procs with no readable aura.
- Spell descriptions supply values a secret would otherwise hide (above).
- Each player `UNIT_AURA` is treated as "something changed": TRB queues one re-read of its tracked buffs 0.02 seconds later, which keeps readable auras current and leaves secret ones alone.
- Out of combat, while `C_Secrets.ShouldAurasBeSecret()` is false, a hand-tracked buff copies its real stacks and time from the aura (`SnapshotBuff:SyncCustomFromPlayerAura`), which corrects any drift.

### Display-Only Bar Text

Bar text variables that can hold a secret carry the Secret property ([Bar Text Variables](Bar-Text-Variables#variable-properties)). Their values reach the text only through `string.format` into `TRB.Data.lookup`, which ends in `FontString:SetText`. They never go into `TRB.Data.lookupLogic`, the table the conditional engine compares; the engine also turns any secret it finds there into false. A bare check such as `{$ebonMightTime}[...]` reads a plain boolean the specialization supplies instead, so it works on a secret variable, while a comparison such as `{$ebonMightTime > 5}` shows `{INVALID IF/ELSE LOGIC}`. The pipeline is on [Bar Text Processing System](Bar-Text-Processing-System).

### Duration Text

`TRB.Functions.BarText:DurationTimerPrecision(durationObject)` formats a duration object's time through `FormatRemainingDuration`, with a `C_StringUtil.CreateNumericRuleFormatter()` built from the Timer Precision settings (Global Options > Miscellaneous > Timer Precision): one precision below the threshold, another above it, and `m:ss` from 60 seconds when "Show times of a minute or more as m:ss" is checked, with each part rounded down so the seconds never read 60. The engine picks the breakpoint, so a secret time still gets the right precision. A bare secret number has no object, so `TimerPrecision` formats it once with the below-threshold precision, in seconds. Each client's API docs list `FormatRemainingDuration`, `GetTotemDuration`, and `CreateNumericRuleFormatter`, so the same path runs on all four flavors.

### Fills and Counts

- Put the scale on the maximum: `SetMinMaxValues(0, total)` and `SetValue(remaining)` draw a correct fill from two secrets with no arithmetic.
- Bind engine duration objects with `SetTimerDuration`; the fill animates on its own between ticks.
- A count drawn as segments uses stepped nodes: node `i` spans `i - 1` to `i`, every node gets the same secret count, and each widget clamps it.
- A bar whose count is secret (Bone Shield's `GetSpellCastCount`, a charge count) is flagged `usesSecretValue`: its custom thresholds use static colors, and a segmented one has no End Cap, since which segment is the highest can't be known.

### Colors From Curves

- Resource and health colors come from color curves passed to `UnitPowerPercent` and `UnitHealthPercent`.
- Ending colors on the Totems bar come from `EvaluateRemainingDuration` with a curve that switches at the Ending window.
- A threshold line's cooldown window uses the same call: its color, and an alpha from that color that keeps the line hidden until the cooldown enters the window.
- The enemy cast bar's interruptible color comes from `EvaluateColorFromBoolean`.

### Gated Range Overlays

No curve can recolor a bar by value range when the value is a bare secret. [`OverlaySlot:CreateRangeOverlays`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Classes/OverlaySlot.lua) does it with geometry, for Arcane Mage's Arcane Salvo bar:

- A clip frame runs from the bar's inner edge to its own fill texture, so its extent is the filled part and follows it every frame.
- Each range has a gate StatusBar covering the clip, with `SetMinMaxValues(start - 0.5, start)`, fed the secret count. Below the range's start its fill is empty; at or above it the fill is full, so the whole filled part takes the range's color. The widget does the comparison and never hands the number back.
- Each gate sits in a shutter frame that starts at the fill edge of an invisible, full-width copy of the next range's gate, so a gate is cut away wherever a higher range is open, and only the highest open range paints.

### The Aura Engine

An aura's secret duration can't be read or handed to a timer, but a Blizzard aura button may hold one. [`AuraEngine.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/AuraEngine.lua) gives a bar node an invisible button from a `CustomAuraContainerTemplate` aura container whose slot is filtered to the aura's spell IDs (`includeSpellIDs`). Inside the slot's `initializeFrame` callback it binds the button's own StatusBar with `SetDurationBar` (remaining time), copies the node's texture and colors, and insets it by the border. From then on the game writes the fill, secret or not. It matches by spell ID on the player (`HELPFUL`) or the target (`HARMFUL|PLAYER`), so it doesn't need the Cooldown Manager.

What it costs, as found in game on Live 12.1 in August 2026:

- The button's regions can't be read back (`Attempt to access forbidden object`), so the fill is display only: no time text from it, no End Cap, and no Smooth, and nothing of TRB's may anchor to its fill texture.
- Bindings and anchors can only be set inside the initialize callback, so a changed look builds a new container. TRB caches containers per look, up to 32 per node.
- A slot can't be removed, so TRB parks one by filtering it to spell ID 0.

Live builds after 68675 can create aura containers in combat (`TRB.Flavor.auraContainersInCombat`). Forever doesn't declare that, so there TRB waits for combat to end before creating one. The Ebon Might, Enrage, and Elemental Blast buff bars (Live) use the engine, as do Custom Bars that track a Cooldown Manager buff outside Tracked Bars (Live and Forever).

## Measuring It Yourself

TRB answers new secret questions in game, with a short-lived diagnostic and one real cast, before building on them.

- [`TRBForeverProbe`](https://github.com/Twintop/TwintopInsanityBar/blob/main/build/forever-probe/TRBForeverProbe/TRBForeverProbe.lua) is a standalone addon that loads on every client. Junction or copy `build/forever-probe/TRBForeverProbe` into the client's AddOns folder. `/trbprobe` records the client, character, talents, power, spell ranks, secrets (`issecretvalue` on the player's power and health), the systems TRB touches, character sheet stats, swing timer APIs, and which of TRB's globals the client lacks. Every probe runs in `pcall`, so a missing API is itself a finding, and secrets are reported by type only. Results open in a window to copy from, since saved variables didn't persist on the Forever beta.
- Its logs each answer one tracking question; run one to start it and again to stop: `/trbprobe hits` (charge buffs against hits taken), `swings` (swings against the target's results), `auras` (which stack and charge auras are secret right now, without reading any aura), `crits` (each cast paired with its result on the target), `mana` (what a resource gain looks like), `swing` (every swing-related event), and `casttime <spell id>` (every cast time and cost a spell reports).
- In TRB itself, `/trb cdm` and `/trb cdm <spellId>` report what the Cooldown Manager reader sees, plain or secret, and `/trb auraengine` reports each node's aura engine binding.
