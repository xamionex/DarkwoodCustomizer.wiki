## !Mod Section Explained

Thank you for downloading my mod! Each configuration option is explained in the description above it within the config file.\
If a config doesn't have a comment, it's likely from a previous version.\
You can also check the [GitHub wiki](https://github.com/xamionex/DarkwoodCustomizer/wiki) for further help, particularly for using the custom features (e.g., JSON).

### Configuration Options

#### `Thank you`
- **Description**: A customizable message.
- **Type**: `String`
- **Default Value**: `<3`
- **Example Value**: `no prob!`
- **Explanation**: This is just a fun, editable string with no in-game effect. Feel free to customize it as a thank-you message.

#### `Version`
- **Description**: Displays the current version of the mod.
- **Type**: `String` (Read-only)
- **Default Value**: `1.7.5`
- **Explanation**: This is a static value showing the version of the mod you're using. You cannot modify this value.

#### `Language`
- **Description**: Language used by the mod UI and config display text.
- **Type**: `String` (dropdown)
- **Default Value**: `Detect from game`
- **Accepted Values**: `Detect from game`, `English`, `中文`, `Deutsch`, `Español`, `Suomi`, `Français`, `Magyar`, `Italiano`, `Polski`, `Português (Brasil)`, `Русский`, `Türkçe`
- **Explanation**: `Detect from game` follows the game language setting. Pick any other value to force the mod interface and config descriptions into that language without changing the game language. Changes made in F2 apply immediately. See the Localization page for details and translation files.

#### `Enable Debug Logs`
- **Description**: Toggles logging of debug messages (such as player information).
- **Type**: `Boolean`
- **Default Value**: `true`
- **Explanation**: When enabled, debug information is logged, particularly when the game or mod settings are changed or loaded.

#### `Enable Json Reload Messages`
- **Description**: Logs debug messages when a JSON file is reloaded.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Explanation**: If you're working with custom JSON configurations and want to see logs when they are reloaded, enable this.

#### `Enable Debug Logs for Items`
- **Description**: Logs every item loaded by the game.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Explanation**: When enabled, the game logs every item it loads. These logs are stored in `ItemLog.log`, and any changes the mod makes to items are also logged in the BepInEx log.

#### `Enable Debug Logs for Characters`
- **Description**: Logs every character loaded by the game (e.g., run/walk speeds).
- **Type**: `Boolean`
- **Default Value**: `false`
- **Explanation**: This logs detailed character data, like Run Speed (RS) and Walk Speed (WS). For more information, check the extended documentation in the Characters config.

#### `Enable Debug Logs for Workbench`
- **Description**: Logs whenever a custom recipe is added to the workbench.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Explanation**: Enabling this option will log each time a custom recipe is registered to the workbench for easier debugging of custom recipe additions.
