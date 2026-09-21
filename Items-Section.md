## Items & Crafting Configuration

This section allows you to modify the behavior of items in the game, including global stack sizes, global durability and free crafting. Trap recovery moved to the [Defenses Section](https://github.com/xamionex/DarkwoodCustomizer/wiki/Defenses-Section).

In the F2 menu this section is shown as `Items & Crafting` with three groups: `Crafting`, `Stack Sizes` and `Durability`.

#### `Enable Section`
- **Description**: Activates this section of the mod, allowing for modifications related to items.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: Changes in this section will require a save reload. This only covers the global stack size and durability options below, loading the values from `CustomItems.json` is controlled by the `Enable Section` of the `CustomItems` config section instead.

#### `Enable Free Crafting`
- **Description**: Makes all crafting recipes cost nothing.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, you can craft any item without consuming materials. Works well with a hotkey (see Hotkeys section) for toggling on the fly.

#### `Enable Global Stack Size`
- **Description**: Enables a uniform stack size for all items in the game.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set to `true` to apply a single stack size for all items.

#### `Global Stack Resize`
- **Description**: Specifies the global stack size for all items when `Enable Global Stack Size` is true.
- **Type**: `Int32`
- **Default Value**: `50`
- **Example Value**: `1000`
- **Explanation**: Changes the maximum number of items that can be stacked together to the specified amount.

#### `Enable Global Max Durability`
- **Description**: Enables a uniform maximum durability for all items that have durability.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When set to `true`, every item’s maximum durability will be set to the value defined in `Global Max Durability`. This overrides individual item durability settings, including custom ones.

#### `Global Max Durability`
- **Description**: Specifies the global max durability for all items when `Enable Global Max Durability` is true.
- **Type**: `Int32`
- **Default Value**: `100`
- **Example Value**: `500`
- **Explanation**: All items that have durability will have their max durability set to this number. Useful for making tools and weapons last much longer or shorter.

#### `Load Mod Defaults First`
- **Description**: Determines the loading order of mod defaults versus custom configurations.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: If enabled, the mod's default configurations will be loaded before any custom configurations. Duplicates will be overwritten.
