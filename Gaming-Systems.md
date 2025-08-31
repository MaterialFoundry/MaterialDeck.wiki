### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

Starting with v1.7.0, all gaming-system related code has been split up into separate modules.

## Supported Systems
The following gaming systems are supported:
|System|Material Deck Module|Project Source|Author|
|------|--------------------|--------------|------|
|[Dungeons & Dragons 3.5e](https://foundryvtt.com/packages/D35E) | [Material Deck - Dungeons & Dragons 3.5e](https://foundryvtt.com/packages/materialdeck-dnd35e) | [link](https://github.com/MaterialFoundry/MaterialDeck_DnD5e)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Dungeons & Dragons 5e](https://foundryvtt.com/packages/dnd5e) | [Material Deck - Dungeons & Dragons 5e](https://foundryvtt.com/packages/materialdeck-dnd5e) | [link](https://github.com/MaterialFoundry/MaterialDeck_DnD5e)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Forbidden Lands](https://foundryvtt.com/packages/forbidden-lands) | [Material Deck - Forbidden Lands](https://foundryvtt.com/packages/materialdeck-forbidden-lands) | [link](https://github.com/MaterialFoundry/MaterialDeck_Forbidden-Lands)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Pathfinder 1](https://foundryvtt.com/packages/pf1) | [Material Deck - Pathfinder 1](https://foundryvtt.com/packages/materialdeck-pf1) | [link](https://github.com/MaterialFoundry/MaterialDeck_PF1)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Pathfinder 2e](https://foundryvtt.com/packages/pf2e) | [Material Deck - Pathfinder 2e](https://foundryvtt.com/packages/materialdeck-pf2e) | [link](https://github.com/MaterialFoundry/MaterialDeck_PF2e)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Shadow of the Demon Lord](https://foundryvtt.com/packages/demonlord) | [Material Deck - Shadow of the Demon Lord](https://foundryvtt.com/packages/materialdeck-demonlord) | [link](https://github.com/MaterialFoundry/MaterialDeck_DemonLord)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Starfinder](https://foundryvtt.com/packages/sfrpg) | [Material Deck - Starfinder](https://foundryvtt.com/packages/materialdeck-sfrpg) | [link](https://github.com/MaterialFoundry/MaterialDeck_SFRPG)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Star Wars FFG](https://foundryvtt.com/packages/starwarsffg) | [Material Deck - Star Wars FFG](https://foundryvtt.com/packages/materialdeck-starwarsffg) | [link](https://github.com/MaterialFoundry/MaterialDeck_StarWarsFFG)|[Material Foundry](https://github.com/MaterialFoundry)|
|[Warhammer Fantasy Roleplay 4e](https://foundryvtt.com/packages/wfrp4e) | [Material Deck - Warhammer Fantasy Roleplay 4e](https://foundryvtt.com/packages/materialdeck-wfrp4e) | [link](https://github.com/MaterialFoundry/MaterialDeck_WFRP4e)|[Material Foundry](https://github.com/MaterialFoundry)|

## Unsupported Systems
If your gaming system is not supported, it does not automatically mean that you cannot use system-specific features of Material Deck. Many systems are very similar to each other, this means that you might be able to get away with installing a different system. Good ones to try are 'Dungeons & Dragons 5e' and 'Dungeons and Dragons 3.5e', since many systems are based on those.<br>
When installing a different system than your actual gaming system, Material Deck will by default not recognise it. However, you can force Material Deck to use any system by setting the 'System Override' in the [module settings](https://github.com/MaterialFoundry/MaterialDeck/wiki/Module-Setup).

## Installation
The system modules can be installed from the Add-on Modules page in the Foundry setup.<br>
Search for one of the modules mentioned above and press install.<br>
Just like any other module, you have to enable the module in the 'Manage Modules' page in your game world.

## Maintenance
I'm looking for developers who want to (help) maintain these systems. If you're interested, please let me know.

## Developing For New Systems
There is a [system template](https://github.com/MaterialFoundry/MaterialDeck_SystemTemplate) available to make developing new systems easier.<br>
Follow the steps in the readme to properly configure your module.