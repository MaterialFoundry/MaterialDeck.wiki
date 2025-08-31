### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

### Introduction
This page contains installation instructions for Windows and OSX.<br>
Because the Stream Deck application is not available for Linux, you'll have to run a virtual machine to get it to work. There's separate instructions for Linux users [here](https://github.com/CDeenen/MaterialDeck/wiki/Linux-Instructions).

### Installing the module
1. In the configuration and setup screen, go to 'Add-on Modules'
1. Click 'Install Module' at the bottom
1. Either search for the module and install like any other module, or in the bottom, there's a textbox labeled 'Manifest URL', copy the following link into that:<br>
https://github.com/MaterialFoundry/MaterialDeck/releases/latest/download/module.json
1. Click the 'Install' button

### Installing gaming system specific sub-module
Gaming system related code requires a sub module which interacts with the core Material Deck module. These sub-modules need to be installed and enabled just like the core module.<br>
See [here](https://github.com/MaterialFoundry/MaterialDeck/wiki/Gaming-Systems) for a list of supported systems and further instructions.

### Installing the Stream Deck plugin
You first have to download and install the [Stream Deck software](https://www.elgato.com/en/gaming/downloads), you can then install the plugin:

1. Download the latest plugin file (com.cdeenen.materialdeck.streamDeckPlugin) from [here](https://github.com/MaterialFoundry/MaterialDeck_SD/releases) or get it from the Download Utility in the Foundry module (in the [module settings](https://github.com/MaterialFoundry/MaterialDeck/wiki/Module-Setup))
1. Double-click the file, this should open the Stream Deck software if it's not open yet
1. Press 'Install' in the pop-up

If that doesn't work, you can try the following:
1. Download the source code from [here](https://github.com/MaterialFoundry/MaterialDeck_SD)
1. Copy the 'com.cdeenen.materialdeck.sdPlugin' folder (in the Plugin folder) to `%appdata%\Elgato\StreamDeck\Plugins\` (Windows) or `~/Library/Application Support/com.elgato.StreamDeck/Plugins/` (OSX)
1. Restart the Stream Deck application.

### Installing a Stream Deck profile (optional)
Currently, there are profiles for the normal and XL Stream Deck variants, for both players (with '_player' in the file name) and DMs.<br>
You don't have to use these profiles, but they can serve as an example.
1. Download the latest profile (ending with .streamDeckProfile) from [here](https://github.com/MaterialFoundry/MaterialDeck_SD/releases)
1. Double-click the file, this should load the profile into the Stream Deck software
1. Alternatively, if that doesn't work, you can press the down arrow next to the current profile name, click 'Edit Profiles', click the down arrow at the bottom and select 'Import' and then navigate to the profile

### Installing Material Companion
Material Companion should be installed on the same computer that you have the Stream Deck connected to.<br>
Please refer to the Material Companion [documentation](https://github.com/MaterialFoundry/MaterialCompanion/wiki) for info on how to install and run Material Companion.<br>

**Some browsers, such as Brave, have a built-in adblocker that may prevent Foundry from connecting to Material Companion. If you run into connection issues, try disabling the adblocker (in brave: press the lion icon, and set the shields to 'down'), or use another browser like Chrome or Firefox.**