# Overview
The Shop Manager is reponsible for building the integrated item shop, displays it to the player, and handles the transactions (buy and sell). The player can always resell any item he has bought by the shop for the same price as he has paid for.

# API-functions
### readItemSeal
    public ItemSeal readItemSeal(ItemStack itemStack)
Get the [[ItemSeal]] for a given item. If the item doesn't have an ostereier-seal (which means this item was not bought from the shop) _null_ is returned.

### localizeSealedItemStack
    public void localizeSealedItemStack(ItemStack itemStack, CommandSender sender)
This is a multilanguage-feature. Rewrite the visible text of the item (description, price etc.). Usefull if the player changes his client language or the item was given to another player with another client-language.

### buildItemStack
    public ItemStack buildItemStack(Player player, ConfigShopOffer offer)
Build a sealed item from the given offer. The player is used to determine the language for the display text. The item can then be used in a custom variant of the ostereier-shop.

### openShopGui
    public Inventory openShopGui(Player player) throws OstereierException
Open the shop GUI for the player. The player needs _ostereier.shop_ permission.

# Customizing the shop
When the shop should be opend for a player, the Shop Manager builds the Inventory-object, fills it with the offers and adds the egg-wallet. Then it send an _OstereierPlayerOpenShopEvent_. Your plugin can listen to this event and modify the inventory or replace the inventory with a complete new one. The shop protection (blocking the movement of unsigned items) will cover the replaced inventory as well.

# Transactions
If the player has an open shop and tries to trade there, an _OstereierPlayerBuyItemEvent_ or _OstereierPlayerSellItemEvent_ is send. Your plugin can listen for these events and modify the transaction there.


