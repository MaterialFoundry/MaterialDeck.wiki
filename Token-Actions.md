The token action gives you some options to display stats of the token that you have selected in Foundry, and can be set up to do some things when you press the button, for example center the view on that token, or open the token's character sheet.<br>
See the image below for an example on how to set up a token control screen. It has been taken from the provided example XL profile.

![](https://github.com/CDeenen/MaterialDeck/blob/Master/wiki/img/TokenControl.png)

Only the top row is set up using the token action, the other are set up using the Macro and Move actions.<br>
Button functions in the top row, from left to right:

* Back - Exits this folder to go back to the home page of the profile
* 2x empty
* Display name and icon
* Display HP
* Display AC
* Display movement speed
* Display initiative

# Configuration
### Display Name
Toggles whether or not the button should display the token's name

### Display Icon
Toggles whether or not the button should display the token's icon

### System
Sets the game system that you are using.<br>
This is only relevant for the displayed stats and the 'toggle condition' function (see below).<br>
Currently DnD 5e, DnD 3.5e and Pathfinder 2e are supported.<br>

### Stats
You can select a stat to be displayed on the button (under the name, if 'Display Name' is selected).<br>
You can choose between the following stats:
* Hit points
* Temporary hit points
* Armor class
* Shield hit points (pfe2 only)
* Movement speed
* Initiative
* Passive Perception (dnd5e only)
* Passive Investigation (dnd5e only)

Some of these have their own default icon (heart for HP, shield for AC, etc) that will be displayed if 'Display Icon' is deselected.

### On Click
Determines what Foundry should do when you press the button:
* Do Nothing - Does nothing
* Center on Token - Centers the view on the selected token
* Open Character Sheet - Opens the selected token's character sheet
* Open Token Config - Opens the selected token's configuration screen
* Toggle Visibility - Toggles the visibility of the selected token
* Toggle Combat State - Toggles the combat state of the selected token
* Target Token - Targets the selected token
* Toggle Condition - Toggles a condition on the selected token

### Background
Sets the background color. The icon needs to have transparent parts (so no jpeg).<br>
You set the color using hexadecimal values, and it must start with '#'.<br>
You could use a [color picker](https://htmlcolorcodes.com/color-picker/) to find the right hex value.