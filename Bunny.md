# Overview
The bunny is the mathematic distribution logic how eggs are spawned. With the editor you define the places where the eggs can spawn. The bunny calculates how many eggs should span in a world. This is a dynamic calculation with a lot of fine tuning parameters.

First you have a base rate. This is the expected value in an idle world. Ih a player collects an egg, the real number of eggs decreases, so the game must spawn another egg. Th avoid that a palyer stand still and simpy wait for the to swawn at the same time again, you should define more spawnpoints than possible eggs. Then the new egg searches a random free spawnpoint, so it's for the player not guaranteed that the egg will span on the place he waits on. To motivate him a bit more to move, after collecting an egg the swapnpoint is blocked for a while, so the next spawning eggs will sure be on another location.

To avoid for a player or a group of players to harvest many eggs in a shoht time, the respawn on the next egg does not immediately occures when an egg gets collected. Instead after collecting the game waits a few (or a few mode) seconds before it spawn the new egg too reach the target egg count in  the world.

If only one player is collecting eggs, he can very easy collect a lot of eggs in a short amount of time, because he gets alls spawning eggs. If multiple player are collecting the eggs, a singe player gets only a part pf the eggs spawned. This is unfair. So the spawning logic adjust the target number of spawned eggs according to the number of players actively collecting the eggs.

# Templates
Every spawnpoint is bound to a [[template]]. The template defines, which egg type spawns in which probability. If you uses more than one template in the world, then this probability is only valid for all spawnpoint having the same template. The spawnpoints itself are equal weighted. If the game should spawn an egg, it searches the list of free spawnpoint for a random spawnpoint. Then it reads the template behind this spawnpoint, and chooses an egg based of the eggs-probability from inside of this template.

# Parameters in the section "bunny"
## minConurrentEggs
    minConurrentEggs: Integer
_Default: 5:_

This is the base value for all ongoing calculation. It can increase if more player are joining the server. There is a grace period between collecting and respawing of an egg, so the real numer of eggs can be lower than the configured minimum if the players overharvest the world. 

## additionalEggsPerPlayer
    additionalEggsPerPlayer: Double
_Default: 0.5_

Increase number of concurrent eggs for each additional player collecting eggs. Only players are counted which are in the same world as the egg and have 
collected at least one egg within the last 60 seconds.
   
## maxConcurrentEggs
    maxConcurrentEggs: Integer
_Default: 20_
There is a hard limit of possible eggs, set by the number of configured spawnpoints. But you can define a lower maximum here. Even if more players join the server and therefore the number of spawend eggs increase, they can not exceed this limit here.

## minRespawnInterval
    minRespawnInterval: Integer (Seconds)
_Default: 20_

When a player collects an egg, the number of eggs on the map is reduced by one. Normally this results to instantly spawning a new egg on the map 
to reach the target egg count. But this is mostly not what the  gemedesigner wants. There should be a grace period between pickup and respawn.
This lowers the number of current eggs on the map. This grace period is random, here you define the minumum in seconds. 

Note: The respawn does not mean the same egg or the same spawnpoint, it does look to the number of "eggs placed" and "eggs needed"). 
   
## maxRespawnInterval
    maxRespawnInterval: Integer(Seconds)
_Default: 40_
   
This is the maximum duration of the grace period. See _minRespawnInterval_.
 
  # ReduceRespawnIntervalPerPlayer
   #
   # - While the minRespawnInterval and maxRespawnInterwal are static,
   # - we offer the option to dynamically adjust the RespawnIntervall by
   # - the number of active players. You can define how much the
   # - RespawnInterval should be reduced by each player collecting eggs.
   # - As in "additionalEggsPerPlayer", only players are counted
   # - which are in the same world as the egg and have 
   # - collected at least one egg within the last 15 minutes.
   # - Can have decimal places.
   reduceRespawnIntervalPerPlayer: 0.1
   
   # MaxEggLifetime
   #
   # - If an egg is not collected within an appropriate timeframe,
   # - the egg will despawn. This can happens e.g. if the 
   #-  hideout is too good for the player. So the egg
   # - disappears, and another egg can spawn at an other 
   # - random spawnpoint.
   # - The value is given in seconds.
   maxEggLifetime: 300









If more than one player is actively collecting eggs

