# Overview
The bunny is the mathematic distribution logic how eggs are spawned. With the editor you define the places where the eggs can spawn. The bunny calculates how many eggs should span in a world. This is a dynamic calculation with a lot of fine tuning parameters.

First you have a base rate. This is the expected value in an idle world. Ih a player collects an egg, the real number of eggs decreases, so the game must spawn another egg. Th avoid that a palyer stand still and simpy wait for the to swawn at the same time again, you should define more spawnpoints than possible eggs. Then the new egg searches a random free spawnpoint, so it's for the player not guaranteed that the egg will span on the place he waits on. To motivate him a bit more to move, after collecting an egg the swapnpoint is blocked for a while, so the next spawning eggs will sure be on another location.

To avoid for a player or a group of players to harvest many eggs in a shoht time, the respawn on the next egg does not immediately occures when an egg gets collected. Instead after collecting the game waits a few (or a few mode) seconds before it spawn the new egg too reach the target egg count in  the world.

If only one player is collecting eggs, he can very easy collect a lot of eggs in a short amount of time, because he gets alls spawning eggs. If multiple player are collecting the eggs, a singe player gets only a part pf the eggs spawned. This is unfair. So the spawning logic adjust the target number of spawned eggs according to the number of players actively collecting the eggs.

# Templates
Every spawnpoint is bound to a [[template]]. The template defines, which egg type spawns in which probability. If you uses more than one template in the world, then this probability is only valid for all spawnpoint having the same template. The spawnpoints itself are equal weighted. If the game should spawn an egg, it searches the list of free spawnpoint for a random spawnpoint. Then it reads the template behind this spawnpoint, and chooses an egg based of the eggs-probability from inside of this template.

# Parameters in the section "bunny"







If more than one player is actively collecting eggs

