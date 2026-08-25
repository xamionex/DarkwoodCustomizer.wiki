**If you discover any information regarding the untested variables, please [leave a comment here](https://github.com/xamionex/DarkwoodCustomizer/discussions/21).**

## Tested Variables
* **iconType**: *string* - Changes the item's icon to another one (requires item ID).
* **fireMode**: *string* - Modifies the fire mode of a weapon (options include semi, burst, fullauto/auto, single).
* **hasAmmo**: *bool* - Indicates whether the item requires ammunition.
* **canBeReloaded**: *bool* - Specifies if the item can be reloaded.
* **ammoReloadType**: *string* - Defines the reload type (either magazine or clip; magazine provides a full reload, while clip uses one item to replenish one bullet).
* **hasDurability**: *bool* - States whether the item has durability.
* **maxDurability**: *int* - Sets the maximum durability of the item.
* **ignoreDurabilityInValue**: *bool* - Indicates if the item's durability is ignored when selling.
* **repairable**: *bool* - Specifies if the item can be repaired.
* **flamethrowerdrag**: *float* - Applies only to flamethrowers.
* **flamethrowercontactDamage**: *int* - Applies only to flamethrowers.
* **flamethrowerBurnDamage**: *float* - Applies only to flamethrowers, changes the burn damage per tick.
* **damage**: *int* - Indicates the damage output of the item.
* **clipSize**: *int* - Defines the maximum ammo capacity for the weapon.
* **value**: *int* - Represents the item's selling price.
* **maxAmount**: *int* - Sets the maximum stackable amount.
* **stackable**: *bool* - Indicates whether the item can be stacked in inventory.
* **ExpValue**: *int* - Amount of experience gained when the item is used.
* **IsExpItem**: *bool* - Indicates if the item can be used for cooking.
* **ammoType**: *string* - Specifies the type of ammo used (requires item ID).
* **aimDontSlow**: *bool* - *untested* - Likely allows normal aiming and movement.
* **aimFOV**: *float* - *untested* - Possibly changes the field of view when aiming.
* **fireRate**: *int* - *untested* - Likely adjusts the firing rate of the weapon.
* **InfiniteDurability**: *bool* - When true, the item never loses durability (prevents durability drain from applying).
* **requirements**: *object* - Lists the items required for repairs, format: `{ "itemId": amount }`. The amount is the durability amount for items with durability, otherwise the item count.
* **rottenItem**: *string* - Item ID the item rots into (used by mushrooms).
* **rottenItemMaxAmount**: *int* - Max stack amount of the rotten item.
* **rottenItemStackable**: *bool* - Whether the rotten item can be stacked.
* **rottenItemValue**: *int* - Selling price of the rotten item.
* **rottenItemExpValue**: *int* - Experience awarded by the rotten item.

## Untested Variables
* **activateSound**: *data*
* **addsHotbarSlot**: *bool*
* **addsInventorySlot**: *bool*
* **addSlotAmount**: *int*
* **addsPoisonImmunity**: *bool*
* **aimFinishedFrame**: *int*
* **aimReturnSound**: *data*
* **aimSound**: *data*
* **aniLibrary**: *data*
* **armorValue**: *int*
* **attack2Sound**: *data*
* **attackDoesNotInterrupt**: *bool*
* **attackSound**: *data*
* **attackSoundRange**: *float*
* **barricadeDamageDurabilityDrain**: *int*
* **burstAmount**: *int*
* **canAttackFrame**: *int*
* **canBeAimed**: *bool*
* **canBePlaced**: *bool*
* **canCutInHalf**: *bool*
* **canResumeAim**: *bool*
* **damageDurabilityDrain**: *int*
* **deactivateSound**: *data*
* **destroySound**: *data*
* **dontRemoveOnUse**: *bool*
* **dropOnReleaseAim**: *bool*
* **durabilityDrain**: *float*
* **durabilityRegeneration**: *float*
* **emptyClipSound**: *data*
* **examinable**: *bool*
* **getSound**: *data*
* **givesLife**: *bool*
* **givesSkillSlot**: *bool*
* **hideSound**: *data*
* **isAmmo**: *bool*
* **isArmor**: *bool*
* **isFirearm**: *bool*
* **isFlashlight**: *bool*
* **isImportantItem**: *bool*
* **isMap**: *bool*
* **isMelee**: *bool*
* **isNaturalLight**: *bool*
* **isRepairKit**: *bool*
* **isThrowable**: *bool*
* **isWorkbenchUpgrade**: *bool*
* **maxAim**: *float*
* **minAim**: *float*
* **needsToBeOnHotbar**: *bool*
* **nightVision**: *bool*
* **noMuzzleFlash**: *bool*
* **notUseableWhenAiming**: *bool*
* **onBrokenText**: *data*
* **placeOnUse**: *bool*
* **projectileAmount**: *int*
* **protectsFromShadows**: *bool*
* **recoilAmount**: *float*
* **recoverableAfterThrown**: *bool*
* **regeneratesWhenInactive**: *bool*
* **reloadSound**: *data*
* **specialBarricadeDamage**: *int*
* **specialBarricadeDamageDurabilityDrain**: *int*
* **specialDamage**: *int*
* **specialDamageDurabilityDrain**: *int*
* **spillsLiquid**: *bool*
* **stacksDurability**: *bool*
* **staminaAttackDrain**: *float*
* **staminaSpecialAttackDrain**: *float*
* **takesDamageOnPlayerHit**: *bool*
* **zoom**: *float*