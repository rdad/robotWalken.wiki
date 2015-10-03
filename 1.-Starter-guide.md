## Folder

Your robot must be placed in the 'robots' folder to the root of the project. It must have a unique name formatted as this:

> Robot-1.js

The number 1 is the robot's personal id.


## The Robot class

This class is the basis for building a new robot


### Constructor

The constructor syntax takes three arguments:

1. (string) The name of your robot
2. (int) the id of your robot
3. (string) The name of the author


### Basic architecture

The best architecture for your Robot to use a _closure _. The methods _init _and _update _ are mandatories.

Your robot must always have the following form:

    (function () {
      robby var = new Robot ('Robby', 1, 'rdad');
      robby.init = function () {
    }
    robby.update = function () {
    }
    robotWalken.add_participation (robby);
    }) ();



### Init method

Is called once at the beginning. To initialize your private variables


### Update method

Called every game cycle. In this function you can use the methods of the robot to calculate your next move.
This action must be unique.

See the robot action list.


## Participation

When you launch a Map, the configuration button lets you select the robots who will participate. The maximum map's robot number is shown on the first page.

Your selection is stored locally.
