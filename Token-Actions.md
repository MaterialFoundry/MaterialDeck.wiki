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
### System
Sets the game system that you are using.<br>
This is only relevant for the displayed stats and the 'toggle condition' function (see below).<br>
Currently 'DnD 5e', 'DnD 3.5e', 'Pathfinder 1e', 'Pathfinder 2e' and 'Shadow of the Demon Lord' are supported.<br>

### Stats
You can select a stat to be displayed on the button (under the name, if 'Display Name' is selected).<br>
You can choose between the following stats:
* None
* Custom (see below)
* Hit points
* Temporary hit points
* Armor class
* Shield hit points (all systems except dnd5e)
* Movement speed
* Initiative
* Passive Perception (dnd5e only)
* Passive Investigation (dnd5e only)

Some of these have their own default icon (heart for HP, shield for AC, etc) that will be displayed if 'Display Icon' is deselected.

#### Custom Stats
By selecting 'Custom', you can enter a formula to get any stat from a token by filling in the path the the desired stat (from the token object).<br>
For example, to get the strength modifier in dnd5e, you'd use the path `actor.data.data.abilities.str.mod`. Any stat you want to display needs to be prefixed by '@', and surrounded by square brackets '[' and ']'.<br>
<br>
So for the strength modifier, you'd fill in `[@actor.data.data.abilities.str.mod]`.<br>
You can add text around it: `STR: [@actor.data.data.abilities.str.mod]`<br>
And use multiple stats: `STR: [@actor.data.data.abilities.str.mod] DEX: [@actor.data.data.abilities.dex.mod]`<br>

### On Click
Determines what Foundry should do when you press the button:
* Do Nothing - Does nothing
* Center on Token - Centers the view on the selected token
* Open Character Sheet - Opens or closes the selected token's character sheet
* Open Token Config - Opens or closes the selected token's configuration screen
* Toggle Visibility - Toggles the visibility of the selected token
* Toggle Combat State - Toggles the combat state of the selected token
* Target Token - Targets the selected token
* Toggle Condition - Toggles a condition on the selected token
* Toggle Initiative - Toggle the initiative (Shadow of the Demon Lord only)
* Set Vision - Set the token's vision and lighting

### Condition
If 'Toggle Condition' was selected at 'On Click', a dropdown menu appears with a list of conditions available in the selected system.<br>
<b>Currently does not work if you've enabled Combat Utility Belt conditions</b>.

### Set Vision
If 'Set Vision' was selected at 'On Click', a lot of vision settings appear. They behave identical to the settings in the Vision tab the Token Configuration screen in Foundry.<br>
If no value is filled in, that value is not updated, so it is possible to set, for example, the 'Dim Light Radius' without affecting the 'Dim Vision' setting by keeping the 'Dim Vision' field empty.

### Display Name
Toggles whether or not the button should display the token's name.

### Display Icon
Toggles whether or not the button should display the icon of the selected token.

### Background
Sets the background color. The icon needs to have transparent parts (so no jpeg).