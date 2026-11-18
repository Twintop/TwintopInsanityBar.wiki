# Custom Bars

Custom bars are bars you add yourself, each one tracking a single buff, debuff, cooldown, or set of charges. This page is for players: where the options are, what each kind of bar can track on each game, how the bars look, place, and show, and where they fall short.

Twintop's Resource Bar ships as four downloads, and this page names them by these short names:

| Short name | Game |
| - | - |
| Live | World of Warcraft: Midnight |
| Forever | World of Warcraft: Forever |
| Classic | World of Warcraft Classic (Vanilla Era) |
| TBC | The Burning Crusade Classic (Anniversary) |

## Contents

- [What a Custom Bar Is](#what-a-custom-bar-is)
- [Where to Find Them](#where-to-find-them)
- [Sources](#sources)
- [Kinds](#kinds)
- [What Each Route Can Show](#what-each-route-can-show)
- [Appearance](#appearance)
- [Placement and Anchoring](#placement-and-anchoring)
- [Visibility](#visibility)
- [Bar Text](#bar-text)
- [Color Indicators](#color-indicators)
- [Export and Import](#export-and-import)
- [Limits](#limits)

## What a Custom Bar Is

A custom bar belongs to one specialization. It is saved with that specialization's settings in your profile, and nothing about it is global: it has no Use Global settings and no place in Global Options. Forever, Classic, and TBC give each class a single specialization, so there a class has one set of custom bars.

Each bar tracks one thing of one spell, its kind: a Duration, Stacks, a Cooldown, Charges, a Recharge, or a Total Recharge. Which kinds a spell offers depends on where the bar reads it from, its source.

## Where to Find Them

Open your class and specialization in the options. Custom Bars is listed under the specialization, after Thresholds and before Cast Bars. It has four tabs:

| Tab | Holds |
| - | - |
| Bars | The table of this specialization's custom bars, Add Bar, and the selected bar's own options |
| Textures | The bar, border, and background texture of each custom bar |
| Visibility | When each custom bar shows. See [Visibility](#visibility). |
| Bar Text | The bar text bound to custom bars. See [Bar Text](#bar-text). |

### Adding a Bar

Add Bar, at the top right of the Bars tab, opens a menu in three tiers: where the value comes from, then the spell (with its icon), then what to track of it. Picking a kind adds the bar, names it after the spell, selects it, and gives it default bar text.

The sources marked "Enter a Spell ID..." open a prompt instead. It names the spell as you type and allows OK only for an ID that is a real spell. If the spell offers more than one kind, the bar is added tracking the first, and a message lists the others, which you can switch to from the bar's Tracks dropdown. An ability with neither a cooldown nor charges is refused with a message saying so.

What a bar can track is loaded only for the class you are playing, so add bars while playing that class. Bars already on another class's specializations can still be edited. On Live, another specialization of the class you are playing offers what that specialization tracks and abilities by spell ID, but not the Cooldown Manager, which describes only the specialization you are playing.

### Editing a Bar

Click a bar's row to open its options below the table:

| Option | Does |
| - | - |
| Name | The bar's name, used in the table, the other tabs, and the names of its bar text. Renaming a bar renames bar text that still carries the name it was given. |
| Tracks | What the bar tracks, in the same three tiers as Add Bar. A bar keeps its name and default bar text in step with a new source as long as you haven't changed them. |
| One segment per stack or charge | Stacks and Charges bars only. Checked, the bar has one segment for each stack or charge; unchecked, it is one bar that fills from 0 to the maximum. A new bar is segmented when its maximum is 10 or less. |
| Fill the recharging charge | Charges bars only, and only while segmented. Checked (the default), the segment of the charge that is recharging fills as it recharges, in the bar's own color and texture. |
| Position and Size | See [Placement and Anchoring](#placement-and-anchoring). |
| Colors | See [Appearance](#appearance). |

Some sources add a sentence under Tracks about what the bar can't do where its spell sits, such as a Cooldown Manager buff outside Tracked Bars.

### Order and Deleting

The table lists bars by name, and has no other order. Where a bar sits on screen comes from its anchor, not from the table.

To delete a bar, click the red X at the end of its row and confirm. Deleting a bar removes its settings and every bar text entry bound to it.

## Sources

| Menu group | Live | Forever | Classic | TBC | Reads |
| - | - | - | - | - | - |
| Tracked by This Specialization | Yes | Yes | Yes | Yes | Buffs, procs, cooldowns, and charges the specialization already tracks for its own bars and bar text |
| Ability by Spell ID | Yes | Yes | Yes | Yes | An ability's cooldown or charges, by the spell ID you type |
| Cooldown Manager | Yes | Yes | No | No | Abilities and buffs from your Cooldown Manager layout |
| Buff or Debuff by Spell ID | No | No | Yes | Yes | A buff on you, or your debuff on your target, by the spell ID you type |

The Tracks column of the table and the closed Tracks dropdown name all three: the spell, the kind, and the source, in the form "Spell (Charges via Spell ID)". The short names are Specialization, Spell ID (for both spell ID sources), and CDM.

### Tracked by This Specialization

These are the values the addon tracks itself for the specialization, so the list depends on the specialization. Live's lists are the longest; Forever, Classic, and TBC track only a few things per class.

- A buff or proc the specialization times is offered as Duration, and one with a stack cap as Stacks.
- An ability with a cooldown is offered as Cooldown.
- An ability with charges is offered as Charges and Recharge, but not as Duration unless the spell also names a buff. Where the specialization counts the charges itself and there are two or more, it is also offered as Total Recharge.

### Ability by Spell ID

The game's answer for the spell decides what is offered: Charges and Recharge for an ability with charges, Cooldown for one with a base cooldown, and nothing otherwise. This source never offers Duration, Stacks, or Total Recharge. After the first bar, the abilities your bars name are also listed under this group, so a second bar on the same spell can be picked from the menu.

### Cooldown Manager (Live and Forever)

The list follows your own Cooldown Manager layout, under these headings:

| Heading | Lists |
| - | - |
| Abilities, Abilities (Not Displayed), Abilities (Not Learned) | Abilities with a cooldown of their own or charges. One that has only the global cooldown isn't listed. |
| Buffs (Displayed), Buffs (Inactive), Buffs (Not Displayed), Buffs (Inactive and Not Displayed) | The layout's buffs, debuffs on enemies, trinket buffs, and combat potion buff. Inactive entries are ones you haven't learned, or a trinket slot without that trinket's buff. |

An ability is offered as Charges and Recharge, or as Cooldown, and is read straight from the game by its spell, so it works whether or not the Cooldown Manager displays it. One that a talent replaces is named and read as the replacing spell.

A buff is offered as Duration, and also as Stacks when the game reports a stack cap above 1. Where it sits in the Cooldown Manager decides what its bar can do; see [What Each Route Can Show](#what-each-route-can-show). A buff your layout doesn't display, or one you haven't learned, is marked Not Tracked in the table, unless its ability is displayed in Essential Cooldowns or Utility Cooldowns, which the bar then follows instead.

How the addon reads the Cooldown Manager is on [Cooldown Manager Integration](Cooldown-Manager-Integration).

### Buff or Debuff by Spell ID (Classic and TBC)

Type the spell ID of a buff on you, or of your debuff on your target. A harmful spell is followed as your own debuff on your current target; anything else as a buff on you. Any rank of the spell counts, and for a buff, so does another player's copy. It is offered as Duration, and also as Stacks when the game reports a stack cap above 1.

## Kinds

| Kind | Fill | Active while | Default bar text |
| - | - | - | - |
| Duration | One bar that drains as the buff runs out. On Classic and TBC, a typed buff with no duration, such as a stance, is full while it is up. | The buff is up | Its time left |
| Stacks | One segment per stack, or one bar from 0 to the maximum | It has at least one stack | Its stacks |
| Cooldown | One bar that drains as the cooldown runs | The ability is on cooldown | Its time left |
| Charges | One segment per charge, or one bar from 0 to the maximum. A segmented bar fills its recharging charge unless you turn that off. | It has a charge, or one is recharging and the bar fills it | Its charges, or the recharge time on the recharging charge when the bar fills it |
| Recharge | One bar that drains as the next charge recharges | A charge is recharging | Its time left |
| Total Recharge | One bar that drains until every charge is back, measured against a full set's recharge | A charge is missing | Its time left |

A count bar's maximum comes from the source. The bar saves the last one it read, so it keeps its shape on a login where the maximum can't be read yet, and it rebuilds itself when it reads a new one.

## What Each Route Can Show

The same kind can work differently depending on where it is read from. "Time text" is what `$abilityTime` shows. Smooth is the Smooth Bar Animation option on the Visibility tab.

| Route | Games | Fill | End Cap | Smooth | Time text | Active state |
| - | - | - | - | - | - | - |
| Duration from the specialization's tracking | All | Drains with the buff | Yes | Not offered | Follows Timer Precision | Always known |
| Cooldown, Recharge, and Total Recharge, from any source | All | Drains with the cooldown or recharge | Yes | Not offered | Follows Timer Precision | Always known |
| Charges the game counts | All | Fills to the count; Live and Forever can hide the count in combat, and the bar still fills | Unsegmented only | Yes | The next charge's recharge, following Timer Precision | Always known on Classic and TBC. On Live and Forever, a hidden count counts as active. |
| Charges the specialization counts itself | All | As above, with the count never hidden | Unsegmented only | Yes | As above | Always known |
| Stacks from the specialization's tracking | All | Fills to the count | Yes; a segmented bar puts it on the highest filled segment | Yes | None | Always known |
| Cooldown Manager buff Duration, in Tracked Bars | Live, Forever | Drains with the Tracked Bars timer | Yes | Yes | The Cooldown Manager's own countdown text | From the Cooldown Manager |
| Cooldown Manager buff Duration, anywhere else | Live, Forever | Drains with the buff, filled by the game | No | No | The icon's countdown text, or the "Cooldown Manager value when unavailable" choice when no shown viewer holds the buff | Known only while a shown viewer holds the buff |
| Cooldown Manager buff Stacks | Live, Forever | Fills to the count, which can be hidden in combat; empty while the buff is down | Unsegmented only | Yes | None | Known only while a shown viewer holds the buff |
| Typed buff or debuff, Duration and Stacks | Classic, TBC | Drains with the aura, or fills to its stacks | Yes | Stacks only | Follows Timer Precision | Always known |

For a Cooldown Manager buff:

- Put it in Tracked Bars to get everything: the fill, End Cap, Smooth, its active state, and its time text.
- In Tracked Buffs, the bar still fills, but has no End Cap or Smooth. Its time text is the icon's countdown, which is blank if that viewer's timers are turned off.
- Not displayed in any viewer, the bar still fills, but can't tell when the buff is up, so When active never shows it, and its time and stacks show what "Cooldown Manager value when unavailable" in Global Options picks. Set the bar to Always Show, or add the buff to Tracked Bars. A viewer that is hidden, such as one set to show only in combat, counts as not displayed while it is hidden.
- An aura whose ability is displayed in Essential Cooldowns or Utility Cooldowns, such as a damage over time effect, is the exception: with no buff viewer holding it, the bar follows that ability's icon for its state, time, and stacks.
- An entry with no spell of its own, such as a trinket's buff or the combat potion, fills only from Tracked Bars.

[Secret Values](Secret-Values) explains why the game hides some of these values in combat on Live and Forever.

## Appearance

The Colors section of a bar's options has:

- The bar color, with an optional gradient, and the border and background colors.
- End Cap: End Cap enabled, its color, Use current border color, Only non-default border colors, and End Cap Width. A new bar has its End Cap off. Segmented Charges bars and segmented Cooldown Manager Stacks bars have no End Cap on any game: their count can be one the game hides, which leaves no way to tell which segment is the highest filled one. A Cooldown Manager buff's Duration bar outside Tracked Bars offers the option but can't draw it.

A new bar starts blue on a black border. Its textures start as the specialization's main bar's, and are set on the Custom Bars > Textures tab. The "Use the same bar texture for all bars" texture locks include custom bars like every other bar.

## Placement and Anchoring

A bar's "(name) Position and Size" section has its Width, Height, Horizontal Position (Relative), Vertical Position (Relative), and Border Width, plus Spacing, Collapse border width, and Growth Direction on a segmented bar. Below those are "Anchor (name) to:", Match Anchor Bar Width, Match Anchor Bar Height, Fill Direction, Anchor Point, and Attach Point, which work as they do for every other bar.

Every new bar starts in the same place: directly above the main resource bar, matching its width. Move each bar after adding it. A custom bar can anchor to any of its specialization's bars or to the screen, and the specialization's other bars can anchor to it.

In Preview Mode, a custom bar drags with every bar anchored with it, and clicking it opens the Bars tab with that bar selected.

On a Live Druid, custom bars follow the specialization a form displays, like every other bar: a form showing another specialization's bars shows that specialization's custom bars, with that specialization's layout, colors, and visibility. A bar tracking something your own specialization doesn't have never does anything there, the same as a talent you haven't taken. Edit Mode and Preview Mode always show your own specialization's custom bars.

## Visibility

The Custom Bars > Visibility tab lists each custom bar. A custom bar offers When active along with the standard show and hide conditions, the same set as the Global Cooldown bar. A new bar is set to show When active, using each kind's "Active while" rule in [Kinds](#kinds). Always Show always shows it, and Never Show never does.

Smooth Bar Animation is offered on Stacks and Charges bars and on Cooldown Manager buff Duration bars. The other timer bars run on the game's own timer, which leaves Smooth nothing to act on.

[Bar Visibility](Bar-Visibility) covers the conditions, opacity, fading, and presets.

## Bar Text

Adding a bar adds a centered bar text entry bound to it: `{$abilityTime}[$abilityTime]` on a Duration, Cooldown, Recharge, or Total Recharge bar, and `{$abilityStacks}[$abilityStacks]` on a Stacks or Charges bar. A segmented Charges bar that fills its recharging charge shows `{$abilityTime}[$abilityTime]` on that charge instead. Changing what a bar tracks, its segments, or the recharge fill moves the default text along, as long as you haven't edited it.

Bar text bound to custom bars is on Custom Bars > Bar Text. Each bar is a choice in the Bound to Bar dropdown as "Name (Custom Bar)", and a segmented Charges bar that fills its recharging charge also as "Name (Custom Bar, Recharging)". Global Bar Text can't be bound to a custom bar.

Three variables read whichever custom bar the text is bound to, and are blank anywhere else:

| Variable | Shows |
| - | - |
| `$abilityTime` | The time left. On a Charges bar, the next charge's recharge. |
| `$abilityStacks` | The stacks or charges |
| `$abilityStacksMax` | The maximum stacks or charges, when known |

A bare check, such as `{$abilityTime}[...]`, asks whether the bar has that value right now. The three can't be compared or used in math on any game. [Bar Text Variables](Bar-Text-Variables#custom-bars) lists them with the rest.

## Color Indicators

Color Indicators can't target a custom bar, so a custom bar's colors are always the ones set in its Colors section. [Color Indicators](Color-Indicators#targets) lists the bars they can target.

## Export and Import

Custom bars travel with their specialization. A profile export that includes a specialization carries each of its custom bars: what it tracks, its options on the Bars tab (including its saved maximum), its textures, its visibility, and the bar text bound to it. Importing writes them into the profile you import to, with the rest of that specialization's settings.

An export string is refused by a different game, so custom bars can't move between Live, Forever, Classic, and TBC. A Cooldown Manager buff's bar depends on the importing character's own Cooldown Manager layout, and shows Not Tracked when that layout doesn't display the buff.

## Limits

- On Live and Forever, the game can hide charge counts, and a Cooldown Manager buff's stacks and stack cap, in combat. The bars still draw them, but the addon can't compare them. In particular, a Charges bar whose count is hidden counts as active even with no charges, so When active can't hide it while the count stays hidden.
- On Live and Forever, a Cooldown Manager buff is offered as Stacks only while the game reports its stack cap, which it can hide in combat. Add such bars out of combat.
- A Cooldown Manager buff's time text is the Cooldown Manager's own countdown, so Timer Precision doesn't apply to it.
- `$abilityTime`, `$abilityStacks`, and `$abilityStacksMax` work only as bare checks in conditions.
- Total Recharge is offered only for charges the specialization counts itself, since it needs a count the addon can do math on.
- Abilities by spell ID and from the Cooldown Manager are offered by the game's base cooldown and charges. One the game reports with neither isn't offered.
- Custom bars have no threshold lines or audio cues, and Color Indicators can't target them.
