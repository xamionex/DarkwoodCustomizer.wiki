## Inventories Configuration

This section allows you to modify the various inventory aspects of the game, including the workbench, general inventory, hotbar, crafting window, and trader windows.

#### `Enable Workbench Modification`
- **Description**: Activates the modification settings for the workbench.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to enable customizations for the workbench inventory.

#### `Remove Excess Slots`
- **Description**: Removes any additional inventory slots beyond the specified configuration.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: If enabled, this option will eliminate extra slots if your inventory is smaller than what a previous mod might have set (e.g., reducing a 128-slot inventory to your defined 9x9 grid).

#### `Storage X Offset`
- **Description**: Adjusts the horizontal position of the workbench storage in pixels.
- **Type**: `Single`
- **Default Value**: `150`
- **Example Value**: `200`
- **Explanation**: Positive values move the storage right, while negative values move it left.

#### `Storage Z Offset`
- **Description**: Adjusts the vertical position of the workbench storage in pixels.
- **Type**: `Single`
- **Default Value**: `-100`
- **Example Value**: `-150`
- **Explanation**: Positive values move the storage up, while negative values move it down.

#### `Workbench Right Slots`
- **Description**: Specifies the number of slots to the right in the workbench.
- **Type**: `Int32`
- **Default Value**: `12`
- **Example Value**: `15`
- **Explanation**: Determines the horizontal size of the workbench inventory.

#### `Workbench Down Slots`
- **Description**: Specifies the number of slots downward in the workbench.
- **Type**: `Int32`
- **Default Value**: `9`
- **Example Value**: `12`
- **Explanation**: Determines the vertical size of the workbench inventory.

#### `Enable Inventory Modification`
- **Description**: Activates the modification settings for the general inventory.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to enable customizations for the general inventory.

#### `Inventory Right Slots`
- **Description**: Specifies the number of slots to the right in the general inventory.
- **Type**: `Int32`
- **Default Value**: `2`
- **Example Value**: `3`
- **Explanation**: Determines the horizontal size of the general inventory.

#### `Inventory Down Slots`
- **Description**: Specifies the number of slots downward in the general inventory.
- **Type**: `Int32`
- **Default Value**: `9`
- **Example Value**: `12`
- **Explanation**: Determines the vertical size of the general inventory.

#### `Enable Hotbar Modification`
- **Description**: Activates the modification settings for the hotbar.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to enable customizations for the hotbar. **Note**: Changes will require reloading your save (Return to Menu > Load Save).

#### `Hotbar Right Slots`
- **Description**: Specifies the number of slots to the right in the hotbar.
- **Type**: `Int32`
- **Default Value**: `1`
- **Example Value**: `2`
- **Explanation**: Determines the horizontal size of the hotbar. **Note**: Requires save reload to take effect.

#### `Hotbar Down Slots`
- **Description**: Specifies the number of slots downward in the hotbar.
- **Type**: `Int32`
- **Default Value**: `6`
- **Example Value**: `8`
- **Explanation**: Determines the vertical size of the hotbar. **Note**: Requires save reload to take effect.

#### `Enable Trader Modification`
- **Description**: Activates the modification settings for trader windows (buy, sell, inventory).
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set to `true` to customize the size and position of trader interfaces.

#### `Trader Right Slots`
- **Description**: Number of slots horizontally in the trader’s inventory grid.
- **Type**: `Int32`
- **Default Value**: `6`
- **Example Value**: `8`
- **Explanation**: Controls the width of the trader’s inventory panel.

#### `Trader Down Slots`
- **Description**: Number of slots vertically in the trader’s inventory grid.
- **Type**: `Int32`
- **Default Value**: `7`
- **Example Value**: `9`
- **Explanation**: Controls the height of the trader’s inventory panel.

#### `TraderInventory Window X Offset`
- **Description**: Horizontal pixel offset for the trader’s inventory window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `50`
- **Explanation**: Positive moves right, negative moves left.

#### `TraderInventory Window Z Offset`
- **Description**: Vertical pixel offset for the trader’s inventory window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `-20`
- **Explanation**: Positive moves up, negative moves down.

#### `TraderSell Window X Offset`
- **Description**: Horizontal pixel offset for the sell window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `50`
- **Explanation**: Positive moves right, negative moves left.

#### `TraderSell Window Z Offset`
- **Description**: Vertical pixel offset for the sell window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `-20`
- **Explanation**: Positive moves up, negative moves down.

#### `TraderBuy Window X Offset`
- **Description**: Horizontal pixel offset for the buy window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `50`
- **Explanation**: Positive moves right, negative moves left.

#### `TraderBuy Window Z Offset`
- **Description**: Vertical pixel offset for the buy window.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `-20`
- **Explanation**: Positive moves up, negative moves down.

#### `TraderClose Button X Offset`
- **Description**: Horizontal pixel offset for the close button in trader UI.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `10`
- **Explanation**: Positive moves right, negative moves left.

#### `TraderClose Button Z Offset`
- **Description**: Vertical pixel offset for the close button in trader UI.
- **Type**: `Single`
- **Default Value**: `0`
- **Example Value**: `-10`
- **Explanation**: Positive moves up, negative moves down.

#### `Enable Crafting Modification`
- **Description**: Activates the modification settings for the crafting window.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to enable customizations for the crafting window.

#### `Crafting Window X Offset`
- **Description**: Adjusts the horizontal position of the crafting window in pixels.
- **Type**: `Single`
- **Default Value**: `1000`
- **Example Value**: `1100`
- **Explanation**: Positive values move the crafting window right, while negative values move it left.

#### `Crafting Window Z Offset`
- **Description**: Adjusts the vertical position of the crafting window in pixels.
- **Type**: `Single`
- **Default Value**: `-100`
- **Example Value**: `-150`
- **Explanation**: Positive values move the crafting window up, while negative values move it down.

#### `Crafting Window Right Slots`
- **Description**: Specifies the number of slots to the right in the crafting window.
- **Type**: `Int32`
- **Default Value**: `7`
- **Example Value**: `9`
- **Explanation**: Determines the horizontal size of the crafting window.

#### `Crafting Window Down Slots`
- **Description**: Specifies the number of slots downward in the crafting window.
- **Type**: `Int32`
- **Default Value**: `7`
- **Example Value**: `9`
- **Explanation**: Determines the vertical size of the crafting window.
