## Player Configuration

This section allows you to customize various aspects of the player's abilities, health, stamina, movement, and skills.

#### `Enable Section`
- **Description**: Activates this section of the mod, allowing for modifications related to the player's settings.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enable this setting to start customizing player‑related configurations.

#### `Player FoV`
- **Description**: Sets the player's field of view (FoV).
- **Type**: `Single`
- **Default Value**: `90`
- **Example Value**: `370`
- **Explanation**: A value of `370` is recommended for normal gameplay. Setting it to `720` allows you to see everything at once.

#### `Player Sight Distance`
- **Description**: Sets the player's sight range for normal vision.
- **Type**: `Single`
- **Default Value**: `3.4`
- **Example Value**: `2.4`
- **Explanation**: Adjust this to control how far the player can see with normal sight.

#### `Player Eagle Eye Distance`
- **Description**: Sets the player's sight range for farsight (eagle eye) mode.
- **Type**: `Single`
- **Default Value**: `5.2`
- **Example Value**: `4.2`
- **Explanation**: Adjust this to control how far the player can see when using farsight.

#### `Cant Get Interrupted`
- **Description**: Prevents the player from being stunned during gameplay.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: If enabled, you can't get stunned, your cursor will reset color but remember that you're still charged, it just doesn't show it.

#### `Max Stamina`
- **Description**: Sets the maximum stamina for the player.
- **Type**: `Single`
- **Default Value**: `100`
- **Example Value**: `150`
- **Explanation**: Adjust this value to increase or decrease the player's stamina capacity.

#### `Stamina Drain Value`
- **Description**: Amount of stamina drained per tick when running.
- **Type**: `Single`
- **Default Value**: `8.5`
- **Example Value**: `5`
- **Explanation**: Raising this value makes stamina drain faster, lowering it makes stamina drain slower.

#### `Stamina Regen Value`
- **Description**: Amount of stamina regained per regeneration tick.
- **Type**: `Single`
- **Default Value**: `30`
- **Example Value**: `50`
- **Explanation**: Increasing this value boosts stamina regeneration per tick.

#### `Infinite Stamina`
- **Description**: Grants the player infinite stamina.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: If enabled, your stamina will always be maximized.

#### `Infinite Stamina Effect`
- **Description**: Draws the effect of infinite stamina visually.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enables a visual effect to indicate infinite stamina.

#### `Max Health`
- **Description**: Sets the maximum health for the player.
- **Type**: `Single`
- **Default Value**: `100`
- **Example Value**: `150`
- **Explanation**: Adjust this value to increase or decrease the player's health capacity.

#### `Health Regen Interval`
- **Description**: Sets the interval in seconds for health regeneration ticks.
- **Type**: `Single`
- **Default Value**: `5`
- **Example Value**: `3`
- **Explanation**: This is theoretical; you can experiment with this setting.

#### `Health Regen Modifier`
- **Description**: A multiplier for health regeneration value.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2`
- **Explanation**: This is theoretical; feel free to experiment.

#### `Health Regen Value`
- **Description**: Specifies the amount of health regained per tick.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `10`
- **Explanation**: This is theoretical; you can experiment with this setting.

#### `Enable Godmode`
- **Description**: Grants invulnerability and maximizes health on each update.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: If enabled, the player cannot be harmed.

#### `Enable Noclip`
- **Description**: Lets the player pass through walls and obstacles.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, you can move freely through geometry. Useful for debugging or exploration.

#### `Walk Speed`
- **Description**: Sets the player's walk speed.
- **Type**: `Single`
- **Default Value**: `7.5`
- **Example Value**: `10`
- **Explanation**: Adjust this value to change how fast the player walks.

#### `Run Speed`
- **Description**: Sets the player's run speed.
- **Type**: `Single`
- **Default Value**: `15`
- **Example Value**: `20`
- **Explanation**: Adjust this value to change how fast the player runs.

#### `Run Speed Modifier`
- **Description**: Multiplies the player's run speed by this value.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `1.5`
- **Explanation**: This value acts as a modifier to the run speed.
