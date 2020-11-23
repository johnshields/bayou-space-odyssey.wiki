# *A BAYOU-SPACE ODDYSSEY*
#### Mobile Application Development 3 Project
#### John Shields - G00348436

# Introduction
This Developer Diary reports the development of the game A BAYOU-SPACE ODDYSSEY. This game was designed by another student and it is begin developed by me. This game's development will be over the first semester of fourth year. The game's design document leaves the design to be very open. This means that a lot of changes can happen to the game.

Game Implementations:
* Player Movement and Mechanics
* Level Development
* Enemy Movement and Mechanics
* Respawn Player
* Score System
* Power Ups
* Multiplayer
* Main Menu
* In Game Menus
* Options Menu - Resolution Options and Controls Mechanics

# Meeting with the Designer
#### Meeting 1 - 21st of October 2020
I messaged the designer on Microsoft Teams and asked for the design document. Shortly after they sent it and had a look I got the impression that the design of the game is very open leaving me to actually further the design. Which meant that the design was up to me as long as it was an Endless 3D Runner. This gives me lots of freedom as a developer. After this meeting I did research on the game and began to watch Unity tutorials to have a better idea of what to do and to plan ahead. I put together a Plan for the game just to get to know what the world is going to look like and to get a feel how the game would actually play. This Plan brings me to my next meeting with my designer.

#### Meeting 2 - 23rd of October 2020
I messaged  the designer the Plan and they were very supportive of my ideas. This plan mainly consisted the level design. I named the game 'A Bayou-Space Odyssey' (inspired by the film '2001: A Space Odyssey') and the character Kal (inspired by the super computer 'The Hal 9000' from the same film). I when for a 3 level structure. Level 1 takes place in a desert with the obstacles are road blocks and cacti with one spider enemy near the end. The player has to jump or go from side to side (dodge) to avoid these obstacles. The player also has to collect bolts in order to get a score. Once the player gets to the covered boat at the end of the player have completed the level and can move onto Level 2. Level 2 now takes place in a swamp/bayou area. Level 2 is 3 times the size of Level 1. Similar to Level 1 the player has to dodge logs and trees. There will be much more enemies on this level, bears, crocodiles and frogs. The player has to get through this level and find Kal's ship at the very end. This ship will bring the player to the third level Mars. Level 3 is twice the size of Level 2. In Level 3 the player will have to dodge craters and space pods. The enemies on this level are aliens and robots. There will be more than one type of alien. The player has to get through this level and get to Kal's home at the very end. That is the level structure of the game. The designer agreed with this plan so I went forward from there.

#### Meeting 3 - 18th of November 2020

# The Development Process
#### 13th of November 2020
I began making the game by creating a new 3D Game project in Unity. I created a terrain and edited the textures to make it look like a desert. Next I got the 'Toonbot' asset from the Unity Asset Store. I spent some time looking at different characters and this one seem perfect for the game. The asset already had the animations of Idle, Walk, Run and Attack. I decided will be mainly using Idle and Run. The asset worked right out of the box but the player controls did not suit the game. I followed this [tutorial](https://www.youtube.com/watch?v=Fn1Pm6nnPVk&ab_channel=Quick%27nDirty) to help me make a script for the player movements. This tutorial also helped me with getting the camera to follow the player which also needed a script for the camera. With these two function now in place I now had a player that can run in all directions with the camera following closely behind.