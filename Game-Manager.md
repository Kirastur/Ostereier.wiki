# Overview
The Game Manager runs the game. It hides the eggs in the world, let the player collect them, and rewards the points to the player.

# API-functions
public boolean hasActiveGames()
public boolean isGameActive(World world)
public List<World> getWorldsWithGame()
public List<GameEgg> getGameEggs(World world)
public List<PlayerScore> getPlayerScores(World world)
public void startGame(World world) throws OstereierException
public void stopGame(World world)
public boolean playerClickToCollect(Player player, Location clockLocation, BlockFace blockFace)	throws OstereierException
public int playerMoveToCollect(Player player, Location toLocation) throws OstereierException
public boolean playerPickupItemToCollect(Player player, Item item) throws OstereierException
public boolean isProtectedArea(Location location)
