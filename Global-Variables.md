Twintop's Insanity Bar provides most of the calculated output for use by other addons or WeakAuras via a global variable, **Global_TwintopInsanityBar**.

Variable|Example|Value
---|---|---
Global_TwintopInsanityBar.ttd|1.2|Time To Die on the current target, in seconds. "--" if disabled.
Global_TwintopInsanityBar.voidform.hungeringVoid.timeRemaining|1.2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Does not account for Crit %.
Global_TwintopInsanityBar.voidform.hungeringVoid.voidBoltCasts|2|Number of Void Bolt casts remaining during this Hungering Void's Voidform. Does not account for Crit %.
Global_TwintopInsanityBar.voidform.hungeringVoid.timeRemainingAverage|1.2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions, in seconds. Includes average Crit % for double duration extension gains.
Global_TwintopInsanityBar.voidform.hungeringVoid.voidBoltCastsAverage|2|Time remaining in this Hungering Void's Voidform including Void Bolt extensions. Includes average Crit % for double duration extension gains.
Global_TwintopInsanityBar.insanity.insanity|10|Current Insanity. Same as the value returned from WoW API.
Global_TwintopInsanityBar.insanity.casting|10|Current Insanity incoming from the spell presently being hardcast.
Global_TwintopInsanityBar.insanity.passive|10|Passive Insanity incoming. Includes incoming Insanity from Shadowfiend/Mindbender (depends on settings), Auspicious Spirits, Death and Madness, and Eternal Call to the Void's Void Lasher and Void Tentacle procs.
Global_TwintopInsanityBar.insanity.auspiciousSpirits|10|Auspicious Spirits passive Insanity incoming. If not tracking Auspicious Spirits, then 0.
Global_TwintopInsanityBar.insanity.mindbender|10|Shadowfiend/Mindbender passive Insanity incoming. Value depends on settings.
Global_TwintopInsanityBar.insanity.deathAndMadness|10|Death and Madness passive Insanity incoming.
Global_TwintopInsanityBar.insanity.exttv|10|Eternal Call to the Void's Void Lasher and Void Tendril passive Insanity incoming.
Global_TwintopInsanityBar.auspiciousSpirits.insanity|10|Auspicious Spirits passive Insanity incoming. If not tracking Auspicious Spirits, then 0.
Global_TwintopInsanityBar.auspiciousSpirits.count|10|Number of Shadowy Apparitions currently in flight towards targets. If not tracking Auspicious Spirits, then 0.
Global_TwintopInsanityBar.dots.swpCount|5|Total number of targets afflicted by your Shadow Word: Pain.
Global_TwintopInsanityBar.dots.vtCount|5|Total number of targets afflicted by your Vampiric Touch.
Global_TwintopInsanityBar.dots.dpCount|1|Total number of targets afflicted by your Devouring Plague.
Global_TwintopInsanityBar.mindbender.insanity|10|Shadowfiend/Mindbender passive Insanity incoming. Value depends on settings.
Global_TwintopInsanityBar.mindbender.gcds|5|Number of GCDs that Shadowfiend/Mindbender has until it despawns.
Global_TwintopInsanityBar.mindbender.swings|5|Number of swings that Shadowfiend/Mindbender has until it despawns.
Global_TwintopInsanityBar.mindbender.time|1.2|Amount of time in seconds that Shadowfiend/Mindbender has until it despawns.
Global_TwintopInsanityBar.mindSear.targetsHit|5|Number of targets currently being hit by Mind Sear.
Global_TwintopInsanityBar.deathAndMadness.insanity|10|Death and Madness passive Insanity incoming.
Global_TwintopInsanityBar.deathAndMadness.ticks|2|Number of ticks remaining on Death and Madness.
Global_TwintopInsanityBar.eternalCallToTheVoid.insanity|10|Eternal Call to the Void's Void Lasher and Void Tendril passive Insanity incoming.
Global_TwintopInsanityBar.eternalCallToTheVoid.ticks|10|Total number of ticks of Mind Flay and Mind Sear between all active Void Lashers and Void Tendrils.
Global_TwintopInsanityBar.eternalCallToTheVoid.count|2|Total number of active Void Lashers and Void Tendrils.