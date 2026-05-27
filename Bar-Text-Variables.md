# List of Bar Text Variables

Complete reference of every bar text variable and icon available in TwintopInsanityBar, organized by specialization.

## How Bar Text Variables Work

### Value Variables (`$variable`)

Prefixed with `$`. At runtime, each variable is replaced with its current formatted value. Example: `$insanity / $insanityMax` might render as `78 / 100`.

### Icon Variables (`#icon`)

Prefixed with `#`. Displays the icon of the associated spell or ability inline in bar text. Two special patterns allow arbitrary icons:

- `#item_ITEMID_` — any item icon by item ID (e.g., `#item_18609_`)
- `#spell_SPELLID_` — any spell icon by spell ID (e.g., `#spell_2691_`)

### Aliases

Variables marked as **Alias** are convenience names that resolve to the same value as another variable. For example, `$resource` always aliases whatever the spec's primary resource variable is (`$insanity`, `$fury`, `$mana`, etc.). Aliases do not appear in the addon's settings variable list but work in bar text.

### Logic-Only Variables

Variables marked as **Logic only** are boolean flags — they resolve to `true` or `false` at runtime and are intended for use inside conditional expressions rather than direct display. They drive conditional bar text sections using the syntax below.

#### Conditional Syntax

Bar text supports inline conditionals using curly braces for the condition and square brackets for the output:

| Pattern | Description | Example |
| - | - | - |
| `{$VAR}[text]` | Show `text` when `$VAR` is true | `{$inCombat}[In Combat for $inCombatTime sec]` |
| `{$VAR}[true text][false text]` | If/else — show one branch or the other | `{$inCombat}[Combat][ OOC]` |
| `{!$VAR}[text]` | NOT — show `text` when `$VAR` is false | `{!$inCombat}[Not in combat]` |
| `{$A&$B}[text]` | AND — both must be true | `{$inCombat&$earthShockUsable}[ES Ready!]` |
| `{$A\|$B}[text]` | OR — at least one must be true | `{$starsurgeUsable\|$starfallUsable}[Spender ready]` |
| `{!$A&($B\|$C)}[text]` | Complex boolean with parentheses | |
| `{$resource*2>=$resourceMax}[text]` | Arithmetic/comparison expression | `{$resource>=$resourceMax}[CAPPED]` |

Conditionals can be nested inside the true/false branches: `{$A}[A is true {$B}[and B too][but not B]][A is false]`.

### Conditional Variables

Variables marked as **Conditional** display a value only while a specific condition is true (e.g., a buff is active, a spell is being cast). When the condition is not met, the variable resolves to an empty string. They can also be used inside `{...}[...]` conditional blocks.

---

## Shared Variables (All Specializations)

These variables are available to every supported specialization.

### Shared Icons

| Variable | Description |
| - | - |
| `#casting` | Icon of the resource generating/spending spell currently being hardcast |
| `#item_ITEMID_` | Any item's icon by item ID (e.g., `#item_18609_`) |
| `#spell_SPELLID_` | Any spell's icon by spell ID (e.g., `#spell_2691_`) |

### Shared Values

| Variable | Description | Notes |
| - | - | - |
| `$gcd` | Current GCD, in seconds | |
| `$haste` | Current Haste % | |
| `$hastePercent` | | Alias for `$haste` |
| `$hasteRating` | Current Haste rating | |
| `$crit` | Current Critical Strike % | |
| `$critPercent` | | Alias for `$crit` |
| `$critRating` | Current Critical Strike rating | |
| `$mastery` | Current Mastery % | |
| `$masteryPercent` | | Alias for `$mastery` |
| `$masteryRating` | Current Mastery rating | |
| `$vers` | Current Versatility % (offensive) | |
| `$versPercent` | | Alias for `$vers` |
| `$versatility` | | Alias for `$vers` |
| `$oVers` | | Alias for `$vers` |
| `$oVersPercent` | | Alias for `$vers` |
| `$dVers` | Current Versatility % (defensive) | |
| `$dVersPercent` | | Alias for `$dVers` |
| `$versRating` | Current Versatility rating | |
| `$versatilityRating` | | Alias for `$versRating` |
| `$int` | Current Intellect | |
| `$intellect` | | Alias for `$int` |
| `$agi` | Current Agility | |
| `$agility` | | Alias for `$agi` |
| `$str` | Current Strength | |
| `$strength` | | Alias for `$str` |
| `$stam` | Current Stamina | |
| `$stamina` | | Alias for `$stam` |
| `$health` | Current health | |
| `$healthMax` | Maximum health | |
| `$healthPercent` | Current health percentage | |
| `$inCombat` | Are you currently in combat? | **Logic only** — valid only while in combat |
| `$inCombatTime` | Time since entering combat | **Conditional** — valid only while in combat |

---

## Death Knight

All three Death Knight specializations share the runic-power and rune variables below. Blood adds Bone Shield tracking on top of that.

### Shared (Blood / Frost / Unholy)

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$runicPower` | Current Runic Power | |
| `$resource` | | Alias for `$runicPower` |
| `$runicPowerMax` | Maximum Runic Power | |
| `$resourceMax` | | Alias for `$runicPowerMax` |
| `$runesReadyCount` | Number of Runes ready for use | **Conditional** — valid only if at least 1 rune is ready |
| `$rune1Time` | Rune 1 recharge time remaining | **Conditional** — valid only while rune 1 is recharging |
| `$rune2Time` | Rune 2 recharge time remaining | **Conditional** — valid only while rune 2 is recharging |
| `$rune3Time` | Rune 3 recharge time remaining | **Conditional** — valid only while rune 3 is recharging |
| `$rune4Time` | Rune 4 recharge time remaining | **Conditional** — valid only while rune 4 is recharging |
| `$rune5Time` | Rune 5 recharge time remaining | **Conditional** — valid only while rune 5 is recharging |
| `$rune6Time` | Rune 6 recharge time remaining | **Conditional** — valid only while rune 6 is recharging |
| `$rune1Ready` | Is Rune 1 ready for use? | **Logic only** — valid only when rune 1 is ready |
| `$rune2Ready` | Is Rune 2 ready for use? | **Logic only** — valid only when rune 2 is ready |
| `$rune3Ready` | Is Rune 3 ready for use? | **Logic only** — valid only when rune 3 is ready |
| `$rune4Ready` | Is Rune 4 ready for use? | **Logic only** — valid only when rune 4 is ready |
| `$rune5Ready` | Is Rune 5 ready for use? | **Logic only** — valid only when rune 5 is ready |
| `$rune6Ready` | Is Rune 6 ready for use? | **Logic only** — valid only when rune 6 is ready |

### Blood (additional)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#boneShield` | Bone Shield | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$boneShieldStacks` | Current Bone Shield stacks | |
| `$boneShieldStacksMax` | Maximum Bone Shield stacks | |

---

## Demon Hunter

### Havoc

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#annihilation` | Annihilation | |
| `#bladeDance` | Blade Dance | |
| `#blindFury` | Blind Fury | |
| `#chaosNova` | Chaos Nova | |
| `#chaosStrike` | Chaos Strike | |
| `#deathSweep` | Death Sweep | |
| `#eyeBeam` | Eye Beam | |
| `#metamorphosis` | Metamorphosis | |
| `#meta` | | Alias for `#metamorphosis` |
| `#voidMetamorphosis` | | Alias for `#metamorphosis` |
| `#voidMeta` | | Alias for `#metamorphosis` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$fury` | Current Fury | |
| `$resource` | | Alias for `$fury` |
| `$furyMax` | Maximum Fury | |
| `$resourceMax` | | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | **Conditional** — valid only while casting |
| `$metaTime` | Time remaining on Metamorphosis buff | **Conditional** — valid only while Metamorphosis is active |
| `$metamorphosisTime` | | Alias for `$metaTime` |
| `$voidMetaTime` | | Alias for `$metaTime` |
| `$voidMetamorphosisTime` | | Alias for `$metaTime` |

### Vengeance

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#metamorphosis` | Metamorphosis | |
| `#meta` | | Alias for `#metamorphosis` |
| `#voidMetamorphosis` | | Alias for `#metamorphosis` |
| `#voidMeta` | | Alias for `#metamorphosis` |
| `#soulFragments` | Soul Fragments | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$fury` | Current Fury | |
| `$resource` | | Alias for `$fury` |
| `$furyMax` | Maximum Fury | |
| `$resourceMax` | | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | **Conditional** — valid only while casting |
| `$soulFragments` | Current Soul Fragments | |
| `$comboPoints` | | Alias for `$soulFragments` |
| `$soulFragmentsMax` | Maximum Soul Fragments | |
| `$comboPointsMax` | | Alias for `$soulFragmentsMax` |
| `$metaTime` | Time remaining on Metamorphosis buff | **Conditional** — valid only while Metamorphosis is active |
| `$metamorphosisTime` | | Alias for `$metaTime` |
| `$voidMetaTime` | | Alias for `$metaTime` |
| `$voidMetamorphosisTime` | | Alias for `$metaTime` |

### Devourer

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#collapsingStar` | Collapsing Star | |
| `#metamorphosis` | Metamorphosis | |
| `#meta` | | Alias for `#metamorphosis` |
| `#voidMetamorphosis` | | Alias for `#metamorphosis` |
| `#voidMeta` | | Alias for `#metamorphosis` |
| `#voidRay` | Void Ray | |
| `#rollingTorment` | Rolling Torment | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$fury` | Current Fury | |
| `$resource` | | Alias for `$fury` |
| `$furyMax` | Maximum Fury | |
| `$resourceMax` | | Alias for `$furyMax` |
| `$casting` | Builder Fury from Hardcasting Spells | **Conditional** — valid only while casting |
| `$soulFragments` | Current Soul Fragments | **Conditional** — valid only while Collapsing Star talent is active and buff is present |
| `$collapsingStar` | | Alias for `$soulFragments` |
| `$collapsingStars` | | Alias for `$soulFragments` |
| `$comboPoints` | | Alias for `$soulFragments` |
| `$soulFragmentsMax` | Maximum Soul Fragments | |
| `$collapsingStarMax` | | Alias for `$soulFragmentsMax` |
| `$collapsingStarsMax` | | Alias for `$soulFragmentsMax` |
| `$comboPointsMax` | | Alias for `$soulFragmentsMax` |
| `$metaTime` | Time remaining on Void Metamorphosis buff | **Conditional** — valid only while Metamorphosis is active |
| `$metamorphosisTime` | | Alias for `$metaTime` |
| `$voidMetaTime` | | Alias for `$metaTime` |
| `$voidMetamorphosisTime` | | Alias for `$metaTime` |
| `$voidRayUsable` | Is Void Ray currently able to be cast? (always false during Void Metamorphosis) | **Logic only** |
| `$collapsingStarUsable` | Is Collapsing Star currently able to be cast? (30+ stacks) | **Logic only** |
| `$collapsingStarsUsable` | | Alias for `$collapsingStarUsable` |
| `$rollingTormentFury` | Bonus Fury from Rolling Torment | **Conditional** — valid only while Rolling Torment is active |

---

## Druid

### Balance

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#wrath` | Wrath | |
| `#starfire` | Starfire | |
| `#starsurge` | Starsurge | |
| `#starfall` | Starfall | |
| `#eclipse` | Dynamic icon showing current Eclipse state | |
| `#celestialAlignment` | Celestial Alignment | |
| `#icoe` | Incarnation: Chosen of Elune | |
| `#coe` | | Alias for `#icoe` |
| `#incarnation` | | Alias for `#icoe` |
| `#incarnationChosenOfElune` | | Alias for `#icoe` |
| `#solar` | Eclipse (Solar) | |
| `#eclipseSolar` | | Alias for `#solar` |
| `#solarEclipse` | | Alias for `#solar` |
| `#lunar` | Eclipse (Lunar) | |
| `#eclipseLunar` | | Alias for `#lunar` |
| `#lunarEclipse` | | Alias for `#lunar` |
| `#soulOfTheForest` | Soul of the Forest | |
| `#stellarFlare` | Stellar Flare | |
| `#newMoon` | New Moon | |
| `#halfMoon` | Half Moon | |
| `#fullMoon` | Full Moon | |
| `#moon` | Dynamic icon showing current moon phase (New / Half / Full) | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$astralPower` | Current Astral Power | |
| `$astralPowerMax` | Maximum Astral Power | |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$energy` | Current Energy | |
| `$energyMax` | Maximum Energy | |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |
| `$rage` | Current Rage | |
| `$rageMax` | Maximum Rage | |
| `$eclipse` | Currently in any kind of Eclipse | **Logic only** |
| `$eclipseTime` | Remaining duration of Eclipse | **Conditional** — valid only while in an Eclipse |
| `$lunar` | Currently in Eclipse (Lunar) | **Logic only** |
| `$lunarEclipse` | | Alias for `$lunar` |
| `$eclipseLunar` | | Alias for `$lunar` |
| `$solar` | Currently in Eclipse (Solar) | **Logic only** |
| `$solarEclipse` | | Alias for `$solar` |
| `$eclipseSolar` | | Alias for `$solar` |
| `$celestialAlignment` | Currently in Celestial Alignment / Incarnation: Chosen of Elune | **Logic only** |
| `$starsurgeUsable` | Is Starsurge currently able to be cast? | **Logic only** |
| `$starfallUsable` | Is Starfall currently able to be cast? | **Logic only** |

### Feral

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#apexPredatorsCraving` | Apex Predator's Craving | |
| `#berserk` | Berserk | |
| `#brutalSlash` | Brutal Slash | |
| `#clearcasting` | Clearcasting | |
| `#feralFrenzy` | Feral Frenzy | |
| `#ferociousBite` | Ferocious Bite | |
| `#incarnation` | Incarnation: Avatar of Ashamane | |
| `#incarnationAvatarOfAshamane` | | Alias for `#incarnation` |
| `#lunarInspiration` | Lunar Inspiration | |
| `#maim` | Maim | |
| `#moonfire` | Moonfire | |
| `#primalWrath` | Primal Wrath | |
| `#rake` | Rake | |
| `#ravage` | Ravage | |
| `#rip` | Rip | |
| `#shred` | Shred | |
| `#swipe` | Swipe | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | **Logic only** |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$energy` | Current Energy | |
| `$energyMax` | Maximum Energy | |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |
| `$rage` | Current Rage | |
| `$rageMax` | Maximum Rage | |
| `$berserkTime` | Time remaining on Berserk or Incarnation: King of the Jungle buff | **Conditional** — valid only while buff is active |
| `$incarnationTime` | | Alias for `$berserkTime` |
| `$incarnationTicks` | Remaining ticks / incoming Combo Points from Incarnation: King of the Jungle | **Conditional** — valid only while Incarnation buff is active |
| `$incarnationTickTime` | Time until next tick / Combo Point from Incarnation: King of the Jungle | **Conditional** — valid only while Incarnation buff is active |
| `$incarnationNextCp` | Next Combo Point number generated by King of the Jungle | **Conditional** — valid only while Incarnation buff is active |
| `$ravageActive` | Is Ravage currently replacing Shred / Brutal Slash? | **Logic only** (hidden alias) |
| `$clearcastingActive` | Is a Clearcasting proc currently active? | **Logic only** |

### Guardian

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#berserk` | Berserk | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$energy` | Current Energy | |
| `$energyMax` | Maximum Energy | |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |
| `$rage` | Current Rage | |
| `$rageMax` | Maximum Rage | |
| `$berserkTime` | Time remaining on Berserk or Incarnation: Guardian of Ursoc buff | **Conditional** — valid only while buff is active |
| `$incarnationTime` | | Alias for `$berserkTime` |

### Restoration (Druid)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#efflorescence` | Efflorescence | |
| `#clearcasting` | Clearcasting | |
| `#incarnation` | Incarnation: Tree of Life | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$energy` | Current Energy | |
| `$energyMax` | Maximum Energy | |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |
| `$rage` | Current Rage | |
| `$rageMax` | Maximum Rage | |
| `$incarnationTime` | Time remaining on Incarnation: Tree of Life | **Conditional** — valid only while buff is active |
| `$efflorescenceTime` | Time remaining on Efflorescence | **Conditional** — valid only while Efflorescence is active |
| `$clearcastingActive` | Is a Clearcasting proc currently active? | **Logic only** |

---

## Evoker

### Devastation

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#dragonrage` | Dragonrage | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$essence` | Current Essence | |
| `$comboPoints` | | Alias for `$essence` |
| `$essenceRegenTime` | Time until next Essence finishes regenerating | **Conditional** — valid only while not at max Essence |
| `$essenceMax` | Maximum Essence | |
| `$comboPointsMax` | | Alias for `$essenceMax` |
| `$dragonrageTime` | Duration remaining of Dragonrage | **Conditional** — valid only while Dragonrage is active |
| `$essenceBurstTime` | Time remaining on Essence Burst buff | **Conditional** — valid only while Essence Burst is active |
| `$essenceBurstStacks` | Current Essence Burst stacks | **Conditional** — valid only while Essence Burst is active |

### Preservation

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$essence` | Current Essence | |
| `$comboPoints` | | Alias for `$essence` |
| `$essenceRegenTime` | Time until next Essence finishes regenerating | **Conditional** — valid only while not at max Essence |
| `$essenceMax` | Maximum Essence | |
| `$comboPointsMax` | | Alias for `$essenceMax` |
| `$essenceBurstTime` | Time remaining on Essence Burst buff | **Conditional** — valid only while Essence Burst is active |
| `$essenceBurstStacks` | Current Essence Burst stacks | **Conditional** — valid only while Essence Burst is active |

### Augmentation

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ebonMight` | Ebon Might | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$essence` | Current Essence | |
| `$comboPoints` | | Alias for `$essence` |
| `$essenceRegenTime` | Time until next Essence finishes regenerating | **Conditional** — valid only while not at max Essence |
| `$essenceMax` | Maximum Essence | |
| `$comboPointsMax` | | Alias for `$essenceMax` |
| `$ebonMightTime` | Time remaining on Ebon Might buff | **Conditional** — valid only while Ebon Might is active |
| `$essenceBurstTime` | Time remaining on Essence Burst buff | **Conditional** — valid only while Essence Burst is active |
| `$essenceBurstStacks` | Current Essence Burst stacks | **Conditional** — valid only while Essence Burst is active |

---

## Hunter

### Beast Mastery

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#beastCleave` | Beast Cleave | |
| `#bestialWrath` | Bestial Wrath | |
| `#cobraShot` | Cobra Shot | |
| `#killCommand` | Kill Command | |
| `#revivePet` | Revive Pet | |
| `#scareBeast` | Scare Beast | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$focus` | Current Focus | |
| `$resource` | | Alias for `$focus` |
| `$focusMax` | Maximum Focus | |
| `$resourceMax` | | Alias for `$focusMax` |
| `$casting` | Spender Focus from Hardcasting Spells | **Conditional** — valid only while casting |
| `$beastCleaveTime` | Time remaining on Beast Cleave effect | **Conditional** — valid only while Beast Cleave is active |
| `$bestialWrathTime` | Duration remaining of Bestial Wrath | **Conditional** — valid only while Bestial Wrath is active |

### Marksmanship

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#aimedShot` | Aimed Shot | |
| `#arcaneShot` | Arcane Shot | |
| `#explosiveShot` | Explosive Shot | |
| `#killShot` | Kill Shot | |
| `#multiShot` | Multi-Shot | |
| `#rapidFire` | Rapid Fire | |
| `#revivePet` | Revive Pet | |
| `#scareBeast` | Scare Beast | |
| `#steadyShot` | Steady Shot | |
| `#trueshot` | Trueshot | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$focus` | Current Focus | |
| `$resource` | | Alias for `$focus` |
| `$focusMax` | Maximum Focus | |
| `$resourceMax` | | Alias for `$focusMax` |
| `$casting` | Builder/Spender Focus from Hardcasting Spells | **Conditional** — valid only while casting |
| `$trueshotTime` | Time remaining on Trueshot buff | **Conditional** — valid only while Trueshot is active |

### Survival

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#killCommand` | Kill Command | |
| `#raptorStrike` | Raptor Strike | |
| `#revivePet` | Revive Pet | |
| `#scareBeast` | Scare Beast | |
| `#takedown` | Takedown | |
| `#tipOfTheSpear` | Tip of the Spear | |
| `#wildfireBomb` | Wildfire Bomb | |
| `#wingClip` | Wing Clip | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$focus` | Current Focus | |
| `$resource` | | Alias for `$focus` |
| `$focusMax` | Maximum Focus | |
| `$resourceMax` | | Alias for `$focusMax` |
| `$casting` | Builder/Spender Focus from Hardcasting Spells | **Conditional** — valid only while casting |
| `$tipOfTheSpear` | Current Tip of the Spear stacks | |
| `$comboPoints` | | Alias for `$tipOfTheSpear` |
| `$tipOfTheSpearMax` | Maximum Tip of the Spear stacks | |
| `$comboPointsMax` | | Alias for `$tipOfTheSpearMax` |
| `$totsTime` | Time remaining on Tip of the Spear buff | **Conditional** — valid only while Tip of the Spear is active |
| `$takedownTime` | Time remaining on Takedown buff | **Conditional** — valid only while Takedown is active |

---

## Mage

### Arcane

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$arcaneCharges` | Current Arcane Charges | |
| `$comboPoints` | | Alias for `$arcaneCharges` |
| `$arcaneChargesMax` | Maximum Arcane Charges | |
| `$comboPointsMax` | | Alias for `$arcaneChargesMax` |

### Fire

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$fireBlastCharges` | Current Fire Blast charges | |
| `$fbCharges` | | Alias for `$fireBlastCharges` |
| `$fireBlastChargesMax` | Maximum Fire Blast charges | |
| `$fbChargesMax` | | Alias for `$fireBlastChargesMax` |
| `$fireBlastTime` | Time until next Fire Blast charge | **Conditional** — valid only while Fire Blast is recharging |
| `$fbTime` | | Alias for `$fireBlastTime` |

### Frost

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$icicles` | Current Icicles | |
| `$comboPoints` | | Alias for `$icicles` |
| `$iciclesMax` | Maximum Icicles | |
| `$comboPointsMax` | | Alias for `$iciclesMax` |

---

## Monk

### Brewmaster

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#niuzao` | Invoke Niuzao, the Black Ox | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$energy` | Current Energy | |
| `$resource` | | Alias for `$energy` |
| `$energyMax` | Maximum Energy | |
| `$resourceMax` | | Alias for `$energyMax` |
| `$casting` | Builder/Spender Energy from Hardcasting Spells | **Conditional** — valid only while casting |
| `$stagger` | Current Stagger | **Conditional** — valid only while Stagger > 0 |
| `$staggerPercent` | Current Stagger Percent | **Conditional** — valid only while Stagger > 0 |
| `$niuzaoTime` | Duration remaining of Invoke Niuzao, the Black Ox | **Conditional** — valid only while Niuzao is active |

### Mistweaver

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#hotjs` | Heart of the Jade Serpent | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |

### Windwalker

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#blackoutKick` | Blackout Kick | |
| `#cracklingJadeLightning` | Crackling Jade Lightning | |
| `#cjl` | | Alias for `#cracklingJadeLightning` |
| `#danceOfChiJi` | Dance of Chi-Ji | |
| `#detox` | Detox | |
| `#disable` | Disable | |
| `#expelHarm` | Expel Harm | |
| `#fistsOfFury` | Fists of Fury | |
| `#fof` | | Alias for `#fistsOfFury` |
| `#hotjs` | Heart of the Jade Serpent | |
| `#paralysis` | Paralysis | |
| `#risingSunKick` | Rising Sun Kick | |
| `#rsk` | | Alias for `#risingSunKick` |
| `#spinningCraneKick` | Spinning Crane Kick | |
| `#sck` | | Alias for `#spinningCraneKick` |
| `#strikeOfTheWindlord` | Strike of the Windlord | |
| `#tigerPalm` | Tiger Palm | |
| `#vivify` | Vivify | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$energy` | Current Energy | |
| `$resource` | | Alias for `$energy` |
| `$energyMax` | Maximum Energy | |
| `$resourceMax` | | Alias for `$energyMax` |
| `$casting` | Builder/Spender Energy from Hardcasting Spells | **Conditional** (hidden) |
| `$chi` | Current Chi | |
| `$comboPoints` | | Alias for `$chi` |
| `$chiMax` | Maximum Chi | |
| `$comboPointsMax` | | Alias for `$chiMax` |

---

## Paladin

### Holy / Protection / Retribution

All three Paladin specializations share the same bar text variables.

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$holyPower` | Current Holy Power | |
| `$comboPoints` | | Alias for `$holyPower` |
| `$holyPowerMax` | Maximum Holy Power | |
| `$comboPointsMax` | | Alias for `$holyPowerMax` |
| `$divinePurposeActive` | Is Divine Purpose currently active? | **Logic only** (hidden alias) |
| `$divinePurposeStacks` | Current Divine Purpose stacks | (hidden alias) |
| `$divinePurposeTime` | Time remaining on Divine Purpose buff | **Conditional** — valid only while Divine Purpose is active |

---

## Priest

### Discipline

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#pwRadiance` | Power Word: Radiance | |
| `#powerWordRadiance` | | Alias for `#pwRadiance` |
| `#af` | Angelic Feather | |
| `#angelicFeather` | | Alias for `#af` |
| `#voidShield` | Void Shield (Master the Darkness) | |
| `#masterTheDarkness` | | Alias for `#voidShield` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$pwRadianceTime` | Time until next Power Word: Radiance charge | **Conditional** — valid only while Power Word: Radiance is recharging |
| `$radianceTime` | | Alias for `$pwRadianceTime` |
| `$powerWordRadianceTime` | | Alias for `$pwRadianceTime` |
| `$pwRadianceCharges` | Current Power Word: Radiance charges | |
| `$radianceCharges` | | Alias for `$pwRadianceCharges` |
| `$powerWordRadianceCharges` | | Alias for `$pwRadianceCharges` |
| `$afTime` | Time remaining on Angelic Feather buff | **Conditional** — valid only while Angelic Feather is active |
| `$afCharges` | Current Angelic Feather charges | |
| `$afMaxCharges` | Maximum Angelic Feather charges | |
| `$surgeOfLight` | Is Surge of Light proc active? | **Logic only** (hidden alias) |
| `$surgeOfLightStacks` | Current Surge of Light stacks | **Conditional** — valid only while Surge of Light is active |
| `$surgeOfLightTime` | Time remaining on Surge of Light buff | **Conditional** — valid only while Surge of Light is active |
| `$voidShieldTime` | Time remaining on Void Shield (Master the Darkness) | **Conditional** — valid only while Void Shield is active |
| `$masterTheDarknessTime` | | Alias for `$voidShieldTime` |

### Holy

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#flashHeal` | Flash Heal | |
| `#apotheosis` | Apotheosis | |
| `#hf` | Holy Fire | |
| `#holyFire` | | Alias for `#hf` |
| `#hwChastise` | Holy Word: Chastise | |
| `#chastise` | | Alias for `#hwChastise` |
| `#holyWordChastise` | | Alias for `#hwChastise` |
| `#hwSanctify` | Holy Word: Sanctify | |
| `#sanctify` | | Alias for `#hwSanctify` |
| `#holyWordSanctify` | | Alias for `#hwSanctify` |
| `#hwSerenity` | Holy Word: Serenity | |
| `#serenity` | | Alias for `#hwSerenity` |
| `#holyWordSerenity` | | Alias for `#hwSerenity` |
| `#lightweaver` | Lightweaver | |
| `#smite` | Smite | |
| `#af` | Angelic Feather | |
| `#angelicFeather` | | Alias for `#af` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$hwChastiseTime` | Time until Holy Word: Chastise comes off cooldown | **Conditional** — valid only while Chastise is on cooldown |
| `$chastiseTime` | | Alias for `$hwChastiseTime` |
| `$holyWordChastiseTime` | | Alias for `$hwChastiseTime` |
| `$hwSanctifyTime` | Time until next Holy Word: Sanctify charge | **Conditional** — valid only while Sanctify is recharging |
| `$sanctifyTime` | | Alias for `$hwSanctifyTime` |
| `$holyWordSanctifyTime` | | Alias for `$hwSanctifyTime` |
| `$hwSanctifyCharges` | Current Holy Word: Sanctify charges | |
| `$sanctifyCharges` | | Alias for `$hwSanctifyCharges` |
| `$holyWordSanctifyCharges` | | Alias for `$hwSanctifyCharges` |
| `$hwSerenityTime` | Time until next Holy Word: Serenity charge | **Conditional** — valid only while Serenity is recharging |
| `$serenityTime` | | Alias for `$hwSerenityTime` |
| `$holyWordSerenityTime` | | Alias for `$hwSerenityTime` |
| `$hwSerenityCharges` | Current Holy Word: Serenity charges | |
| `$serenityCharges` | | Alias for `$hwSerenityCharges` |
| `$holyWordSerenityCharges` | | Alias for `$hwSerenityCharges` |
| `$apotheosisTime` | Time remaining on Apotheosis | **Conditional** — valid only while Apotheosis is active |
| `$lightweaverStacks` | Current Lightweaver stacks | **Conditional** — valid only while Lightweaver is active |
| `$lightweaverTime` | Time remaining on Lightweaver buff | **Conditional** — valid only while Lightweaver is active |
| `$afTime` | Time remaining on Angelic Feather buff | **Conditional** — valid only while Angelic Feather is active |
| `$afCharges` | Current Angelic Feather charges | |
| `$afMaxCharges` | Maximum Angelic Feather charges | |
| `$surgeOfLight` | Is Surge of Light proc active? | **Logic only** (hidden alias) |
| `$surgeOfLightStacks` | Current Surge of Light stacks | **Conditional** — valid only while Surge of Light is active |
| `$surgeOfLightTime` | Time remaining on Surge of Light buff | **Conditional** — valid only while Surge of Light is active |
| `$benediction` | Is Benediction (Holy Word: Serenity-from-PoM buff) currently available? | **Logic only** |

### Shadow

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#swm` | Shadow Word: Madness | |
| `#shadowWordMadness` | | Alias for `#swm` |
| `#entropicRift` | Entropic Rift | |
| `#halo` | Halo | |
| `#mDev` | Mind Devourer | |
| `#mindDevourer` | | Alias for `#mDev` |
| `#mindgames` | Mindgames | |
| `#mb` | Mind Blast | |
| `#mindBlast` | | Alias for `#mb` |
| `#mfi` | Mind Flay: Insanity | |
| `#mindFlayInsanity` | | Alias for `#mfi` |
| `#mf` | Mind Flay | |
| `#mindFlay` | | Alias for `#mf` |
| `#sotv` | Screams of the Void | |
| `#screamsOfTheVoid` | | Alias for `#sotv` |
| `#si` | Shadowy Insight | |
| `#shadowyInsight` | | Alias for `#si` |
| `#vf` | Voidform | |
| `#voidform` | | Alias for `#vf` |
| `#voit` | Void Torrent | |
| `#voidTorrent` | | Alias for `#voit` |
| `#vv` | Void Volley | |
| `#voidVolley` | | Alias for `#vv` |
| `#vt` | Vampiric Touch | |
| `#vampiricTouch` | | Alias for `#vt` |
| `#af` | Angelic Feather | |
| `#angelicFeather` | | Alias for `#af` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$insanity` | Current Insanity | |
| `$resource` | | Alias for `$insanity` |
| `$insanityMax` | Maximum Insanity | |
| `$resourceMax` | | Alias for `$insanityMax` |
| `$casting` | Insanity from Hardcasting Spells | **Conditional** — valid only while casting |
| `$mana` | Current Mana | |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$mfiTime` | Time remaining on Mind Flay: Insanity buff | **Conditional** — valid only while buff is active |
| `$mfiStacks` | Number of stacks of Mind Flay: Insanity buff | **Conditional** — valid only while buff is active |
| `$sotvTime` | Time remaining on Screams of the Void buff | **Conditional** — valid only while buff is active |
| `$entropicRiftTime` | Time remaining on Entropic Rift | **Conditional** — valid only while Entropic Rift is active |
| `$entropicRiftExtensionsRemaining` | Number of duration extensions remaining for Entropic Rift | **Conditional** — valid only while Entropic Rift is active and extensions remain |
| `$vfTime` | Duration remaining of Voidform | **Conditional** — valid only while Voidform is active |
| `$shadowWordMadnessUsable` | Is Shadow Word: Madness currently able to be cast? | **Logic only** |
| `$afTime` | Time remaining on Angelic Feather buff | **Conditional** — valid only while Angelic Feather is active |
| `$afCharges` | Current Angelic Feather charges | |
| `$afMaxCharges` | Maximum Angelic Feather charges | |

---

## Rogue

### Assassination

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#blindside` | Blindside | |
| `#crimsonTempest` | Crimson Tempest | |
| `#ct` | | Alias for `#crimsonTempest` |
| `#deathFromAbove` | Death from Above | |
| `#dismantle` | Dismantle | |
| `#garrote` | Garrote | |
| `#rupture` | Rupture | |
| `#sad` | Slice and Dice | |
| `#sliceAndDice` | | Alias for `#sad` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | **Logic only** |
| `$energy` | Current Energy | |
| `$resource` | | Alias for `$energy` |
| `$energyMax` | Maximum Energy | |
| `$resourceMax` | | Alias for `$energyMax` |
| `$casting` | | Alias (hidden) |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |

### Outlaw

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#adrenalineRush` | Adrenaline Rush | |
| `#betweenTheEyes` | Between the Eyes | |
| `#bladeFlurry` | Blade Flurry | |
| `#bladeRush` | Blade Rush | |
| `#broadside` | Broadside | |
| `#buriedTreasure` | Buried Treasure | |
| `#deathFromAbove` | Death from Above | |
| `#dispatch` | Dispatch | |
| `#dismantle` | Dismantle | |
| `#grandMelee` | Grand Melee | |
| `#opportunity` | Opportunity | |
| `#pistolShot` | Pistol Shot | |
| `#rollTheBones` | Roll the Bones | |
| `#ruthlessPrecision` | Ruthless Precision | |
| `#sad` | Slice and Dice | |
| `#sliceAndDice` | | Alias for `#sad` |
| `#sinisterStrike` | Sinister Strike | |
| `#skullAndCrossbones` | Skull and Crossbones | |
| `#trueBearing` | True Bearing | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | **Logic only** |
| `$energy` | Current Energy | |
| `$resource` | | Alias for `$energy` |
| `$energyMax` | Maximum Energy | |
| `$resourceMax` | | Alias for `$energyMax` |
| `$casting` | | Alias (hidden) |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |

### Subtlety

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#deathFromAbove` | Death from Above | |
| `#dismantle` | Dismantle | |
| `#flagellation` | Flagellation | |
| `#sad` | Slice and Dice | |
| `#sliceAndDice` | | Alias for `#sad` |
| `#shadowTechniques` | Shadow Techniques | |
| `#sod` | Symbols of Death | |
| `#symbolsOfDeath` | | Alias for `#sod` |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$inStealth` | Are you currently considered to be in stealth? | **Logic only** |
| `$energy` | Current Energy | |
| `$resource` | | Alias for `$energy` |
| `$energyMax` | Maximum Energy | |
| `$resourceMax` | | Alias for `$energyMax` |
| `$casting` | | Alias (hidden) |
| `$comboPoints` | Current Combo Points | |
| `$comboPointsMax` | Maximum Combo Points | |

---

## Shaman

### Elemental

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance | |
| `#chainLightning` | Chain Lightning | |
| `#elementalBlast` | Elemental Blast | |
| `#earthShock` | Earth Shock | |
| `#earthquake` | Earthquake | |
| `#eogs` | Echoes of Great Sundering | |
| `#frostShock` | Frost Shock | |
| `#icefury` | Icefury | |
| `#lavaBurst` | Lava Burst | |
| `#lightningBolt` | Lightning Bolt | |
| `#stormkeeper` | Stormkeeper | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$maelstrom` | Current Maelstrom | |
| `$resource` | | Alias for `$maelstrom` |
| `$maelstromMax` | Maximum Maelstrom | |
| `$resourceMax` | | Alias for `$maelstromMax` |
| `$casting` | Maelstrom from Hardcasting Spells | **Conditional** — valid only while casting (includes Chain Lightning) |
| `$mana` | Current Mana | |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$ascendanceTime` | Duration remaining of Ascendance | **Conditional** — valid only while Ascendance is active |
| `$earthShockUsable` | Is Earth Shock or Elemental Blast (based on talents) currently able to be cast? | **Logic only** |
| `$elementalBlastUsable` | Is Elemental Blast or Earth Shock (based on talents) currently able to be cast? | **Logic only** |
| `$earthquakeUsable` | Is Earthquake currently able to be cast? | **Logic only** |

### Enhancement

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$maelstromWeapon` | Current Maelstrom Weapon stacks | |
| `$comboPoints` | | Alias for `$maelstromWeapon` |
| `$maelstromWeaponMax` | Maximum Maelstrom Weapon stacks | |
| `$comboPointsMax` | | Alias for `$maelstromWeaponMax` |
| `$ascendanceTime` | Duration remaining of Ascendance | **Conditional** — valid only while Ascendance is active |

### Restoration (Shaman)

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ascendance` | Ascendance | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$ascendanceTime` | Duration remaining of Ascendance | **Conditional** — valid only while Ascendance is active |

---

## Warlock

### Affliction

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$soulShards` | Current Soul Shards | |
| `$comboPoints` | | Alias for `$soulShards` |
| `$soulShardsMax` | Maximum Soul Shards | |
| `$comboPointsMax` | | Alias for `$soulShardsMax` |

### Demonology

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$resource` | | Alias for `$mana` |
| `$manaPercent` | Current Mana Percentage | |
| `$resourcePercent` | | Alias for `$manaPercent` |
| `$manaMax` | Maximum Mana | |
| `$resourceMax` | | Alias for `$manaMax` |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$soulShards` | Current Soul Shards | |
| `$comboPoints` | | Alias for `$soulShards` |
| `$soulShardsMax` | Maximum Soul Shards | |
| `$comboPointsMax` | | Alias for `$soulShardsMax` |

### Destruction

#### Icons

No additional icons beyond shared.

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$mana` | Current Mana | |
| `$manaPercent` | Current Mana Percentage | |
| `$manaMax` | Maximum Mana | |
| `$casting` | Mana from Hardcasting Spells | **Conditional** — valid only while casting |
| `$castingFragments` | Soul Shard fragments generated by the spell currently being hardcast | **Conditional** — valid only while casting |
| `$soulShards` | Current Soul Shards | |
| `$soulShardsMax` | Maximum Soul Shards | |
| `$resource` | | Alias for `$soulShards` |
| `$resourceMax` | | Alias for `$soulShardsMax` |
| `$resourceTotal` | | Alias (hidden) |
| `$resourcePercent` | | Alias (hidden) |

> **Note:** Unlike Affliction/Demonology, Destruction's `$resource` aliases `$soulShards` (not `$mana`). It also includes `$resourceTotal` and `$resourcePercent` as hidden aliases.

---

## Warrior

### Arms

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#cleave` | Cleave | |
| `#impendingVictory` | Impending Victory | |
| `#mortalStrike` | Mortal Strike | |
| `#rend` | Rend | |
| `#shieldBlock` | Shield Block | |
| `#slam` | Slam | |
| `#whirlwind` | Whirlwind | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$rage` | Current Rage | |
| `$resource` | | Alias for `$rage` |
| `$rageMax` | Maximum Rage | |
| `$resourceMax` | | Alias for `$rageMax` |

### Fury

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#bladestorm` | Bladestorm | |
| `#execute` | Execute | |
| `#impendingVictory` | Impending Victory | |
| `#shieldBlock` | Shield Block | |
| `#slam` | Slam | |
| `#whirlwind` | Whirlwind | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$rage` | Current Rage | |
| `$resource` | | Alias for `$rage` |
| `$rageMax` | Maximum Rage | |
| `$resourceMax` | | Alias for `$rageMax` |
| `$casting` | | Alias (hidden) |
| `$wwCharges` | Current Whirlwind stacks (Improved Whirlwind buff) | |
| `$whirlwindCharges` | | Alias for `$wwCharges` |
| `$wwTime` | Time remaining on Whirlwind / Improved Whirlwind buff | **Conditional** — valid only while the buff is active |
| `$whirlwindTime` | | Alias for `$wwTime` |

### Protection

#### Icons

| Variable | Description | Notes |
| - | - | - |
| `#ignorePain` | Ignore Pain | |
| `#impendingVictory` | Impending Victory | |
| `#rend` | Rend | |
| `#shieldBlock` | Shield Block | |
| `#slam` | Slam | |
| `#suddenDeath` | Sudden Death | |

#### Values

| Variable | Description | Notes |
| - | - | - |
| `$rage` | Current Rage | |
| `$resource` | | Alias for `$rage` |
| `$rageMax` | Maximum Rage | |
| `$resourceMax` | | Alias for `$rageMax` |
| `$casting` | | Alias (hidden) |
| `$ignorePainTime` | Time remaining on Ignore Pain buff | **Conditional** — valid only while Ignore Pain is active |
| `$ignorePainAbsorb` | Amount of damage being absorbed by Ignore Pain | |
| `$shieldBlockTime` | Time remaining on Shield Block buff | **Conditional** — valid only while Shield Block is active |
| `$shieldBlockCharges` | Number of charges of Shield Block available | **Conditional** — valid only when charges > 0 |
| `$shieldBlockMaxCharges` | Maximum number of charges of Shield Block | **Conditional** — valid only when charges > 0 |
