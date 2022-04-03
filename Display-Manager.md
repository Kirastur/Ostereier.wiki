# Overview
The Display Manager is responsible for placing and removing the visible part on an egg into the world. This can be:
* An Item (ItemStack)
* A Block
* A Living Entirty (animal)
* A HeliumBalloon Falling Block
* A Custom element

The type is determined by the _mode_ parameter of the ConfigEgg. It handles the special treatment for _Custom Heads_ also.

# API-functions
The Display Manager is mainy used by the [[Editor Manager]] and the [[Game Manager]]. If does only expose a limited set if functions towards the API.

## findSpawnpointCoordinate
    public Coordinate findSpawnpointCoordinate(Entity entity)
If you have a Minecraft _Entity_ as your egg (e.g. an Animal or a Falling Block), it can move away from the spawnpoint. But for the Editor and Game, you need the spanpoint information to perform actions on the egg, e.g. to collect it. With this function you can get it. The result is _null_ if the given entity does not belong to any egg.

# Custom DisplayEggs
To use your own drawing mechanismn, you must set the _mode_ to _CUSTOM_. Then the Display Manager sends an [[OstereierCustomDrawEggEvent]] to let you create your own implementation of the [[DisplayEgg]] interface.