# Overview
TheNewEconomy (TNE) is a economy plugin which supports multiple currencies. 

You as a server operator can configure that the players get a reward when they collect eggs. The rewards are persistent and need to be stored in an [[Economy]] provider. This can be an internal datastorage inside the ostereier plugin, or you can use TheNewEconomy as an external economy system. See [[Eggs]] for more information about rewards and reward currencies.

# Prerequisits
1. Install the TheNewEconomy plugin. See https://www.spigotmc.org/resources/the-new-economy.7805
2. Verify that the _integration.theneweconomy_ configuration option is set to _true_ in the ostereier's config.yml
3. Set TNE as the Economy Provider (set the _economy.economyProvider_ to _TNE_ in the ostereier's config.yml)

# Adding currencies to TNE
Before you can use any currency in TNE, you must explicitly define them. To do so, you must first have a look at the ostereier eggs.yml file to get the list of currencies used there (see[Eggs]). You should consider to compate this data with the [[currencies]] config file to be sure you have propper translations into the different languages.

In TNE, you must first enable the multi-currency-support: Set the _Core.Currency.Info.Advanced Flag_ to _true_.

