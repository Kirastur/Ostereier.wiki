# Overview
This event is sent when the state of the editor changes. This can be:
* Starting the Editor
* Switching the Template
* Ending the Editor

# public class OstereierEditorChangeEvent extends Event

### isEditorActive
    public boolean isEditorActive()
Returns _true_ if the new state of the editor is "active" (this means the editor is started). And _false_ if the editor has ended.

### getWorld
    public World getWorld()
Get the world the editor is active. (The editor can only be active on one world.)

### getTemplate
    public ConfigTemplate getTemplate()
Get the new template (or the existing template if the template was not changed).

### getConfigEditor
    public ConfigEditor getConfigEditor()
Get the configuration for the editor as read from the _editor_ section of the plugin's config.yml file.

### isDisplayActive
    public boolean isDisplayActive()
Indicates if the eggs should be drawn. This is normally set to _true_, except you set the _hide_ parameter to _true_ in the _enterEditorMode_ API-function call.

### setDisplayActive
    public void setDisplayActive(boolean newDisplayActive)
Set the flag if eggs should be drawn in editor-mode. You would set this to false if you implement your own drawing mechanism or if you want to perform "hidden" editing by calling API-funcion calls.

### isStatusbarActive
    public boolean isStatusbarActive()
Indicates if the statusbar should be drawn. This is normally set to _true_, except you set the _hide_ parameter to _true_ in the _enterEditorMode_ API-function call. You can customize the statusbar-text by editing the _statusbarReadWrite_ and _statusbarReadOnly_ in the messages.yml config-file.

### setStatusbarActive
    public void setStatusbarActive(boolean newStatusbarActive)
Set the flag if the statusbar should be drawn in editor-mode. You would set this to false if you don't want to bother the players with this information or implement a custom notification.

### isListenerActive
    public boolean isListenerActive()
Indicates if the Editor is listening for player-based events. These events are needed to detect if a player wants to place or remove an egg. This is normally set to _true_, except you set the _hide_ parameter to _true_ in the _enterEditorMode_ API-function call.

### setListenerActive
    public void setListenerActive(boolean newListenerActive)
Set the flag if the Editor should listen to player-based events. If you set this to false, the players can't place and remove eggs on the map. You would disable this only if you want to perform "hidden" editing by calling API-funcion calls.
