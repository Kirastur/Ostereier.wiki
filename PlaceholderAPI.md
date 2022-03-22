**This feature is new in Release 1.4**

# Overview
PlaceholderAPI (also known as PAPI) is a system to share information between plugins. Simply by parsing a given string for keywords and replacing them with the target values.

# Prerequisits
1. Install the PlaceholderAPI plugin. See https://www.spigotmc.org/resources/placeholderapi.6245
1. Verify that the _integration.placeholderapi_ configuration option is set to _true_ in the ostereier's config.yml

# Offered placeholders
All placeholders delivered by this plugin start with the prefix "ostereier_".

## realtime_eggs
    %ostereier_realtime_eggs_<worldname>%
Get the number of eggs the given player has collected during the current game. The value starts counting when the game gets started (e.g. `/osteradmin gamestart world` ) and was cleard when the game stopps ( `/osteradmin gamestop world` ). If the player does not exists, the game is not active in the given world, or the player does not have collected any eggs, a value of zero ("0") is returned.

# Example
1. Give you player OP permissions and enter the normal world.
1. Use the ostereier editor to place some eggs.
1. Start the game and collect some eggs.
1. Execute the command `/papi parse me %ostereier_realtime_eggs_world%`

As a result the number of collected is printed.

**Note:** The number of colleced eggs is player-specific. With the parameter "me" you stated that you want the number of collected eggs for the player who is executing the command. You can of course enter a dedicated playername instead.
