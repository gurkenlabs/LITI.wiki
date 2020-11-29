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

## Traits / Abilities / Classes
### Traits
There are six traits that each have a base value. Every player class has a static modifier for each trait that determines the absolute value.
#### 👊 Damage (Base Value: 10)
Determines how many hitpoints a successful attack can remove from the enemy
#### 🦌 Stamina (Base Value: 50)
Determines how often a character can dash and block
#### ❤️ Health (Base Value: 50)
Determines how many hitpoints a character has
#### 🏹 Range (Base Value: 10)
Determines the range of a character's melee attack
#### 🦎 Recovery (Base Value: 0.1)
Determines how fast depleted stamina is regained
#### 🐇 Mobility (Base Value: 50)
Determines acceleration and velocity of a character

### Abilities
* Strike | Attack using the class weapon
* Dash   | Leap to the direction currently aimed in. Costs stamina.
* Block  | Block incoming damage while holding. Drains stamina, causes exhaustion when stamina is depleted.

### Warrior
![warrior image](https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/fc4c612f776168589cebdad429f9d71f/WARRIOR%403x.png)
#### Weapon
Axe
#### Traits
* ✔️ Damage
* ✔️ Health
* ❌ Stamina
* ❌ Range 
#### Survival Skill 
Force of Nature | Rips a huge rock from the ground and hurls it into the direction currently aimed in. Afflicts great damage and stuns on impact.

### Shaman
![shaman image](https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/41fc330ae20cd7b7eeb4844ac27a3aa5/SHAMAN%403x.png)
#### Weapon
Staff
#### Traits
* ✔️ Damage
* ❌ Health
* ❌ Stamina
* ✔️ Range 
#### Survival Skill
Lightning | Ram Staff into the ground to conjure lightning, afflict damage and apply burn to all foes in AoE

### Huntress
![huntress image](https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/f7dd3aa0afe8baa5e7cc56858e3359d7/HUNTRESS%403x.png)
#### Weapon
Spear
#### Traits
* ❌ Damage
* ❌ Health
* ✔️ Stamina
* ✔️ Range 
#### Survival Skill
Wildlife whirl | Summon Wildlife that swirls around you and afflicts damage, keeping your foes at a distance

### Gatherer
![gatherer image](https://trello-attachments.s3.amazonaws.com/5fa999ea6ec58e4246172368/5fa9bac7f669370e8ae90132/1a3e6bd4a25a1d3273a4db9c0423597d/GATHERER%403x.png)
#### Weapon
Bone
#### Traits
* ❌ Damage
* ✔️ Health
* ✔️ Stamina
* ❌ Range 
#### Survival Skill
Mushroom frenzy | Throw mushroom projectiles in all directions that apply poison on impact (and can stay on the ground until someone collides?)


