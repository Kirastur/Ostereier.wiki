# Overview
An egg can have different modes. One of this mode is ANIMAL, where the egg is repesented by a Living Entity. Every kind of Living Entity has different customization options, e.g. _variant_, _style_ or _color_. We cannot handle that all in the Ostereier plugin. So we create only the base animal and sent this event to let you cusotomize the entity before it is drawn. 

# OstereierRefineAnimalEvent class
### getLivingEntity
    public LivingEntity getLivingEntity()
Get the Living Entity you had to customize.

### setLivingEntity
    public void setLivingEntity(LivingEntity livingEntity)
If you don't like the pre-made Living Entity, you can completely throw it away, and replace it with a fresh made one. But then you are responsible for avoiding player attack etc.

### getConfigEgg
    public ConfigEgg getConfigEgg()
Get the configuration the animal belongs to.

### isEditor
    public boolean isEditor()
Perhaps you want to draw the animal in another way if your are in editor than in game. Here you can distinguish.
