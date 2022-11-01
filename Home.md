Welcome to the L2Game wiki!

What is the game: Solid Knight, is an endless hack and slash type game where you kill enemies coming at you.

How do you win / loose: the objective is to accumulate as many points as you can by killing enemies that you hit with your sword. You lose by getting hit by the enemies


Variables

playerXpos, playerYpos, playerSize(Const)

playerXspeed, playerYspeed

gameRun = true // this is for running game and game over

Array

Enemies (hold multiple objects for enemy info)

Object

enemy

Enemy variables

enemyXpos,enemyYpos,

enemySize,enemyXspeed

,enemyYspeed

Events

Keydown // runs keyPressed function

Keyup // runs keyPressed function

Functions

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

colorRect

// draws rectangle gets x,y,w,h, color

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
