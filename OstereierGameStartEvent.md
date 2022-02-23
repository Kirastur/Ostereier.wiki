# Overview
This event is send when a game is start in a world. This is mainly an informational event, but you can set an alternative [[Bunny]] for this world here. The bunny is the mathematic distribution logic how eggs are spawned.

# OstereierGameStartEvent Class
### getWorld
    public World getWorld()
Get the world where the game was started.

### getConfigGame
    public ConfigGame getConfigGame()
Get the configuration of the game. This is taken from the _game_ configuration section of the plugin's config.yml file.

### getConfigBunny
    public ConfigBunny getConfigBunny()
Get the configuration of the [[Bunny]]. This is taken from the _bunny_ configuration section of the plugin's config.yml file.

### hasCustomBunny
    public boolean hasCustomBunny()
Returns _true_ if a Bunny object was already set (e.g. by another event handler).

### setCustomBunny
    public void setCustomBunny(Bunny customBunny)
Set a custom [[Bunny]] and override the default one.
