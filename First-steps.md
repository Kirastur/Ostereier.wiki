# First steps
1. Copy the plugin to your minecraft server and start the server.
1. Join the server as a player who has OP permissions.
1. Start the Ostereier-Editor by entering `/ostereier editor start`
1. Use the left mousebutton to place some eggs. You can remove eggs with the right mousebutton.
1. Enter `/ostereier template DemoBlock` to change the template and add some more eggs. The new eggs are displayed as dragon eggs. You can use `/ostereier list templates` to get a list of available templates.
1. Leave the Editor by entering `/ostereier editor stop`
1. Start the easteregg hunt with `/ostereier game start`
1. Collect some eggs, e.g. by walking over the egg or by mouse-click. See the limitations below.
1. A short time after you have collected an egg, a new egg will spawn at a different location.
1. Watch the points increasing on the scoreboard on every collect.
1. When you have collected enough points, use  `/ostereier shop` to open the ostereier-shop, and buy some items there. You always can return the items and get the points back.
1. End the game with `/ostereier game stop`

**Note:** you can use the english word `/eastereggs` as well.

# What next?
## Customizing the design
Have a look at the [[Eggs]] and [[Templates]] files and configure your own eggs there. Then look at [[Offers]] to create your own offers for the shop.

**Note:** You can use the _DemoBallon_ Template only if you have installed the _HeliumBalloon_ plugin.

## Preparing for production
If you are planning to use this plugin in a production environment with a lot of real players, you should consider to integrate ostereier in you economy system. Please see [[Economy]] and [[Currencies]] for more information.

## Additional langauages
This plugin was written by german speaking people. So ostereier is deliverd with german and english messages. If you come from another county and want to localize ostereier to your own language, have a look at the [[Multilanguage]] chapter and adjust the [[messages]] and [[currencies]] files.

## Reporting
This plugin has three different reporting systems:

* In-Game realtime reporting (see [[PlaceholderAPI]])
* Historical reporting using an EconomyProvider (see [[Economy]] and [[Scoreboard]])
* Statistical reporting (see [[Statistic]] and [[Statistic Package]])

## Use ostereier in you own plugin
The plugin is designed as an all-in-one solution with editor, game, economy, shop and calendar. But if you think this is not enough to fulfill you need, you should look at our [[API]] with more than 50 function and more than 15 different events.

# Repair
If the server has crashed while there are eggs on the map, you can remove them using the `/osteradmin checkWorld World` command to execute a sanity check. This removes all eastereggs not assigned to the curren plugin-instance (editor and game).

# Limitations
Therew are some limitations due to the minecraft logic we can't overcome:

1. In Adventure Modus, players can't collect eggs with _left-mouse-click_ method.
1. Depending on your configuration players may need additional minecraft-permissions to collect _items_ and _blocks_ with _right-mouse-click_ method.
1. Only _items_ can be collected using the _collect_ method.
1. In Editor-Mode, _Balloons_ can't be removed with left mouse click. So take care that _editor.swapMouseButtonsForEggs_ is set to _true_.

