During our plugin development we have found some odd behaviour inside minecraft we cannot explain. So we decided to build workarounds for these cases. If you have an idea why this happens or have a better solution, please write us on discord.

## Glowing and Shader
To get better overview where the eggs are placed in Editor-Mode, the Editor enables the _glow_-effect an all eggs. But unfortunately the glow is not visible as soon as you have enabled any shader (see https://github.com/sp614x/optifine/issues/3662 )

## Vault and Currencies
Vault does not support multiple currencies. If you use Vault as [[EconomyProvider]] you can only use the default currency as defined in the _defaultRewardCurrencyName_ configuration parameter. All transactions in other currencies are discarded.

## Adventure-Mode
In Adventure-Mode we don't get an event when the player presses the left mouse button. So we can't use collect-by-left-mouseclick for players in adventure-mode. Please enable at least one other collecting method in the _game_ section of the configuration file.

**Note:** Players in adventure-mode can't use the editor. This is by design.

## EssentialsX AntiBuild
If you use EssentialsX AntiBuild and prohibit interactions, the "You are not permitted to interact with ..." message is displayed when you pickup an egg, 
because EssentialsX does not check if the event is already cancelled. As a workaround, you can disable the message in EssentialsX config.

## HeliumBalloon
Sometimes you get an error "There is no egg at this location" if you try to remove a HeliumBalloon egg in Editor mode. You can ignore this message.

