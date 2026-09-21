## Defenses Configuration

This section of the mod lets you modify barricades (windows and doors) and traps (bear traps and chain traps). Most options take effect without a save reload; exceptions are noted below.

#### `Enable Section`
- **Description**: Enables or disables the defenses modification section of the mod.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Set this to `true` to activate the defenses options below. If disabled, all options in this section will be ignored.

#### `Enable Debug Logs`
- **Description**: Logs original and modified values for barricades and traps.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: Useful to verify that the section is applying your values. Look for `[Defenses]` entries in the BepInEx log.

### Barricades

#### `Barricade Health Modification`
- **Description**: Enables the barricade health multiplier.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, the `Barricade Health Multiplier` below is applied to barricaded windows and doors. Applies to new barricades, and to existing ones on the next save load.

#### `Barricade Health Multiplier`
- **Description**: Multiplies the max health of barricades (windows and doors).
- **Type**: `Single`
- **Default Value**: `1`
- **Example Value**: `2` (double health) or `0.5` (half health)
- **Explanation**: `1` is the default, `2` doubles the health, `0.5` halves it. Only applies to new barricades, or existing ones on the next save load.

#### `Enable Barricade Healing`
- **Description**: Heals damaged barricades over time.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, all barricaded windows and doors slowly recover health based on the two options below.

#### `Barricade Heal Interval`
- **Description**: Seconds between each barricade heal tick.
- **Type**: `Single`
- **Default Value**: `5`
- **Example Value**: `2`
- **Explanation**: Lower values heal more often, higher values heal less often.

#### `Barricade Heal Percent`
- **Description**: How much of the max barricade health is healed per tick.
- **Type**: `Single`
- **Default Value**: `5`
- **Example Value**: `10`
- **Explanation**: A percentage of the barricade's maximum health, so bigger barricades heal faster in absolute terms.

#### `Only Player Can Damage Barricades`
- **Description**: Stops enemies from damaging barricades.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, only the player can damage barricaded windows and doors. Explosions are also blocked.

### Beartraps

#### `BearTrap Recovery`
- **Description**: Enables the recovery option for bear traps.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: Set to `true` to allow bear traps to be recovered when disarmed. Moved here from the Items section in 1.7.2.

#### `BearTrap Recover Items`
- **Description**: Determines what items are received upon disarming a bear trap.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: 
  - **`false`**: Disarming a bear trap gives back a bear trap.
  - **`true`**: Disarming a bear trap gives 3 scrap metal instead.

#### `Enable BearTrap Damage Modification`
- **Description**: Enables the beartrap damage override.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, the `BearTrap Damage` value is applied to beartraps (and mutated traps). Setting the damage to `0` makes them deal no damage.

#### `BearTrap Damage`
- **Description**: Damage dealt by beartraps (and mutated traps) when they trigger.
- **Type**: `Int32`
- **Default Value**: `0`
- **Example Value**: `50`
- **Explanation**: Only applies when the beartrap damage modification is enabled above.

#### `BearTrap Auto Recharge`
- **Description**: Lets triggered beartraps reset themselves.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, a triggered beartrap (or mutated trap) resets itself after the configured time so it can trap again. The trap stays in the world in its triggered state until it recharges.

#### `BearTrap Recharge Time`
- **Description**: Seconds before a triggered beartrap resets itself.
- **Type**: `Single`
- **Default Value**: `30`
- **Example Value**: `10`
- **Explanation**: Only applies when the beartrap auto recharge is enabled above.

### Chaintraps

#### `ChainTrap Recovery`
- **Description**: Enables the recovery option for chain traps.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: Set to `true` to allow chain traps to be recovered when disarmed. Moved here from the Items section in 1.7.2.

#### `ChainTrap Recover Items`
- **Description**: Determines what items are received upon disarming a chain trap.
- **Type**: `Boolean`
- **Default Value**: `true`
- **Example Value**: `false`
- **Explanation**: 
  - **`false`**: Disarming a chain trap gives back a chain trap.
  - **`true`**: Disarming a chain trap gives 2 scrap metal instead.

#### `Enable ChainTrap Damage Modification`
- **Description**: Enables the chaintrap damage override.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, the `ChainTrap Damage` value is applied to chaintraps. Setting the damage to `0` makes them deal no damage.

#### `ChainTrap Damage`
- **Description**: Damage dealt by chaintraps when they trigger.
- **Type**: `Int32`
- **Default Value**: `0`
- **Example Value**: `50`
- **Explanation**: Only applies when the chaintrap damage modification is enabled above.

#### `ChainTrap Auto Recharge`
- **Description**: Lets triggered chaintraps reset themselves.
- **Type**: `Boolean`
- **Default Value**: `false`
- **Example Value**: `true`
- **Explanation**: When enabled, a triggered chaintrap resets itself after the configured time so it can trap again. The trap stays in the world in its triggered state until it recharges.

#### `ChainTrap Recharge Time`
- **Description**: Seconds before a triggered chaintrap resets itself.
- **Type**: `Single`
- **Default Value**: `30`
- **Example Value**: `10`
- **Explanation**: Only applies when the chaintrap auto recharge is enabled.
