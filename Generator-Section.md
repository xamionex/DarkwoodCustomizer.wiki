## Generator Configuration

This section of the mod allows you to customize the generator settings. Changes can be made without needing to restart the game.

#### `Enable Section`
- **Description**: Activates or deactivates the generator modification section of the mod.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to enable the generator modifications. If disabled, the generator will function as per the base game settings.

#### `Generator Modifier`
- **Description**: Adjusts the fuel drainage speed of the generator.
- **Type**: `Single` (Decimal values allowed)
- **Default Value**: `1`
- **Example Values**: 
  - `2` (twice as fast drainage)
  - `1` (normal drainage speed)
  - `0.5` (half as fast drainage)
- **Explanation**: This setting modifies how quickly the generator consumes fuel. Use `2` for faster drainage, `1` for standard consumption, or `0.5` for slower consumption based on your gameplay preferences.

#### `Generator Infinite Fuel`
- **Description**: Enables infinite fuel for the generator.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When set to `true`, the generator will operate without running out of fuel, allowing for uninterrupted power. If disabled, the generator will function with normal fuel consumption and limitations.
