# Inputs
* Player’s name (4-20 characters inclusive),
* Number of lives to start with (1-5 inclusive),
* Click to start the game,
* Mouse and keyboard input during the game,

# Outputs
* Player name,
* Score,
* Number of lives left,
* Drawing the game world
* Planets,
* Spaceship,
* Variables
* score as integer,
* lives as integer,
* spaceship as Bitmap,
* area as rectangle

# Processing
The program needs to move the planets down the game area. The program needs to check for collisions between the planets and the spaceship, whether the planets have reached the bottom of the game area. Then update the score and lives as appropriate. If a certain score is reached the planets’ speed will be increased. Another timer will be used to animate the spaceship moving. The program needs to scan for a KeyDown event to see whether the left and right arrows are down to move the spaceship. (We will also have a KeyUp event to check when a key is released. This enables smooth movement using the arrow keys.)
