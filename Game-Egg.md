# Overview
Each spawnpoint is associated with a template. A template is a set of eggs with different spawn rates . If the Game Manager decides to spawn an egg at a given spawnpoint, it asks the template to roll out a specific ConfigEgg according to its probability. But you can override this mechanism and place your own egg insted. This egg does not need to be declared in the design (config-file), instead you can create your own egg by using the following interface:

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

### placeEgg
    public void placeEgg() throws OstereierException;
This function is called after the _setGameHelper_ to place the egg on the map, this means e.g. draw the egg and set the initial lifetime.

### decrementLifetime
    public void decrementLifetime();
This function is called as a Keepalive every second. You should decrement the lifetime on every call. When the lifetime is zero, you should call _cancelEgg_ to remove the egg from the map. This function is never called before _placeEgg_.

### pickupEgg
    public boolean pickupEgg(Player player) throws OstereierException;
This function is called when the player pickups the egg. You should remove the egg from the map, award the player, play a pickup sound etc.

### cancelEgg
    public void cancelEgg();
Cancel the egg before a player has collected it. This can happens if the lifetime reaches zero or the game ends. You must remove the egg from the world and set the respawn Lifetime (cooldown timer).

### isPlaced
    public boolean isPlaced();
Return the draw-status of the egg. The egg gets placed during setup, so from the beginning this function must return _true_. As soon as the egg was collected (_pickupEgg_) or the egg was cancelled (_calcelEgg_) you must return _false_. This means the GameEgg is in the Cooldown phase where the Lifetime-counter still ticks down.

### isFinished
    public boolean isFinished();
When the Lifetime has reached Zero, you must return _true_. This is the indicator for the Game Manager to remove his egg from all of his internal lists. 

