# Overview
In the Ostereier-Editor the GameMaster places the eggs at different spawnpoints. The editor can only be active in one world at the same time. There are more restictions if you user the Multiworld-feature.

# API-functions
### isEditorActive
    public boolean isEditorActive()
Returns _true_, if the editor is active, and _false_ if not.

### getEditorWorld
    public World getEditorWorld()
If the editor is active, returns the world in which it is.

### getCurrentTemplate
    public ConfigTemplate getCurrentTemplate()
Get the configuration template which is currently used to place eggs.

### setCurrentTemplate
    public void setCurrentTemplate(ConfigTemplate newTemplate)
Set the template which should be used for placing the eggs.

### placeEgg
    public void placeEgg(Coordinate coordinate) throws OstereierException
Place an egg at the given [[Coordinate]]. Uses the template which was set with setCurrentTemplate before, or a default template if none was set.

### removeEgg
    public void removeEgg(Coordinate coordinate) throws OstereierException
Remove an egg from the given [[Coordinate]].

### playerPlaceClick
    public void playerPlaceClick(Location clickLocation, BlockFace blockFace) throws OstereierException
Handles the action that must be performed when a player wants to place an egg (e.g. by clicking the left mouse button). If the player clicks on the ground, this means the egg should be placed at the position on top of the ground. If the player clicks to a block next to him, this means the egg shoud be placed in the line of sight direct before the block. And so on...

An exception is thrown if it's not possible to place the egg at the desired position, e.g. an egg can't be placed on top of another egg.

### playerRemoveClick
    public void playerRemoveClick(Location clickLocation, BlockFace blockFace) throws OstereierException
Handles the action that must be performed when a player wants to remove an egg (e.g. by clicking the right mouse button). This function respects that the egg itself is not clickable so it looks for an egg placed in line of sight, and so on...

### enterEditorMode 
    public void enterEditorMode(CommandSender initiator, World world) throws OstereierException
    public void enterEditorMode(CommandSender initiator, World world, ConfigTemplate initialTemplate, boolean isHidden) throws OstereierException
Start the editor in the given world. All players having the _ostereier.editor_ permission can place eggs in this world now. The editor can only be active in one world at the same time. The _initiator_ is only used for the admin notifications.

You can optional set a template at start. If no template is given, the last selected template (or the default template) is used. If you set the `isHidden` Flag, the three modules _display_, _statusbar_ and _listener_ are not active, so you can use the editor in a silent way where you can place and remove eggs only using the API-functions (without player's notice). 

### leaveEditorMode
    public void leaveEditorMode(CommandSender initiator) throws OstereierException
Stop the editor. The _initiator_ is only used for the admin notifications.

### refreshEditorEggs
    public void refreshEditorEggs() throws OstereierException
Redraw all eggs in the editor-mode.


