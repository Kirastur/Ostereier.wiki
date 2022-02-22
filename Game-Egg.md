# Overview
Each spawnpoint is associated with a template. A template is a set of eggs with different spawn rates . If the Game Manager decides to spawn an egg at a given spawnpoint, it asks the template to roll out a specifig ConfigEgg according to its probability. But you can override this mechanism and place your own egg insted. This egg do not need to be declared in the design (config-file), instead you can create your own egg by using the following interface:

# public interface GameEgg
### getWorld
    public World getWorld();
Must return the world the egg is placed in. Normally the world is set during object creation and will not change.

### getCoordinate
    public Coordinate getCoordinate();
Must return the [[Coordinate]] where the egg is placed. Normally the Coordinate is set during object creation and will not change.

### getConfigEgg
    public ConfigEgg getConfigEgg();
Must return the ConfigEgg object associated with this GameEgg. Each GameEgg needs a ConfigEgg. Normally the ConfigEgg is is determined by random from the template and set during object creation, but you can return any ohter ConfigEgg you want. The ConfigEgg is needed to know how to draw the egg and what are the collect rewards.

### getUUID
    public UUID getUUID();
Some eggs can move around (perhaps you will implement an animal as egg), so we need an mechanismn to identify an element as GameEgg. You _can_ use persistent data and write a UUID to the element, but if you have e.g. a block which cannot carry a persistent data, the [[Display Egg]] needs another way.

### setGameHelper
    public void setGameHelper(GameHelper gameHelper);
If you build your own GameEgg, it's your response to create the object. But during object creation you don'nt know all the information needed to buildup the egg. So you handout an unfinished egg to the Game. As soon a the Game Manager accepts the custom egg, it calls this function and deliver you all the needed information in the _gameHelper_ object (see below). You custom egg must store the gameHelper object and use the functions presented there later in the game.

You can rely that this function is called only once, and the gemeHelper is delivered before every other function of the interface is called.

public void placeEgg() throws OstereierException;
public void decrementLifetime();
public boolean pickupEgg(Player player) throws OstereierException;
public void cancelEgg();
public boolean isPlaced();
public boolean isFinished();

