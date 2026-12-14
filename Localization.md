## Localization

DarkwoodCustomizer includes translations for every language Darkwood supports.

| Language | Game Code | File |
| --- | --- | --- |
| English | `EN` | `en.json` |
| 中文 | `ZH` | `zh.json` |
| Deutsch | `DE` | `de.json` |
| Español | `ES` | `es.json` |
| Suomi | `FI` | `fi.json` |
| Français | `FR` | `fr.json` |
| Magyar | `HU` | `hu.json` |
| Italiano | `IT` | `it.json` |
| Polski | `PL` | `pl.json` |
| Português (Brasil) | `PT_BR` | `pt_BR.json` |
| Русский | `RU` | `ru.json` |
| Türkçe | `TR` | `tr.json` |

### Selecting a language

By default the mod detects the language from the game setting. You can override this without changing the game language.

**In game (F2):**

1. Press `F2` to open the Custom UI.
2. Open the `!Mod` tab.
3. Click `Language` and pick a value from the list.

The first option, `Detect from game`, follows the game language. Any other option forces the mod interface and config descriptions into that language. Selecting an option applies immediately, no restart or save reload needed.

**Manual configuration:**

Edit `BepInEx/config/amione.DarkwoodCustomizer.cfg` and change the `Language` value in the `[!Mod]` section:

```ini
[!Mod]
Language = Detect from game
```

Accepted values:

`Detect from game`, `English`, `中文`, `Deutsch`, `Español`, `Suomi`, `Français`, `Magyar`, `Italiano`, `Polski`, `Português (Brasil)`, `Русский`, `Türkçe`

If the game is running, external `.cfg` changes are picked up by the config reload. If the game is closed, the change takes effect on the next launch.

The setting affects all mod UI text and the configuration names and descriptions. Config section and key identifiers in the `.cfg` file stay in English, so existing config files remain compatible.

Missing translation keys fall back to English. Unsupported language files also fall back to English. A Chinese font is selected automatically for the mod UI when Chinese is active.

### Localization files

Localization files are loaded from:

```
BepInEx/plugins/DarkwoodCustomizer/localization/
```

This folder is included in the release zip. Each language has one UTF-8 JSON file named after its game language code. Region variants keep their code, for example Portuguese (Brazil) uses `pt_BR.json`. A region variant first looks for an exact file and then falls back to the base language, for example `pt_BR` then `pt`, before falling back to English.

Each file uses the same structure as `en.json`:

- `language`: display name of the language.
- `sections`: config section display names, keyed by the stable section ID.
- `config`: setting display names and descriptions, keyed by section and config key. Each entry has `name` and `description`.
- `strings`: UI text keyed by the English source text.
- `descriptions`: help descriptions for the custom data editors, grouped by `items`, `characters`, `attacks`, `effects`, `recipes`, `randomInventories` and `loot`.

When translating, keep keys and placeholders such as `{0}` and `{1}` unchanged, and keep the same number of line breaks. Text such as file paths, `true`/`false`, config keys and game identifiers should stay in English.

### Adding or editing a translation

To edit an existing language, open its JSON file and replace the values. Do not change the keys.

To add a new language, copy `en.json` to `<code>.json` in the `localization` folder, where `<code>` matches the game's language code, then translate the values. The file is loaded automatically on the next launch. If a JSON file is invalid, the mod logs an error and falls back to English.
