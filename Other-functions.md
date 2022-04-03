# Reload
### reload(CommandSender initiator)
    public void reload(CommandSender initiator) throws OstereierException
Reloads all parts of the configuration. The _initiator_ is only used for the admin notifications. The reload contains (in this order):

1. Reload the [[messages]]
1. Reload the configuration from config.yml
1. Reload [[Currencies]] and Shop [[Offers]]
1. Reload the design and spawnpoints by sending an [[OstereierReloadDesignEvent]]
1. Re-initialite the [[EconomyProvider]]
1. Re-initialize the [[Statistic Package]]

# Sanity Check
### performSanityCheck
    public int performSanityCheck(CommandSender initiator, World world)
Remove orphant eggs (eastereggs without a link to the current plugin, e.g. in because of a server crash). The _initiator_ is only used for the admin notifications.

# Status
### isDisabled
    public boolean isDisabled()
Returns _true_ if the orchestrator is already shut down (mostly as part of a server shutdown). In this state you cannot use any API-functions.

### getActiveIntegrations()
    public Set<String> getActiveIntegrations()
Returns a list of active integrations into other plugins. An integration is active if the appropriate flag is set in the _integration_ config section and the plugin was found on the server.

# Text Manager
### findText
    public String findText(String name, CommandSender sender)
This is a multilanguage feature. It gets the localized text for a given TextID. The texts are stores in the message.yml file.

### getLocalizedFullErrorMessage
    public String getLocalizedFullErrorMessage(OstereierException oe, CommandSender sender)
This is a multilanguage feature. It gets the localized error text for a given Ostereier-Exception. The texts are stores in the message.yml file.

# PermissionManager
### hasCommandPermission
    public boolean hasCommandPermission(CommandSender sender, UserAction action)
Check if the player has the permission for a given action inside of the `/ostereier` resp. `/erastergg` command.

### hasEditorPermission
    public boolean hasEditorPermission(CommandSender sender)
Check if the player has the permission to place and remove eggs in the editor-mode.

### hasGamePermission
    public boolean hasGamePermission(CommandSender sender)
Check if the player has the permission to collect eggs in the game-mode.

### hasShopPermission
    public boolean hasShopPermission(CommandSender sender)
Check if the player has the permission to use the ostereier-shop (regardless of the way the open was requested).

### hasAdminPermission
    public boolean hasAdminPermission(CommandSender sender)
Check if the player has the permission to use the `/osteradmin` resp. `/easteradmin` command (including all actions there).

### hasNotifyPermission
    public boolean hasNotifyPermission(CommandSender sender)
Check if the player should receive notifications, e.g. when a game has started, or a Java exception occures inside the scheduler.
