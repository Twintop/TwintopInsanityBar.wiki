# Color Indicators

A Color Indicator recolors part of a bar while a condition holds: a buff is up, a proc is ready, a cooldown's buff is about to end, or your resource is close to overcapping. This page is for players setting them up. It covers where the list lives, how the winning color is picked when several rows apply, what a row can recolor, the modifiers, built-in and custom indicators, and the sections below the list.

## Where to Find Them

Every specialization has its own Color Indicators tab, and each keeps its own list.

| Flavor | Path |
| - | - |
| Live | Class > Specialization > Visibility and Behavior > Color Indicators |
| Forever, Classic, and TBC | Class > Visibility and Behavior > Color Indicators |

Forever, Classic, and TBC keep one set of settings per class, so each class has one list. Other paths on this page are written for Live; on Forever, Classic, and TBC, skip the Specialization step.

The tab holds these sections, top to bottom. Each appears only where it applies.

| Section | Holds | Shown on |
| - | - | - |
| Color Indicator Priority | The rows, then the Add Built-in Color Indicator and Add New Custom Color Indicator buttons | Every specialization |
| Gradient Colors (Secrets) | Gradient rows such as Overcap, then the Add Built-in Gradient Color button | Live and Forever, where the resource can overcap |
| End of ... Configuration | When each Ending row turns on, one section per row (for example, End of Apotheosis Configuration) | Specializations with an Ending row |
| ... Configuration | The minimum stacks for a stack row (Resonant Energy Configuration, Hit Combo Configuration) | Shadow Priest and Windwalker Monk on Live |
| Overcapping Configuration | Where Overcap starts | Resources that can overcap |

### Flavor Differences

| | Live | Forever | Classic | TBC |
| - | - | - | - | - |
| Custom indicators from the Cooldown Manager | Yes | Yes | No | No |
| Custom indicators by spell ID | No | No | Yes | Yes |
| Custom indicators from a threshold line | Yes | Yes | Yes | Yes |
| Gradient Colors (Secrets) section | Yes | Yes | No | No |
| Overcap | Gradient row | Gradient row | Row in Color Indicator Priority | Row in Color Indicator Priority |
| Hidden Viewer Grace Period setting | Yes | Yes | No | No |

## A Row

Each row in Color Indicator Priority has, from left to right:

| Control | What it does |
| - | - |
| Remove (red X) | Removes the row after asking. See [Deleting and Restoring](#deleting-and-restoring). |
| Edit | Opens a menu with Change Source and the row's Modifiers. |
| Move Up and Move Down | Raise or lower the row's priority. |
| Targets dropdown | Picks the bars and elements the row recolors. It summarizes the picks, or reads Disabled when there are none. On a built-in row, hover it to read what the row tracks. |
| Color | The color the row applies. The label beside it names the condition. |

A row with no targets is off, and its color swatch is grayed out. Checking any target turns it on. To turn a row off without losing its color, uncheck its targets.

The color has a second swatch and a direction button for fills. Left-click the button to cycle Disabled, Horizontal, and Vertical. With a direction set, a Bar element fills with a gradient from the first color to the second. Borders and backgrounds always use the first color.

## Which Color Wins

### Rows in Color Indicator Priority

Each element of each bar is decided on its own. Of the rows that target an element and whose condition is met right now, the highest one in the list sets its color. When none is met, the element keeps the color set on its bar's own tab.

Built-in rows, copies, and custom rows share one list and follow the same rule. Only the position matters, so move a row up to let it win over the rows below it.

For example, suppose row 1 targets the resource bar's Border, and row 3 targets its Border and Background. While both are met, the Border shows row 1's color and the Background shows row 3's. When row 1's condition ends, row 3 takes the Border too.

Border Glows work the same way per bar: the highest met row that picks any glow on a bar decides which glows run there, and in which color.

### Gradient Colors (Secrets)

Live and Forever only. A gradient row changes an element's color only once your resource reaches a threshold, such as Overcap at the level set in Overcapping Configuration. Below the threshold, the element shows whatever the rows in Color Indicator Priority chose. At or above it, the element shows the gradient's color. The game itself compares your resource to the threshold, which is why this works while the resource is a [secret value](Secret-Values).

When several gradient rows target the same element, the highest met row in the Gradient Colors (Secrets) list wins.

## Targets

The targets dropdown lists your specialization's own bars first, then the bars every specialization shares.

| Bar | Elements | Listed for |
| - | - | - |
| Your specialization's bars | Bar, Border, Background, and End Cap. Some bars name their own, such as Holy Priest's Holy Words bar with End Cap (Serenity), End Cap (Sanctify), and End Cap (Chastise). | Every specialization |
| Health Bar | Border, Background, End Cap | Every specialization |
| Player Cast Bar | Bar (Hardcast), Bar (Channeled), Border, Background, End Cap, Channeled Tick Color | Every specialization |
| Target Cast Bar and Focus Cast Bar | Border, Background, End Cap | Every specialization |
| Pet Cast Bar | Bar (Hardcast), Bar (Channeled), Border, Background, End Cap, Channeled Tick Color | Specializations with a pet |
| Pet Resource | Bar, Border, Background, End Cap | Specializations with a pet |
| Pet Health | Border, Background, End Cap | Specializations with a pet |
| Totems | Border, Background, End Cap | Specializations with the Totems bar |

Every bar in a flat row's dropdown also has a Border Glow submenu. It lists the glows defined in Global Options > Visibility and Behavior > Glows. Check any number of them, and they all run together while the row wins. A glow marked "(own color)" always uses its own color; the others take the row's color.

Some built-in rows list only the bars they apply to.

Gradient rows have no Border Glow, and can't target the cast bars' Bar (Hardcast) and Bar (Channeled) elements or the Player Cast Bar's Channeled Tick Color.

## Modifiers

The Edit menu's Modifiers change when a row counts as met. A row's label shows the modifiers it has.

| Modifier | Effect | Label | Offered on |
| - | - | - | - |
| Not Active | The row applies while its condition is not met. | Not: ... | Rows in Color Indicator Priority, except a threshold row in its Static state |
| Only In Combat | The row applies only while you are in combat. Out of combat it is off, even with Not Active. | ... (In Combat) | Every row, including gradient rows |

A row with both reads, for example, "Not: Apotheosis is active (In Combat)".

Not Active treats a condition that can't be read differently by kind:

- A custom row whose source can't be read stays off, with or without Not Active.
- A built-in row whose condition the addon has no answer for counts as not met, so Not Active turns it on.

Gradient rows don't offer Not Active: their condition only switches the threshold step on or off, and the threshold itself decides when the color changes.

Some built-ins start with Only In Combat on, such as every Overcap row. Turning it off is saved and stays off.

## Built-in Indicators

Built-in rows come with the addon, one set per specialization. Hover a row's targets dropdown to read what it tracks. A row with a CDM badge needs Blizzard's Cooldown Manager: its ability has to be in one of the Cooldown Manager's viewers, or the row has nothing to follow.

When an update adds a built-in, it normally joins your list at the bottom, with no change to the rows you already have.

### Copies

Copies let one condition drive different colors on different elements, for example the resource bar's Border in one color and the Health Bar's Background in another.

Add Built-in Color Indicator, shown when the specialization has built-ins, opens a menu of them, sorted by name, each with its description. Picking one adds a copy at the bottom of the list. A copy:

- Follows the same condition as its built-in, and has the same label.
- Starts off, with no targets, in the built-in's default color and default modifiers.
- Has its own color, targets, modifiers, and position.

The gradient section has its own Add Built-in Gradient Color button below its rows, which works the same way for gradient rows.

### Change Source

On a built-in or copy, Edit > Change Source lists the other built-ins of the same kind: flat rows list flat built-ins, and gradient rows list gradient built-ins. Picking one points the row at it in place. The row keeps its color, its modifiers, and the targets the new built-in offers.

Changing the source of an original built-in turns it into a copy of the new one (or, if you pick a built-in you removed, back into that built-in) and removes the original from the list. Add Built-in Color Indicator can add the original back.

### Deleting and Restoring

Every row can be removed, built-ins included. The red X asks first; for a built-in, the confirmation says Add Built-in Color Indicator (or Add Built-in Gradient Color) can add it back.

- A removed built-in stays removed through logins and updates. Its copies keep working.
- To get it back, pick it in Add Built-in Color Indicator. While it is removed, that adds the original back instead of a copy, at the bottom of the list, with no targets.
- Removing a copy or a custom row deletes it.

## Custom Indicators

Add New Custom Color Indicator adds a row you define. It goes to the bottom of the list, white, with no targets, so it starts off. From there it works like any other row: targets, color, modifiers, priority, and Border Glows.

Custom rows show a Custom badge. When the row can't follow its source, the badge reads Custom - Not Tracked, the name fades, and the badge's tooltip says why. Its color and targets stay editable either way.

The button opens a menu of the sources the flavor has. On Live and Forever, a specialization with no eligible threshold lines skips the menu and opens the Cooldown Manager list directly.

| Source | Menu entry | Flavors | Row label |
| - | - | - | - |
| A buff in the Cooldown Manager | Buffs (CDM) | Live, Forever | ... is active |
| A buff or debuff by spell ID | Buff or Debuff by Spell ID | Classic, TBC | ... is active |
| A threshold line's state | Threshold Line | All four, on specializations that have eligible lines | ... is usable, ... is on cooldown, and so on |

Edit > Change Source re-points a custom row at another entry, spell ID, or line state.

### From the Cooldown Manager (Live and Forever)

The Buffs (CDM) menu lists the passive entries in your Cooldown Manager layout: your buffs, debuffs you put on enemies, and on Live the buffs of your trinket slots and the Combat Potion buff. They are sorted by name under these headings:

| Heading | Entries |
| - | - |
| Buffs (Displayed) | Known, and shown in Tracked Buffs or Tracked Bars |
| Buffs (Inactive) | Shown, but not known right now (a talent you haven't taken, a trinket without that buff) |
| Buffs (Not Displayed) | Known, but in the Cooldown Manager's Not Displayed list |
| Buffs (Inactive and Not Displayed) | Neither |

Every entry can be picked. The row turns on while the Cooldown Manager shows the buff as up. For it to work, the buff has to be in Tracked Buffs or Tracked Bars, or be the aura of an ability you show in Essential Cooldowns or Utility Cooldowns, and that viewer has to be on screen (see [When a Source Can't Be Read](#when-a-source-cant-be-read)).

A row reads Not Tracked when:

- The buff isn't displayed in the Cooldown Manager, and isn't the aura of an ability you display there.
- You haven't learned its talent.
- The trinket in that slot has no buff to track.
- The entry isn't in the Cooldown Manager anymore. If Blizzard renumbers an entry, the row follows it to the one entry with the same spell; if there isn't exactly one, edit the row to pick another.
- The Cooldown Manager is unavailable or turned off.

The Combat Potion entry may not notice a different potion type until the Cooldown Manager refreshes. Opening its settings refreshes it.

The Cooldown Manager lists only the class and specialization you are playing. On any other specialization's tab, the Cooldown Manager choices in Add and Change Source are grayed out with a tooltip saying why, and existing rows show the name saved with them. Colors, targets, modifiers, and priority stay editable. Those choices are also grayed out while the Cooldown Manager isn't available (the tooltip gives Blizzard's reason, such as a level requirement), is turned off in the game's options, or hasn't built its data yet.

For how the addon reads the Cooldown Manager, see [Cooldown Manager Integration](Cooldown-Manager-Integration).

### By Spell ID (Classic and TBC)

Classic and TBC have no Cooldown Manager. Buff or Debuff by Spell ID opens a prompt for a spell ID. As you type, it names the spell, and OK is available only once the ID belongs to a spell.

- For a helpful spell, the row turns on while any rank of it is a buff on you, from any caster.
- For a harmful spell, the row turns on while any rank of it is your debuff on your target.

The row shows the spell ID in its badge tooltip. A row whose ID no longer names a spell reads Not Tracked.

### From a Threshold Line

Threshold Line lists the specialization's built-in threshold lines, apart from the few that have no sound option on the Threshold Lines tab. Custom thresholds aren't listed. Each line opens the states it offers, beside swatches of the line's colors.

| State | On while | Color | Offered for |
| - | - | - | - |
| Usable | The line's ability can be used | The line's Over Threshold color | Every eligible line |
| Unusable | It can't | The line's Under Threshold color | Every eligible line |
| On Cooldown | The ability is on cooldown | The line's Unusable color | Lines with a cooldown |
| Out of Range | You are in combat and your target is out of the ability's range | The line's Out of Range color | Lines that check range, on specializations with an Out of Range color |
| In Range | Not Out of Range, so always on out of combat | The line's Over Threshold color | Same as Out of Range |
| Static | You know the ability | The line's static color | Lines whose Color Mode is Static |

A line in Static color mode offers only Static, and a Static row doesn't offer Not Active.

The row's color follows the line and can't be picked on this tab. Change it in the specialization's Thresholds section: Threshold Shared Settings > Threshold Line Colors, or the line's own colors on Threshold Lines.

A threshold row reads Not Tracked and stays off when you don't have the ability right now, when the line is no longer available, or when the line's Color Mode changes so it no longer offers the row's state. Changing the Color Mode back turns the row on again.

## Ending Colors

An Ending row turns on while a buff has little time left, for example "Apotheosis ending" on Holy Priest. Its section below the list, such as End of Apotheosis Configuration, picks how "little" is measured:

- GCDs until the buff ends (for example, GCDs until Apotheosis ends), with a slider for the number of GCDs.
- Time until the buff ends (for example, Time until Apotheosis ends), with a slider in seconds.

Ending rows are built-ins: many Live specializations have one or more, and Rogue has Slice and Dice Ending on Forever, Classic, and TBC. Put an Ending row above the row for the same buff being active, so the Ending color wins at the end. Custom rows offer only "is active", with no Ending state.

## Overcap

Overcap recolors an element as your resource nears its maximum. Overcapping Configuration sets where it starts:

| Option | Overcap starts at |
| - | - |
| Relative ... Offset from Maximum, with Relative ... Offset Amount | Your maximum plus the offset, which is zero or negative |
| Fixed ... Value, with Overcap Above ... | The value you set |

The dots stand for your resource's name, as in "Fixed Energy Value".

On Live and Forever, Overcap is a gradient row in Gradient Colors (Secrets), described in [Which Color Wins](#gradient-colors-secrets).

On Classic and TBC, Overcap is a row in Color Indicator Priority like any other, labeled for its resource (for example, Overcapping Rage). It turns on while your resource is at or above the threshold, and competes with the rows around it by position. There is no gradient section on these flavors.

On every flavor, Overcap starts with Only In Combat on. Rogue Overcap, and Druid Energy Overcap (Feral on Live), also stay off while you are stealthed.

## When a Source Can't Be Read

A row only recolors when its condition is known to be met. When the condition can't be read, the element keeps whatever the next row down, or its bar's own color, gives it.

| Source | Can't be read when | What you see |
| - | - | - |
| Cooldown Manager buff | No Cooldown Manager viewer on screen (or hidden within the grace period below) holds the entry or its ability | The row is off, even with Not Active. If its entry is missing or untracked, the row reads Not Tracked. |
| Cooldown Manager layout | The Cooldown Manager is unavailable, turned off, or still building its data | The Cooldown Manager choices in Add and Change Source are grayed out. Custom rows read Not Tracked while it is unavailable or off. |
| Spell ID | The ID names no spell | The row is off and reads Not Tracked. |
| Threshold line | You don't have the ability, the line is gone, or its Color Mode no longer offers the state | The row is off and reads Not Tracked. |
| Built-in condition | The addon has no answer for it | It counts as not met, so the row is off, or on with Not Active. |

The Cooldown Manager's viewers often hide, for example out of combat when they are set to show only in combat. So that rows don't drop out the moment a viewer hides, the addon keeps reading a hidden viewer for a short time. Set how long in Global Options > Visibility and Behavior > Miscellaneous > Cooldown Manager > Hidden Viewer Grace Period (seconds), from 0 to 60. The default is 10.

## Use Global

Color Indicators have no Use Global option. Each specialization keeps its own list, even for rows that target a shared bar such as the Health Bar or the Player Cast Bar.

Two settings elsewhere still reach them:

- A threshold row's color follows its line, and the line's colors come from Global Options when that specialization's Threshold Line Colors section has Use global settings checked.
- A shared bar's own colors can come from Global Options. A row that wins an element replaces that color; when no row wins, the element shows the bar's color, wherever it comes from.

## Profiles and Import

Color Indicators are saved with the specialization's settings, so they travel with profiles and exports. Importing a specialization's settings replaces its custom rows, its copies, and its list of removed built-ins with the imported ones.

## Related Settings

| Setting | Where | Link to Color Indicators |
| - | - | - |
| Glows | Global Options > Visibility and Behavior > Glows | Defines the glows the Border Glow submenus list |
| Buff Alerts | Class > Specialization > Visibility and Behavior > Audio Cues > Add New Audio Cue > New Buff Alert | Plays a sound when a buff starts, picked from the same Cooldown Manager list (Live and Forever) or spell ID prompt (Classic and TBC). Alerts are separate from Color Indicator rows. |
| Threshold Line Colors | Class > Specialization > Thresholds > Threshold Shared Settings, in its Threshold Line Colors section | Sets the colors threshold rows follow |
