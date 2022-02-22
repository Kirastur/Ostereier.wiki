# Overview
Each spawnpoint is associated with a template. A template is a set of eggs with different spawn rates . If the Game Manager decides to spawn an egg at a given spawnpoint, it asks the template to roll out a specifig ConfigEgg according to its probability. But you can override this mechanism and place your own egg insted. This egg do not need to be declared in the design (config-file), instead you can create your own egg by using the following interface:

# public interface GameEgg
### getWorld
    public World getWorld();
Must return the world the egg is placed in. Normally the world is set during object creation and will not change.

### getCoordinate
    public Coordinate getCoordinate();
Must return the [[Coordinate]] where the egg is placed. Normally the Coordinate is set during object creation and will not change.

public ConfigEgg getConfigEgg();
public UUID getUUID();
public void setGameHelper(GameHelper gameHelper);
public void placeEgg() throws OstereierException;
public void decrementLifetime();
public boolean pickupEgg(Player player) throws OstereierException;
public void cancelEgg();
public boolean isPlaced();
public boolean isFinished();

