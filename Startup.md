# Overview
The "startup" configuration is only read at startup. It contains setting about the general plugin behaviour.

# Parameters in the section "startup"
## safeMode
_Default: true_

In principle you can use all Meterials as Icon for the eggs. But some Materials have special effects which we don't handle in our code. Therefore we only allow approved Materials as eggs. This is the "SafeMode". If you want to disable this check, set the option to _false_. **Do this on your own risk.**

**Note**: The safeMode will be removed in Version 1.5

## multiWorld
_Default: false_

In normal gamemode, the location of each egg is bound to a  specific world. So an egg placed in the normal "world" will not appear in the "nether". But if you are using Ostereier as a minigame, you may have more instances of the same map in different worlds. In this case, a worldcheck does not make sense. If you enable [[Multiworld]], the world-part of the location is ignored, so the egg can spawn in every world where the Ostereier game-mode is active.

## passiveMode
_Default: false_

In normal operation mode the Ostereier plugin initialize the Java objects on startup and register itself for the API. If you are an advanced software developer and and want to build you own Java objects on top of Ostereier, you neeed a custom [[Orchestrator]]. Since only one orchestrator can register ifself as an API, you must inhibit the out-of-the-box orchestrator to do this. This is controlled by setting the passiveMode.

## initialSanityCheckDelay
_Default: 10_

The sanity check removes orphaned eggs (e.g. from a server crash). This check can run a few seconds after the server start, when the initial world loading has finished. Here you can set the start delay for this one-time-check. Set this to "0" if you wand to disable the ckeck. The delay is given in seconds.
