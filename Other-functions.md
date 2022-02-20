# Text Manager
### findText
    public String findText(String name, CommandSender sender)
This is a multilanguage feature. It gets the localized text for a given TextID. The texts are stores in the message.yml file.

### getLocalizedFullErrorMessage
    public String getLocalizedFullErrorMessage(OstereierException oe, CommandSender sender)
This is a multilanguage feature. It gets the localized error text for a given Ostereier-Exception. The texts are stores in the message.yml file.

# PermissionManager
	public boolean hasCommandPermission(CommandSender sender, UserAction action) {
		return permissionManager.hasCommandPermission(sender, action);
	}

	public boolean hasEditorPermission(CommandSender sender) {
		return permissionManager.hasEditorPermission(sender);
	}

	public boolean hasGamePermission(CommandSender sender) {
		return permissionManager.hasGamePermission(sender);
	}

	public boolean hasShopPermission(CommandSender sender) {
		return permissionManager.hasShopPermission(sender);
	}

	public boolean hasAdminPermission(CommandSender sender) {
		return permissionManager.hasAdminPermission(sender);
	}

	public boolean hasNotifyPermission(CommandSender sender) {
		return permissionManager.hasNotifyPermission(sender);
	}


