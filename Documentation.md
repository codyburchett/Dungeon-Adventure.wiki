Swebsate

I have tasked with create a simple game for an audience of 7 year olds. I will plan, trial, test and develop my computer program using advanced programming techniques. I have chosen to name my game dungeon adventure, as it is a dungeon themed adventure game were the player is required to parry incoming creatures using the arrow keys to move left, right, up and down. The goal of the game is to survive for the longest time avoiding skeletons to gain points. The player is given five lives to begin with and after being hit by a monster the player will lose a life. If the player has no lives the player loses and the game will reset. If the player reaches a certain number of points the game will start to become increasingly more difficult. The image below is the first design of my games layout:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/master/DungeonAdventure_Design.PNG)

When creating my game I first need to create my characters. The enemy in my game will be known as "skeleton" in the game code and the player’s character will be known as the "knight" as these will represent the characters in my game. First my program will need a timer to move the enemy across the screen towards the player. My program will then need to check for collisions between the knight and skeleton, if the enemy hits the player it will result in the player losing a life and the game will update the lives as appropriate. If an enemy is to pass the player leaving the game area the player will be rewarded with a point for avoiding the enemy. The players score will then be increased by one and the enemy will be reset.

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_Layout.PNG)

By trying to keep to an atheistic minimalist design I have chosen to change the layout of my game. I plan to move the player lives and score to the top right corner of the panel giving my game a sleeker look. I then plan to have the start and stop button located in the top left corner of the panel. This live leave everything along one bar giving it a sleek look. This will be how my games layout looks for now but it may change as I further develop and add to my game.

When it comes to moving my character my program will need to scan for the KeyDown event to see whether the left, right, up and down key are being pressed down to move the player, and the Keyup event to check when the an arrow key is released. (This will enable smooth movement using the arrow keys.) This is what I plan do to: (note: all lines of code that begin with two slashes // means the that code will contain comments)

Set up (initialization)
//Declare the variables to be used
Graphics object: g needed to draw on
Image: knight, Cyclopes
Integers: score, lives
Integers: x, y (position of a Rectangle containing Skeleton image); width (of rectangle), height (of rectangle)

//Set up Image and Rectangle objects
Knight

On Startup (When Form Loads)
Display the instructions for game starts
Display lives

Start (MnuStart)
Set score to 0
Enable the timers to start the game

Paint (PnlGame_Paint)
Draw the Skeleton in PnlGame
Draw the knight

Timer (TmrSkeleton)
//code in here is repeated every tick of the timer
// Move Cyclopes randomly across the screen
Add a random number to each Skeleton X value (area.X)
Redraw PnlGame
If a Skeleton reaches the end of the screen then
Add 1 to the Score
Place Skeleton back at the start of PnlGame
End if lives = 0

Timer for Knight (TmrKnight)
If left arrow is pressed then move knight 5 to the left
If knight is too close to left of PnlGame Then
Keep knight in Game Area

If right arrow is pressed then move knight 5 to the right
If knight is too close to right of PnlGame Then
Keep knight in Game Area

If up arrow is pressed then move knight 5 to the top
If knight is too close to top of PnlGame Then
Keep knight in Game Area

If down arrow is pressed then move knight 5 to the bottom
If knight is too close to bottom of PnlGame Then
Keep knight in Game Area

If a Skeleton hits the knight then
Remove a life
If lives =0 Then
Stop the game //stop timers
Display “Game Over”

Now we can move on to the game itself. Firstly I need to load my custom made images into my games folder. (All characters and images used in my game were either made by myself using the Photoshop application or were free for commercial use.) To do this I moved all images to be used in the creation of my game to DungeonAdventure, bin and then into the debug folder. 

I have created two classes to draw my images into the game one for the player "Knight.cs" and one for the enemy "Skeleton.cs" Firstly I will draw my skeleton with this code below:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_SkeletonClass.PNG)

Here is the draw knight code for the knight class:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_KnightClass.PNG)

And the from code. Now if I run my program we can see both the knight and skeleton located on the game panel

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_FormDrawing.PNG)


The next step is to move the skeleton across the game panel, to do this I need to add a timer to the form called TmrSkeleton, my plan is to move the enemy’s across the game panel at a random speed and to increase the speed as the player progresses I have set the interval property of the timer to 100ms and enabled the timer (Enabled = true) I now need double click the timer and add the appropriate code to the TmrSkeleton tick event. But first to make the enemy move across the panel at a random speed I need to declare the variable speed in the declarations. (I also need to make sure once the enemy reaches the end it gets placed back at the start) Here is my tick event code:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_KnightFormMovementSkeleton.PNG)

I now need to make sure that once each Skeleton reaches the end of the game panel they will then reappear back at the beginning, to do this I will need to move the skeleton to a new location when it reaches a certain point. I can do this in the skeletons class by adding this code:

* skeletonRec.Location = new Point(x, y);
* if (skeletonRec.Location.X > 500)
*        {
*                 score += 1;// add 1 to score when skeleton reaches end of panel
*                 x = 0;
*                 skeletonRec.Location = new Point(x, y);
*        }

Now when a Skeleton reaches the end of the panel it will be moved back to the beginning and a point will be added to the score. After running the game I can see that the game runs smoothly and all Skeleton move across the PnlGame area as predicted. 

The next step is to move my character around the screen, unlike the CSharp Dodge game I plan to have my character move in all directions rather than just side to side, or up and down. My program will need to scan for the KeyDown event to see whether the left, right, up and down key are being pressed down to move the player, and the Keyup event to check when the an arrow key is released. Initially I need to declare the boolean variable for the form, left, right, up and down, then I will go to the forms events and double click both the KeyDown and KeyUp events and add the appropriate code.

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_KnightFormMovement2.PNG)

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_KnightFormMovement.PNG)

I then need to add this code into the Knights class and repeat it for the other directions to prevent my Knight from leaving the game panel

![](https://github.com/codyburchett/Dungeon-Adventure/blob/Images/DungeonAdventure_KnightClass2.PNG)






