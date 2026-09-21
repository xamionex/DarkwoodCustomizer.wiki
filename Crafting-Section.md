## Crafting Configuration

This section of the mod handles custom crafting recipes, free crafting, and how the mod interacts with items during crafting.

In the in-game UI the recipe options are shown in the `Custom Crafting Recipes` window of the custom data editor (F6), above the Save and Reload buttons. `Enable Free Crafting` is part of the `Items & Crafting` tab in the F2 menu.

#### `Enable Crafting Recipes Modification`
- **Description**: Enables or disables the custom crafting recipes system.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: Set this to `true` to allow the mod to load and apply custom crafting recipes from `CustomCraftingRecipes.json`. If disabled, only the base game recipes will be available.

#### `Enable Free Crafting`
- **Description**: Makes all crafting recipes cost nothing.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, you can craft any item without consuming materials. Works well with a hotkey (see Hotkeys section) for toggling on the fly.

#### `Load Mod Defaults First`
- **Description**: Determines if the mod’s default recipes are loaded before any custom ones.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: When set to `true`, the mod first loads its default recipes, and then your custom recipes are applied. Don’t worry about duplicates, any conflicts will be resolved by overwriting duplicates with the custom recipes.

#### `Try to load unused items`
- **Description**: Attempts to load unused items into crafting recipes.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true` (use with caution)
- **Explanation**: **Warning**: Enabling this option may break the workbench, as it forces the mod to load items that are normally unused. Use this option at your own risk if you're experimenting with adding custom or unlisted items.

#### `Note1`
- **Description**: General information regarding the custom recipe system.
- **Type**: `String`
- **Default Value**: `okay`
- **Explanation**: This note provides basic info about the custom recipes. There’s nothing you need to change here, but keep this in mind if you’re customizing recipes.

#### `Note2`
- **Description**: A note regarding the behavior of `givesamount`.
- **Type**: `String`
- **Default Value**: `okay`
- **Explanation**: This explains that the `givesamount` setting (which controls how many items are produced by a recipe) may not work for all items. The cause is unclear, so it’s something to consider when creating custom recipes.
