# Overview
This ostereier-plugin has a persistent player score, so the information about colleced eggs get not lost if the player logs out and login again, or if the game stops and starts again.

To be more flexible, we introduced the concept of an [[Economy Provider]]. So we have the option to use different storage types. For small server you would prefer the internal storage (written to the playerscores.yml file in the plugin's config directoy), on larger servers you shurely have a dedicated Economy Provider like _TheNewEconomy_ or at least a _Vault_-compatible Provider. The are selected using the _economyProvider_ configuration-parameter.

# API functions
### getEconomyProvider
    public EconomyProvider getEconomyProvider()
Get the current [[Economy Provider]].

### refineRewardCurrencyName
    public String refineRewardCurrencyName(String currencyName)
If a _currencyName_ is given, returns this value itself. If _currencyName_ is missing or empty, replace it with the default currency set in the _defaultRewardCurrencyName_ configuration-parameter.

