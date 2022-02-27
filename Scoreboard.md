# Overview
The scoreboard can display the collected eggs and poins.

# Parameters in the section "scoreboard"
## enableScoreboard
    enableScoreboard: true|false
_Default: true_

Enable or disable the whole scoreboard feature.

## isPermanant
    isPermanant: true|false
_Default: false_

If set to "true", the scoreboard is displayed all the time. If set to "false", the scoreboard is only show when the player is active collecting eggs or while trading.

## elements
    elements: <List of String>
_Default: [Easterpoints, Eastereggs, Dragonpoints]_ (These are the currencies from the demo)
   
Define which currencies should be displayed on the scoreboard. The plugin is not aware of all possible currencies the player can be awarded with. So you must declare them here. 

### displayTimeout
    displayTimeout: Integer (Seconds)
_Default: 10_

If the scoreboard is not permamant, the scorebard gets visible as soon as the player collects an egg or using the shop. After a time without hunting for eggs, the scoreboard automatically fades away. Here you can set this timeout in seconds.
   
**Note**: The title and names for the scoreboard are defined in messages.yml. See [[Messages]] and [[Multilanguage]] for more information.