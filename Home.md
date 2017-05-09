# Whiteboard Robot

## Introduction
This project uses the [iBoardBot kit from jjRobots](http://www.jjrobots.com/product/iboardbot-the-internet-controlled-whiteboard-robot/), but does not use the brain shield or any of jjRobot's code. Since all of this code was made from scratch, the only function is to write text on the whiteboard. This whiteboard robot uses writes a string of text that is hardcoded on the Arduino, and then after the string is written, the robot continues to erase all of the text and then goes back to the starting position to prepare to write the next string. Click ![here](https://youtu.be/Ohab700jUQY) to watch the full demo.

## How does the robot do it?
The robot has two stepper motors controlling linear guides to align the the marker and eraser in the correct location on the whiteboard. Then, there are two other servo motors, one which controls if the marker touches the whiteboard and one that controls if the eraser touches the whiteboard. To see more about the mechanics of this robot or to see assembly instructions, go to the mechanics page. 
