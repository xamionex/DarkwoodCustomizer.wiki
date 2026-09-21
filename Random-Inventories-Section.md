## Random Inventories Configuration

This section allows you to customize the items available in random inventories and those offered by traders in the game.

In the in-game UI the `Enable Section` toggle and the note are shown in the `Custom Random Inventories` window of the custom data editor (F6), above the Save and Reload buttons.

#### `Enable Section`
- **Description**: Activates this section of the mod, allowing for modifications related to random inventories.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enable this setting to start customizing random inventory configurations.

#### `Note`
- **Description**: A note related to the random inventories.
- **Type**: `String`
- **Default Value**: `ReadMePlease`
- **Example Value**: `Important Note`
- **Explanation**: Launch a save once to generate the config. This section dictates the items traders have. New objects will be added when they load; for example, WolfMan won’t be added until the game loads their random inventory. Changes won’t be visible until the next appearance of that type of inventory. It is recommended to start a new save with `0.01` time scaling to generate Night Trader and WolfMan trades.