### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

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
* Global Vlume Controls - Change the volume of playlists, ambient and interface sounds

# Configuration
## Mode: Pause Game
Pause or resume the game.
#### Function
You can select one of these functions:
* Pause Game - Pauses the game
* Resume Game - Resumes the game
* Toggle Pause - Toggles between pause and resume

## Mode: Move Canvas
Zoom or pan the canvas.
#### Direction
Select the pan direction or whether to zoom in or out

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

### Control: Control Offset or Tools Offset
(Only works for 'Displayed Controls' or 'Displayed Tools')
Control an offset to add to the control or tool nr to scroll through the available tools/controls.

#### Type: Absolute Offset
Set an absolute offset. For example: setting it to 3 will always add 3 to the control or tool nr, offsetting the displayed tools/controls by 3.

#### Type: Relative Offset
Set a relative offset. For example: setting it to 1 will add 1 to the current offset.

#### Display Offset
Display the current offset on the Stream Deck button.

### Control: All other controls
#### Tool
Selects the tool to control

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

#### Animation Time
Time in milliseconds to animate the change in darkness.

## Mode: Roll Dice
Roll dice

#### Function
You can select one of these functions:
* Public Roll - Roll publicly
* Private Roll - Roll privately
* Display on Stream Deck - Display result on Stream Deck

#### Formula
The roll formula. For example:
`1d20 + 7`

#### Display Formula
Display the formula on the Stream Deck

## Mode: Roll Tables
Open or roll from a roll table.

#### Function
You can select one of these functions:
* Open - Open the specified roll table
* Public Roll - Roll publicly from the specified roll table
* Private Roll - Roll privately from the specified roll table

#### Name
Name of the roll table. Must be exact and is case sensitive.

#### Display Name
Display the name of the roll table.

#### Display Icon
Display the icon of the roll table.

## Mode: Open Sidebar Tab
Opens a sidebar tab.

#### Sidebar
Select what sidebar to open.

#### Pop Out
Checking this will pop out the sidebar tab in a separate window.

#### Display Name
Toggles whether or not the button should display the name of the sidebar tab.

#### Display Icon
Toggles whether or not the button should display the icon of the sidebar tab.

## Mode: Open Compendium Pack
Opens a compendium pack.

#### Name
Name of the compendium pack. Must be exact and is case sensitive.

#### Display Name
Display the name of the compendium pack.

## Mode: Open Journal
Opens a journal entry.

#### Name
Name of the journal entry. Must be exact and is case sensitive.

#### Display Name
Display the name of the journal entry.

## Mode: Send Chat Message
Sends a chat message.

#### Message
The message to send.

## Mode: Token Roll Modes
Select a roll mode for all token rolls (ability checks, saves, skill checks, weapon attacks, etc).
The roll mode is a toggle for the next roll. Only one mode can be active at the same time. By adding multiple buttons with different modes you can quickly toggle between the modes. The mode automatically resets to 'Normal' after a roll with advantage or disadvantage.

#### Dialog Box
Opens a dialog box with further options (Foundry default). 

#### Normal
Roll normally, skip the dialog box

#### Advantage
Roll with advantage, skip the dialog box

#### Disadvantage
Roll with disadvantage, skip the dialog box

## Mode: Attack Roll Modes
Select a roll mode for all attack rolls (to hit, damage, critical damage, etc).
The roll mode is a toggle for the next rolls. Only one mode can be active at the same time. By adding multiple buttons with different modes you can quickly toggle between the modes.

#### Chat
Displays the roll options in chat (Foundry default). 

#### To Hit
Roll a 'to hit' dice, chat options are skipped.

#### Damage/Critial Damage/Versatile Damage/Versatile Critical Damage/Other Formula
Roll a damage roll using the selected damage type, chat options are skipped.

## Mode: Set Roll Sharing Mode
Sets how rolls are shared.

## Mode: Global Volume Controls

#### Type
Select the volume you want to change: 'Playlists', 'Ambient', or 'Interface'.

#### Mode
Select to either increase/decrease the volume or set it to a specific value.

#### Value
The value to increase/decrease the volume with or the specific value to set the volume to.

#### Display Value
Select to display the current volume on the Stream Deck.

## On Color
Sets the color of the ring that's shown on the button when the targeted function or setting is open or active.

## Off Color
Sets the color of the ring that's shown on the button when the targeted function or setting is closed or inactive.

## Background
Sets the background color of the button.