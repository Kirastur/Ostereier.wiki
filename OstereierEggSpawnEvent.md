# Overview
This event is send when an egg should spawn during a game. This is mainly an informational event, but you can set an alternative [[DisplayEgg]] if you have a custom mechanism to draw the egg. 

# OstereierEggSpawnEvent Class
### getWorld
    public World getWorld()
Get the world where the egg should spawn.

### getConfigEgg
    public ConfigEgg getConfigEgg()
Get the configuration (definition) of the egg. This is normally taken from the eggs.yml file. The definition contains the rules how to create the egg (eg. material).

### getConfigSpawnpoint
    public ConfigSpawnpoint getConfigSpawnpoint()
Get the spawnpoint definition where the egg should spawn. The spawnpoint is set within the editor and contains e.g. the location and the template.

### hasCustomGameEgg
    public boolean hasCustomGameEgg()
Returns true if a custom [[GameEgg]] object was already set (e.g. by another event handler).

### setCustomGameEgg
    public void setCustomGameEgg(GameEgg customGameEgg)
Set a custom [[GameEgg]] and override the default one.

