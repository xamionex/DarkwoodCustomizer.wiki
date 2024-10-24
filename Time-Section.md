## Time Configuration

This section allows you to modify the in-game time flow and set specific time configurations.

#### `Enable Section`
- **Description**: Activates this section of the mod, enabling time flow modifications.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enable this setting to start customizing time-related configurations.

#### `Daytime Flow`
- **Description**: Sets the daytime interval in seconds for how long to wait before updating the time.
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `0.5`
- **Explanation**: Lower values make time pass faster, while higher values make it pass slower. Be cautious: very high values will cause the time update to be slow.

#### `Nighttime Flow`
- **Description**: Sets the nighttime interval in seconds for how long to wait before updating the time.
- **Type**: `Single`
- **Default Value**: `0.75`
- **Example Value**: `1.5`
- **Explanation**: Lower values make time pass faster, while higher values make it pass slower. Be cautious: very high values will slow down the update, including calculating when night starts.

#### `Set Time`
- **Description**: Enables the option to use a specific time of day configuration.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Enable this to customize the current time of day using the setting below.

#### `Set Current Time`
- **Description**: Defines the current time of day.
- **Type**: `Int32`
- **Default Value**: `1`
- **Example Value**: `900` (for 18:00)
- **Explanation**: (1) represents day (8:01), (900) represents (18:00), and (1440) is the end of night. Set it to `1439` and then disable set time to stop further adjustments.

#### `Stop Time`
- **Description**: Prevents the time from advancing beyond a certain point.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, this option will stop the in-game time from advancing past the set limit.

#### `Reset Well`
- **Description**: Controls whether the well resets constantly.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, the well will reset at specified intervals as determined by other configurations.