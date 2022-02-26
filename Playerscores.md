# Overview
Scores are earned by collecting eggs. To record the scores, the plugin uses an [[EconomyProvider]]. You can use an external provider (like _TheNewEconomy_), or you can use in _INTERNAL_ provider (which is the default setting). This providers stores the information in a flat file **playerscores.yml** in the plugins config directory. You cannot edit this file directiy, you must collect eggs (as a player) or use the API-functions (e.g. _getEconomyProvider_).

# Content
In the file each player is identified by its UUID. Other information are:
* The player's name (for informational use only)
* A list of currencies and their values
* A timestamp when these information was changed last
