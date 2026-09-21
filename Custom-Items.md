# Editing CustomItems.json

### In this guide, we’ll walk through how to edit `CustomItems.json` to create or modify items using this mod. You will be able to adjust various properties of items, such as their names, descriptions, functionalities, and more.

Loading the file is controlled by its own config section, `CustomItems` in `amione.DarkwoodCustomizer.cfg`:

- `Enable Section`: applies the values from `CustomItems.json` (and the mod defaults) to the game's items. Disable it to keep the game's own item values while the rest of the Items section still works.
- `Note`: a reminder of where the file lives.

Both rows are also shown in the in-game `Custom Items` window (F6) above the Save and Reload buttons, and `Load Mod Defaults First` (which lives in the Items section) is shown there too.

## Understanding CustomItems.json

The `CustomItems.json` file allows you to define and modify items in the game. It uses a structured format with several fields that can be adjusted:

- **name**: The display name of the item in the game.
- **description**: A brief description of what the item is.
- **hasAmmo**: Indicates if the item requires ammunition.
- **canBeReloaded**: Specifies whether the item can be reloaded with new ammo.
- **ammoReloadType**: Defines the type of reloading mechanism used (e.g., magazine, single).
- **ammoType**: Specifies the type of ammo used by the item.
- **hasDurability**: Indicates if the item has durability.
- **maxDurability**: The maximum durability of the item.
- **repairable**: Specifies if the item can be repaired.
- **requirements**: Lists the items required for repairs.
- **damage**: The amount of damage dealt by the item.
- **value**: The item’s monetary value in the game.
- **stackable**: Indicates whether the item can be stacked in inventory.
- **ExpValue**: The experience points awarded when the item is used.
- [More can be found here](https://github.com/xamionex/DarkwoodCustomizer/wiki/Custom-Items-Variables)

### Example Format:

```json
{
  "exampleItem": {
    "note": "This data entry shows all available data of an item you can change",
    "note2": "I recommend reading the wiki on GitHub for more variables you can change.",
    "hasAmmo": false,
    "canBeReloaded": false,
    "ammoReloadType": "magazine",
    "ammoType": "semi/burst/fullauto/auto/single",
    "hasDurability": false,
    "maxDurability": 10.0,
    "repairable": true,
    "requirements": {
      "someitemid": 1
    },
    "damage": 10,
    "value": 100,
    "maxAmount": 100,
    "stackable": true,
    "ExpValue": 100
  },
  "weapon_flamethrower_homeMade": {
    "note": "This is an example of a flamethrower item.",
    "name": "Flamethrower",
    "description": "Makeshift flamethrower made with gun scraps and two tanks strapped to it.",
    "iconType": "weapon_flamethrower_military_01",
    "fireMode": "fullAuto",
    "hasAmmo": true,
    "canBeReloaded": true,
    "ammoReloadType": "magazine",
    "ammoType": "gasoline",
    "hasDurability": true,
    "maxDurability": 100.0,
    "repairable": true,
    "requirements": {
      "gasoline": 1
    },
    "damage": 5,
    "clipSize": 100,
    "value": 100
  }
}
```

### Breakdown of the Example:

- The **first item** (`exampleItem`) is a placeholder demonstrating various customizable fields. You can modify attributes such as durability, damage, and requirements to fit your needs.
- The **second item** (`weapon_flamethrower_homeMade`) illustrates a specific example of a flamethrower. Key fields include:
  - **name**: The displayed name of the flamethrower.
  - **description**: Provides context for the flamethrower.
  - **iconType**: Specifies the visual representation of the item. Icons can be found in `ItemLog.log`.
  - **fireMode**: Defines how the flamethrower operates (e.g., full auto).
  - **hasAmmo** and **canBeReloaded**: Indicate that the item uses ammunition and can be reloaded.
  - **requirements**: Specifies that gasoline is needed for repairs.
  - **damage**: Sets the damage output of the flamethrower.
  - **clipSize**: Indicates the maximum amount of ammo the flamethrower can hold.

### Tips for Editing:

- Copy the entire file from `BepInEx/config/amione.DarkwoodCustomizer/ModDefaults/CustomItems.json` to `BepInEx/config/amione.DarkwoodCustomizer/Customs/CustomItems.json` to customize items. Any changes will override default values while retaining functionality.
- If you only want to change the name or description, you can copy the item entry and simplify it, keeping only the `name` and `description` fields.
- Remember to validate your JSON format using a tool like VSCode or Notepad++ to avoid syntax errors.
- [Items Section](https://github.com/xamionex/DarkwoodCustomizer/wiki/Items-Section)
- [More Variables](https://github.com/xamionex/DarkwoodCustomizer/wiki/Custom-Items-Variables)