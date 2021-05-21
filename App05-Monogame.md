# Introduction
This app will a create a simple 2D game similar to FlappyBird where the player moves a character to avoid incoming obstacles and increasing their score.     
   
![MonoGame](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05TitleScreen.png)

# General Requirements (16 Marks) 

*The student must remove these general features and replace them with a specific game description and list of proposed game features to gain the specified marks.  The deadline is Week 11*

The game must contain the following general features
1. The player can move a character around the screen to accomplish some objective. 
2. Other moving objects/characters will try to stop the player accomplishing their objective.
2. As the player proceeds their score can be increased by certain acts.
3. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
4. There should be graphical setting or background for the game.
5. The game should contain collision detection between the player object and other objects such as fixed objects such as walls, trees, rocks.
6. One extra features that extent/improve the general requirements such as animated characters, rotation, movement in all directions, sound effects, music.
7. If working in teams the game must contain one level for each team member (e.g. team of 3 needs three levels)

#  Extra Features
By far the simplest game to go for is one where each sprite is simply a single image, and the player controlling the player sprite can only move in 2 or 4 directions.  The following extra features are ranked in order of difficulty.
1. Player or other Sprite moves in all directions.
2. Sprites with a single animation
3. Sprites with one animation for each of 4 directions.
4. Sprites with unlimited animations.
5. Firing projectiles or spawning enemies.
6. Spawning animated enemies.     

PLEASE GET A GAME WORKING WITH SIMPLE SPRITES FIRST AND THEN ADD ONE OR MORE OF THESE EXTENSIONS.
The majority of the marks > 70% are for a simple working game.
# Game Use Case Diagram (20 Marks)
*This must include all the proposed features, your tutor must mark it in week 11 before coding starts*
# Use Case Descriptions (20 Marks)
* Players will position their hands on the keyboard. Over the W key for the first player, and the Up Arrow key for the second player
* Using the mouse they will click New Game to start the game
* Both players will then use either the W key or Up Arrow Key to avoid incoming Pipes
* Getting hit decreases your score
* The player with the higher score at the end of 50 seconds is the winner

# Game Class Diagram (20 marks)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05GameClassDiagram.png)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05MenuClassDiagram.png)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05ButtonClassDiagram.png)

![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05SpritePlayerClassDiagram.png)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05SecondarySpritesClassDiagram.png)


*This must be reverse engineered after coding is completed*
# Game Testing
## Screen Shots (16 Marks)

![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05Screen1.png)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05Screen2.png)
## "Dev mode"
By pressing the R key you can toggle information and hitboxes, useful for troubleshooting
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05Screen3.png)
![](https://github.com/VincentA55/CO453ConsoleApp15/blob/master/ConsoleAppProject/Images/App05Screen4.png)


*At least 4 screen shots Game start, middle and ending (win and lose)*
## Game Walkthrough (46 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of losing the game*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement : I added a "Dev mode" to assist in development and save time when troubleshooting a new feature being added
2. Improvement : Player sprites have rotation when jumping and getting hit, which adds "game feel" to these actions
3. Limitation : Sprites with animations do not have collision enabled , ie Coins cannot be collected without crashing the game
4. Extension : I created power up animations and an item but never got around to implementing them, again because of the animation and collisions not working
5. Extension : The birds are able to shoot projectiles but at the moment they have no uses, other than to show understanding of the code 