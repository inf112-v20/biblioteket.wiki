Meeting on discord 1400 - 1500
Agenda: What are the most important features to finish in the beginning of this iteration. The goal is to get these done, so that we can spend the last couple of weeks refining the code for the final assignment.

Multiplayer:
* Focusing on multiplayer over lan played on different devices.
* Not doing multiplayer on one device or singleplayer vs AI
* Challenge: How to handle input from multiple devices. Possibly the LibGDX multiplexer. 
* Sondre will look into it

Rendering loop:
* Problem: When a turn happens, the robots just jump to their final destination without showing the movement. This takes away a lot of the user experience of playing the game.
* Solution: Either jump one and one cell and then wait, or smooth movement based on frames.
* Marcus will look into it

Resize:
* Problem: Resizing the screen places textures incorrectly and incorrectly handles mouse input:
* Solution 1: Leave it as a bug and require the game to be played in 640*
* Solution 2: Translate the mouse input coordinates based on the current height or width of the window
  * Does not solve the problem of placing  textures incorrectly if the game is started from a full screen main menu
* Solution 3: Look into the resize() methods in the game and screen classes
* Tor-Kristian will look into it

User Interface
* The user interface currently does not show the damage tokens of the robots, or the priority of the cards.
  * Tor-Kristian will add this
* Challenge: How to handle powerdown

Sprite:
* The game is still played with the UIB logo, and it is not possible to see the current direction the robot is facing
* Possible solution for displaying direction is an arrow pointing in the direction the robot is facing
* Tobias will fix

Program Cards:
* There are still a few features and refactorings that need to be made with the program cards
* Silje will fix

Since there is only one day between the tuesday afternoon and thursday morning meeting, we have decided to skip this thursday meeting and put the tuesday meetings on monday.
Next meeting will be on discord monday 06.04 1400.


Todo until monday:
Sondre: 
* Begin working on network, multiplayer.
* This is a big task so he can delegate tasks regarding the multiplayer and network in future meetings
Marcus: 
* Rendering loop, showing robot movement
Tobias: 
* Change UIB logo with robot sprite, show the direction robot is facing
Tor Kristian:
* Show damage tokens and card priority. Look into the resizing issue
Silje: 
* Fix cards and archive markers
