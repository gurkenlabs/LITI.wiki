## Map
  * 4 Spawns (1 in each corner of the screen)
  * Stonehenge in map center
  * Fixed spawn points for objectives
  * Puddles / Holes that instantly kill

## Game Loop
  * Objectives
    * Capture the Chicken
    * Survival of the fittest (last man standing)
    * Smash dinosaur eggs
  * Fights
    * All players spawn in base
    * On low health, players can be finished (Fly outside of the map / towards the fourth wall like Servus Bonus jump)
    * When killed, respawn in base

## Progression
### Evolution Points (EP)
A player starts with 0 EP.
Upon reaching a stage, EP will be reset to 0.
Upon reaching a new stage the player is healed to 100%

Level up by collecting Evolution Points for certain events:
  * Kill Foe
    * Hitting a player x seconds before a fall into a cliff grants a kill
  * Finish Objective

EP are instantly awarded and visibly increase the size of the EP bar.

#### EP intervalls
Every 5 seconds, EP are granted for players that participated in the fight/objective.
If a player was at any time during that interval close to an enemy or an objective and either moved or tagged an objective, the player will be granted **20 EP**. In addition, if a player actively participated in the fight by (1) dealing damage, (2) blocking damage, (3) receiving damage he will be granted an additional **10 EP**.

### Stages
The goal is to reach the third evolution stage as the first player.
Deaths will cause the player to respawn at their base.
Players spawn in S0 in a locked state. After a countdown (5s) the game starts and the players are unlocked.

|  Stage | Required EP | Benefits                     | Respawn Countdown | 
| ------ |:-----------:|:----------------------------:| -----------------:|
|   S0   |       -     |   None                       |        3s         |
|   S1   |    1000     |   unlock <br> Survival Skill |        5s         |
|   S2   |    2000     |   buff traits                |        8s         |
|   S3   |    2000     |   win game                   |        -         |

### Objectives

Periodically an objective will spawn.
Only one objective up at a time.

#### Capture the chicken
Chicken spawns and walks around.
Channel a chicken for 1s to capture it and bring it to the base and gain EP.
The player cannot dash, block, or hit anything. Performing these actions will drop the chicken.
Fixed velocity while the chicken is carried around (not class-specific).

#### Smash dinosaur egg
Channel the egg for 4 seconds to destroy it and gain EP
- Idea: leaving the objective spawns a dinosaur 

## Pre-Game
Fade in. Camera starts zoomed in to the first chicken objective and then zooms out slowly while a countdown appears. Players are unlocked once the countdown has finished.

## Post-Game
Once a player has reached the third evolution stage, the game updates in slow motion, and a half transparent black overlay appears. A text appears in the winner's player color - Player XY wins! Players can still move in slowmotion, but after the text has appeared, everything is locked and the game fades out to the score screen. 
On the score screen, we see all players. Similarly to CS:GO, they get certain Awards/Titles for ingame achievements such as rescuing the most chicken, falling off the map most often, killing the most foes, etc...
Below that, the score board shows all scores tracked during playtime. 

## Statistics
  - Kills 
  - Deaths
  - Damage done
  - Damage blocked
  - Damage received
  - Objectives

## Abilities / Traits /Classes
### Abilities
* Strike | Attack using the class weapon
* Dash   | Leap to the direction currently aimed in. Costs stamina.
* Block  | Block incoming damage while holding. Drains stamina, causes exhaustion when stamina is depleted.

### Traits
There are six traits that each have a base value. Every player class has a static modifier for each trait that determines the absolute value.
* 👊 Damage: Determines how many hitpoints a successful attack can remove from the enemy
* 🦌 Stamina: Determines how often a character can dash and block
* ❤️ Health: Determines how many hitpoints a character has
* 🏹 Range: Determines the range of a character's melee attack
* 🦎 Recovery: Determines how fast depleted stamina is regained
* 🐇 Mobility: Determines acceleration, velocity and dash distance of a character

|               |Weapon| 👊 Damage     | 🦌 Stamina | ❤️ Health | 🏹 Range | 🦎 Recovery | 🐇 Mobility | 🔥<br>Survival Skill | 
| ------------- |:----:|:-------------:|:-----------:|:---------:|:--------:|:------------:|:-----------:|:-----------------:|
| <img src="https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/fc4c612f776168589cebdad429f9d71f/WARRIOR%403x.png" width="64"> <br> Warrior|Stone Axe  |🟢<br>20|🟢<br>100 |🟡<br>100|🟡<br>40|🔴<br>0.75|🔴<br>60|**Force of Nature** <br> Rips a huge rock from the ground and hurls it into the direction currently aimed in. Afflicts great damage and stuns on impact.|
|<img src="https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/41fc330ae20cd7b7eeb4844ac27a3aa5/SHAMAN%403x.png" width="64"> <br> Shaman|Wooden Staff |🟢<br>20|🔴<br>60 |🔴<br>70 |🟢<br>50|🟡<br>0.90|🔴<br>60|**Tempest Dance** <br> Conjure a storm cloud that shoots thunderbolts, afflicting damage periodically in the area.|
|<img src="https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/f7dd3aa0afe8baa5e7cc56858e3359d7/HUNTRESS%403x.png" width="64"> <br> Huntress|Spear    |🔴<br>13|🟢<br>100|🔴<br>70 |🟡<br>40|🟢<br>1.25|🟢<br>90|**Wildlife Whirl** <br> Summon Wildlife that swirls around you and afflicts damage, keeping your foes at a distance|
|<img src="https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/1a3e6bd4a25a1d3273a4db9c0423597d/GATHERER%403x.png" width="64"> <br> Gatherer|Bone Club|🟡<br>15|🟡<br>80|🟢<br>120|🔴<br>30|🟡<br>0.90|🟡<br>80|**Mushroom Frenzy** <br> Throw mushroom projectiles in all directions that apply poison on impact.|


