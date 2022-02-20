# Overview
The Config Manager is responsible for all configuration information. Normally this is the information stored in the three configuration files "config.yml", "player.yml" and "messages.yml". But you can use the API to add informationen from other sources, e.g. from your own plugin config.yml. Every source is called a "Section". Pets, Walls Rotators and GUI are global and must have a global unique name, where the others (Worldset, Rules and Templates) are only local.

# API functions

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
Get the spawnpoint definition form the given coordinate

public List<ConfigSpawnpoint> getSpawnpoints()
public List<ConfigSpawnpoint> getSpawnpointsForWorld(World world)
public List<World> getPopulatedWorlds()
public String findCurrency(int amount, String currencyName, CommandSender sender)
public ConfigShopOffer findShopeOffer(String offerId)
public List<ConfigShopOffer> getShopOffers()


### findConfigPet
    public ConfigPet findConfigPet(String petName)
Get the pet with the given name as defined in the "pet" section of the config. If no pet with this name is found, _null_ is returned. A pet is a global resource, so you cannot have two pets with the same name in different sections.
