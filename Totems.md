# Totems

The Totems bar shows what is in your totem slots: each totem's icon, a fill that drains as its time runs out, and its name and time left through bar text. This page is for players. It covers which specializations have the bar on each game, how to turn it on, its options, colors, bar text, and visibility, and what it can't do in combat on Live and Forever.

| Short name | Game |
| - | - |
| Live | World of Warcraft: Midnight |
| Forever | World of Warcraft: Forever |
| Classic | World of Warcraft Classic (Vanilla Era) |
| TBC | The Burning Crusade Classic (Anniversary) |

## Contents

- [What the Bar Shows](#what-the-bar-shows)
- [Where It Lives](#where-it-lives)
- [Turning It On](#turning-it-on)
- [The Totems Tab](#the-totems-tab)
- [Colors](#colors)
- [Bar Text](#bar-text)
- [Visibility](#visibility)
- [Hiding Blizzard's Totem Frame](#hiding-blizzards-totem-frame)
- [In Combat on Live and Forever](#in-combat-on-live-and-forever)
- [Totem Elements (Forever, Classic, and TBC)](#totem-elements-forever-classic-and-tbc)

## What the Bar Shows

The bar has one node per totem slot. Each node shows:

- The icon of the totem in that slot, beside the node.
- A fill that starts full when the totem appears and drains to empty as its time runs out.
- The totem's name on the left and its time left on the right, through the default bar text.

A node whose slot is empty shows only its border, its background, and a blank icon square.

The bar shows whatever the game puts in a totem slot, with no list of spells behind it. On Live that includes Shaman totems and elementals (Earth Elemental takes a totem slot), summons such as a Shadow or Discipline Priest's Shadowfiend, Mindbender, Voidwraith, and Entropic Rift, and some items and toys.

- A node empties the moment its totem's time runs out, without waiting for the game to report it.
- When a talent extends a summon (for example, Inescapable Torment extending a Mindbender), the node's fill and time follow the new end.
- With Show tooltip on hover turned on, mousing over a node's icon shows that totem's tooltip.

### How Many Nodes

| | Live | Forever, Classic, and TBC |
| - | - | - |
| Slots | 8 (measured on Live 12.1.5) | 4, one per element |
| Nodes shown | Slot 1 through the highest slot holding a totem, never fewer than 4. Show all totem slots shows all 8. | Always all 4 |
| Order | Slot order | Earth, Fire, Water, and Air, which you can reorder |

On Live each node shows one slot, and the game puts a new totem in the lowest free slot, so a totem stays in its node for its whole life. When a totem in a middle slot ends, its node empties in place and the bar keeps its length. When the highest totem ends, the bar shrinks back to the highest slot still in use, but never below 4 nodes.

The bar keeps its width as the node count changes. The nodes narrow to share it.

## Where It Lives

| Game | Specializations | Options | Shown by default | Default position |
| - | - | - | - | - |
| Live | Shaman: Elemental, Enhancement, and Restoration | Shaman > *spec* > General > Totems, just before Health | While a totem is up (existing installs are asked first; see [Turning It On](#turning-it-on)) | Its own bar, 300 pixels below the center of the screen |
| Live | Every other specialization (all 37) | *Class* > *spec* > Timer Bars > Totems, after the timer bars | No: Never Show | Its own bar, 300 pixels below the center of the screen |
| Forever | Shaman | Shaman > General > Totems | Always Show | Above the Elemental Shield bar, at the main bar's width |
| Classic and TBC | Shaman | Shaman > General > Totems | Always Show | Above the Mana bar, at its width |
| Forever, Classic, and TBC | Every other class | None: these classes have no Totems bar | | |

Every Live specialization has the bar because an item or toy can fill a totem slot on any class.

The bar's other settings sit with the rest of its section:

- Shaman: the Totems bar's rows are on the specialization's own Textures, Visibility, and Bar Text tabs, under Visibility and Behavior.
- Live specializations with the bar under Timer Bars: its rows are on the Timer Bars section's own Textures, Visibility, and Bar Text tabs.

### Global Options (Live only)

On Live, Global Options > Totems holds a Totems bar that every specialization with the bar can follow. It has three tabs: Totems, Visibility, and Bar Text. On each specialization's Totems tab, Use global Totems settings sits on two sections:

| Section | Follows Global Options by default |
| - | - |
| Totems Position and Size (with the icon, Show all totem slots, and Hide Blizzard's totem frame) | Yes |
| Totems Colors | No |

A Shaman's Totems visibility can follow Global Options too. A specialization that keeps the bar under Timer Bars always sets its own Totems visibility, while its other Totems sections can still follow Global Options.

Forever, Classic, and TBC have no Global Options Totems screen. The Shaman owns its bar outright, with no Use Global rows.

A Live Druid keeps its specialization's own Totems settings in every shapeshift form.

## Turning It On

The Totems tab starts with an Enabled box. Unchecking it sets the bar to Never Show. [Configure Visibility] beside it opens the Visibility tab on the Totems bar, where you choose exactly when it shows.

| Game and specialization | How it starts |
| - | - |
| Live Shaman, fresh install | Turned on, with no prompt. |
| Live Shaman, existing install | Hidden until you answer the enable prompt. |
| Live, any other specialization | Never Show. Check Enabled on its Totems tab to turn it on. The enable prompt never changes it. |
| Forever, Classic, and TBC Shaman | Comes with the class: Always Show, with no prompt. |

### The Enable Prompt (Live)

If your settings were saved by a version without the Totems bar, the first time you log in on a Shaman you are asked:

> Twintop's Resource Bar now has a Totems bar that shows each of your totems with its icon and time remaining.
>
> Would you like to enable it?

- Yes turns the bar on for all three Shaman specializations in every profile, and in Global Options.
- No leaves it hidden.

Either way, a second popup says where to change it later: the Totems tab of your Shaman specializations (`/trb`).

The answer covers the whole account, so the prompt comes once. It stays with your installed settings, not with profiles or imports. After a No, new profiles and reset settings keep the Shaman's Totems bar hidden too, until you turn it on yourself.

## The Totems Tab

| Section | Options | Games |
| - | - | - |
| Totems Position and Size | Width, height, border width, spacing, what the bar anchors to, Fill Direction, and Growth Direction | All |
| Totems Ability Icon | Show ability icon, Show tooltip on hover, Icon Side, Icon Spacing, Icon Zoom (%), and Collapse border width | All |
| | Show all totem slots: always show a node for every slot. Unchecked, the bar shows four nodes and grows as more totems are up. | Live |
| | Hide Blizzard's totem frame (see [Hiding Blizzard's Totem Frame](#hiding-blizzards-totem-frame)) | Live, Forever, and TBC |
| Totems Colors | See [Colors](#colors) | All |

The icon is on by default, on the left of each node, with its tooltip off. On a vertical bar, an icon set to Top or Bottom goes on the left.

The bar has no Smooth option and no threshold lines.

## Colors

Totems Colors holds:

| Row | What it colors |
| - | - |
| Totems bar (Live) | The fill of every node |
| Earth, Fire, Water, and Air (Forever, Classic, and TBC) | The fill of each element's node. These games have no Totems bar color. The arrows beside each row move that element's node earlier or later on the bar. |
| Change color when ending, with its Ending swatch | Draws the Ending color over a node's fill when its totem has this much time left |
| Change with time left (Seconds left), or Change with GCDs left (GCDs left) | The Ending window, up to 120 seconds or up to 40 global cooldowns at your current GCD length |
| Totems border, Totems background | Every node's border and background |
| End Cap | The bar's End Cap |

Defaults:

| Color | Default |
| - | - |
| Totems bar (Live) | Blue, `#0070DD` |
| Totems border | Black |
| Totems background | Black at 40% opacity |
| Ending | Red, turned on, at 3 seconds left |
| Earth | `#9C7A3C` |
| Fire | `#FF5A1F` |
| Water | `#2E86FF` |
| Air | `#B8E6FF` |

The Totems bar and element colors can each be a gradient, with a second color and a direction. The Ending color is drawn over the fill, so the fill keeps its own color or gradient underneath, and an Ending color with some transparency shows it through. The Ending color switches on at the window, not as a gradual blend, and it works in combat.

### Color Indicators

The Totems bar is a target in the [Color Indicators](Color-Indicators) list on every specialization that has it, with Border, Background, End Cap, and Border Glow. An active indicator recolors every node. The fill has no Bar target: it always comes from the Totems bar color on Live or the element colors elsewhere, and the Ending color.

## Bar Text

Each slot has a name, time, and icon variable, such as `$totem1Name`, `$totem1Time`, and `#totem1`. Forever, Classic, and TBC also name them by element, such as `$earthTotemName`. The full list is on [Bar Text Variables](Bar-Text-Variables#totems).

Each slot is also a choice in the bar text editor's Bound to Bar list:

| Game | Anchors |
| - | - |
| Live | Totem Slot 1 through Totem Slot 8 |
| Forever, Classic, and TBC | Fire Totem, Earth Totem, Water Totem, and Air Totem |

An anchor sits on the node showing that slot, so text follows its element when you reorder the nodes.

The default text gives each slot two entries: *anchor* Name on the left of the node (taking at most 60% of its width) and *anchor* Time on the right.

- On Live the default text belongs to Global Options, on Global Options > Totems > Bar Text. It shows on every specialization with the bar that has Display Global Bar Text on this specialization's bars checked.
- On Forever, Classic, and TBC it is in the Shaman's own bar text.

In a condition, a totem variable works only as a bare check: `{$totem1Time}[...]` asks whether slot 1 holds a totem. It can't be compared or used in math.

Times follow the Timer Precision settings (Global Options > Miscellaneous), in combat too, and keep counting down out of combat while a totem is up.

## Visibility

The Totems bar has its own visibility profile, Totems bar. Its Show Bar When and Always Hide Bar When lists hold the standard conditions plus a Totems group:

| Condition | Meaning |
| - | - |
| A totem is up | At least one slot holds a totem with time left |
| No totem is up | No slot does |

Both work in combat. The default for a Live Shaman is Show Bar When: A totem is up, so the bar fades out when your last totem ends. The Totems preset in Global Options > Visibility > Manage Presets holds the same settings.

See [Bar Visibility](Bar-Visibility) for how show conditions, hide conditions, and presets work.

## Hiding Blizzard's Totem Frame

Hide Blizzard's totem frame is on the Totems tab, below the icon options. It is off by default.

| Game | Offered |
| - | - |
| Live | Yes |
| Forever | Yes |
| TBC | Yes |
| Classic | No: Blizzard draws no totem frame there |

When checked, it hides Blizzard's totem icons under the player frame while your current specialization's Totems bar is turned on. Blizzard's frame comes back when you uncheck the option or set the bar to Never Show. If another addon already hides Blizzard's totem frame, the option leaves it alone.

On Live the option is part of Totems Position and Size, so it follows Global Options while that section's Use global Totems settings is checked.

## In Combat on Live and Forever

On Live, the game hides totem data from addons in combat: which totem is in a slot, its name, its icon, and its time left (measured on Live 12.1.5). The bar handles Forever the same way. [Secret Values](Secret-Values) covers what the game hides and when.

The bar is built so that nothing it draws depends on reading those values. In combat it still:

- Fills, drains, and empties each node on time.
- Shows each totem's icon, and its name and time in bar text.
- Grows and shrinks the node count on Live, and answers A totem is up and No totem is up.
- Draws the Ending color over a node at its window, over the node's own color or gradient.
- Keeps each element's color on Forever, because the element is the slot itself.

What that design rules out, on every game:

- Bar text can't compare a totem's time or name, or do math with it, such as `{$totem1Time<5}`. A totem variable in a condition only asks whether that slot holds a totem.
- On Live every node has the same fill color. The bar can't tell which totem is in a slot, so there are no per-totem colors.
- The bar can't leave out particular totems, elementals, or items. Anything in a totem slot shows.
- Nodes stay in slot order. The bar doesn't sort totems by time left.
- No Color Indicator reacts to a totem ending. The Ending color on the Totems tab does that.
- The bar has no threshold lines.

Classic and TBC hide nothing, but the bar offers the same options there.

## Totem Elements (Forever, Classic, and TBC)

On Forever, Classic, and TBC each totem slot belongs to one element, and only Shamans have the bar. The bar shows the four elements as four fixed nodes:

| Slot | Element | Variables | Anchor | Default color |
| - | - | - | - | - |
| 1 | Fire | `$fireTotemName`, `$fireTotemTime`, `#fireTotem` | Fire Totem | `#FF5A1F` |
| 2 | Earth | `$earthTotemName`, `$earthTotemTime`, `#earthTotem` | Earth Totem | `#9C7A3C` |
| 3 | Water | `$waterTotemName`, `$waterTotemTime`, `#waterTotem` | Water Totem | `#2E86FF` |
| 4 | Air | `$airTotemName`, `$airTotemTime`, `#airTotem` | Air Totem | `#B8E6FF` |

- The nodes start in Blizzard's order, Earth, Fire, Water, and Air. Reorder them with the arrows beside the element rows in Totems Colors.
- All four nodes always show, empty or not, so these games have no Show all totem slots option.
- The slot-numbered variables (`$totem1Name` through `$totem4Name`, and the rest) still work, as aliases for the element names.
- Each element's node takes that element's color. On Forever these colors hold in combat, since the element is the slot itself.
