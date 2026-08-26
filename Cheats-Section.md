## Cheats

This section of the mod provides cheat options. You can make changes without needing to restart the game.

#### `Enable Section`
- **Description**: Enables or disables the cheats section of the mod.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to activate the cheat functionality below. If disabled, all options in this section will be ignored.

#### `Give Item with Name`
- **Description**: Specifies the item ID to be given when the cheat is triggered.
- **Type**: `String`
- **Default Value**: `""` (empty)
- **Example Value**: `"wood"` or `"nail"`
- **Explanation**: Enter the internal item ID you want to spawn when using the give item cheat.

#### `Give Item Amount`
- **Description**: Determines how many of the specified item will be given.
- **Type**: `Integer`
- **Default Value**: `1`
- **Example Value**: `5`
- **Explanation**: Adjust this number to spawn multiple copies of the chosen item.

#### `Give Item Button`
- **Description**: Keyboard shortcut used to trigger the give item cheat.
- **Type**: `KeyboardShortcut`
- **Default Value**: `Ctrl + G`
- **Example Value**: `Ctrl + G` or `Alt + I`
- **Explanation**: Press this key combination in-game to spawn the specified item with the defined amount.

#### `Spawn Character with Name`
- **Description**: Specifies the character (enemy) ID to be spawned when the cheat is triggered.
- **Type**: `String`
- **Default Value**: `""` (empty)
- **Example Value**: `"Dog"` or `"ChomperRed"`
- **Explanation**: Enter the internal character ID you want to spawn around the player when using the spawn character cheat. Any prefab under `Prefabs/Characters` works, for example `Banshee`, `HumanSpider`, `Swamper1`, `Redneck02` or `FakeChars/NightWorms_01`.

#### `Spawn Character`
- **Description**: Toggle that spawns the character specified above around the player.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to spawn the character specified above. The character appears around the player at a distance and will behave like a normally spawned enemy. The toggle resets back to `false` after the spawn attempt, and the result is logged to the BepInEx log.