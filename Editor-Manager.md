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

### placeEgg(Coordinate coordinate)
    public void placeEgg(Coordinate coordinate) throws OstereierException
Place an egg at the given [[Coordinate]]. Uses the template which was set with setCurrentTemplate before, or a default template if none was set.

### removeEgg(Coordinate coordinate) throws OstereierException
    public void removeEgg(Coordinate coordinate) throws OstereierException
Remove an egg from the given [[Coordinate]].

### playerPlaceClick
    public void playerPlaceClick(Location clickLocation, BlockFace blockFace) throws OstereierException
Handles the action that must be performed when a player wants to place an egg (e.g. by clicking the left mouse button). If the player clicks on the ground, this means the egg should be placed at the position on top of the ground. If the player clicks to a block next to him, this means the egg shoud be placed in the line of sight direct before the block. And so on...

An exception is thrown if it is not possible to place the egg at the desired position, e.h. an egg ca

### playerRemoveClick
    public void playerRemoveClick(Location clickLocation, BlockFace blockFace) throws OstereierException
Handles the action that must be performed when a player wants to remove an egg (e.g. by clicking the right mouse button). This function respects that the egg itself is not clickable so it looks for an egg placed in line of sight, and so on...

### enterEditorMode(World world)
    public void enterEditorMode(World world) throws OstereierException
Start the editor in the given world. Allp layers having the _ostereier.editor_ permission can place eggs in this world now. The editor can only be active in one world at the same time.

public void enterEditorMode(World world, ConfigTemplate initialTemplate, boolean isHidden)
public void leaveEditorMode() throws OstereierException
public void refreshEditorEggs() throws OstereierException

