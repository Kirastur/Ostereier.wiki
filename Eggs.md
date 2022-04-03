# Overview
Eggs are the collectable item in this game. You can use the editor to place the eggs on different spawnpoints. Then you start the game, this will randomly spawn the eggs, so the player can collect them. The plugin takes care about respawning and the respawn rate.

There can be different types of eggs, all with a different paintings and rewards. They are defined in the **eggs.yml** file. This file contains an unordered list of egg definitions. Internally the eggs are identified by their configration section name.

# Parameters
## mode
    mode: ITEM | BLOCK | ANIMAL | BALLOON | CUSTOM |
_Default: ITEM_

Define in which way the egg should be drawn. This can be:
* **ITEM**: Is a collectable ItemStack (a "drop")
* **BLOCK**: Is a block on the map
* **ANIMAL**: Is a Living Entiry (e.g. a rabbit)
* **BALLOON**: A HeliumBalloon template. See the [[HeliumBalloon]] integeration page for more information
* **CUSTOM**: Is custom object where a 3rd party plugin is responsible for drawing the egg

## material
    material: <material>
_Needed for: ITEM, BLOCK and Custom-Heads_

Define the material of the egg, e.g. `EGG`, `CAT_SPAWN_EGG` or `DRAGON_EGG`. Please see the [Spigot Material Documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for a list of materials. Odd materials like AIR, WATER and LAVA are not allowed. Please be carefull when you select a material with a special treatment, e.g. hopper.

**Note:** Set the material to _PLAYER_HEAD_ to enable the [[Custom Heads]] feature.

**Note:** The _safeMode_ (which limits the allowed materials to eggs) is removed in Verison 1.5

## animal
    animal: <String>
_Needed for: ANIMAL_

Define the EnitiyType of the animal. Please see the [Spigot EntityType Documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) for a list on available Entiries. Only _Living Entiries_ like Rabbits or Chickens are allowed. If you select a _Monster_ here, it will automatically switched to _passive_, so it will not attack the players. If you want to have more control about the spawned animal (e.g. to spawn a Killerkarnickel), you must use the API and hook into the [[OstereierRefineAnimalEvent]].

## head
    head: <String>
_Needed for: Custom Heads (ITEM or BLOCK)_

The name of the head as defined in the heads.yml file. See [[heads]] for more information.

## balloon
    balloon: <String>
_Needed for: BALLOON_

The name of the HeliumBaloon template. See [[balloons]].

## rewardAmount
    rewardAmount: <Integer>
_Default: 0_

Define the number of points the player earns when he collect this egg. Only positive integers are allowed here.

**Important**: The default value is zero, so you *MUST* set this parameter if you want to reward the player.

## rewardCurrency
    rewardCurrency: <String>
_Default: <Value from the "defaultRewardCurrencyName" configuration parameter>_

The plugin supports multiple currencies. Here you can define the currency of the _rewardAmount_ points.

## pickupSound
    pickupSound: <Minecraft Sound Name>
_Default: (none)_

Define the sound which should be playerd to the player when he picks up the egg. Must be a valid minecraft sound name. Please see [Spigot Sound Documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) for a list of valid sound names.

## custom
    custom: <String>
A string you can use for additional information if you build your own integration. 

# Example
The following example describes a cat spawn egg called "demo1" which rewards the player with one point in the default currency:

    demo1:
        material: CAT_SPAWN_EGG
        rewardAmount: 1
        pickupSound: ENTITY_ITEM_PICKUP

