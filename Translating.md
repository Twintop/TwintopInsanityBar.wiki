# Translating

How Twintop's Resource Bar (TRB) loads its translations, how complete each language is, and how to add or correct one and send it in. This page is for translators. Code contributors adding new strings should read the [Localization rules in Coding Conventions](Coding-Conventions#localization) instead.

You don't need to know Lua to translate. Each language is one text file of `key = text` lines.

## How Localization Works

Every string the addon shows lives in the files under [`Core/Localization`](https://github.com/Twintop/TwintopInsanityBar/tree/main/Core/Localization). All four game versions (Live, Forever, Classic, and TBC) load the same files, so one translation covers all of them.

The files load in this order:

| Order | File | Role |
| - | - | - |
| 1 | `Localization.lua` | Creates the string table `L`. Fills in class names, specialization names, and most resource names (Mana, Rage, Energy) from the game client's own text, so those need no translation. |
| 2 | `enUS.lua` | The base: every string in English. Always loads, whatever the client language. |
| 3 | `deDE.lua`, `zhCN.lua`, and the other locale files | Each file only runs when the client's language matches its code, and replaces the English text of the strings it lists. Any string it doesn't list stays English. |
| 4 | `LocalizationPost.lua` | Builds a few strings out of others (the bar text help from `BarTextInstructions1` through `BarTextInstructions8`, and the export messages from `ExportMessageAll` and its siblings) and sets the Discord, GitHub, and Ko-fi links. Translate the parts; the combined strings follow. |

A key that no file defines shows as the key itself (for example `TabOtherBars`). That is a missing English string, not a missing translation: report it as a bug.

### enGB

`enGB.lua` is not a translation. It overrides the enUS strings whose spelling differs in British English (colour, centre, behaviour), and loads only on a client set to `enGB`. Code contributors keep it in step with enUS, so translators can leave it alone.

### Fonts

The default bar text font follows the client's language on Russian (`ruRU`), Korean (`koKR`), Simplified Chinese (`zhCN`), and Traditional Chinese (`zhTW`) clients, so those characters draw without a custom font.

## Languages and Coverage

Counted on 2026-11-18, with PRs #1008 to #1011, against the 3,959 strings in `enUS.lua`.

| File | Language | Strings | Share of enUS |
| - | - | - | - |
| `zhCN.lua` | Simplified Chinese | 3,944 | 99.6% |
| `deDE.lua` | German | 1,304 | 33% |
| `frFR.lua` | French | 185 | 5% |
| `esES.lua` | Spanish (Spain) | 6 | under 1% |
| `esMX.lua` | Spanish (Mexico) | 6 | under 1% |
| `itIT.lua` | Italian | 6 | under 1% |
| `koKR.lua` | Korean | 6 | under 1% |
| `ptBR.lua` | Portuguese (Brazil) | 6 | under 1% |
| `ptPT.lua` | Portuguese (Portugal) | 6 | under 1% |
| `ruRU.lua` | Russian | 6 | under 1% |
| `zhTW.lua` | Traditional Chinese | 6 | under 1% |
| `enCN.lua` | English | 6 | under 1% |
| `enTW.lua` | English | 6 | under 1% |
| `enGB.lua` | English (British spellings) | 527 | not a translation |

The six strings in the smaller files are the addon's name, OK, and the Author, Version, Released, and Supported Specs labels in the options window. Every language already has a file, so starting a language means adding to its existing file.

## Adding or Updating a Translation

### The File Format

Each locale file wraps its strings in one block that runs only for its language:

```lua
local _, TRB = ...
local locale = GetLocale()

if locale == "deDE" then
    local L = TRB.Localization

    L["Cancel"] = "Abbrechen"
    L["Close"] = "Schließen"
    -- New strings go here, after the last existing one
end
```

Each line is `L["Key"] = "Text"`. Inside the text, write a double quote as `\"` and a line break as `\n`. Every line stays inside the block, before its closing `end`.

### Rules

| Rule | Why |
| - | - |
| Add a string that needs a new translation at the end of the file, just before the closing `end`. | The Locale order check on pull requests fails when a new line is added anywhere else. |
| To refine or correct an existing translation, edit its line in place. | The check accepts a line whose key stays where it was. |
| Copy each key exactly from `enUS.lua`. Never translate, rename, or invent a key. | The addon looks strings up by key. A key enUS doesn't have is never shown. |
| Keep every format specifier: `%s` (text) and `%d` (a number), the same number of each, in the same order. | The addon fills them in order. A missing one drops a value, and an extra one causes a Lua error. |
| To change the order of the values, number them, as the English `CustomBarRangeEnabledTooltip` does: `%2$s` and `%1$d`. | A numbered specifier takes its value by position. |
| Keep color codes whole: `\|cFFRRGGBB` starts a color, `\|r` ends it, and `\|n` is a line break. Translate only the text between them. | Broken codes color the rest of the line or show as raw text. |
| Keep bar text syntax as it is: `$variable` names, `#icon` names such as `#spell_2691_`, and the `{...}[...]` blocks in the bar text help. | Bar text only recognizes those names in English. |

### When an English String Changes

When a contributor changes the English text of an existing string, they keep its key, move its line to the end of `enUS.lua` with the new text, and delete that key from every other locale file. Your old translation disappears, and the string shows in English until someone translates it again.

So new work always collects at the end of `enUS.lua`: both brand-new strings and changed ones.

## Finding Untranslated Strings

No tool in the repository lists untranslated strings. `build/locale-check.ps1` (the Locale order check) only checks where lines were added.

To see what changed since your language was last updated, diff enUS from the last commit that touched your file:

```
git log -1 --format=%h -- Core/Localization/deDE.lua
git diff <that commit> main -- Core/Localization/enUS.lua
```

The lines added at the end of enUS are the new and changed strings.

To list every enUS key your file lacks, in enUS order, run this PowerShell from the repository root, with your file's name:

```powershell
$pattern = '^\s*L\["([^"]+)"\]\s*='
$keys = { param($file) Select-String -Path $file -Pattern $pattern | ForEach-Object { $_.Matches[0].Groups[1].Value } }
$have = [System.Collections.Generic.HashSet[string]]::new([string[]](& $keys "Core/Localization/deDE.lua"))
& $keys "Core/Localization/enUS.lua" | Where-Object { -not $have.Contains($_) }
```

A few English strings need no translation, such as `"%s - %s"`, and can stay missing.

## Testing in Game

1. Set the game's text language to your language in the Battle.net app's game settings, then start the game.
2. Copy your locale file over the installed one in the game's `Interface/AddOns/TwintopInsanityBar/Core/Localization/` folder. An addon update replaces that folder, so keep your work in your fork as well. To run a Git checkout directly instead, see [Developer Tooling](Developer-Tooling).
3. Type `/reload` after each change, and `/trb` to open the options. The options list every class, so you can check another class's strings without playing it.
4. Strings for features only one game version has (Forever's Eclipse bar, for example) only show on that version's client.

To see Lua errors, turn them on with `/console scriptErrors 1`. A syntax error, such as a missing quote, stops your whole file from loading, so the game shows everything in English.

Check that longer text still fits its label, and read the tooltips.

## Submitting a Translation

Send translations as a GitHub pull request:

1. Fork [Twintop/TwintopInsanityBar](https://github.com/Twintop/TwintopInsanityBar) and create a branch from `main`.
2. Edit only your locale file. The addon's name in the game's AddOns list comes from the `## Title-<locale>` line in each of the four TOC files: `TwintopInsanityBar.toc` and `Flavors/<Forever|Classic|TBC>/TwintopInsanityBar.toc`. If you change it, change all four.
3. Open the pull request against `main`. Recent translation pull requests change one file, with a title such as "Add zhCN localization for custom and timer bars" and a one-line description.

Every pull request runs the checks in [Developer Tooling](Developer-Tooling). For a translation, the two that matter are Lua syntax (a missing quote or `end`) and Locale order (new lines added anywhere but the end).

Don't edit `News.lua`. After merging, the maintainer adds a bullet under Localization in `Core/News.lua` that links your pull request and credits your GitHub name, such as "Updated translations for Simplified Chinese (zhCN)."

If you would like to help with a language, you can also [join the Discord server](https://discord.gg/eThqxM78xm) and let Twintop know.
