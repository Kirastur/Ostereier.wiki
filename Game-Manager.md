# Overview
The Game Manager runs the game. It hides the eggs in the world, let the player collect them, and rewards the points to the player.

# API-functions
### hasActiveGames
    public boolean hasActiveGames()
Returns _true_ if in at least one world the game is running. Otherwise _false_.

### isGameActive
    public boolean hasActiveGames()
Returns _true_ if the game is active in the given world. Otherwise _false_.

### getWorldsWithGame
    public List<World> getWorldsWithGame()
Get a list of worlds in which the game is active.

### getGameEggs
    public List<GameEgg> getGameEggs(World world)
Get an immutable list of all eggs placed in the given world. (Eggs which are already collected but still in cooldown are also returned).

### getPlayerScores
    public List<PlayerScore> getPlayerScores(World world)
Get the nonpermanent (realtime) score of a player. The score is reset if the game ends. You can use the [[EconomyProvider]] to get the permanent score.

### startGame
    public void startGame(CommandSender initiator, World world) throws OstereierException
Start the game in the given world. An exception is thown if the start is not possible, e.g. because the Editor-Mode is active. The _initiator_ is only used for the admin notifications.

### stopGame
    public boolean stopGame(CommandSender initiator, World world)
End the game in the given world. The _initiator_ is only used for the admin notifications. Returns true if the given world has an active gane which was endeed, and false if there was no game to stop.

### playerClickToCollect
    public boolean playerClickToCollect(Player player, Location clickLocation, BlockFace blockFace) throws OstereierException
Check if there is an egg at the given position and - if yes - collect it for the player. The function respects that you cannot click on an item itself, so it checks on which block you have clicked and if there is an egg placed in the line of sight just before the block.

### playerMoveToCollect
    public int playerMoveToCollect(Player player, Location toLocation) throws OstereierException
Check if there is an egg next to the player, and - if yes - collect it for the player. The radius is fixed to 1 block.

### playerPickupItemToCollect
    public boolean playerPickupItemToCollect(Player player, Item item) throws OstereierException
A normal dropped item is reserved for the acting player. If he isn't collecting the item for a while, everyone can collect it. Normally a Gameegg is disabling this feature by setting a dummy as owner and enlarge the protected time to infinity. So collecting the egg is only possible by one of the gamespecific methods (see _game_ section in the config file). But we offer you to use the standard collect machanismn instead. Then you can listen to the _EntityPickupItemEvent_ and call this API-function.

### isProtectedArea
    public boolean isProtectedArea(Location location)
Normally the player collects the eggs by clicking on them. To avoid a word damage if he accidentally click a bit next to the egg, the near area around each egg is protected. With this function you can check if the given location is part of one of these protected areas. The radius is given by the _protectedAreaAroundEggs_ parameter in the _game_ config.

