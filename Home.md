Welcome to the final project wiki!

For our project, we decided to clone the classic game “brick breaker” on the FPGA board. We wanted the user to use the keys labeled KEY[1] and KEY[2] on the board to move the paddle up and down on the screen and hit the ball as it came towards the paddle. After making contact with the paddle, the ball is send back towards the bricks. The goal of the game is to get all of the bricks removed from the screen. If the ball goes behind the paddle and hits the wall, the user is met with a white screen meaning that the game is over and that they have lost. You can easily restart the game by pressing KEY[0] on the FPGA.

To design this, we had to use a VGA (Video Graphics Array) controller that we were able to locate on the internet after testing many different methods that were not successful for our project. The creator of the VGA will be credited in the citations portion of this README. After we were able to get the VGA working, it was time to actually get things to display on the screen. We had checked out many other brick breaker projects that we found online and made a plan for how we would reverse engineer it to make our own. We used a finite state machine to flow through the states of our project. To display the bricks on the screen, we focused on making one brick display and behave properly. After we were successful in creating the brick, we copied said brick and pasted that code to make other bricks on different positions on the screen. We also had to make sure that when the ball hit a specific spot of the brick, it would not only bounce back in the direction that it impacted the brick from, but it would also update the screen and get rid of the brick by making it the same color as the background. This makes it seem like there is an open spot where the brick used to be. This took approximately 3 steps for each brick;

[BRICKS]

INIT_BLOCK: This is where we initialized the values for the brick. We set the value for the x and y coordinates in correlation to the screen. For example, brick 1's x is at 8'd150, and it's y is at 8'd10. This corresponds to where the brick will be initialized on the screen. We are also able to set the color of the brick by using simple RGB numbers, so we made the bricks red (RGB code: 3'b100). 

UPDATE_BLOCK: This is where we would update the block if it was hit with with the ball, and tell the program what to do if this happened. At the start of this state, we set the draw counter to 8'b0's then checked to see if the ball has crossed the bricks x or y position on the screen, and if the bricks color is already black. If the brick that has been hit is not already black, its color gets changed to black so that it "disappears" off the screen and now can be passed through if the ball came to that same x y coordinate again to make it seem like the brick was deleted, but in reality it just had it's color changed to match the background and now. If the ball were to come back it would go through the if condition and see that the brick is now black and matches the statement, so the ball will just pass through instead of bouncing off of the brick.

DRAW_BLOCK: In this state, we are actually drawing the block on the screen. We did this by first checking if the draw variable has met it's condition of 5'b10000, and if that condition is not true, we set the x and y values for the block equal to itself and added the length and width values to the brick then we incremented the draw variable to make sure that the flow would continue. If it went to the else statement it would reset draw back to 0 and move the state to the next block. For example, if it were block 1, it would go to block 2.

The process was then tweaked a little bit for each block since we have 2 harder to hit smaller blocks, but the only difference between the normal blocks and the smaller ones is the size set for the length, to make it smaller.

All 8 blocks have the same code copied into them with the values tweaked to change the position and for some of them the size.

[PADDLE]

The paddle had four different states similar to that of the bricks; however, they incorporated slightly different states:

INIT_PADDLE: This is where we initialized the size of the paddle and where it would start on the screen. For our paddle we started it at x(8'd10) and y(8'd52) with the size of [3:0] units for length and [4] units for width. Similar to most states, we have the incrementation of draw to continue the cycle. This is where we also initialize the color to black when the game first starts (although it will be hard to see).

ERASE_PADDLE: This state does steps very similar to INIT_PADDLE. The only difference is that this state makes it seem like the paddle is moving, but in reality, it's just cleaning up the path behind the paddle so it looks like it's moving cleanly up and down. This state is kind of like a little robot that is sweeping up after the paddle.

UPDATE_PADDLE: This state just deals with movement of the paddle. In our case it's KEY[1] and KEY[2]. If KEY[1] is pressed, the paddle moves downward, and if KEY[2] is pressed, the paddle moves upwards.

DRAW_PADDLE: This state checks to see if the draw variable is still inside the 6'b100000 parameter, and if it is, the paddle is drawn using the same mechanics as the brick but with different variables.

[BALL]

The ball uses methods similar to that used by the paddle except it's moving at different speeds and directions in comparison to the paddles.

INIT_BALL: This is where we initialized the position of the ball, we wanted to start the ball each time at x(8'd40) and y(8'd40), so each time reset is pressed, the ball goes back to that position. We have a memory bug where whenever you reset the game, whatever direction the ball was heading when you pressed reset, is the direction it will go when the game starts over.

ERASE_BALL: Erase ball does exactly what the ERASE_PADDLE state does. It removes the path of the ball so it does not draw a line and instead looks like the ball is moving on the screen.

UPDATE_BALL: If the ball is in the negative x direction, then the ball will be moving right and vise versa for moving in the positive x direction. If the ball is moving in the positive y direction, then the ball will be moving up and vise verse for the negative y direction. If the ball hits the walls (x = 160, y = 0, y = -136) then the ball will deflect off the wall. If the ball hits the paddle (x direction dependent) then the ball will deflect off the paddle. If the ball gets to reaches x = 0 (edge of the wall), then the game is over.

DRAW_BALL: This state sets the color of the ball to red (3'b100 in RGB) as well. Furthermore, this state sets the x and y values equal to the ball's x and y direction.


After the ball, paddle, and bricks, all that is left is the game over state, which we creatively named "GAME_OVER"

GAME_OVER: In this state, the program just turns the entire screen white to show that you have lost and need to press the reset key to start over.

GAME_WON: In this state, if all the blocks are gone, instead of red for loss, the screen turns green to indicate that you have won the game.

To conclude, this document covered what our final project is about and how we went about creating it. If you are interested in continuing our project or creating one yourself, feel free to reference our code.

Citations: VGA found online (Don't remember where we got it from we were testing a bunch of them and one of them finally worked.)

