This is a very simple program with about a hundred lines consisting of only a single class. <br/>
<br/>
Main variables of the game are:<br/>
	Char ‘*’ : acts as the snake<br/>
	bool gameLive : ends game when it’s false<br/>
	int consoleWidthLimit : defines the width of the console area<br/>
        int consoleHeightLimit : defines the height of the console area<br/>
	int x, y : defines the starting position<br/>
	int dx, dy: movement of snake<br/>
	int delayInMillisecs : used for slow down frames by using thread.sleep<br/>
<p>
The game component is run inside a do-while loop which is conditioned to end when bool variable “GameLive” is set to false.  Currently only way to end game is by pressing ‘Escape’ key, which would change variable ‘GameLive’ to False and end the do-while loop.
The movement of the snake is controlled by a switch case inside the do-while loop mentioned before. It takes input from four directional arrow keys and escape key. The movement of the snake happens by manipulating the variables dx & dy inside the switch case.
</p>
<p>
Lastly, the following block of code contains the snake within the console area. If the snake moves beyond x or y axis, it starts back from the opposite side.
</p>
`x += dx;<br/>
if (x > consoleWidthLimit)<br/>
x = 0;<br/>
if (x < 0)<br/>
x = consoleWidthLimit;<br/>
`