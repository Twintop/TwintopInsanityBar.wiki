Twintop's Insanity Bar provides most of the calculated output for use by other addons or WeakAuras via a global variable. The name of this variable is **_G.Global_TwintopResourceBar**. For Shadow Priests/Insanity Bar, **_G.Global_TwintopInsanityBar** is deprecated but still supported as of version 9.0.2.12-release.

# Example

The following example is a CustomText function in a WeakAura. It pulls data about Auspicious Spirits and Insanity from the _G.Global_TwintopResourceBar variable and formats it with colors based on this same data:

```Lua
function()    
    local tib = _G.Global_TwintopResourceBar
    
    if tib ~= nil then
        local color = "FFFFFFFF"
        local insanityColor = "FFFFFFFF"
        local currentInsanity = tib.resource.resource
        local asCount = tib.auspiciousSpirits.count
        local asInsanity = tib.auspiciousSpirits.insanity    
        local totalInsanity = currentInsanity + asInsanity
        
        if totalInsanity >= 100 then --Hard overflow of Insanity. Red light!
            insanityColor = "FFFF0000";
        elseif currentInsanity >= 50 then --We can cast Devouring Plague but aren't overflowing yet. Yellow light!
            insanityColor = "FFFFFF00";
        else --We're good to go. Green light!
            insanityColor = "FF00FF00";
        end
        
        return string.format("|c%s%s|r\n|c%s+%1.f|r", color, asCount, insanityColor, asInsanity)
    else
        return
    end    
end
```

# Shadow Priest

**NOTE:** The variable _G.Global_TwintopInsanityBar is deprecated. Unless otherwise denoted before, using _G.Global_TwintopInsanityBar or _G.Global_TwintopResourceBar will return the same values.

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd<br>_G.Global_TwintopInsanityBar.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.timeRemaining|1.2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Does not account for Crit %.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.voidBoltCasts|2|Number of Void Bolt casts remaining during this Hungering Void's Voidform. Does not account for Crit %.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.timeRemainingAverage|1.2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Includes average Crit % for double duration extension gains.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.voidBoltCastsAverage|2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions. Includes average Crit % for double duration extension gains.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.isInfinite|true/false|Will this Hungering Void's Voidform last for an infinite amount of time (assuming Void Bolt usage on cooldown)? Only happens at extremely high Haste and Crit values.
_G.Global_TwintopResourceBar.voidform.hungeringVoid.isAverageInfinite|true/false|Will this Hungering Void's Voidform last for an infinite amount of time (assuming Void Bolt usage on cooldown)? Includes average Crit % for double duration extension gains. Only happens at extremely high Haste and Crit values.
_G.Global_TwintopResourceBar.resource.resource<br>_G.Global_TwintopInsanityBar.insanity.insanity|10|Current Insanity. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting<br>_G.Global_TwintopInsanityBar.insanity.casting|10|Current Insanity incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive<br>_G.Global_TwintopInsanityBar.insanity.passive|10|Passive Insanity incoming. Includes incoming Insanity from Shadowfiend/Mindbender (depends on settings), Auspicious Spirits, Death and Madness, and Eternal Call to the Void's Void Lasher and Void Tentacle procs.
_G.Global_TwintopResourceBar.resource.auspiciousSpirits<br>_G.Global_TwintopInsanityBar.insanity.auspiciousSpirits|10|Auspicious Spirits passive Insanity incoming. If not tracking Auspicious Spirits, then 0.
_G.Global_TwintopResourceBar.resource.mindbender<br>_G.Global_TwintopInsanityBar.insanity.mindbender|10|Shadowfiend/Mindbender passive Insanity incoming. Value depends on settings.
_G.Global_TwintopResourceBar.resource.deathAndMadness<br>_G.Global_TwintopInsanityBar.insanity.deathAndMadness|10|Death and Madness passive Insanity incoming.
_G.Global_TwintopResourceBar.resource.ecttv<br>_G.Global_TwintopInsanityBar.insanity.exttv|10|Eternal Call to the Void's Void Lasher and Void Tendril passive Insanity incoming.
_G.Global_TwintopResourceBar.auspiciousSpirits.insanity|10|Auspicious Spirits passive Insanity incoming. If not tracking Auspicious Spirits, then 0.
_G.Global_TwintopResourceBar.auspiciousSpirits.count|10|Number of Shadowy Apparitions currently in flight towards targets. If not tracking Auspicious Spirits, then 0.
_G.Global_TwintopResourceBar.dots.swpCount|5|Total number of targets afflicted by your Shadow Word: Pain.
_G.Global_TwintopResourceBar.dots.vtCount|5|Total number of targets afflicted by your Vampiric Touch.
_G.Global_TwintopResourceBar.dots.dpCount|1|Total number of targets afflicted by your Devouring Plague.
_G.Global_TwintopResourceBar.mindbender.insanity|10|Shadowfiend/Mindbender passive Insanity incoming. Value depends on settings.
_G.Global_TwintopResourceBar.mindbender.gcds|5|Number of GCDs that Shadowfiend/Mindbender has until it despawns.
_G.Global_TwintopResourceBar.mindbender.swings|5|Number of swings that Shadowfiend/Mindbender has until it despawns.
_G.Global_TwintopResourceBar.mindbender.time|1.2|Amount of time in seconds that Shadowfiend/Mindbender has until it despawns.
_G.Global_TwintopResourceBar.wrathfulFaerie.insanity|10|Wrathful Faerie plus Wrathful Faerie Fermata (if conduit is socketed) passive Insanity incoming. Value depends on settings.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.insanity|10|Wrathful Faerie passive Insanity incoming. Value depends on settings.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.gcds|5|Number of GCDs that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.procs|5|Estimated number of procs that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.time|1.2|Amount of time in seconds that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.insanity|10|Wrathful Faerie Fermata (if conduit is socketed) passive Insanity incoming. Value depends on settings.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.gcds|5|Number of GCDs that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.procs|5|Estimated number of procs that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.time|1.2|Amount of time in seconds that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.mindSear.targetsHit|5|Number of targets currently being hit by Mind Sear.
_G.Global_TwintopResourceBar.deathAndMadness.insanity|10|Death and Madness passive Insanity incoming.
_G.Global_TwintopResourceBar.deathAndMadness.ticks|2|Number of ticks remaining on Death and Madness.
_G.Global_TwintopResourceBar.eternalCallToTheVoid.insanity|10|Eternal Call to the Void's Void Lasher and Void Tendril passive Insanity incoming.
_G.Global_TwintopResourceBar.eternalCallToTheVoid.ticks|10|Total number of ticks of Mind Flay and Mind Sear between all active Void Lashers and Void Tendrils.
_G.Global_TwintopResourceBar.eternalCallToTheVoid.count|2|Total number of active Void Lashers and Void Tendrils.


# Holy Priest

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current enemy target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current enemy target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.passive|10000|Passive Mana incoming from all sources other than regen.
_G.Global_TwintopResourceBar.resource.wrathfulFaerie|1500|Passive Mana incoming from Wrathful Faerie and Fermata.
_G.Global_TwintopResourceBar.resource.potionOfSpiritualClarity|6000|Passive Mana incoming from a channeled Potion of Spiritual Clarity (includes passive mana regen).
_G.Global_TwintopResourceBar.resource.manaTideTotem|3500|Passive Mana incoming from Mana Tide Totem.
_G.Global_TwintopResourceBar.resource.innervate|2500|Passive Mana regen while you have Innervate up.
_G.Global_TwintopResourceBar.resource.symbolOfHope|3125|Passive Mana regen while you have Symbol of Hope on you. If your own, includes passive mana regen.
_G.Global_TwintopResourceBar.wrathfulFaerie.mana|1500|Passive Mana incoming from Wrathful Faerie and Fermata.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.mana|1000|Wrathful Faerie passive Mana incoming.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.gcds|5|Number of GCDs that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.procs|5|Estimated number of procs that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.main.time|1.2|Amount of time in seconds that Wrathful Faerie has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.insanity|500|Wrathful Faerie Fermata (if conduit is socketed) passive Mana incoming.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.gcds|5|Number of GCDs that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.procs|5|Estimated number of procs that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.wrathfulFaerie.fermata.time|1.2|Amount of time in seconds that Wrathful Faerie Fermata (if conduit is socketed)has before the debuff ends.
_G.Global_TwintopResourceBar.potionOfSpiritualClarity.mana|6000|Passive Mana incoming from Potion of Spiritual Clarity.
_G.Global_TwintopResourceBar.potionOfSpiritualClarity.ticks|5|Number of ticks remaining on Potion of Spiritual Clarity.
_G.Global_TwintopResourceBar.symbolOfHope.mana|6000|Passive Mana incoming from Symbol of Hope.
_G.Global_TwintopResourceBar.symbolOfHope.ticks|5|Number of ticks remaining on Symbol of Hope.
_G.Global_TwintopResourceBar.dots.swpCount|5|Total number of targets afflicted by your Shadow Word: Pain.


# Elemental Shaman

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Maelstrom. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting|10|Current Maelstrom incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Maelstrom incoming. **This will currently always return 0.**
_G.Global_TwintopResourceBar.resource.icefury|32|Total amount of Maelstrom available from Icefury buffed Frost Shocks.
_G.Global_TwintopResourceBar.dots.fsCount|3|Total number of targets afflicted by your Flame Shock.
_G.Global_TwintopResourceBar.chainLightning.targetsHit|3|Total number of targets hit by your recently cast Chain Lightning or Lava Beam.
_G.Global_TwintopResourceBar.icefury.maelstrom|32|Total amount of Maelstrom available from Icefury buffed Frost Shocks.
_G.Global_TwintopResourceBar.icefury.stacks|4|Total number of Icefury stacks granting Maelstrom generation to Frost Shock.
_G.Global_TwintopResourceBar.icefury.remaining|8.5|Duration remaining, in seconds, on the Icefury buff.


# Balance Druid

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Astral Power. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting|10|Current Astral Power incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Astral Power incoming from Fury of Elune and Nature's Balance.
_G.Global_TwintopResourceBar.resource.furyOfElune|20|Total amount of Astral Power incoming from Fury of Elune.
_G.Global_TwintopResourceBar.dots.sunfireCount|3|Total number of targets afflicted by your Sunfire.
_G.Global_TwintopResourceBar.dots.moonfireCount|3|Total number of targets afflicted by your Moonfire.
_G.Global_TwintopResourceBar.dots.stellarFlareCount|3|Total number of targets afflicted by your Stellar Flare.
_G.Global_TwintopResourceBar.furyOfElune.astralPower|20|Total amount of Astral Power incoming from Fury of Elune.
_G.Global_TwintopResourceBar.furyOfElune.ticks|4|Total number of Fury of Elune ticks remaining.
_G.Global_TwintopResourceBar.furyOfElune.remaining|8.5|Duration remaining, in seconds, on the Fury of Elune.


# Marksmanship Hunter

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Focus. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting|10|Current Focus incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Focus incoming from passive sources (including regeneration).
_G.Global_TwintopResourceBar.resource.regen|15|Passive Focus incoming from regeneration.
_G.Global_TwintopResourceBar.dots.serpentSting|3|Total number of targets afflicted by your Serpent Sting.


# Survival Hunter

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Focus. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting|10|Current Focus incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Focus incoming from passive sources (including regeneration).
_G.Global_TwintopResourceBar.resource.regen|15|Passive Focus incoming from regeneration.
_G.Global_TwintopResourceBar.resource.termsOfEngagement|15|Passive Focus incoming from Terms of Engagement.
_G.Global_TwintopResourceBar.dots.serpentSting|3|Total number of targets afflicted by your Serpent Sting.
_G.Global_TwintopResourceBar.termsOfEngagement.focus|15|Passive Focus incoming from Terms of Engagement.
_G.Global_TwintopResourceBar.termsOfEngagement.ticks|15|Number of ticks remaining on Terms of Engagement.


# Beast Mastery Hunter

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Focus. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.casting|10|Current Focus incoming from the spell presently being hardcast.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Focus incoming from passive sources (including regeneration).
_G.Global_TwintopResourceBar.resource.regen|15|Passive Focus incoming from regeneration.
_G.Global_TwintopResourceBar.resource.barbedShot|15|Passive Focus incoming from Barbed Shot.
_G.Global_TwintopResourceBar.barbedShot.count|2|Number of Barbed Shot buffs currently active on you.
_G.Global_TwintopResourceBar.barbedShot.focus|15|Passive Focus incoming from Barbed Shot.
_G.Global_TwintopResourceBar.barbedShot.ticks|15|Number of ticks remaining on Barbed Shot.
_G.Global_TwintopResourceBar.barbedShot.remaining|2.3|Time remaining until the most recent Barbed Shot buff expires.


# Arms Warrior

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Rage. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Rage incoming from passive sources.
_G.Global_TwintopResourceBar.resource.ravager|35|Passive Rage incoming from Ravager.
_G.Global_TwintopResourceBar.resource.ancientAftershock|6|Passive Rage incoming from Ancient Aftershock.
_G.Global_TwintopResourceBar.resource.conquerorsBanner|10|Passive Rage incoming from Conqueror's Banner.
_G.Global_TwintopResourceBar.dots.rendCount|1|Total number of targets afflicted by your Rend.
_G.Global_TwintopResourceBar.dots.deepWoundsCount|3|Total number of targets afflicted by your Deep Wounds.
_G.Global_TwintopResourceBar.ravager.rage|35|Passive Rage incoming from Ravager.
_G.Global_TwintopResourceBar.ravager.ticks|15|Anticipated number of ticks remaining on Ravager.
_G.Global_TwintopResourceBar.conquerorsBanner.rage|15|Passive Rage incoming from Conqueror's Banner.
_G.Global_TwintopResourceBar.conquerorsBanner.ticks|15|Number of ticks remaining on Conqueror's Banner.
_G.Global_TwintopResourceBar.ancientAftershock.rage|35|Passive Rage incoming from Ancient Aftershock.
_G.Global_TwintopResourceBar.ancientAftershock.ticks|15|Number of ticks remaining on Ancient Aftershock.
_G.Global_TwintopResourceBar.ancientAftershock.targetsHit|5|Number of targets expected to be stuck by the next tick of Ancient Aftershock.


# Havoc Demon Hunter

Variable|Example|Value
---|---|---
_G.Global_TwintopResourceBar.ttd.ttd|1:23|Time To Die on the current target in MM:SS format. "--" if disabled.
_G.Global_TwintopResourceBar.ttd.seconds|1.2|Time To Die on the current target in seconds. 0 if disabled.
_G.Global_TwintopResourceBar.resource.resource|10|Current Fury. Same as the value returned from WoW API.
_G.Global_TwintopResourceBar.resource.passive|10|Passive Fury incoming from all sources.
_G.Global_TwintopResourceBar.resource.burningHatred|35|Passive Rage incoming from Burning Hatred.
_G.Global_TwintopResourceBar.resource.prepared|6|Passive Rage incoming from Prepared.
_G.Global_TwintopResourceBar.burningHatred.rage|35|Passive Rage incoming from Burning Hatred.
_G.Global_TwintopResourceBar.burningHatred.ticks|15|Number of ticks remaining on Burning Hatred.
_G.Global_TwintopResourceBar.burningHatred.time|2.3|Time remaining on Burning Hatred.
_G.Global_TwintopResourceBar.prepared.rage|35|Passive Rage incoming from Prepared.
_G.Global_TwintopResourceBar.prepared.ticks|15|Number of ticks remaining on Prepared.
_G.Global_TwintopResourceBar.prepared.time|2.3|Time remaining on Prepared.