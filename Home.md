Welcome to the L2Game wiki!

What is the game: Solid Knight, is a boss fight, hack and slash type game where you fight a boss which runs across the screen on a horizontal axis, with other enemies around aswell. The game is based in a grassy grove area.

How do you win / loose: the objective of the game is to defeat a boss called the Mosscharger by depleting its HP by hitting it with your sword, the harder the difficulty, the more HP it has. There are also smaller peon enemies running around, the number of these enemies increases the harder the difficulty. You lose by getting hit by the boss, or the smaller peon enemies. In order to avoid the boss and enemies you must jump over them, and swing your sword when you are above the boss to damage it. when the bosses HP is brought down to 0 you win.

NOTE: game objective was changed from winning by accumulating points by killing enemies, to winning by killing a boss by depleting its pool of HP
NOTE: enemies can no longer be hit, and are purely an obstacle
NOTE: changed enemies to be only one, as testing the game found a single enemy to be better for the gameplay
NOTE: changed the number of enemies scaling by difficulty to enemy speed as from testing it was found that it would make for a better user experience

controls:

a key: move left

d key: move right

spacebar: jump

backspace: swing sword

Variables:

playerXsource 
playerYsource 
playerXpos 
playerYpos 


playerXspeed 
playerYspeed 
PLAYER_SIZE 

swordXpos 
swordYpos 
SWORD_WIDTH 
SWORD_HEIGHT 

enemyXpos 
enemyYpos 
ENEMY_WIDTH 
ENEMY_HEIGHT 
enemyXspeed

bossXpos
bossYpos
BOSS_WIDTH
BOSS_HEIGHT
bossXspeed

dKeyPressed 
aKeyPressed 
spaceKeyPressed 
backspaceKeyPressed 


background1 
        

gameover

gamewin 

enemy 

boss

sword

difficulty

pass

gameRun = true // this is for running game and game over

Array

Enemies (hold multiple objects for enemy info)

Object

enemy

color

bosshp

bosshpd


Consts:

PLAYER_WIDTH

PLAYER_HEIGHT

D_KEY
A_KEY
SPACE_KEY 
BACKSPACE_KEY 


Events:

Keydown // runs keyPressed function

Keyup // runs keyPressed function

Functions:

Mainloop // runs 60times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display endgame score and username with message: 'you died'

playerMove

// if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

makeEnemy

// get all enemy variables

// create enemy object that holds variables

// push enemy object into enemies array

drawEnemies

//forEach loop through enemies array and draw using colorRect function

moveEnemies

//forEach loop through enemies array moving changing x pos

// if enemy is out of the left of the canvas then move back to the right and start moving along the left again

// if touching player then set gameRun to false

colorText

// draws text gets msg,x,y,f,c,

drawImg 

// draws imgs on canvas gets src,x,y,w,h

Describing 2 relevant implications:

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.

aesthetics = ensuring that the program looks appealing and is user friendly by design

explaining 2 relevant implications

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.

Addressing 2 relevant implications

Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed.

discussing how the information from planning, testing and trialling of components assisted in the development of a high-quality outcome.

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.

The version control was helpful as I did lose some of my code somehow but that part was in an older version so I was able to go back and get it and incorporate it back into the current file.

[ Add a custom footer](https://github.com/Harveymeek/L1Game/wiki/_new?wiki%5Bname%5D=_Footer)
