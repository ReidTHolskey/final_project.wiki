Welcome to the WiKi!

**Game Description:** 
For our project, we decided to clone the classic game Brick Breaker on an FPGA board. To play the game, a user must use the keys labeled KEY[1] and KEY[2] on the board to move the paddle up and down the screen and hit the ball. After making contact with the paddle, the ball is sent back to the bricks. The goal of the game is to get all of the bricks removed from the screen. If the ball goes behind the paddle and hits the wall, the user is met with a red screen, meaning the game is over and they have lost. The user can easily restart the game by pressing KEY[0] on the FPGA board.


**Background Information:**
To design this game, we had to first locate a working VGA (Video Graphics Array) controller. After successfully implementing a VGA module, it was time to get things to display on the screen. We used a finite state machine to flow through the different states of our project. To display the bricks on the screen, our first mission was to make one brick appear and behave properly. After we got one brick working, we were able to repeat the design and create a total of eight bricks, all of which were at different positions on the screen. After the bricks were placed into their correct positions, we focused on the movement and contact of the ball. We had to create variables that dealt with the movement of the ball in all directions. We also had to make sure that when the ball made contact with a specific spot of the brick, it would not only bounce back in the direction that it impacted the brick from, but it would also update the screen and get rid of the brick by making it the same color as the background. After figuring out the contact of the ball on the brick, we created a new brick that acted as a paddle and implemented the same contact mechanism. This time, after making contact with the paddle, the paddle remained visible, and the ball simply deflected off of it. After successfully figuring out contact with the paddle, we were then able to create some code that updated the location of the paddle when a key is pressed.


**Description of FSM:**

[BRICKS]

INIT_BRICK: This is where we initialized the values for the brick. We set the value for the x and y coordinates in correlation to the screen. For example, brick 1's x is at 8'd150, and its y is at 8'd10. This corresponds to where the brick is initialized on the screen. We are also able to set the color of the brick by using simple RGB numbers, so we made the bricks red (RGB code: 3'b100).

UPDATE_BRICK: This is where we updated each brick after being hit with the ball. After the contact occurs, this state also tells the program what to do next. At the start of this state, we set the draw counter to 8'b0 then checked to see if the ball has crossed the bricks x or y position on the screen, and whether the brick’s color is already black. If the brick that has been hit is not already black, its color gets changed to black, making it "disappear" off the screen and now can be passed through if the ball approaches that same x y coordinate because the if statement is not satisfied.

DRAW_BRICK: In this state, we are actually drawing the brick on the screen. We did this by first checking if the draw variable has met its condition of 5'b10000, and if that condition is not true, we set the x and y values for the brick equal to itself and added the length and width values to the brick. Furthermore, we incremented the draw variable to make sure that the flow would continue. If it went to the else statement it would reset draw back to 0 and move the state to the next brick. For example, if it were brick 1, it would go to brick 2.

The process was then tweaked a little bit for each brick since we have 2 harder to hit smaller bricks, but the only difference between the normal bricks and the smaller ones is the size set for the length, to make it smaller.

All 8 bricks have the same code copied into them with the values tweaked to change the position and the size for some.

[PADDLE]

The paddle had four different states similar to that of the bricks; however, they incorporated slightly different states:

INIT_PADDLE: This is where we initialized the size of the paddle and where it would start on the screen. For our paddle, we started it at x(8'd10) and y(8'd52) with the size of [3:0] units for length and [4] units for width. Similar to most states, we have the incrementation of draw to continue the cycle. This is where we also initialize the color to black when the game first starts (although it will be hard to see).

ERASE_PADDLE: This state does steps very similar to INIT_PADDLE. The only difference is that this state makes it seem like the paddle is moving, but in reality, it's just cleaning up the path behind the paddle so it looks like it's moving cleanly up and down. This state is kind of like a little robot that is sweeping up after the paddle.

UPDATE_PADDLE: This state just deals with movement of the paddle. In our case it's KEY[1] and KEY[2]. If KEY[1] is pressed, the paddle moves downward, and if KEY[2] is pressed, the paddle moves upwards.

DRAW_PADDLE: This state checks to see if the draw variable is still inside the 6'b100000 parameter, and if it is, the paddle is drawn using the same logic as the brick but with different variables.

[BALL]

The ball uses methods similar to that used by the paddle except it's moving at different speeds and directions in comparison to the paddles.

INIT_BALL: This is where we initialized the position of the ball, we wanted to start the ball each time at x(8'd40) and y(8'd40), so each time reset is pressed, the ball goes back to that position.

ERASE_BALL: Erase ball does exactly what the ERASE_PADDLE state does. It removes the path of the ball so it does not draw a line and instead looks like the ball is moving on the screen.

UPDATE_BALL: If the ball is in the negative x direction, then the ball will be moving right and vice versa for moving in the positive x direction. If the ball is moving in the positive y direction, then the ball will be moving up and vice versa for the negative y direction. If the ball hits the walls (x = 160, y = 0, y = -136) then the ball will deflect off the wall. If the ball hits the paddle (x direction dependent) then the ball will deflect off the paddle. If the ball reaches x = 0 (edge of the wall), then the game is over.

DRAW_BALL: This state sets the color of the ball to red (3'b100 in RGB) as well. Furthermore, this state also sets the x and y values equal to the ball's x and y direction.

After the ball, paddle, and bricks were successfully implemented, all that was left was a game won and game over state, which we creatively named "GAME_OVER" and “GAME_WON.”

GAME_WON: In this state, if all the bricks are gone (all black), the screen turns green to indicate that you have won the game.

GAME_OVER: In this state, the program just turns the entire screen red to indicate that you have lost and need to press the reset key to start over.


**Conclusion:**
In conclusion, we used Verilog to create Brick Breaker on an FPGA, and this document covers in great detail how we went about creating each element of our project.


**Project demo:**
https://www.youtube.com/watch?v=7BFWW1VdJg0


**Citations:** 
We were unable to implement the VGA module given to us, so we set out to find one we could implement properly. This led us to the following VGA Verilog codes by user “Navash914”: https://github.com/Navash914/Verilog-HDL/tree/master/Lab7. We were able to combine the Verilog codes together into a working VGA module which we shared with the rest of the class.
