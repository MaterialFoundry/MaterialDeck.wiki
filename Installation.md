### Introduction
This page contains installation instructions for Windows and OSX.<br>
Because the Stream Deck application is not available for Linux, you'll have to run a virtual machine to get it to work. There's separate instructions for Linux users [here](https://github.com/CDeenen/MaterialDeck/wiki/Linux-Instructions).

### Installing the module
1. In the configuration and setup screen, go to 'Add-on Modules'
1. Click 'Install Module' at the bottom
1. Either search for the module and install like any other module, or in the bottom, there's a textbox labeled 'Manifest URL', copy the following link into that:<br>
https://raw.githubusercontent.com/CDeenen/MaterialDeck/Master/module.json
1. Click the 'Install' button

### Installing the Stream Deck plugin
You first have to download and install the [Stream Deck software](https://www.elgato.com/en/gaming/downloads)
You can then get the plugin either from the Stream Deck store, or install it manually

#### Stream Deck Store
**At this point in time you should not get the plugin from the store**
1. Open the Stream Deck application
1. Press 'More Actions' in the lower right
1. Search (top right) or scroll to find Material Deck
1. Press the 'Install' button

When there's an update for the plugin, an 'Update' button will appear here

#### Manually
1. Download the latest plugin file (com.cdeenen.materialdeck.streamDeckPlugin) from [here](https://github.com/CDeenen/MaterialDeck_SD/releases) or get it from the Download Utility in the Foundry module (in the [module settings](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup))
1. Double-click the file, this should open the Stream Deck software
1. Press 'Install' in the pop-up

If that doesn't work, you can try the following:
1. Download the source code from [here](https://github.com/CDeenen/MaterialDeck_SD)
1. Copy the 'com.cdeenen.materialdeck.sdPlugin' folder (in the Plugin folder) to `%appdata%\Elgato\StreamDeck\Plugins\` (Windows) or `~/Library/Application Support/com.elgato.StreamDeck/Plugins/` (OSX)
1. Restart the Stream Deck application.

### Installing the Stream Deck profile (optional)
Currently, there are profiles for the normal and XL Stream Deck variants, for both players (with '_player' in the file name) and DMs. Additionally theres the 'MaterialDeck-Kruvek' profile for the normal Stream Deck that was made by a user and might be worth giving a try.<br>
You don't have to use these profiles, but they can serve as an example.
1. Download the latest profile (ending with .streamDeckProfile) from [here](https://github.com/CDeenen/MaterialDeck_SD/releases)
1. Double-click the file, this should load the profile into the Stream Deck software
1. Alternatively, if that doesn't work, you can press the down arrow next to the current profile name, click 'Edit Profiles', click the down arrow at the bottom and select 'Import' and then navigate to the profile

### Installing Material Server
Material Server should be installed on the same computer that you have the Stream Deck connected to.
1. Download the latest version for your operating system [here](https://github.com/CDeenen/MaterialServer/releases) or get it from the Download Utility in the Foundry module (in the [module settings](https://github.com/CDeenen/MaterialDeck/wiki/Module-Setup))
1. Extract the archive
1. Double-click the MaterialServer file to start the server (needs to be done every time you want to use the module)

This generally works for Windows, but you might run into issues with MacOS or Linux. Please look [here](https://github.com/CDeenen/MaterialServer/blob/master/README.md#starting-the-app) for more information

**Some browsers, such as Brave, have a built-in adblocker that may prevent Foundry from connecting to Material Server. If you run into connection issues, try disabling the adblocker (in brave: press the lion icon, and set the shields to 'down'), or use another browser like Chrome or Firefox.**