# Overview
This is a multilanguage feature. If the ostereier plugin detects an Item with [[ItemSeal]] but cannot find the ConfigOffer for ist, this event is send. The ConfigOffer is needed if the description and lore of the Shop Item must be rewritten e.g. because the player client language has changed.

Normally the ConfigOffer is taken from the plugin's offers.yml file. But if you build your own item on the fly (using the _buildItemStack_ API-function) you must listen to this event and respont to it by callig _event.setOffer_

# OstereierShopFindOfferEvent Class
### getOfferName
    public String getOfferName()
Get the name of the offer the plugin is searching for.

### hasOffer
    public boolean hasOffer()
Returns _true_ if the custom ConfigOffer object was already set (e.g. by another event handler).

### setOffer
    public void setOffer(ConfigShopOffer offer)
Set the custom ConfigOffer.

**Note**: If the plugin sends this events an no one is answering, the ConfigOffer is stil unknown to the plugin, so the plugin cannot update the item description.


