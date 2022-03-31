**_This feature is new in version 1.5_**

# Overview
A custom head is a skin texture stored permanently on Mojang's skin server. They can be used if you need a block ot item with a special texture, which is not part of the standard minecraft game, and you don't want to force the player to download a specific resource pack. Custom heads are permanent which means they will not change in the future and they are taken from a reliable source (a mojang/microsoft server).

As a server owner you must be carefull with using custom heads, perhaps the players are using different texture packs with higher resultion, so that the cusom head could be perceived as a disturbing element.

# Implementation
A custom head is repesended by a large String (for example 181 characters). You can take this string from [Minecraft Heads](https://minecraft-heads.com), which is a large database for custom heads. Look for the "value" at the bottom of the detail page there.

This string too long to handle, so you must define an alias first. This is the job of the heads.yml file (see [[heads]]). The following line is an example, which defines the alias "rainbow-dice-all-2s" and set it to the _value_ of the [Rainbow Dice (all 2s)](https://minecraft-heads.com/custom-heads/decoration/48136-rainbow-dice-all-2s) from the Minecraft Heads Database.

    "rainbow-dice-all-2s": "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvY2UyNGE2N2ZhYTJhOGVmOGZjYmI2ZGI0MTA1N2RiNTUwNzIwYjg4OTlkYzZjZTU5ZTUwOTI5OGNmZDY0MzgwIn19fQ=="

Then you can use this alias in the regular egg definition. You can use ITEM and BLOCK as _mode_ for custom heads. The key element is to set the _material_ to **PLAYER_HEAD**. This triggers the special treatment of this item or block.

The only thing left to do is to set the paramater _head_ to the alias you have defined before. Please see [[eggs]] for mor information about the configuration of eggs. 

An egg with a custom head can be look as follows:

    demo6:
       material: PLAYER_HEAD
       head: "rainbow-dice-all-2s"




