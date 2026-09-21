## Loot Configuration

This section allows you to modify the loot tables for inventories in the game, enabling custom items and replacing base game items, plus respawning of mushrooms and loot.

In the in-game UI the `Enable Section` toggle and the note are shown in the `Custom Loot` window of the custom data editor (F6), above the Save and Reload buttons. The mushroom and loot respawn options are in the `Loot` tab of the F2 menu.

#### `Enable Section`
- **Description**: Activates this section of the mod, allowing for modifications related to loot.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enable this setting to start customizing the loot tables in the game. You can edit the loot in `BepInEx/config/amione.DarkwoodCustomizer/Customs/CustomLoot.json`.

#### `Note`
- **Description**: Launch a save once to generate the configuration file for the loot settings.
- **Type**: `String`
- **Default Value**: `ReadMePlease`
- **Example Value**: `CustomLootNotes`
- **Explanation**: This setting dictates which items will be added to the loot tables of inventories. If you set `replace` to `true`, it will remove the base game items from the loot tables.

### Mushroom Respawn

#### `Enable Mushroom Respawn`
- **Description**: Makes mushrooms respawn after being consumed or harvested.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, a mushroom respawns at its original position after the configured time. The timer is in in-game minutes and persists across saves.

#### `Mushroom Respawn Time`
- **Description**: In-game minutes before a consumed mushroom respawns.
- **Type**: `Single`
- **Default Value**: `1440`
- **Example Value**: `720`
- **Explanation**: `1440` is one full in-game day. Only used when `Mushroom Respawn Per Day` is disabled.

#### `Mushroom Respawn Per Day`
- **Description**: Respawns mushrooms once per day instead of on a timer.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, mushrooms respawn once per day (at the start of the new day). Overrides the `Mushroom Respawn Time` setting.

### Loot Respawn

#### `Enable Loot Respawn`
- **Description**: Makes emptied containers respawn with fresh loot.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, emptied containers (drawers, cabinets, etc.) respawn with fresh loot after the configured time. The timer is in in-game minutes and persists across saves.

#### `Loot Respawn Time`
- **Description**: In-game minutes before an emptied container respawns with fresh loot.
- **Type**: `Single`
- **Default Value**: `1440`
- **Example Value**: `720`
- **Explanation**: `1440` is one full in-game day. Only used when `Loot Respawn Per Day` is disabled.

#### `Loot Respawn Per Day`
- **Description**: Respawns emptied containers once per day instead of on a timer.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, emptied containers respawn once per day (at the start of the new day). Overrides the `Loot Respawn Time` setting.

For details on the CustomLoot.json file format, see the [Custom Loot](https://github.com/xamionex/DarkwoodCustomizer/wiki/Custom-Loot) guide.
