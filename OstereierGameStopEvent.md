# Overview
This event is send when a game in a world ends. It contains a list of all players and the points they have collected during this game only.

# OstereierGameStopEvent Class
### getWorld
    public World getWorld()
Get the world where the game was started.

### getConfigGame
    public ConfigGame getConfigGame()
Get the configuration of the game. This is taken from the _game_ configuration section of the plugin's config.yml file.

### getPlayerScores
    public List<PlayerScore> getPlayerScores()
Get a list of all player scores (see below).

# PlayerScore Class
### getOfflinePlayer
    public OfflinePlayer getOfflinePlayer()
Get the player this score belongs to.

### getEggsCollected
    public int getEggsCollected()
Get the number of eggs the player has collected during this game.

### getPointsCollected
    public int getPointsCollected()
Gets the number of points the player has earned. This value does not respect the currency. Please use the [[Economy Manager]] function to get a more detailed view. The data accumulated by the [[EconomyProvider]] are persistent across all games, while the statistic here only covers the actual game.

### getLastChange
    public Instant getLastChange()
Get the timestamp when the playerscore has changed last.
