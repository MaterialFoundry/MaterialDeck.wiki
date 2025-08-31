### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

The token action gives you some options to display stats of tokens in Foundry, and can be set up to do some things when you press the button, for example center the view on that token, or open the token's character sheet.<br>
See the image below for an example on how to set up a token control screen.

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

<h4>Game Systems</h4>
The Stream Deck application automatically detects what game system you're using, as long as Foundry is running and connected. If not, it will default to DnD 5e. In the module settings it is possible to configure a system override, which will force MD to use a specific system.<br>
System-specific options, such as the some 'stats' or 'on-click' options, can result in blank fields in the property inspector, when switching from a system that supports them to one that doesn't.<br>

<h1>Overview</h1>

* [Token Selection](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#token-selection)
* [Mode](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#mode)
  * [Token Mode](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#token-mode)
    * [Stats](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#stats)
      * [Custom Stats](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#custom-stats)
    * [On Click](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#on-click)
      * [Custom On Click](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#custom-on-click)
      * [Set Vision & Light](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#set-vision--light)
      * [Set Token Wildcard Image](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#set-token-wildcard-image)
  * [Inventory, Features & Spellbook Modes](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#inventory-features--spellbook-modes)
  * [Offsets](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#offsets)
* [Icon, Name & Background](placeholder)

<h1>Token Selection</h1>
The first 2 options ('Page-Wide Token' and 'Token') determine which token (or actor) will be used for the action.
Using the 'Token' dropdown menu, you can select between the following options:

<ul>
  <li><b>Selected Token</b>: The currently selected token</li>
  <li><b>Token Name</b>: Specify the token name in the 'Name' box</li>
  <li><b>Actor Name</b>: Specify the actor name in the 'Name' box</li>
  <li><b>Token Id</b>: Specify the token id in the 'Id' box</li>
  <li><b>Actor Id</b>: Specify the actor id in the 'Id' box</li>
</ul>

<h4>Token/Actor Name</h4>
Fill in the complete token or actor name. The first token or actor with that name that the module finds will be selected.

<h4>Token/Actor Id</h4>
Each token and actor has a unique id, using this you can be sure that the correct token/actor is selected.<br>
<br>
To find the token/actor id, open the console (press F12, make sure you're in the 'Console' tab). At the bottom there should a a field where you can write commands. First select the token you want the token or actor id from and enter the following in the field:<br>

`console.log("Token id:", game.canvas.tokens.controlled[0].id, " Actor id:", game.canvas.tokens.controlled[0].actor.id)`
<br>
It should return something like: 
`Token id: dQI2JudPTjw9j738  Actor id: HmrqCnyhEMvb0aDR`
, where the first 'code' is the token id and the second is the actor id. Fill this in in the 'Id' field in the Stream Deck app.

<h4>Page-Wide Token</h4>
All 'Token' actions with 'Page-Wide Token' enabled, will use the same token, so if you change, for example, the token name, this will change for all those actions. This allows for you to quickly reconfigure a page, or use the 'Set Page-Wide Token' 'On Click' option to change the token selection using a button press.

You could, for example, populate the top row of your Stream Deck with all PC tokens (by selecting those tokens by name), and configure them all to set the page-wide token to their token. If you then populate the rest of the Stream Deck with other 'Token' actions, you can quickly change what token the buttons are applied to.

<h1>Mode</h1>
The Token Action has multiple modes to select from:
<ul>
  <li><b>Token</b>: Display token stats, and perform on click actions such as moving the token or rolling for skill checks</li>
  <li><b>Inventory</b>: Display an inventory item and perform rolls using that item</li>
  <li><b>Features</b>: Display a token feature and perform rolls using that feature</li>
  <li><b>Spellbook</b>: Display a spell and roll for that spell</li>
  <li><b>Offsets</b>: Allows you to configure an offset so you can scroll through more items, features and spells</li>
</ul>

<h2>Token Mode</h2>
The Token mode can be used to display stats of a token or actor, such as its hit points, armor class or ability scores. You can configure the stats to display, and what to do when you click the button.

<h3>Prepend Title</h3>
Material Deck gives you the option to display text on the Stream Deck buttons, for example the statistics like HP. If 'Display Name' has been selected, the name of the token will always be displayed first followed by the selected statistic, for example:

`Akra 4/9`
Where 'Akra' is the token name and '4/9' is the current and max HP.<br>
Using the 'Prepend Title' field, you can add some text before the statistic. So if you were to fill in 
`HP: `, the resulting text would be:
`Akra HP: 4/9`

<h3>Stats</h3>
With the 'Stats' dropdown menu, you can select what to display on the button. 

The stats that are available will depend on the game system, and will usually include the most important stats of that system. Other stats that are not available can be added using the 'Custom' option.

<h4>Custom Stats</h4>
By selecting 'Custom', you can enter a formula to get any stat from a token by filling in the path the the desired stat (from the token or actor object).<br>
For example, to get the strength modifier in dnd5e, you'd use the path:

`actor.system.abilities.str.mod`
<br> Any stat you want to display needs to be prefixed by '@', and surrounded by square brackets '[' and ']'.<br>
<br>
So for the strength modifier, you'd fill in: 
`[@actor.system.abilities.str.mod]`.<br>
You can add text around it: 
`STR: [@actor.system.abilities.str.mod]`<br>
And use multiple stats: 
`STR: [@actor.system.abilities.str.mod] DEX: [@actor.system.abilities.dex.mod]`<br>
Besides actor data you can also get token data, for example the token name:
`[@token.name]`<br>
Or the token's sight:
`[@token.document.sight.range] Ft.`

<br>
You can also perform a simple 'if' comparison. For example, if you want the Stream Deck to display 'Token is strong' when a token has a strength modifier of 3 or higher and 'Token is weak' for lower than 3, you could use the following formula:<br>
`Token is [if(@actor.system.abilities.str.mod >= 3) then(strong) else(weak)]`<br>
Or to display the highest value of either the wisdom or intelligence:<br>
`[if(@actor.system.abilities.wis.mod > @actor.system.abilities.int.mod) then(@actor.system.abilities.wis.mod) else(@actor.system.abilities.int.mod)]`<br>
You can use the following comparison operators: `==`, `<`, `>`, `<=`, `>=`<br>
'if then' statements and nested if statements are not supported.

<h3>On Click</h3>
Using 'On Click', you can perform something by pressing the button.<br>
Most should be self-explanatory, but some are described below.

<h4>Custom On Click</h4>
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
For example, to get the hit points in dnd5e, you'd use the path `actor.system.attributes.hp.value`.<br>
Any path you want needs to be prefixed by '@', and surrounded by square brackets '[' and ']'.<br>
So in for the hp you'd fill in `[@actor.system.attributes.hp.value]`<br>
<br>
`[@this]` is a shorthand for whatever data path you have to the left of the '=' sign.<br>
<br>
Here are some examples:<br>
Set the walking speed to 25 feet: `[@actor.system.attributes.movement.walk] = 25`<br>
Increment the HP by 1: `[@actor.system.attributes.hp.value] = [@this] ++`<br>
Increment the HP by 1 but limit to the max hp: `[@actor.system.attributes.hp.value] = [@this] ++ <= [@actor.system.attributes.hp.max]`<br>
Set the AC to 10 plus the DEX modifier: `[@actor.system.attributes.ac.value] = 10 + [@actor.system.abilities.dex.mod]`<br>
<br>
Currently you cannot use shorthand notation such as `[@actor.system.attributes.hp.value] ++` or `[@actor.system.attributes.hp.value] += 1`. Instead you will need to use one of the following methods:<br>
`[@actor.system.attributes.hp.value] = [@actor.system.attributes.hp.value] ++`<br>
`[@actor.system.attributes.hp.value] = [@actor.system.attributes.hp.value] + 1`<br>
`[@actor.system.attributes.hp.value] = [@this] ++`<br>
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
`[@actor.system.attributes.movement.walk] = 25 ; [@actor.system.attributes.hp.value] = [@this] ++`<br>
Or increment the HP by 1 and call the macro 'moveToken':<br>
`[@actor.system.attributes.hp.value] = [@this] ++ ; @macro moveToken 1 0`

<h4>Move Token</h4>
Select a direction for the token to move to. The token will move 1 grid space in that direction when the button is pressed.

<h4>Rotate Token</h4>
You can rotate the token in one of two ways:
<b>Rotate to Value</b>: Set a value in degrees in the 'Value' field and the token will rotate to that value. For example, 0 is the normal orientation, 90 is rotated 90 degrees.
<b>Rotate by Value</b>: Set a value in degrees in the 'Value' field and the token will rotate that value relative to it's current rotation. For example, if it is currently rotated 90 degrees, setting the value to -10 will rotate it to 80 degrees.

<h4>Set Vision & Light</h4>
If 'Set Vision' was selected at 'On Click', a lot of vision settings appear. They behave identical to the settings in the Vision tab the Token Configuration screen in Foundry. Refer to the Token Configuration to find out what each setting does.<br>

<h5>Selection Boxes</h5>
The selection boxes all have a 'No Change' option. Selecting this will prevent that setting from being updated when pressing the button. Setting it to anything else will perform a change.

<h5>Number Fields</h5>
If no value is filled in, that value is not updated, so it is possible to set, for example, the 'Dim Light Radius' without affecting the 'Dim Vision' setting by keeping the 'Dim Vision' field empty.

<h5>Sliders & Color Selectors</h5>
Sliders and color selectors have a checkbox to their right. The values/color is only updated if that checkbox is selected.

<h4>Set Token Wildcard Image</h4>
You can change the token image if you use the wildcard image option that foundry provides click [here](https://foundryvtt.com/article/tokens/) for more info on how to set up wildcard images.<br>
When you set 'On Click' to 'Set Token Wildcard Image' you get the two new boxes in the PI: 'Wildcard Image' and 'Value'.

With 'Wildcard Image' you select what you want the button to do.<br>If it is set to 'Iterate Image' it will change the token image to a next one in the wildcard image list. How many images it iterates is set with the 'Value' input box.<br>
If you set 'Wildcard Image' to 'Set Image', it will set the image to the n'th image of the list, where 'n' is set using the 'Value' input box.<br>
By setting 'Wildcard Image' to 'Offset', you can offset the selected image by 'Value'. So if on one button you have 'Wildcard Image' set to 'Set Image' and 'Value' set to n, after pressing the button set to 'Offset', n will be n plus the offset value.

<h4>Toggle Condition</h4>
Select a condition and toggle it on or off with the button. The 'Remove All' option removes all conditions from the token.<br>
Some systems also give you the option to increase or decrease the condition.

<h4>Toggle CUB Condition</h4>
The <a href="https://github.com/death-save/combat-utility-belt">Combat Utility Belt</a> module gives you greater flexibility when it comes to conditions, such as adding custom conditions. To toggle one of these conditions, fill in the name of the condition in the 'Condition Name' field.

<h4>Dice Roll</h4>
Select a roll and roll it by pressing the button. The type of rolls and roll modes depend on the system.<br>
Usually you can select abilities, saves and skills.

<h5>Roll Mode</h5>
The types of roll modes available depend on the system. <br>
For example, for dnd5e, you have the following options:

1. Default: Rolls as is default in Foundry, opening a dialog box for further selection
1. Normal Roll: Roll normally (no advantage or disadvantage), skip the dialog box
1. Advantage: Roll with advantage, skip the dialog box
1. Disadvantage: Roll with disadvantage, skip the dialog box

<h2>Inventory, Features & Spellbook Modes</h2>
The 'Inventory', 'Features' and 'Spellbook' modes all function similarly, where they allow you to display (and roll) an item, feature or spell from the token.

<h3>Type/Spell Level</h3>
'Type' allows you to filter the selection down to, for example, weapons, active abilities, or level 2 spells. The available options depend on the 'Mode' and gaming system.

<h3>Selection</h3>
Here you can specify how the item, feature or spell is selected.
<ul>
  <li><b>Order</b>: Select a nr in the 'Nr' field, the item in that position of the iteam/feature/spell list will be selected (ordered as they appear in the character sheet)</li>
  <li><b>Name</b>: Fill in the item/feature/spell name in the 'Name' field, and the first item with that name will be selected</li>
  <li><b>Id</b>: Fill in the item/feature/spell id in the 'Id' field, and the item with that id will be selected</li>
</ul>

<h3>Display Uses/Quantity</h3>
Enabling this will display a box at the bottom of the button, displaying either the uses of a feature or spell, or the quantity of the item.

<h3>Display Name</h3>
Enabling this will display the name of the item/feature/spell on the Stream Deck

<h3>Display Icon</h3>
Enabling this will display the icon of the item/feature/spell on the Stream Deck

<h2>Offsets</h2>
Offsets can be used to scroll through the items, features or spells, for items/features/spells that have 'Selection' set to 'Order'.<br>

<h3>Item Absolute Offset</h3>
Set the offset using the 'Offset' field. This will add the 'Offset' value to the 'Nr' field of the selection.

<h3>Item Relative Offset</h3>
Set the offset using the 'Offset' field. Everytime you press the button, the offset increases or decreases by that value.

<h3>Display Item Offset</h3>
Display the current offset on the Stream Deck.

<h5>Prepend Title</h5>
Add text in front of the item offset value.

<h3>On Color</h3>
Sets the color of the ring that's shown on the button when the offset is set to the value set in the offset box.

<h3>Off Color</h3>
Sets the color of the ring that's shown on the button when the offset is set to the value set in the offset box.

<h1>Icon, Name & Background</h1>

<h3>Icon</h3>
Selects which icon should be displayed on the button:
<ul>
  <li><b>None</b>: Display no icon</li>
  <li><b>Token Icon</b>: Display the token icon</li>
  <li><b>Actor Icon</b>: Display the actor icon</li>
  <li><b>Default</b>: Display a 'default' icon, depending on the 'stat' option. For example, the 'HP' stat will display a heart, while the 'Speed' stat will display boots</li>
</ul>

<h3>Display Name</h3>
Toggles whether or not the button should display the token's name.

<h3>Background</h3>
Sets the background color. The icon needs to have transparent parts (so no jpeg).