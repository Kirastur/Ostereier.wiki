# Overview
This is an informational event and send when a player pickups an egg. You can use this event e.g. to increment counters or stop the game when the first player has collected a given amount of eggs. You can cancel this event to prevent the player from collecting the egg.

# OstereierEggPickupEvent Class
### getWorld
    public World getWorld()
Get the world where the egg was collected.

### getCoordinate
    public Coordinate getCoordinate()
Get the [[Coordinate]] of the egg which was collected.

### getConfigEgg
    public ConfigEgg getConfigEgg()
Get the configuration (definition) of the egg which was collected.

### getPlayer
    public Player getPlayer()
Get the player who has collected the egg.
