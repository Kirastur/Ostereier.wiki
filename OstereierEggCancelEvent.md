# Overview
This is an informational event and sent when an egg disappears from the world map without beeing collected by a player. Each egg has an integrated lifetime, if this time has passed without beeing collected, the egg gets removed by the Game Manager (perhaps it is on a place where the players are not finding it, or they cannot reach it).

# OstereierEggCancelEvent Class
### getWorld
    public World getWorld()
Get the world from which the egg was removed.

### getCoordinate
    public Coordinate getCoordinate()
Get the [[Coordinate]] from which the egg was removed.

### getConfigEgg
    public ConfigEgg getConfigEgg()
Get the configuration (definition) of the egg which was removed.
