# Overview
Every item offerd in the integrated shop (and can be bought using the collecting-reward points) is marked with a specific seal. This seal contains the following information:

* **owner**: The UUID of the player who bought this item from the shop.
* **offer**: The name of the offer as given in the offer.yml config file.
* **amount**: The number of items which are sold together (itemstack size).
* **price**: The price this item was sold for (this is also the refund).
* **currency**: The currency for the price.

The offer is used to find the translated item description and lore if the player changes his client language.

The player can always resell any item he has bought by the shop for the same price as he paid for. This is regardless if meanwhile the price in the offer definition has changed or the ConfigOffer itself it not avail any more. To handle this, the price and currency are stored inside the item itself.

The owner is currently not used and only a diagnostic information. Items are free tradable with other players.

    public record ItemSeal(String owner, String offer, int amount, int price, String currency)