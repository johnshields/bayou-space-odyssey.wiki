# *A Bayou-Space Odyssey*
#### Mobile Application Development 3 Project
#### John Shields - G00348436

# Introduction
This Developer Diary reports the development of the game *'A Bayou-Space Odyssey'*. This game was designed by another student and it is begin developed by me. This game's development will be over the first semester of fourth year. The game's design document leaves the design to be very open. This means that a lot of changes can happen to the game.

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

# Meetings with the Designer
#### Meeting 1 - 21st of October 2020
I messaged the designer on Microsoft Teams and asked for the design document. Shortly after he sent it and I had a look and I got the impression that the design of the game is very open leaving me to actually further the design. Which meant that the design was up to me as long as it was an Endless 3D Runner. This gives me lots of freedom as a developer. After this meeting I did research on the game and began to watch Unity tutorials to have a better idea of what to do and to plan ahead. I put together a Plan for the game just to get to know what the world is going to look like and to get a feel how the game would actually play. This Plan brings me to my next meeting with my designer.

#### Meeting 2 - 23rd of October 2020
I messaged  the designer the Plan and he were very supportive of my ideas. This plan mainly consisted the level design. I named the game *'A Bayou-Space Odyssey'* (inspired by the film [*'2001: A Space Odyssey'*](https://g.co/kgs/EhQJzd)) and the character Kal (inspired by the super computer [*'The Hal 9000'*](https://g.co/kgs/AXmNbE) from the same film). I when for a 3 level structure. Level 1 takes place in a desert with the obstacles are road blocks and cacti with one spider enemy near the end. The player has to jump or go from side to side (dodge) to avoid these obstacles. The player also has to collect bolts in order to get a score. Once the player gets to the covered boat at the end of the player have completed the level and can move onto Level 2. Level 2 now takes place in a swamp/bayou area. Level 2 is 3 times the size of Level 1. Similar to Level 1 the player has to dodge logs and trees. There will be much more enemies on this level, bears, crocodiles and frogs. The player has to get through this level and find Kal's ship at the very end. This ship will bring the player to the third level Mars. Level 3 is twice the size of Level 2. In Level 3 the player will have to dodge craters and space pods. The enemies on this level are aliens and robots. There will be more than one type of alien. The player has to get through this level and get to Kal's home at the very end. That is the level structure of the game. The designer agreed with this plan so I went forward from there.

#### Meeting 3 - 18th of November 2020
A few weeks passed and I had began to develop the game and with that I wanted to make a few of changes to it's design so I messaged the designer to discuss these changes. The first change is the controls. I have them set up for WASD and space to jump and I think it's actually better to allow the play to control the player going forward as it isn't really an endless runner as it has different levels. The second change was the score system. I wanted to alter it from distance to the bolt pick ups. I believe this would work better since the game has different levels and each level has an ending point. The third change was to change the power up of 'double jump' to 'double bolts'. I thought that the 'double jump' didn't actually add an advantage to the player so it was quite the pointless power up. The designer agreed to these changes. I also sent some screenshots of the game and he seemed to be impressed.

#### Meeting 4 - To be had ...

# The Development Process
#### 13th of November 2020
I began making the game by creating a new 3D Game project in Unity. I created a terrain and edited the textures to make it look like a desert. Next I got the ['Sleek Toon Bot'](https://assetstore.unity.com/packages/3d/characters/robots/sleek-toon-bot-free-34490) asset from the [Unity Asset Store](https://assetstore.unity.com/). I spent some time looking at different characters and this one seem perfect for the game. The asset already had the animations of Idle, Walk, Run and Attack. I decided will be mainly using Idle and Run. The asset worked right out of the box but the player controls did not suit the game. I followed this [tutorial](https://www.youtube.com/watch?v=Fn1Pm6nnPVk&ab_channel=Quick%27nDirty) to help me make a script for the player movements. This tutorial also helped me with getting the camera to follow the player which also needed a script for the camera. With these two function now in place I now had a player that can run in all directions with the camera following closely behind. Next step was to get the player to jump. We had covered this in a [lab](https://web.microsoftstream.com/video/480d739f-5c41-42a4-91ef-6c9b83b6c4fa?referrer=https:%2F%2Flearnonline.gmit.ie%2F) in the course so this was pretty easy to implement. Now that the player movement has been fully implemented I could now design the level. 

I created a track that had terrain heaps at either side. On this track I created two walls of hedges so player cannot get off the track. With this in place I got some assets from the Unity Asset Store such as [cacti](https://assetstore.unity.com/packages/3d/environments/landscapes/polydesert-107196) and [road blocks](https://assetstore.unity.com/packages/3d/environments/urban/low-poly-street-pack-67475). I place these through out the level. With these obstacle now in place I decided to add [bolts](https://assetstore.unity.com/packages/3d/props/industrial/bolt-and-nut-2763) which I also got from the Unity Asset Store. I placed bolts through out the level. These bolts would need a script in order for the player to actually pick them up. We also covered this in a [lab](https://web.microsoftstream.com/video/86cdbc89-9481-4d65-858b-b2bf179b2482) so this was pretty straight forward. With these all in place I had the basic set up for Level 1.

#### 14th of November 2020
Now that I had the basis of Level 1 done I got a [spider enemy](https://assetstore.unity.com/packages/3d/characters/animals/insects/animated-spiders-pack-9864) from the Unity Asset store. This spider was not suiting the game so I went back to the store and had another look. I found one and this [spider](https://assetstore.unity.com/packages/3d/characters/animals/insects/animated-spider-22986) suited the desert theme of the level. This spider was pretty easy to implement as we had covered making enemies in a [lab](https://web.microsoftstream.com/video/2a82150f-9a5d-4fe6-b5b2-a796b181dc23). After this was complete I added some audio to the obstacles, bolts, player and the spider. I got these sounds from [here](https://freesound.org/).

#### 15th of November 2020
Level 1 is now almost complete. I thought the level looked a bit lifeless so I decided to have the bolts rotate by following this [tutorial](https://www.youtube.com/watch?v=OwIE3GI8Rdg&t=87s&ab_channel=OXMONDTutorials). After this was added I thought a golden bolt would be fitting to have at the end of the level. This bolts is worth 10 regular bolts. The next implementation was to add a portal to the next level again we covered this in a [lab](https://web.microsoftstream.com/video/b3cc0027-0261-4084-b756-502625abdc41) so I found it straight forward and I got it working on a [boat](https://assetstore.unity.com/packages/3d/vehicles/sea/old-rowboat-31917) I found on the Unity Asset Store. Since I had the next level portal working I decided to make a Start Menu but this was only basic with no UI so this had to be worked on more.

#### 16th of November 2020
Now that the next level portals were working I decided to add an actual portal level. I created a level with this [water](https://assetstore.unity.com/packages/tools/particles-effects/lowpoly-water-107563) I got from the Unity Asset Store. Next I added the boat and added a fixed joint component to connect it with the player. I first tried to make a timeline to have this like a cut scene. This really  wasn't  working well so I added the player script to this new player so I could control the player and the boat. I added a level portal but I was thinking how is the player going to know that they have to make the player and boat go forward in order to get to the next level. I decided to add another bolt right at the portal and coloured the texture to make it purple. For the time being I duplicated Level 1 for Level 2 and 3. This was just so I could get the flow of the game working.

From here I wanted to put more work into my Start Menu (now Main Menu) and add a UI to the game. This [tutorial](https://www.youtube.com/watch?v=-GWjA6dixV4) helped me greatly as it was easy to follow and suited the purpose for the game. Next I decided to make the Pause Menu. The same youtuber also had a [tutorial](https://www.youtube.com/watch?v=9dYDBomQpBQ&t=203s&ab_channel=BMo) on this which I was extremely glad of. Since I got these added I set up an Options Menu which was a pretty similar set up to the Main Menu. With these menus now in place I had a nice UI implemented into the game. 

#### 17th of November 2020
The game needed a bolt counter so I managed to get it working with this [tutorial](https://www.youtube.com/watch?v=-EIXQHxoicg&t=96s&ab_channel=AlexanderZotov). Now the bolts collected by the player are displayed on a basic UI on the top of the screen. This needed to improved. I updated the bolt counter with a nicer font and made it much bigger as it was hard to see. This [tutorial](https://www.youtube.com/watch?v=ffFAsjhCrR4&ab_channel=LearnEverythingFast) helped me here. All I had to do was get the bolts to save over the levels. This was by far the hardest thing to implement in the game yet. After watching many tutorials and googling for hours I finally got it to work by putting multiple solution together. Add first I tried to have the bolt counter to be set to DontDestoryOnLoad but this ended up just not destroying the player which made for a very buggy game. I decided to take a break from this and to work on the 2nd Portal. This worked very similar to the first. It was set in [space](https://assetstore.unity.com/packages/2d/textures-materials/sky/earth-planets-skyboxes-53752) and the player can control a [Space-ship](https://assetstore.unity.com/packages/3d/vehicles/space/alien-ships-pack-131137) to get the purple bolt and go on to he next level. This ship asset had some nice textures so I added one to Kal to make him more unique for the game.

After my short break a I came across the PlayerPrefs. This was just the thing I need to do to get my bolt counter working but I could only get this working because of what I learned from failing to do it by DontDestoryOnLoad. Now that the bolts saves across the level I added a line of code to delete them once the player starts the game from the Main Menu.

#### 18th of November 2020
When I thought I had met the hardest thing to implement in the game another one comes along and proves to be much harder! First I wanted to actually give the game Options. So I first tried to set up a volume level and then I realized that wasn't very necessary since this can be controls by the device the is being played on. I decided to allow the player to choose was resolution would they like to play in. This [tutorial](https://www.youtube.com/watch?v=n-JVAOAOYbg&ab_channel=Anxoxunity3D) helped me set up a UI and the options of having the game to be in Low (1152x646), Medium (1280x1010), HD (1920x1080) and Default which is HD. This would only work in an actual build of the game so I will have to test to see if this actually works.

Now comes the hard part. Changing the control mechanisms in game. I followed this [four part tutorial series](https://www.youtube.com/watch?v=HZVqFIRmdNs&ab_channel=inScopeStudios) and this helped me set up a UI for the player change the controls. The player can change the controls from WASD and Space to what ever they wanted (except for the shift keys and mouse). This is saved by the PlayerPrefs which I used earlier to make the bolts save but this did not work like the bolts. When the player starts the game after changing the controls the game automatically resets them to WASD and Space. I began to think something was wrong with my code but I went back to the Control Option and my edited controls were still there. I messaged the youtuber and asked if this only works in an actual build of the game like the Resolution Controls but no he said it should also work in the Unity Editor. I decided to call it a day as I had already got a lot done.

I also met with the designer on this day and we discussed some changes that I would later implement into the game.

#### 19th of November 2020
I wanted to update the UI as it was a bit clunky and did not resize. I updated the UI on all the menus with a green and navy colour scheme. I tried once again to get the Control Options working but I again failed to do so. I will have to look into this more.

#### 23rd of November 2020
I wanted to work on the game levels more that the Controls Options to get an actual game working. So I am now designing Level 2. I bought an [Animal Assets pack](https://assetstore.unity.com/packages/3d/characters/animals/animal-pack-deluxe-99702) from the store as these best suited my needs. I put the bears, crocodiles and frogs throughout the level and added the enemy script to them. They work much the same as the spider on Level 1.

#### Next working day



                                                                        END OF DEVELOPER DIARY