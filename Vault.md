# Overview
Vault is a generic interface to access different economy systems.

You as a server operator can configure that the players get a reward when they collect eggs. The rewards are persistent and need to be stored in an Economy provider. This can be an internal datastorage inside the ostereier plugin, or an 3rd party economy sytstem. If the ostereier plugin does not support a direct integration hook, you can always use vault for a basic access.

# Limitations
Vault is not captable to support multiple currencies. Only the currency defined in the [[economy]] config section as "defaultRewardCurrencyName" will be handled by vault. All other currencies are thrown away.

# Prerequisits
1. Install the Vault plugin. See https://www.spigotmc.org/resources/vault.34315
1. Verify that the _integration.vault_ configuration option is set to _true_ in the ostereier's config.yml
1. Set Vault as the Economy Provider (set the _economy.economyProvider_ to _VAULT_ in the ostereier's config.yml)

# Using your 3rd party economy system
You are allowed to access the money with other plugins. They are not ostereier-exclusive. So if you don't like the shop we have implemented in our ostereier-plugin, you can use a 3rd-party shop system, link it to your econmy system and price the items there with the currency (see Limitations).