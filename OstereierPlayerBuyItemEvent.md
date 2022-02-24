# Overview
This is an informational event. The plugin sends this event if the player tries to by an item in the integrated shop. You can cancel this event to deny the transaction.

# OstereierPlayerBuyItemEvent Class
### getPlayer
    public Player getPlayer()
Get the player who tries to by the item.

### getItemStack
    public ItemStack getItemStack()
Get the item the player wants to buy. To identify the item you normally will call the _readItemSeal_ API-function next.
