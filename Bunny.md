# Overview
The bunny is the mathematic distribution logic how eggs are spawned. With the editor you define the places where the eggs can spawn. The bunny calculates how many eggs should span in a world. This is a dynamic calculation.

First you have a base rate. This is the expected value in an idle world. Ih a player collects an egg, the real number of eggs decreases, so the game must spawn another egg. Th avoid that a palyer stand still and simpy wait for the to swawn at the same time again, you should define more spawnpoints than possible eggs. Then the new egg searches a random free spawnpoint, so it's for the player not guaranteed that the egg will span on the place he waits on. To motivate him a bit more to move, after collecting an egg the swapnpoint is blocked for a while, so the next spawning eggs will sure be on another location.

