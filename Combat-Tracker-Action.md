### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

The Combat Tracker action has function to control the combat, and display Foundry's combat tracker.<br>
See the image below for an example on how to set up a combat tracker screen. It has been taken from the provided example XL profile.

![](https://github.com/CDeenen/MaterialDeck/blob/Master/wiki/img/CombatTracker.png)

Button functions in the image:
Top row, from left to right:
* Back - Exits this folder to go back to the home page of the profile
* Mode: Current Turn's Combatant
* Other buttons, Mode: Function

Other rows show the combatants in the initiative tracker

# Configuration
## Mode
Select the mode of the action:
* Combatants - Display information of combatants in the combat tracker
* Current Turn's Combatant - Display information on the combatant whose turn it is right now
* Function - Control the combat turns and rounds

## Mode: Combatants & Current Turn's Combatant
Display information of combatants in the combat tracker. When the mode is set to 'Combatants', a yellow ring will be displayed around the token whose turn it is.

### Combatant Nr - Combatants Mode Only
Set the number in the combat tracker of the token you want to display. So the first token in the combat tracker would be nr 1, the second nr 2, etc

### Disposition Filter
The disposition filter allow you to filter out combatants to be displayed based on their disposition. There are 3 options:
* All Tokens: Display all combatants
* Friendly & Neutral Tokens: Display only friendly and neutral combatants
* Only Friendly Tokens: Display only friendly combatants

#### Mode
Choose what to do with filtered out combatants:
* Remove: Remove combatant from the Stream Deck combat tracker
* Black Button: Blacken out button
* Mystery Man: Display the Foundry 'Mystery Man'
* Only Hide Name: Display normal icon but hide the name

### Visibility Filter
The visibility filter allow you to filter out combatants to be displayed based on their visibility. There are 4 options:
* Don't Hide Invisible Tokens
* Hide Hostile Invisible Tokens
* Hide Hostile and Neutral Invisible Tokens
* Hide All Invisible Tokens

#### Mode
Choose what to do with filtered out combatants:
* Remove: Remove combatant from the Stream Deck combat tracker
* Black Button: Blacken out button
* Mystery Man: Display the Foundry 'Mystery Man'
* Only Hide Name: Display normal icon but hide the name

### Other Settings
All other settings are similar to the [Token Action](https://github.com/CDeenen/MaterialDeck/wiki/Token-Action#configuration).

## Mode: Function
Gives the button a function to control the combat tracker

### Function: Start/Stop Combat
Pressing the button will start or stop the combat, depending on the current state of the combat. The icon and background will change to indicate the state:
* No combat & no combatants: 'Play' icon, black background. Pressing button does nothing
* No combat & combatants in tracker: 'Play' icon, green background. Pressing button starts the combat
* Combat: 'Stop' icon, red background. Pressing button stops the combat

### Function: Turn Display
Displays the current combat round and turn

### Other functions
* End Turn - Ends the turn for the current combatant, if you are the owner of that combatant (allows players to end their turn, without being able to skip other people's turns)
* Next Turn - Press to go to the next turn
* Previous Turn - Press to go to the previous turn
* Next Round - Press to go to the next round
* Previous Round - Press to go to the previous round

#### Select Combatant
Select the next combatant after pressing the button.

### Background
Sets the background color. The icon needs to have transparent parts (so no jpeg).