# Basics
This project is a finite state machine with a few necessary supplementary functions. One supplementary function activates the marker on the whiteboard by adjusting the marker servo and another deactivates the marker. Another function erase the whole board by adjusting the eraser servo to touch the whiteboard while the steppers sweep the whole board.  The only changes to code one would need to make to my code to get the same demo to work with the same parts is change the servo positions to fit their servo calibration. There is one function that controls for each stepper motor that controls the linear guides in the x and y direction. With those functions, in the main loop seen below, a finite state machine was created that waits for a string, processes the string, writes the string, then waits to for a signal to erase, and then proceeds to erase and then go back to the waiting state. Currently, this design does not allow for user input, so the waiting for string state just has a delay and a hard coded string, and the signal for the wait to erase is just a delay. Since it is hard coded, the error state is unused, and therefor commented out.

    
    //finite state 
    void loop() {
     switch(state){
      case 'a':
        waitForString();
        break;
      case 'b':
        processCommand();
        break;
      case 'c':
        text();
        break;
      case 'd':
        error();
        break;
      case 'e': 
        waitForErase();
        break;
      case 'f':
        erase();
     }

# Writing the Letters
The letter function in the code was by far the beef of the code. It takes any lower cased letter in a switch statement, and for each letter, there is a set of commands to operate each stepper and servo to accurately represent the letter on the board using the very useful supplementary functions. The size of each letter had a fixed width and height saved as a global variable (sx for width and sy for height) which could be altered. There were a couple issues, such as diagonal and curved drawings caused a lot of vibrations running at the quick speed which is desired for writing strings quickly, so diagonal lines were used when absolutely necessary and curves were not used. Below is the beginning of the method that writes each letter to get a picture of what the switch statement looks like and gives an idea how each letter was hardcoded. The penOn turns the pen on, moveX moves the pen in the x direction, true for right and false for left, and moveY moves the pen in the y direction, true for down and false for up. PenOff pushes the pen away from the board.


    //writes whatever letter is sent onto the board
    //each letter ends in the bottom right corner with pen off
    //moves standard gap of 40 steps between letters to prepare for next letter
    void letter(char a){
      int x,y,z;
      //each letter of the alphabet hardcoded using standard widths and heights.
      switch(a){
      
      case 'a':
        penOn();
        moveY(sy,false);
        moveX(sx,true);
        moveY(sy,true);
        penOff();
        moveX(sx,false);
        moveY(sy/2,false);
        penOn();
        moveX(sx,true);
        penOff();
        moveY(sy/2,true);
        break;

# Writing the Strings
To actually write the strings, first each string was checked to see how long it was. If it was less than 8 letters, it was written in larger text. If it was 8-15 letters, it was written in smaller letters. This functionality was allowed because of the fact that letters could be resized easily by changing the global variables. Once the size was figured out, each letter of the string, one by one, was written with a small gap in between. Below shows how the code takes a string and then one by one writes the letters.


    void text(){
      int i=0;
      //sets the length global variable to the length of the string
      len=message.length();
    
      //writes every letter one by one
      while(i<len){
        letter(message[i]);
        i++;
      }
      
      //moves the pen to the right enough to see the full string written on the board
      moveX(124,true);
    
      //changes state
      state='e';
    }