# Overview
You can open the shop by talking to a NPC. This is done using the 3rd party plugin "citizens". Please see [[Citizens]] Integration page.

# Parameters in the section "npc"

## npcName
    npcName: Integer or String
_Default: Osterhase_

ID or the name of the NPC. You can define only one NPC here. You should delete or comment out this statement if you don't have a NPC vendor.

## openShopUsingLeftMouseclick
    openShopUsingLeftMouseclick: true|false
_Default: true_

Here you specify how your players should interact with the NPC to open the shop. Set this to _true_ if you want to open the shop if the player performs a left moue click on the NPC.

## openShopUsingRightMouseclick
    openShopUsingRightMouseclick: true|false
_Default: true_

The same for right mouse click.
