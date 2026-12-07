## Design

We designed a game based on a penalty shootout soccer game utilizing VGA display graphics and an FPGA board. There are two teams, red and blue, and five rounds for each team to play. Whichever team gets the most scores after every round is the winning team. There is a kicker and a goalkeeper, the goalkeeper consistently moves back and forth along the goal and will dive for the ball when you shoot. You determine when and where to shoot the ball in order to try and gain points. Utilizing the switches on the FPGA board (SW[1] and SW[0] to be specific), you can change the ball's direction to shoot towards the left, center, or right side of the net. By pressing KEY[1], you shoot the ball. When the game is over, you can press KEY[0] to restart the game to the start screen, and KEY[3] to start playing the game again.

## Code

# penalty_top.v

This is the top module of our project, it brings together all the other files of code so it can work together and create our game.