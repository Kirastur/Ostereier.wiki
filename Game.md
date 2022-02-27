# Overview
The game is the main part of this plugin. It implemens the easteregg hunt by spawning the eggs and let the players collect them.

# Parameters in the section "editor"
First you have the option to configure which options the player can use to collect the eggs.

**Beware**: Not all mechanisms are working in all scenarios.
* Player in adventure-mode cannot use left-mouse-click.
* PickupItem can only be used on eggs of type "item".
* MoveToEgg can't be used if the egg is represented by a solid block.

_**These are limitations of mincecraft which we can't overcome.**_
   
### collectUsingPlayerLeftClick
    collectUsingPlayerLeftClick: true|false
_Default: true_

Players can collect eggs by left-clicking.

### collectUsingPlayerRightClick
    collectUsingPlayerRightClick: true|false
_Default: true_

Players can collect eggs by right-clicking.

### collectUsingPlayerMoveToEgg
    collectUsingPlayerMoveToEgg: true|false
_Default: false_

Players can collect eggs moving next to the egg.
   
### collectUsingPlayerPickupItem
    collectUsingPlayerPickupItem: true|false
_Default: false_

Players can collect eggs using the micecraft item pickup meachanism (the player must move or stay inside the pickup-radius of the item).

## Default sound settings, e.g. for the pickup-sound
### pickupSoundVolume
    pickupSoundVolume: Double
_Default: 1.0_

### pickupSoundPitch
    pickupSoundPitch: Double
_Default: 0.0_

## protectedAreaAroundEggs
    protectedAreaAroundEggs: Integer
_Default: 2_

The area around a spawed egg is protected for modifications, so a player cannot accidently place or remove a block when he intend to collect an egg.
