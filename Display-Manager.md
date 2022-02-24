# Overview
The Display Manager is responsible for placing and removing the visible part on an egg onto the world map. This can be:
* An Item (ItemStack)
* A Block
* A Custom element

The type is determined by the _mode_ parameter of the ConfigEgg. 

# API-functions
The Display Manager is used by the [[Editor Manager]] and the [[Game Manager]] and does not expose any own function towards the API.

# Custom DisplayEggs
To use your own drawing mechanismn, you must set the _mode_ to _CUSTOM_. Then the Display Manager sends an [[OstereierCustomDrawEggEvent]] to let you create your own implementation of the [[DisplayEgg]] interface.