# Developer Tooling

A map of the `build/` folder of Twintop's Resource Bar: what each script and harness piece is for, when to run it, and which ones CI runs. It is for contributors. Flags and step-by-step usage live in [build/README.md](https://github.com/Twintop/TwintopInsanityBar/blob/main/build/README.md) and [build/harness/README.md](https://github.com/Twintop/TwintopInsanityBar/blob/main/build/harness/README.md); this page links there instead of repeating them. The four flavors (Live, Forever, Classic, and TBC) and their capability flags are on [Addon Architecture Diagram](Addon-Architecture-Diagram#flavors).

## At a Glance

| Tool | For | Run it | CI job |
| - | - | - | - |
| `dev-link.ps1` | Point a game client at your checkout | Once per client, and again after editing a TOC | None |
| `lint-core.ps1` | Keep flavor, class, spec, and spell knowledge out of `Core/` | Any change to `Core/` (including `Core/News.lua`) or to what a flavor declares | Lint Core |
| `locale-check.ps1` | Locale strings are only added at the end of a file | Any locale change, and after every rebase | Locale order |
| `smoke.ps1` | Load every flavor for every class through `ADDON_LOADED` | Any Lua, TOC, XML, or manifest change | Smoke load |
| `drivers.ps1` | Behavior checks in the harness | Any change; narrow it with `-Driver` and `-Flavor` while you work | Harness drivers |
| `render-compare.ps1` | Bar text shows the same as on another ref through a scripted scenario | A change to when bar text updates that must not change what it shows | None |
| `font-compare.ps1` | Every bar text string gets the same font as on another ref | A change to font or media handling | None |
| `luals-check.ps1` | LuaLS type check against a baseline | Before pushing any Lua change | LuaLS |
| `stage.ps1` | Build one flavor's release zip | To inspect a build locally; CI runs it for every release tag | Release: Stage |
| `forever-probe/` | An in-game addon that records client facts | When only the client can answer a question | None |
| `patches/tickcost-probe.patch` | The `/trb tickcost` probe, which times the tick in game; never merged | Apply it to measure a change, and reverse it before you commit | Tick cost patch |

CI also runs a Lua syntax job, `luac5.1 -p` on every tracked Lua file outside `Libs/`, which covers files no TOC loads.

## Requirements

- PowerShell: Windows PowerShell 5.1 or PowerShell 7. CI runs the scripts under PowerShell 7 on Ubuntu, so everything but `dev-link.ps1` (directory junctions) runs there too.
- A Lua 5.1 interpreter for the harness and the scripts that use it (`smoke.ps1`, `drivers.ps1`, and the two compare scripts). Put `lua5.1` on the PATH or pass `-Lua <path>`. build/README.md says where to get one.
- `git` on the PATH, for `locale-check.ps1`, `luals-check.ps1`, and the compare scripts.
- lua-language-server and Ketho's WoW API annotations for `luals-check.ps1`. The `sumneko.lua` and `ketho.wow-api` VS Code extensions provide both.

## dev-link.ps1

One checkout can serve all four clients. `dev-link.ps1 -Flavor <flavor> -AddOnsPath <client AddOns folder>` creates a real `TwintopInsanityBar` folder there that holds directory junctions back to the checkout's `Core`, `Libs`, `Images`, `Sounds`, `StatusBars`, and `Flavors`, plus copies of `LICENSE`, `README.md`, and the flavor's TOC. Edits in the checkout reach every linked client. The copied files don't, so run it again after editing a TOC.

| Client | `-Flavor` | Setup |
| - | - | - |
| Live (`_retail_`) | `mainline` | None when you clone into `_retail_\Interface\AddOns`: the root TOC references `Flavors\Mainline\` directly, so the checkout is the addon. With the checkout anywhere else, link it like the others. |
| Forever (`_forever_`) | `forever` | `-AddOnsPath` is `_forever_\Interface\AddOns`. |
| Classic (`_classic_era_`) | `classic` | `-AddOnsPath` is `_classic_era_\Interface\AddOns`. |
| TBC (`_anniversary_`) | `tbc` | `-AddOnsPath` is `_anniversary_\Interface\AddOns`. |

`-Remove` deletes the linked folder without following its junctions, and refuses when the folder holds a real subfolder. `-TocSuffix <Suffix>` also writes `TwintopInsanityBar_<Suffix>.toc`. Junctions need no administrator rights, but they are Windows-only.

## lint-core.ps1

Core never names a flavor, class, spec, spell, or bar. `lint-core.ps1` enforces part of that rule. It scans every `.lua` file under `Core/` except `Core/Localization/`, strips `--` comments line by line, and fails on:

| Kind | Examples |
| - | - |
| A class token as a whole word, in any casing | `druid`, `settings.deathknight` |
| A literal class or spec ID comparison (0, "not set yet", is allowed) | `classId == 11`, `2 ~= specId` |
| A literal spell ID in an assignment, comparison, numeric table key, or spell API call | `spellId == 61304`, `[372608] =`, `C_Spell.GetSpellInfo(61304)` |
| Flavor vocabulary as a string, a key, or a field | A `resourceType` token, a bar type key, a snapshot `*Attribute` value, a form or visibility condition key, a threshold category |

The vocabulary is harvested from `Flavors/` on every run, minus Core's own resource types (`coreResourceTypes`) and built-in bar types. The script also fails when a flavor declares a `resourceType` that neither its `Resources.lua` nor Core names.

A line with the comment `-- lint-core: allow (<reason>)` is skipped, for a word that only collides with flavor vocabulary. `-Allow <file>` takes regexes matched against `path:line`.

A clean run is not proof that Core is class-agnostic. It misses:

- Class names inside composite identifiers. `_` counts as a word character, so `hunter_beastMastery` passes.
- Spec names, unless a flavor declares one as vocabulary.
- Bar text variable names (shared ones such as `$resource` would collide), and any kind of flavor data that has no harvest rule.
- A literal ID outside the spell ID shapes above, such as a table read like `talents[12345]` or an argument to a function the patterns don't name.

It also flags lines you might not expect. Only `--` to the end of a line is stripped, so text inside `--[[ ]]` block comments and long strings is linted as code. `Core/News.lua` holds its changelog in a long string, so a Core News bullet that names a class fails; a class-specific bullet belongs in the flavor's `News.lua`. A string literal that contains `--` loses the rest of its line to the strip.

CI's Lint Core job runs it on every pull request.

## locale-check.ps1

Translators work from the end of `enUS.lua`. A string is added after every existing one, and a changed English string is removed where it was and added again at the end. `locale-check.ps1` compares each `Core/Localization/xxXX.lua` in your working tree with the merge base of `-Base` and `HEAD`. It fails when an added `L[...]` line has an original string line after it: an insertion in the middle, or an enUS string edited in place. Outside enUS, a string edited in place (its key removed and added in one hunk) is a refined translation and passes. Removals are fine anywhere, and lines after the last string, such as a locale block's closing `end`, don't count.

- `-Base` defaults to `origin/<base branch>` in a GitHub pull request and to `origin/main` otherwise. On a stacked branch, pass the branch below it. The base must be fetched.
- Run it after every rebase or restack, not only after editing a locale file. A rebase that applies cleanly can still put this branch's appended strings above the lower branch's, in the middle of the file.
- CI's Locale order job measures a pull request from its base branch and a push to `main` from the commit before the push.

The rules for translators are on [Translating](Translating).

## The Harness

`build/harness/` loads the addon the way the client would, file by file in TOC order, under a stubbed WoW API, with a plain Lua 5.1 interpreter. It catches what a static checker can't: load-order errors, nil indexing at file scope, errors in the settings bootstrap and event handlers, and, through drivers, behavior. It is not the game; [What the Harness Emulates](#what-the-harness-emulates) says where it stops.

### Files

| File | Role |
| - | - |
| `load.lua` | The entry point: `lua5.1 build/harness/load.lua <addonDir> <tocRelPath> [classId] [events]`. It reads the TOC and its XML includes, loads each file in order (skipping `Libs/`), then fires the comma-separated events. `classId` (default 5, Priest) is what `UnitClass` answers, so that class's module is the one that registers. It exits 1 on any real error. |
| `stubs.lua` | The stubbed client: globals, frames, namespaces, libraries, curves, and event firing. Drivers call `stubs.fireEvents` and, for table payloads and unit-filtered events, `stubs.fireEventWith`. |
| `snapshot.lua` | Deterministic serialization (sorted keys, functions as `<function>`) for `TRB_DUMP_SAVED` and `TRB_SNAPSHOT`, and `collect`, which gathers what `TRB_SNAPSHOT` writes. |
| `font-edge-save.lua` | Rewrites a save's fonts into the edge cases `font-compare.ps1 -EdgeCases` uses. |
| `drivers/` | The check drivers and their `parity.lua` helper; see [Drivers](#drivers). |

An event in the list can carry arguments as `EVENT:arg1;arg2`, with numbers converted. The harness supplies `ADDON_LOADED`'s addon name, `PLAYER_ENTERING_WORLD`'s initial-login flag, and `PLAYER_SPECIALIZATION_CHANGED`'s unit. Callbacks the handlers queue with `C_Timer` run after every handler for that event finishes.

### Environment Variables

| Variable | Effect |
| - | - |
| `TRB_SAVED=<file>` | Loads a WoW SavedVariables file before the addon, for the second-login path: migrations, merge, and seeding. Only the globals the TOC's `## SavedVariables:` line names are taken. Each flavor has its own (`TwintopInsanityBarSettings`, `TwintopInsanityBarForeverSettings`, `TwintopInsanityBarClassicSettings`, and `TwintopInsanityBarTBCSettings`), so use a save from that flavor's client. |
| `TRB_DUMP_SAVED=<file>` | After the events, writes the saved-variables globals as a loadable file. Fire `PLAYER_LOGOUT` last so the addon assigns them. Feed the dump back through `TRB_SAVED`, with any class ID, to simulate the next login. |
| `TRB_SNAPSHOT=<file>` | After the events, writes a deterministic dump of the merged settings, the class and spec registries, the character, the bar type registry with each type's default dimensions, colors, and textures, the bar text variable registry's keys, a set of localization keys, and every options module's `LoadDefaultSettings(true)`. Diffing two snapshots proves a refactor changed no defaults. |
| `TRB_DRIVER=<file>` | Runs a driver's hooks. |

Some drivers read their own variables: `TRB_SPEC` (the specialization index, for `bartext-conformance`, `bartext-fonts`, and `bartext-render`), `TRB_CONFORMANCE_DRAWS`, `TRB_FONT_OUT`, `TRB_REGISTER_SAVED_MEDIA`, `TRB_RENDER_OUT`, and `TRB_RENDER_SAVE_ONLY`. The harness README describes each.

### What the Harness Emulates

| Area | In the harness | What it means for a check |
| - | - | - |
| Load order | Every TOC and XML entry, in order. `Libs/` files are skipped, and `LibStub` hands out permissive stand-ins. LibSharedMedia's stand-in has a small media table and working `Register`, `Fetch`, and registration callbacks. | Load-order and file-scope errors are real. Library behavior isn't, except the media calls. |
| Client and flavor | `GetBuildInfo` reports the TOC's interface number. Below 30000 (Forever, Classic, and TBC), `GetSpecialization`, `GetSpecializationInfo`, and `GetNumSpecializationsForClassID` read as nil, and everywhere but Classic and TBC so does `CombatLogGetCurrentEventInfo`. Only a Classic or TBC TOC has `C_CombatLog.GetCurrentEventInfo`. A Classic or TBC TOC also loses `C_ClassTalents`, charged combo points, PvP talents, and gliding info, gets three talent tabs, sets `WOW_PROJECT_ID`, and errors when code registers `PLAYER_SWING` or another event that client lacks. | A call one client doesn't have fails offline the way it does in game. |
| Forever's gate | The stubs don't define `WOW_PROJECT_CAMELOT`, so Forever's flavor gate blocks the addon. `parity.Install` sets it and `WOW_PROJECT_ID` to 18. | A Forever run without a driver loads its files but skips the bootstrap. |
| Colors | `ColorMixin`, the ColorUtil helpers, `C_ColorUtil`, and color and numeric curves (also through `UnitPowerPercent` and `UnitHealthPercent`) behave as the client's. Class colors are white. | Color math can be asserted exactly. |
| Frames | Frames record shown state, scripts, registered events, value, and text. Every other widget method is a no-op. `GetPoint` always answers `CENTER` at 0, 0, `GetMinMaxValues` always answers 0, 1, and a frame is never added to its parent's children. | Layout, positions, sizes, and bar ranges need a driver that records them. |
| Unknown globals | An unknown global reads as a callable stub, and an all-caps one reads as its own name, like a Blizzard global string. The run ends by listing them as `Unknown globals touched`. | A misspelled global, or a local function called above its definition, passes the harness and fails in game. LuaLS catches it as `undefined-global`. |
| Time | `GetTime` is the process clock. `C_Timer.After` and `C_Timer.NewTimer` callbacks run in queue order after each event, whatever their delay. Tickers never fire, and no `OnUpdate` runs unless a driver calls it. | Timing logic needs a driver with a test clock. |
| Game state | No target, out of combat, `UnitPower` 0 of 100, no auras, no spell known to `C_SpellBook`, and every spell named `Spell<id>` and off cooldown. `issecretvalue` is always false. | Secret values and real spell data exist only where a driver fakes them. |
| Cost | Widget calls cost nothing. | The harness can't measure performance; see [Performance Principles](Performance-Principles). |

### Reading the Output

| Line | Meaning | Fails the run |
| - | - | - |
| `SYNTAX` | A file didn't compile. | Yes |
| `ERROR` | A file errored while loading. | Yes |
| `EVENT ERROR <event> (frame <name>)` | An event handler errored. | Yes |
| `SNAPSHOT ERROR` | `TRB_SNAPSHOT` couldn't collect its dump. | Yes |
| `DRIVER ERROR` | A driver hook, or a step a driver ran under `xpcall`, errored. | Yes |
| `TAB ERROR` | An options tab failed to build (`options-tabs`). | Yes, in `drivers.ps1` |
| `PASS`, `FAIL` | One driver check. | `FAIL` does |
| `TIMER ERROR` | A deferred `C_Timer` callback errored. | No |
| `Loaded N files (M libs skipped), K failures` | The load summary. | Its absence fails `smoke.ps1` |

`TIMER ERROR` lines are informational because the addon builds much of its UI in deferred callbacks that eventually reach something the stubs can't emulate. They can still hide a real bug. The queue stops at the first failing callback, and the rest wait for the next event, so code after the failure may never run in that run. `smoke.ps1` prints the count for each class, and a count that changes is worth a look. A driver that needs the deferred setup to finish fires placeholder events until no timer fails (see [Writing a Driver](#writing-a-driver)).

## smoke.ps1

For each flavor (Live's TOC at the repository root, the others under `Flavors/<Flavor>/`) and each class ID its `Manifest.lua` declares, `smoke.ps1` runs `load.lua` through `ADDON_LOADED`: 13 runs for Live and 9 for each other flavor. A run fails on any `SYNTAX`, `ERROR`, `EVENT ERROR`, or `SNAPSHOT ERROR` line, or when it prints no `Loaded` line, which means the harness never ran the TOC. `-Flavor` restricts it to one flavor.

It goes no further than the settings bootstrap. It never fires `PLAYER_LOGIN` or builds an options tab, and on Forever it stops at the flavor gate. `drivers.ps1` covers the rest. CI's Smoke load job runs it for every flavor.

## Drivers

A driver is a Lua file under `build/harness/drivers/` that returns hook functions; `load.lua` runs it when `TRB_DRIVER` names it. Each hook gets a context table (`TRB`, `stubs`, `addonName`, `addonDir`, `tocRel`, `classId`, and `harnessDir`):

- `afterInstall` runs after the stubs install and before the addon's files load.
- `afterLoad` runs after the files load without errors, before the events.
- `afterEvents` runs after the events. A number it returns counts as that many failures.

### drivers.ps1

`drivers.ps1` runs 27 drivers, each with the events `ADDON_LOADED,PLAYER_LOGIN,PLAYER_ENTERING_WORLD`. Most run once for every class of every flavor. `options-tabs`, `colors`, `combat-conditions`, `timer-precision`, `mounted-conditions`, `bartext-display-list`, and `bartext-refresh` run once per flavor, as the flavor's first class. A run fails on any `FAIL`, any real error line, or no `PASS` line at all, and the script prints each failure with its traceback.

- It is the slowest check. `-Driver <name>` and `-Flavor <flavor>` narrow it while you work.
- `-AddonDir <checkout>` runs this checkout's harness and drivers against another checkout, such as a `git worktree` of `main`. That shows a check fails without the fix it covers.

`bartext-fonts` and `bartext-render` aren't in its list; the [compare scripts](#proving-nothing-changed-on-screen) run them. CI's Harness drivers job runs every driver on every flavor.

### Writing a Driver

Most drivers follow one pattern; copy the nearest one.

1. In `afterInstall`, call `parity.Install(ctx, { spec = 1, holdDeferredSetup = true })`, loading the helper with `desktop.require("drivers.parity")`. Patch any client API the check needs here, before the files load, since files alias some globals as they load.
2. In `afterLoad`, replace `TRB.Functions.News.Init` with a no-op. The News popup needs UI the stubs lack, and its error would stop the deferred setup.
3. In `afterEvents`, fire `parity.releaseEvent` to run the deferred setup, then fire placeholder events until no timer fails. `five-second-rule.lua` shows the loop.
4. Print `PASS <label>` or `FAIL <label>` for each check, run risky steps under `xpcall` and print `DRIVER ERROR` when one throws, and return the failure count.
5. Print at least one `PASS` on every flavor and class `drivers.ps1` runs it for, or that run fails. A driver for a feature only some flavors or classes have also checks that the others don't offer it.
6. Add it to the `$drivers` list in `drivers.ps1` (with `EveryClass`), to that script's header and `-Driver` help, and to the harness README's table.

The workspace's LuaLS settings leave desktop Lua's `os`, `io`, `debug`, `package`, and `require` undefined, so harness code reaches them through `local desktop = _G --[[@as table<string, any>]]`.

### parity.lua

`parity.lua` is a helper, not a driver. `parity.Install(ctx, options)` adds the client behavior a driver needs past smoke-loading:

- For a Forever TOC, `WOW_PROJECT_CAMELOT` and `WOW_PROJECT_ID` set to 18, so the flavor gate passes.
- `options.spec` overrides `GetSpecialization` and `C_SpecializationInfo.GetSpecialization`.
- A `getglobal` that makes a frame for a missing template region, and `string.trim`.
- Unknown `Get*` widget members read 0 (`GetMinMaxValues` reads 0 to 1,000,000), and any other unknown member is a cached child frame, as template children like `Swatch1` are.
- WoW's positional `string.format` (`%2$s`), which desktop Lua rejects.
- A checkbox template's `<name>Text` label as the checkbox's child.
- `options.holdDeferredSetup` holds every `C_Timer.After` of 1 second or more until the driver fires `parity.releaseEvent` (`TRB_RELEASE_DEFERRED`). The harness runs timers right after each event, so without the hold the deferred setup would run before `PLAYER_LOGIN`.

`parity.BuildAllSections(TRB)` builds every options nav section's tab strip, which the options panel otherwise builds only when a section is first shown.

### Driver List

"Every class" means once for each class of each flavor; "per flavor" means once per flavor.

| Driver | Runs | Checks |
| - | - | - |
| `arcane-blast` | Every class | The Forever and TBC Mage's Arcane Blast bar: its gate, cast-tracked stacks and timer, aura sync, nodes, bar text, and audio counter; and that every template flavor's Rogue keeps its combo point anchors. |
| `aura-conditions` | Every class | Custom Color Indicators and Buff Alerts that follow a buff by spell ID: on Classic and TBC, `UNIT_AURA` keeps them current and the options add, re-point, and remove them; on Live and Forever, nothing offers or reads them. |
| `bartext-conformance` | Every class | The bar text engine (`RenderBarTextEntry`) renders what the legacy resolver (`GetReturnText`) does for every saved text and a list of edge cases, under seeded draws of values and secrets, and an unforced render skips only when nothing it shows changed. |
| `bartext-display-list` | Per flavor | A bar text pass draws exactly the enabled entries on showing bars: through a bar hiding and showing again, a fading cast bar, a pass with no bar rendering, and every change to the entry list (a disabled, moved, added, or reordered entry, a replaced list, and a reset frame cache). |
| `bartext-fonts` | `font-compare.ps1` | Writes the font each bar text string gets at login to `TRB_FONT_OUT`. |
| `bartext-refresh` | Per flavor | The shared bar text refreshers write what newly shown text needs: a stat, a health piece, and a pet value are formatted only while an entry shows them and at once when one starts to, an idle timer bar's text reads its zero as soon as an entry shows it, and a cast's values are written when they change, for a chained cast, and into replaced lookup tables. |
| `bartext-render` | `render-compare.ps1` | Plays a fixed scenario through the real tick and event handlers and writes every bar text change to `TRB_RENDER_OUT`. |
| `brews` | Every class | The Live Brewmaster's Brews bar: nodes by talent, order, and enable box; charges counted from casts and the plain cooldown flags while the count is secret; bar text; one timer binding per recharge; and Color Indicator targets. |
| `classic-overcap` | Every class | Classic's and TBC's Overcap indicators as rows in the Color Indicator priority list (a save's gradient Overcap moves there), their combat and Stealth rules, and the text's overcap color; the other flavors keep the gradient Overcap. |
| `colors` | Per flavor | Color conversion, color curves (including through `UnitPowerPercent`), class colors, and VertexColor animations against the client's behavior. |
| `combat-conditions` | Per flavor | The In Combat and Out of Combat show and hide conditions on the shared visibility checks every bar outside the cast bars uses. |
| `custom-bars` | Every class | Custom Bars: the sources each specialization offers (cooldowns, charges, durations, stacks, by spell ID, and from the Cooldown Manager), an added bar's registry entry, scope, group, fill, visibility, and bar text anchor, and the options tab's add, edit, and delete. |
| `eclipse` | Every class | The Forever Druid's Eclipse bar: its talent gate, Wrath and Starfire charges and timer, aura sync, nodes, bar text, and audio counter. |
| `elemental-shield` | Every class | The Forever Shaman's Elemental Shield bar: its gate, Lightning Shield and Water Shield casts, orb spends and their lockout, aura sync, the Totems bar's anchor, nodes, bar text, and audio counter. |
| `five-second-rule` | Every class | The Five Second Rule bar: only mana classes on flavors with the rule get it, a cast or channel that costs mana starts the 5 second pause (free, rage, and secret costs don't), Show Below in time and GCD modes, and its events register only while it can show. |
| `indicator-copies` | Every class | Built-in Color Indicator copies and deletions through the settings reconcile, a login's merge, the options' Add Built-in buttons, and every specialization's render. |
| `indicator-modifiers` | Every class | Not Active, Only In Combat, and the Edit menu's Change Source in resolution, the options, and every specialization's render. |
| `inner-fire` | Every class | Priest's Inner Fire: charges and timer (on Forever from casts, `UNIT_COMBAT` hits, and the aura sync; on Classic and TBC from the aura), bar text, Color Indicator, and Forever's `/trb innerfire`. |
| `media-pickup` | Every class | Fonts, textures, and sounds that aren't loaded draw or play the default, are picked up live when they register, and are never written into settings. |
| `mounted-conditions` | Per flavor | The six Mounted conditions in the states the Live probe read and in TBC's, the flying mount read once per mount, and the Steady Flight split: exactly equivalent in every state, once per save, on old imports, and with presets still linked. |
| `options-tabs` | Per flavor | Builds every options tab of every class, then checks the Textures tab, threshold line icon overrides, Threshold Line Behavior, and related Global Options. |
| `parity` | Helper | Client behavior the drivers need; see [parity.lua](#paritylua). |
| `preview-mode` | Every class | Preview Mode: which bars show, Bar Text Area names, drag saves, Edit Mode locks, and what ends it. |
| `range-checks` | Every class | Only the live specialization's range checks stay on through every `SwitchSpec` re-run (loading screen, talent change, and specialization change), and the range cache. |
| `slice-and-dice` | Every class | The Forever, Classic, and TBC Rogue's Slice and Dice: its timer from combo points, talent, and set bonus, bar text, and the Active and Ending Color Indicators. |
| `spell-data` | Every class | Every filled specialization's `spellsById` lists each spell once under each ID and rank, through every `SwitchSpec` re-run. |
| `swing-timers` | Every class | The swing timer bars: on Classic and TBC the combat log and casts drive them, on Forever `PLAYER_SWING` does, and only Forever offers hiding Blizzard's swing timer. |
| `threshold-behavior` | Every class | The threshold line cooldown tracker and Threshold Line Behavior: snapshots, the event filter, GCD rules, charges, the icon swipe, hiding while on cooldown, and hiding with no valid target. |
| `timer-precision` | Per flavor | Timer Precision's decimal places, m:ss, and duration object times formatted the same as plain ones. |
| `totems` | Every class | The Totems bar: slot events, node count, binding each slot once, expiry, the option for Blizzard's totem frame, icons and tooltips, bar text variables and their seeding, the totem visibility conditions, and the enable prompt. |

## Proving Nothing Changed on Screen

`render-compare.ps1` and `font-compare.ps1` check out a ref (`-Ref`, default `main`) to a temporary `git worktree`, then log in once per specialization of every class of every flavor on that ref and on your checkout. Both trees run your checkout's harness and driver, and any difference fails the script. Both log in to a fresh install unless you pass `-Saved <file>`, and `-Flavor` narrows them. On a failure, the outputs stay in the temporary folder the script names.

- `render-compare.ps1` plays the `bartext-render` scenario through the real 20Hz tick, every frame's `OnUpdate`, and the real event handlers: idle, a power change, moving, stopping, a speed change with no movement event, combat, a cast and its GCD, a pet, a totem, a target's cast, and leaving combat. It records each bar text string's text whenever it changes. On top of the save's entries it adds screen entries for speed, the cast bars, the GCD, the pet, a totem, and combat time; `-SaveEntriesOnly` leaves them out, for a change that skips work for variables nothing shows. Use it for a change to when bar text updates, which must never change what it shows. [Bar Text Processing System](Bar-Text-Processing-System) explains the engine it exercises.
- `font-compare.ps1` records the font every bar text string gets at login, with every font name the save uses registered as if its media loaded. `-EdgeCases`, which needs `-Saved`, also logs in with the save rewritten so its fonts have a nil name, an empty name, a name without a file, and all three mixed. Use it for a change to font, media, or bar text font handling.

Neither compares bar fills, colors, End Caps, or positions. Those need a driver of their own or a check in game.

## luals-check.ps1

`luals-check.ps1` copies every tracked Lua file (`git ls-files "*.lua"`) into a temporary folder, writes `build/luals/config.json` there as `.luarc.json` with the WoW annotations added as its library, runs `lua-language-server --check`, and fails on any Error, Warning, or Information diagnostic missing from `build/luals/baseline.json`. Hints are ignored. The config sits inside the checked folder because the `--configpath` switch drops `workspace.library`.

- It finds `lua-language-server` on the PATH or in the newest `sumneko.lua` VS Code extension, and the annotations in the newest `ketho.wow-api` extension. `-LuaLS` and `-WowApi` override both. CI's LuaLS job pins lua-language-server and vscode-wow-api to versions set in `checks.yml`; use the same ones to see what CI sees.
- Only tracked files are copied, so a Lua file you create isn't checked until you `git add` it. Staging is enough.
- The baseline matches on file, code, and message with a count, not on line numbers, so an edit that moves a known warning doesn't fail the check. When a fix clears an entry, the script says so, and `-UpdateBaseline` rewrites the file. The committed baseline is empty, so any diagnostic in the addon's own code fails the check. Add to it only a warning that can't be fixed in code.
- The harness can't see undefined globals, so run this before pushing any Lua change.

### build/luals

`config.json` is the LuaLS configuration CI uses: Lua 5.1 with LuaLS's built-in library definitions turned off, a list of FrameXML globals the annotations lack, `assign-type-mismatch` disabled, weak union checks, and `Libs` ignored, since it is third-party code with its own `---@diagnostic` lines. `.vscode/` and `.luarc.json` aren't tracked, so to see CI's diagnostics in your editor, use the same settings as your workspace's `Lua.*` settings. `baseline.json` is the list of accepted diagnostics.

### build/annotations

`---@meta` files for client API the bundled annotations lack. They are part of the LuaLS workspace, like every tracked Lua file, and no TOC lists them, so the game never loads them.

| File | Holds | Checked against |
| - | - | - |
| `WowApi.lua` | Live API newer than Ketho's annotations (such as `C_Spell.GetSpellCooldownDuration`'s `ignoreGCD` and `GetTotemDuration`) and FrameXML mixin members (Blizzard_Menu dropdowns, Edit Mode magnetism) | The 12.1.5 API docs and Blizzard_Menu |
| `ForeverClient.lua` | Forever-only globals: `WOW_PROJECT_CAMELOT`, `UnitDefenseSkill`, `UnitResistance`, `GetRangedHitModifier`, and `GetArmorPenetration` | The `forever` branch of [Gethe/wow-ui-source](https://github.com/Gethe/wow-ui-source) |
| `ClassicClient.lua` | Classic Era API: `FillLocalizedClassList`, `GetNumTalentTabs`, `GetNumTalents`, `C_CombatLog.GetCurrentEventInfo`, `MirrorTimer_Show`, and `TUTORIAL_TITLE61_ROGUE` | The `classic_era` branch |
| `TBCClient.lua` | `UnitDefense` | The `classic_anniversary` branch |

API the annotations lack goes in the file for the client that has it, after checking that client's generated API docs.

## stage.ps1

`stage.ps1 -Flavor <flavor>` builds what one flavor's release contains under `dist/<Flavor>/TwintopInsanityBar` and zips it as `dist/TwintopInsanityBar-[<flavor>-]<version>-<releaseType>.zip` (no prefix for Live). It copies an include list, `Core`, `Libs`, `Images`, `Sounds`, `StatusBars`, `LICENSE`, `README.md`, and that one flavor's folder, and writes the flavor's TOC at the addon root, saved with a BOM and CRLF. `-Version`, `-ReleaseType`, and `-ReleaseDate` stamp the staged TOC (the date defaults to today when `-Version` is given), and the script refuses a TOC whose `## X-Flavor:` doesn't match. Zip entries use forward slashes, so every extractor rebuilds the folder tree.

CI's release Stage job runs it for every release tag and keeps the zip as a workflow artifact, `staged-<flavor>-<version>-<type>`. The zip the addon sites get comes from the packager, which decides what ships from the `.pkgmeta` ignore lists instead. Keep the two in step: a top-level folder that ships belongs in `stage.ps1`'s include list, and one that doesn't belongs in every `.pkgmeta` file's ignore list.

## The Probe Addon

`build/forever-probe/TRBForeverProbe` is a standalone addon that records what a client exposes, so flavor work rests on the client's answers instead of guesses. Its TOC lists the Forever, Classic, TBC, and Live interface numbers, so it loads on all four, and it doesn't need Twintop's Resource Bar. Copy or junction the folder into the client's AddOns folder; `dev-link.ps1` doesn't link it. Every probe runs under `pcall`, so a missing or throwing API is itself a finding, and a secret value is reported by its type only.

| Command | Does |
| - | - |
| `/trbprobe` | Records the client report: build and project ID, character and specialization, talents (trait tree or talent tabs), power, spell ranks and Druid form IDs, secret values and combat restrictions, the systems the addon touches, character sheet stats, the swing timer API, and which of the addon's globals the client lacks. It saves one entry per character in `TRBForeverProbeResults`. |
| `/trbprobe help` | Lists the commands. |
| `/trbprobe swing` | Toggles a log of swing events (`PLAYER_SWING`, weapon and attack speed changes, auto-repeat, and casts) with `UnitAttackSpeed`. |
| `/trbprobe hits` | Toggles a log that compares charge buffs' counts across a fight with the hits taken. |
| `/trbprobe swings` | Toggles a tally of swings against the target's results. |
| `/trbprobe auras` | Lists which stack auras `C_Secrets` reports as secret. Run it once in combat and once out. |
| `/trbprobe crits` | Toggles a log that pairs each cast with its result on the target. |
| `/trbprobe mana` | Toggles a log of what a mana or resource gain looks like, from `UNIT_COMBAT`, `COMBAT_TEXT_UPDATE`, and casts. |
| `/trbprobe casttime <spell id>` | Logs every cast time and cost the spell reports, in and out of combat. Run it with no ID to stop. |

Each report and each log, when it stops, opens in a window whose text you copy with Ctrl+A and Ctrl+C.

## build/patches

`tickcost-probe.patch` adds the `/trb tickcost` probe, which times the tick by section and the addon's frame scripts in game. [Performance Principles](Performance-Principles#in-game-trb-tickcost) lists its commands and how to read a run. It is a local measurement tool that is never merged, so it is kept as a patch:

- `git apply build/patches/tickcost-probe.patch` adds it, and `git apply -R build/patches/tickcost-probe.patch` takes it out.
- Nothing lints, stages, or ships it. `lint-core.ps1` reads only `Core/` and `Flavors/`, `luals-check.ps1` only tracked `.lua` files, `stage.ps1` copies its include list, and every `.pkgmeta` file ignores `build`.
- CI's Tick cost patch job applies it and syntax-checks the three files it patches. `release.yml` runs `checks.yml` first, so a stale patch also blocks a release.

A Core change that stops it applying refreshes it in the same pull request. The steps are also in the patch's header:

1. Commit the change, then run `git apply -3 build/patches/tickcost-probe.patch` and resolve the conflicts.
2. Run `git diff HEAD --output=build/patches/tickcost-probe.patch -- Core/Init.lua Core/Classes/BarVisibility.lua Core/Functions/CurveMemo.lua`. `HEAD` matters: `git apply -3` stages the files it applied cleanly. Use `--output` rather than a PowerShell redirect, which re-encodes the file.
3. Put the header back above the first `diff --git` line. No header line may start with `diff --git` or `@@`, and no `---` line may be followed by a `+++` line, or `git apply` reads the header as part of the patch.
4. Run `git checkout HEAD -- Core/Init.lua Core/Classes/BarVisibility.lua Core/Functions/CurveMemo.lua` to take the probe out again.

Renaming a function in the probe's `probeSectionTargets` or `probeDetailTargets` list doesn't stop the patch applying, but `/trb tickcost` then fails with an error that names it. Update the list in the same refresh.

## Releasing

### Before Tagging

- Stamp `## Version:` and `## X-ReleaseDate:` in the flavor's TOC: `TwintopInsanityBar.toc` at the root for Live, `Flavors/<Flavor>/TwintopInsanityBar.toc` for the others. The packager rewrites neither, and the release run fails when the tag's version doesn't match the TOC.
- Add the release's section to the top of `Flavors/<Flavor>/News.lua`, and, for Core changes, to `Core/News.lua`, whose titles name each flavor's release (`# Live <version>-release / Forever <version>-release / ... (<date>)`). Run `lint-core.ps1` again after editing Core News.
- Run the checks in [Which Checks for Which Change](#which-checks-for-which-change), including the save replay.
- Optionally, run the release workflow by hand first to build the packager's zip without publishing (see [release.yml](#releaseyml)).

### Tags

| Tag | Builds |
| - | - |
| `12.1.5.14-release`, `12.1.5.14-beta01`, `12.1.5.14-alpha03` | Live |
| `forever-1.60.1.20-release` | Forever |
| `classic-1.15.9.5-release` | Classic |
| `tbc-2.5.6.3-release` | TBC |

The pattern is `[<flavor>-]<version>-<release|betaNN|alphaNN>`, and no prefix means Live. Tags for several flavors can point at the same commit; each run takes its version from its own tag. The packager publishes a tag containing `alpha` or `beta` as a pre-release.

Push each tag on its own, `git push origin <tag>`. GitHub creates no push event for tags when more than three are pushed at once, so no release run starts. The project releases TBC and Classic first, then Forever once their runs pass, then Live once Forever's passes, so the sites list Live newest. GitHub gives Latest to whichever release it created last, so afterward mark the Live release as Latest with `gh release edit <live tag> --latest`.

### checks.yml

[`checks.yml`](https://github.com/Twintop/TwintopInsanityBar/blob/main/.github/workflows/checks.yml) runs on every pull request, on every push to `main`, and as the first job of every release run. Each check is its own job, and none loads the game client.

| Job | Runs |
| - | - |
| Lint Core | `lint-core.ps1` |
| Locale order | `locale-check.ps1`, from the pull request's base branch, or from the commit before a push to `main` |
| Lua syntax | `luac5.1 -p` on every tracked Lua file outside `Libs/` |
| Tick cost patch | `git apply --check` and `git apply` of `build/patches/tickcost-probe.patch`, then `luac5.1 -p` on the three files it patches |
| Smoke load | `smoke.ps1` |
| Harness drivers | `drivers.ps1` |
| LuaLS | `luals-check.ps1`, with pinned versions of lua-language-server and the WoW API annotations |

### release.yml

[`release.yml`](https://github.com/Twintop/TwintopInsanityBar/blob/main/.github/workflows/release.yml) runs on a tag matching `*-release`, `*-beta*`, or `*-alpha*`, in three jobs:

1. Checks: `checks.yml`.
2. Stage: reads the flavor, version, and release type from the tag, and fails unless the version matches the flavor TOC's `## Version:`, naming the flavor whose TOC does carry it. Then it runs `stage.ps1` and keeps the zip as a workflow artifact.
3. Package and publish:
   - Builds `CHANGELOG.md` from the newest `# <version>` section of the flavor's `News.lua`. When `Core/News.lua`'s newest title names this flavor's release, by the manifest's `coreNewsLabel` (Live, Forever, Classic, or TBC), that section goes in as `## Core Changes` with Core's `## General` bullets first, and the flavor's own `### Core Changes` pointer drops. `(#NNN)` links become GitHub issue links, and `(tab:...)` links become plain text.
   - For Forever, Classic, and TBC, copies the flavor's TOC to the repository root, since the packager reads only the root TOC.
   - Runs the [BigWigs packager](https://github.com/BigWigsMods/packager) with the flavor's `.pkgmeta` file and game type (`-g retail`, `forever`, `classic`, or `bcc` for TBC). The packager creates the GitHub release with its zip attached and uploads to each site whose project ID the TOC carries (`X-Curse-Project-ID`, `X-Wago-ID`, or `X-WoWI-ID`) and whose token secret is set.

WoWInterface gets only full releases (the workflow passes its token only for a `release` tag), has no Forever game version (the packager skips it), and isn't in the Classic or TBC TOCs, so only Live full releases can reach it.

A manual run (workflow_dispatch) takes a flavor, an optional version (blank keeps the TOC's), and a release type. It runs the same jobs with the packager's `-d` flag, so there are no uploads and no GitHub release, and attaches the packager's zip to the run as the `packager-<flavor>` artifact.

### The .pkgmeta Files

| File | Flavor | Ignores besides the tooling |
| - | - | - |
| `.pkgmeta` | Live | `Flavors/Forever`, `Flavors/Classic`, and `Flavors/TBC` |
| `.pkgmeta-forever` | Forever | The other three flavor folders, and `Flavors/Forever/TwintopInsanityBar.toc`, whose copy sits at the root |
| `.pkgmeta-classic` | Classic | The other three flavor folders, and `Flavors/Classic/TwintopInsanityBar.toc` |
| `.pkgmeta-tbc` | TBC | The other three flavor folders, and `Flavors/TBC/TwintopInsanityBar.toc` |

Each one packages as `TwintopInsanityBar` with no no-lib build, reads `CHANGELOG.md` as its manual changelog without shipping it, and ignores `build`, `dist`, `docs`, `.github`, the editor files, and the `.pkgmeta` files themselves.

## Which Checks for Which Change

| Change | Run | Notes |
| - | - | - |
| Core (`Core/`) | `lint-core.ps1`, `smoke.ps1`, `drivers.ps1`, and `luals-check.ps1`, on every flavor | Every flavor loads Core. |
| `Core/Init.lua`, `Core/Classes/BarVisibility.lua`, or `Core/Functions/CurveMemo.lua` | `git apply --check build/patches/tickcost-probe.patch` | A change that breaks the patch refreshes it; see [build/patches](#buildpatches). |
| A class or spec (`Flavors/<Flavor>/ClassModules/`) | `smoke.ps1 -Flavor <flavor>`, `drivers.ps1 -Flavor <flavor>`, `luals-check.ps1`, and `lint-core.ps1` | lint-core harvests flavor vocabulary, so a resource type, bar type, or form key you add can collide with Core, and a `resourceType` needs a name in `Resources.lua`. |
| A template (`Flavors/<Forever\|Classic\|TBC>/ClassModules/Templates/`) | `smoke.ps1` and `drivers.ps1` on Forever, Classic, and TBC, and `luals-check.ps1` | Each of those flavors has its own copy of the templates; make the change in every copy that needs it. |
| A TOC, an XML include list, or a manifest | `smoke.ps1` on every flavor, then `drivers.ps1` | Run `dev-link.ps1` again for each linked client after a TOC change. |
| A locale file (`Core/Localization/`) | `locale-check.ps1`, with `-Base <branch below>` on a stacked branch | lint-core skips locale files. Run the check again after every rebase. |
| The bar text engine (`Core/Functions/BarText.lua`) | `drivers.ps1 -Driver bartext-conformance`, `-Driver bartext-display-list`, `-Driver bartext-refresh`, and `-Driver timer-precision` while you work, then every driver, then `render-compare.ps1` | Add `-Saved <file>` to test a real save, `-SaveEntriesOnly` for a change that skips unused variables, and `font-compare.ps1` for a font change. |
| A settings migration (`Flavors/<Flavor>/Migrations.lua`, `Core/Functions/Settings.lua`) | `smoke.ps1`, `drivers.ps1`, and a save replay | Replay a real save on the last release tag and on your branch: `TRB_SAVED`, events ending in `PLAYER_LOGOUT`, and `TRB_DUMP_SAVED`, chained across class IDs with each dump feeding the next login. Diff the final dumps and confirm the only differences are the ones the migration means to make. A Forever replay needs a driver that calls `parity.Install`. Diff `TRB_SNAPSHOT` output when defaults must not change. |
| Options (`Core/Options/`, `ClassModules/Options/`) | `drivers.ps1` and `luals-check.ps1` | `smoke.ps1` never builds a tab; `options-tabs` builds every one. Also run the driver for the section you touched, such as `indicator-copies`, `indicator-modifiers`, `aura-conditions`, or `custom-bars`. |
| A driver (`build/harness/drivers/`) | `drivers.ps1 -Driver <name>` on every flavor, the same with `-AddonDir <worktree of main>` to show it fails without the fix, and `luals-check.ps1` | LuaLS checks `build/` like the addon. |
| A release | Every check above on the release commit, then a dry run | See [Releasing](#releasing). |

## Tips

- `smoke.ps1` and `drivers.ps1` print with `Write-Host`, which a `2>&1` redirect misses. Capture them with `*>&1`, for example `.\build\drivers.ps1 -Driver colors *>&1 | Set-Content out.txt`.
- For one class on one flavor, call `load.lua` directly, for example `lua5.1 build/harness/load.lua . Flavors/TBC/TwintopInsanityBar.toc 4 ADDON_LOADED,PLAYER_LOGIN,PLAYER_ENTERING_WORLD`, with `TRB_DRIVER` set to run a driver.
- The `Unknown globals touched` line at the end of a run lists every global the stubs had to invent. Check it for a name you didn't mean to use.
