## Effects Configuration

This section of the mod allows for customization of character effects.

You can modify effects by editing the `BepInEx/config/amione.DarkwoodCustomizer/Customs/CustomCharacterEffects.json` file.

#### `Enable Section`
- **Description**: Enables or disables the character effects customization section.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: Set this to `true` to activate custom effect modifications. If disabled, the game will use the default effects without applying any custom changes.

#### `Note`

- **Description**: A reminder with important information about character effects.
- **Type**: `String`
- **Default Value**: `ReadMePlease`
- **Explanation**: This is a special note advising caution when modifying character effects. After launching a save, the `CustomCharacterEffects.json` file is automatically generated and updated as you obtain new effects. Avoid manually adding effects that are not normally assigned, as this may cause errors in how the game applies or saves effect data.
- **Saving Behavior**: Effects are written into your custom config as you acquire them.
