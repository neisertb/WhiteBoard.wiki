# Whiteboard Robot

## Introduction
This project uses the [iBoardBot kit from jjRobots](http://www.jjrobots.com/product/iboardbot-the-internet-controlled-whiteboard-robot/), but does not use the brain shield or any of jjRobot's code. Since all of this code was made from scratch, the only function is to write text on the whiteboard. This whiteboard robot uses writes a string of text that is hardcoded on the Arduino, and then after the string is written, the robot continues to erase all of the text and then goes back to the starting position to prepare to write the next string. Click [here](https://youtu.be/Ohab700jUQY) to watch the full demo.

## The Approach
In the beginning of the project, it was unclear how to go about building the the robot because of a lack of mechanical expertise. After looking up multiple designs, there was an attempt to look up all of the parts individually and trying to build one from scratch, but there was too much design work involved along with costs rising quickly due to shipping costs from multiple vendors. Eventually, the best option revealed itself as buying the jjRobot kit seen below. ![kit](http://www.jjrobots.com/wp-content/uploads/2016/05/normal-KIT.jpg)

After getting the kit and viewing the code supplied by jjRobots, the conclusion was made that their code was too complex to try and adjust to put my own touch on it, so I made the decision to not use their brain shield for the Arduino Leonardo. Instead, I chose to just use and Arduino Uno along with two stepper motor drivers. Although this makes the robot is a little messier with wires, it still works just as well. ![whiteboard](https://github.com/neisertb/WhiteBoard/whiteboard.jpg)

The robot has two stepper motors controlling linear guides to align the the marker and eraser in the correct location on the whiteboard. Then, there are two other servo motors, one which controls if the marker touches the whiteboard and one that controls if the eraser touches the whiteboard. To see more about the mechanics of this robot or to see assembly instructions, go to the mechanics page. 
