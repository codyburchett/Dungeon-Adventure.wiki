Swebsate

I have tasked with create a simple game for an audience of 7 year olds. I will plan, trial, test and develop my computer program using advanced programming techniques. I have chosen to name my game dungeon adventure, as it is a dungeon themed adventure game were the player is required to parry incoming creatures using the arrow keys to move left, right, up and down. The goal of the game is to survive for the longest time avoiding skeletons to gain points. The player is given five lives to begin with and after being hit by a monster the player will lose a life. If the player has no lives the player loses and the game will reset. If the player reaches a certain number of points the game will start to become increasingly more difficult. The image below is the first design of my games layout:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/master/DungeonAdventure_Design.PNG)

When creating my game I first need to create my characters. The enemy in my game will be known as "skeleton" in the game code and the player’s character will be known as the "knight" as these will represent the characters in my game. First my program will need a timer to move the enemy across the screen towards the player. My program will then need to check for collisions between the knight and skeleton, if the enemy hits the player it will result in the player losing a life and the game will update the lives as appropriate. If an enemy is to pass the player leaving the game area the player will be rewarded with a point for avoiding the enemy. The players score will then be increased by one and the enemy will be reset. I have written out my plan in the planning page and am now ready to begin.Firstly I need to load my custom made images into my games folder. (All characters and images used in my game were either made by myself using the Photoshop application or were free for commercial use.) To do this I moved all images to be used in the creation of my game to DungeonAdventure, bin and then into the debug folder. 

I have created two classes, one for the player and one for the enemy. "Skeleton.cs" and "Knight.cs" This is where I will draw the images for my game. Firstly I will draw the enemy. To do this I added this code into the Skeleton class:

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Drawing;
using System.Threading.Tasks;

namespace frmDungeonAdventure
{
    class Skeleton
    {
        // declare fields to use in the class
        public int x, y, width, height;//variables for the rectangle
        public Image skeletonImage;//variable for the skeleton's image
        public Rectangle skeletonRec;//variable for a rectangle to place our image in
        public int score;
        //Create a constructor (initialises the values of the fields)
        public Skeleton(int spacing)
        {
            x = 10;
            y = spacing;
            width = 32;
            height = 38;
            skeletonImage = Image.FromFile("Skeleton.png");
            skeletonRec = new Rectangle(x, y, width, height);
        }
        // Methods for the skeleton class
        public void drawSkeleton(Graphics g)
        {
            skeletonRec = new Rectangle(x, y, width, height);
            g.DrawImage(skeletonImage, skeletonRec);
        }


