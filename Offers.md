# Overview
This plugin has an integrated shop where the player can buy different items for their collected eggs. 

The items the shop will offer are declared in the **offers.yml** file.

This file contains a list of individual offer definitions. Internally the offers are identified by their configration section name.

**Note**: The shop is so designed that a player can trade in all items they have bougt from the shop. When they sell the item there, they get the whole points back.

# Parameters
## name
    name: <Multilanguage String>
The display name of the item. Can be [[Multilanguage]]. The name is shown when the player moves with the mouse on the item.

## description
    description: <Multilanguage String>
Additional lines shown below the display name (known as "lore"). Can be [[Multilanguage]]. You can separate lines with "\r" or "\n".

## material
    material: <Material>
The material for the ItemStack. See the [Spigot Material Documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) for al list of possible values. 

## amount
    amount: Integer
_Default: 1_

The number of items the player can buy in one transaction.

## price
    price: Integer
The number of points the player must spend to buy this items. The price is related to the complete transaction including the _amount_ number of items, not per each item.

## currency
    currency: String
_Default: <Value from the "defaultRewardCurrencyName" configuration parameter>_

The plugin supports multiple currencies. Here you can define the currency of the price.

## enchantmentType
    enchantmentType: <Enchantment Name>
__Default: (keine)_

You have the option to enchant the item you want to offer in the shop. The selected enchantment must be compatible with the given _material_. See the [Spigot Enchantment Documentation](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html) for a list of valid values.

## enchantmentLevel
    enchantmentLevel: Integer
Set the level of the enchantment. The value depends on the type of enchantment and is e.g. a value between 1 to 6. If you set the _enchantmentType_, this value is mandantory.

# Example
The following exampe is an offer for an enchanted armor, and it will cost "5 Dragonpoints":

    DemoEasterArmor: 
        name: "Golden armor of the easter bunny"
        name_de: "Goldene Rüstung des Osterhasen"
        description: "This armor gives you more protection,\nnot only while collecting eggs"
        description_de: "Diese Rüstung bietet mehr Schutz,\nnicht nur beim Eieraufsammeln"
        material: GOLDEN_CHESTPLATE
        enchantmentType: protection
        enchantmentLevel: 4
        price: 5
        currency: Dragonpoints
