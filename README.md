[Link to Final Project Files (GitHub Repository)](https://github.com/Veronica020501/cct382-milestone-Veronica) - All commits are present in this repository.

# CCT382 Unity Prototype - Technical Documentation
# This project consists of a 3rd person player that can walk, run, jump, and attack. There is also a humanoid enemy that can patrol the area and engage in combat with the player. When the player runs out of health, the game is over.

----------------------------------------------------------------------------------------------------------------------------
# Project Architecture
Assets
|__AngeloMaN87 (Prototype Arean)
|__KevinIglesias (Humanoid Dummy)
|__MonsterMutant7 (Player)
  |__Animations
  |__Base Mesh
  |__Materials
  |__Prefab
  |__Scripts
  |  |__8 Scripts (Attacks (x4), Enemy Controller, Footsteps, Enemy Health UI, Game Manager)
  |__Shaders
  |__Sound
  |__Sprites
  |__Stand
  |__Texture
  |__ScriptableObjects (x4)
  |__Player Movement and Controls Scripts (x2)
  |__Damage Scripts (x2)
  |__Player Health UI Script
  |__Player Health UI Prefab

----------------------------------------------------------------------------------------------------------------------------
# Instructions for running the build

To run the build of this project, download the zip file from the repository linked at the top of the document, extract the content, and then run the executable (.exe) file in the folder.
----------------------------------------------------------------------------------------------------------------------------
# Mechanics
### 1. Player Mechanics
* **Walk**: Hold `W`, `A`, `S`, or `D` and point your cursor in the direction you want to move in.
* **Sprint**: Hold Shift while moving.
* **Jump**: Click the Space Bar to jump (this can be done while walking or sprinting).
* **Multi-Attack Combo**: Click `F` 1-3 times for a chain of up to three attacks.

### 2. Enemy Mechanics
* **Multi-State Machine**: The enemy's behavior will change depending where the player lies within their line-of-sight. (patrol, alert, investigate, chase, and attack). To recognize which state the enemy is in, their animation and sphere on top of its head will change.
* **Damage Taken Feedback**: The enemy will flash red and its health bar will decrease when it is struck.
* **Dissolve on Death**: The enemy will dissolve when it's health reaches 0.



  
