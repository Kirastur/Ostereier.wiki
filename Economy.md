# Overview
This plugin has two different score systems. First a game internal temporal scoring, which counts the collected eggs during a running game. And 2nd a permanent score system to save scores across player sessions, gaming worlds, and calender schedules. This permanent system is called [[EconomyProvider]]. You have the option to use the internal storage mechanismn of this plugin, or you can use an external economy system like [TheNewEconomy](https://www.spigotmc.org/resources/the-new-economy.7805/).

# Parameters in the section "economy"
## economyProvider
    economyProvider: <See list below>
_Default: INTERNAL_

Select the provider for the persistent store.  Possible provider are:
* NONE (no persistent store, only realtime data)
* INTERNAL (use a flat file in the plugin's config directory, only supported for small servers)
* DATABASE (not yet implemented)
* VAULT (use Vault to access an external economy system, the "currency" feature is not supported)
* CUSTOM (this plugin is sending an event where a 3rd party plugin must listen to)
* TNE (direct integration to "The New Economy" plugin, fully support of different currencies)

See [[EconomyProvider]] for more information. Please drop us a mail if you need integration into other 3rd party economy plugins.

## defaultRewardCurrencyName
    defaultRewardCurrencyName: String
_Default: Easterpoints_

Some economy gateways support the usage of currencies. Here you can define which currency should sent to them if no currency is given in the egg configuration.   

## eggCounterCurrencyName
    eggCounterCurrencyName: String
_Default: : "Eastereggs"_
   
Per default only the rewarded points are reported to the economy system. But if yor economy provider supports multiple currencies, here you can define an additional currency in which the collected eggs are reported.

# TheNewEconomy Integration
To setup TNE, you must set "Core/Currency/Info/Advanced" to "true" in the TNE config.yml and declare each currency as described in the TNE documentation. The currency type should be "virtual". See [[TheNewEconomy]] for an example.
   