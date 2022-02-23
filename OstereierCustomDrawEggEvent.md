# Overview
This event is sent if an egg should be drawn which _mode_ is set to _CUSTOM_ in the ConfigEgg object (see eggs.yml file). The event must return a [[DisplayEgg]] objects which implements the real drawing functions.

# OstereierCustomDrawEggEvent Class
### getWorld
    public World getWorld()
Get the world where the egg should be drawn.

### getCoordinate
    public Coordinate getCoordinate()
Get the [[Coordinate]] where the egg should be drawn.

### getConfigEgg
    public ConfigEgg getConfigEgg()
Get the definition of the egg which should be drawn.

### setDisplayEgg
    public void setDisplayEgg(DisplayEgg newDisplayEgg)
Set the [[DisplayEgg]] object which is responsible for drawing the egg.

### hasDisplayEgg
    public boolean hasDisplayEgg()
Returns true if an DisplayEgg object was already set (e.g. by another event handler).

