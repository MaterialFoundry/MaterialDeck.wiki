### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

Material Deck currently supports a few External Foundry modules.<br>
Some of these are integrated within the various actions, while others can be found in the 'External Modules' action.

# Integrated Modules
* [Advanced Macros](https://github.com/CDeenen/MaterialDeck/wiki/Macro-Action#macro-arguments)
* [Custom Hotbar](https://github.com/CDeenen/MaterialDeck/wiki/Macro-Action#mode-hotbarvisible-hotbarcustom-hotbar)

# External Modules Action
Using the External Modules Action, you can control and display aspects of some modules.<br>
<br>
The following modules are supported:
* [FXMaster](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#fx-master)
* [GM Screen](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#gm-screen)
* [Lock View](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#lock-view)
* [Monk's Active Tile Trigger](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#monks-active-tile-triggers)
* [Not Your Turn!](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#not-your-turn)
* [Shared Vision](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#shared-vision)
* [Simple Calendar](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#simple-calendar)
* [Soundscape](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#soundscape)
* [Trigger Happy](https://github.com/CDeenen/MaterialDeck/wiki/External-Modules#trigger-happy)

## Fx Master
[Fx Master](https://foundryvtt.com/packages/fxmaster/) allows you to create weather and filter overlays.

#### Type
* Weather Controls - Control Fx Master weather controls
* Colorize Effects - Draw a colored overlay
* Filters - Overlay a filter

#### Further Settings
The further settings correspond with the setting available to each effect/filter. Refer to the Fx Master [documentation](https://github.com/ghost-fvtt/fxmaster/blob/main/README.md) for more info

## GM Screen
[GM Screen](https://foundryvtt.com/packages/gm-screen/) is a module that allows you to create a GM Screen. By assigning this function to a button, you can open and close the GM screen with that button.

## Lock View
[Lock View](https://foundryvtt.com/packages/LockView/) gives the GM various options to lock or control the view of players. Using MD you can assign buttons to lock the pan and zoom of players, and to enable or disable the bounding box.

## Monk's Active Tile Triggers
[Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles) allows you to add functionality to triggers, such as teleporting, hiding characters, etc.<br>
With this function you can activate or deactivate the tiles. To do so, fill in the tile id for the tile you want to activate/deactive.

#### Finding the Tile Id
To find the tile id, open the console (F12) and make sure you're in the 'Console' tab. Select the tile you want to find the id for and fill in the following command at the bottom of the console:
`game.canvas.tiles.controlled[0].id` <br>
It should return something like `'hCTBbLAMY92bLqUD'`. Copy this (without colons) into the 'Tile id' field.

## Not Your Turn!
[Not Your Turn!](https://foundryvtt.com/packages/NotYourTurn/) can block player movement when it's not their turn, or it can always block it. MD can enable or disable these blocks.

## Shared Vision
[Shared Vision](https://foundryvtt.com/packages/SharedVision/) is a module that gives the GM various options to share the vision of tokens with players. There's a 'Global Shared Vision' option that can be toggled using MD.

## Simple Calendar
[Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) adds calendar functionality to Foundry.<br>
This function can be used to display the in-game time and date on the Stream Deck, and advance or recede the time.<br>
Select how you want to display the time and/or date, and configure what to do when you click the button.<br>
By checking 'Display Running' a green border is added around the button to indicate whether the in-game clock is running.

## Soundscape
[Soundscape](https://foundryvtt.com/packages/soundscape) adds complex audio playback capabilities to Foundry. It gives access to an 8-channel mixer and a soundboard.<br>
Using this function you can control certain things on the mixer or soundboard, such as muting channels, starting/stopping channels or sounds, etc.<br>
Select whether the button should target the mixer or soundboard, set the channel or sound number and select what the button should do.

## Trigger Happy
[Trigger Happy](https://foundryvtt.com/packages/trigger-happy/) can add triggers to Foundry. Using this function you can enable or disable the triggers.





