# Overview
You can open the shop by talking to a NPC. This is done using the 3rd party plugin "citizens". Please see https://www.spigotmc.org/resources/citizens.13811

# Parameters in the section "npc"
## enableCitizensIntegration
    enableCitizensIntegration: true|false
_Default: false_

Enables the integration. If set to true, you must have  installed citizens on you server, or the plugin start will fail.

**Note:** Beginning with version 1.4, this parameter is no longer avail. Please read the [[Citizens]]-Integration page for more information.

## npcName
    npcName: Integer or String
_Default: Osterhase_

ID or the name of the NPC. You can define only one NPC here.

## openShopUsingLeftMouseclick
    openShopUsingLeftMouseclick: true|false
_Default: true_

Here you specify how your players should interact with the NPC to open the shop. Set this to _true_ if you want to open the shop if the player performs a left moue click on the NPC.

## openShopUsingRightMouseclick
    openShopUsingRightMouseclick: true|false
_Default: true_

The same for right mouse click.
