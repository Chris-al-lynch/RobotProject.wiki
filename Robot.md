I have finished a major part of the robot simulator.  As I stated in the intro page, the robot simulator is written in C++.  The main process starts in [Main.cpp](https://github.com/Chris-al-lynch/RobotProject/blob/main/simulator/src/Main.cpp).  I will describe the main components below and describe the interesting things about each.

# [Robot class](https://github.com/Chris-al-lynch/RobotProject/blob/main/simulator/src/robot/Robot.h)  

The main component of the entire simulator is the [Robot class](https://github.com/Chris-al-lynch/RobotProject/blob/main/simulator/src/robot/Robot.h).  This class has a few interesting concepts in it.  First, it is implemented using the Singleton design pattern.