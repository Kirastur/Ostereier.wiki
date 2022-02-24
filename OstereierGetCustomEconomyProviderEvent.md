# Overview
The Ostereier plugin is delivered with a default set of connectors to different Economy Providers. But if you need to use a plugin for your economy, which is not known by Ostereier, you can write your own integration. For this, you must implement the [[EconomyProvider]] interface, set the _economyProvider_ configuration parameter to _CUSTOM_, and listen to this event.

This event is called every time when the plugin needs a new connection to the economy (on startup and on every config reload). You must listen to this event and set your custom EconmyProvider by calling _event.setEconomyProvider_.

# OstereierGetCustomEconomyProviderEvent Class
### getConfigEconomy
    public ConfigEconomy getConfigEconomy()
Get the settings from the _economy_ configuration section from the plugin's config.yml file.

### hasEconomyProvider
    public boolean hasEconomyProvider()
Returns true if an custom [[EconomyProvider]] object was already set (e.g. by another event handler).

### setEconomyProvider
    public void setEconomyProvider(EconomyProvider economyProvider)
Set the custom [[EconomyProvider]].
