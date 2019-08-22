Swebsate

I have tasked with create a simple game for an audience of 7 year olds. I will plan, trial, test and develop my computer program using advanced programming techniques. I have chosen to name my game dungeon adventure, as it is a dungeon themed adventure game were the player is required to parry incoming creatures using the arrow keys to move left, right, up and down. The goal of the game is to survive for the longest time avoiding skeletons to gain points. The player is given five lives to begin with and after being hit by a monster the player will lose a life. If the player has no lives the player loses and the game will reset. If the player reaches a certain number of points the game will start to become increasingly more difficult. The image below is the first design of my games layout:

![](https://github.com/codyburchett/Dungeon-Adventure/blob/master/DungeonAdventure_Design.PNG)

When creating my game I first need to create my characters. The enemy in my game will be known as "skeleton" in the game code and the player’s character will be known as the "knight" as these will represent the characters in my game. First my program will need a timer to move the enemy across the screen towards the player. My program will then need to check for collisions between the knight and skeleton, if the enemy hits the player it will result in the player losing a life and the game will update the lives as appropriate. If an enemy is to pass the player leaving the game area the player will be rewarded with a point for avoiding the enemy. The players score will then be increased by one and the enemy will be reset. I have written out my plan in the planning page and am now ready to begin.

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using System.Reflection;

namespace frmDungeonAdventure
{
    public partial class FrmDungeonAdventure : Form
    {
        Graphics g; //declare a graphics object called g
        // declare space for an array of 7 objects called planet 
        Skeleton[] skeleton = new Skeleton[7];
        Random xspeed = new Random();
        Knight knight = new Knight();
        bool left, right, up, down;
        int score, lives;
        string move;



        public FrmDungeonAdventure()
        {
            InitializeComponent();
            typeof(Panel).InvokeMember("DoubleBuffered", BindingFlags.SetProperty | BindingFlags.Instance | BindingFlags.NonPublic, null, pnlGame, new object[] { true });


            for (int i = 0; i < 7; i++)
            {
                int y = 10 + (i * 75);
                skeleton[i] = new Skeleton(y);
            }

        }


        private void pnlGame_Paint(object sender, PaintEventArgs e)
        {
            //get the graphics used to paint on the panel control
            g = e.Graphics;
            //call the Planet class's DrawSkeleton method to draw the image skeleton1 
            for (int i = 0; i < 5; i++)
            {
                //call the skeleton class's drawSkeleton method to draw the images
                // generate a random number from 5 to 20 and put it in rndmspeed
                int rndmspeed = xspeed.Next(2, 10);
                skeleton[i].x += rndmspeed;

                skeleton[i].drawSkeleton(g);
                knight.drawKnight(g);
            }


        } 

