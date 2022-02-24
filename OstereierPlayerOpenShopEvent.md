# Overview
This event is called when the GUI for the internal shop is opened for a player. You can listen to this event and modify the content of the Inventory, or replace the Inventory with a complete new one. If you cancel this event, the show will not open.

# OstereierPlayerOpenShopEvent Class
### getPlayer
    public Player getPlayer()
Get the player to open the shop for.

### getInventory
    public Inventory getInventory()
Get the current ready-to-open inventory. You can modify this inventory, e.g. adding additional Items.

**Important**: All Items in the offer must have an [[ItemSeal]].

### replaceInventory
    public void replaceInventory(Inventory newInventory)
Replace the whole inventory with a completely new on. You can fill this inventory with Items from the original one.

**Important**: The last slot must always be the wallet.
