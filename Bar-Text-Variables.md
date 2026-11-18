# List of Bar Text Variables

Every bar text variable and icon in Twintop's Resource Bar, for each game it supports:

| Short name | Game |
| - | - |
| Live | World of Warcraft: Midnight |
| Forever | World of Warcraft: Forever |
| Classic | World of Warcraft Classic (Vanilla Era) |
| TBC | The Burning Crusade Classic (Anniversary) |

Each game is its own download, so a specialization only ever sees its own game's variables. Live has 40 specializations; Forever, Classic, and TBC have one per class, named after the class.

In game, the Bar Text Variables panel beside the bar text editor lists the variables of the specialization you are editing, with the same properties as the tables below. Its **+** button inserts one into the text.

## Contents

- [How Bar Text Variables Work](#how-bar-text-variables-work)
- [Shared Variables](#shared-variables)
- [Live (World of Warcraft: Midnight)](#live-world-of-warcraft-midnight)
- [Forever (World of Warcraft: Forever)](#forever-world-of-warcraft-forever)
- [Classic (World of Warcraft Classic)](#classic-world-of-warcraft-classic)
- [TBC (The Burning Crusade Classic)](#tbc-the-burning-crusade-classic)

## How Bar Text Variables Work

### Value Variables (`$variable`)

Prefixed with `$`. Each variable is replaced with its current formatted value. Example: `$insanity / $insanityMax` might render as `78 / 100`. Times follow the Timer Precision settings: decimal places below and above a threshold, and optionally minutes and seconds (`m:ss`) from one minute up.

### Icon Variables (`#icon`)

Prefixed with `#`. Displays the icon of the associated spell or ability inline. Two patterns show any icon:

- `#item_ITEMID_`: any item's icon by item ID (e.g., `#item_18609_`)
- `#spell_SPELLID_`: any spell's icon by spell ID (e.g., `#spell_2691_`)

### Formatting Codes

| Code | Result |
| - | - |
| `\|\|n` | A new line. Pressing Enter in the editor does the same. |
| `\|\|cAARRGGBB` ... `\|\|r` | Colors the text between them (alpha, red, green, and blue, in hex) |
| `%%` | A literal percent sign |

### Variable Properties

The **Type** and **Notes** columns describe how a variable behaves in conditions:

| Property | Meaning |
| - | - |
| Type | The kind of value a condition sees: Boolean (`true` or `false`), Integer, Number, or Text. |
| Alias for `$x` | Another name for `$x`, with the same value. Aliases aren't listed in the options, but work in bar text. `$resource` and `$resourceMax` always alias the specialization's main resource. |
| Not listed in the options | Works in bar text, but the Bar Text Variables panel doesn't show it. |
| **Logic only** | Renders nothing on its own. Use it inside a `{...}` condition. |
| **Secret** | On Live and Forever, the game can hide this value from addons, mostly in combat. It still displays, but it can't be compared or used in math. Classic and TBC have no secret values. |
| No comparisons | The value is text that conditions can't compare. |
| Needs Cooldown Manager | The value is read from Blizzard's Cooldown Manager (Live and Forever), so the ability it tracks must be in one of the Cooldown Manager's viewers. Otherwise it shows what the "Cooldown Manager value when unavailable" option in Global Options picks: nothing (the default), `??`, or zero. |

### Conditional Syntax

Bar text supports conditions in curly braces, followed by the text to show in square brackets:

| Pattern | Description | Example |
| - | - | - |
| `{$VAR}[text]` | Show `text` when `$VAR` is true | `{$inCombat}[In Combat for $inCombatTime]` |
| `{$VAR}[true text][false text]` | If/else: show one branch or the other | `{$inCombat}[Combat][Out of combat]` |
| `{!$VAR}[text]` | NOT: show `text` when `$VAR` is false | `{!$inCombat}[Not in combat]` |
| `{$A&$B}[text]` | AND: both must be true | `{$inCombat&$earthShockUsable}[ES Ready!]` |
| `{$A\|$B}[text]` | OR: at least one must be true | `{$starsurgeUsable\|$starfallUsable}[Spender ready]` |
| `{!$A&($B\|$C)}[text]` | Grouping with parentheses | |
| `{$resource*2>=$resourceMax}[text]` | Arithmetic and comparisons | `{$runicPower>=80}[DUMP]` |

- Comparisons: `=` or `==`, `!=` or `~=`, `>`, `>=`, `<`, and `<=`. Arithmetic: `+`, `-`, `*`, and `/`. Conditions aren't case sensitive.
- A variable alone (or joined only by `!`, `&`, `|`, and parentheses) is a **bare check**: it asks whether the variable has a value right now, such as a buff being up, a cast running, a charge recharging, or a totem in its slot. Next to a comparison or arithmetic, the variable's value is used instead. Bare checks work on secret variables too.
- Conditions nest inside either branch: `{$A}[A is true {$B}[and B too][but not B]][A is false]`.
- A condition that can't be evaluated, such as a comparison on a secret value, shows `{INVALID IF/ELSE LOGIC}`.

---

## Shared Variables

These are available to every specialization of the games listed in each row's **Games** column.

### Shared Icons

| Icon | Description | Games | Notes |
| - | - | - | - |
| `#casting` | The icon of the resource generating/spending spell you are currently hardcasting | All |  |
| `#targetCasting` | Icon of the spell your target is currently casting. | All |  |
| `#focusCasting` | Icon of the spell your focus is currently casting. | All |  |
| `#petCasting` | Icon of the spell your pet is currently casting. Blank when your pet is not casting. | All |  |
| `#item_ITEMID_` | Any item's icon available via its item ID (e.g.: #item_18609_). | All |  |
| `#spell_SPELLID_` | Any spell's icon available via its spell ID (e.g.: #spell_2691_). | All |  |

### Stats

Live and the other three games track different stats. The percentage stats on Forever, Classic, and TBC each have melee, ranged, and spell versions.

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$gcd` | Current GCD, in seconds | Number | All |  |
| `$haste` | Live: Current Haste %<br>Forever, Classic, TBC: Current spell Haste % | Number | All | **Secret** |
| `$hastePercent` |  |  | All | Alias for `$haste` |
| `$hasteRating` | Current Haste rating | Integer | Live | **Secret** |
| `$crit` | Live: Current Critical Strike %<br>Forever, Classic, TBC: Current melee Critical Strike % | Number | All | **Secret** |
| `$critPercent` |  |  | All | Alias for `$crit` |
| `$critRating` | Current Critical Strike rating | Integer | Live | **Secret** |
| `$mastery` | Current Mastery % | Number | Live | **Secret** |
| `$masteryPercent` |  |  | Live | Alias for `$mastery` |
| `$masteryRating` | Current Mastery rating | Integer | Live | **Secret** |
| `$vers` | Current Versatility % (damage increase/offensive) | Number | Live | **Secret** |
| `$versPercent` |  |  | Live | Alias for `$vers` |
| `$versatility` |  |  | Live | Alias for `$vers` |
| `$versatilityPercent` |  |  | Live | Alias for `$vers` |
| `$oVers` |  |  | Live | Alias for `$vers` |
| `$oVersPercent` |  |  | Live | Alias for `$vers` |
| `$dVers` | Current Versatility % (damage reduction/defensive) | Number | Live | **Secret** |
| `$dVersPercent` |  |  | Live | Alias for `$dVers` |
| `$versRating` | Current Versatility rating | Integer | Live | **Secret** |
| `$versatilityRating` |  |  | Live | Alias for `$versRating` |
| `$int` | Current Intellect | Integer | All | **Secret** |
| `$intellect` |  |  | All | Alias for `$int` |
| `$agi` | Current Agility | Integer | All | **Secret** |
| `$agility` |  |  | All | Alias for `$agi` |
| `$str` | Current Strength | Integer | All | **Secret** |
| `$strength` |  |  | All | Alias for `$str` |
| `$stam` | Current Stamina | Integer | All | **Secret** |
| `$stamina` |  |  | All | Alias for `$stam` |
| `$spi` | Current Spirit | Integer | Forever, Classic, TBC | **Secret** |
| `$spirit` |  |  | Forever, Classic, TBC | Alias for `$spi` |
| `$ap` | Current melee Attack Power | Integer | Forever, Classic, TBC | **Secret** |
| `$attackPower` |  |  | Forever, Classic, TBC | Alias for `$ap` |
| `$rap` | Current ranged Attack Power | Integer | Forever, Classic, TBC | **Secret** |
| `$rangedAttackPower` |  |  | Forever, Classic, TBC | Alias for `$rap` |
| `$meleeCrit` |  |  | Forever, Classic, TBC | Alias for `$crit` |
| `$rangedCrit` | Current ranged Critical Strike % | Number | Forever, Classic, TBC | **Secret** |
| `$spellCrit` | Current spell Critical Strike % | Number | Forever, Classic, TBC | **Secret** |
| `$hit` | Current melee Hit % | Number | Forever, Classic, TBC | **Secret** |
| `$meleeHit` |  |  | Forever, Classic, TBC | Alias for `$hit` |
| `$rangedHit` | Current ranged Hit % | Number | Forever, Classic, TBC | **Secret** |
| `$spellHit` | Current spell Hit % | Number | Forever, Classic, TBC | **Secret** |
| `$spellHaste` |  |  | Forever, Classic, TBC | Alias for `$haste` |
| `$meleeHaste` | Current melee Haste % | Number | Forever, Classic, TBC | **Secret** |
| `$rangedHaste` | Current ranged Haste % | Number | Forever, Classic, TBC | **Secret** |
| `$expertise` | Current Expertise (main hand) | Integer | Forever, Classic, TBC | **Secret** |
| `$armorPen` | Current Armor Penetration | Integer | Forever, Classic, TBC | **Secret** |
| `$armorPenetration` |  |  | Forever, Classic, TBC | Alias for `$armorPen` |
| `$spellPower` | Current Spell Power (the bonus every school shares) | Integer | Forever, Classic, TBC | **Secret** |
| `$sp` |  |  | Forever, Classic, TBC | Alias for `$spellPower` |
| `$spellPowerHoly` | Current Holy spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPowerFire` | Current Fire spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPowerNature` | Current Nature spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPowerFrost` | Current Frost spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPowerShadow` | Current Shadow spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPowerArcane` | Current Arcane spell damage bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$healingPower` | Current healing bonus | Integer | Forever, Classic, TBC | **Secret** |
| `$healing` |  |  | Forever, Classic, TBC | Alias for `$healingPower` |
| `$spellPenetration` | Current Spell Penetration | Integer | Forever, Classic, TBC | **Secret** |
| `$spellPen` |  |  | Forever, Classic, TBC | Alias for `$spellPenetration` |
| `$mp5` | Current Mana regeneration per 5 seconds while casting | Integer | Forever, Classic, TBC | **Secret** |
| `$manaRegen` |  |  | Forever, Classic, TBC | Alias for `$mp5` |
| `$mp5NotCasting` | Current Mana regeneration per 5 seconds while not casting | Integer | Forever, Classic, TBC | **Secret** |
| `$manaRegenNotCasting` |  |  | Forever, Classic, TBC | Alias for `$mp5NotCasting` |
| `$defense` | Current Defense skill | Integer | Forever, Classic | **Secret** |
| `$dodge` | Current Dodge % | Number | Forever, Classic, TBC | **Secret** |
| `$parry` | Current Parry % | Number | Forever, Classic, TBC | **Secret** |
| `$block` | Current Block % | Number | Forever, Classic, TBC | **Secret** |
| `$blockValue` | Current Block value | Integer | Forever, Classic, TBC | **Secret** |
| `$armor` | Current Armor | Integer | Forever, Classic, TBC | **Secret** |
| `$resistArcane` | Current Arcane Resistance | Integer | Forever, Classic, TBC | **Secret** |
| `$resistFire` | Current Fire Resistance | Integer | Forever, Classic, TBC | **Secret** |
| `$resistFrost` | Current Frost Resistance | Integer | Forever, Classic, TBC | **Secret** |
| `$resistNature` | Current Nature Resistance | Integer | Forever, Classic, TBC | **Secret** |
| `$resistShadow` | Current Shadow Resistance | Integer | Forever, Classic, TBC | **Secret** |

### Health

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$health` | Current health | Integer | All | **Secret** |
| `$healthMax` | Maximum health | Integer | All | **Secret** |
| `$healthPercent` | Current health percentage | Number | All | **Secret** |
| `$absorb` | Your current total absorb shield amount. | Integer | All | **Secret** |
| `$incomingHeal` | Your current total incoming heal amount. | Integer | All | **Secret** |
| `$healAbsorb` | Your current total healing absorb amount. | Integer | All | **Secret** |

### Combat and Movement

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$inCombat` | Are you currently in combat? | Boolean | All |  |
| `$inCombatTime` | Time since entering combat | Number | All |  |
| `$movementSpeed` | Your current speed as a percentage of normal running speed, including while mounted or flying. Empty while the game hides your speed, which it can do in combat, so it can't be used in comparisons. | Integer | All | **Secret** |

### Cast Bars

The player cast bar variables read blank when you aren't casting. The Target and Focus cast bar variables are secret on Live and Forever: they display, and a bare check asks whether that unit is casting. The pet cast bar variables and `#petCasting` exist only for specializations with a pet (see [Pet](#pet)).

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$castTime` | Total cast/channel time of the current cast, in seconds | Number | All |  |
| `$castTimeRemaining` | Time remaining on the current cast/channel, in seconds | Number | All |  |
| `$castLatency` | Your current latency, in seconds (added to the end of a cast) | Number | All |  |
| `$castLatencyMs` | Your current latency, in whole milliseconds (added to the end of a cast) | Number | All |  |
| `$castPushback` | Pushback delay accumulated on the current cast, in seconds | Number | All |  |
| `$castSpellName` | Name of the spell you are currently casting/channeling | Text | All | No comparisons |
| `$castSpellId` | Spell ID of the spell you are currently casting/channeling | Integer | All |  |
| `$castInterruptible` | Whether the spell you are currently casting can be interrupted. False when you are not casting. | Boolean | All |  |
| `$castUninterruptible` | Whether the spell you are currently casting cannot be interrupted. False when you are not casting. | Boolean | All |  |
| `$targetCastingSpellName` | Name of the spell your target is casting. | Text | All | **Secret** |
| `$targetCastTime` | Total cast time (seconds) of your target's current cast. | Number | All | **Secret** |
| `$targetCastTimeRemaining` | Time remaining (seconds) on your target's current cast. | Number | All | **Secret** |
| `$focusCastingSpellName` | Name of the spell your focus is casting. | Text | All | **Secret** |
| `$focusCastTime` | Total cast time (seconds) of your focus's current cast. | Number | All | **Secret** |
| `$focusCastTimeRemaining` | Time remaining (seconds) on your focus's current cast. | Number | All | **Secret** |
| `$petCastTime` | Total cast time of the spell your pet is currently casting. Blank when your pet is not casting. | Number | All |  |
| `$petCastTimeRemaining` | Time remaining on the spell your pet is currently casting. Blank when your pet is not casting. | Number | All |  |
| `$petCastPushback` | Pushback delay accumulated on the spell your pet is currently casting, in seconds. Blank when your pet is not casting. | Number | All |  |
| `$petCastSpellName` | Name of the spell your pet is currently casting. Blank when your pet is not casting. | Text | All | No comparisons |
| `$petCastSpellId` | Spell ID of the spell your pet is currently casting. Blank when your pet is not casting. | Integer | All |  |
| `$petCastInterruptible` | Whether the spell your pet is currently casting can be interrupted. False when your pet is not casting. | Boolean | All |  |
| `$petCastUninterruptible` | Whether the spell your pet is currently casting cannot be interrupted. False when your pet is not casting. | Boolean | All |  |

### Timer Bars

The Global Cooldown, Fatigue, and Breath timers are on every game. The Five Second Rule and the swing timers are only on Forever, Classic, and TBC. A bare check on a timer asks whether it's running.

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$gcdDuration` | Total length of the global cooldown currently running. Reads 0 when no global cooldown is active. | Number | All | **Secret** |
| `$gcdDurationRemaining` | Time left on the global cooldown currently running. Reads 0 when no global cooldown is active. | Number | All | **Secret** |
| `$fatigueDuration` | Total length of the Fatigue timer. Reads 00:00 when you are not fatigued. | Number | All |  |
| `$fatigueDurationRemaining` | Time left on the Fatigue timer. Reads 00:00 when you are not fatigued. | Number | All |  |
| `$breathDuration` | Total length of the Breath timer. Reads 00:00 when you are not underwater. | Number | All |  |
| `$breathDurationRemaining` | Time left on the Breath timer. Reads 00:00 when you are not underwater. | Number | All |  |
| `$fiveSecondRuleDuration` | Total length of the pause in mana regeneration after spending mana. Reads 0 when mana regeneration is not paused. | Number | Forever, Classic, TBC |  |
| `$fiveSecondRuleDurationRemaining` | Time left until mana regeneration resumes after spending mana. Reads 0 when mana regeneration is not paused. | Number | Forever, Classic, TBC |  |
| `$mainHandSwingDuration` | Total length of your current main hand swing. Reads 0 when no main hand swing is running. | Number | Forever, Classic, TBC |  |
| `$mainHandSwingDurationRemaining` | Time left until your next main hand swing. Reads 0 when no main hand swing is running. | Number | Forever, Classic, TBC |  |
| `$offHandSwingDuration` | Total length of your current off hand swing. Reads 0 when no off hand swing is running. | Number | Forever, Classic, TBC |  |
| `$offHandSwingDurationRemaining` | Time left until your next off hand swing. Reads 0 when no off hand swing is running. | Number | Forever, Classic, TBC |  |
| `$rangedSwingDuration` | Total length of your current ranged attack. Reads 0 when no ranged attack is running. | Number | Forever, Classic, TBC |  |
| `$rangedSwingDurationRemaining` | Time left until your next ranged attack. Reads 0 when no ranged attack is running. | Number | Forever, Classic, TBC |  |
| `$rangedSwingReadyRemaining` | Time left until your next ranged attack can fire, including the 0.5 seconds of standing still it needs after you move. Reads 0 when no ranged attack is waiting. | Number | Forever, Classic, TBC |  |
| `$mainHandLocale` | Main Hand, in your game client's language. | Text | Forever, Classic, TBC |  |
| `$offHandLocale` | Off Hand, in your game client's language. | Text | Forever, Classic, TBC |  |
| `$rangedLocale` | Ranged, in your game client's language. | Text | Forever, Classic, TBC |  |

### Pet

Only for specializations with a pet:

- Live: Beast Mastery, Marksmanship, and Survival Hunters, Unholy Death Knights, Frost Mages, and every Warlock specialization.
- Forever, Classic, and TBC: Hunters and Warlocks.

A bare check on any of these except `$petState` asks whether a pet is out.

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$petName` | Name of your current pet. Blank when you have no pet. | Text | All |  |
| `$petState` | Your pet's state: alive, dead, or none. | Text | All |  |
| `$petHealth` | Current health of your pet. Blank when you have no pet. | Number | All | **Secret** |
| `$petHealthMax` | Maximum health of your pet. Blank when you have no pet. | Integer | All | **Secret** |
| `$petHealthPercent` | Current health percentage of your pet. Blank when you have no pet. | Number | All | **Secret** |
| `$petResource` | Current resource value of your pet. Blank when you have no pet, or your pet has no resource. | Number | All | **Secret** |
| `$petResourceMax` | Maximum resource value of your pet. Blank when you have no pet, or your pet has no resource. | Integer | All | **Secret** |
| `$petResourcePercent` | Current resource percentage of your pet. Blank when you have no pet, or your pet has no resource. | Number | All | **Secret** |
| `$petResourceName` | Name of the resource your pet uses, such as Focus or Energy. Blank when you have no pet, or your pet has no resource. | Text | All |  |

### Totems

Live tracks totem slots 1 to 8 for every specialization. Forever, Classic, and TBC track Shamans only, with slots 1 to 4 named for their element (Fire 1, Earth 2, Water 3, and Air 4); the slot names still work there as aliases. Names and times are display only on every flavor (on Live and Forever they can be secret in combat), so they can't be compared. A bare check (`{$totem1Time}[...]`) asks whether that slot's totem is up. Each slot is also a bar text anchor, `TotemSlot1` and up, on the node showing it.

| Variable | Description | Games | Notes |
| - | - | - | - |
| `$totem1Name` .. `$totem8Name` | Name of the totem in that slot. Blank when the slot is empty. | Live (1 to 8); Forever, Classic, TBC (1 to 4) | **Secret**; on Forever, Classic, and TBC, aliases for the element names below |
| `$totem1Time` .. `$totem8Time` | Time left on the totem in that slot. Blank when the slot is empty. | Live (1 to 8); Forever, Classic, TBC (1 to 4) | **Secret**; on Forever, Classic, and TBC, aliases for the element names below |
| `#totem1` .. `#totem8` | Icon of the totem in that slot. Blank when the slot is empty. | Live (1 to 8); Forever, Classic, TBC (1 to 4) | On Forever, Classic, and TBC, aliases for the element names below |
| `$fireTotemName`, `$earthTotemName`, `$waterTotemName`, `$airTotemName` | Name of your totem of that element. Blank when you have none. | Forever, Classic, TBC | **Secret** |
| `$fireTotemTime`, `$earthTotemTime`, `$waterTotemTime`, `$airTotemTime` | Time left on your totem of that element. Blank when you have none. | Forever, Classic, TBC | **Secret** |
| `#fireTotem`, `#earthTotem`, `#waterTotem`, `#airTotem` | Icon of your totem of that element. Blank when you have none. | Forever, Classic, TBC | |

### Custom Bars

Bar text bound to a Custom Bar (its Bound to Bar is that bar, or that bar's recharging charge) reads what the bar tracks through these. Anywhere else they're blank. A bare check asks whether the bar is active.

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$abilityTime` | Time remaining on what a Custom Bar tracks. Only for bar text bound to that Custom Bar. | Number | All | **Secret** |
| `$abilityStacks` | Current stacks or charges of what a Custom Bar tracks. Only for bar text bound to that Custom Bar. | Integer | All | **Secret** |
| `$abilityStacksMax` | Maximum stacks or charges of what a Custom Bar tracks, when known. Only for bar text bound to that Custom Bar. | Integer | All | **Secret** |

### Skyriding

Live only. A bare check on a time asks whether it's running; on a count, whether there's a value to show.

| Icon | Description | Games | Notes |
| - | - | - | - |
| `#surgeForward` | Surge Forward | Live |  |
| `#whirlingSurge` | Whirling Surge | Live |  |
| `#lightningRush` | Lightning Rush | Live |  |
| `#secondWind` | Second Wind | Live |  |
| `#thrillOfTheSkies` | Thrill of the Skies | Live |  |
| `#groundSkimming` | Ground Skimming | Live |  |
| `#staticCharge` | Static Charge | Live |  |

| Variable | Description | Type | Games | Notes |
| - | - | - | - | - |
| `$skyridingSpeed` | Identical to $movementSpeed: your current speed as a percentage of normal running speed. Empty while the game hides your speed, which it can do in combat unless you are gliding, so it can't be used in comparisons. | Integer | Live | **Secret** |
| `$skyridingCharges` | Your current Skyriding Charges, shared by Surge Forward and Skyward Ascent. | Integer | Live | **Secret** |
| `$skyridingChargesMax` | Your maximum Skyriding Charges. | Integer | Live |  |
| `$skyridingChargeTime` | Time left until your next Skyriding Charge. Reads 0 when every charge is full. | Number | Live |  |
| `$whirlingSurgeTime` | Time left on the cooldown of Whirling Surge, or of Lightning Rush when you have chosen it instead. Reads 0 when it is ready. | Number | Live |  |
| `$secondWindCharges` | Your current Second Wind charges. | Integer | Live | **Secret** |
| `$secondWindChargesMax` | Your maximum Second Wind charges. | Integer | Live |  |
| `$secondWindTime` | Time left until your next Second Wind charge. Reads 0 when every charge is full. | Number | Live |  |
| `$thrillOfTheSkies` | Whether Thrill of the Skies is active. | Boolean | Live | **Logic only** |
| `$groundSkimming` | Whether Ground Skimming is active. | Boolean | Live | **Logic only** |
| `$staticChargeStacks` | Your current Static Charge stacks. Lightning Rush needs 10. Reads 0 while Static Charge is down. | Integer | Live |  |
| `$staticChargeTime` | Time left on Static Charge. Reads 0 while it is down. | Number | Live |  |

---

## Live (World of Warcraft: Midnight)

### Death Knight (Live)

#### Blood

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#boneShield` | Bone Shield |  |
| `#coagulatingBlood` | Coagulating Blood |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$runicPower` | Current Runic Power | Number | **Secret** |
| `$resource` |  |  | Alias for `$runicPower` |
| `$runicPowerMax` | Maximum Runic Power | Integer |  |
| `$resourceMax` |  |  | Alias for `$runicPowerMax` |
| `$runesReadyCount` | Number of Runes ready for use | Integer |  |
| `$rune1Time` | Rune 1 recharge time remaining | Number |  |
| `$rune2Time` | Rune 2 recharge time remaining | Number |  |
| `$rune3Time` | Rune 3 recharge time remaining | Number |  |
| `$rune4Time` | Rune 4 recharge time remaining | Number |  |
| `$rune5Time` | Rune 5 recharge time remaining | Number |  |
| `$rune6Time` | Rune 6 recharge time remaining | Number |  |
| `$rune1Ready` | Is Rune 1 ready for use? | Boolean | **Logic only** |
| `$rune2Ready` | Is Rune 2 ready for use? | Boolean | **Logic only** |
| `$rune3Ready` | Is Rune 3 ready for use? | Boolean | **Logic only** |
| `$rune4Ready` | Is Rune 4 ready for use? | Boolean | **Logic only** |
| `$rune5Ready` | Is Rune 5 ready for use? | Boolean | **Logic only** |
| `$rune6Ready` | Is Rune 6 ready for use? | Boolean | **Logic only** |
| `$boneShieldStacks` | Current number of Bone Shield stacks. | Integer | **Secret** |
| `$boneShieldStacksMax` | Maximum number of Bone Shield stacks. | Integer |  |
| `$boneShieldTime` | Time remaining on Bone Shield. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$coagulatingBloodStacks` | Current number of Coagulating Blood stacks, where each stack is 1%. Read from Blizzard's Cooldown Manager; until Coagulating Blood is added to one of its viewers, it shows what Cooldown Manager value when unavailable in Global Options picks. | Integer | **Secret**; Needs Cooldown Manager |
| `$coagulatingBloodStacksMax` | Maximum number of Coagulating Blood stacks. | Integer |  |

#### Frost

##### Icons

No icons beyond the shared ones.

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$runicPower` | Current Runic Power | Number | **Secret** |
| `$resource` |  |  | Alias for `$runicPower` |
| `$runicPowerMax` | Maximum Runic Power | Integer |  |
| `$resourceMax` |  |  | Alias for `$runicPowerMax` |
| `$runesReadyCount` | Number of Runes ready for use | Integer |  |
| `$rune1Time` | Rune 1 recharge time remaining | Number |  |
| `$rune2Time` | Rune 2 recharge time remaining | Number |  |
| `$rune3Time` | Rune 3 recharge time remaining | Number |  |
| `$rune4Time` | Rune 4 recharge time remaining | Number |  |
| `$rune5Time` | Rune 5 recharge time remaining | Number |  |
| `$rune6Time` | Rune 6 recharge time remaining | Number |  |
| `$rune1Ready` | Is Rune 1 ready for use? | Boolean | **Logic only** |
| `$rune2Ready` | Is Rune 2 ready for use? | Boolean | **Logic only** |
| `$rune3Ready` | Is Rune 3 ready for use? | Boolean | **Logic only** |
| `$rune4Ready` | Is Rune 4 ready for use? | Boolean | **Logic only** |
| `$rune5Ready` | Is Rune 5 ready for use? | Boolean | **Logic only** |
| `$rune6Ready` | Is Rune 6 ready for use? | Boolean | **Logic only** |

#### Unholy

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#runicCorruption` | Runic Corruption |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$runicPower` | Current Runic Power | Number | **Secret** |
| `$resource` |  |  | Alias for `$runicPower` |
| `$runicPowerMax` | Maximum Runic Power | Integer |  |
| `$resourceMax` |  |  | Alias for `$runicPowerMax` |
| `$runesReadyCount` | Number of Runes ready for use | Integer |  |
| `$rune1Time` | Rune 1 recharge time remaining | Number |  |
| `$rune2Time` | Rune 2 recharge time remaining | Number |  |
| `$rune3Time` | Rune 3 recharge time remaining | Number |  |
| `$rune4Time` | Rune 4 recharge time remaining | Number |  |
| `$rune5Time` | Rune 5 recharge time remaining | Number |  |
| `$rune6Time` | Rune 6 recharge time remaining | Number |  |
| `$rune1Ready` | Is Rune 1 ready for use? | Boolean | **Logic only** |
| `$rune2Ready` | Is Rune 2 ready for use? | Boolean | **Logic only** |
| `$rune3Ready` | Is Rune 3 ready for use? | Boolean | **Logic only** |
| `$rune4Ready` | Is Rune 4 ready for use? | Boolean | **Logic only** |
| `$rune5Ready` | Is Rune 5 ready for use? | Boolean | **Logic only** |
| `$rune6Ready` | Is Rune 6 ready for use? | Boolean | **Logic only** |
| `$runicCorruptionTime` | Time, in seconds, remaining on Runic Corruption. | Number | **Secret**; Needs Cooldown Manager |

---

### Demon Hunter (Live)

#### Havoc

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#annihilation` | Annihilation |  |
| `#bladeDance` | Blade Dance |  |
| `#blindFury` | Blind Fury |  |
| `#chaosNova` | Chaos Nova |  |
| `#chaosStrike` | Chaos Strike |  |
| `#deathSweep` | Death Sweep |  |
| `#eyeBeam` | Eye Beam |  |
| `#metamorphosis` | Metamorphosis |  |
| `#meta` |  | Alias for `#metamorphosis` |
| `#voidMetamorphosis` |  | Alias for `#metamorphosis` |
| `#voidMeta` |  | Alias for `#metamorphosis` |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$fury` | Current Fury | Number | **Secret** |
| `$resource` |  |  | Alias for `$fury` |
| `$furyMax` | Maximum Fury | Integer |  |
| `$resourceMax` |  |  | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | Number |  |
| `$metaTime` | Time remaining on Metamorphosis buff | Number |  |
| `$metamorphosisTime` |  |  | Alias for `$metaTime` |
| `$voidMetaTime` |  |  | Alias for `$metaTime` |
| `$voidMetamorphosisTime` |  |  | Alias for `$metaTime` |

#### Vengeance

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#metamorphosis` | Metamorphosis |  |
| `#meta` |  | Alias for `#metamorphosis` |
| `#voidMetamorphosis` |  | Alias for `#metamorphosis` |
| `#voidMeta` |  | Alias for `#metamorphosis` |
| `#soulFragments` | Soul Fragments |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$fury` | Current Fury | Number | **Secret** |
| `$resource` |  |  | Alias for `$fury` |
| `$furyMax` | Maximum Fury | Integer |  |
| `$resourceMax` |  |  | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | Number |  |
| `$soulFragments` | Current Soul Fragments | Number | **Secret** |
| `$comboPoints` |  |  | Alias for `$soulFragments` |
| `$soulFragmentsMax` | Maximum Soul Fragments | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$soulFragmentsMax` |
| `$metaTime` | Time remaining on Metamorphosis buff | Number |  |
| `$metamorphosisTime` |  |  | Alias for `$metaTime` |
| `$voidMetaTime` |  |  | Alias for `$metaTime` |
| `$voidMetamorphosisTime` |  |  | Alias for `$metaTime` |

#### Devourer

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#collapsingStar` | Collapsing Star |  |
| `#metamorphosis` | Void Metamorphosis |  |
| `#meta` |  | Alias for `#metamorphosis` |
| `#voidMetamorphosis` |  | Alias for `#metamorphosis` |
| `#voidMeta` |  | Alias for `#metamorphosis` |
| `#voidRay` | Void Ray |  |
| `#rollingTorment` | Rolling Torment |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$fury` | Current Fury | Number | **Secret** |
| `$resource` |  |  | Alias for `$fury` |
| `$furyMax` | Maximum Fury | Integer |  |
| `$resourceMax` |  |  | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | Number |  |
| `$soulFragments` | Current Soul Fragments | Number |  |
| `$collapsingStar` |  |  | Alias for `$soulFragments` |
| `$collapsingStars` |  |  | Alias for `$soulFragments` |
| `$comboPoints` |  |  | Alias for `$soulFragments` |
| `$soulFragmentsMax` | Maximum Soul Fragments | Integer |  |
| `$collapsingStarMax` |  |  | Alias for `$soulFragmentsMax` |
| `$collapsingStarsMax` |  |  | Alias for `$soulFragmentsMax` |
| `$comboPointsMax` |  |  | Alias for `$soulFragmentsMax` |
| `$metaTime` | Time remaining on Void Metamorphosis buff | Number |  |
| `$metamorphosisTime` |  |  | Alias for `$metaTime` |
| `$voidMetaTime` |  |  | Alias for `$metaTime` |
| `$voidMetamorphosisTime` |  |  | Alias for `$metaTime` |
| `$voidRayUsable` | Is Void Ray currently able to be cast (always false during Void Metamorphosis)? | Boolean | **Logic only** |
| `$collapsingStarUsable` | Is Collapsing Star currently able to be cast (30+ stacks)? | Boolean | **Logic only** |
| `$collapsingStarsUsable` |  |  | Alias for `$collapsingStarUsable` |
| `$rollingTormentFury` | Fury gained from Rolling Torment if Collapsing Star ended right now | Number |  |

---

### Druid (Live)

#### Balance

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#wrath` | Wrath |  |
| `#starfire` | Starfire |  |
| `#starsurge` | Starsurge |  |
| `#starfall` | Full Moon |  |
| `#eclipse` | Current active Eclipse |  |
| `#celestialAlignment` | Celestial Alignment |  |
| `#icoe` | Incarnation: Chosen of Elune |  |
| `#coe` |  | Alias for `#icoe` |
| `#incarnation` |  | Alias for `#icoe` |
| `#incarnationChosenOfElune` |  | Alias for `#icoe` |
| `#solar` | Eclipse (Solar) |  |
| `#eclipseSolar` |  | Alias for `#solar` |
| `#solarEclipse` |  | Alias for `#solar` |
| `#lunar` | Eclipse (Lunar) |  |
| `#eclipseLunar` |  | Alias for `#lunar` |
| `#lunarEclipse` |  | Alias for `#lunar` |
| `#soulOfTheForest` | Soul of the Forest |  |
| `#stellarFlare` | Stellar Flare |  |
| `#newMoon` | New Moon |  |
| `#halfMoon` | Half Moon |  |
| `#fullMoon` | Full Moon |  |
| `#moon` | Current Moon |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$astralPower` | Current Astral Power | Number | **Secret** |
| `$astralPowerMax` | Maximum Astral Power | Integer |  |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$energy` | Current Energy | Number | **Secret** |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$rage` | Current Rage | Number | **Secret** |
| `$rageMax` | Maximum Rage | Integer |  |
| `$eclipse` | Currently in any kind of Eclipse. | Boolean | **Logic only** |
| `$eclipseTime` | Remaining duration of Eclipse. | Number |  |
| `$lunar` | Currently in Eclipse (Lunar). | Boolean | **Logic only** |
| `$lunarEclipse` |  |  | Alias for `$lunar` |
| `$eclipseLunar` |  |  | Alias for `$lunar` |
| `$solar` | Currently in Eclipse (Solar). | Boolean | **Logic only** |
| `$solarEclipse` |  |  | Alias for `$solar` |
| `$eclipseSolar` |  |  | Alias for `$solar` |
| `$celestialAlignment` | Currently in/using CA/I: CoE. | Boolean | **Logic only** |
| `$starsurgeUsable` | Is Starsurge currently able to be cast? | Boolean | **Logic only** |
| `$starfallUsable` | Is Starfall currently able to be cast? | Boolean | **Logic only** |
| `$starfallStacks` | Number of Starfall casts currently active. | Integer |  |
| `$starfallTime` | Time, in seconds, until every active Starfall has expired. | Number |  |
| `$starfallNextStackTime` | Time, in seconds, until the next active Starfall expires. | Number |  |

#### Feral

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#apexPredatorsCraving` | Apex Predator's Craving |  |
| `#berserk` | Berserk |  |
| `#halazzisFury` | Halazzi's Fury |  |
| `#clearcasting` | Clearcasting |  |
| `#feralFrenzy` | Feral Frenzy |  |
| `#ferociousBite` | Ferocious Bite |  |
| `#incarnation` | Incarnation: Avatar of Ashamane |  |
| `#incarnationAvatarOfAshamane` |  | Alias for `#incarnation` |
| `#lunarInspiration` | Lunar Inspiration |  |
| `#maim` | Maim |  |
| `#moonfire` | Moonfire |  |
| `#primalWrath` | Primal Wrath |  |
| `#rake` | Rake |  |
| `#ravage` | Ravage |  |
| `#rip` | Rip |  |
| `#shred` | Shred |  |
| `#swipe` | Swipe |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$ravageActive` | Is Ravage currently replacing Shred and Brutal Slash? | Boolean | Not listed in the options; **Logic only** |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$energy` | Current Energy | Number | **Secret** |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$rage` | Current Rage | Number | **Secret** |
| `$rageMax` | Maximum Rage | Integer |  |
| `$berserkTime` | Time remaining on your Berserk or Incarnation: King of the Jungle buff | Number |  |
| `$incarnationTime` |  |  | Alias for `$berserkTime` |
| `$incarnationTicks` | Number of remaining ticks / incoming Combo Points from your Incarnation: King of the Jungle buff | Number |  |
| `$incarnationTickTime` | Time until the next tick / Combo Point generation occurs from your Incarnation: King of the Jungle buff proc | Number |  |
| `$incarnationNextCp` | The next Combo Point number that will be generated when your King of the Jungle buff is active | Number |  |
| `$halazzisFuryTime` | Time remaining on the Halazzi's Fury (Set 2pc) damage buff | Number |  |
| `$clearcastingActive` | Is Clearcasting currently active? | Boolean | **Logic only** |

#### Guardian

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#berserk` | Berserk |  |
| `#ironfur` | Ironfur |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$energy` | Current Energy | Number | **Secret** |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$rage` | Current Rage | Number | **Secret** |
| `$rageMax` | Maximum Rage | Integer |  |
| `$berserkTime` | Time remaining on your Berserk or Incarnation: Guardian of Ursoc buff | Number |  |
| `$incarnationTime` |  |  | Alias for `$berserkTime` |
| `$ironfurStacks` | Number of Ironfur applications currently active. | Integer |  |
| `$ironfurTime` | Time, in seconds, until every active Ironfur has expired. | Number |  |
| `$ironfurNextStackTime` | Time, in seconds, until the next active Ironfur expires. | Number |  |

#### Restoration

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#efflorescence` | Efflorescence |  |
| `#clearcasting` | Clearcasting |  |
| `#incarnation` | Incarnation |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$energy` | Current Energy | Number | **Secret** |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$rage` | Current Rage | Number | **Secret** |
| `$rageMax` | Maximum Rage | Integer |  |
| `$incarnationTime` | Time remaining on Incarnation: Tree of Life | Number |  |
| `$clearcastingActive` | Is Clearcasting currently active? | Boolean | **Logic only** |
| `$efflorescenceTime` | Time remaining on Efflorescence | Number |  |

---

### Evoker (Live)

#### Devastation

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#dragonrage` | Dragonrage |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$essence` | Current Essence | Number |  |
| `$comboPoints` |  |  | Alias for `$essence` |
| `$essenceRegenTime` | Remaining time until your next Essence finishes regenerating | Number |  |
| `$essenceMax` | Maximum Essence | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$essenceMax` |
| `$dragonrageTime` | Duration remaining of Dragonrage | Number |  |
| `$essenceBurstTime` | Time remaining on your Essence Burst buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$essenceBurstStacks` | Number of Essence Burst charges currently available. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

#### Preservation

##### Icons

No icons beyond the shared ones.

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$essence` | Current Essence | Number |  |
| `$comboPoints` |  |  | Alias for `$essence` |
| `$essenceRegenTime` | Remaining time until your next Essence finishes regenerating | Number |  |
| `$essenceMax` | Maximum Essence | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$essenceMax` |
| `$essenceBurstTime` | Time remaining on your Essence Burst buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$essenceBurstStacks` | Number of Essence Burst charges currently available. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

#### Augmentation

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ebonMight` | Ebon Might |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$essence` | Current Essence | Number |  |
| `$comboPoints` |  |  | Alias for `$essence` |
| `$essenceRegenTime` | Remaining time until your next Essence finishes regenerating | Number |  |
| `$essenceMax` | Maximum Essence | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$essenceMax` |
| `$ebonMightTime` | Time remaining on your Ebon Might buff | Number | **Secret**; Needs Cooldown Manager |
| `$essenceBurstTime` | Time remaining on your Essence Burst buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$essenceBurstStacks` | Number of Essence Burst charges currently available. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

---

### Hunter (Live)

#### Beast Mastery

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#beastCleave` | Beast Cleave |  |
| `#bestialWrath` | Bestial Wrath |  |
| `#cobraShot` | Cobra Shot |  |
| `#killCommand` | Kill Command |  |
| `#revivePet` | Revive Pet |  |
| `#scareBeast` | Scare Beast |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$focus` | Current Focus | Number | **Secret** |
| `$resource` |  |  | Alias for `$focus` |
| `$focusMax` | Maximum Focus | Integer |  |
| `$resourceMax` |  |  | Alias for `$focusMax` |
| `$casting` | Spender Focus from Hardcasting Spells | Number |  |
| `$beastCleaveTime` | Time remaining on the Beast Cleave effect, either from Beast Cleave itself or from Call of the Wild with Bloody Frenzy | Number |  |
| `$bestialWrathTime` | Duration remaining of Bestial Wrath | Number |  |
| `$feignDeathDuration` | Total length of the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |
| `$feignDeathDurationRemaining` | Time left on the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |

#### Marksmanship

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#aimedShot` | Aimed Shot |  |
| `#arcaneShot` | Arcane Shot |  |
| `#doubleTap` | Double Tap |  |
| `#explosiveShot` | Explosive Shot |  |
| `#killShot` | Kill Shot |  |
| `#multiShot` | Multi-Shot |  |
| `#rapidFire` | Rapid Fire |  |
| `#revivePet` | Revive Pet |  |
| `#scareBeast` | Scare Beast |  |
| `#steadyShot` | Steady Shot |  |
| `#trueshot` | Trueshot |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$focus` | Current Focus | Number | **Secret** |
| `$resource` |  |  | Alias for `$focus` |
| `$focusMax` | Maximum Focus | Integer |  |
| `$resourceMax` |  |  | Alias for `$focusMax` |
| `$casting` | Builder/Spender Focus from Hardcasting Spells | Number |  |
| `$trueshotTime` | Time remaining on Trueshot buff | Number |  |
| `$doubleTapTime` | Time remaining on Double Tap buff | Number |  |
| `$feignDeathDuration` | Total length of the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |
| `$feignDeathDurationRemaining` | Time left on the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |

#### Survival

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#killCommand` | Kill Command |  |
| `#raptorStrike` | Raptor Strike |  |
| `#revivePet` | Revive Pet |  |
| `#scareBeast` | Scare Beast |  |
| `#takedown` | Takedown |  |
| `#tipOfTheSpear` | Tip of the Spear |  |
| `#wildfireBomb` | Wildfire Bomb |  |
| `#wingClip` | Wing Clip |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$focus` | Current Focus | Number | **Secret** |
| `$resource` |  |  | Alias for `$focus` |
| `$focusMax` | Maximum Focus | Integer |  |
| `$resourceMax` |  |  | Alias for `$focusMax` |
| `$casting` | Builder/Spender Focus from Hardcasting Spells | Number |  |
| `$tipOfTheSpear` | Current number of Tip of the Spear stacks | Number |  |
| `$comboPoints` |  |  | Alias for `$tipOfTheSpear` |
| `$tipOfTheSpearMax` | Maximum number of Tip of the Spear stacks | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$tipOfTheSpearMax` |
| `$totsTime` | Time remaining on Tip of the Spear buff | Number |  |
| `$takedownTime` | Time remaining on Takedown buff | Number |  |
| `$feignDeathDuration` | Total length of the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |
| `$feignDeathDurationRemaining` | Time left on the Feign Death timer. Reads 00:00 when you are not feigning death. | Number |  |

---

### Mage (Live)

#### Arcane

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#arcaneSurge` | Arcane Surge |  |
| `#arcaneSalvo` | Arcane Barrage |  |
| `#clearcasting` | Clearcasting |  |
| `#prismaticBolt` | Prismatic Bolt |  |
| `#overpoweredMissiles` | Overpowered Missiles |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$arcaneCharges` | Current Arcane Charges | Integer |  |
| `$comboPoints` |  |  | Alias for `$arcaneCharges` |
| `$arcaneChargesMax` | Maximum Arcane Charges | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$arcaneChargesMax` |
| `$arcaneSurgeTime` | Time, in seconds, remaining on Arcane Surge. | Number |  |
| `$arcaneSalvoStacks` | Current number of Arcane Salvo stacks, read from Arcane Barrage's cast count. | Integer | **Secret** |
| `$arcaneSalvoStacksMax` | Maximum number of Arcane Salvo stacks. | Integer |  |
| `$clearcastingStacks` | Number of Clearcasting stacks you currently have | Integer |  |
| `$clearcastingStacksMax` | Maximum number of Clearcasting stacks | Integer |  |
| `$clearcastingTime` | Time remaining on Clearcasting. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$prismaticBoltTime` | Time, in seconds, remaining on Prismatic Bolt. | Number |  |
| `$overpoweredMissilesTime` | Time remaining on Overpowered Missiles. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

#### Fire

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#combustion` | Combustion |  |
| `#heatingUp` | Heating Up |  |
| `#hotStreak` | Hot Streak! |  |
| `#frostfireEmpowerment` | Frostfire Empowerment |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$fireBlastCharges` | Number of Fire Blast charges currently available. | Integer | **Secret** |
| `$fbCharges` |  |  | Alias for `$fireBlastCharges` |
| `$fireBlastChargesMax` | Maximum number of Fire Blast charges. | Integer |  |
| `$fbChargesMax` |  |  | Alias for `$fireBlastChargesMax` |
| `$fireBlastTime` | Remaining time until the next Fire Blast charge is restored. | Number | **Secret** |
| `$fbTime` |  |  | Alias for `$fireBlastTime` |
| `$combustionTime` | Time, in seconds, remaining on Combustion. | Number |  |
| `$heatingUpTime` | Time, in seconds, remaining on Heating Up, estimated from your current GCD. | Number |  |
| `$hotStreakTime` | Time, in seconds, remaining on Hot Streak. | Number |  |
| `$frostfireEmpowermentTime` | Time, in seconds, remaining on Frostfire Empowerment. | Number |  |

#### Frost

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#shatter` | Shatter |  |
| `#fingersOfFrost` | Fingers of Frost |  |
| `#brainFreeze` | Brain Freeze |  |
| `#frostfireEmpowerment` | Frostfire Empowerment |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$icicles` | Current number of Icicles | Number |  |
| `$comboPoints` |  |  | Alias for `$icicles` |
| `$iciclesMax` | Maximum number of Icicles | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$iciclesMax` |
| `$shatterStacks` | Number of stacks of Shatter on your current target | Integer | **Secret**; Needs Cooldown Manager |
| `$shatterStacksMax` | Maximum number of Shatter stacks | Integer |  |
| `$fingersOfFrostStacks` | Number of Fingers of Frost charges you currently have | Integer |  |
| `$fingersOfFrostStacksMax` | Maximum number of Fingers of Frost charges | Integer |  |
| `$fingersOfFrostTime` | Time remaining on Fingers of Frost | Number |  |
| `$brainFreezeTime` | Time remaining on your Brain Freeze proc. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$frostfireEmpowermentTime` | Time, in seconds, remaining on Frostfire Empowerment. | Number |  |

---

### Monk (Live)

#### Brewmaster

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#blackOxBrew` | Black Ox Brew |  |
| `#celestialBrew` | Celestial Brew |  |
| `#celestialInfusion` | Celestial Infusion |  |
| `#fortifyingBrew` | Fortifying Brew |  |
| `#niuzao` | Invoke Niuzao, the Black Ox |  |
| `#purifyingBrew` | Purifying Brew |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Builder/Spender Energy from Hardcasting Spells | Number |  |
| `$stagger` | Current Stagger | Number | **Secret** |
| `$staggerPercent` | Current Stagger Percent | Number | **Secret** |
| `$niuzaoTime` | Duration remaining of Invoke Niuzao, the Black Ox | Number |  |
| `$purifyingBrewCharges` | Number of charges left on Purifying Brew | Integer |  |
| `$purifyingBrewTime` | Time left until the next Purifying Brew charge is restored | Number | **Secret** |
| `$celestialBrewCharges` | Number of charges left on Celestial Brew | Integer |  |
| `$celestialBrewTime` | Time left until the next Celestial Brew charge is restored | Number | **Secret** |
| `$celestialInfusionCharges` | Number of charges left on Celestial Infusion | Integer |  |
| `$celestialInfusionTime` | Time left until the next Celestial Infusion charge is restored | Number | **Secret** |
| `$fortifyingBrewTime` | Time left on Fortifying Brew's cooldown | Number | **Secret** |
| `$blackOxBrewTime` | Time left on Black Ox Brew's cooldown | Number | **Secret** |

#### Mistweaver

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#hotjs` | Heart of the Jade Serpent |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |

#### Windwalker

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#blackoutKick` | Blackout Kick |  |
| `#cracklingJadeLightning` | Crackling Jade Lightning |  |
| `#cjl` |  | Alias for `#cracklingJadeLightning` |
| `#danceOfChiJi` | Spinning Crane Kick |  |
| `#detox` | Detox |  |
| `#disable` | Disable |  |
| `#expelHarm` | Expel Harm |  |
| `#fistsOfFury` | Fists of Fury |  |
| `#fof` |  | Alias for `#fistsOfFury` |
| `#hitCombo` | Hit Combo |  |
| `#hotjs` | Heart of the Jade Serpent |  |
| `#paralysis` | Paralysis |  |
| `#risingSunKick` | Rising Sun Kick |  |
| `#rsk` |  | Alias for `#risingSunKick` |
| `#spinningCraneKick` | Spinning Crane Kick |  |
| `#sck` |  | Alias for `#spinningCraneKick` |
| `#strikeOfTheWindlord` | Strike of the Windlord |  |
| `#tigerPalm` | Tiger Palm |  |
| `#vivify` | Vivify |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Builder/Spender Energy from Hardcasting Spells | Number | Not listed in the options |
| `$chi` | Current Chi | Number |  |
| `$comboPoints` |  |  | Alias for `$chi` |
| `$chiMax` | Maximum Chi | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$chiMax` |
| `$hitComboStacks` | Number of stacks of Hit Combo buff | Integer |  |
| `$hitComboTime` | Time remaining on Hit Combo buff | Number |  |

---

### Paladin (Live)

#### Holy

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#flashOfLight` | Flash of Light |  |
| `#holyLight` | Holy Light |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$castingHolyPower` | Holy Power from Casting Spells | Number |  |
| `$holyPower` | Current Holy Power | Number |  |
| `$comboPoints` |  |  | Alias for `$holyPower` |
| `$holyPowerMax` | Maximum Holy Power | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$holyPowerMax` |
| `$holyPowerPlusCasting` | Current Holy Power Plus Casting | Number |  |
| `$comboPointsPlusCasting` |  |  | Alias for `$holyPowerPlusCasting` |
| `$divinePurposeTime` | Time remaining on your Divine Purpose buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number |  |

#### Protection

##### Icons

No icons beyond the shared ones.

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$holyPower` | Current Holy Power | Number |  |
| `$comboPoints` |  |  | Alias for `$holyPower` |
| `$holyPowerMax` | Maximum Holy Power | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$holyPowerMax` |
| `$divinePurposeTime` | Time remaining on your Divine Purpose buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number |  |

#### Retribution

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#es` | Execution Sentence |  |
| `#executionSentence` |  | Alias for `#es` |
| `#jje` | Judge, Jury and Executioner |  |
| `#judgeJuryAndExecutioner` |  | Alias for `#jje` |
| `#aw` | Avenging Wrath |  |
| `#avengingWrath` |  | Alias for `#aw` |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$holyPower` | Current Holy Power | Number |  |
| `$comboPoints` |  |  | Alias for `$holyPower` |
| `$holyPowerMax` | Maximum Holy Power | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$holyPowerMax` |
| `$divinePurposeTime` | Time remaining on your Divine Purpose buff. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number |  |
| `$esTime` | Time remaining on your Execution Sentence | Number |  |
| `$jjeTime` | Time remaining on your Judge, Jury and Executioner buff | Number |  |
| `$awTime` | Time remaining on your Avenging Wrath | Number |  |

---

### Priest (Live)

#### Discipline

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#pwRadiance` | Power Word: Radiance |  |
| `#powerWordRadiance` |  | Alias for `#pwRadiance` |
| `#af` | Angelic Feather |  |
| `#angelicFeather` |  | Alias for `#af` |
| `#voidShield` | Void Shield |  |
| `#masterTheDarkness` |  | Alias for `#voidShield` |
| `#harshDiscipline` | Harsh Discipline |  |
| `#surgeOfLight` | Surge of Light |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$pwRadianceTime` | Time left on Power Word: Radiance's cooldown | Number |  |
| `$radianceTime` |  |  | Alias for `$pwRadianceTime` |
| `$powerWordRadianceTime` |  |  | Alias for `$pwRadianceTime` |
| `$pwRadianceCharges` | Number of charges left on Power Word: Radiance | Integer |  |
| `$radianceCharges` |  |  | Alias for `$pwRadianceCharges` |
| `$powerWordRadianceCharges` |  |  | Alias for `$pwRadianceCharges` |
| `$afTime` | Time until next Angelic Feather charge is available | Number |  |
| `$afCharges` | Current number of Angelic Feather charges | Integer |  |
| `$afMaxCharges` | Maximum number of Angelic Feather charges | Integer |  |
| `$surgeOfLight` | Is Surge of Light currently active? | Boolean | Not listed in the options; **Logic only** |
| `$surgeOfLightStacks` | Number of Surge of Light stacks you currently have | Integer |  |
| `$surgeOfLightStacksMax` | Maximum number of Surge of Light stacks | Integer |  |
| `$surgeOfLightTime` | Time remaining on Surge of Light | Number |  |
| `$voidShieldTime` | Time remaining on the Void Shield proc | Number |  |
| `$masterTheDarknessTime` |  |  | Alias for `$voidShieldTime` |
| `$harshDisciplineTime` | Time remaining on the Harsh Discipline buff | Number |  |
| `$harshDisciplineStacks` | Current stacks of Harsh Discipline. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Integer |  |
| `$harshDisciplineMaxStacks` | Maximum stacks of Harsh Discipline | Integer |  |

#### Holy

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#flashHeal` | Flash Heal |  |
| `#apotheosis` | Apotheosis |  |
| `#hf` | Holy Fire |  |
| `#holyFire` |  | Alias for `#hf` |
| `#hwChastise` | Holy Word: Chastise |  |
| `#chastise` |  | Alias for `#hwChastise` |
| `#holyWordChastise` |  | Alias for `#hwChastise` |
| `#hwSanctify` | Holy Word: Sanctify |  |
| `#sanctify` |  | Alias for `#hwSanctify` |
| `#holyWordSanctify` |  | Alias for `#hwSanctify` |
| `#hwSerenity` | Holy Word: Serenity |  |
| `#serenity` |  | Alias for `#hwSerenity` |
| `#holyWordSerenity` |  | Alias for `#hwSerenity` |
| `#lightweaver` | Lightweaver |  |
| `#smite` | Smite |  |
| `#af` | Angelic Feather |  |
| `#angelicFeather` |  | Alias for `#af` |
| `#surgeOfLight` | Surge of Light |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$hwChastiseTime` | Time left on Holy Word: Chastise's cooldown | Number |  |
| `$chastiseTime` |  |  | Alias for `$hwChastiseTime` |
| `$holyWordChastiseTime` |  |  | Alias for `$hwChastiseTime` |
| `$hwSanctifyTime` | Time left on Holy Word: Sanctify's cooldown | Number |  |
| `$sanctifyTime` |  |  | Alias for `$hwSanctifyTime` |
| `$holyWordSanctifyTime` |  |  | Alias for `$hwSanctifyTime` |
| `$hwSanctifyCharges` | Number of charges left on Holy Word: Sanctify | Integer |  |
| `$sanctifyCharges` |  |  | Alias for `$hwSanctifyCharges` |
| `$holyWordSanctifyCharges` |  |  | Alias for `$hwSanctifyCharges` |
| `$hwSerenityTime` | Time left on Holy Word: Serenity's cooldown | Number |  |
| `$serenityTime` |  |  | Alias for `$hwSerenityTime` |
| `$holyWordSerenityTime` |  |  | Alias for `$hwSerenityTime` |
| `$hwSerenityCharges` | Number of charges left on Holy Word: Serenity | Integer |  |
| `$serenityCharges` |  |  | Alias for `$hwSerenityCharges` |
| `$holyWordSerenityCharges` |  |  | Alias for `$hwSerenityCharges` |
| `$apotheosisTime` | Time remaining on Apotheosis | Number |  |
| `$lightweaverStacks` | Number of Lightweaver stacks | Integer |  |
| `$lightweaverTime` | Time left on Lightweaver | Number |  |
| `$afTime` | Time until next Angelic Feather charge is available | Number |  |
| `$afCharges` | Current number of Angelic Feather charges | Integer |  |
| `$afMaxCharges` | Maximum number of Angelic Feather charges | Integer |  |
| `$surgeOfLight` | Is Surge of Light currently active? | Boolean | Not listed in the options; **Logic only** |
| `$surgeOfLightStacks` | Number of Surge of Light stacks you currently have | Integer |  |
| `$surgeOfLightStacksMax` | Maximum number of Surge of Light stacks | Integer |  |
| `$surgeOfLightTime` | Time remaining on Surge of Light | Number |  |
| `$benediction` | Is Benediction currently active (replacing Flash Heal)? | Boolean | **Logic only** |

#### Shadow

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#swm` | Shadow Word: Madness |  |
| `#shadowWordMadness` |  | Alias for `#swm` |
| `#entropicRift` | Entropic Rift |  |
| `#halo` | Halo |  |
| `#mDev` | Mind Devourer |  |
| `#mindDevourer` |  | Alias for `#mDev` |
| `#mindgames` | Mindgames |  |
| `#mb` | Mind Blast |  |
| `#mindBlast` |  | Alias for `#mb` |
| `#mfi` | Mind Flay: Insanity |  |
| `#mindFlayInsanity` |  | Alias for `#mfi` |
| `#mf` | Mind Flay |  |
| `#mindFlay` |  | Alias for `#mf` |
| `#re` | Resonant Energy |  |
| `#resonantEnergy` |  | Alias for `#re` |
| `#sotv` | Screams of the Void |  |
| `#screamsOfTheVoid` |  | Alias for `#sotv` |
| `#si` | Shadowy Insight |  |
| `#shadowyInsight` |  | Alias for `#si` |
| `#vf` | Voidform |  |
| `#voidform` |  | Alias for `#vf` |
| `#voit` | Void Torrent |  |
| `#voidTorrent` |  | Alias for `#voit` |
| `#vv` | Void Volley |  |
| `#voidVolley` |  | Alias for `#vv` |
| `#vt` | Vampiric Touch |  |
| `#vampiricTouch` |  | Alias for `#vt` |
| `#af` | Angelic Feather |  |
| `#angelicFeather` |  | Alias for `#af` |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$insanity` | Current Insanity | Number | **Secret** |
| `$resource` |  |  | Alias for `$insanity` |
| `$insanityMax` | Maximum Insanity | Integer |  |
| `$resourceMax` |  |  | Alias for `$insanityMax` |
| `$casting` | Insanity from Hardcasting Spells | Number |  |
| `$mana` | Current Mana | Number | **Secret** |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$manaMax` | Maximum Mana | Integer |  |
| `$mfiTime` | Time remaining on Mind Flay: Insanity buff | Number |  |
| `$mfiStacks` | Number of stacks of Mind Flay: Insanity buff | Integer |  |
| `$sotvTime` | Time remaining on Screams of the Void buff | Number |  |
| `$resonantEnergyStacks` | Number of stacks of Resonant Energy buff | Integer |  |
| `$resonantEnergyTime` | Time remaining on Resonant Energy buff | Number |  |
| `$voidVolleyCharges` | Number of charges of Void Volley available | Integer |  |
| `$voidVolleyTime` | Time remaining on Void Volley buff | Number |  |
| `$entropicRiftTime` | Time remaining on your Entropic Rift | Number |  |
| `$entropicRiftExtensionsRemaining` | Number of duration extensions remaining for Entropic Rift | Integer |  |
| `$vfTime` | Duration remaining of Voidform | Number |  |
| `$shadowWordMadnessUsable` | Is Shadow Word: Madness currently able to be cast? | Boolean | **Logic only** |
| `$afTime` | Time until next Angelic Feather charge is available | Number |  |
| `$afCharges` | Current number of Angelic Feather charges | Integer |  |
| `$afMaxCharges` | Maximum number of Angelic Feather charges | Integer |  |

---

### Rogue (Live)

#### Assassination

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#blindside` | Blindside |  |
| `#crimsonTempest` | Crimson Tempest |  |
| `#ct` |  | Alias for `#crimsonTempest` |
| `#deathFromAbove` | Death from Above |  |
| `#dismantle` | Dismantle |  |
| `#garrote` | Garrote |  |
| `#rupture` | Rupture |  |
| `#sad` | Slice and Dice |  |
| `#sliceAndDice` |  | Alias for `#sad` |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy from Hardcasting Spells | Number | Not listed in the options |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |

#### Outlaw

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#adrenalineRush` | Adrenaline Rush |  |
| `#betweenTheEyes` | Between the Eyes |  |
| `#bladeFlurry` | Blade Flurry |  |
| `#bladeRush` | Blade Rush |  |
| `#deathFromAbove` | Death from Above |  |
| `#dispatch` | Dispatch |  |
| `#dismantle` | Dismantle |  |
| `#doubleTrouble` | Double Trouble |  |
| `#jackpot` | Jackpot |  |
| `#oneOfAKind` | One of a Kind |  |
| `#opportunity` | Opportunity |  |
| `#pistolShot` | Pistol Shot |  |
| `#rollTheBones` | Roll the Bones |  |
| `#rtbBuff` | Icon of your current Roll the Bones buff |  |
| `#sad` | Slice and Dice |  |
| `#sliceAndDice` |  | Alias for `#sad` |
| `#sinisterStrike` | Sinister Strike |  |
| `#tripleThreat` | Triple Threat |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy from Hardcasting Spells | Number | Not listed in the options |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$rtbBuffTime` | Time remaining on your current Roll the Bones buff | Number |  |
| `$rtbBuffName` | Name of your current Roll the Bones buff | Text | No comparisons |
| `$rtbBuffLevel` | Level of your current Roll the Bones buff: 0 for none, 1 for One of a Kind, 2 for Double Trouble, 3 for Triple Threat, and 4 for Jackpot | Integer |  |
| `$oneOfAKindTime` | Time remaining on One of a Kind (from Roll the Bones) | Number |  |
| `$doubleTroubleTime` | Time remaining on Double Trouble (from Roll the Bones) | Number |  |
| `$tripleThreatTime` | Time remaining on Triple Threat (from Roll the Bones) | Number |  |
| `$jackpotTime` | Time remaining on Jackpot (from Roll the Bones) | Number |  |

#### Subtlety

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#deathFromAbove` | Death from Above |  |
| `#dismantle` | Dismantle |  |
| `#flagellation` | Flagellation |  |
| `#sad` | Slice and Dice |  |
| `#sliceAndDice` |  | Alias for `#sad` |
| `#shadowTechniques` | Shadow Techniques |  |
| `#sod` | Symbols of Death |  |
| `#symbolsOfDeath` |  | Alias for `#sod` |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy from Hardcasting Spells | Number | Not listed in the options |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |

---

### Shaman (Live)

#### Elemental

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance |  |
| `#chainLightning` | Chain Lightning |  |
| `#elementalBlast` | Elemental Blast |  |
| `#earthShock` | Earth Shock |  |
| `#earthquake` | Earthquake |  |
| `#eogs` | Echoes of Great Sundering |  |
| `#frostShock` | Frost Shock |  |
| `#icefury` | Icefury |  |
| `#lavaBurst` | Lava Burst |  |
| `#lightningBolt` | Lightning Bolt |  |
| `#stormkeeper` | Stormkeeper |  |
| `#tempest` | Tempest |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$maelstrom` | Current Maelstrom | Number | **Secret** |
| `$resource` |  |  | Alias for `$maelstrom` |
| `$maelstromMax` | Maximum Maelstrom | Integer |  |
| `$resourceMax` |  |  | Alias for `$maelstromMax` |
| `$casting` | Maelstrom from Hardcasting Spells | Number |  |
| `$mana` | Current Mana | Number |  |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$manaMax` | Maximum Mana | Integer |  |
| `$ascendanceTime` | Duration remaining of Ascendance | Number |  |
| `$stormkeeperStacks` | Number of Stormkeeper stacks you currently have | Integer |  |
| `$stormkeeperStacksMax` | Maximum number of Stormkeeper stacks | Integer |  |
| `$stormkeeperTime` | Time remaining on Stormkeeper | Number |  |
| `$tempestStacks` | Number of Tempest charges you currently have | Integer | Needs Cooldown Manager |
| `$tempestStacksMax` | Maximum number of Tempest charges | Integer |  |
| `$tempestTime` | Time remaining on Tempest. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$ebCritTime` | Time remaining on Elemental Blast: Critical Strike buff | Number | **Secret**; Needs Cooldown Manager |
| `$ebHasteTime` | Time remaining on Elemental Blast: Haste buff | Number | **Secret**; Needs Cooldown Manager |
| `$ebMasteryTime` | Time remaining on Elemental Blast: Mastery buff | Number | **Secret**; Needs Cooldown Manager |
| `$earthShockUsable` | Is Earth Shock or Elemental Blast (based on talents) currently able to be cast? | Boolean | **Logic only** |
| `$elementalBlastUsable` | Is Elemental Blast or Earth Shock (based on talents) currently able to be cast? | Boolean | **Logic only** |
| `$earthquakeUsable` | Is Earthquake currently able to be cast? | Boolean | **Logic only** |

#### Enhancement

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance |  |
| `#tempest` | Tempest |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$maelstromWeapon` | Current Maelstrom Weapon | Number |  |
| `$comboPoints` |  |  | Alias for `$maelstromWeapon` |
| `$maelstromWeaponMax` | Maximum Maelstrom Weapon | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$maelstromWeaponMax` |
| `$ascendanceTime` | Duration remaining of Ascendance | Number |  |
| `$tempestStacks` | Number of Tempest charges you currently have | Integer | Needs Cooldown Manager |
| `$tempestStacksMax` | Maximum number of Tempest charges | Integer |  |
| `$tempestTime` | Time remaining on Tempest. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

#### Restoration

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$ascendanceTime` | Duration remaining of Ascendance | Number |  |

---

### Warlock (Live)

#### Affliction

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#seedOfCorruption` | Seed of Corruption |  |
| `#unstableAffliction` | Unstable Affliction |  |
| `#shadowOfDeath` | Shadow of Death |  |
| `#shardInstability` | Shard Instability |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$castingShards` | Soul Shard Fragments from Hardcasting Spells | Number |  |
| `$castingFragments` |  |  | Alias for `$castingShards` |
| `$castingSoulShards` |  |  | Alias for `$castingShards` |
| `$soulShards` | Current Soul Shards | Number |  |
| `$comboPoints` |  |  | Alias for `$soulShards` |
| `$soulShardsMax` | Maximum Soul Shards | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$soulShardsMax` |
| `$soulShardsPlusCasting` | Current Soul Shards Plus Casting | Number |  |
| `$comboPointsPlusCasting` |  |  | Alias for `$soulShardsPlusCasting` |
| `$shardInstabilityTime` | Time remaining on Shard Instability | Number | **Secret**; Needs Cooldown Manager |
| `$shardInstabilityStacks` | Number of Shard Instability stacks | Number | **Secret**; Needs Cooldown Manager |
| `$shardInstabilityMaxStacks` | Maximum number of Shard Instability stacks | Integer |  |

#### Demonology

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#shadowBolt` | Shadow Bolt |  |
| `#demonbolt` | Demonbolt |  |
| `#infernalBolt` | Infernal Bolt |  |
| `#ruination` | Ruination |  |
| `#handOfGuldan` | Hand of Gul'dan |  |
| `#shadowOfDeath` | Shadow of Death |  |
| `#summonFelguard` | Summon Felguard |  |
| `#callDreadstalkers` | Call Dreadstalkers |  |
| `#demonicCore` | Demonic Core |  |
| `#doa` | Dominion of Argus |  |
| `#demonicArt` | Current Demonic Art |  |
| `#diabolicRitual` | Current Diabolic Ritual |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$castingShards` | Soul Shard Fragments from Hardcasting Spells | Number |  |
| `$castingFragments` |  |  | Alias for `$castingShards` |
| `$castingSoulShards` |  |  | Alias for `$castingShards` |
| `$soulShards` | Current Soul Shards | Number |  |
| `$comboPoints` |  |  | Alias for `$soulShards` |
| `$soulShardsMax` | Maximum Soul Shards | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$soulShardsMax` |
| `$soulShardsPlusCasting` | Current Soul Shards Plus Casting | Number |  |
| `$comboPointsPlusCasting` |  |  | Alias for `$soulShardsPlusCasting` |
| `$demonicCoreTime` | Time remaining on Demonic Core | Number | **Secret**; Needs Cooldown Manager |
| `$demonicCoreStacks` | Number of Demonic Core stacks | Number | **Secret**; Needs Cooldown Manager |
| `$demonicCoreMaxStacks` | Maximum number of Demonic Core stacks | Integer |  |
| `$doaTime` | Time remaining on Dominion of Argus | Number |  |
| `$infernalBoltTime` | Time remaining on the Infernal Bolt proc | Number |  |
| `$ruinationTime` | Time remaining on the Ruination proc | Number |  |
| `$demonicArtTime` | Time remaining on Demonic Art. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |
| `$diabolicRitualTime` | Time remaining on Diabolic Ritual. When used for Boolean logic, it is TRUE or FALSE due to the underlying values being secret in nature. | Number | **Secret**; Needs Cooldown Manager |

#### Destruction

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#incinerate` | Incinerate |  |
| `#soulFire` | Soul Fire |  |
| `#infernalBolt` | Infernal Bolt |  |
| `#chaosBolt` | Chaos Bolt |  |
| `#ruination` | Ruination |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$manaMax` | Maximum Mana | Integer |  |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$castingFragments` | Soul Shard Fragments from Hardcasting Spells | Number |  |
| `$castingShards` |  |  | Alias for `$castingFragments` |
| `$castingSoulShards` |  |  | Alias for `$castingFragments` |
| `$resource` |  |  | Alias for `$mana` |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$soulShards` | Current Soul Shards | Number |  |
| `$comboPoints` |  |  | Alias for `$soulShards` |
| `$soulShardsMax` | Maximum Soul Shards | Integer |  |
| `$comboPointsMax` |  |  | Alias for `$soulShardsMax` |
| `$soulShardsPlusCasting` | Current Soul Shards Plus Casting | Number |  |
| `$comboPointsPlusCasting` |  |  | Alias for `$soulShardsPlusCasting` |
| `$infernalBoltTime` | Time remaining on the Infernal Bolt proc | Number |  |
| `$ruinationTime` | Time remaining on the Ruination proc | Number |  |

---

### Warrior (Live)

#### Arms

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#cleave` | Cleave |  |
| `#impendingVictory` | Impending Victory |  |
| `#mortalStrike` | Mortal Strike |  |
| `#rend` | Rend |  |
| `#shieldBlock` | Shield Block |  |
| `#slam` | Slam |  |
| `#whirlwind` | Whirlwind |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number | **Secret** |
| `$resource` |  |  | Alias for `$rage` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |

#### Fury

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#bladestorm` | Bladestorm |  |
| `#enrage` | Enrage |  |
| `#execute` | Execute |  |
| `#impendingVictory` | Impending Victory |  |
| `#shieldBlock` | Shield Block |  |
| `#slam` | Slam |  |
| `#whirlwind` | Whirlwind |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number | **Secret** |
| `$resource` |  |  | Alias for `$rage` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |
| `$casting` | Rage from Hardcasting Spells | Number | Not listed in the options |
| `$wwCharges` | Number of Improved Whirlwind charges | Integer |  |
| `$whirlwindCharges` |  |  | Alias for `$wwCharges` |
| `$wwTime` | Time remaining on Improved Whirlwind buff | Number |  |
| `$whirlwindTime` |  |  | Alias for `$wwTime` |
| `$enrageTime` | Time remaining on Enrage | Number | **Secret**; Needs Cooldown Manager |

#### Protection

##### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ignorePain` | Ignore Pain |  |
| `#impendingVictory` | Impending Victory |  |
| `#shieldBlock` | Shield Block |  |
| `#slam` | Slam |  |
| `#suddenDeath` | Sudden Death |  |
| `#violentOutburst` | Violent Outburst |  |

##### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number | **Secret** |
| `$resource` |  |  | Alias for `$rage` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |
| `$casting` | Rage from Hardcasting Spells | Number | Not listed in the options |
| `$ignorePainTime` | Time remaining on Ignore Pain buff | Number |  |
| `$ignorePainAbsorb` | Amount of damage being absorbed by Ignore Pain | Number | **Secret**; Needs Cooldown Manager |
| `$shieldBlockTime` | Time remaining on Shield Block buff | Number |  |
| `$shieldBlockCharges` | Number of charges of Shield Block available | Integer | **Secret** |
| `$shieldBlockMaxCharges` | Maximum number of charges of Shield Block | Integer | **Secret** |
| `$voTime` | Time remaining on Violent Outburst proc | Number |  |
| `$violentOutburstTime` |  |  | Alias for `$voTime` |

---

## Forever (World of Warcraft: Forever)

### Druid (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#bearForm` | Bear Form |  |
| `#catForm` | Cat Form |  |
| `#claw` | Claw |  |
| `#eclipse` | Eclipse |  |
| `#ferociousBite` | Ferocious Bite |  |
| `#lacerate` | Lacerate |  |
| `#maul` | Maul |  |
| `#primalBite` | Primal Bite |  |
| `#prowl` | Prowl |  |
| `#rake` | Rake |  |
| `#rip` | Rip |  |
| `#shred` | Shred |  |
| `#swipe` | Swipe |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$rage` | Current Rage | Number | **Secret** |
| `$rageMax` | Maximum Rage | Integer |  |
| `$energy` | Current Energy | Number | **Secret** |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$eclipseStacks` | Number of Eclipse charges | Number |  |
| `$eclipseStacksMax` | Maximum number of Eclipse charges | Number |  |
| `$eclipseTime` | Time left on Eclipse | Number |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |

---

### Hunter (Forever)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Mage (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#arcaneBlast` | Arcane Blast |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$arcaneBlastStacks` | Current number of Arcane Blast stacks | Number |  |
| `$arcaneBlastStacksMax` | Maximum number of Arcane Blast stacks | Number |  |
| `$arcaneBlastTime` | Time remaining on your Arcane Blast stacks | Number |  |

---

### Paladin (Forever)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Priest (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#innerFire` | Inner Fire |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$innerFireStacks` | Current number of Inner Fire charges | Number |  |
| `$innerFireStacksMax` | Maximum number of Inner Fire charges | Number |  |
| `$innerFireTime` | Time remaining on your Inner Fire | Number |  |

---

### Rogue (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ambush` | Ambush |  |
| `#backstab` | Backstab |  |
| `#cheapShot` | Cheap Shot |  |
| `#deathMark` | Death Mark |  |
| `#eviscerate` | Eviscerate |  |
| `#exposeArmor` | Expose Armor |  |
| `#garrote` | Garrote |  |
| `#gouge` | Gouge |  |
| `#hemorrhage` | Hemorrhage |  |
| `#kick` | Kick |  |
| `#kidneyShot` | Kidney Shot |  |
| `#mutilate` | Mutilate |  |
| `#rupture` | Rupture |  |
| `#sinisterStrike` | Sinister Strike |  |
| `#sliceAndDice` | Slice and Dice |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$energy` | Current Energy | Number | **Secret** |
| `$resource` |  |  | Alias for `$energy` |
| `$energyPercent` | Current Energy, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$energyPercent` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy being spent by the spell currently being cast | Number |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$sliceAndDiceTime` | Time remaining on your Slice and Dice | Number |  |

---

### Shaman (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#lightningShield` | Lightning Shield |  |
| `#waterShield` | Water Shield |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$shieldOrbs` | Orbs left on Lightning Shield or Water Shield | Number |  |
| `$shieldOrbsMax` | Maximum orbs of Lightning Shield or Water Shield | Number |  |
| `$shieldTime` | Time left on Lightning Shield or Water Shield | Number |  |

---

### Warlock (Forever)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number | **Secret** |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Warrior (Forever)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#battleShout` | Battle Shout |  |
| `#bloodthirst` | Bloodthirst |  |
| `#challengingShout` | Challenging Shout |  |
| `#cleave` | Cleave |  |
| `#concussionBlow` | Concussion Blow |  |
| `#deathWish` | Death Wish |  |
| `#demoralizingShout` | Demoralizing Shout |  |
| `#disarm` | Disarm |  |
| `#execute` | Execute |  |
| `#hamstring` | Hamstring |  |
| `#heroicStrike` | Heroic Strike |  |
| `#intercept` | Intercept |  |
| `#intimidatingShout` | Intimidating Shout |  |
| `#mockingBlow` | Mocking Blow |  |
| `#mortalStrike` | Mortal Strike |  |
| `#overpower` | Overpower |  |
| `#piercingHowl` | Piercing Howl |  |
| `#pummel` | Pummel |  |
| `#rend` | Rend |  |
| `#revenge` | Revenge |  |
| `#shieldBash` | Shield Bash |  |
| `#shieldBlock` | Shield Block |  |
| `#shieldSlam` | Shield Slam |  |
| `#slam` | Slam |  |
| `#spearingStrike` | Spearing Strike |  |
| `#sunderArmor` | Sunder Armor |  |
| `#sweepingStrikes` | Sweeping Strikes |  |
| `#thunderClap` | Thunder Clap |  |
| `#whirlwind` | Whirlwind |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number | **Secret** |
| `$resource` |  |  | Alias for `$rage` |
| `$ragePercent` | Current Rage, as a percentage of maximum | Number | **Secret** |
| `$resourcePercent` |  |  | Alias for `$ragePercent` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |
| `$casting` | Rage being spent by the spell currently being cast | Number |  |

---

## Classic (World of Warcraft Classic)

### Druid (Classic)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#bearForm` | Bear Form |  |
| `#catForm` | Cat Form |  |
| `#claw` | Claw |  |
| `#ferociousBite` | Ferocious Bite |  |
| `#maul` | Maul |  |
| `#prowl` | Prowl |  |
| `#rake` | Rake |  |
| `#rip` | Rip |  |
| `#shred` | Shred |  |
| `#swipe` | Swipe |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$rage` | Current Rage | Number |  |
| `$rageMax` | Maximum Rage | Integer |  |
| `$energy` | Current Energy | Number |  |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |

---

### Hunter (Classic)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Mage (Classic)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Paladin (Classic)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Priest (Classic)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#innerFire` | Inner Fire |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$innerFireStacks` | Current number of Inner Fire charges | Number |  |
| `$innerFireStacksMax` | Maximum number of Inner Fire charges | Number |  |
| `$innerFireTime` | Time remaining on your Inner Fire | Number |  |

---

### Rogue (Classic)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ambush` | Ambush |  |
| `#backstab` | Backstab |  |
| `#cheapShot` | Cheap Shot |  |
| `#eviscerate` | Eviscerate |  |
| `#exposeArmor` | Expose Armor |  |
| `#garrote` | Garrote |  |
| `#gouge` | Gouge |  |
| `#hemorrhage` | Hemorrhage |  |
| `#kick` | Kick |  |
| `#kidneyShot` | Kidney Shot |  |
| `#rupture` | Rupture |  |
| `#sinisterStrike` | Sinister Strike |  |
| `#sliceAndDice` | Slice and Dice |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$energy` | Current Energy | Number |  |
| `$resource` |  |  | Alias for `$energy` |
| `$energyPercent` | Current Energy, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$energyPercent` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy being spent by the spell currently being cast | Number |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$sliceAndDiceTime` | Time remaining on your Slice and Dice | Number |  |

---

### Shaman (Classic)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Warlock (Classic)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Warrior (Classic)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#battleShout` | Battle Shout |  |
| `#bloodthirst` | Bloodthirst |  |
| `#challengingShout` | Challenging Shout |  |
| `#cleave` | Cleave |  |
| `#concussionBlow` | Concussion Blow |  |
| `#deathWish` | Death Wish |  |
| `#demoralizingShout` | Demoralizing Shout |  |
| `#disarm` | Disarm |  |
| `#execute` | Execute |  |
| `#hamstring` | Hamstring |  |
| `#heroicStrike` | Heroic Strike |  |
| `#intercept` | Intercept |  |
| `#intimidatingShout` | Intimidating Shout |  |
| `#mockingBlow` | Mocking Blow |  |
| `#mortalStrike` | Mortal Strike |  |
| `#overpower` | Overpower |  |
| `#piercingHowl` | Piercing Howl |  |
| `#pummel` | Pummel |  |
| `#rend` | Rend |  |
| `#revenge` | Revenge |  |
| `#shieldBash` | Shield Bash |  |
| `#shieldBlock` | Shield Block |  |
| `#shieldSlam` | Shield Slam |  |
| `#slam` | Slam |  |
| `#sunderArmor` | Sunder Armor |  |
| `#sweepingStrikes` | Sweeping Strikes |  |
| `#thunderClap` | Thunder Clap |  |
| `#whirlwind` | Whirlwind |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number |  |
| `$resource` |  |  | Alias for `$rage` |
| `$ragePercent` | Current Rage, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$ragePercent` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |
| `$casting` | Rage being spent by the spell currently being cast | Number |  |

---

## TBC (The Burning Crusade Classic)

### Druid (TBC)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#bearForm` | Bear Form |  |
| `#catForm` | Cat Form |  |
| `#claw` | Claw |  |
| `#ferociousBite` | Ferocious Bite |  |
| `#lacerate` | Lacerate |  |
| `#maim` | Maim |  |
| `#mangleBear` | Mangle (Bear) |  |
| `#mangleCat` | Mangle (Cat) |  |
| `#maul` | Maul |  |
| `#prowl` | Prowl |  |
| `#rake` | Rake |  |
| `#rip` | Rip |  |
| `#shred` | Shred |  |
| `#swipe` | Swipe |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | Number |  |
| `$rage` | Current Rage | Number |  |
| `$rageMax` | Maximum Rage | Integer |  |
| `$energy` | Current Energy | Number |  |
| `$energyMax` | Maximum Energy | Integer |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |

---

### Hunter (TBC)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Mage (TBC)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#arcaneBlast` | Arcane Blast |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$arcaneBlastStacks` | Current number of Arcane Blast stacks | Number |  |
| `$arcaneBlastStacksMax` | Maximum number of Arcane Blast stacks | Number |  |
| `$arcaneBlastTime` | Time remaining on your Arcane Blast stacks | Number |  |

---

### Paladin (TBC)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Priest (TBC)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#innerFire` | Inner Fire |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |
| `$innerFireStacks` | Current number of Inner Fire charges | Number |  |
| `$innerFireStacksMax` | Maximum number of Inner Fire charges | Number |  |
| `$innerFireTime` | Time remaining on your Inner Fire | Number |  |

---

### Rogue (TBC)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ambush` | Ambush |  |
| `#backstab` | Backstab |  |
| `#cheapShot` | Cheap Shot |  |
| `#deadlyThrow` | Deadly Throw |  |
| `#envenom` | Envenom |  |
| `#eviscerate` | Eviscerate |  |
| `#exposeArmor` | Expose Armor |  |
| `#garrote` | Garrote |  |
| `#gouge` | Gouge |  |
| `#hemorrhage` | Hemorrhage |  |
| `#kick` | Kick |  |
| `#kidneyShot` | Kidney Shot |  |
| `#mutilate` | Mutilate |  |
| `#rupture` | Rupture |  |
| `#shiv` | Shiv |  |
| `#sinisterStrike` | Sinister Strike |  |
| `#sliceAndDice` | Slice and Dice |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$energy` | Current Energy | Number |  |
| `$resource` |  |  | Alias for `$energy` |
| `$energyPercent` | Current Energy, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$energyPercent` |
| `$energyMax` | Maximum Energy | Integer |  |
| `$resourceMax` |  |  | Alias for `$energyMax` |
| `$casting` | Energy being spent by the spell currently being cast | Number |  |
| `$comboPoints` | Current Combo Points | Number |  |
| `$comboPointsMax` | Maximum Combo Points | Integer |  |
| `$inStealth` | Are you currently considered to be in stealth? | Boolean | **Logic only** |
| `$sliceAndDiceTime` | Time remaining on your Slice and Dice | Number |  |

---

### Shaman (TBC)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Warlock (TBC)

#### Icons

No icons beyond the shared ones.

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$mana` | Current Mana | Number |  |
| `$resource` |  |  | Alias for `$mana` |
| `$manaPercent` | Current Mana, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | Integer |  |
| `$resourceMax` |  |  | Alias for `$manaMax` |
| `$casting` | Mana being spent by the spell currently being cast | Number |  |

---

### Warrior (TBC)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#battleShout` | Battle Shout |  |
| `#bloodthirst` | Bloodthirst |  |
| `#challengingShout` | Challenging Shout |  |
| `#cleave` | Cleave |  |
| `#commandingShout` | Commanding Shout |  |
| `#concussionBlow` | Concussion Blow |  |
| `#deathWish` | Death Wish |  |
| `#demoralizingShout` | Demoralizing Shout |  |
| `#devastate` | Devastate |  |
| `#disarm` | Disarm |  |
| `#execute` | Execute |  |
| `#hamstring` | Hamstring |  |
| `#heroicStrike` | Heroic Strike |  |
| `#intercept` | Intercept |  |
| `#intervene` | Intervene |  |
| `#intimidatingShout` | Intimidating Shout |  |
| `#mockingBlow` | Mocking Blow |  |
| `#mortalStrike` | Mortal Strike |  |
| `#overpower` | Overpower |  |
| `#piercingHowl` | Piercing Howl |  |
| `#pummel` | Pummel |  |
| `#rampage` | Rampage |  |
| `#rend` | Rend |  |
| `#revenge` | Revenge |  |
| `#shieldBash` | Shield Bash |  |
| `#shieldBlock` | Shield Block |  |
| `#shieldSlam` | Shield Slam |  |
| `#slam` | Slam |  |
| `#spellReflection` | Spell Reflection |  |
| `#sunderArmor` | Sunder Armor |  |
| `#sweepingStrikes` | Sweeping Strikes |  |
| `#thunderClap` | Thunder Clap |  |
| `#whirlwind` | Whirlwind |  |

#### Values

| Variable | Description | Type | Notes |
| - | - | - | - |
| `$rage` | Current Rage | Number |  |
| `$resource` |  |  | Alias for `$rage` |
| `$ragePercent` | Current Rage, as a percentage of maximum | Number |  |
| `$resourcePercent` |  |  | Alias for `$ragePercent` |
| `$rageMax` | Maximum Rage | Integer |  |
| `$resourceMax` |  |  | Alias for `$rageMax` |
| `$casting` | Rage being spent by the spell currently being cast | Number |  |
