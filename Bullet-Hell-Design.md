# Welcome to the Bullet_Hell wiki!
***
Slay waves of demons in this epic infinite vertical scroller game that combines certain components of bullet hell games in terms of its chaotic nature and bullet patterns.

# Game Design Document
***

## Mantra
A vertical scrolling shooter game that uses bullet hell concepts with a *hell* based setting. 

## Genre
- Vertical scrolling shooter
- Action
- Bullet Hell
- Arcade

## Theme
- Hell 
- Metal

## Player Experience
- Frantic
- Quick Thinking

## Mechanics Summary
The user has the ability to **shoot down waves of enemies** while trying to **dodge** the incoming projectiles shot by the enemies as well as the enemies themselves. 

## Features
1. Player
   - Movement
   - Shooting
   - Collision 
   - Health 
   - Death

2. Enemy
   - Movement
   - Shooting
   - Collision
   - Health 
   - Death 
   - 5 Enemy Minions 
   - 2 Enemy Bosses
   - New Bullet Hell Pattern for Bosses
   - Enemy Specific Projectiles

3. Environment
   - Scrolling Background

4. Projectiles
   - Animation (Done using keyframe animation in unity)
   - Collision
   - Damage Infliction

5. Waves
   - Specific wave patterns
   - Randomized Spawn time using Enemy Spawner
   - Different movement speeds of Enemy which are wave dependant. 
   - Randomized Enemy count within each wave.
   - Path configuration

6. UI
   - Score
   - Health
   - Music level Control (*100%, 75%, 50%, 25%*)
   - Pause Menu

7. Music
   - Persistent music throughout the scenes.

## Assets Used
1. Background Images
   - One image used as a scrolling background

2. Sprites
   - Player
   - 5 enemy Minions
   - 2 Enemy Bosses
   - 7 Projectiles ( 1 for the player, 1 for both bosses, 5 for the minions)
   - Burning Speaker (For Audio Control) 

3. Audio
   - Background music
   - Button SFX
   - Player Shoot
   - Enemy Death Sound
   - Player Death Sound

4. Particle Effects
   - Explosion for the player and enemy death.

5. Animations
   - All projectiles are animated to having a bobbing effect when instantiated. 

## Game Windows
   - Main Menu
   - Level 
   - Game Over Screen
   - Pause Menu
 