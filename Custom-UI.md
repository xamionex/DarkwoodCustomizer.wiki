## Custom UI

The mod ships with its own in-game menu system, opened with hotkeys. It does not require the ConfigurationManager mod and works entirely inside the game.

All windows can be opened during gameplay and in the main menu. The game does NOT pause while a window is open, the world keeps running around you. Windows close with `Esc` or their own hotkey.

All UI text and setting descriptions follow the language chosen in `!Mod` -> `Language`, or the game language when set to `Detect from game`. The first option in the language picker is always `Detect from game`. See the Localization page for details.

### Dragging and resizing

Every window can be moved by dragging its title bar and resized by dragging the bottom-right corner handle. Both track the mouse from the grab point, so they follow the cursor exactly even during fast movement or when the cursor leaves the window bounds. Positions and sizes persist for the session. To reset or set exact values, open the UI Manager (F7), which lists every window with X, Y, width and height fields, per-window Apply and Reset buttons, and a Reset All button.

### F2: Customizer

Opens a window with a tab for every config section of the mod. Every config option can be changed live from this menu:

- Numbers and strings are text fields; number values apply as you type.
- Settings with a fixed list of options (such as `Language` in `!Mod`) show the current option as a button. Click it to open an option grid below the setting row, then click an option to apply it immediately.
- Each setting has a `?` button. Click it to pin the setting's description in the info bar of the window, click again to clear it.
- Each setting has a `Reset` button that puts it back to the default value it ships with.
- Hotkeys have a Change button: click it, then press the new key combination. Press modifier keys and the main key together or in sequence, then release all of them to commit. Modifiers (Ctrl, Shift, Alt) are detected automatically regardless of press order. Esc cancels.

Every tab is split into named groups with a divider line, so related settings stay together:

| Tab | Groups |
| --- | --- |
| `!Mod` | no split |
| `Items & Crafting` | Crafting, Stack Sizes, Durability |
| `Inventories` | Toggles, Slots, Positioning |
| `Player` | General, Stats, Stamina, Health, Speed, Cheats |
| `Skills` | master switch and README on top, then one group per tier |
| `Time` | Toggles, Time Flow, Change Time |
| `Generator` | no split |
| `Camera & UI` | Camera, UI |
| `Enemies` | Toggles, Spawn Chances, Spawn Multiplier |
| `Hotkeys` | Cheats, Menus |
| `Loot` | General, Mushrooms, Loot |
| `Defenses` | General, Barricades, Beartraps, Chaintraps |

The custom file sections are no longer F2 tabs. `Characters`, `Effects`, `Custom Random Inventories` and the crafting recipe options moved to the matching window in the custom data editor (F6), where their loading toggle and readme sit above the Save and Reload buttons. Applying and removing effects is done in the effect manager (F5). Trap recovery settings moved into the `Defenses` tab, `Enable Free Crafting` moved into `Items & Crafting`.

The `Save Cursor Position` hotkey only appears in the enemy spawner window.

Changes are saved to the config file the same way as editing it manually. This menu is a live editor for the whole mod; the config file, the ConfigurationManager and this menu all edit the same values.


### F3: Item Spawner

A dedicated item menu with:

- An item ID text field and an amount field.
- A Give Item button that adds the item to the player inventory (drops on the ground if there is no room).
- The full item list sorted alphabetically with a search box. Clicking an item fills in its ID.

Item IDs can also be found in the `ItemLog.log` file in the mod config folder.

### F4: Enemy Spawner

A dedicated character menu with:

- A `Spawn on saved position` toggle. When enabled, the character spawns at the position you saved with the Save Cursor Position key (default Shift + F4) instead of at a random spot around the player.
- The `Save Cursor Position` hotkey editor is shown right in this window, with a Save now button next to the saved position display when the toggle is on.
- A character ID text field and a Spawn button.
- A quick spawn grid of common enemies with a search box. Clicking a name spawns it right away.

The quick spawn grid only shows prefabs that carry a `Character` component, since those are the ones that can be spawned this way. Spawns at the saved position use the same setup as the game's own spawner (waypoints, save tracking).

The spawn feature also exists as config options in the `Cheats` section (`Spawn Character with Name` and `Spawn Character`), **for people who do not use the in-game menu**. The Cheats section is edited in the config file or with the ConfigurationManager, it is not shown in the F2 menu.

### F5: Player Effect Manager

A menu listing every effect type in the game:

- Each row has duration, modifier and interval fields plus Apply and Remove buttons.
- Each field has a `?` button that pins its description in the info bar, and the header `?` explains the manager itself.
- Active effects are marked in green.
- A Remove All button in the top right clears every effect from the player.

Duration `0` means the effect never expires (a duration of 0 is permanent by design, this is how the game treats it). What the modifier does depends on the effect type, for example `speed` with modifier `2` doubles movement speed. The Remove button removes the effect entirely; setting duration to 0 keeps it forever instead.

The `Effects` config section from older versions is not shown in F2 anymore. Applying and removing effects is done here, and the section toggle plus its note live in the `Custom Character Effects` window of the custom data editor (F6) above the Save and Reload buttons.

### F6: Custom Data

Two separate windows so they can be moved and resized independently.

- The Custom Data window lists the JSON files the mod loads: Custom Items, Custom Crafting Recipes, Custom Characters, Custom Character Effects, Custom Random Inventories and Custom Loot.
- Clicking a file loads it into the Custom Data Editor window as a structured editor, not raw text. Its settings are shown on top above the Save and Reload buttons: the loading toggle of that file (for example `Enable Section`) and its readme/note, the same rows that exist in the config file.
- Below that, it lists the top level keys of the file (item IDs, character names, etc.); clicking one opens its properties. Each property is edited with the right control for its type: toggles for booleans, text fields for numbers and strings.
- The top level key list has a search box to filter it, useful when a file has many entries.
- Each property has a `?` button. Click it to pin the property's description in the info bar of the window, click again to clear it. Descriptions cover the Custom Items, Custom Characters, Custom Character Effects, Custom Crafting Recipes, Custom Random Inventories and Custom Loot properties.
- New top level keys can be added with the Add button, and each file type gets a sensible template for its new keys (items get name/description, characters get health/speed/attacks, loot gets enabled/replace/items, etc.). A selected key can be deleted.
- For Custom Items, the sidebar shows an "Available keys" picker listing every known item property that is not in the selected item yet, so any wiki property can be added with one click. The picker has its own search box.
- Special nested lists get a structured sub-editor instead of raw JSON text: Custom Loot `items`, Custom Random Inventories `presets`, Custom Characters `Attacks` and `requirements` (for both Custom Crafting Recipes and Custom Items) show each entry as editable rows (item ID, min/max amount, chance for loot and random inventories; damage and barricade damage for attacks; item and amount for requirements) with add and remove buttons and a `?` button per field.
- Every other nested object or array opens in the generic nested editor too, so no property is ever edited as raw JSON. Objects show one row per key, lists one row per item, and nested values open in place with a `Back` button and the current path shown in the header.
- Nested editors close when you switch to another key or another file in the sidebar, and they never write new keys into a file by themselves. A property is only added when you add it on purpose with the Add button or the available keys picker.
- The info bar in the editor window shows the description of whatever `?` button you clicked, including the nested editor fields.
- Save writes the file, Reload re-reads it from disk.

These are the same files as the `Customs` folder, so this is an in-game alternative to editing them with a text editor.

### F7: UI Manager

Lists every window (Customizer, Item Spawner, Enemy Spawner, Effect Manager, Custom Data Files, Custom Data Editor, UI Manager, and the three inventory editor windows) with X, Y, width and height text fields, Apply, and Reset. Reset All restores every window to its default position and size.

### F8: Inventory Editor

Opens four separate windows so they can be moved and resized individually:

- Hotbar.
- Player Inventory.
- Open Container (any drawer, cabinet, corpse or trader inventory you currently have open).
- Item Quickpick. It lists every item with a search box; clicking an item inserts its ID into the selected slot editor's item field.

Each inventory window lists every slot with its item ID and amount. Clicking a slot selects it and opens a small editor where you can set a new item ID and amount, clear the slot, or close the editor. The + Slot and - Slot buttons add or remove slots from that inventory. All changes are applied live to the inventory and its UI.

### Hotkeys

| Action | Default key |
| --- | --- |
| Open Customizer UI | F2 |
| Open Item Spawner | F3 |
| Open Enemy Spawner | F4 |
| Open Effect Manager | F5 |
| Open Custom Data | F6 |
| Open UI Manager | F7 |
| Open Inventory Editor | F8 |
| Save Cursor Position | Shift + F4 |
| Toggle Invisible | Shift + I |

All of these are rebindable in the `Hotkeys` section of the config, and also editable live in the F2 menu under the Hotkeys tab. The `Save Cursor Position` binding can additionally be changed directly in the F4 enemy spawner window.
