# Overview
The Config Manager is responsible for all configuration information. Normally this information is stored in various files in the plugin's configuration directory. 

# API functions

### findHead
    public ConfigHead findHead(String headName)
Find the definition for a _custom head_ as defined in the heads.yml file. See [[Custom Heads]] and the [[heads]].yml file.

### getHeads
    public List<ConfigHead> getHeads()
Get all _custom head_ definitions as defined in the heads.yml file.

### findEgg
    public ConfigEgg findEgg(String eggName)
Find the definition of an egg as defined in the eggs.yml file. The _eggName_ is the name of the configuration section. 

### getEggs
    public List<ConfigEgg> getEggs()
Get all egg definitions as defined in the eggs.yml file.

### findTemplate
    public ConfigTemplate findTemplate(String templateName)
Find the definition of a template as defined in the templates.yml file. The _templateName_ is the name of the configuration section. 

### getTemplates
    public List<ConfigTemplate> getTemplates()
Get all template definitions as defined in the templates.yml file.

### findSpawnpoint
    public ConfigSpawnpoint findSpawnpoint(World world, Coordinate coordinate)
Get the spawnpoint definition form the given [[coordinate]]. Spawnpoints are set by the editor and stored in the spawnpoints.yml file.

### getSpawnpoints()
    public List<ConfigSpawnpoint> getSpawnpoints()
Get all spawnpoint definition. Spawnpoints are set by the editor and stored in the spawnpoints.yml file.

### getSpawnpointsForWorld
    public List<ConfigSpawnpoint> getSpawnpointsForWorld(World world)
Get all spawnpoint definition from the given world. Spawnpoints are set by the editor and stored in the spawnpoints.yml file.

### getPopulatedWorlds
    public List<World> getPopulatedWorlds()
Get all worlds which contains spawnpoints.

### findCurrency
    public String findCurrency(int amount, String currencyName, CommandSender sender)
This is a multilanguage-feature. You can get the localized display name for the given currency. The _amount_ is used to detect if the singular or plural name is needed. The display names are defined in the currencies.yml file.

### findShopOffer
    public ConfigShopOffer findShopeOffer(String offerId)
Find the definition of an shop offer as defined in the offers.yml file. The _offerId_ is the name of the configuration section.

### getShopOffers
    public List<ConfigShopOffer> getShopOffers()
Get all shop offers definitions as defined in the offers.yml file.

