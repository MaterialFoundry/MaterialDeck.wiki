### This documentation is for the old, deprecated Material Deck v1. The new documentation for v2+ can be found [here](https://materialfoundry.github.io/MaterialDeck/).

The Move action allows you to move or rotate the selected token, or move and pan the canvas.<br>
<br>
The image below gives an example of using the Move action in a token control screen. It has been taken from the provided example XL profile.

![](https://github.com/CDeenen/MaterialDeck/blob/Master/wiki/img/TokenControl.png)

Only the bottom right buttons are assigned to the Move action, the others are from the Token and Macro actions.

# Configuration
## Mode
Select between either moving the canvas, or moving the selected token

### Mode: Canvas
Move or zoom the canvas.<br>

### Direction
* Center - Center the canvas on the token, or on the canvas
* All others - Set the movement or zoom direction

### Mode: Token
Move or rotate a token.<br>

#### Token
Select what token should be moved. This can be either the selected token, or a token or actor by name or id.

#### Type
* Move - Move the selected token
* Rotate - Rotate the selected token

#### Move: Direction
* Center - Center the canvas on the token, or on the canvas
* All others - Set the movement or zoom direction

#### Rotate: Rotation
* Rotate to Value - Rotate to a specific value
* Rotate by Value - Rotate by a specific value (so new rotation = old rotation + value)

#### Rotate: Value
The value in degrees to rotate. Can be positive or negative.

## Background
Sets the background color. The icon needs to have transparent parts (so no jpeg).