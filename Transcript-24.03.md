Tuesday meeting on the inf112 Discord server

Regarding rendering lasers and moving archive markers:
* This seems to be quite complicated and not necessary for MVP. We can eventually look at it later, but not for this iteration

Comments made by Silje:
* The move method needs to check if a robot is blocking the move, and if the robot can be pushed.
  * Will look at this in the next iteration when we add multiple players
* When the robot falls down a hole or outside of the board, the player loses a life. In the current implementation, the robot is given a damage token and respawns at its archive marker.
  * This should be a simple fix. Marcus will look at it
* The move method needs to check if robot walks into a hole
  * Should be simple fix. Marcus will look at it

Goal for submission friday:
* Be able to program the robot with the mouse and user interface, and have it move around the board, while interacting with the board objects.

Code review and merging of Silje and Marcus branches

todo

Silje:
* Last touches on program cards

Sondre:
* Merge all PRs
* Write on deliverable
* Programming cards interacting with mouse and user interface

Tobias:
* See if he is able to get the animation working with the game

Tor Kristian
* Get the UX/UI and visual programming cards ready for friday

Marcus:
* Headless testing for game loop
* Look at unclosed issues
* Look into programming cards interacting with mouse and user interface with sondre, exploring different options.