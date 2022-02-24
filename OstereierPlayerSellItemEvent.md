# Overview
This is an informational event. The plugin sends this event if the player tries to sell an item in the integrated shop. You can cancel this event to deny the transaction.

In the integrated shop the player can sell every item he has bought there and get a full refund. For this, the information about price and curreny are stored in the [[ItemSeal]].

# OstereierPlayerSellItemEvent Class
### getPlayer
    public Player getPlayer()
Get the player who tries to sell the item.

### getItemStack
    public ItemStack getItemStack()
Get the item the player wants to buy. To identify the item you normally will call the _readItemSeal_ API-function next.

**Note**: The size of the Itemstack is not the number of items the player wants to sell. You must read the _Amount_ property of the [[ItemSeal]] to see how many Items will be sold in the transaction. The transaction fails if the ItemStack does not contain enough items to fulfill the transaction. The refund price is always per transaction, not per item.
