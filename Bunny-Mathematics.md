# Overview
The [[bunny]] is the mathematic distribution logic how eggs are spawned. You can use the internal bunny (which takes its configuration from the _bunny_ configuration section of the plugin's config.yml file) or define you own bunny. To build you own bunny, you must implement the following interface:

# public interface Bunny
### calculateEggsNeeded
    public int calculateEggsNeeded(World world, int activePlayer);
Calculate, how much eggs should exists in the world. The Game Manager then counts the existing eggs, build the difference to the demanded eggs and let the missing eggs spawn. Note: The real number of eggs on the map could be lower then expected, because as long as a collected egg is in cooldown, the egg still counts as placed.

### calculateEggLifetime
    public int calculateEggLifetime(World world, Coordinate coordinate, int activePlayer, ConfigEgg configEgg);
A spawned egg doesn't stay on the map forever. If it's not collected in a given time, it despawns to give another egg the chanche to spawn. This mechanism prevents that eggs placed on a nonreacheable or nonfindable position blocks the whole game. The value is queried once at spawntime.

### calculateRespawnDelay
    public int calculateRespawnDelay(World world, Coordinate coordinate, int activePlayer, ConfigEgg configEgg);
After an egg is collected by a player, the spawnpoint is blocked for other eggs for a specific amount of time (like a cooldown). This prevents that player only harvest eggs at easy-to-reach positions. (Note: Collected eggs in this cooldown state count as placed for the respawn algorithm). The respawn delay (the cooldown duration) here is queried once when the player collects the egg.

# Selecting the Bunny
You can replace the default bunny by a custom one in the _OstereierGameStartEvent_. You custom plugin must listen to this event and call `event.setCustomBunny` to set the desired bunny.

**Note**: The bunny does only control the number of eggs placed during thge game. If you want to change the eggs spawned itself, see [[GameEgg]].
