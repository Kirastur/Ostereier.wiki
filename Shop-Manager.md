# Overview
The Shop Manager is reponsible for building the integrated item shop, displays it to the player, and handles the transactions (buy and sell).

# API-functions
public ItemSeal readItemSeal(ItemStack itemStack)
public void localizeSealedItemStack(ItemStack itemStack, CommandSender sender)
public ItemStack buildItemStack(Player player, ConfigShopOffer offer)
public Inventory openShopGui(Player player) throws OstereierException
