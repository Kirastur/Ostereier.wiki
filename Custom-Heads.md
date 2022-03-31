**_This feature is new in version 1.5_**

# Overview
A custom head is a skin texture stored permanently on Mojang's skin server. They can be used to place if you need a block ot item with a special texture, which is not part of the standard minecraft game, and you don't want to force the player to download a specific resource pack. Custom heads are permanent which means they will not change in the future and they are taken from a reliable source (a mojang/microsoft server).

As a server owner you must be carefull with using custom heads, perhaps the players are using different texture packs with higher resultion, so that the cusom head could be perceived as a disturbing element.

# Implementation
A custom head is repesended by a large String (for example 181 characters). You can take this string from [Minecraft Heads](https://minecraft-heads.com), which is a large database for custom heads. Look for the "value" at the bottom of the detail page there.

This string too long to handle, so you must define an alias first. This is the job of the heads.yml file (see [[heads]]). The following line is an example, which defines the alias _rainbow-dice-all-2s_ and set it to the value of the [Rainbow Dice (all 2s)](https://minecraft-heads.com/custom-heads/decoration/48136-rainbow-dice-all-2s) from the Minecraft Heads Database.

