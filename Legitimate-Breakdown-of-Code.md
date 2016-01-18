**Thomas thinks there should be no legit wiki content. Forget that. Here is a basic outline of the code:**

_Robot_ - Class that initializes each subsystem, OI, Autonomous, and the loop for teleop

_RobotMap_ - Class containing static integers that represent ports on the robot

_OI_ - initializes controls and sets controls to perform commands

_Subsystems _- Contains the different parts of the robot, like the Drive, Shooter, etc. Each subsystem initializes its own components, and contains void methods for all its functions. A subsystem is called using .getInstance.

_Commands_ - These classes are called by autonomous or the OI, and are what call the methods in the subsystem classes to perform robot operations.

_Input_ - contains the classes for the Joysticks (Logitech Attack Threes) and the Xbox controller. Button box may or may not happen.

_Vision_ - Stuff for the camera tracking, this folder is just for miscellaneous maths stuffs for now I think/hope.