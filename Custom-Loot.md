# Editing CustomLoot.json in Darkwood

### In this guide, we’ll walk through how to edit CustomLoot.json to modify loot tables for specific enemies or objects using this mod. You will use item IDs from ItemLog.log to add, replace, or tweak loot drops.

Understanding CustomLoot.json

The CustomLoot.json file defines what items an entity (like an enemy or container) can drop. It uses a simple format with several fields:
- **enabled**: Determines if custom loot is activated for the entity.
- **replace**: If set to true, the entity's original loot is replaced with the custom loot. If false, the custom loot is added into the empty slots of the entity's loot table, while the default loot in occupied slots is kept.
- **items**: A list of items the entity can drop, with values for item name, amount, and chance of dropping.

### Example format:
```json
{
  "Dog": {
    "enabled": true,
    "replace": true,
    "items": [
      {
        "item": "lockpick",
        "minAmount": 1,
        "maxAmount": 1,
        "chance": 1.0
      },
      {
        "item": "lockpick",
        "minAmount": 5,
        "maxAmount": 5,
        "chance": 0.5
      }
    ]
  }
}
```
In this example:
- The **loot table** of **dogs** has been **modified**.
- **enabled** is set to **true**, meaning the **loot table will be used**.
- **replace** is **true**, so any **default loot will be replaced** with the specified loot.
- Two items have been defined: one that adds 1 lockpick with 100% chance, and another that adds 5 lockpicks with 50% chance.

### Notes
- If the item list has more entries than the entity's default slot count (for example, a dog with 2 default slots and 9 configured items), the inventory is expanded with extra slots to fit all configured drops. This applies to lootable inventories: characters, NPCs, and drop inventories.
- With **replace** set to **false**, the items are placed into the empty slots. With **replace** set to **true**, every slot is overwritten by the configured list.
- Each item entry is rolled independently based on its **chance**, so the actual drops vary between kills.