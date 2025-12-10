<img width="200" height="200" alt="level 1" src="https://github.com/user-attachments/assets/8b4b3d34-172f-4d44-95fd-6a5c270ff24c" />

_Icon of World 1, Level 1_
***
Rotaze is a 2D maze-based puzzle and strategy game that requires players to rotate a maze and reverse gravity to roll a ball from the spawnpoint to the goal, marked by a green rectangle usually at the bottom of the maze. This is done either by using **WASD**, **IJKL** or **arrow keys**. Support for mobile devices and consoles is planned in the future, in which players will either tap on edges of the screen to rotate the maze and reverse gravity (on mobile) or use a **D-Pad** or one of the **joysticks** (on console).

In addition to these basic gameplay mechanics, players also have to navigate through certain obstacles placed randomly throughout each maze, including spikes and doors.

>**Contents**
>* [Spikes & Red Walls](https://github.com/semisightStudios/Rotaze/wiki/Gameplay#1-spikes--red-walls)
>* [Keys & Doors](https://github.com/semisightStudios/Rotaze/wiki/Gameplay#2-keys--doors)
>   * [Key Colours](https://github.com/semisightStudios/Rotaze/wiki/Gameplay#21-key-colours)
>* [Reverse Gravity](https://github.com/semisightStudios/Rotaze/wiki/Gameplay#3-reverse-gravity)
>* [Inherited Pages](https://github.com/semisightStudios/Rotaze/wiki/Gameplay#inherited-pages)

# 1. Spikes & Red Walls
![rotazePlayerDeathExample](https://github.com/user-attachments/assets/8f782870-9e05-4eb4-b91c-2512deb98288)

_An example of how Spikes and Red Walls work as of version 0.0.6a_
***
Spikes and Red Walls are the most dangerous obstacles in Rotaze. Upon being touched, the player "dies" and is forced to restart the level again. Previously, when the player died the Ball just disappeared, and until version 0.0.3a no sound would play at all — only after 0.0.3a did it play the death.wav sound effect. However, as of version 0.0.6a, the player now has a "death effect" which utilises Unity's Particle System to make the player explode into 3-10 squares of varying rotation and size.

A small detail was implemented with this death effect where if the player had gravity reversed these particles would fall upwards, whereas if the player had not had gravity reversed the particles would fall down. When these particles collide with Spikes and walls they bounce away in the other direction, and over the course of 1.5 seconds the particles shrink until they become non-existent.

This system and design is heavily based off of how spikes work in the popular platformer game **Geometry Dash** by **RobTop Games**, which **Ripegame** happens to be a fan of as well, likely being what sparked the idea.

# 2. Keys & Doors
<img width="172" height="75" alt="key" src="https://github.com/user-attachments/assets/e1151635-7fb2-4bfe-9818-d533acb744db" />

_The sprite used for Keys in-game. It is given colour when a level begins, so as to save space on the player's hard drive_
***
Doors are the least dangerous obstacles in Rotaze (obviously), and Keys are the only items to exist within Rotaze, and by extension the only things the player can pick up.

When the Ball collides with a Door, the player will not be able to pass through unless they have a Key of the same colour. Upon touching a Key, the Key will move to the player's "inventory". Keys in this state allow the player to unlock corresponding Doors, and appear beside the Ball. As the Ball rolls, the Keys currently equipped will rotate along with it. Once a Door has been unlocked, it is impossible to close it again unless the player dies. The GIF below displays most of what has been said in this paragraph.
***
![rotazePlayerKeyExample](https://github.com/user-attachments/assets/2de0a45e-f7c1-44a9-a3ca-485c9d8f2b60)

_The player using a Gold Key to unlock a Gold Door._
***
The player is able to hold multiple Keys at once. This is usually irrelevant, as Keys are normally locked behind Doors (except for Gold Keys), but in cases where multiple Keys can be obtained without unlocking Doors, this feature can actually reduce the amount of time it takes for one to complete a level.

## 2.1. Key Colours
<img width="732" height="82" alt="Screenshot 2025-11-09 150539" src="https://github.com/user-attachments/assets/f332110c-ebf9-4369-becf-c3d0c99bcbd8" />

_The reference gameObjects used by keyBehaviour.cs to give Keys their colours — in this case, a good, easy list of all the available Keys in Rotaze_
***
In order to save space on the player's hard drive (and also so less work has to be done), Keys use a single white and grey sprite (that of which was made in Microsoft Paint and modeled after [this Wikimedia image](https://commons.wikimedia.org/wiki/File:Standard-lock-key.jpg)) that then gets changed to one of the following colours based on the order the player is supposed to unlock the Doors in:
1. Gold (rgba(255, 215, 0, 255), #FFD700)
2. Silver (rgba(192, 192, 192, 255), #C0C0C0)
3. Sapphire (rgba(13, 83, 186, 255), #0D53BA)
4. Rose Quartz (rgba(217, 134, 185, 255), #D986B9)

# 3. Reverse Gravity
![rotazePlayerRvsGravityExample](https://github.com/user-attachments/assets/55679639-0c58-46da-aeab-508cf226f0e2)

_The player using Reverse Gravity to avoid Spikes and Red Walls_
***
Reverse Gravity is a feature implemented to make Rotaze easier and so all levels would be possible. Gravity is reversed by pressing **W**, **I**, or **Up Arrow**, and is reverted by pressing **S**, **K**, or **Down Arrow**.

If gravity is reversed when the player dies, the particles emitted from the player's death effect are made to fall upwards whereas if gravity was reverted the particles would fall down. Once the player dies, gravity cannot be reversed or reverted and is stuck in whatever state it was already in until the player respawns.

# Inherited Pages
* [World 1](https://github.com/semisightStudios/Rotaze/wiki/Gameplay:World-1)
  * [Level 1](https://github.com/semisightStudios/Rotaze/wiki/Gameplay:World-1:Level-1)
  * [Level 2](https://github.com/semisightStudios/Rotaze/wiki/Gameplay:World-1:Level-2)