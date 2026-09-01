**If you discover any information regarding the untested variables, please [leave a comment here](https://github.com/xamionex/DarkwoodCustomizer/discussions/21).**

## Tested Variables
* **name**: *string* - The display name of the item in the game.
* **description**: *string* - A brief description of what the item is.
* **iconType**: *string* - The item's icon, requires an item ID.
* **fireMode**: *string* - The fire mode of a weapon: semi, burst, fullauto/auto, or single.
* **hasAmmo**: *bool* - Whether the item requires ammunition.
* **canBeReloaded**: *bool* - Whether the item can be reloaded.
* **ammoReloadType**: *string* - The reload type: magazine reloads the whole clip, single uses one item per bullet.
* **ammoType**: *string* - The type of ammo the item uses, requires an item ID.
* **hasDurability**: *bool* - Whether the item has durability.
* **maxDurability**: *int* - The maximum durability of the item.
* **ignoreDurabilityInValue**: *bool* - Whether durability is ignored when selling the item.
* **repairable**: *bool* - Whether the item can be repaired.
* **flamethrowerdrag**: *float* - The drag of the flamethrower's rigidbody, only applies to flamethrowers.
* **flamethrowercontactDamage**: *int* - The contact damage of the flamethrower's flame, only applies to flamethrowers.
* **flamethrowerBurnDamage**: *float* - The burn damage per tick of the flamethrower, only applies to flamethrowers.
* **damage**: *int* - The damage output of the item.
* **clipSize**: *int* - The maximum ammo capacity of the weapon.
* **value**: *int* - The item's selling price.
* **maxAmount**: *int* - The maximum stack amount of the item.
* **stackable**: *bool* - Whether the item can be stacked in inventory.
* **isStackable**: *bool* - Whether the item can be stacked in inventory.
* **ExpValue**: *int* - The amount of experience gained when the item is used.
* **IsExpItem**: *bool* - Whether the item can be used for cooking.
* **InfiniteAmmo**: *bool* - When true, the item never runs out of ammo.
* **InfiniteDurability**: *bool* - When true, the item never loses durability.
* **drainDurabilityOnShot**: *bool* - Whether firing drains durability.
* **drainAmmoOnShot**: *bool* - Whether firing drains ammo.
* **aimDontSlow**: *bool* - Whether aiming does not slow the player down.
* **aimFOV**: *float* - The field of view while aiming.
* **fireRate**: *int* - The firing rate of the weapon.
* **requirements**: *object* - The items required to repair the item, format: `{ "itemId": amount }`. The amount is the durability amount for items with durability, otherwise the item count.
* **rottenItem**: *string* - The item ID the item rots into, used by mushrooms.
* **rottenItemMaxAmount**: *int* - The max stack amount of the rotten item.
* **rottenItemStackable**: *bool* - Whether the rotten item can be stacked.
* **rottenItemValue**: *int* - The selling price of the rotten item.
* **rottenItemExpValue**: *int* - The experience awarded by the rotten item.
* **rottenItemIsExpItem**: *bool* - Whether the rotten item can be used for cooking.

## Other Variables
* **activateSound**: *string* - The sound played when the item is activated.
* **addsHotbarSlot**: *bool* - Whether the item adds a hotbar slot.
* **addsInventorySlot**: *bool* - Whether the item adds an inventory slot.
* **addSlotAmount**: *int* - The number of slots added when the item is picked up.
* **addsPoisonImmunity**: *bool* - Whether the item grants poison immunity.
* **aimFinishedFrame**: *int* - The animation frame at which aiming finishes.
* **aimReturnSound**: *string* - The sound played when the player stops aiming.
* **aimSound**: *string* - The sound played when the player starts aiming.
* **aniLibrary**: *string* - The animation library used by the item.
* **armorValue**: *int* - The armor value of the item.
* **attack2Sound**: *string* - The sound played for the second attack.
* **attackDoesNotInterrupt**: *bool* - Whether the attack does not interrupt the player.
* **attackSound**: *string* - The sound played when attacking.
* **attackSoundRange**: *float* - The range at which the attack sound is heard.
* **barricadeDamageDurabilityDrain**: *int* - The durability drained when dealing barricade damage.
* **burstAmount**: *int* - The number of shots in a burst.
* **canAttackFrame**: *int* - The animation frame at which the attack can happen.
* **canBeAimed**: *bool* - Whether the item can be aimed.
* **canBePlaced**: *bool* - Whether the item can be placed in the world.
* **canCutInHalf**: *bool* - Whether the item can cut enemies in half.
* **canResumeAim**: *bool* - Whether aiming can be resumed after releasing the aim button.
* **damageDurabilityDrain**: *int* - The durability drained when dealing damage.
* **deactivateSound**: *string* - The sound played when the item is deactivated.
* **destroySound**: *string* - The sound played when the item is destroyed.
* **dontRemoveOnUse**: *bool* - Whether the item is not removed from inventory when used.
* **dropOnReleaseAim**: *bool* - Whether the item is dropped when the player releases the aim button.
* **durabilityDrain**: *float* - The durability drained per use.
* **durabilityRegeneration**: *float* - The durability regenerated over time.
* **emptyClipSound**: *string* - The sound played when the clip is empty.
* **examinable**: *bool* - Whether the item can be examined.
* **getSound**: *string* - The sound played when the item is picked up.
* **givesLife**: *bool* - Whether using the item restores health.
* **givesSkillSlot**: *bool* - Whether the item gives a skill slot.
* **hideSound**: *string* - The sound played when the item is hidden.
* **isAmmo**: *bool* - Whether the item is ammunition.
* **isArmor**: *bool* - Whether the item is armor.
* **isFirearm**: *bool* - Whether the item is a firearm.
* **isFlashlight**: *bool* - Whether the item is a flashlight.
* **isImportantItem**: *bool* - Whether the wolf will not steal the item.
* **isMap**: *bool* - Whether the item is a map.
* **isMelee**: *bool* - Whether the item is a melee weapon.
* **isNaturalLight**: *bool* - Whether the item emits natural light.
* **isRepairKit**: *bool* - Whether the item is a repair kit.
* **isThrowable**: *bool* - Whether the item can be thrown.
* **isWorkbenchUpgrade**: *bool* - Whether the item is a workbench upgrade.
* **maxAim**: *float* - The maximum aim distance.
* **minAim**: *float* - The minimum aim distance.
* **needsToBeOnHotbar**: *bool* - Whether the item needs to be on the hotbar to be used.
* **nightVision**: *bool* - Whether the item grants night vision.
* **noMuzzleFlash**: *bool* - Whether the weapon has no muzzle flash.
* **notUseableWhenAiming**: *bool* - Whether the item cannot be used while aiming.
* **onBrokenText**: *string* - The message shown when the item breaks.
* **placeOnUse**: *bool* - Whether the item is placed in the world when used.
* **projectileAmount**: *int* - The number of projectiles fired per shot.
* **protectsFromShadows**: *bool* - Whether the item protects the player from shadows.
* **recoilAmount**: *float* - The recoil of the weapon.
* **recoverableAfterThrown**: *bool* - Whether the item can be recovered after being thrown.
* **regeneratesWhenInactive**: *bool* - Whether durability regenerates while the item is not in use.
* **reloadSound**: *string* - The sound played when reloading.
* **specialBarricadeDamage**: *int* - The barricade damage of the special attack.
* **specialBarricadeDamageDurabilityDrain**: *int* - The durability drained when dealing special barricade damage.
* **specialDamage**: *int* - The damage of the special attack.
* **specialDamageDurabilityDrain**: *int* - The durability drained when dealing special damage.
* **spillsLiquid**: *bool* - Whether the item spills liquid when aimed.
* **stacksDurability**: *bool* - Whether durability stacks with the stack amount.
* **staminaAttackDrain**: *float* - The stamina drained per attack.
* **staminaSpecialAttackDrain**: *float* - The stamina drained per special attack.
* **takesDamageOnPlayerHit**: *bool* - Whether the item takes damage when the player is hit.
* **zoom**: *float* - The zoom level while aiming.
