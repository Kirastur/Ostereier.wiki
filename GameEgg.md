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
Some eggs can move around (perhaps you will implement an animal as egg), so we need an mechanismn to identify an element as GameEgg. You _can_ use persistent data and write a UUID to the element, but if you have e.g. a block which cannot carry a persistent data, the [[DisplayEgg]] needs another way.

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
When the Lifetime has reached Zero, you must return _true_. This is the indicator for the Game Manager to remove his egg from all of his internal lists. At this poiont, all internal data must cleaned up.

# public class GameHelper
This object is given to your ConfigEgg Object as soon as it is added to the internal GameManager lists (mostly after the OstereierEggSpawnEvent has finished). It is personalized to the GameEgg it belogs to. You can call the functions of this object from inside of you GameEgg to reach internal functions normally not avail to public.

### getConfigGame
    public ConfigGame getConfigGame()
Get the configuration of the game (the content of the _game_ section inside the plugin's config.yml file).

### getBunny
    public Bunny getBunny()
Get the [[Bunny]] for the current game. The bunny is the mathematical algorithm for distributing eggs and various timers.

### getWorld
    public World getWorld()
Get the world the egg should be placed to. This information is taken from the spawnpoint _location_.

### getCoordinate
    public Coordinate getCoordinate()
Get the [[Coordinate]] the egg shoulkd be placed to. This information is taken from the spawnpoint _location_.

### drawEgg
    public void drawEgg(ConfigEgg configEgg) throws OstereierException
Draws the egg in the world. The drawing itself is done by the [[Display Manager]].

### undrawEgg
    public void undrawEgg()
Removes the drawn egg from the world. The drawing and removal is done by the [[Display Manager]].

### hasDrawnEgg
    public boolean hasDrawnEgg()
Check if the egg is currently drawn.

### public UUID getUUID()
    public UUID getUUID()
Get the UUID for this egg-drawing from the [[Display Manager]]

### getActivePlayer
    public int getActivePlayer()
Get the number of players aurrently collecting eggs. This information is needed as input for the bunny-algorithm.

### playSound
    public void playSound(Sound sound)
Play a sound at the spawnpoint-location. Volume and pitch ar etaken from the game config.

### sendEggPickupEvent
    public boolean sendEggPickupEvent(ConfigEgg configEgg, Player player)
Send a OstereierEggPickupEvent, so external plugins can react to the collect.

### sendEggCancelEvent
    public void sendEggCancelEvent(ConfigEgg configEgg)
Send a OstereierEggCancelEvent, so external plugins can react to the removal.

### scorePlayerEggCollect
    public void scorePlayerEggCollect(Player player, GameEgg gameEgg) throws OstereierException
Rewards the player with the points given in the GameEggs _ConfigEgg_. You must use `this` as the second parameter, because the Helper is not aware of the GameEgg he is associated with. Also updates statistic, scoreboard etc.

# public abstract class GameEggSimple implements GameEgg
To help you dealing with the _GameEgg_ interface and the _GameHelper_ object we have build a simple class binding them together. You don't need to setup basic stuff again and can focus on the business logic.

The following function of the _GameEgg_ interface are completely handled by the GameEggSimple object, so you don't need to implement them in your derived work.

    @Override
    public World getWorld()

    @Override
    public Coordinate getCoordinate()

    @Override
    public ConfigEgg getConfigEgg()

    @Override
    public void setGameHelper(GameHelper newGameHelper)

    @Override
    public boolean isPlaced()

    @Override
    public UUID getUUID()

The follwing functions are straightforward calling the corresponding _GameHelper_ function:

    protected ConfigGame getConfigGame()
    protected Bunny getBunny()
    protected void drawEgg() throws OstereierException
    protected void undrawEgg()
    protected void playSound(Sound sound)
    protected boolean sendEggPickupEvent(Player player)
    protected void sendEggCancelEvent()
    protected void scorePlayerEggCollect(Player player) throws OstereierException

### GameEggSimple _Constructor_
    protected GameEggSimple(ConfigEgg configEgg)
Create the object. The use of a static configEgg is mandantory (but it dosn't need to be taken from the design config).

### playPickupSound
    protected void playPickupSound()
Play the Pickup-Sound as given in the ConfigEgg.

### calculateEggLifetime
    protected int calculateEggLifetime()
Ask the [[Bunny]] to get the regular Lifetime for this egg.

### calculateRespawnDelay
    protected int calculateRespawnDelay()
Ask the [[Bunny]] to get the respawn delay (cooldown) for this egg.

# Selecting a custom GameEgg
When an Egg should spawn during the game, the GameManager sends an _OstereierEggSpawnEvent_. You custom plugin must listen to this event and call `event.setCustomGameEgg` to set your own GameEgg.
