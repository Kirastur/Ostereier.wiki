# Overview
The Design is part of the configuration an consists of the following components:

* [[Heads]] (Custom Head definition)
* [[Eggs]] (Egg definition)
* [[Templates]] (Grouping eggs togeter)

Additional the [[Spawnpoints]] reside on top of the design.

Normally the design is taken from the local file system, but you can implement you own handler to take the design from other sources, e.g. a database. For this, you had to listen to this event and set your own design there.

**Note:** This event is sent during the reload-process after the ostereier config.yml was reloaded. So the subsystem configs are up to date when this event is thrown.

**Note:** This event is called synchronous. We are planing an async call in the future.

# OstereierReloadDesignEvent class
### getPlugin
    public Plugin getPlugin()
Get the Ostereier-Plugin. This is needed if you implementation wants to access the regular config files.

### getDefaultRewardCurrencyName
    public String getDefaultRewardCurrencyName()
Get the default currency name. This is needed because it is allowed in the egg definition file to obmit the reward currency if the default currency should be used. But in the egg-object this must be set.

### getConfigDesign
    public ConfigDesign getConfigDesign()
If another plugin has already set a design during the event handling, this one can be queried here. Normally this is null.

### setConfigDesign
    public void setConfigDesign(ConfigDesign configDesign)
Set your new design. If you do not set your own design, the default mechanism is used to read the design from the local file system.

### getConfigSpawnpointCollection
    public ConfigSpawnpointCollection getConfigSpawnpointCollection()
If another plugin has already set a mechanism for handling spawnpoints during the event handling, this one can be queried here. Normally this is null.

### setConfigSpawnpointCollection
    public void setConfigSpawnpointCollection(ConfigSpawnpointCollection configSpawnpointCollection)
Set your new spawnpoint handler. If you do not set your own handler, the default mechanism is used to store the spawnpoint to the local file system.

### isCancelled
    public boolean isCancelled()
True if a previous plugin has already cancelled this event. In this case the design will not updated.

### setCancelled
    public void setCancelled(boolean cancelled)
Cancel the event. You cannot uncancel it.

### cancelWithReason
    public void cancelWithReason(OstereierException cause)
If you want to set a reason why you want to cancel this event, you can set it here.
