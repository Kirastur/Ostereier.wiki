# Overview
In normal operation mode the spawnpoints are bound to a specific word. This means, an egg placed in the world "world" will never spawn in the world "world_the_end". 

But if you plan to implement the easteregg hunt as an instantiated minigame with multiple parallel worlds running the same map, the world-binding of spawnpoints is not very helpfull.

To overcome this, we have implemented the _multiworld_ feature. You can enable this featue by settung the _multiWorld_ parameter to _true_ in the startup section of the plugin's config.yml file. (Note: This parameter is only read at startup, not on reload).

If multiworld is enabled, the world-information of the spawnpoints are ignored. This means an egg can spawn at any world where the game is currently started, regardless of the world where the egg was placed with the editor. 

Every world has its own [[Bunny]], so the egg distribution in a given world is completely independent from the other worlds. So the eggs spawning in one world are the same regardless if you run one, two or thirty instances of the map.

**Limitation**: In Editor-Mode, all eggs must be placed in the same word (it doesn't care which world it is, but it must be only one).

_We suggest to have a look at https://www.spigotmc.org/resources/advanced-slimeworldmanager.87209/ for an efficient way to handle multiple instances of a map._
