# Overview
This is an informational event an called when the player's scoreboard needs an update, e.g. the player has colleced an egg or bought an item in the integrated shop. You can hook into this event if you implement you own progress bar for the players. This event is cancellable if you don't want the default update mechnism.

# OstereierScoreboardUpdateEvent Class
### getPlayer
    public Player getPlayer()
Get the player who's scorebord must get updated.

### getConfigScoreboard
    public ConfigScoreboard getConfigScoreboard()
Get the Minecraft scoreboard of the player.

### getObjective()
    public Objective getObjective()
Get the Minecraft objective where the scores are written to.