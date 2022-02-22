# Overview
The DisplayEgg interface is responsible for drawing an egg in the word map. Per default, an egg can be a block or an item. But you can implement your own objects (e.g. animals or banners) by implementing a custom implementation of this interface. This display mechanism is used for both, Editor-Mode and Game-Mode.

# public interface DisplayEgg
### getWorld
public World getWorld();
Must return the world the egg is placed in. Normally the world is set during object creation and will not change.

## getCoordinate
    public Coordinate getCoordinate();
Must return the [[Coordinate]] where the egg is placed. Normally the Coordinate is set during object creation and will not change.

### getConfigEgg
    public ConfigEgg getConfigEgg();
Must return the ConfigEgg object associated with this DisplayEgg. Normally the ConfigEgg  is set during object creation and will not change.

### getUUID
    public UUID getUUID();
Some eggs can move around (perhaps you will implement an animal as egg), so you can tag the entity (or whatever) to idetifiy it later. E.g. you can use persistent data and write a UUID to the element. If your implenentation of DisplayEgg does not use this mechanism, you can return _null_ here. Otherwise generate the UUID during object creation with _UUID.randomUUID()_

### draw
    public void draw(boolean isEditor, boolean collectable);
Draw the egg, e.g. place the egg-block into the word map, or spawn an entity.

If _isEditor_ is _true_, the egg is drawn for editor-mode, so you can add or remove different special effects for edit and game.

If collectable is _false_, a scheduler takes care that no player can pickup the item. This is normaly way except in GameMode if the _collectUsingPlayerPickupItem_ collect-method is active in the _game_ section of the plugin's configuration file.

### undraw
     public void undraw();
Remove the drawn egg from the world map.

### keepAlive
    public void keepAlive();
This function is called every second. You can use it to reset or trigger some internal counters. Otherwiese ignore.

# public abstract class DisplayEggSimple implements DisplayEgg

protected DisplayEggSimple(World world, Coordinate coordinate, ConfigEgg configEgg, UUID uuid)
protected void backupTarget()
protected void restoreTarget()
protected void drawBaseplate()
protected void undrawBaseplate()

@Override
public World getWorld()

@Override
public Coordinate getCoordinate()

@Override
public ConfigEgg getConfigEgg()

@Override
public UUID getUUID()

