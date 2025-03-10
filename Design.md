# **Narrative structure**
Pengo’s home has been infested with blob-shaped monsters, called Sno-Bees. 
To defend it, Pengo’s mission is to crush the invaders with ice blocks and survive the creatures through the levels.

# **Analysis of each level**
In Pengo, there are a total of 16 different levels. On each of them, a different maze structure is generated, and the number of Sno-Bees increases on every couple levels. However, no new mechanics or items are added as the game advances. 

The number of Sno-Bees (eggs included) on each level in the first version of the game (also known as popcorn) is specified in the following table:

|Level |Number of Sno-Bees|
|------|------------------|
|1 to 2|6|
|3 to 7|8|
|8 to 11|10|
|12+|12|

As for the game’s collision layout, since Pengo is a grid-based game, its collision system follows structured rules that are tied to the maze’s layout.

## **Collision layout**
The aforementioned maze is a 13x15 grid layout where each tile may contain an empty space without any collisions or an object the player can collide with:
* Ice blocks: can be pushed by the player and crushed by both the player and the enemies. A collision check occurs after Pengo pushes an ice block where the game inspects whether the space behind it is empty or not. If it’s empty, the block will slide in the direction the player pushed it until it hits another solid object. If there’s a solid object behind it, the block will be crushed. Furthermore, if the block hits a Snow-Bee while it’s sliding, the enemy will be defeated and award points to the player.
* Diamond blocks: unbreakable objects that can also be pushed, the same collision rules as the ice blocks are applied when the player pushes them.
* Sno-Bees: enemies that move around the grid map in the four main directions (up, down, left, right) following their own algorithm specified in the Gameplay section.

Additionally, there are four walls around the perimeter of the map that the player can’t trespass. However, the player is able to interact with it by pushing it and stunning the enemies that enter in contact with it while the wall is shaking.


# **Gameplay**
To control Pengo the player uses just a joystick and a button. If the player presses the button while pushing the joystick against an ice block or a diamond there will be 2 consequences: the player is gonna push the block since the block meets another piece of block or, if there is another block facing the block you are trying to push, the first one is gonna break.

The goal of the game is to destroy all the Sno-Bees by pushing ice blocks to squash them, run over them after stunning them at a wall or crushing blocks that contain Sno-Bee eggs. If Pengo touches an active Sno-Bee or a Blob, the player loses one life. The game ends when all the lives are lost. Depending on how much time it took the player to pass the level, there will be some awards bonus points.

At the beginning of each level, a certain number of eggs will emerge into Sno-Bees. Said eggs will flash each time that a Sno-Bee dies, for example; if one Sno-Bee dies, one block will flash, if two Sno-Bees die, two blocks will flash, and so on. The eggs can be eliminated if the player crushes the ice blocks that contain them.
## **Points/scoring**
One way to win points is to crush the Sno-Bee pushing the ice blocks into them:
* **400 points** for 1 Sno-Bee crushed
* **1600 points** for 2 Sno-Bee crushed
* **3200 points** for 3 Sno-Bee crushed
* **6400 points** for 4 Sno-Bee crushed

Another way is when the player has to push a side wall, this wall (that is water) vibrates and if there’s any adjacent Sno-Bee there, it will stay stunned for some seconds. If the player passes through them when they are stunned, the player will win **100 points**. In the map, there are three diamond blocks that can not be destroyed. If the player aligns these blocks, he/she will win **10000 points**, but, if those diamonds are against any walls, the player will only receive **5000 points**. This alignment will also stun all the Sno-Bees for a short time.

Crushing an ice block that contains a Sno-Bee egg will award 500 points, and 30 points if it is a normal ice block.

Depending on how long the player takes to finish each round:
* If is less than 20 seconds **5000 points**
* **2000 points** if is between 20 and 29 seconds 
* Between 30 and 39 seconds **1000 points**
* If is between 40 and 49 seconds **500 points**
* **10 points between** 50 and 59 seconds
* **No points** for 60 seconds or more 

The game has a total of 16 levels, and after every second round, a cute random animation is shown.

## **Pengo**
The character that the player controls. He’s able to push and break the ice blocks.

![pengo](https://github.com/user-attachments/assets/5535ac6b-1616-4868-a138-f9828a7748f3)
## **Sno-Bees**
The main enemy of the game. They follow an intricate movement pattern depending on their surroundings:
* Their tendency to move towards Pengo will increase the more time elapsed throughout the level.
* Their general movement algorithm is as follows: they will choose a random direction (which will be more likely to be the closest path to Pengo the more time the player spends on the level) and maintain it for a certain amount of time. After this time is over, they will choose a new route. If at any point they collide with a diamond block or with a block that has an egg inside, they will immediately take the opposite direction.

![Captura de pantalla 2025-03-10 215954](https://github.com/user-attachments/assets/0a301fac-b221-4191-bfea-6ce81df51cb1)

If the Sno-Bee finds themself in a hallway, their behavior will be as follows:
* If they’re completely surrounded by blocks, they will be promoted to a Breaker Sno-Bee, a phase where the Sno-Bee grows arms and starts breaking all the blocks in its way. Breaker Sno-Bees will tend to keep breaking the blocks in the direction they broke the previous block, which is why they often destroy entire ice walls.
* If there’s only one available path (like an alley), the Sno-Bee will start counting the positions it moves. In the event that the positions repeat after 2 movements, the Sno-Bee will promote immediately to a Breaker Sno-Bee to free itself.
* If there’re 2 available paths (like a hallway), the Sno-Bee will tend to follow the hallway.
* If there’re 3 available paths, it will choose one at random and discard the direction from which it came from.
* If there’re 4 available paths, it will go towards Pengo 50% of the time.

The AI of Sno-Bees also evolves throughout the stages. In the starting levels, they will favour straight pathways. In contrast, in the later stages, they will tend to go directly towards pengo.

Those Sno-Bees that find themselves in the same row or column as a sliding ice block will have one of the 3 following behaviors:
* If they haven’t finished their route, they will keep following it.
* They can stay completely still.
* They can speed up and try to flee in the opposite direction and escape to the first crossing they find. After this, they return to their base speed.

If 2 minutes have passed and the player is still alive without losing any lives and without completing the round, all Sno-Bees that are still alive become Blobs. Their speed starts to accelerate and they will directly move toward the wall closest to them, breaking all the ice blocks in their way. After reaching the wall, they will move to the closest corner and disappear after reaching it. The round ends when all the Sno-Bees disappear or die.

If the player kills one of the two last Sno-Bees, the last survivor will become a Blob after 12 seconds have passed. But if the player destroys more than one Sno-Bee at the same time, the only one alive is going to become a Blob immediately.

![Captura de pantalla 2025-03-10 220707](https://github.com/user-attachments/assets/b3d170f8-9119-4fce-983b-43ba6f91c42a)

## **Ice Block**
The blocks that form the maze where Pengo is trapped in. They can be pushed by the player and broken by both the player and the Breaker Sno-Bees.

![Captura de pantalla 2025-03-10 221238](https://github.com/user-attachments/assets/c33400a1-601f-4813-bdbd-7a9fc66dd9c0)

## **Diamond Block**
There are 3 of these special blocks in a level, scattered throughout the maze. When the player manages to align them one next to the other, they will award extra points as mentioned previously, stun the Sno-Bees and play a colorful animation.

![Captura de pantalla 2025-03-10 221246](https://github.com/user-attachments/assets/789cd253-df93-4a6b-945b-51fcb2210b01)

## **Sno-Bee egg block**
These shining ice blocks hide unhatched Sno-Bee eggs. These can be crushed by the player to obtain extra points. If they’re not destroyed, new Sno-Bees will emerge from them after one is eliminated.

![Captura de pantalla 2025-03-10 221257](https://github.com/user-attachments/assets/ec9b7e2f-4f73-4a62-b9ff-69a447e4f085)

## **Sno-Bee egg**
Unhatched eggs that will turn into Sno-Bees once one is defeated during a level. There’s a limited number of eggs on each level and 4 of them will hatch at the very start. 

![Captura de pantalla 2025-03-10 221308](https://github.com/user-attachments/assets/6996ace1-6e6f-4bae-93e2-c0bfe917b879)
# **Controls**
In the Pengo arcade machine, there are 8 main input buttons, including:
* 4 directions of a joystick (Used to move Pengo in 4 different directions: forward, backward, right or left)
* 2 red buttons (They are the same button. It is used either to push an ice block, break it in case that it can’t be moved, or to push the water walls and make them vibrate to stun the Sno-Bees)
* 2 yellow buttons (Press one or the other to select the amount of players: singleplayer or 2 players)

Additionally, there is a start button that can be pressed after inserting a coin in the slot beside it, used to start the game.