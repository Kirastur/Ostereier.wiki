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
