As Tor Kristian and Tobias are gone this week, they were not present for todays meeting, but were instead tasked with the main responsibility for the written part of the 2nd obligatory assignment.

We had a big code sprint today from 09.00 to 14.00
* Marcus went through the changes he made to the Grid class during the weekend and kept working on Position and Grid class.
* Furthermore, we all agreed on a good abstraction for GameBoard, and what should and shouldnt be handeled by the Position and Grid classes.
  * As these are generic, they will not do anything that specifically relates to an IElement. This will be handeled by the GameBoard class

* Silje worked on implementing the player and robot classes with their respective interfaces and tests. She got some feedback and made the requested changes. The code also had to be changed to fit with grid and positions.

* Sondre worked on creating a interface for all elements (aka game objects), `IElements` as well as acceptance criteria and user stories.

There are some small stuff that still needs to be done on the grid and gameboard classes, but the main focus until friday will be on the written part of the assignment.