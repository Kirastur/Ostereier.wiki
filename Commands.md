**Note**: Instead of `ostereier` and `osteradmin` you can use the english words `eastereggs` and `easteradmin` as well.

***

### /ostereier game start|stop
Start or stop the ostereier-editor in the world you are currently in. In the Editor you can place the eggs onto spawnpoints. Later in the Game the eggs will spawn at these locations. See [[Bunny]].

### /ostereier template _Templatename_
Eggs are grouped into templates to have a predefined set of eggs with different probabilities. See [[Templates]] to get more information about the calculations. You define [[Eggs]] and [[Templates]] in the configuration file. The command here is to switch between different templates inside the Editor.

### /ostereier game start|stop|auto
After you have placed the eggs on the map, you can start the game to let other players to collect the eggs. See [[Bunny]] and [[Templates]] for the calculation rules. You can start and stop the game independently for the different worlds (see `/osteradmin` below).

The parameter "auto" checks the current time and the [[Calendar]] to manually start or stop the game according to the calendar rules. If the world is not listed in the calendar configuration, the current state will not change.

### /ostereier shop
After the players have collected some eggs and were arwared with points, they can open the shop to trade in their points to predefined [[Offers]]. The shop is so designed that the players they can sell their bought items back and get the full points credited.

### /ostereier list eggs|template|worlds
Get some information from the varous config files. See the [[files]] section on the right to get mor infomation how you can configure the ostereier-plugin using the different configration files.

### /ostereier info
Get some realtime statistics.

### /ostereier reload
Reload the configuration from the configuration files.

### /ostereier help
List the actions the current player has the permisison for.

***

### /osteradmin editorstart _world_
Start the editor in the given world.

### /osteradmin editorstop
Stop the editor. Same as `/ostereier editor stop`

### /osteradmin gamestart _world_
Start the game in the given world.

### /osteradmin gamestop _world_
Stop the game in the given world.

### /osteradmin gameauto _world_
Start or stop the game in the given world accoring to the current time and the calendar setting. If the world is not listed in the calendar configuration, the current state will not change.

### /osteradmin gameautoall
Start or stop the game in all worlds accoring to the current time and the calendar setting. This affects only worlds listed in the calendar configuration.

### /osteradmin shop _player_
Open the shop for the given player.

### /ostereier shopnearest
Open the shop for the nearest player. Usefull e.g. if you place this command into a _command block_.

### /osteradmin info
Print some realtime-statistics. Same as `/ostereier info`

### /osteradmin checkworld _world_
Checks the given world for orphant eggs and remove them. An egg could be orphant e.g. if the server crashed during the game so the plugin had no chance to remove the eggs from the map before server shut down.

### /osteradmin reload
Reload the configuration. Same as `/ostereier reload`

### /osteradmin help
Print all possibl eoptions of the /oseradmin command. A user who has the _ostereier.admin_ permisson can use all options. 
