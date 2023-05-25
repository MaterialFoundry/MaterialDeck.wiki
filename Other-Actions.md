With the Other Actions action, you can do various things.

## Mode
You can select one of these modes:
* Pause Game - Pause or resume the game
* Move Canvas - Pan or zoom the canvas
* Control Buttons - Toggle control buttons (the ones on the left of the screen)
* Darkness Control - Control or display the scene darkness level
* Roll Dice - Roll a dice
* Roll Tables - Open or roll roll tables
* Open Sidebar Tab - Open one of the sidebar tabs, with the option to pop it out
* Open Compendium Pack - Open a compendium pack
* Open Journal - Open a journal entry
* Send Chat Message - Send a chat message
* Token Roll Modes - Toggle roll mode for token rolls (normal, advantage, disadvantage)
* Attack Roll Modes - Toggle attack roll mode for weapon rolls (to hit, damage, critical, etc)
* Set Roll Sharing Mode - Toggle how roll results are shared (public, private GM, blind GM, self)

# Configuration
## Mode: Pause Game
#### Function
You can select one of these functions:
* Pause Game - Pauses the game
* Resume Game - Resumes the game
* Toggle Pause - Toggles between pause and resume

#### On Color
Sets the color of the ring that's shown on the button when the function is on.

#### Off Color
Sets the color of the ring that's shown on the button when the function is off.

#### Background
Sets the background color of the button.

## Mode: Control Buttons
Toggle/select the control buttons and tools that can be found on the left of the screen. The control buttons are the button in the column on the left, while the tools are the buttons in the column on the right.

### Control
Select the control
* Displayed Controls - The controls that are visible on the screen
* Displayed Tools - The tools that are visible on the screen
* [all the other controls that are provided by Foundry]

### Control: Displayed Controls or Displayed Tools
#### Nr
The control/tool number, where the topmost control/tool is 1

#### Background
Sets the background color of the button.

### Control: All other controls
#### Tool
Selects the tool to control

#### Background
Sets the background color of the button.

See the image below for an example on how to set up a control buttons screen. It has been taken from the provided example XL profile.

![](https://github.com/CDeenen/MaterialDeck/blob/Master/wiki/img/ControlButtons.png)

## Mode: Darkness
Control or display the darkness level of the scene

### Function
You can select one of these functions:
* Value - Set the darkness to a specific value
* Increase/Decrease - Increase or decrease the darkness level by a specific value
* Display - Display the darkness level

#### Value
Not shown if function is set to 'Display'.<br>
If function is set to 'Value', sets the darkness to that value. Must be between 0 and 1.<br>
If function is set to 'Increase/Decrease', sets the amount that the darkness level must increased or decreased with. Must be between -1 and 1.<br>

#### Background
Sets the background color of the button.

## Mode: Roll Tables
Open or roll from a roll table.

#### Function
You can select one of these functions:
* Open - Open the specified roll table
* Public Roll - Roll publicly from the specified roll table
* Private Roll - Roll privately from the specified roll table

#### Name
The name of the roll table to roll from. The roll table must be in the 'Rollable Tables' sidebar in Foundry.

#### Display Name
Toggles whether or not the button should display the roll table's name.

#### Display Icon
Toggles whether or not the button should display the roll table's background image.

#### Background
Sets the background color of the button.

## Mode: Open Sidebar Tab
Opens a sidebar tab.

#### Sidebar
Select what sidebar to open

#### Pop Out
Checking this will pop out the sidebar tab in a separate window. This does not work for the chat.

#### Display Name
Toggles whether or not the button should display the sidebar's name.

#### Display Icon
Toggles whether or not the button should display the sidebar's icon.

#### On Color
Sets the color of the ring that's shown on the button when the sidebar tab is open (only works in Foundry 0.8.x+).

#### Off Color
Sets the color of the ring that's shown on the button when the sidebar tab is closed (only works in Foundry 0.8.x+).

#### Background
Sets the background color of the button.

