# Coding Conventions

The rules the Twintop's Resource Bar (TRB) codebase follows, each with the reason behind it. This page is for contributors sending pull requests. The checks that enforce some of these rules are on [Developer Tooling](Developer-Tooling), the walkthrough for a new bar is [Adding a Bar Type](Adding-a-Bar-Type), and how the pieces fit together is the [Addon Architecture Diagram](Addon-Architecture-Diagram).

Everything written in the repository (comments, locale strings, options text, News, commit messages, and pull request text) uses American English (color, behavior, gray) and the Oxford comma in every list of three or more.

- [Lua](#lua)
- [Core and Flavors](#core-and-flavors)
- [Spells](#spells)
- [Settings and Migrations](#settings-and-migrations)
- [Options UI](#options-ui)
- [Localization](#localization)
- [Comments](#comments)
- [News.lua](#newslua)
- [Pull Requests](#pull-requests)

## Lua

| Rule | Why |
| - | - |
| Call sibling `TRB.Functions.*` and `TRB.Classes.*` functions directly. Never wrap a call in an `if X then` existence check. | Every TOC loads all of them, so the check is always true and would only hide a load-order bug. |
| Silence a LuaLS diagnostic with `---@diagnostic disable-next-line: <code>` on the line above it. Never widen a file-top `---@diagnostic disable` block. | A file-wide disable hides every later problem of that kind in the file. |
| Commit LF line endings and leave each file's endings as they are. A Windows checkout with `core.autocrlf` shows CRLF and converts on commit; `git ls-files --eol` shows both sides. Check after any scripted edit (`sed -i` rewrites endings). | CRLF or mixed endings in the repository turn a small change into a whole-file diff. |
| Never edit, lint, or strip anything under `Libs/`, including its `---@diagnostic disable` lines. | It is third-party code. The CI syntax check and the LuaLS config skip it on purpose. |
| A file that calls `UnitPowerPercent` or `UnitHealthPercent` aliases it at the top: `local UnitPowerPercent = TRB.Functions.CurveMemo.UnitPowerPercent`. Never assign the globals. | Inside the 20 Hz tick the memo reuses a player or pet result until that unit's next event. A global assigned from addon code taints Blizzard's callers. |
| Player health, absorb, and heal prediction events only call `Character:MarkHealthDirty(event)`. Code that reads those values in `snapshotData.attributes` outside the tick or `BarText:RenderNow` calls `Character:FlushHealthValues()` first. | The tick reads each changed piece once, instead of on every event. |
| Code outside a bar's own renderer hides a group or node, or sets a group's alpha, only through `BarGroup:Hide`, `BarGroup:SetAlpha`, or `BarNode:Hide`, or bumps `group.hideVersion` itself. | Self-driven bars (the cast bars, Timer Bars, and Skyriding bars) re-assert their display between ticks only when `hideVersion` has moved. |
| After `BarText:CreateBarTextFrames()`, set `TRB.Data.lookupDirty = true` and refresh the text at once, for example with `BarText:UpdateResourceBarText(settings, true)`. | The rebuild clears the font strings, so the text stays blank until something repaints it. |
| New per-spec code goes inside the function's existing `specId` branch, and follows the file's own `Setup_`, `FillSpellData_`, and `RefreshLookupData_` order. | A second block for the same spec beside an existing branch splits one spec's logic across the file. Copying another class's code doesn't change the structure of the file you are editing. |
| Read a declared value where it is declared (`spells.x.maxStacks`, `barGroup.maxNodes`). Don't mirror it into runtime state such as `TRB.Data.character.maxFoo` behind `or` fallbacks, unless the value changes at runtime (by talent). | A mirrored copy leaves every read site guessing which one is current. Repeating a literal in each declaration site is fine. |
| A slash command rejects an unknown subcommand or argument with an error that names the valid forms. The `/trb` "Valid:" list names only commands a player would use. | A typo that silently runs a default looks like a result. Diagnostic subcommands stay out of the list. |
| A diagnostic subcommand prints a line at its trigger and a one-line summary, never every event. A new feature gets its own subcommand (a spec's goes in its spec descriptor's `slashCommands`) rather than lines added to a broad dump. | Event-by-event output pushes the lines that answer the question out of the chat window. |

For the rules on tick work and event handling, see [Performance Principles](Performance-Principles).

## Core and Flavors

| Rule | Why |
| - | - |
| Nothing under `Core/` names a flavor, class, spec, spell, bar, or resource. A flavor declares what it has (its manifest, `Resources.lua`, `Stats.lua`, spec descriptors, and bar types) and Core reads it generically. The only exceptions are bars Core provides itself, such as the cast bar. | Every flavor loads Core, so one flavor's names or defaults there leak into the others, and a shared bar can need different strings per flavor. |
| Before adding a lookup table, default, or literal to Core, ask whether any flavor could lack it or name it differently. If one could, it belongs in the flavor. | `build/lint-core.ps1` catches class names, class and spec ids, spell ids, and declared flavor vocabulary, but a clean run isn't proof. |
| Core reaches a flavor's saved variables and class tables only through `TRB.Flavor.GetSavedVariables`, `SetSavedVariables`, and `GetClassModule`. | Each flavor has its own saved variables name and class namespace. |
| A change to the class templates under `Flavors/<Flavor>/ClassModules/Templates/` (`Archetypes.lua`, `Runtime.lua`, and `Options.lua`) goes into Forever, Classic, and TBC alike, even when only one flavor's class needs it. A class's own definitions and runtime stay per flavor. | The three templates stay in step, so no flavor misses a fix the others have. |
| A feature only one flavor has keeps its spell definitions in that flavor, as Live's `Flavors/Mainline/Skyriding.lua` does, with the manifest's capability block as the gate. | Core stays free of spell ids, and there is only one version of the feature to define. |

## Spells

| Rule | Why |
| - | - |
| Spell definitions (`SpellBase:New({...})`, `SpellThreshold:New`, and every other spell class constructor) put one property per line, even for a single property. Never a one-line `New({ id = 123 })`. | Matches every existing entry, and a change touches one line. |
| Pass custom values as top-level keys to `SpellBase:New()`, and read them as `spell.attributes.<key>`. Never pass an `attributes = { ... }` table, not even an empty one. | The constructor stores every key it doesn't know in `spell.attributes`. If a key is later promoted to a real field, no definition has to change. |
| Never pass `name` or `icon`. | `SpellBase` reads them from the game, and prints a warning when given either. |
| Durations, bonuses, and other per-spell numbers go on the spell definition (a field or a custom key), never in module-level constants. Define each value once. | A tuning change is then one edit in one place. |
| Runtime code reads spell ids from the spell list (`spells.x.id`, `spells.x.buffId`), never a literal and never a `local FOO_SPELL_ID` constant. `TRB.Flavor.gcdSpellId` is the one exception. If a spell is missing, add it to the spec's `<Class>Classes.lua`. | Ids change between patches and flavors, and the spell list is their one home. |
| Literal ids belong in spell-list data: SpellBase definitions (including extra id attributes such as `buffIds`, `overlayIds`, and `cdmSpellId`), castbar tick tables (`GetCastbarTickProfiles`), and the manifest's `DefaultCastbarTickProfiles`. Repeating an id in a definition's extra attributes is deliberate. | That data is the definition, and those extra ids sometimes change on their own. |
| Track a buff, cooldown, or charges with a `TRB.Classes.Snapshot` registered at `snapshotData.snapshots[spells.x.id]` (Live class modules do this in `FillSpecializationCache`). Read `buff.isActive` in `RefreshLookupData_<Spec>` and `buff:GetRemainingTime(currentTime)` in `UpdateSnapshot_<Spec>`. | The Snapshot already handles aura updates, cooldowns, charges, duration objects, and secret values. Ad-hoc `snapshotData.attributes` flags with expiry timestamps, or a class module's own `C_UnitAuras` and `C_Spell` reads, duplicate it and miss natural expiry. |

## Settings and Migrations

| Rule | Why |
| - | - |
| A spec-only setting goes in that spec's `LoadDefaultSettings`: not in Core's defaults, not created lazily where it is used, and not backfilled by a migration. | On load, `Table:Merge` carries every new key from the defaults into existing saves. |
| `PortForwardSettings` (each flavor's `Migrations.lua`) only transforms settings that already exist in saves. Brand-new settings and bars need no migration. | New keys merge in from the defaults by themselves. |
| Data the addon owns and may retune, such as castbar tick profiles, is resolved from code where it is used and never written into settings. Persist only what the player chooses. | The load merge keeps the saved value of any key that already exists, so a baked-in value freezes at whatever a character first saw. |
| A media setting stores its LibSharedMedia name beside its path and reads through `TRB.Functions.LibSharedMedia:Resolve` (or `ResolveSound`). Never write a resolved or fallback path back into settings. | A pick whose media isn't registered yet keeps its name, draws the default meanwhile, and comes back when the media loads. |
| New `PortForwardSettings` steps go at the end of the function. Never edit an old step. | The steps run in order on every login and are the record of every settings shape that shipped. |
| A migration may change where a setting lives, never what the player sees. A restructure that adds shared templates (such as visibility presets) links only the entries that match one exactly. | An upgrade must look identical to the player. |
| In Live's `PortForwardSettings`, start each new step with a `TwintopInsanityBarSettings ~= nil` check, like the steps above it. | LuaLS reports `need-check-nil` on later steps despite the function's early return. |
| Every value one level under a top-level saved key is a table, including one-shot flags under `manualUpdateChecks` (`{ answered = false }`, never `true`). | An early, frozen Live step indexes each of those values as a spec table, and a boolean there stops the settings from loading. |
| A new bar's default bar text goes in the spec's `<Spec>LoadDefaultBarTextSettings` and in a `PortForwardSettings` seed. The seed skips when `displayText.migrations.<bar>BarTextSeeded` is set; otherwise it adds the text only if no entry already anchors to the bar, then sets the flag. The flag is preset to `true` in the spec's `LoadDefaultSettings`. | `barText` is a list the merge never grows. Without the flag, deleted text comes back on every login; without the anchor scan, a fresh profile gets the text twice. |
| A spec with a Color Indicators tab defines `colors.shared` (`nodeOrder`, `gradientOrder`, and `indicatorColors`) in its defaults. | The Color Indicators panel indexes it without a nil check. |
| `core.displayBar` is the list of bars Global Options can share. A bar left out of it always uses the spec's own visibility. | `BarVisibility:IsEntryGlobal` treats `core.displayBar` as the authoritative list. |

## Options UI

| Rule | Why |
| - | - |
| Advance rows in round multiples of 10 on `yCoord`, with the offsets below. No inline `+14` label nudges. | Each widget type anchors its label differently; fixed offsets keep rows aligned where derived pixel math drifts. |
| Reusable widget helpers go in `OptionsUiPrimitives.lua` (generic) or `OptionsUiColorPickers.lua` (color), never in a feature's options module. | Other panels can find and share them there. |
| A new options surface copies its nearest siblings (Glows, Bar Text, Audio Cues, Custom Thresholds, and the Cast Bars sections) line for line. Tables fill the width through an `OnSizeChanged` hook that resizes one column and calls `SetDisplayCols`; rows delete through a red X last column and a confirm popup; the Add button sits at the top right of the editor's header row; a `Primitives:BuildLabel` sits above each control. | The options look and behave the same everywhere. LibScrollingTable centers itself at fixed column widths without the hook. |
| No tab strip inside a tab. A new settings tab gets an entry in `tabSectionByKey` (`OptionsUiTabs.lua`) naming its nav section, plus a `visibilityTabRank` if it is in Visibility and Behavior. An unlisted key is a bar tab under General. | The options navigation is a tree of sections (Class, then Spec, then Section), which takes the place of nested tabs. |
| When an action does nothing (nothing checked, nothing eligible), explain why in an OK popup shown with `StaticPopup_Show`, not with `print()`. `TwintopResourceBar_VisibilityMessage` in `OptionsUiVisibility.lua` is the example. | The message appears in the options window, where the player is looking. |
| Hide an option only when it can never apply. When the player has turned off something it depends on, keep it visible, gray it out, and say what turned it off with `Primitives:SetDisabledReason(widget, reason)`. | A hidden option can't be found by the player who is about to turn its dependency back on. |
| A checkbox that another checkbox grays out is indented under it at `oUi.xCoord + 20`. | The indent shows the dependency. |
| A color that can be switched off has its checkbox on the swatch's row: `Primitives:BuildCheckboxRow` on the left and `ColorPickers:BuildColorRow` at the same `yCoord`, stored as `colors.<key> = { color = ..., enabled = true }`. The cast bar's Latency, Pushback, and Ticks rows are the reference. Buff- or state-driven recolors get this toggle from the start, on by default. | One pattern across the addon, with the setting stored beside its color. |
| A custom bar's extra color rows go inside its color section through `CustomBarColors:GenerateCustomBarColorOptions`'s `afterNodesCallback`, which places them between the node colors and the border. `GenerateEndOfConfigurationOptions` holds the GCD and time settings for an "ending" color, never the colors themselves. | A bar's colors stay together in one section. |
| A section's Use Global row comes from `GlobalSettings:BuildUseGlobalSectionRow`: on a spec panel, the checkbox (labeled in `ColorPickers:GetUseGlobalSettingsColor()`) with its shortcut link and Copy button; on Global Options, the bulk toggle for every specialization. The flag lives at `core.global[class][spec][settingKey]`, and a new section adds its entry to `globalSettingDefinitions`. | Every section's Use Global row behaves the same, and `RefreshBulkGlobalToggleCheckbox` keeps the bulk toggle in step. |

### Row Offsets

`Layout:GenerateBarIconOptions` in `OptionsUiLayout.lua` is the worked example.

| From | To | Offset |
| - | - | - |
| A checkbox | The next checkbox | `yCoord - 20` |
| A checkbox row | The next dropdown or slider row | `yCoord - 20` |
| A dropdown | A slider beside it | build the slider at `yCoord - 30` |
| A slider | A checkbox beside it | place the checkbox at `yCoord + 10` |
| A dropdown row | The next slider row | `yCoord - 80` |
| The last row | The end of the section | `yCoord - 30` |

## Localization

| Rule | Why |
| - | - |
| Every player-visible string goes through `L`, including fragments such as a " {New}" suffix: localize the whole format string (`"%s {New}"`) instead. | Translators can't reach text written in Lua. |
| Every `L[...]` key is a literal string where it is used: no variables, no concatenation, no table lookups. For a label chosen at runtime, store the resolved string (`label = L["Key"]`) in the table, not the key. | Key searches find strings by their literal key, so a computed key looks unused and gets deleted from every locale file. |
| The exception is data that loads before the locale files (each flavor's `Manifest.lua` and `Stats.lua`), which names strings by key (`nameKey`, `descriptionKey`) for Core to resolve later. Core resolves those keys in three places only: `L[stat.descriptionKey]`, `L[TRB.Flavor.nameKey]`, and `IO.lua`'s `rawget` of `"Flavor" .. id`, which builds only manifest keys. | `L` doesn't exist yet when that data is declared. |
| No fallback after a lookup (`L["Key"] or "Text"`). | `L` never returns nil: a missing key returns the key itself, so the fallback can never show. |
| Don't reshape a localized string into new text with `gsub`, `sub`, `lower`, `upper`, or `match`. Add a key with the exact text. | Translators can only control a form that has its own key. |
| Class names, spec names, and most resource names come from `Localization.lua`, which reads them from the game client. Use those keys instead of adding new strings for them. | The client already has them in every language. |
| New strings go at the end of `enUS.lua`, never mid-file, even beside related strings. | Translators work from the end of the file, and `build/locale-check.ps1` fails otherwise. |
| When a string's English text changes, keep its key, remove its line, add it again at the end of `enUS.lua` with the new text, and delete that key from every other locale file. | The stripped translations fall back to English, which is the signal that they need redoing. An in-place edit leaves stale translations live with no signal. |
| Translators may refine their own locale's strings in place; `build/locale-check.ps1` accepts an edit that keeps its key where it was outside `enUS.lua`. | A better wording of the same English text needs no new translation, so it doesn't move. |
| A new or changed enUS string with a US spelling (color, center, behavior) also gets a British override at the end of `enGB.lua`. | enGB carries the British spellings, and code contributors maintain it, not translators. |

How translators use these files is on [Translating](Translating).

## Comments

| Rule | Why |
| - | - |
| A comment is one terse line stating the non-obvious why, never a paragraph walking through mechanism, examples, and edge cases. | The code already says what it does; the comment is for what it can't say. |
| A LuaDoc block has one or two lines of prose above its `---@param` and `---@return` tags. Functions carry those tags. | LuaLS reads the tags; the prose is for people. |
| Many existing comments are long. Don't match them. | The one-line rule applies to every new comment, whatever surrounds it. |
| A Core comment may name a class or spec as an example of how a mechanism is used ("Druid forms"). Where it would name a flavor or expansion, it describes the capability behind it instead. | Core is shared by every flavor. |

## News.lua

Each flavor ships a changelog in `Flavors/<Mainline|Forever|Classic|TBC>/News.lua`, and `Core/News.lua` holds the changes every flavor shares. The News window shows the running flavor's file and the Core sections that name it.

| Rule | Why |
| - | - |
| A change goes in the News file of the players who see it, wherever its code lives. A fix in Core code that changes behavior on one flavor goes in that flavor's `News.lua`, without the flavor's name in the bullet. | Each flavor's players read their own changelog. |
| Before writing, read the newest comparable entry in the same file and match its shape. For a new bar, the exemplars are the Enrage bar and Coagulating Blood bar entries in `Flavors/Mainline/News.lua`. | A draft with more bullets than its exemplar is wrong. |
| A new bar takes at most three bullets: "Add a new X bar, tracking Y", with its bar text variables, `#icon`, and default visibility in that same bullet; then optionally what the fill and scale mean and which talents change them; then optionally which target lists it joins and which standard options it doesn't offer. | Each extra fact is part of one of those three, not a bullet of its own. |
| Terse. No bold. Feature and option names in plain text, bar text variables in backticks. | It reads as a list of facts. |
| State what changed. Leave out why, how it works, event names, internal rationale, comparisons to another spec, and every "so that" or "now that" clause. | Readers want the change. A bullet that needs a second sentence is usually two facts or one too many. |
| Never describe rendering or update mechanics: anchoring, fill edges, per-frame or per-tick work, interpolation, timers, caches, or events. "Threshold lines slide along the bar as each application expires" is a News entry; why they slide is a code comment. | The player gets the behavior as a fact. |
| Start a bullet with its issue or pull request link: `[#123](#123)`. Under each heading, bullets go in ascending number order, and bullets with no number come last. | Clicking the number in the News window offers its GitHub issue page, and number order makes a release easy to scan. |
| Document every removal, including internal ones, in plain words. Never name removed functions, fields, or prefixes. | A removal bullet describes what a player loses (a tab, an option, a command); Lua names mean nothing to them. |
| Localization changes get a bullet only in a translation pull request. Strings a feature moves, rewords, or strips get none. | The translation is the change a player sees. |
| Feature bullets go under a topic heading named for the feature: `## <Topic>` in `Core/News.lua`, and `## General` then `### <Topic>` in a flavor's file. Class bullets go under `## <Class>` and `### <Spec>`, with class-level bullets before the spec headings. One-off changes stay under `## General`. | Readers find a feature's changes in one place. |
| Order `##` and `###` headings with General first, then alphabetically. Specs under a class follow their `specId` order instead (Evoker: Devastation, Preservation, Augmentation). | Specs read in the game's own specialization order. |
| A flavor section holds `## General` and `### Core Changes` (a link to the Core tab) only when that release has no changes of its own. The release commit adds those links and sets each section's version and date. | A section with its own entries never gets the Core Changes link. |

## Pull Requests

| Rule | Why |
| - | - |
| Branch from `main` and open the pull request against `main`. A pull request adds its own News bullets, linked to its number once it is open. | The checks run on every pull request, and News is part of the change. |
| A plan delivered in phases gets one pull request per phase, stacked: each phase's branch starts from the previous phase's tip, and its description opens with its place in the stack ("Part 3 of the Custom Bars stack") and the branch to review it against. | Each phase reviews on its own diff. |
| A fix found later goes on the branch of the phase that introduced the feature; the branches above it are then rebased onto it. | The fix belongs with the code it fixes, so each phase stays correct on its own. |
| After any rebase, run `build/locale-check.ps1 -Base <the branch below>` on each stacked branch. | A rebase that applies cleanly can still move appended locale strings into the middle of the file. |
| Run the offline checks before pushing: Lint Core, Locale order, Lua syntax, Smoke load, Harness drivers, and LuaLS. The same jobs run on every pull request; see [Developer Tooling](Developer-Tooling). | They catch load-order, bootstrap, options-construction, and type errors without the game client. |
| Translation-only pull requests follow [Translating](Translating). | They change one locale file and need nothing else. |
