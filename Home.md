Welcome to the final project wiki!

For our project we decided to clone the classic game “brick breaker” on the FPGA board. We wanted the user to use the KEY[1] and KEY[2] keys on the board in order to move the paddle up and down on the screen and hit the ball as it came toward the paddle and send it back towards the bricks. The goal of the game is to get all of the red bricks hit and removed from the screen. If the ball goes behind the paddle and hits the wall, the user is met with a red screen meaning that the game is over and that they have lost. You can easily restart the game by pressing KEY[0] on the FPGA.

To design this, we had to use a VGA (Video Graphics Array) controller that we were able to find online after testing many different methods that were not successful for our project. The creator of the VGA will be credited in the citations portion of this README. After we were able to get the VGA working it was time to actually get things to paint on the screen. We had checked out many other brick breaker projects that we found online and made a plan for how we would reverse engineer it to make it our own. We use a finite state machine or FSM to flow through our states of the project. For the bricks that you are trying to hit we coded one of them, then copy and pasted that code for the other bricks and changed the position on the screen for each brick. We also had to make sure that when the ball hit the specific spot of the brick, it would not only bounce back in the direction that it impacted the brick from, but it would also update the screen and get rid of the brick, leaving a now open spot where the brick used to be. This took 3 steps for each brick;

[BRICKS]

INIT_BLOCK: This is where we initialized the values for the brick. We set the value for the x and y coordinates in correlation to the screen. For example, brick 1's x is at 8'd150, and it's y is at 8'd10. This corresponds to where the brick will be initialized on the screen. As well you can set the color of the brick by using simple RGB numbers, so we wanted red bricks so the RGB was 3'b100. 

UPDATE_BLOCK: This is where we would update the block if it was hit with with the ball, and tell the program what to do if this happened. At the start of this state, we set the draw counter to 8'b0's then check to see if the ball has crossed the bricks x or y position on the screen and if the bricks color is already black. If this has happened, the brick gets it's color changed to black so that it disappears off the screen and now can be passed through if the ball were to come to that same x y coordinate again to make it seem like the brick was deleted, but in reality it just had it's color changed to match the background and now, if the ball were to come back it would go through the if condition and see that the brick is now black and matches the statement, so the ball will just pass through instead of bouncing off of the brick.

DRAW_BLOCK: In this state, we are actually drawing the block on the screen. We did this by, first checking if the draw variable has met it's condition of 5'b10000 and if it has not, we set the x and y values for the block equal to its self and added the length and width values to the brick then we incremented the draw variable to make sure that the flow would continue. If it went to the else statement it would reset draw back to 0 and move the state to the next block, so if it were block 1, it would go to block 2.

The process was then tweaked a little bit for each block since we have 2 harder to hit smaller blocks, but the only difference between the normal blocks and the smaller ones is the size set for the length, to make it smaller.

All 7 blocks have the same code copied into them with the values tweaked to change the position and for some of them the size.

[PADDLE]

The paddle had four different states, similar to the bricks but they were different steps, they were;

INIT_PADDLE: This is where we initialized the size of the paddle and where it would start on the screen. For our paddle we started it at x(8'd10) and y(8'd52) with the size of [3:0] units for length and [4] units for width. Similar to most states, we have the incrementation of draw to continue the cycle. This is where we also initialize the color to black when the game first starts, although it will be hard to see it in it's black state.

ERASE_PADDLE: Erase does steps very similar to INIT_PADDLE, the only difference is that this is making it appear like the paddle is moving, but in all reality its just cleaning up the path behind the paddle so it looks like it's moving cleanly up and down. This state is the little robot that is sweeping up after the paddle in simple terms.

UPDATE_PADDLE: This state is just checking to see if the button to move the paddle, in our case it's KEY[1] and KEY[2]. If KEY[1] is pressed, the paddle moves downward, and if KEY[2] is pressed, the paddle moves upwards.

DRAW_PADDLE: This state checked if the draw variable is still inside the 6'b100000 parameter, and if it is, similar to the bricks the paddle is drawn using the same mechanics just with different variables.

[BALL]

The ball uses methods similar to the ones used by the paddle, except it's moving at different speeds and directions compared to the paddles.

INIT_BALL: This is where we initialized the position of the ball, we wanted to start the ball each time at x(8'd40) and y(8'd40) so each time reset is pressed, the ball goes back to that position. We have a memory bug where whenever you reset the game, whatever direction the ball was heading when you pressed reset, is the direction it will go when the game starts over.

ERASE_BALL: Erase ball does exactly what the ERASE_PADDLE state does, it removes the path of the ball so it does not draw a line and instead looks like the ball is moving on the screen.

UPDATE_BALL: If ball is in the negative x direction then the ball will be moving right and vise versa for moving in the positive x direction. If the ball is moving in the positive y direction then the ball will be moving up and vise verse for the negative y direction. If the ball hits the walls (x = 160, y = 0, y = -136) then the ball will deflect off the wall. If the ball hits the paddle (x direction dependent) then the ball will deflect. If the ball gets to x = 0 then the game is over.

DRAW_BALL: This state sets the color of the ball to red (3'b100 in RGB) as well, this state sets the x and y values equal to the ball's x and y direction.

After the ball, paddle, and bricks, all that is left is the game over state, which we creatively named "GAME_OVER"

GAME_OVER: In this state it's just covering the entire screen in white to show that you have lost and need to press the reset key to start over.

To conclude, this document covered what our final project is about and how it was accomplished. If you are interested in continuing our project or doing it yourself, feel free to take the code.

Citations: VGA found online (Don't remember where we got it from we were testing a bunch of them and one of them finally worked.)

