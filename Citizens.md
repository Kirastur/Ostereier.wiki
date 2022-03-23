# Overview
Citizens is a NPC plugin. It's comercial, but the author offers a free download as well.

When the players have collected eggs and have earned points for doing so, they want to spend their points to get items for it. You can use an external Economy Systems and an external Shop System for that, or you can use the intergrated shop of the ostereier-plugin. 

Player can normally open the shop using the command `/ostereier shop` (or `/easteregg shop`), but you can make the game more interesting by letting the player talk to an NPC to open the shop.

# Prerequisits
1. Install the Citizens plugin. See https://www.spigotmc.org/resources/citizens.13811
1. Verify that the _integration.citizens_ configuration option is set to _true_ in the ostereier's config.yml

# Configuration
The configuration is done in the [[NPC]] section of the ostereier's config.yml file. The most important setting there is the name of the NPC the player must talk to.

# Example
Let's asume the vendor for easterpoints will be called "Osterhase" (this is the german word for "easter bunny"). No do the following:
1. Create the NPC, e.g. with `/npc create Osterhase`
1. Set the NPC name in the ostereier configuration file in the parameter _npc.npcName_
1. Optional: Remove the permisson for the user to open the shop by command line, e.g. `/luckperms group default permission set ostereier.command.shop false`
1. Login with your player and user left-mouse-button or right-mouse-button to talk to the NPC

As a result the shop windows should be opened.
