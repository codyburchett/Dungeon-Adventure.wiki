![](DungeonAdventure_Design)## Planning:

I have been tasked with planning, testing and developing a computer game using advanced programming techniques. I will utilize a development process to help make informed decisions throughout the coding, testing and trialing of my program and show ongoing refinement to improve the functionality and quality of your program. To start with I had to come up with an idea for a game. Because it is made for a class of seven year olds, I have decided to create a game in which the user will play as a heroic knight and dodge evil monsters.

## Inputs:

Player's name, number of lives, stop and start button, ability to move character up, down, left, right and ability to start and stop music. 

## Outputs:

Display players name, score and number of lives remaining, enemies moving left and right, and player moving up, down, left and right.

## Variables:

Both lives and score as an integer, area as a rectangle and player as a bitmap.

## Processing: 

The program needs to move the enemies across either side of the panel from left to right. The program needs to check for collisions between the player and the enemies, and whether the enemies have passed through the player, hit the edge of the screen and updated the score and lives appropriately. If a certain score is reached, the enemy speeds increase. Another timer will be used to animate the enemies, and another to animate the player. The program also needs to check for a key down event to see whether the up, down, left or right arrow key was pressed, to move the player. There will also be a key up event to allow for smooth movement.

## Psuedocode:

Display initial screen

Declare variables to be used

Display instructions

Enter player name

Enter number of lives

When user clicks "start" enable timers to start the game

Repeat

Move enemies across the screen

Move player left, right, up or down in response to the arrow keys

If a missile reaches the right of the screen then
* Place missile back on the left of the screen
* Increase score by 1
* Display the score

If a missile hits the player’s character then
* Decrease lives by 1
* Display the score.

If lives reach 0 then display game over screen

![](https://github.com/codyburchett/Dungeon-Adventure/blob/master/DungeonAdventure_Design.PNG)
