## Effects Configuration

This section of the mod allows for customization of character effects.

In the in-game UI the `Enable Section` toggle and the note are shown in the `Custom Character Effects` window of the custom data editor (F6), above the Save and Reload buttons. Applying and removing effects on the player is done in the effect manager (F5).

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

#### `Effect Type`
- **Description**: Specifies which effect the buttons below apply or remove.
- **Type**: `String`
- **Default Value**: `speed`
- **Example Value**: `strength`, `nightVision`, `invulnerability`
- **Explanation**: Any `CharacterEffectType` enum name works. Common ones: `speed`, `strength`, `endurance`, `armor`, `nightVision`, `thirdEye`, `poison`, `bleeding`, `burn`, `invulnerability`, `runner`, `moth`, `ninja`, `shadowWard`.

#### `Effect Duration`
- **Description**: Duration of the effect in seconds.
- **Type**: `Float`
- **Default Value**: `60`
- **Example Value**: `0` or `120`
- **Explanation**: How long the applied effect lasts. `0` means the effect is permanent (it never expires on its own).

#### `Effect Modifier`
- **Description**: Strength of the effect.
- **Type**: `Float`
- **Default Value**: `1`
- **Example Value**: `2` or `0.5`
- **Explanation**: What the modifier does depends on the effect type. For example `speed` with modifier `2` doubles movement speed, `armor` with modifier `0.5` halves incoming damage.

#### `Effect Interval`
- **Description**: Tick interval of the effect in seconds.
- **Type**: `Float`
- **Default Value**: `0`
- **Example Value**: `1`
- **Explanation**: Used by effects that tick over time, such as `poison` and `bleeding`. `0` uses the default behavior.

#### `Apply Effect`
- **Description**: Toggle that applies the configured effect to the player.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to apply the effect specified above to the player. The toggle resets back to `false` after applying, and the result is logged to the BepInEx log. Requires the `Enable Section` toggle to be on.

#### `Remove Effect`
- **Description**: Toggle that removes the configured effect type from the player.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to remove the effect type specified above from the player. The toggle resets back to `false` after removing.

#### `Remove All Effects`
- **Description**: Toggle that removes every effect from the player.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to remove all active effects from the player. The toggle resets back to `false` after removing.
