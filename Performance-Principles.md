# Performance Principles

Twintop's Resource Bar redraws its bars 20 times a second and listens to some of the busiest events in the game, so its hot paths follow a small set of rules. This page gives the measured costs the rules rest on, the rules and where the code follows them, how to measure a change, and the general lessons of the 2026-11 performance audit. It is for addon authors and contributors. The full list of caches, memos, and write records is on [Caching Systems](Caching-Systems); this page explains why they exist.

## Hot Paths

| Path | Runs | Where |
| - | - | - |
| The tick | 20 times a second (every 0.05 s) | `TRB.Frames.timerFrame:onUpdate` in [`Core/Init.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Init.lua) |
| Self-driven bar updaters | Every frame while a bar needs one | `Castbar.lua`, `TargetCastbar.lua`, `OtherBars.lua`, and `Skyriding.lua` in `Core/Functions/` |
| Busy events | Many per second in combat | `UNIT_POWER_FREQUENT`, `UNIT_POWER_UPDATE`, `UNIT_HEALTH` and the absorb and heal prediction events, `UNIT_AURA`, and the spell cast events |

One tick does this, in order:

1. Turns the curve memo on and stamps one `GetTime()` for the tick's spell reads (`SpellBase.SetTickTime`).
2. Reads the health pieces that events marked (`Character:FlushHealthValues`).
3. Checks Buff Alerts (`AudioCues:UpdateBuffCues`) and renders Custom Bars (`CustomBars:Render`).
4. Runs the spec's update through `Class:TriggerResourceBarUpdates`: the visibility pass (only when something changed), snapshots, threshold lines, fills, Color Indicators, the health bar, and bar text.
5. Turns the curve memo off.

## Measured Costs

### Per Call, In Game

Measured with `/trb tickcost calibrate` on a Live client (interface 120105) on 2026-10-17. Each operation ran 20,000 times, timed with `debugprofilestop()`, minus an empty loop. Text and texture writes went to a shown frame at zero alpha, so they cost what a visible bar's would.

| Operation | ns per call |
| - | - |
| Lua function call | 28 |
| Table read | 8 |
| `GetTime` | 70 |
| `issecretvalue` | 84 |
| `pcall` | 98 |
| `GetFrameLevel` (a widget read) | 121 |
| `SetFrameLevel`, same level | 123 |
| `SetText`, same text | 127 |
| `GetWidth` (a widget read) | 130 |
| `string.format` | 137 |
| `SetVertexColor` | 160 |
| `SetText`, changing text | 198 |
| `SetColorTexture` | 201 |
| `UnitPower` | 267 |
| `UnitPowerPercent` with a color curve | 7,215 |

A second run on 2026-11-18, in combat in a raid, priced the calls bar text is made of:

| Operation | ns per call |
| - | - |
| `pairs` or `ipairs`, per step | About 60 |
| `issecretvalue` | 69 |
| `GetGlidingInfo` | 141 |
| `UnitSpellHaste` | 172 |
| `GetUnitSpeed` | 200 |
| `tostring` | 203 |
| `UnitGetTotalAbsorbs` | 208 |
| `UnitHealth` | 223 |
| `Number:RoundTo`, two decimal places | 1,207 |
| `String:ConvertToShortNumberNotation` | 1,964 |
| `UnitPowerPercent` with a color curve | 2,830 |
| `C_Spell.IsSpellUsable` | 3,219 |
| `UnitHealthPercent` with a color curve | 3,479 |
| `String:ConvertToAbbreviatedNumber` (`AbbreviateNumbers`) | 3,672 |

The plain Lua and widget costs matched the October run. Four things stand apart: abbreviating a number, a curve read, `IsSpellUsable`, and the addon's own number formatters. Everything else is under 250 ns. So the first question about any value on a hot path is whether it is abbreviated, curved, or usability-checked, and whether anything shows the result.

The offline harness (desktop Lua 5.1) runs plain Lua about 4 times faster: a Lua call costs 7 ns there and a table read 2 ns. Harness section times multiplied by about 4 roughly matched the same sections in game. Harness widgets and most APIs are stubs that cost almost nothing, so the in-game tick also pays real API and widget costs the harness doesn't show.

### Per Tick

| Measurement | Result |
| - | - |
| In-game tick, Shadow Priest (`/trb tickcost`, 2026-10) | About 0.55 to 0.6 ms |
| Harness tick, Shadow Priest, a real profile with 41 enabled bar text entries, in combat (2026-11-05) | 68 µs |
| Of which bar text (`BarText:UpdateResourceBarText`) | 32 µs (47%) |
| Of which the rest of the spec's update | About 32 µs |
| Of which the lookup refresh (`RefreshLookupDataBase`, `RefreshLookupData_Shadow`) | 4.2 µs and 1.8 µs |
| Harness tick, Shadow Priest, default settings | 56 µs in combat (29 µs of it bar text); 19 µs out of combat |
| Work per harness tick | About 123,000 VM instructions and 1,040 function calls, with 52 `issecretvalue`, 7 `pcall`, and 1 `string.format` |
| Garbage per harness tick | 0 KB steady; 0.18 KB when the resource changes every tick (the newly formatted strings) |
| Under 1 µs each in the harness | `Bar:HideResourceBar` with no visibility change, `FlushHealthValues`, `UpdateBuffCues`, the curve memo, `HasActiveTimers`, and `UpdateCustomThresholdLines` |

| In-game tick in a raid, Shadow Priest (`/trb tickcost 130`, 2026-11-18, before the display list) | 0.751 ms, with a bar text pass on every tick: text render 0.182 ms, lookup base 0.054 ms, lookup spec 0.043 ms, and `SetText` 0.008 ms (5.3 calls a tick) |
| The same, a later pull with the display list | 0.701 ms: text render 0.137 ms, lookup base 0.053 ms, lookup spec 0.041 ms, and `SetText` 0.008 ms (5.5 calls a tick); every other section within 0.003 ms |
| The same, a later pull with stats, cast bar values, and timer bars refreshed only when shown | 0.699 ms: lookup base 0.048 ms (p95 0.094 ms, from 0.115 ms); text render and every other section unchanged |
| The health read in that raid (`health read`, before health was abbreviated only when shown) | 0.025 ms a tick, p95 0.077 ms: five abbreviations and two curve reads on every health event |
| What the tick's unattributed remainder held (`/trb tickcost detail`, same raid) | The class module's own update 0.087 ms (probe overhead included), `SpellBase:IsUsable` 0.033 ms for 7 calls, `GetPrimaryResourceCost` 0.016 ms for 4 calls, buff resets 0.008 ms, and 0.024 ms left |
| Harness bar text pass, Shadow Priest, the same profile (2026-11-18) | 6,213 VM instructions with nothing changing and 7,351 in active combat before the display list; 4,399 and 5,447 after |

| A stat event's re-read in a raid (2026-11-18, before stats were formatted only when shown) | About 60 µs for the nine secondary stats, on about 1 tick in 10; most of it formatting |
| Cost per VM instruction in game, from sections with a known instruction count (2026-11-18) | About 20 ns for this code: `Class:HasActiveTimers` for Shadow is 144 instructions and measured about 2.5 µs |

These are dated measurements. Re-measure before quoting them for current code.

## What Dominates a Tick

- Lua work. An in-game tick makes about 100 API calls at 0.1 to 0.3 µs each, a small share of the whole. The rest is Lua running in WoW's VM, about 4 times slower than desktop Lua. A change saves time by removing Lua work or calls; swapping one call for another of the same price saves nothing.
- Curve evaluations. At 7.2 µs, `UnitPowerPercent` or `UnitHealthPercent` with a curve is the one expensive call. See [Avoid repeat curve evaluations](#avoid-repeat-curve-evaluations).
- Bar text, about half the tick. Work for text nobody can see adds up: in the audit's profile, 34 of the 41 enabled entries were anchored to hidden bars, and resolving their anchors every tick cost about half the bar text time. A fresh install has the same shape: about 33 of its 39 enabled entries are on bars that start hidden. Bar text groups the enabled entries by anchor once (the display list), resolves each anchor's state once per pass, and never touches the entries on a hidden anchor.
- The spec's update makes up most of the rest: snapshots, threshold lines, fills, and Color Indicators.

Two things that look per tick are not:

- The visibility pass. `Bar:HideResourceBar` calls the class module's `HideResourceBar`, which returns at once unless `BarVisibility:NeedsFullPass` sees a marked change, a fade in progress, or a curve change it can't replay. A full `ProcessBars` pass runs per visibility event, not per tick. Edit Mode is the exception: it runs one every tick.
- The bar text refresh. With nothing marked and no timer running, `UpdateResourceBarText` returns before refreshing anything. A gate that keys on a setting rather than live state defeats this: one `$movementSpeed` entry kept the idle harness tick at 73 µs instead of 23 to 29 µs, which is why the speed gate also asks whether the player is moving (`Character:IsSpeedSettled`).

## The Rules

### Derive state in the event that changes it

Compute a derived value once, in the handler for the event that changes its inputs, store it, and read the stored field everywhere else. A lazy cache that the event clears and the next read rebuilds still puts the rebuild on a hot path. Return early in the handler when the event can't matter.

- [`Core/Functions/Item.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/Item.lua): `RefreshSetPieceCounts` recounts every registered set on `PLAYER_EQUIPMENT_CHANGED`, ignoring slots that can't hold a set piece. `HasSetBonus` and `GetEquippedSetPieceCount` are table reads.
- `TRB.Data.character.isStealthed` is set on `UPDATE_STEALTH`. Nothing calls `IsStealthed()` in a tick.
- Threshold line cooldowns are read only in the cooldown events that can change them ([`Core/Functions/ThresholdCooldowns.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/ThresholdCooldowns.lua)); ticks read the snapshot fields. No event marks a cooldown's natural end, so an invisible Cooldown widget per cooldown reports it.
- Before calling an API, check whether Core already keeps the value. The primary and secondary powers (combo points, for example) are in `snapshotData.attributes` (`resource`, `resource2`), refreshed on the power events. Other powers come from `Character:GetAdditionalPowerValues(token)`.

### Mark dirty in the event and read once in the tick

A value that only reaches the screen at the tick doesn't need reading in every event. The event marks it, and the tick reads it once, so a burst of events between two ticks costs one read.

- Player health. `UNIT_HEALTH`, `UNIT_MAXHEALTH`, and the absorb, heal prediction, and heal absorb events only call `Character:MarkHealthDirty(event)`. Health and max health mark every piece; the others mark their own. `Character:FlushHealthValues()` reads and formats each marked piece once, at the start of the tick and in `BarText:RenderNow`. Code that reads the health, absorb, incoming heal, or heal absorb values in `snapshotData.attributes`, or their `formatted` strings, anywhere else must call `FlushHealthValues()` first. `Character:UpdateHealthValues()` is the full read, for loads, spec swaps, and settings changes.
- Other powers. A power event for a token in `TRB.Data.additionalPowerTokens` marks its `formatted.additionalPower` entry dirty; `GetAdditionalPowerValues` reads it again on the next pull.
- Bar text. Events set `TRB.Data.lookupDirty` (or call `BarText:MarkLookupDirty()`). `UpdateResourceBarText` refreshes only when it is set, a class timer runs, a self-driven bar's variable is live, or, in combat, a shown `$inCombatTime` moves (once a second unless a condition compares it).
- Visibility. Events call `BarVisibility:MarkDirty()`, and the tick's visibility pass runs only when the token moved. A power or health change on a bar with a threshold curve calls `MarkCurveDirty()` instead, and the tick re-applies the recorded curve alphas (`ReplayCurves`) rather than running a full pass, unless something else changed too.

The primary resource is the exception: `Character:UpdateResourceValues()` reads it in its power event.

### Throttle display work

Nothing a player sees needs updating faster than the screen shows it, and most of it no faster than 20 times a second.

- Bar text strings reach the screen only at the tick, so several events between ticks cost one compute.
- Self-driven bars resolve their settings and show conditions on their own 20 Hz throttle and reuse the result on the frames between. Between throttle ticks, a running bar costs only its fill.
- A fill bound to a duration object (`Bar:SetBarNodeTimerDuration`, through `StatusBar:SetTimerDuration`) animates natively, with no Lua per frame.
- Throttle only where the delay can't be seen. When the time of the next change is known, check for it each frame instead: a single-color empowered cast changes its stage color at `GetNextEmpowerStageTime`, because a 20 Hz throttle would show it up to 50 ms late.

### Skip widget writes that change nothing

A widget read costs about what a write does (`GetFrameLevel` 121 ns, `SetFrameLevel` 123 ns), so reading a widget to decide whether to write it saves nothing. Skip with a Lua-side record of the plain inputs last written instead.

- `Bar:SetBarNodeValue` returns early when the same plain value and maximum arrive and the node's `valueEpoch` hasn't moved, and it takes the range from `node.rangeMax` rather than `GetMinMaxValues`.
- The color setters compare against `TRB.Data.cache.colors`, and threshold lines keep records on their frames (`trbShown`, `trbCurveLevel`).
- A secret input stores no record, so it always writes. A secret can't be compared; see [Secret Values](Secret-Values).
- A record holds only while every write goes through its helper. Code that writes the widget another way must move the matching counter; see [Skip work with version counters](#skip-work-with-version-counters).

Keep expectations modest: a skipped write saves the call and the Lua inside the setter. Measured on their own, write skips barely move the tick; the larger savings are in not doing the work that leads up to the write.

### Avoid repeat curve evaluations

[`Core/Functions/CurveMemo.lua`](https://github.com/Twintop/TwintopInsanityBar/blob/main/Core/Functions/CurveMemo.lua) keeps `UnitPowerPercent` and `UnitHealthPercent` results for the player and pet, by power type, unmodified flag, and curve. A result is reused until that unit's next power, max power, display power, health, max health, heal prediction, absorb, or heal absorb event; `UNIT_PET`, vehicle changes, `PLAYER_ENTERING_WORLD`, and a spec change clear everything. A power event drops only its own power type.

- The memo answers only inside the tick (`CurveMemo:SetActive(true)` and `(false)` around it). Outside the tick, and for other units, calls go straight to the API, so event handlers always read live values. Any event the memo listens to also turns it off, which covers a tick that errored before turning it off.
- To use it, alias the functions at the top of the file: `local UnitPowerPercent = TRB.Functions.CurveMemo.UnitPowerPercent` (and the same for `UnitHealthPercent`). Call sites stay unchanged. Never assign the globals instead: a global replaced by addon code taints Blizzard's callers.
- A file that evaluates curves without the alias still works, but pays a full evaluation on every call.

Build the curve objects themselves once per settings change; [Caching Systems](Caching-Systems#15-color-curves) lists those caches.

### Don't replay events

Redrawing a bar on a power or health event, between ticks, makes it respond sooner but costs more, because the tick still does every write. Replaying each tick's value writes on `UNIT_POWER` and `UNIT_HEALTH` events was measured on 2026-10-17 on a Brewmaster at a training dummy: about 20 power and 11 health events a second led to about 11.5 and 3.4 replays a second at about 0.064 and 0.053 ms each, about 0.9 ms a second. That is about 7.5% on top of a 12 ms-a-second tick, with no tick work saved.

The target is responsiveness no worse than the 20 Hz tick. A change that responds faster has to remove at least as much tick work as it adds. Gains come from doing less per tick.

The visibility curve replay above is not this pattern: it runs in the tick and replaces a full visibility pass, so it removes work.

### Skip work with version counters

A value that can be secret can't be compared, so the code counts reads and writes and compares the count. [Caching Systems](Caching-Systems#4-version-counters-and-write-records) lists every counter. Two show the pattern:

- `Character.healthValuesVersion` moves on every health read. `Bar:UpdateHealthBar` redraws the fill only when that version, the node's `valueEpoch`, or its `fillWrites` moved since its last draw.
- `BarGroup.hideVersion` moves on every write that can hide a group or node or change its alpha: `BarGroup:Hide`, `BarGroup:SetAlpha`, `BarNode:Hide`, and the visibility pass's direct container alpha writes. A self-driven bar re-shows itself between ticks only when `hideVersion` differs from the `healedHideVersion` it stored at its last full assert. Code that hides a group or node, or sets a container's alpha, from outside that bar's own renderer must go through those methods or bump `group.hideVersion` itself. Otherwise the bar's renderer sees nothing to heal, and the bar can stay hidden while it should show.

### Let self-driven bars run their own OnUpdate

The cast bars (player, pet, target, and focus), the Other Bars (GCD and mirror timers everywhere; swing timers and Five Second Rule on Forever, Classic, and TBC), and the Skyriding bars (Live) are registered with `isSelfDriven = true`. Their fills move every frame, and running the whole tick every frame would cost far more than their own updaters do. So each family has its own updater frame and shows and hides itself from live state, outside the visibility pass.

- Between its 20 Hz throttle ticks, an updater does only the per-frame work: the fill and, when `hideVersion` moved, a cheap re-show.
- An updater frame hides itself when no bar needs it, and a hidden frame's OnUpdate doesn't run, so with nothing to draw the updaters cost nothing per frame.
- Bar text keeps refreshing for these bars only while one of them is live and some enabled entry uses a self-driven bar variable, then runs one final pass when it ends. A cast bar that comes on screen between ticks calls `BarText:RenderNow` instead of waiting for the next tick.

A self-driven bar bypasses the visibility pass, so it has to join several lists by hand; see [Adding a Bar Type](Adding-a-Bar-Type).

### Keep a running timer counted in HasActiveTimers

With nothing marked dirty, `UpdateResourceBarText` skips the lookup refresh, in combat as well as out of it. A countdown variable changes with time and no event, so the class module's `Class:HasActiveTimers()` must return true while it runs, or the variable freezes.

- Add each `$...Time` variable's plain "is up" flag to that class's `HasActiveTimers`, keyed by spec. Never test a secret value there.
- The same goes for any value bar text shows in combat that no event marks: mark `TRB.Data.lookupDirty` when it changes, or count it in `HasActiveTimers` while it changes. Frost Mage's Shatter stacks are secret, so their changes can't mark the lookup dirty; `HasActiveTimers` returns true while Shatter is active and `$shatterStacks` is in use.
- Return true only while the timer runs. A timer that stays counted after it ends forces a bar text pass every tick for nothing. The tick on which `HasActiveTimers` turns false gets one final pass, which writes out the ended values.
- A spec whose bar text reads something on the tick that no event marks can return false from `Class:HasEventDrivenCombatText()`, which keeps its bar text refreshing every tick in combat.

## Measuring a Change

### In Game: /trb tickcost

`/trb tickcost` is a development probe, not part of the shipped addon. It lives in [`build/patches/tickcost-probe.patch`](https://github.com/Twintop/TwintopInsanityBar/blob/main/build/patches/tickcost-probe.patch). Never merge it.

- Apply it with `git apply build/patches/tickcost-probe.patch`, and take it out with `git apply -R build/patches/tickcost-probe.patch` before you commit.
- CI's Tick cost patch job keeps it applying, so a Core change that stops it applying fails until the patch is refreshed. The change refreshes it: commit the change, run `git apply -3 build/patches/tickcost-probe.patch` and resolve the conflicts, regenerate it with `git diff HEAD --output=build/patches/tickcost-probe.patch -- Core/Init.lua Core/Classes/BarVisibility.lua Core/Functions/CurveMemo.lua`, put its header back, and run `git checkout HEAD --` on those three files. [Developer Tooling](Developer-Tooling#buildpatches) has the details.

| Command | What it does |
| - | - |
| `/trb tickcost` | Measures for 130 seconds |
| `/trb tickcost <seconds>` | Measures for 1 to 600 seconds |
| `/trb tickcost detail [seconds]` | The same run with more sections: the lookup refresh by refresher, timer formatting and buff time reads, the text render's class anchors, validators, and timers gate, and what `other` holds (the class module's own update, spell usability and cost reads, buff resets, cooldown times, and so on) |
| `/trb tickcost stop` | Ends the run in progress and reports it |
| `/trb tickcost calibrate` | Prints the per-call costs above, in ns, for this client, including the number formatters, `AbbreviateNumbers`, `IsSpellUsable`, and the health and speed reads |
| `/trb tickcost powercheck` | A 15-second check of two premises of the curve memo: whether `UnitPower` changes between frames without a power event, and whether `UnitPowerPercent` returns a new color object per call |

A run prints the tick's average, 95th percentile, and maximum, how many ticks were in combat, and curve memo hits and evaluations per tick. It then prints the time per tick of each section (visibility, lookup refresh, bar text, thresholds, indicators, fills, Custom Bars, and others), and the addon's frame scripts per second outside the tick.

- A baseline is `/trb tickcost 130` as a Shadow Priest in a garrison. Compare a change only against runs made the same way. Shorter runs in real content are good for finding hot spots but don't compare with the baseline.
- A detail run wraps about twice as many calls, so its totals don't compare with a plain run's. Use it to see where a section's time goes, then measure the change with plain runs.
- The probe's section and script wrappers add about 1 µs per wrapped call. Compare runs with the same probe features on, or confirm with an independent addon profiler.

### Offline: the Harness

The smoke-load harness (`build/harness/load.lua`) loads the addon under stubs of the WoW API. With a real saved variables file (`TRB_SAVED`) and a timing driver (`TRB_DRIVER`), it can time a tick without the game. No timing driver ships in the repo; the audit's measurement worked like this:

- Load as the class with events `ADDON_LOADED,PLAYER_LOGIN,PLAYER_ENTERING_WORLD`. In the driver, call `parity.Install(ctx, { spec = <index>, holdDeferredSetup = true })`, fire `TRB_RELEASE_DEFERRED`, stub `Bar.IsRenderTransitionActive` to false, set `inCombat` and `combatStartTime`, and call `Character:UpdateResourceValues()`.
- Warm up 50 ticks, then time thousands of calls to `TRB.Frames.timerFrame:onUpdate(0.06)` (over 0.05, so every call is a tick).
- Use a precise clock. The harness's `GetTime` is `os.clock`, which on Windows has about 1 ms resolution. The audit ran the harness from Python through lupa and exposed `time.perf_counter` to Lua.
- For instruction and call counts, sample with `debug.sethook`. For garbage, compare `collectgarbage("count")` with the collector stopped.
- To compare two versions of one function, count every VM instruction inside it with `debug.sethook(hook, "c", 1)`. The count is exact. A sampling count hook aliases on the tick's fixed instruction stream and misattributes, and wall-clock runs vary by about 10%, so interleave the two versions and take medians.
- Time a spec update alone only inside `CurveMemo:SetActive(true)` and `(false)`, as the tick does. Outside it, one call made 1.3 KB of garbage the real tick doesn't make.

Read the results with the harness's gaps in mind: widgets cost nothing, `UnitPower` returns a constant unless the driver varies it, and no cast bar, cooldown, aura, or target is live, so the in-game tick does more. Some iterator steps and `string.match` calls come from the stubs, not the addon. Run-to-run noise is about 10%. Profile Lua hot spots in the harness first, then confirm in game. [Developer Tooling](Developer-Tooling) covers setting up the harness.

### Proving Nothing Visible Changed

A performance change should change when things update, never what they show. `build/render-compare.ps1` plays a fixed scenario through the real tick, frame updates, and event handlers for every spec of every class, on a ref and on your checkout, and fails on any difference in what bar text shows. Pass `-SaveEntriesOnly` for a change that skips work for variables nothing shows. For changes to the bar text engine, `build/harness/drivers/bartext-conformance.lua` checks it renders exactly what the reference resolver does.

## Lessons from the 2026-11 Audit

The audit read every hot path, measured a Shadow Priest tick in the harness, and tried to refute each finding. Of 91 findings, 9 were refuted, and the reasons generalize:

- Price a proposal with the cost table, by the calls and Lua work it removes. Most rejected estimates were off by the whole frequency multiplier, not the per-call cost.
- Check the frequency first. Several findings described per-tick work that runs per event: the visibility pass and the Skyriding and Other Bars wake checks inside it run only when `NeedsFullPass` says so.
- Check that the expensive path runs. A claimed per-tick End Cap sweep on multi-node bars never ran for most of them: bars with plain values return from `SetBarNodeValue` on an unchanged value before the sweep, and secret-valued ones have no End Cap to sweep.
- Look for an existing cache. "The curve memo misses every tick" was wrong: results last across ticks until the value's event.
- Moving work into an event can add work. Events arrive in bursts between ticks, so a curve evaluated in the power event would cost 7.2 µs per event, where the memo pays once per tick at most.
- A redundant-looking poll may be the only source. `UNIT_AURA`'s coalesced `RefreshAllBuffs` re-poll is what keeps never-secret auras, such as Enhancement's Maelstrom Weapon, current in combat; skipping it would freeze their stack bars.
- A cache key must cover every change. A target's cast total changes on pushback (`UNIT_SPELLCAST_DELAYED`, `UNIT_SPELLCAST_CHANNEL_UPDATE`) without a new cast, so caching it per cast would freeze the text.
- Some state has to be polled. The Cooldown Manager viewers appear and disappear with no event (their "only in combat" setting, the master setting), so their shown state is polled, at most once per frame.
- Steady-state garbage is already zero. Treat a proposal that claims to cut it as done; changed values legitimately make new strings.

### Ideas That Don't Pay

| Idea | Why it fails |
| - | - |
| Redraw on events between ticks | The tick still does every write, so it only adds work |
| Read a widget before writing it | The read costs as much as the write |
| Evaluate a curve in its power event | Events burst; the memo already evaluates at most once per tick after a change |
| Drop a hard-coded secret flag so plain values memoize | In combat the values are secret anyway, so each refresh pays an extra `issecretvalue` call per value and saves nothing |
| Skip the in-combat aura re-poll | It is the only path for some never-secret auras |
| Throttle a per-frame change whose time is known | Shows it up to 50 ms late; check for the known time instead |
| Remember a formatted string to skip its `string.format` | In game a C call such as `string.format` costs what 5 to 10 Lua instructions do, so the compare costs about what it saves. Skip the Lua work around the call instead: the cast bar refresher writes its constant values only when one changes, which drops their table writes too |
| A plain-value flag that skips `issecretvalue` on cooldown reads | A missed flag site fails only in game, on a secret comparison, and the harness can't catch it: its `issecretvalue` stub returns false |
