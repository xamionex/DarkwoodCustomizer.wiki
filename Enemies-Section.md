## Enemies Section

This section of the mod lets you control how creatures spawn and behave. Most options take effect without a save reload; exceptions are noted below.

#### `Disable Night Floor Gore (Requires Save Reload)`
- **Description**: Disables the floor gore that spawns and kills you at night if you are not in a shelter.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` if you want to remove the floor gore mechanic. **Requires a save reload** for the change to take effect.

#### `Creature Spawn Chance During Nighttime`
- **Description**: Multiplier for how often the night creature spawner ticks.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2` (twice as many spawns) or `0.5` (half as many spawns)
- **Explanation**: Controls how often the game rolls for night creature spawns. Lower values mean fewer rolls, higher values mean more. `1` is the default rate. Applies live, no save reload needed.

#### `Creature Spawn Chance During Daytime`
- **Description**: Multiplier for the day creature spawn chance roll.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2` (twice as likely) or `0.5` (half as likely)
- **Explanation**: Controls the spawn chance of day creatures (spawn points placed in the world). Lower values make day creatures spawn less often, higher values more often. `1` is the default rate. Applies live, no save reload needed.

#### `Creature Enemy Multiplier During Nighttime`
- **Description**: Multiplies the amount of enemies in each night scenario.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2` (double the enemies) or `0.5` (half the enemies)
- **Explanation**: The night is divided into scenarios, each with a fixed set of enemy types. This option multiplies how many of each type can spawn, and each spawn tick spawns that many creatures spread across all the scenario's types, so every creature type gets a fair share. `1` is the default. Applies live, no save reload needed.

#### `Creature Enemy Multiplier During Daytime`
- **Description**: Multiplies the amount of creatures each day biome spawns.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2` (double the creatures) or `0.5` (half the creatures)
- **Explanation**: Each biome has a fixed set of free roaming creatures. This option multiplies how many of each type are spawned. Applies to creatures spawned after the change, so a new world or a respawn is needed for existing creatures. `1` is the default.

#### `Creatures always know where player is`
- **Description**: Makes every creature relentlessly hunt the player, even through walls.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, all creatures that would attack the player always know the player's exact position and pursue it relentlessly, ignoring walls and line of sight. Creatures that would never attack (passive animals, NPCs) are not affected. Applies live, no save reload needed.
