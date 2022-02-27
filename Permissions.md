# Command-based permissions
Command-based permissions are needed to execute a specific command. They are valid for both, the original `/ostereier` command and the alias `/eastereggs`

## ostereier.command
_Default: op_

Can use the `/ostereier` resp. `/easteregg` command

## ostereier.command.editor
_Default: op_

Can use `/ostereier editor` to start and stop the editor to place eggs on the map. The editor itself is global. 

## ostereier.command.template
_Default: op_

Can use `/ostereier template` to select different templates in the editor.
    
## ostereier.command.game:
_Default: op_

Can use `/ostereier game` to start and stop the game in the world he is currentl in.
    
## ostereier.command.shop
_Default: op_

Can use `/ostereier shop` to open the shop. We think, normally you wold talk to an NPC to open the shop, so we have set the default for the commandline-option to "op" only. Please remember, the player also needs the "ostereier.shop" permission to _use_ the shop.

## ostereier.command.list
_Default: op_

Can use the `/ostereier list` command to query some configuration information from the plugin.

## ostereier.command.info
_Default: op_

Can use the `/ostereier info` command qo query some realtime information from the plugin.

## ostereier.command.reload
_Default: op_

can use the `/ostereier reload` command to reload the configuration.

# Subsystem permission 
   
## ostereier.editor
_Default: op_

Is allowed to place and remove eggs in Editor-Mode.
    
## ostereier.game
_Default: true_

Is allowed to collect eggs in Game-Mode.
    
## ostereier.shop
_Default: true_

Can use the shop to buy items for their collected egg points.
    
## ostereier.admin
_Default: op_

Can use the `/osteradmin` command resp. the `/easteradmin` alias. There are no further permissions to limit the _osteradmin_ command to specific actions.
  
## ostereier.notify
_Default: op_

Receives notofications about alarms and errors from the ostereier plugin.

# Groupings

  
  ostereier.command.*:
    description: "Darf alle /ostereier Funktionen aufrufren"
    default: false
    children:
      ostereier.command: true
      ostereier.command.editor: true
      ostereier.command.template: true
      ostereier.command.game: true
      ostereier.command.shop: true
      ostereier.command.list: true
      ostereier.command.info: true
      ostereier.command.reload: true

  ostereier.*:
    description: "Darf Ostereier Game Master sein"
    default: false
    children:
      ostereier.command.*: true
      ostereier.editor: true
      ostereier.game: true
      ostereier.shop: true
      ostereier.admn: true
      ostereier.notify: true
      