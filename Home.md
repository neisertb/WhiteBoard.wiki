# Whiteboard Robot

## Introduction
This project uses the [iBoardBot kit from jjRobots](http://www.jjrobots.com/product/iboardbot-the-internet-controlled-whiteboard-robot/), but does not use the brain shield or any of jjRobot's code. Since all of this code was made from scratch, the only function is to write text on the whiteboard. This whiteboard robot uses writes a string of text that is hardcoded on the Arduino, and then after the string is written, the robot continues to erase all of the text and then goes back to the starting position to prepare to write the next string.

## How does the robot do it?
The robot has two stepper motors controlling linear guides to align the the marker and eraser in the correct location on the whiteboard. Then, there are two other servo motors, one which controls if the marker touches the whiteboard and one that controls if the eraser touches the whiteboard. To see more about the mechanics of this robot or to see assembly instructions, go to the mechanics page. 

## Coding
This project is a finite state machine with a few necessary functions. One function activates the marker on the whiteboard by adjusting the marker servo. Another function activates the eraser by adjusting the eraser servo. There is one function that controls a stepper that moves the y-plane guide in the x direction left and right, and there is another function that 