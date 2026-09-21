## Characters Configuration

This section of the mod allows for customization of character behaviors.

In the in-game UI the `Enable Section` toggle and the note are shown in the `Custom Characters` window of the custom data editor (F6), above the Save and Reload buttons.

You can modify characters by editing the `BepInEx/config/amione.DarkwoodCustomizer/Customs/CustomCharacters.json` file.

#### `Enable Section`
- **Description**: Enables or disables the character customization section.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to activate character customization. If disabled, the game will use default character settings.

#### `Note`
- **Description**: A reminder with important information about character customization.
- **Type**: `String`
- **Default Value**: `ReadMePlease`
- **Explanation**: This is a special note advising caution when modifying character attacks. After launching a save, the `CustomCharacters.json` file is generated. Be careful not to add more attacks than those provided by default, as this can cause an indexing error that cancels damage modification. 
- **Barricade Damage Warning**: `BarricadeDamage` cannot be loaded if the value is set to `0`. If the mod cannot read the barricade damage for a character, it will automatically assign a value of `0`. This ensures that characters, such as dogs, can still deal damage to barricades even if there's an issue with reading the data.
