## Custom UI

The mod ships with its own in-game menu system, opened with hotkeys. It does not require the ConfigurationManager mod and works entirely inside the game.

All windows can be opened during gameplay and in the main menu. The game does NOT pause while a window is open, the world keeps running around you. Windows close with `Esc` or their own hotkey. The cursor stays visible after closing a window.

### Dragging and resizing

Every window can be moved by dragging its title bar and resized by dragging the bottom-right corner handle. Both track the mouse from the grab point, so they follow the cursor exactly even during fast movement or when the cursor leaves the window bounds. Positions and sizes persist for the session. To reset or set exact values, open the UI Manager (F7), which lists every window with X, Y, width and height fields, per-window Apply and Reset buttons, and a Reset All button.

### F2: Customizer

Opens a window with a tab for every config section of the mod (Items, Inventories, Player, Time, Enemies, etc.). The Cheats section is not shown here, its options can be set in the config file or with the ConfigurationManager. Every other config option can be changed live from this menu:

- Booleans are toggles.
- Numbers are text fields, values apply as you type.
- Strings are text fields.
- Each setting has a `?` button. Click it to pin the setting's description in the info bar at the bottom of the window, click again to clear it.
- Hotkeys have a Change button: click it, then press the new key combination. Press modifier keys and the main key together or in sequence, then release all of them to commit. Modifiers (Ctrl, Shift, Alt) are detected automatically regardless of press order. Esc cancels.

The window is 570px wide, centered, and takes up 75% of the screen height. All section tabs are visible at once, no scrolling needed for the tab bar. The `Save Cursor Position` hotkey only appears in the enemy spawner window.

Changes are saved to the config file the same way as editing it manually. This menu is a live editor for the whole mod; the config file, the ConfigurationManager and this menu all edit the same values.

### F3: Item Spawner

Same size and layout as the F2 menu. A dedicated item menu with:

- An item ID text field and an amount field.
- A Give Item button that adds the item to the player inventory (drops on the ground if there is no room).
- The full item list sorted alphabetically with a search box, as a single vertical list. Clicking an item fills in its ID.

Item IDs can also be found in the `ItemLog.log` file in the mod config folder.

### F4: Enemy Spawner

Same size as the other menus. A dedicated character menu with:

- A `Spawn on saved position` toggle. When enabled, the character spawns at the position you saved with the Save Cursor Position key (default Shift + F4) instead of at a random spot around the player.
- The `Save Cursor Position` hotkey editor is shown right in this window, above the character ID field, with a Save now button next to the saved position display when the toggle is on.
- A character ID text field and a Spawn button.
- A quick spawn grid of common enemies. Clicking a name spawns it right away.

The quick spawn grid only shows prefabs that carry a `Character` component, since those are the ones that can be spawned this way. Spawns at the saved position use the same setup as the game's own spawner (waypoints, save tracking).

The spawn feature also exists as config options in the `Cheats` section (`Spawn Character with Name` and `Spawn Character`), for people who do not use the in-game menu. The Cheats section is edited in the config file or with the ConfigurationManager, it is not shown in the F2 menu.

### F5: Player Effect Manager

600px wide and 15% taller than the standard menus, so all effect rows fit without scrollbars. A menu listing every effect type in the game:

- Each row has duration, modifier and interval fields plus Apply and Remove buttons.
- Active effects are marked in green.
- A Remove All button clears every effect from the player.

Duration `0` means the effect never expires (a duration of 0 is permanent by design, this is how the game treats it). What the modifier does depends on the effect type, for example `speed` with modifier `2` doubles movement speed. The Remove button removes the effect entirely; setting duration to 0 keeps it forever instead.

Effects applied from this menu are also covered by the mod's `Effects` config section, which offers the same Apply/Remove toggles as config options (`Effect Type`, `Effect Duration`, `Effect Modifier`, `Effect Interval`, `Apply Effect`, `Remove Effect`, `Remove All Effects`).

### F6: Custom Data

Two separate windows so they can be moved and resized independently. The defaults are laid out dynamically: the Custom Data window takes 45% of the screen height anchored top left, and the Custom Data Editor fills the remaining space from where the file window ends to the screen edge minus 15% on all sides.

- The Custom Data window lists the JSON files the mod loads: Custom Items, Custom Crafting Recipes, Custom Characters, Custom Character Effects, Custom Random Inventories and Custom Loot.
- Clicking a file loads it into the Custom Data Editor window as a structured editor, not raw text. The left side lists the top level keys of the file (item IDs, character names, etc.) as left-aligned buttons so long names stay readable, clicking one opens its properties on the right. Each property is edited with the right control for its type: toggles for booleans, text fields for numbers and strings.
- New top level keys can be added with the Add button, and each file type gets a sensible template for its new keys (items get name/description, characters get health/speed/attacks, loot gets enabled/replace/items, etc.). A selected key can be deleted.
- For Custom Items, the sidebar shows an "Available keys" picker (35% of the sidebar height) listing every known item property that is not in the selected item yet, so any wiki property can be added with one click.
- Special nested lists get a sub-picker instead of raw JSON text: Custom Loot `items`, Custom Random Inventories `presets`, Custom Characters `Attacks` and Custom Crafting Recipes `requirements`. The sub-picker shows each entry as editable rows (item ID, min/max amount, chance for loot and random inventories; damage and barricade damage for attacks; item and amount for requirements) with add and remove buttons.
- The sub-picker stays open when you switch items in the sidebar: it re-targets to the newly selected key, keeping the same property (items, presets, Attacks, requirements) open on the new item.
- Save writes the file, Reload re-reads it from disk.

These are the same files as the `Customs` folder, so this is an in-game alternative to editing them with a text editor.

### F7: UI Manager

Lists every window (Customizer, Item Spawner, Enemy Spawner, Effect Manager, Custom Data Files, Custom Data Editor, UI Manager, and the three inventory editor windows) with X, Y, width and height text fields, Apply, and Reset. Reset All restores every window to its default position and size.

### F8: Inventory Editor

Opens four windows, all centered but separate so they can be moved and resized individually:

- Left: Hotbar.
- Center: Player Inventory.
- Right: Open Container (any drawer, cabinet, corpse or trader inventory you currently have open).
- Bottom: Item Quickpick, a wide bar that takes up the remaining screen height. It lists every item with a search box; clicking an item inserts its ID into the selected slot editor's item field.

Each inventory window lists every slot with its item ID and amount. Clicking a slot selects it and opens a small editor below the list where you can set a new item ID and amount, clear the slot, or close the editor. The + Slot and - Slot buttons add or remove slots from that inventory. All changes are applied live to the inventory and its UI.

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
