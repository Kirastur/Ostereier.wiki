# Overview
The Scoreboard Manager uses the Minecraft Scoreboard tp display a counter for the collected eggs and points.

# API-functions
### updateScoreboard(Player player)
    public void updateScoreboard(Player player) throws OstereierException
Update the scoreboard for the given player. If the scoreboard is not visible (times out), it brings the scoreboard back to display. The different points (resp. currencies) the scoreboard displays, are defined in the _elements_ configuration-parameter.

### removeScoreboard
    public void removeScoreboard(Player player)
Removes the scoreboard from the player. Normally used if the scoreboard is no longer needed  e.g. because the player has left the game.

### addScheduledUpdate
    public void addScheduledUpdate(Player player)
Update the scoreboard for the player in 5 seconds. This is needed e.g. on player logon because the player language is not already set when the PlayerJoinEvent occures.

**Note:** There is no ScoreboardCreate command, the scoreboard is automatically created on the  first _update_.

# Custom Scoreboard
An `OstereierScoreboardUpdateEvent` is sent every time the scorebard should updated. You can cancel this event and draw your own scoreboard instead.
