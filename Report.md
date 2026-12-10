# Design

Our goal was to design a game based on a penalty shootout soccer game utilizing VGA display graphics and an FPGA board, as well as creating the code for it in Verilog on Quartus. There are two teams, red and blue, and five rounds for each team to play. Whichever team gets the most scores after every round is the winning team. There is a kicker and a goalkeeper, the goalkeeper consistently moves back and forth along the goal and will dive for the ball when you shoot. You determine when and where to shoot the ball in order to try and gain points. Utilizing the switches on the FPGA board (SW[1] and SW[0] to be specific), you can change the ball's direction to shoot towards the left, center, or right side of the net. By pressing KEY[1], you shoot the ball. If you hold KEY[1], your power level will increase, which means when you release KEY[1] and shoot the ball it'll change the speed it is shot depending on how much power you have. When the game is over, you can press KEY[0] to restart the game to the start screen, and KEY[3] to start playing the game again.

# Code

### penalty_top.v

This is the top module of our project, it calls and connects all the other files of code we made, and all the physical components we used like the switches, keys, and LEDs to name a few, so it can work together and create our game. It also connects KEY[0] to our reset signal, rst_n. There are also registers that synchronize the start button as KEY[3].

### game_fsm.v

The game progresses through a FSM, which is what the code in this file is. There were six states, READY, AIMING, SHOOTING, RESULT, NEXT_ROUND, and GAME_OVER. It remains in the READY state until KEY[3] is pressed, triggering the game to start and moving onto the next state, AIMING. The AIMING state is when the player can flip the switches to change the direction of the ball, and then once you shoot the ball (by pressing KEY[1] it moves onto the SHOOTING state. This state waits for the results as you shoot the ball, then moves onto the RESULT state to determine those results. Then, it goes to NEXT_ROUND. This state moves onto the next team's turn or it ends the game, the GAME_OVER state, if every round has been played. There is also code here that changes the difficulty based on which round you're in for each team, the first two being easy, the next two are medium, and the final round is hard.

### shoot_control.v

This file contains the code that allows you to determine the direction you want to shoot the ball and the power meter, taking the inputs from SW[1:0] and KEY[1] on the FPGA board. When SW[1:0] is 00 (neither switch is flipped up), then the direction goes to the left. If SW[1:0] is 01 (switch 0 is flipped up, switch 1 flipped down), the direction goes to the center. Finally, if SW[1:0] is 10 (switch 1 is flipped up, switch 0 is flipped down), the direction goes right. Using a counter, the power of the ball is determined based on how long you hold down KEY[1] before shooting the ball. The clock cycles every 25 million cycles, which is equivalent to half of a second, so every half-second you hold down KEY[1] the power meter increases by 1 until it reaches the max power.

### ball_movement.v

This file takes the outputs of direction and power level determined from the shoot_control.v file to determine how fast and where to move the ball on the VGA display. We used another counter here to decide how many clock cycles should occur based on what the power level was and before the ball's position changes. Since there's four levels of power, there are four different speeds. The faster the speed, the fewer clock cycles occur. The sideways and forward coordinates of the ball also start to increase if the ball shoots left or right until it hits the position of the net. Only the forward coordinates change if the ball shoots to the center. Once the ball reaches the net, it sends a signal to the collision_detection.v file to determine if a point was earned or not.

### goalkeeper_auto_x.v

This file contains the code that controls how the goalkeeper moves along the screen. There is a left and right boundary and a position set for the goalkeeper's sprite to start at when you start the game. The goalkeeper is initially at the center of the net and then moves back and forth between the two boundaries we made, changing direction from left to right and vice versa every time it hits the boundaries. The speed of the goalkeeper also gets changed here depending on what difficulty the game is at, once again using clock cycles that change with the difficulty. This movement does get paused when the diving animation of the goalkeeper is triggered.

### keeper_dive_v10b.v

The code in this file is what allows the goalkeeper to dive for the ball depending on it's directions. Once the player shoots the ball and it reaches a certain position on the field, the code compares the position of the ball to the horizontal position of the goalkeeper. Depending on where the ball is, either right or left of the goalkeeper, it'll dive towards the direction of the ball. A counter is also used here to increase the distance the goalkeeper dives. Signals are also sent to the VGA graphic files to replace the goalkeeper's sprite with the diving animation.

### goalkeeper_movement.v

This is a file that connects the goalkeeper_auto_x.v and keeper_dive_v10b.v files together. Our ball and goalkeeper use different coordinate systems in the game, so this file is meant to convert the ball's position into the coordinates the goalkeeper uses, so then the goalkeeper's animation can change properly based on where the ball is. It also creates limits on the goalkeeper's position so it doesn't dive out of it's boundaries, the goalposts.

### collision_detection.v

The code in this file is meant to determine if you made a goal or if it was a save after shooting the ball. This was done by calculating the difference between the horizontal positions of the ball and the goalkeeper. The ball must be within 8 pixels of the goalkeeper's standing position to be considered a save, or if the goalkeeper is diving then the ball must be within 12 pixels. If the ball is in the net and outside of this distance, then it is a goal. These results get sent to the scorer_counter.v and game_fsm.v files to update the scoreboard and the game's state.

### scorer_counter.v

This is the code that tracks the shots and goals made from both teams. There are two separate counters for both team's goals and penalties attempted. Once a shot is made, whichever team was the kicker gets an increase in their number of attempts. That team's scoreboard also gets updated depending on whether they made a goal or not. To do that, we made 5-bit registers to store the results of each teams' penalties to display which shot made was a goal or a save correctly. The code also uses the least significant bit of the total shot counter to alternate between team each round.

### vga_driver_to_frame_buf.v

All of our VGA code files were provided by our instructor, Dr. Jamieson. We took the files of code he gave us and changed them around to create the background of our game. This code file in particular makes the static parts of the background, including the field, stadium, net, and field lines. We used a smaller virtual resolution of 160 x 120 pixels compared to the VGA display's 640 x 180 resolution because it reduced the amount of memory needed to store all the graphics. This means that each virtual pixel is actually represented as a 4 x 4 group of pixels on the actual display, this was also to create that arcade-like pixelated art style. We made multiple registers in order to draw the background of the game, for instance, draw_x and draw_y are for the horizontal and vertical coordinates, that we later utilized in conditional statements to assign colors to pixels. When the color of a certain pixel is determined, it is written into the framebuffer's memory. Then, to determine the address of each pixel, we multiplied draw_x by 120 and added draw_y. The pixels are essentially stored one column at a time, and we have a drawing counter that increases draw_y until it reaches 119, then it resets to 0 and increases draw_x by 1. This process continues over and over until every pixel in our resolution has been written, then stops since these parts of the background don't change throughout the game. Gameplay signals are also connected to the vga_frame_driver.v file, like the position of the ball and goalkeeper, the current team playing and kicking, the scores, the power level, and the start menu status. That way, the parts of the game that do move and interact can be displayed over top the static background without having to redraw the field over and over again.

### vga_frame_driver.v

The moving, interactive graphics in our game are created through this file. This means the soccer ball, goalkeeper, kicker, scoreboard, power meter, and the start menu are all implemented here. The code here also controls how the framebuffer memory is accessed and determines which colors need to be sent to the VGA display for every pixel location. It does this by taking the horizontal and vertical pixel coordinates from the vga_drive.v file. As mentioned previous, our virtual resolution we used was 160 x 120 instead of the 640 x 480 pixels, therefore we also have to convert the coordinates by taking bits [9:2] of both vertical and horizontal, dividing them both by 4. There is also a delay of 1 clock cycle so the graphics are properly aligned with the colors read from the framebuffer memory. There are also coordinates received from the ball_movement.v file that once again need converted so the ball moves across the screen in the correct direction. To display all the graphics, there are a series of conditional statement that determine object priority at each pixel location, so the start menu has the highest priority since it's the first thing you need to see when pulling up the game, and then the interactive objects in the game, the goalkeeper, kicker, scoreboard, and power meter are next, and then the lowest priority is the static background we created. This way, the moving objects can move cleanly and the entire background doesn't need redrawn and any unwanted pixels don't get left on the screen. We made another FSM here to control a double-buffering system we created as well, one buffer was made to read and the other is written onto. They alternate between frames, then a separate drawing framebuffer stores the created background from the vga_driver_to_frame_buf.v file

### vga_frame.v

The memory used to store the pixel colors for the background of our game is provided here. It used the FPGA's internal memory to do this, storing a 24-bit value that represents the red, green, and blue pixels. The game's virtual resolutions is 160 x 120, so 19,200 pixels in total are required to store the background. Each pixel corresponds to 4 x 4 groups of pixels on the VGA display. The memory receives an address that determines which pixel is beings accessed, and a write-enable signal that determines whether a new color needs to be written into the memory or not.

### vga_driver.v

The signals required to display the game on the monitor VGA display are generated here. The FPGA's 50 MHz clock gets divided by 2 to become a 25 MHz clock instead for the pixels on the VGA display. The resolution displayed is 640 x 480 pixels, and the file uses horizontal and vertical counters to track the current pixel being displayed. Once the counter for the horizontal row reaches the end, it resets back to the start and increases the vertical counter so it moves onto the next row. There are also horizontal and vertical syncing signals so the monito knows when to display a new row or frame. The other VGA graphics files use these coordinates to determine the correct colors that need to be displayed on the screen at each location, allowing the game to be displayed at about 60 fps.

# Improvements or Changes

In a few of the files of code, you may see that there was code to determine and account for if the player shot the ball and missed. However, if you take a look at the video demonstration, you'll see that it is impossible to miss. You pick the direction and shoot the ball, and you either score a point or the goalkeeper saves it. We didn't quite have time to change or remove this code as we started working somewhat later in the semester. It may have been interesting to change the game's aiming mechanics in a way that you had to be sure you were actually aiming in the direction of the net. This would definitely add a bit more of a challenge to the game, however we still think our game has a challenge to it with the increasing difficulties and still having to time your shot based on the goalkeeper's movement.

# Video Demonstration

https://youtu.be/kwh75boU5cc?si=gPZN1wRx0xnfByqs

# Conclusion

Overall, this was a successful project that turned out nicely for us. This repository contains the code we made for our game and explains each file to provide a better understanding of it all. We also provide a video demonstration to show visually how it all works as well as what the game looks like. There is also the mention of unused code in this project and how we could've used or removed it if we'd had a bit more time and started earlier on the project.

# Citations

We used chatGPT to help create the code for our game - https://chatgpt.com/share/6b1a06f9-5ef4-83ea-b83d-0b77f805ca14
