The token action gives you some options to display stats of tokens in Foundry, and can be set up to do some things when you press the button, for example center the view on that token, or open the token's character sheet.<br>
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
#### Game Systems
The Stream Deck application automatically detects what game system you're using, as long as Foundry is running and connected. If not, it will default to DnD 5e.<br>
System-specific options, such as the some 'stats' or 'on-click' options, can result in blank fields in the property inspector, when switching from a system that supports them to one that doesn't.<br>
Currently 'DnD 5e', 'DnD 3.5e', 'Pathfinder 1e', 'Pathfinder 2e' and 'Shadow of the Demon Lord' are supported.<br>

### Token
The token drop-down box will allow you to set what token should be targeted for the button actions.
* Selected Token: The currently selected token
* Token Name: Specify the token name in the 'Name' box, it will display the first token with that name that Foundry can find
* Actor Name: Specify the actor name in the 'Name' box, it will display the first token of that actor that Foundry can find
* Token Id: Specify the token id in the 'Id' box, it will display the token with that id
* Actor Id: Specify the actor id in the 'Id' box, it will display the first token of that actor that Foundry can find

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
* Custom - Assign a custom on click action (see below)
* Center on Token - Centers the view on the selected token
* Open Character Sheet - Opens or closes the selected token's character sheet
* Open Token Config - Opens or closes the selected token's configuration screen
* Toggle Visibility - Toggles the visibility of the selected token
* Toggle Combat State - Toggles the combat state of the selected token
* Target Token - Targets the selected token
* Set Vision - Set the token's vision and lighting
* Set Token Wildcard Image - Change the token image to one of the tokens wildcard images (see below)
* Toggle Condition - Toggles a condition on the selected token
* Toggle CUB Condition - Toggles a [Combat Utility Belt](https://foundryvtt.com/packages/combat-utility-belt/) condition
* Toggle Initiative - Toggle the initiative (Shadow of the Demon Lord only)

#### Custom 'On Click' Function
<b>Please note that this function is quite powerful, but can seriously mess up tokens and actors if you're not careful with the targets. Please make sure you fill in the correct path and create a test character to test it out on first!</b><br>
<br>
By selecting 'Custom', you can modify a value in the token or actor object. When you select 'Custom' you will get a new 'Formula' input box.<br>
In 'Formula' you can fill in the desired formula. You can use the following:
* Numbers - Any number you want
* Token and actor data -  see below
* Macros - see below
* `[@this]` - gets the value of 'target', see below
* `;` - separates multiple formulas/macros
* `=` - sets the target on the left of '=' to the value on the right
* `++` - add 1
* `--` - subtract 1
* `+` - addition
* `-` - subtraction
* `*` - multiplication
* `/` - division
* `**` - exponentiation
* `%` - modulus
* `<`, `<=`, `>`, `>=` - limit the value
* Strings - see below

Forget about the proper order of operations, any operation is performed from left to right. Each operation must be separated by an empty space. A properly formatted formula has a 'target' in the form of token or actor data, followed by a '=', followed by either a value or a function.<br>
<br>
Token and actor data is the path the the desired data (from the token object).<br>
For example, to get the hit points in dnd5e, you'd use the path `actor.data.data.attributes.hp.value`.<br>
Any path you want needs to be prefixed by '@', and surrounded by square brackets '[' and ']'.<br>
So in for the hp you'd fill in `[@actor.data.data.attributes.hp.value]`<br>
<br>
`[@this]` is a shorthand for whatever data path you have to the left of the '=' sign.<br>
<br>
Here are some examples:<br>
Set the walking speed to 25 feet: `[@actor.data.data.attributes.movement.walk] = 25`<br>
Increment the HP by 1: `[@actor.data.data.attributes.hp.value] = [@this] ++`<br>
Increment the HP by 1 but limit to the max hp: `[@actor.data.data.attributes.hp.value] = [@this] ++ <= [@actor.data.data.attributes.hp.max]`<br>
Set the AC to 10 plus the DEX modifier: `[@actor.data.data.attributes.ac.value] = 10 + [@actor.data.data.abilities.dex.mod]`<br>
<br>
Currently you cannot use shorthand notation such as `[@actor.data.data.attributes.hp.value] ++` or `[@actor.data.data.attributes.hp.value] += 1`. Instead you will need to use one of the following methods:<br>
`[@actor.data.data.attributes.hp.value] = [@actor.data.data.attributes.hp.value] ++`<br>
`[@actor.data.data.attributes.hp.value] = [@actor.data.data.attributes.hp.value] + 1`<br>
`[@actor.data.data.attributes.hp.value] = [@this] ++`<br>
<br>
If you want to modify string data, such as a token name, any part to the right of '=' should not contain any maths, or you might get unexpected results.
If the string contains any empty spaces, you must surround the string with square brackets '[' and ']'.<br>
So, for example, to set the token name: `[@actor.name] = John` or `[@actor.name] = [John Doe]`. Setting it to `[@actor.name] = John Doe` will not work.<br>
<br>
You can trigger macros using `@macro macroName`.<br>
If you have [The Furnace](https://foundryvtt.com/packages/furnace) enabled, you can use The Furnace's advanced macros and call arguments. You can do this by simply adding the arguments after the macro name. For example, let's say you have the following macro to move the selected token x and y gridspaces, named 'moveToken':<br>

```
const newPosition = {
  x: token.x + args[0]*canvas.grid.size,
  y: token.y + args[1]*canvas.grid.size
};
await token.update(newPosition);
```
You would use, for example: `@macro moveToken 1 0` to move the token 1 gridspace in the x direction. <br>
If the name of you macro or any of the arguments has spaces in it, you have to surround the name with square brackets '[' and ']'. For example, if you macro is named `Test Macro`, you use `@macro [Test Macro]`.<br>
<br>
You can set multiple formulas or multiple macros to the same button by separating them with ';'. So you can increment the HP by 1 and set the walking speed to 25 feet with:<br>
`[@actor.data.data.attributes.movement.walk] = 25 ; [@actor.data.data.attributes.hp.value] = [@this] ++`<br>
Or increment the HP by 1 and call the macro 'moveToken':<br>
`[@actor.data.data.attributes.hp.value] = [@this] ++ ; @macro moveToken 1 0`
### Set Vision
If 'Set Vision' was selected at 'On Click', a lot of vision settings appear. They behave identical to the settings in the Vision tab the Token Configuration screen in Foundry.<br>
If no value is filled in, that value is not updated, so it is possible to set, for example, the 'Dim Light Radius' without affecting the 'Dim Vision' setting by keeping the 'Dim Vision' field empty.

#### Set Token Wildcard Image
You can change the token image if you use the wildcard image option that foundry provides click [here](https://foundryvtt.com/article/tokens/) for more info on how to set up wildcard images.<br>
When you set 'On Click' to 'Set Token Wildcard Image' you get the two new boxes in the PI: 'Wildcard Image' and 'Value'.

With 'Wildcard Image' you select what you want the button to do.<br>If it is set to 'Iterate Image' it will change the token image to a next one in the wildcard image list. How many images it iterates is set with the 'Value' input box.<br>
If you set 'Wildcard Image' to 'Set Image', it will set the image to the n'th image of the list, where 'n' is set using the 'Value' input box.<br>
By setting 'Wildcard Image' to 'Offset', you can offset the selected image by 'Value'. So if on one button you have 'Wildcard Image' set to 'Set Image' and 'Value' set to n, after pressing the button set to 'Offset', n will be n plus the offset value.

### Toggle Condition
If 'Toggle Condition' was selected at 'On Click', a dropdown menu appears with a list of conditions available in the current game system.<br>

### Toggle CUB Condition
Only works if [Combat Utility Belt](https://foundryvtt.com/packages/combat-utility-belt/) is installed and enabled.<br>
Allows you to toggle conditions from the CUB 'Condition Lab'. Just fill in the name of the condition in the 'Condition Name' field.

### Display Name
Toggles whether or not the button should display the token's name.

### Display Icon
Toggles whether or not the button should display the icon of the selected token.

### Background
Sets the background color. The icon needs to have transparent parts (so no jpeg).