This is a documentation for the purpose of each modules of the code files:

## Deployment Controller
Handle Ships deployment phase to the field. It includes the ability to place each ships as well as randomized the placement. It also able to change the direction of the ship for whether it is horizontal or vertical. It also handles the end of deployment or the start of the game battle phase.

## Discovery controller
Handle Battle phase of the game, including drawing the field and sequence of it, attack ability and menu popup if esc is pressed. 

## Ending Game Controller
It handles the end phase of the game or after the play phase. It will declared winner or loser as well direct player into high score board.

## Game Controller
It holds the operation module including user input and game display or field refresh.

## Game Logic
This contains the main code of game

## Game Resource
This module loads all the required resource such as:
* images
* fonts
* music

## Game State
represents the enumeration of the states of the Battleship game play. Used to control the actions and view displayed to the player.

## High Score Controller
displays and collects high score data which are then saved to a file

## Menu Controller
handles the drawing and user interactions from menus in the game, which includes:
* main menu
* game menu
* settings menu

## Utility Functions
includes a number of utility methods for drawing and interacting with the mouse.
This module also checks coordinates of the mouse and ships locations