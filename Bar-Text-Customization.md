# THIS HAS NOT BEEN UPDATED FOR DRAGONFLIGHT! USE THE VARIABLES IN-GAME IN THE OPTIONS MENU

Twintop's Resource Bar allows for extensive customization of it's text with many variables, spell icons, and limited support for Boolean logic.

# Boolean Logic
Simple Boolean logic can be used on any of the variables listed below (not icons!). The general format for a simple if/else expression is:

`{$variable}[Printed if TRUE]`

`{$variable}[Printed if TRUE][Printed if FALSE]`

The ELSE/FALSE component is optional. IF/ELSE expressions can not be nested and presently does not support AND or OR operations. NOT (!) is supported on the variable as such:

`{!$variable}[Printed if TRUE][Printed if FALSE]`

A variable is considered TRUE if it has a value other than 0, NIL, or FALSE.

**Examples**
For the given text:

`{$vfTime}[IF - We are in Voidform][ELSE - We are NOT in Voidform]`

Assuming you are in Voidform, then $vfTime will be greater than 0. When used as a varible $vfTime will be TRUE, so the result would be: 

`IF - We are in Voidform`

When you drop out of Voidform, $vfTime = 0, which is FALSE. The result then would be:

`ELSE - We are NOT in Voidform`

If we change the text to swap positions and to introduce a NOT (!):

`{!$vfTime}[IF - We are NOT in Voidform][ELSE - We are in Voidform]`

Then, when you are in Voidform, the text will read:

`ELSE - We are in Voidform` 

## Expressions

Support for expressions was added in 9.2.5.0-release and works side-by-side with the above simple TRUE/FALSE logic. Expressions allow for full equations (`+`, `-`, `*`, `/`) and value comparisons operators (`>`, `>=`, `<`, `<=`, `=`, `!=`) when performing logic tests. 

**Examples**

If we want to have text show up only when Shadow Word: Pain has less than 5sec left on it:

`{$swpTime<5}[Refresh #swp]`

If we want to have the same text to show up only when we are not in Voidform:

`{$swpTime<5&!$vfTime}[Refresh #swp]` or `{$swpTime<5&$vfTime=0}[Refresh #swp]`, both are equivalent.

# Shadow Priest
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$insanity<br>$resource|10|Current Insanity.
$insanityMax<br>$resourceMax|100|Maximum Insanity. **When used as a logic variable, always TRUE!**
$casting|10|Current Insanity incoming from the spell presently being hardcast.
$passive|10|Passive Insanity incoming. Includes incoming Insanity from Shadowfiend/Mindbender (depends on settings), Auspicious Spirits, Death and Madness, and Eternal Call to the Void's Void Lasher and Void Tentacle procs.
$insanityPlusCasting<br>$resourcePlusCasting|20|Current + Casting Insanity total.
$insanityPlusPassive<br>$resourcePlusPassive|20|Current + Passive Insanity total.
$insanityTotal<br>$resourceTotal|30|Current + Passive + Casting Insanity total.
$overcap<br>$insanityOvercap<br>$resourceOverap|true/false|Is the current cast going to push you over maximum Insanity. **Logic variable only!**
$damInsanity|40|Insanity from Death and Madness.
$damTicks|2|Number of ticks left on Death and Madness.
$mbInsanity|40|Insanity from Shadowfiend/Mindbender (per settings).
$mbGcds|4|Number of GCDs left on Shadowfiend/Mindbender.
$mbSwings|5|Number of swings left on Shadowfiend/Mindbender.
$mbTime|6.0|Time left on Shadowfiend/Mindbender.
$wfInsanity|40|Insanity from Wrathful Faerie and Wrathful Faerie Fermata (per settings).
$wfGcds|4|Number of GCDs left on Wrathful Faerie (or Wrathful Faerie Fermata, whichever is longer).
$wfProcs|5|Guessed number of Procs left on Wrathful Faerie (or Wrathful Faerie Fermata, whichever is higher).
$wfTime|6.0|Time left on Wrathful Faerie (or Wrathful Faerie Fermata, whichever is longer).
$cttvEquipped|true/false|Checks if you have Call to the Void equipped. **Logic variable only!**
$ecttvCount|2|Number of active Void Tendrils and Void Lashers.
$loiInsanity|15|Insanity from all Void Tendrils and Void Lashers.
$loiTicks|5|Number of ticks remaining for all active Void Tendrils and Void Lashers.
$asInsanity|10|Insanity from Auspicious Spirits.
$asCount|5|Number of Auspicious Spirits in flight towards targets.
$swpCount|5|Total number of targets afflicted by your Shadow Word: Pain.
$swpTime|2.3|Time remaining on Shadow Word: Pain on your current target.
$vtCount|5|Total number of targets afflicted by your Vampiric Touch.
$vtTime|2.3|Time remaining on Vampiric Touch on your current target.
$dpCount|1|Total number of targets afflicted by your Devouring Plague.
$dpTime|2.3|Time remaining on Devouring Plague on your current target.
$mdTime|5.6|Time remaining on Mind Devourer buff, in seconds.
$tofTime|5.6|Time remaining on Twist of Fate buff, in seconds.
$vfTime|12.3|Duration remaining of Voidform, in seconds.
$hvTime|12.3|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Does not account for Crit %.
$vbCasts|2|Number of Void Bolt casts remaining during this Hungering Void's Voidform. Does not account for Crit%.
$hvAvgTime|12.3|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Includes average Crit % for double duration extension gains.
$vbAvgCasts|2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions. Includes average Crit% for double duration extension gains.
$s2m<br>$surrenderToMadness|true/false|Is Surrender to Madness currently talented. **Logic variable only!**
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Insanity generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#vf<br>#voidform|Voidform
#vb<br>#voidBolt|Void Bolt
#mb<br>#mindBlast|Mind Blast
#mf<br>#mindFlay|Mind Flay
#ms<br>#mindSear|Mind Sear
#voit<br>#voidTorrent|Void Torrent
#dam<br>#deathAndMadness|Death and Madness
#swp<br>#shadowWordPain|Shadow Word: Pain
#vt<br>#vampiricTouch|Vampiric Touch
#dp<br>#devouringPlague|Devouring Plague
#mDev<br>#mindDevourer|Mind Devourer
#tof<br>#twistOfFate|Twist of Fate
#as<br>#auspiciousSpirits|Auspicious Spirits
#sa<br>#shadowyApparition|Shadowy Apparition
#sf<br>#shadowfiend<br>#mindbender|Mindbender/Shadowfiend
#wf<br>#wrathfulFaerie|Wrathful Faerie
#ecttv<br>#tb|Eternal Call to the Void
#loi|Lash of Insanity
#s2m<br>#surrenderToMadness|Surrender to Madness
#md<br>#massDispel|Mass Dispel


# Holy Priest
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$mana<br>$resource|37k|Current Mana.
$manaPercent<br>$resourcePercent|98.6|Current Mana Percentage.
$manaMax<br>$resourceMax|50k|Maximum Mana.
$casting|-1.8k|Mana from Hardcasting Spells.
$passive|3.3k|Mana from Passive Sources.
$manaPlusCasting<br>$resourcePlusCasting|30.9k|Current + Casting Mana Total.
$manaPlusPassive<br>$resourcePlusPassive|40.5k|Current + Passive Mana Total.
$manaTotal<br>$resourceTotal|35.1k|Current + Passive + Casting Mana Total.
$hwChastiseTime<br>$chastiseTime<br>$holyWordChastiseTime|5.6|Time left on Holy Word: Chastise's cooldown.
$hwSanctifyTime<br>$sanctifyTime<br>$holyWordSanctifyTime|5.6|Time left on Holy Word: Sanctify's cooldown.
$hwSerenityTime<br>$serenityTime<br>$holyWordSerenityTime|5.6|Time left on Holy Word: Serenity's cooldown.
$apotheosisTime|5.6|Time remaining on Apotheosis.
$solStacks|2|Number of Surge of Light stacks.
$solTime|5.6|Time left on Surge of Light.
$fcEquipped|true/false|Checks if you have Flash Concentration equipped. **Logic variable only!**
$fcStacks|5|Number of Flash Concentration stacks.
$fcTime|5.6|Time left on Flash Concentration.
$sohMana|2.3k|Mana from Symbol of Hope.
$sohTime|5.6|Time left on Symbol of Hope.
$sohTicks|4|Number of ticks left from Symbol of Hope.
$innervateMana|2.3k|Passive mana regen while Innervate is active.
$innervateTime|5.6|Time left on Innervate.
$mttMana|2k|Bonus passive mana regen while Mana Tide Totem is active.
$mttTime|5.6|Time left on Mana Tide Totem.
$wfMana|2.3k|Mana from Wrathful Faerie (per settings).
$wfGcds|4|Number of GCDs left on Wrathful Faerie.
$wfProcs|5|Number of Procs left on Wrathful Faerie.
$wfTime|6.0|Time left on Wrathful Faerie.
$pscMana|8k|Mana while channeling of Potion of Spiritual Clarity.
$pscTicks|4|Number of ticks left channeling Potion of Spiritual Clarity.
$pscTime|5.6|Amount of time, in seconds, remaining of your channel of Potion of Spiritual Clarity.
$potionCooldown|1:28|How long, in seconds, is left on your potion's cooldown in MM:SS format.
$potionCooldownSeconds|128.5|How long, in seconds, is left on your potion's cooldown in seconds.
$swpCount|5|Number of Shadow Word: Pains active on targets.
$swpTime|2.3|Time remaining on Shadow Word: Pain on your current target.
$ttd|1:23|Time To Die of current target in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Insanity generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#apotheosis|Apotheosis
#bh<br>#bindingHeal|Binding Heal
#coh<br>#circleOfHealing|Circle of Healing
#fc<br>#flashConcentration|Flash Concentration
#flashHeal|Flash Heal
#ha<br>#harmoniousApparatus|Harmonious Apparatus
#heal|Heal
#hf<br>#holyFire|Holy Fire
#ho<br>#holyOration|Holy Oration
#hwChastise<br>#chastise<br>#holyWordChastise|Holy Word: Chastise
#hwSanctify<br>#sanctify<br>#holyWordSanctify|Holy Word: Sanctify
#hwSerenity<br>#serenity<br>#holyWordSerenity|Holy Word: Serenity
#innervate|Innervate
#lotn<br>#lightOfTheNaaru|Light of the Naaru
#mtt<br>#manaTideTotem|Mana Tide Totem
#poh<br>#prayerOfHealing|Prayer of Healing
#pom<br>#prayerOfMending|Prayer of Mending
#renew|Renew
#smite|Smite
#soh<br>#symbolOfHope|Symbol of Hope
#sol<br>#surgeOfLight|Surge of Light
#wf<br>#wrathfulFaerie|Wrathful Faerie
#psc<br>#potionOfSpiritualClarity|Potion of Spiritual Clarity
#swp<br>#shadowWordPain|Shadow Word: Pain


# Elemental Shaman
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$maelstrom<br>$resource|10|Current Maelstrom.
$maelstromMax<br>$resourceMax|100|Maximum Maelstrom. **When used as a logic variable, always TRUE!**
$casting|10|Current Maelstrom incoming from the spell presently being hardcast.
$passive|10|Passive Maelstrom incoming. **Currently always FALSE!**
$maelstromPlusCasting<br>$resourcePlusCasting|20|Current + Casting Maelstrom total.
$maelstromPlusPassive<br>$resourcePlusPassive|20|Current + Passive Maelstrom total.
$maelstromTotal<br>$resourceTotal|30|Current + Passive + Casting Maelstrom total.
$overcap<br>$maelstromOvercap<br>$resourceOverap|true/false|Is the current cast going to push you over maximum Maelstrom. **Logic variable only!**
$fsCount|1|Total number of targets afflicted by your Flame Shock.
$fsTime|2.3|Time remaining on Flame Shock on your current target.
$ifStacks|4|Number of Icefury stacks allowing for instant-cast and Maelstrom generating Frost Shock casts remaining.
$ifMaelstrom|4|Total Maelstrom from available Icefury instant-cast Frost Shock casts remaining.
$ifTime|4|Time remaining on Icefury buff.
$skStacks|Number of Stormkeeper stacks remaining.
$skTime|Time remaining on Stormkeeper buff.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Maelstrom generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#chainLightning|Chain Lightning
#elementalBlast|Elemental Blast
#flameShock|Flame Shock
#frostShock|Frost Shock
#icefury|Icefury
#lavaBeam|Lava Beam
#lavaBurst|Lava Burst
#lightningBolt|Lightning Bolt
#lightningShield|Lightning Shield
#stormkeeper|Stormkeeper

# Balance Druid
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$astralPower<br>$resource|10|Current Astral Power.
$astralPowerMax<br>$resourceMax|100|Maximum Astral Power. **When used as a logic variable, always TRUE!**
$casting|10|Current Astral Power incoming from the spell presently being hardcast.
$passive|10|Passive Astral Power incoming from Fury of Elune and Nature's Balance.
$astralPowerPlusCasting<br>$resourcePlusCasting|20|Current + Casting Astral Power total.
$astralPowerPlusPassive<br>$resourcePlusPassive|20|Current + Passive Astral Power total.
$astralPowerTotal<br>$resourceTotal|30|Current + Passive + Casting Astral Power total.
$overcap<br>$astralPowerOvercap<br>$resourceOverap|true/false|Is the current cast going to push you over maximum Astral Power. **Logic variable only!**
$sunfireCount|3|Total number of targets afflicted by your Sunfire.
$sunfireTime|2.3|Time remaining on Sunfire on your current target.
$moonfireCount|3|Total number of targets afflicted by your Moonfire.
$moonfireTime|2.3|Time remaining on Moonfire on your current target.
$stellarFlareCount|3|Total number of targets afflicted by your Stellar Flare.
$stellarFlareTime|2.3|Time remaining on Stellar Flare on your current target.
$foeAstralPower|1|Passive Astral Power incoming from Fury of Elune.
$foeTicks|10|Number of ticks of Fury of Elune remaining.
$foeTime|4.5|Amount of time remaining on Fury of Elune's effect.
$moonkinForm|true/false|Are you currently in Moonkin Form. **Logic variable only!**
$eclispe|true/false|Are you currently in any Eclipse, Celestial Alignment, or Incarnation: Chosen of Elune. **Logic variable only!**
$eclipse Time|12.3|Remaining duration of Eclipse in seconds.
$lunar<br>$lunarEclipse<br>$eclispeLunar|true/false|Are you currently in Eclipse (Lunar). **Logic variable only!**
$solar<br>$solarEclipse<br>$eclispeSolar|true/false|Are you currently in Eclipse (Solar). **Logic variable only!**
$celestialAlignment|true/false|Are you currently in/using Celestial Alignment or Incarnation: Chosen of Elune. **Logic variable only!**
$oneths|true/false|Do you currently have either Oneth's Clear Vision or Oneth's Perception proc up. **Logic variable only!**
$onethsClearVision|true/false|Do you currently have the Oneth's Clear Vision proc up. **Logic variable only!**
$onethsPerception|true/false|Do you currently have the Oneth's Perception proc up. **Logic variable only!**
$onethsTime|12.3|Remaining duration of an active Oneth's buff, in seconds.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Astral Power generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#wrath|Wrath
#moonkinForm|Moonkin Form
#starfire|Starfire
#sunfire|Sunfire
#moonfire|Moonfire
#starsurge|Starsurge
#starfall|Starfall
#eclipse|Current Eclipse icon out of Celestial Alignment, Incarnation: Chosen of Elune, Eclipse (Solar), and Eclipse (Lunar). If not active, defaults to Celestial Alignment
#celestialAlignment|Celestial Alignment
#ioce<br>#coe<br>#incarnation<br>#incarnationChosenOfElune|Incarnation: Chosen of Elune
#solar<br>#eclipseSolar<br>#solarEclipse|Eclipse (Solar)
#lunar<br>#eclipseLunar<br>#lunarEclipse|Eclipse (Lunar)
#naturesBalance|Nature's Balance
#woe<br>#warriorOfElune|Warrior of Elune
#fon<br>#forceOfNature|Force of Nature
#soulOfTheForest|Soul of the Forest
#stellarFlare|Stellar Flare
#foe<br>#furyOfElune|Fury of Elune
#newMoon|New Moon
#halfMoon|Half Moon
#fullMoon|Full Moon
#oneths|Currently active Oneth's proc, either Clear Vision or Perception. If not active, defaults to Oneth's Clear Vision
#onethsClearVision|Oneth's Clear Vision
#onethsPerception|Oneth's Perception

# Marksmanship Hunter
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$focus<br>$resource|10|Current Focus.
$focusMax<br>$resourceMax|100|Maximum Focus. **When used as a logic variable, always TRUE!**
$casting|10|Current Focus incoming from the spell presently being hardcast.
$passive|10|Passive Focus incoming from regeneration (per settings).
$regen<br>$regenFocus<br>$focusRegen|15|Passive Focus incoming from regeneration (per settings).
$focusPlusCasting<br>$resourcePlusCasting|20|Current + Casting Focus total.
$focusPlusPassive<br>$resourcePlusPassive|20|Current + Passive Focus total.
$focusTotal<br>$resourceTotal|30|Current + Passive + Casting Focus total.
$overcap<br>$focusOvercap<br>$resourceOverap|true/false|Is the current cast going to push you over maximum Focus. **Logic variable only!**
$trueshotTime|12.3|Time remaining on your Trueshot buff.
$lockAndLoadTime|12.3|Time remaining on your Lock and Load proc.
$flayersMarkTime<br/>$flayersMark|12.3|Time remaining on your Flayer's Mark buff.
$nesingwarysTime|2.3|Time remaining on your Nesingwary's Trapping Apparatus buff.
$vigilTime|12.3|Time remaining on your Secrets of the Unblinking Vigil buff.
$serpentSting|true/false|Do you currently have Serpent Sting talented. **Logic variable only!**
$ssCount|3|Total number of Serpent Stings active on targets.
$ssTime|2.3|Time remaining on Serpent Sting on your current target.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Focus generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#aMurderOfCrows|A Murder of Crows
#aimedShot|Aimed Shot
#arcaneShot|Arcane Shot
#barrage|Barrage
#burstingShot|Bursting Shot
#chimaeraShot|Chimaera Shot
#explosiveShot|Explosive Shot
#flayedShot|Flayed Shot
#flayersMark|Flayer's Mark
#killShot|Kill Shot
#multiShot|Multi-Shot
#nesingwarysTime|Nesingwary's Trapping Apparatus
#rapidFire|Rapid Fire
#revivePet|Revive Pet
#scareBeast|Scare Beast
#serpentSting|Serpent Sting
#steadyShot|Steady Shot
#trickShots|Trick Shots
#trueshot|Trueshot
#vigil|Secrets of the Unblinking Vigil


# Survival Hunter
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$focus<br>$resource|10|Current Focus.
$focusMax<br>$resourceMax|100|Maximum Focus. **When used as a logic variable, always TRUE!**
$casting|10|Current Focus incoming from the spell presently being hardcast.
$passive|10|Passive Focus incoming from regeneration (per settings).
$regen<br>$regenFocus<br>$focusRegen|15|Passive Focus incoming from regeneration (per settings) and Terms of Engagement.
$focusPlusCasting<br>$resourcePlusCasting|20|Current + Casting Focus total.
$focusPlusPassive<br>$resourcePlusPassive|20|Current + Passive Focus total.
$focusTotal<br>$resourceTotal|30|Current + Passive + Casting Focus total.
$toeFocus|20|Focus from Terms of Engagement.
$toeTicks|20|Ticks remaining on Terms of Engagement.
$coordinatedAssaultTime|12.3|Time remaining on your Coordinated Assault buff.
$flayersMarkTime|12.3|Time remaining on your Flayer's Mark buff.
$nesingwarysTime|2.3|Time remaining on your Nesingwary's Trapping Apparatus buff.
$serpentSting|true/false|Do you currently have Serpent Sting talented. **Logic variable only!**
$ssCount|3|Total number of Serpent Stings active on targets.
$ssTime|2.3|Time remaining on Serpent Sting on your current target.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Focus generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#aMurderOfCrows|A Murder of Crows
#aimedShot|Aimed Shot
#butchery|Butchery
#carve|Carve
#chakrams|Chakrams
#coordinatedAssault<br>#ca|Coordinated Assault
#flankingStrike|Flanking Strike
#flayedShot|Flayed Shot
#flayersMark|Flayer's Mark
#killShot|Kill Shot
#mongooseBite|Mongoose Bite
#nesingwarysTime|Nesingwary's Trapping Apparatus
#raptorStrike|Raptor Strike
#revivePet|Revive Pet
#scareBeast|Scare Beast
#serpentSting|Serpent Sting
#steadyShot|Steady Shot
#termsOfEngagement|Terms of Engagement
#wingClip|Wing Clip


# Beast Mastery Hunter
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$focus<br>$resource|10|Current Focus.
$focusMax<br>$resourceMax|100|Maximum Focus. **When used as a logic variable, always TRUE!**
$casting|10|Current Focus incoming from the spell presently being hardcast.
$passive|10|Passive Focus incoming from regeneration (per settings).
$regen<br>$regenFocus<br>$focusRegen|15|Passive Focus incoming from regeneration (per settings) and Terms of Engagement.
$focusPlusCasting<br>$resourcePlusCasting|20|Current + Casting Focus total.
$focusPlusPassive<br>$resourcePlusPassive|20|Current + Passive Focus total.
$focusTotal<br>$resourceTotal|30|Current + Passive + Casting Focus total.
$barbedShotFocus|20|Focus from Barbed Shot.
$barbedShotTicks|5|Ticks remaining on Barbed Shot focus generation.
$barbedShotTime|2.3|Time remaining until the most recent Barbed Shot buff expires.
$frenzyTime|12.3|Time remaining on your pet's Frenzy buff.
$frenzyStacks|3|Current stack count on your pet's Frenzy buff.
$flayersMarkTime|12.3|Time remaining on your Flayer's Mark buff.
$nesingwarysTime|2.3|Time remaining on your Nesingwary's Trapping Apparatus buff.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#casting|The icon of the Focus generating spell you are currently hardcasting.
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#aMurderOfCrows|A Murder of Crows
#arcaneShot|Arcane Shot
#barrage|Barrage
#bestialWrath|Bestial Wrath
#chimaeraShot|Chimaera Shot
#cobraShot|Cobra Shot
#flayedShot|Flayed Shot
#flayersMark|Flayer's Mark
#frenzy|Frenzy
#killCommand|Kill Command
#killShot|Kill Shot
#multiShot|Multi-Shot
#nesingwarysTime|Nesingwary's Trapping Apparatus
#revivePet|Revive Pet
#scareBeast|Scare Beast


# Arms Warrior
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$rage<br>$resource|10|Current Rage.
$rageMax<br>$resourceMax|100|Maximum Rage. **When used as a logic variable, always TRUE!**
$passive|10|Passive Rage incoming from Ravager, Ancient Aftershock, or Conqueror's Banner.
$ragePlusPassive<br>$resourcePlusPassive|20|Current + Passive Rage total.
$rageTotal<br>$resourceTotal|30|Current + Passive + Casting Rage total.
$rend|true/false|Do you currently have Rend talented. **Logic variable only!**
$rendCount|3|Total number of Rend debuffs active on targets.
$rendTime|2.3|Time remaining on Rend on your current target.
$deepWoundsCount|3|Total number of Deep Wounds debuffs active on targets.
$deepWoundsTime|2.3|Time remaining on Deep Wounds on your current target.
$ravagerTicks|5|Number of expected ticks remaining on Ravager.
$ravagerRage|35|Rage from Ravager.
$ancientAftershockTicks|5|Number of ticks remaining on Ancient Aftershock.
$ancientAftershockRage|35|Rage from Ancient Aftershock.
$conquerorsBannerTicks|5|Number of ticks remaining on Conqueror's Banner.
$conquerorsBannerRage|35|Rage from Conqueror's Banner.
$covenantRage<br>$covenantAbilityRage|20|Rage from Ancient Aftershock or Conqueror's Banner, as appropriate.
$covenantTicks<br>$covenantAbilityTicks|5|Number of ticks remaining on Ancient Aftershock or Conqueror's Banner, as appropriate.
$suddenDeathTime|2.3|Time remaining on your Sudden Death proc.
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#ancientAftershock|Ancient Aftershock 
#charge|Charge 
#cleave|Cleave 
#condemn|Condemn 
#conquerorsBanner|Conqueror's Banner 
#covenantAbility|Covenant on-use Ability
#deadlyCalm|Deadly Calm 
#deepWounds|Deep Wounds 
#execute|Execute 
#ignorePain|Ignore Pain 
#impendingVictory|Impending Victory 
#massacre|Massacre 
#mortalStrike|Mortal Strike 
#ravager|Ravager 
#rend|Rend 
#shieldBlock|Shield Block 
#skullsplitter|Skullsplitter 
#slam|Slam 
#spearOfBastion|Spear of Bastion 
#victoryRush|Victory Rush 
#whirlwind|Whirlwind


# Havoc Demon Hunter
## Variables
Variable|Example|Description
---|---|---
$gcd|1.25|Current GCD. **When used as a logic variable, always TRUE!**
$haste|21.43|Current Haste %. **When used as a logic variable, always TRUE!**
$crit|25.12|Current Crit %. **When used as a logic variable, always TRUE!**
$mastery|12.23|Current Mastery %. **When used as a logic variable, always TRUE!**
$vers<br />$versatility<br />$oVers|2.36|Current Offensive (damage increase) Versatility %. **When used as a logic variable, always TRUE!**
$dVers|1.18|Current Defensive (damage reduction) Versatility %. **When used as a logic variable, always TRUE!**
$isKyrian|true/false|Is the character a member of the Kyrian Covenant? **Logic variable only!**
$isNecrolord|true/false|Is the character a member of the Necrolord Covenant? **Logic variable only!**
$isNightFae|true/false|Is the character a member of the Night Fae Covenant? **Logic variable only!**
$isVenthyr|true/false|Is the character a member of the Venthyr Covenant? **Logic variable only!**
$fury<br>$resource|10|Current Fury.
$furyMax<br>$resourceMax|100|Maximum Fury. **When used as a logic variable, always TRUE!**
$passive|10|Passive Fury incoming from Ravager, Ancient Aftershock, or Conqueror's Banner.
$furyPlusPassive<br>$resourcePlusPassive|20|Current + Passive Fury total.
$furyTotal<br>$resourceTotal|30|Current + Passive + Casting Fury total.
$metaTime<br />$metamorphosisTime|3.4|Time remaining on your Demon Form (Metamorphosis) buff.
$bhFury|35|Fury from Burning Hatred (if talented).
$iaTicks<br />$bhTicks|5|Number of ticks remaining on Immolation Aura / Burning Hatred.
$iaTime<br />$bhTime|3.4|Time remaining on Immolation Aura / Burning Hatred.
$ucTime<br />$bhTime|3.4|Time remaining on Unbound Chaos.
$preparedFury|35|Fury from Burning Hatred (if talented).
$preparedTicks|5|Number of ticks remaining on Prepared (if talented).
$preparedTime|3.4|Time remaining on Prepared (if talented).
$ttd|1:23|Time To Die of current target, in MM:SS format.
$ttdSeconds|5.6|Time To Die of current target, in seconds.
\|n||Newline.

## Supported Icons
Variable|Description
---|---
#spell_SPELLID_|Any spell's icon available via it's spell ID. E.g.: #spell_2691_
#annihilation|Annihilation
#bladeDance|Blade Dance
#blindFury|Blind Fure
#bh<br />#burningHatred|Burning Hatred
#chaosNova|Chaos Nova
#chaosStrike|Chaos Strike
#deathSweep|Death Sweep
#demonicAppetite|Demonic Appetite
#demonsBite|Demon's Bite
#eyeBeam|Eye Beam
#felBlade|Fel Blade
#felEruption|Fel Eruption
#firstBlood|First Blood
#glaiveTempest|Glaive Tempest
#immolationAura|Immolation Aura
#meta<br />#metamorphosis|Metamorphosis
#momentum|Momentum
#prepared|Prepared
#trailOfRuin|Trail of Ruin
#unboundChaos|Unbound Chaos
#unleashedPower|Unleashed Power