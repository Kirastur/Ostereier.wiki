# Overview
An Economy Provider is an interface to a persistent score storage. You can use the Internal Economy Provider (which writes the scores to the playerscores.yml file) or use a 3rd party plugin. To build you own gateway, you must implement the following interface:

# public interface EconomyProvider
### isReady();
    public boolean isReady();
Returns _true_ if the EconoyProvider is ready, and _false_ if not. The game will not start if the EconomyProvider is not ready.

### getEggs
    public int getEggs(OfflinePlayer player) throws OstereierException;
Get the number of eggs the player has collected. If the EconomyProvider supports multiple currencies, the currency from the _eggCounterCurrencyName_ configuraton-parameter should be used.

### incrementEggs
    public void incrementEggs(OfflinePlayer player) throws OstereierException;
Each time the player collects an egg, this counter is increased by one. 

### setEggs
    public void setEggs(OfflinePlayer player, int newEggAmount) throws OstereierException;
Normally the egg-counter is increased automatically by one, each time the player collects an egg. But sometime it is necessary to adjust this by hand. 

### getPoints
    public int getPoints(OfflinePlayer player, String currency) throws OstereierException;
Points are rewared to the player whe he puck up an egg. The amount and currenry of the points are defined in the ConfigEgg bayed on the eggs.yml file. 
If no explicit currency is given, the implementation shoud use the default currency given in the _defaultRewardCurrencyName_ configuration parameter.

### addPoints
    public void addPoints(OfflinePlayer player, int pointsToAdd, String currency) throws OstereierException;
Adds the number of given points in the given currency to the player. This happens normally when a player collects an egg and gets the rewards for it. Must not be negative.

### removePoints
    public void removePoints(OfflinePlayer player, int pointsToRemove, String currency) throws OstereierException;
Removes the given number of points in the given currency from the player. This happens normally when a player buys an item in the integrated shop. Must not be negative.

### commit
    public void commit() throws OstereierException;
Is called when a a set of Economy access is done (e.g. increment eggs and add ponts for it).

### close
    public void close();
Closes the current economy provider. This function is called on a _relad_ or shutdown of the plugin.

# Selecting the Economy Provider
The EconomyProvider is selected by setting the _economyProvider_ configuration parameter. Possible values are:
* NONE (no persistent store, only realtime data)
* INTERNAL (use a flat file in the plugin's config directory, only supported for small servers)
* DATABASE (not yet implemented)
* VAULT (use Vault to access an external economy system, the "currency" feature is not supported)
* CUSTOM (this plugin is sending an event where a 3rd party plugin must listen to)
* TNE (direct integration to "The New Economy" plugin, fully support of different currencies)

**_Please write us on discord if you need additional Economy Providers_**

# Custom Economy Provider
You can set the value to CUSTOM if you want to use your own EconomyProvider. I case of CUSTOM, an _OstereierGetCustomEconomyProviderEvent_ is sent to get your individual EconomyProvider.
This event is sent on plugin start and on every _reload_. You plugin must listen to this event and call `event.setEconomyProvider` to set the desired Economy Provider.
