What is the game:
A Flappy bird like game, where the player must avoid incoming obstacles/enemies.

How do you win/lose:
There is no way to win, you just survive for as long as possible. To lose you die by colliding with other objects.

What keys are used to play:
W for up .

What vars, constants and functions are needed?:

Variables:
playerYpos, playerSize(Const), playerYspeed, playerXpos(Const) (Only Yspeed will be needed since the player only needs to move up/down)  
gameRun = true // this is for running game and game over 

Array:
Enemies (old multiple objects for enemy info) 

Object:  
enemy 
Enemy variables  
enemyXpos, enemyYpos, enemySize, enemyXspeed (I will only be needing these axis because the enemy will have a fixed random y position and will move along the x axis) 


Events:
Keydown // runs keyPressed function  
Keyup // runs keyPressed function 

Functions:  
Mainloop 
// runs 60 times per second basic runs game 
//if gameRun == true then run all functions inside it 
// if gameRun is false then display endgame score and username 

playerMove
// if keypressed == true (eg left_key) 
Then change playerYpos by playerYspeed 

 
makeEnemy 
// get all enemy variables 
// create enemy object that holds variables 
// push enemy object into enemies array

drawEnemies
//forEach loop through enemies array and draw using colorRect function 
 
moveEnemies  
//forEach loop through enemies array moving changing x and y pos (edit needed) 
// if touching player then set gamerun to false 

drawText
// puts text on screen for lose & score
colorRect 
// draws rectangle gets x,y,w,h, color  

 
