# Bar Visibility

This page explains when Twintop's Resource Bar shows or hides each bar and how bright it is while shown. It covers show and hide conditions, thresholds, opacity and fades, presets, following Global Options, Druid forms, and Edit Mode and Preview Mode. It is for players setting up the addon. Differences between the four flavors (Live, Forever, Classic, and TBC) are marked where they apply.

- [Where the options live](#where-the-options-live)
- [How a bar decides](#how-a-bar-decides)
- [Always Show and Never Show](#always-show-and-never-show)
- [Show and hide conditions](#show-and-hide-conditions)
- [Conditions by kind of bar](#conditions-by-kind-of-bar)
- [Resource and health thresholds](#resource-and-health-thresholds)
- [Opacity, fades, and smoothing](#opacity-fades-and-smoothing)
- [Visibility presets](#visibility-presets)
- [Following Global Options](#following-global-options)
- [Druid forms](#druid-forms)
- [Edit Mode and Preview Mode](#edit-mode-and-preview-mode)
- [Bar text](#bar-text)
- [For developers](#for-developers)

## Where the options live

Each bar has its own visibility settings in each specialization. You edit them on a Visibility tab.

| What | Where |
| - | - |
| A specialization's own bars: its resource, secondary resource, health, mana, and class bars | Live: your class > your specialization > Visibility and Behavior > Visibility. Forever, Classic, and TBC: your class > Visibility and Behavior > Visibility. |
| A specialization's cast bars, Timer Bars, Pet Bars, Skyriding bars, and Custom Bars | The Visibility tab inside that specialization's Cast Bars, Timer Bars, Pet Bars, Skyriding, or Custom Bars section. |
| Global Options' Resource, Combo Points (the secondary resource), Health, and Utility bars | Global Options > Visibility and Behavior > Bar Display |
| Global Options' cast bars, Timer Bars, Pet Bars, Totems bar, and Skyriding bars | Global Options > Cast Bars, Timer Bars, Pet Bars, Totems (Live only), or Skyriding (Live only) > Visibility |
| Presets | Global Options > Visibility and Behavior > Manage Presets |

A specialization's Totems bar is listed on the Visibility tab of the section that holds its own tab. A specialization's main Visibility tab, and Global Options' Bar Display tab, have an Include bars from the other Visibility tabs box that lists every bar in one table. It isn't saved.

### The Visibility tab

The table lists one bar per row:

| Column | Shows |
| - | - |
| Bar | The bar's name. |
| Show | Always, Never, or how many Show Bar When options are ticked (the threshold counts as one). |
| Always Hide | How many Always Hide Bar When conditions are ticked. |
| Settings Source | Specialization (its own settings), Global - *bar* (it follows Global Options), or Preset - *name* (it uses a preset). On Global Options, Global or Preset - *name*. |

Rows that follow Global Options or a preset are gray. Select a row to open its *bar* Settings panel below the table:

- Enabled: turns the bar on or off. It is the same setting as Never Show.
- Show Bar When: Always Show, Never Show, the show conditions, and the threshold.
- Always Hide Bar When: the hide conditions.
- Smooth Bar Animation, Active Opacity, Inactive Opacity, Fade Duration, and Fade Delay.
- Comparison and Value, once a threshold is chosen.
- Actions: Use Global Settings, Copy Settings From, Use a Preset, and Save as a Preset. See [Visibility presets](#visibility-presets) and [Following Global Options](#following-global-options).

The Apply to Bars button above the table changes several bars at once. See [Apply to Bars](#apply-to-bars).

### The header on each bar's tab

Each bar's own options tab starts with a header row:

- An Enabled box, which sets or clears the bar's Never Show. While the bar follows Global Options it reads Enabled (Global) or Disabled (Global) and can't be changed there.
- [Configure Visibility], which opens the Visibility tab with the bar selected. While the bar follows Global Options, a link to the Global Options screen takes its place.
- A summary such as Shows: In Combat, Hostile Target. When the bar is on but nothing could ever show it, the summary reads No condition will ever show this bar.

A bar's tab label turns red while the bar is off.

## How a bar decides

The addon checks a bar's settings in this order and stops at the first that applies:

1. Never Show is set: the bar is hidden.
2. Any ticked Always Hide Bar When condition is true: the bar is hidden at once, without a fade.
3. Always Show is set: the bar shows at its Active Opacity.
4. Any ticked Show Bar When condition is true: the bar shows at its Active Opacity.
5. A threshold is chosen: the bar shows at its Active Opacity while the threshold is met and at its Inactive Opacity while it isn't.
6. Otherwise the bar goes to its Inactive Opacity, after its Fade Delay and over its Fade Duration. With the default Inactive Opacity of 0%, that hides it.

A bar with Always Show off, no show conditions, and no threshold never shows.

A bar that is off, or held hidden by an Always Hide Bar When condition, gives up its space, and bars anchored to it close the gap. A bar that is waiting for a show condition keeps its space, so the bars around it stay put. The cast bars, Timer Bars, and Skyriding bars give up their space only while they are off or have nothing ticked that could show them.

## Always Show and Never Show

Always Show and Never Show sit at the top of the Show Bar When dropdown. Ticking one clears the other. While either is ticked, the show conditions and the threshold are grayed out and ignored, but they stay ticked for when you clear it.

- Always Show shows the bar whenever no hide condition is true. Hide conditions still win.
- Never Show turns the bar off. The Enabled boxes on the bar's tab header and in its Settings panel set the same thing. Answering No to the Skyriding bars or Totems bar prompt sets Never Show on those bars.

Turning a bar back on that nothing could show ticks Always Show for it. If the bar was using a preset, it leaves the preset first and keeps the preset's other values, so the other bars on that preset are unaffected.

A cast bar that is off, or has no cast state ticked, tracks no casts at all. A Player Cast Bar in that state also leaves Blizzard's cast bar alone.

## Show and hide conditions

Show Bar When conditions combine with OR: the bar shows when any ticked condition is true. Always Hide Bar When conditions also combine with OR: the bar hides when any ticked one is true, whatever its show settings say. A condition can appear in one list, or in both.

New bars start with In Pet Battle and On a Flight Path ticked under Always Hide Bar When. The cast bars start with none.

The tables below are the lists most bars offer, grouped as the dropdowns group them. [Conditions by kind of bar](#conditions-by-kind-of-bar) lists the bars that offer something else.

### General

| Condition | Lists | True when |
| - | - | - |
| In Combat | Show, Hide | You are in combat. |
| Out of Combat | Show, Hide | You are not in combat. |
| In Vehicle | Show, Hide | You are in a vehicle. |
| Friendly Target | Show | You have a friendly target. |
| Hostile Target | Show | You have a target you can attack. |
| In Pet Battle | Hide | You are in a pet battle. |
| On a Flight Path | Hide | You are on a flight path. |
| Dead | Hide | You are dead or a ghost. |

### Mounted

| Condition | Lists | True when |
| - | - | - |
| Mounted (Any) | Show, Hide | You are on a mount. |
| Ground Mount | Show, Hide | You are mounted and neither flying nor gliding. |
| Skyriding | Show, Hide | You are on a mount that can skyride, somewhere skyriding works, on the ground or in the air. |
| Skyriding (Flying Only) | Show, Hide | As Skyriding, and you are flying. |
| Steady Flight | Show, Hide | You are on a flying mount, not skyriding, somewhere flying works, on the ground or in the air. |
| Steady Flight (Flying Only) | Show, Hide | As Steady Flight, and you are flying. |

A Druid's travel and flight forms are not mounts, so none of these is true in a form. The Skyriding bars are the exception: see [Druid forms](#druid-forms).

### Social / Grouping

| Condition | Lists | True when |
| - | - | - |
| In Group | Show | You are in a party or a raid. |
| In Raid Group | Show | You are in a raid group. |

### Location / Instances

| Condition | Lists | True when |
| - | - | - |
| In Instance (Any) | Show | You are in a dungeon, raid, battleground, arena, or scenario. Delves are scenarios, so this is true in a delve too. |
| In Dungeon | Show | You are in a dungeon. |
| In Raid | Show | You are in a raid instance. This is where you are, not your group: In Raid Group is the group. |
| In Delve | Show | You are in a delve. |
| In Arena | Show | You are in an arena. |
| In Battleground | Show | You are in a battleground. |

On Live, the game reports a Draenor garrison as a dungeon, so In Instance (Any) and In Dungeon are true inside one.

### PvP

| Condition | Lists | True when |
| - | - | - |
| PvP Flagged | Show | You are flagged for PvP. |
| War Mode | Show | You have War Mode turned on. |

### Druid Forms

Druid panels, Global Options, and presets also offer a Druid Forms group in both lists. See [Druid forms](#druid-forms).

### Conditions each flavor lacks

Each flavor leaves out the conditions its game can never meet:

| Flavor | Not listed |
| - | - |
| Live | Nothing |
| Forever | Skyriding, Skyriding (Flying Only), Steady Flight, and Steady Flight (Flying Only) |
| Classic | Skyriding, Skyriding (Flying Only), Steady Flight, and Steady Flight (Flying Only) |
| TBC | Skyriding and Skyriding (Flying Only) |

Every other condition is listed on every flavor. The Druid's Flight Form and Swift Flight Form conditions exist only on Live and TBC.

## Conditions by kind of bar

| Bars | Show Bar When | Always Hide Bar When | Threshold |
| - | - | - | - |
| Resource, secondary resource, health, mana, Utility, and class bars | The lists above | The lists above | Yes |
| Player Cast Bar | Casting, Channeling, and Empowered | In Vehicle and Dead | No |
| Target Cast Bar and Focus Cast Bar | Casting, Channeling, and Empowered | In Vehicle and Dead | No |
| Pet Cast Bar | Casting and Channeling | In Vehicle and Dead | No |
| Fatigue, Breath, and Feign Death | When active | The lists above | No |
| Global Cooldown, Five Second Rule, and Off Hand Swing | When active, then the lists above | The lists above | No |
| Main Hand Swing | When active, then the lists above | The lists above, plus Item not equipped | No |
| Ranged Swing | When active and Held by Movement, then the lists above | The lists above | No |
| Custom Bars | When active, then the lists above | The lists above | Yes |
| Pet Resource and Pet Health | The lists above, plus Pet is alive, Pet is dead, and No pet | The lists above, plus the same three | Yes, the player's and the pet's |
| Totems | The lists above, plus A totem is up and No totem is up | The lists above, plus the same two | Yes |
| Skyriding Speed, Skyriding Charges, Whirling Surge, and Second Wind | Skyriding, Skyriding (Flying Only), and Not Skyriding | In Vehicle, Dead, and Not Skyriding | No |

- Casting, Channeling, and Empowered show the cast bar while that kind of cast is in progress. The Player Cast Bar offers Empowered only on specializations with empowered spells, and on Global Options.
- When active is true while the bar's timer runs. On a Custom Bar it is also true while its count isn't 0. See [Custom Bars](Custom-Bars).
- Held by Movement is true while moving, or having stopped too recently, holds the next ranged shot past the end of its swing. It is offered to classes with a ranged attack, and on Global Options.
- Item not equipped is true while the Main Hand Swing bar's weapon slot is empty.
- On the Skyriding bars, Skyriding means the game lets you skyride right now, whatever your mount or form. Not Skyriding is its opposite.
- The Five Second Rule and the swing timers exist on Forever, Classic, and TBC. The Skyriding bars exist on Live.

## Resource and health thresholds

The Resource / Health Threshold group at the bottom of Show Bar When adds one more way to show a bar: by your resource or health. Tick one threshold, and a Comparison dropdown (≥ Greater Than or Equal or ≤ Less Than or Equal) and a Value slider appear below the dropdowns. Ticking another threshold replaces the first.

| Threshold | Compares |
| - | - |
| Primary Resource % | Your specialization's primary resource, as a percentage |
| Primary Resource Value | Your specialization's primary resource, as an amount |
| Health % | Your health, as a percentage |
| Health Value | Your health, as an amount |
| Mana Bar % and Mana Bar Value | Your mana. Offered only on the Mana Bar of Live's Balance Druid, Shadow Priest, and Elemental Shaman, where the group is titled Resource / Mana / Health Threshold. |
| Player Primary Resource %, Player Primary Resource Value, Player Health %, and Player Health Value | The pet bars' names for your own four thresholds |
| Pet Health % | Your pet's health. Never met without a pet. |
| Pet Resource % | Your pet's resource. Never met without a pet, or with a pet that has none. |

The threshold works like one more show condition. When a ticked show condition is true, the bar shows at its Active Opacity and the threshold doesn't matter. Otherwise the threshold switches the bar between its Active Opacity and Inactive Opacity the moment your value crosses it, with no fade. Always Show and Never Show turn the threshold off while they are ticked, and the hide conditions still win.

A Value threshold is measured against the slider's maximum: the addon turns your value into a share of that maximum and compares your current percentage with it. It matches your real amount only when your real maximum equals the slider's maximum.

| Value threshold | Slider maximum |
| - | - |
| Mana, as Primary Resource Value or Mana Bar Value | Live 275,625. Forever and Classic 15,000. TBC 25,000. |
| Any other primary resource | The specialization's maximum for that resource |
| Health Value | 1,000,000 |

For example, on Classic a Mana Bar Value of ≤ 5,000 is met at one third of your mana, whatever your mana pool.

The cast bars, Timer Bars, and Skyriding bars have no threshold. A threshold belongs to its bar and is never part of a preset.

## Opacity, fades, and smoothing

| Option | Range | Default | What it does |
| - | - | - | - |
| Active Opacity | 0 to 100% | 100% | The bar's opacity while it should show. |
| Inactive Opacity | 0 to 100% | 0% | The bar's opacity while it shouldn't. Above 0%, the bar stays on screen, dimmed. |
| Fade Delay | 0 to 10 seconds | 0 | How long the bar waits before it starts to fade. |
| Fade Duration | 0 to 10 seconds | 0 | How long the fade to Inactive Opacity takes. 0 changes it at once. |
| Smooth Bar Animation | On or off | Varies by bar | Animates changes to the bar's fill instead of jumping. It doesn't affect visibility. |

Fades only run one way. A bar that should show jumps to its Active Opacity at once. A bar that stops showing waits its Fade Delay, then fades to its Inactive Opacity over its Fade Duration. Never Show and the hide conditions hide a bar at once, and a threshold switches opacity at once.

The cast bars and Timer Bars start their fade when the cast or timer ends, and fade from Active Opacity to the opacity they rest at while idle: Active Opacity with Always Show (or, on a Timer Bar, while a show condition is true), Inactive Opacity otherwise. The Skyriding bars fade the same way as the other bars.

Smooth Bar Animation isn't offered on the cast bars, the Timer Bars, the Totems bar, the Skyriding bars other than Skyriding Speed, or Custom Bars whose fill runs on a timer.

## Visibility presets

A preset is a named set of visibility settings that many bars can share. A bar that uses a preset shows the preset's values, and editing the preset changes every bar that uses it.

A preset holds:

- Always Show
- The Show Bar When conditions
- The Always Hide Bar When conditions
- Smooth Bar Animation
- Active Opacity and Inactive Opacity
- Fade Duration and Fade Delay

Each bar keeps its own:

- Never Show, so the Enabled box turns a single bar on or off while it uses a preset.
- Its threshold. The threshold still works while the bar uses a preset, but you can change it only after Customize This Bar.

Presets are stored with Global Options, so each Global Options profile has its own set.

### Kinds of preset

Each preset is for one kind of bar, set in its Used For dropdown, because the kind decides which conditions it can hold. A bar can use only presets of its own kind.

| Used For | Bars |
| - | - |
| Resource, health, and class bars | Resource, secondary resource, health, mana, Utility, and class bars |
| Player cast bar | Player Cast Bar |
| Target and focus cast bars | Target Cast Bar and Focus Cast Bar |
| Pet cast bar | Pet Cast Bar |
| Mirror timers | Fatigue, Breath, and Feign Death |
| GCD and off hand swing timers | Global Cooldown, Five Second Rule, Off Hand Swing, and Custom Bars |
| Main hand swing timer | Main Hand Swing (Forever, Classic, and TBC) |
| Ranged swing timer | Ranged Swing (Forever, Classic, and TBC) |
| Pet bars | Pet Resource and Pet Health |
| Totems bar | Totems |
| Skyriding bars | Skyriding Speed, Skyriding Charges, Whirling Surge, and Second Wind (Live) |

### Built-in presets

| Preset | Used For | Values |
| - | - | - |
| Always Show | Resource, health, and class bars | Always Show, Smooth Bar Animation on |
| Always Show, No Smoothing | Resource, health, and class bars | Always Show, Smooth Bar Animation off |
| Show on Conditions | Resource, health, and class bars | Always Show off, no conditions ticked, Smooth Bar Animation on |
| Show on Conditions, No Smoothing | Resource, health, and class bars | Always Show off, no conditions ticked, Smooth Bar Animation off |
| Cast Bar | Player cast bar | Casting, Channeling, and Empowered, 0.5 second Fade Duration |
| Target and Focus Cast Bars | Target and focus cast bars | Casting, Channeling, and Empowered, 0.5 second Fade Duration |
| Pet Cast Bar | Pet cast bar | Casting and Channeling, 0.5 second Fade Duration |
| Pet Bars | Pet bars | Pet is alive and Pet is dead, 0.5 second Fade Duration |
| Totems | Totems bar | A totem is up, 0.5 second Fade Duration |
| Skyriding Bars | Skyriding bars | Shows on Skyriding, hides on Not Skyriding, 0.5 second Fade Duration, Smooth Bar Animation off |
| Skyriding Speed Bar | Skyriding bars | As Skyriding Bars, with Smooth Bar Animation on |
| Mirror Timers | Mirror timers | When active, 0.5 second Fade Duration |
| GCD Timer | GCD and off hand swing timers | When active, no fade |
| Main Hand Swing Timer | Main hand swing timer | When active, 0.5 second Fade Duration (Forever, Classic, and TBC) |
| Off Hand Swing Timer | GCD and off hand swing timers | When active, 0.5 second Fade Duration (Forever, Classic, and TBC) |
| Ranged Swing Timer | Ranged swing timer | When active and Held by Movement, 0.5 second Fade Duration (Forever, Classic, and TBC) |

Every built-in preset uses 100% Active Opacity, 0% Inactive Opacity, and no Fade Delay. All but the three cast bar presets also tick In Pet Battle and On a Flight Path under Always Hide Bar When. A bar on Show on Conditions shows only through its own threshold, unless you tick conditions in the preset or customize the bar.

Built-in presets work like your own: you can rename, edit, change the kind of, and delete them. A built-in preset you delete doesn't come back.

### Managing presets

Global Options > Visibility and Behavior > Manage Presets lists every preset with its Name, what it is Used For, and how many bars it is Used By. Used By counts the bars that read the preset in every specialization and every stored profile. A bar that follows Global Options counts toward the preset Global Options uses for it.

- Add Preset creates a preset named New Preset, for resource, health, and class bars, with the values Global Options' Resource bar shows.
- Select a preset to edit its Name, its Used For, and the same Show Bar When, Always Hide Bar When, smoothing, opacity, and fade options a bar has. The Show Bar When dropdown has no Never Show and no threshold, since those stay on each bar.
- An edit reaches every bar using the preset at once, in every specialization and every stored profile.
- Changing Used For detaches every bar using the preset first. Each keeps the values it showed. When bars use it, a confirmation says how many.
- The red X deletes a preset after a confirmation that says how many bars use it. Those bars keep the values they showed.

### Using, saving, and leaving a preset

- To put a bar on a preset, select it on its Visibility tab and choose Actions > Use a Preset. To put several at once, use [Apply to Bars](#apply-to-bars).
- A bar on a preset shows the preset's values behind a cover that names the preset. Edit Preset opens it on Manage Presets. Customize This Bar takes the bar off the preset and gives it the same values as its own.
- Actions > Save as a Preset makes a new preset of the bar's kind from the values the bar shows now. The bar itself stays on its own settings until you put it on the preset.
- Actions > Copy Settings From copies the preset-held values from Global Options, another bar of the same kind, or a preset onto the selected bar. The bar keeps them as its own settings, and its Never Show and threshold don't change.

The addon also links bars to presets by itself, once per set of settings: every bar whose values equal a preset's exactly is put on that preset, so nothing changes on screen. A bar you take off a preset is never relinked.

When you import a profile or a specialization's settings, a bar keeps its preset only if your presets hold that preset with exactly the imported values. Otherwise the bar keeps the imported values as its own settings, which is what the exporter's bar showed.

## Following Global Options

Many bars can follow Global Options instead of the specialization's own visibility settings. A bar that follows Global Options shows what Global Options sets for that bar, Never Show and threshold included, and if Global Options puts the bar on a preset, the bar uses that preset too. The specialization's own settings for the bar stay saved, unused, until the bar stops following.

A bar can follow Global Options only if Global Options has it:

- The Resource, secondary resource, Health, and Utility bars
- The Player, Target, Focus, and Pet Cast Bars
- The Timer Bars, except class-only ones such as Feign Death
- Pet Resource and Pet Health
- The Totems bar, on Live, on specializations whose Totems tab is in General
- The Skyriding bars

Class bars, such as a Mana Bar or Stagger, and Custom Bars always use the specialization's own settings.

On a new install, every bar that can follow Global Options does. The exception is the Druid on Forever, Classic, and TBC, whose bars use their own settings until you choose otherwise.

### The Use Global boxes

Each Visibility tab of a specialization has a Use global settings for the bars listed here box. It covers the listed bars that can follow Global Options, and it is hidden when none can.

| Box state | Meaning |
| - | - |
| Checked | Every such bar follows Global Options. |
| Unchecked | None does. |
| Gray check | Some do. |

Clicking a checked box gives every listed bar its own settings back. Those are the specialization's saved settings, which can differ from what Global Options showed. Clicking an unchecked or gray box puts every listed bar on Global Options.

Global Options > Visibility and Behavior > Bar Display has the same box for every specialization of every class: Use global settings for the bars listed here in all specializations, with a Used by *n* of *n* bars count beside it.

### One bar at a time

Select a bar that follows Global Options and its values appear behind a cover. Its Enabled box reads Enabled (Global) or Disabled (Global) and can't be changed there.

- Open Global Settings opens the bar on its Global Options screen.
- Customize for this spec gives the bar its own copy of the values it showed, Never Show and threshold included. Nothing changes on screen until you edit it. If Global Options had the bar on a preset, the copy is the preset's values, not a link to the preset.
- Actions > Use Global Settings puts a bar with its own settings, or on its own preset, back on Global Options. Its own settings stay saved.

To turn one bar off in one specialization only, customize it first, then clear Enabled.

### Apply to Bars

Apply to Bars, above the table, changes several bars of the tab at once:

1. Choose Bars lists the tab's bars by kind. Tick the ones to change. The ticks are kept between openings of the menu, but they aren't saved.
2. Pick what to apply:
   - Copy Settings From: a bar or a preset, listed by kind. Its preset-held values are copied onto every ticked bar of that kind, which keeps them as its own settings.
   - Use a Preset: a preset, listed by kind. Every ticked bar of that kind is put on it.
   - Use Global Settings (specializations only): every ticked bar that can follow Global Options goes back to it.

A ticked bar that follows Global Options is given its own copy of what it showed before a copy or preset is applied, as with Customize for this spec. A message tells you when no bar is ticked, when no ticked bar is of the chosen kind, or when no ticked bar can follow Global Options.

## Druid forms

### The Druid Forms conditions

Druid panels list a Druid Forms group in both Show Bar When and Always Hide Bar When. Global Options and presets list it too, because a bar that follows Global Options, or uses a preset, can be on a Druid.

| Condition | True in |
| - | - |
| Humanoid Form | No form |
| Travel Form (Any) | Live and TBC: Travel, Aquatic, Flight, and Swift Flight Form. Forever and Classic: Travel and Aquatic Form. |
| Stag Form | Travel Form |
| Flight Form | Flight Form (Live and TBC) |
| Swift Flight Form | Swift Flight Form (Live and TBC) |
| Aquatic Form | Aquatic Form |
| Cat Form | Cat Form |
| Bear Form | Bear Form |
| Moonkin Form | Moonkin Form |

Forms are not mounts, so the Mounted conditions are never true in one. The Skyriding bars are different: they show whenever the game lets you skyride, so they show in a form that can skyride.

### Live

Each Druid specialization's Visibility tab starts with two boxes:

- Switch bars based on shapeshift form (on by default). While it is on, the bars follow your form, and the Resource and Health bars use the visibility settings of the specialization the form stands for: Cat Form uses Feral's, Bear Form uses Guardian's, Moonkin Form uses Balance's on Balance and Restoration's otherwise, and every other form, or no form, uses Restoration's. While it is off, the bars always use the specialization's own.
- Show Combo Points in every shapeshift form (on by default for Feral only). While it is off, the Combo Points bar shows only in Cat Form. Its visibility settings still decide when it shows.

### Forever, Classic, and TBC

The Druid's bars start with Always Hide Bar When ticked for the forms that don't use their resource. For example, the Rage bar hides in every form but Bear Form, and the Energy and Combo Points bars hide in every form but Cat Form. The Mana bar hides in Cat, Bear, and Moonkin Form, and on Forever the Eclipse bar hides in Travel, Cat, and Bear Form. You can untick any of them.

These bars don't follow Global Options on a new install, since Global Options has no bars that follow a form.

## Edit Mode and Preview Mode

Edit Mode (the game's) and Preview Mode (the Preview Mode box in the options window's title bar) both show every bar so you can place it. While either is on:

- Every bar that isn't set to Never Show is shown at full opacity, including the cast bars, Timer Bars, and Skyriding bars.
- Show conditions, hide conditions, thresholds, and opacity settings are ignored.
- Bars set to Never Show stay hidden.
- Each Bar Text Area shows its name.

Preview Mode can't turn on while Edit Mode is open. It ends when the options window closes, when Edit Mode opens, or when you enter combat. When either mode ends, every bar goes back to its own visibility settings.

## Bar text

Bar text bound to a bar (its Bound to Bar setting) follows that bar: it shows while the bar shows, takes the bar's opacity, fades with it, and hides with it.

Bar text bound to Screen doesn't follow any bar. It always shows at full opacity, even while every bar is hidden.

All bar text, Screen text included, hides for a moment while the addon rebuilds its bars, such as on a specialization change.

## For developers

How visibility is evaluated (the shared condition snapshot, the per-bar entries, the dirty flags, the fade and threshold passes, presets, and Edit Mode and Preview Mode) is on [Addon Architecture Diagram](Addon-Architecture-Diagram#visibility-edit-mode-and-preview-mode). The evaluation lives in [`Core/Classes/BarVisibility.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Classes/BarVisibility.lua), and the Visibility tabs in [`Core/Options/OptionsUiVisibility.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Options/OptionsUiVisibility.lua).
