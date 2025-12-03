**Authors:** Brennen Gabriel, Jillian Cequeria, Gabriel Lugo-Maldonado, Bryan Baker, Brandon Thomas Last Updated: December 2025  


# User Manual

## Welcome Adventurer!

Thank you for choosing **Rogue-Like Algebra**, the dungeon-crawler where your greatest weapon is your brain. Solve algebra problems, defeat enemies, collect loot, and explore procedurally generated dungeons—one equation at a time. Your journey begins now—grab your gear, trust your brain, and prepare to conquer the dungeon one equation at a time!

This User Manual will guide you through everything you need to know to play the game confidently and successfully.

## Table of Contents 
1. [Getting Started](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#table-of-contents)
2. [Main Menu](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#main-menu)
3. [HUD Overview](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#hud-overview)
4. [Moving Through the Dungeon](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#moving-through-the-dungeon)
5. [Interacting with the World](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#interacting-with-the-world)
6. [Enemy Encounter](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#enemy-encounter)
7. [Battle State](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#battle-state)
8. [Game Over](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#game-over)
9. [Glossary](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/User-Manual#glossary)



## Getting Started
1. If you have haven't downloaded Rouge Like Algebra refer to [How to Install](https://github.com/Gold-Team-ODU/gold-team-odu.github.io/wiki/How-to-Install)
2. Navigate to your Steam library and click on the game icon  
3. Wait for assets to load.
4. Press Play.

## Main Menu
The Main Menu allows you to begin your adventure or adjust your gameplay preferences.

* Play – Begin a new run.
* Options – View Graphics, Audio, Accessibility, and Miscellaneous. 
* Exit – Close the game. 

### Step-by-Step
1. Click the "Play" button.
2. A dungeon will be generated using a random seed.
3. Your character spawns at the dungeon entrance.

# HUD Overview
Your HUD provides real-time information during exploration and battles.

### HUD Elements
- **Player Health Bar** – Displays your current HP.  
- **Inventory Indicator** – Shows available items such as potions or keys.  
- **Location / Hints Panel** – Displays context-sensitive information.  
- **Enemy Detection Alerts** – Warns you when enemies are nearby.  
- **Equation Prompt Zone** – Shows algebra problems during battles.

## Moving Through the Dungeon 

**Movement uses the Character Controller requirements**
Controls
* W / A / S / D — Move 
* Left Analog Stick — Controller movement 
* F key / A button — Interact

**Step-by-Step Movement**
1. Press W to move up.
2. Approach hallways or doorways.
3. Stop walking automatically when reaching a wall — walls cannot be traversed (Tile Map Requirement).

## Interacting With the World

**Interaction uses ONE universal action**

How to Interact:
1. Walk up to an object (chest, door, etc.).
2. Press F (keyboard) or A (gamepad).
3. Follow on-screen instructions. 

## Enemy Encounter
Enemies roam the dungeon and respond to your presence.

**Enemy States**
* Idle – Enemy does not see you.
* Chase – Enemy detects you and pursues.
* Battle – Triggered on collision.
* Defeated – After you solve enough math problems.

**Encounter Steps**
1. Walk near an enemy.
2. When they detect you, they chase.
3. Touching an enemy triggers a Battle State.

## Battle State
When in the Battle State, you must solve a set amount of algebra problems in order to defeat the enemy.

* Answer a question correctly and you will damage the enemy, decreasing it's health.
* Answer a question incorrectly and the enemy will attack and your health will decrease.
* Defeating an enemy provides you with loot.
* Defeating all enemies on a floor allows you to progress to the next floor.
* Losing all of your health points will result in a game over.

## Game Over
You will be returned to the first floor in the game and you must start over.
- You are returned to the **first floor**.  
- All progress toward the current run is lost.  
- You may start a fresh run through a newly generated dungeon.

# Glossary
**Adaptive Learning** – Difficulty adjusts based on player performance.  
**Procedural Generation** – Dungeons generated algorithmically using a seed.  
**Rogue-like** – Replayable design with randomized levels and risk-based progression.  
**Godot** – Game engine powering the project.  
**Rust** – Backend logic and question generation.  
**Turn-Based Combat** – One action per turn per character.  
**Tile Map** – Grid-based level layout.  
**Seed Value** – Numerical input determining dungeon layout randomness.

