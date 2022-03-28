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

### hasEntity
    public boolean hasEntity(Entity entity);
Check if the given Minecraft entity is part of this egg.

### keepAlive
    public void keepAlive();
This function is called every second. You can use it to reset or trigger some internal counters. Otherwiese ignore.

# public abstract class DisplayEggSimple implements DisplayEgg
To help you dealing with the DisplayEgg interface we have build a simple class on top of it. So you don't need to setup basic stuff again and can focus on the business logic.

The following function of the DisplayEgg interface are completely handled by the DisplayEggSimple object, so you don't need to implement them in your derived work.

    @Override
    public World getWorld()

    @Override
    public Coordinate getCoordinate()

    @Override
    public ConfigEgg getConfigEgg()

    @Override
    public UUID getUUID()

### DisplayEggSimple _Constructor_
    protected DisplayEggSimple(World world, Coordinate coordinate, ConfigEgg configEgg, UUID uuid)
Initialize the object. The object has four variables to store the four given values here for later use. Use can then get the variable values by using one of the four functions mentioned above.

### backupTarget
    protected void backupTarget()
If the place where you want to place the egg ist not empty, you can backup the block there and replace it with AIR. Later if you remove the egg you can restore the oiginal block there.

### restoreTarget
    protected void restoreTarget()
Restore the block at the target egg position, if it was backuped before with _backupTarget_.

### drawBaseplate
    protected void drawBaseplate()
If the place below the block is not solid, then an egg placed at the target position would fall down in because of gravity. To avoid this, you can place a barrier block below the egg.

### undrawBaseplate
    protected void undrawBaseplate()
If there was placed a barrier block below the egg _using drawBaseplate_, remove the barrier block and restore the original block.

# Selecting a custom DisplayEgg
The DisplayManager receives its command to draw an egg from EditorManager or GameManager. This instruction includes a _ConfigEgg_ object which describes the lookout of the egg. To use a custom DisplayEgg ,you must set the _mode_ property to CUSTOM there. Then the DisplayManager sends an OstereierCustomDrawEggEvent when this egg should be drawn. You custom plugin must listen to this event and call `event.setsetDisplayEgg` to set your own DisplayEgg.
