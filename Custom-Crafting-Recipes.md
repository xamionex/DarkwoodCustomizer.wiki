# Editing CustomCraftingRecipes.json in Darkwood

### This guide will walk you through how to edit `CustomCraftingRecipes.json` to modify crafting recipes using this mod. You will specify the required materials, the output item, and other relevant details.

## Understanding CustomCraftingRecipes.json

The `CustomCraftingRecipes.json` file defines the crafting recipes for various items in the game. Each recipe includes details about the level required to craft it, the output item, and the necessary resources. The format consists of several key fields:

- **enabled**: Whether this entry is applied at all. Missing means enabled. The entries the mod writes for the game's own recipes are saved disabled, so they do nothing until you enable them.
- **replace**: `true` (default, and what the mod always did before this flag existed) replaces the recipe the game has for that item with yours, so only yours shows up in the workbench. Set it to `false` to keep the game's recipe and add yours next to it, so both can be crafted.
- **requiredlevel**: The level required to craft the item.
- **resource**: The item that will be produced by the crafting recipe.
- **givesamount**: The quantity of the resource that is produced.
- **requirements**: A list of items and their quantities needed to craft the resource.

### Example format:
```json
{
  "spring": {
    "requiredlevel": 2,
    "resource": "spring",
    "givesamount": 1,
    "requirements": {
      "junk": 1,
      "wire": 2
    }
  },
  "ammo_clip_mediumCal": {
    "requiredlevel": 3,
    "resource": "ammo_clip_mediumCal",
    "givesamount": 1,
    "requirements": {
      "ammo_single_mediumCal": 10,
      "spring": 1,
      "junk": 2
    }
  }
}
```
In this example:
- The recipe for **spring** requires level 2 and produces 1 unit of **spring** using 1 unit of **junk** and 2 units of **wire**.
- The recipe for **ammo_clip_mediumCal** requires level 3 and produces 1 unit of **ammo_clip_mediumCal** using 10 units of **ammo_single_mediumCal**, 1 unit of **spring**, and 2 units of **junk**.

## Customizing Recipes

To create or modify recipes:
1. Copy an existing recipe from the `BepInEx/config/amione.DarkwoodCustomizer/ModDefaults/CustomCraftingRecipes.json` file.
   - (and add it to your own `BepInEx/config/amione.DarkwoodCustomizer/Customs/CustomCraftingRecipes.json`)
2. Change the **name** and **resource** field to the item you want to craft.
3. Adjust **requiredlevel** to set the crafting level.
4. Modify **givesamount** to change the output quantity.
5. Update the **requirements** to reflect the necessary crafting materials.

For example, to create a new crafting recipe for **metal_pipe**:
```json
"pipe_metal": {
  "requiredlevel": 1,
  "resource": "pipe_metal",
  "givesamount": 1,
  "requirements": {
    "junk": 3
  }
}
```

In this recipe:
- Crafting a **pipe_metal** requires level 1 and produces 1 unit of **pipe_metal** using 3 units of **junk**.

### Tips:
- Ensure that all item names used in **requirements** match the item IDs defined in your game.
- You can add multiple recipes in the same `CustomCraftingRecipes.json` file by separating each recipe with a comma.
- Check the game for errors after making changes to ensure everything works as expected.

## Replacing or adding to recipes the game already has

By default your recipe replaces the one the game ships for that item, which is what the mod has always done. If you want to keep the game's recipe as well and have two ways to craft the item, set `"replace": false` on that entry: the game's recipe stays and yours is added next to it, and the workbench shows both, each with its own ingredients.

```json
"molotov": {
  "enabled": true,
  "replace": false,
  "requiredlevel": 2,
  "resource": "molotov",
  "givesamount": 1,
  "requirements": {
    "bottle": 1,
    "alcohol": 1,
    "rag": 1
  }
}
```

Turning the flag back the other way (or editing any other field) takes effect on the next workbench open, without a restart.

## The game's recipes are saved for you

The first time you open a workbench the mod writes every recipe the game itself has into `CustomCraftingRecipes.json`, using the same fields, with `"enabled": false` and `"replace": false`. They do nothing while they are disabled. To use one of them, set `"enabled": true` on it: that adds the game's recipe a second time next to the one already there, so set `"replace": true` as well if you want it to replace the game's recipe instead.

Only the first recipe of an item is saved if the game gives that item more than one recipe (the config format holds one recipe per item).

The mod's own defaults in `BepInEx/config/amione.DarkwoodCustomizer/ModDefaults/CustomCraftingRecipes.json` are written with `"enabled": true` and `"replace": true`, so they replace the game's recipe for that item when it has one, which is what they did before the replace flag existed. Set `"replace": false` on one of them (in your own `CustomCraftingRecipes.json`, since the defaults file is rewritten by the mod) to also keep the game's recipe.