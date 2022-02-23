# Overview
The Game Manager runs the game. It hides the eggs in the world, let the player collect them, and rewards the points to the player.

# API-functions
### hasActiveGames
    public boolean hasActiveGames()
Returns _true_ if in at least one world the game is running. Otherwise _false_.

### isGameActive
    public boolean hasActiveGames()
Returns _true_ if the game is active in the goven world. Otherwise _false_.

### getWorldsWithGame
    public List<World> getWorldsWithGame()
Get a list of worlds in which the game is active.

### getGameEggs
    public List<GameEgg> getGameEggs(World world)
Get an immutable list of all eggs placed in the given world. (Eggs which are already collected but still in cooldown are also returned).

### getPlayerScores
    public List<PlayerScore> getPlayerScores(World world)
Get the nonpermanent score of a player. The score is reset if the game ends. You can use the [[Economy Provider]] to get the permanent score.

### startGame
    public void startGame(World world) throws OstereierException
Start the game in the given world. An exception is thown if the start is not possible, e.g. because the Editor-Mode is active.

### stopGame
    public void stopGame(World world)
End the game in the given world. 

### playerClickToCollect
    public boolean playerClickToCollect(Player player, Location clickLocation, BlockFace blockFace) throws OstereierException
Check if there is an egg at the given position and - if yes - collect it for the player. The function respects that you cannot click on an item itself, so it checks on which block you have clicked and if there is an egg placed in the line of sight just before the block.

public int playerMoveToCollect(Player player, Location toLocation) throws OstereierException
public int playerMoveToCollect(Player player, Location toLocation) throws OstereierException
public boolean playerPickupItemToCollect(Player player, Item item) throws OstereierException
public boolean isProtectedArea(Location location)
