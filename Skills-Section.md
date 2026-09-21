### Skills Configuration

The skills section allows you to manually enable or disable specific positive and negative traits. **Important:** Enabling `Enable modification of skills` will disable all skills by default. You must then individually turn on the skills you want.

In the F2 menu all skill tiers are shown together in a single `Skills` tab. The master switch and the README are the casual group, and below the divider every tier keeps its own title (for example `Skills - Tier 1 - Positive`).

#### `Enable modification of skills`
- **Description**: Master switch for the skills system.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set to `true` to take control of skill assignment. All skills will be removed initially, and you need to enable each desired skill using the options below. **Requires save reload** to take effect.

> **Note**: You *must* reload your save for skill changes to apply.

#### `Skills - Tier 1 - Positive`
- **`Enable Eagle Eye`**: Lets you see farther.
- **`Enable Moth`**: Heal by standing next to electric light.
- **`Enable Navigator`**: Learn your current location on the map.
- **`Enable Mushroom Healing`**: Heal by eating mushrooms.

#### `Skills - Tier 2 - Positive`
- **`Enable Acid Blood`**: Your blood hurts enemies.
- **`Enable Third Eye`**: See all around you for about a minute.
- **`Enable Runner`**: Run without losing stamina for a short time.

#### `Skills - Tier 3 - Positive`
- **`Enable Careful Step`**: Prevents you from triggering traps once a day.
- **`Enable Appetite`**: Restore health by eating wood.
- **`Enable Scream`**: Scare off nearby enemies once a day.

#### `Skills - Tier 4 - Positive`
- **`Enable Adrenaline`**: Deal double melee damage when close to death.
- **`Enable Vitality`**: Increases your vitality.
- **`Enable Chameleon`**: Become invisible to enemies when staying still.

#### `Skills - Tier 1 - Negative`
- **`Enable Shadows`**: Staying in dark areas at night can be dangerous.

#### `Skills - Tier 2 - Negative`
- **`Enable Poison Vulnerability`**: Increased vulnerability to poison.
- **`Enable Fearful`**: Sight gets worse when receiving damage.
- **`Enable Weak Lungs`**: Longer recovery after exhausting yourself.
- **`Enable Weakness`**: Deal less damage when stamina is low.

#### `Skills - Tier 3 - Negative`
- **`Enable Weak Regeneration`**: Healing items are less effective.
- **`Enable Shaky Hands`**: Decreased accuracy.

All skill options are of type `Boolean` with default value `false`. Set any to `true` to add that trait to your character.
