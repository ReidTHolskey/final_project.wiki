Welcome to the final_project wiki!

For our project we decided to create the classic game “brick breaker” on the FPGA board. We wanted the user to use the KEY[1] and KEY[2] keys on the board in order to move the paddle up and down on the screen and hit the ball as it came toward the paddle and send it back towards the bricks. The goal of the game is to get all of the red bricks hit and removed from the screen. If the ball goes behind the paddle and hits the wall, the user is met with a red screen meaning that the game is over and that they have lost. You can easily restart the game by pressing KEY[0] on the FPGA.

To design this, we had to use a VGA (Video Graphics Array) controller that we were able to find online after testing many different methods that were not successful for our project. The creator of the VGA will be credited in the citations portion of this README. After we were able to get the VGA working it was time to actually get things to paint on the screen. We use a finite state machine or FSM to flow through our states of the project. For the bricks that you are trying to hit we coded one of them, then copy and pasted that code for the other bricks and changed the position on the screen for each brick. We also had to make sure that when the ball hit the specific spot of the brick, it would not only bounce back in the direction that it impacted the brick from, but it would also update the screen and get rid of the brick, leaving a now open spot where the brick used to be. This took 3 steps for each brick;

INIT_BLOCK: This is where we initialized the values for the brick. We set the value for the x and y coordinates in correlation to the screen. For example, brick 1's x is at 8'd150, and it's y is at 8'd10. This corresponds to where the brick will be initialized on the screen. As well you can set the color of the brick by using simple RGB numbers, so we wanted red bricks so the RGB was 3'b100. 

UPDATE_BLOCK: This is where we would update the block if it was hit with with the ball, and tell the program what to do if this happened. At the start of this state, we set the draw counter to 8'b0's then check to see if the ball has crossed the bricks x or y position on the screen and if the bricks color is already black. If this has happened, the brick gets it's color changed to black so that it disappears off the screen and now can be passed through if the ball were to come to that same x y coordinate again to make it seem like the brick was deleted, but in reality it just had it's color changed to match the background and now, if the ball were to come back it would go through the if condition and see that the brick is now black and matches the statement, so the ball will just pass through instead of bouncing off of the brick.

DRAW_BLOCK: In this state, we are actually drawing the block on the screen. We did this by, 




To conclude, this document covered what our final project is about and how it was accomplished. If you are interested in continuing our project or doing it yourself, feel free to take the code.

Citations:

