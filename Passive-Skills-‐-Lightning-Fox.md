# Lightning Combat

ID: ["thorigins:lightning_fox/thlightning_combat"]

## Core Effects
1. If you are empty-handded, or holding iron-made items, your melee attack has:
>* 1% Chance to summon a lightning_bolt at the hit entity
>* 99% Chance to deal 3 damage (Type: foxie_zap) to the entity after 5 ticks
2. If you are wearing nothing, or iron armors, or mixes. AND hit by attacker who is NOT holding nothing, iron-made items:
>* 19% Chance to deal 2 damage (Type: foxie_zap) to the attacker
>* 20% Chance to apply slowness 1 for 5s to the attacker
>* 1% Chance to drop whatever the attacker is currently holding
>* 60% Chance nothing will happen
3. If you are wearing at least 1 piece of iron armor, and the rest is empty. AND hit by attacker who is holding nothing, iron-made items:
>* 39% Chance to deal 3 damage (Type: foxie_zap) to the attacker
>* 39% Chance to apply slowness 1 for 5s to the attacker
>* 2% Chance to drop whatever the attacker is currently holding
>* 20% Chance nothing will happen
4. If you are wearing nothing, AND the attacker is hitting you with empty hand:
>* Deal 4 damage (Type: foxie_zap) to the attacker
>* Apply slowness 1 for 5s to the attacker
5. Whenever you are sneaking:
>1. Reduce all projectile damage received by 50%
>2. Reduce all melee damage received by 30%

## Trivia
This Skill is a giant mass and I'm ashamed for creating this abomination

---

# Agility++

ID: ["thorigins:thswift_2"]

## Core Effects
1. While Sprinting, movement speed and jump height increased to 170% and 150%
2. Ignore fall damage if your fall distance < 24
3. By crouching when falling, reduce the fall damage by 90% if you fall more or equal to 36 blocks

## Trivia
1. Jump boost I & II will raise the threshold of fall damage ignoring, at 60 blocks at Jumpboost I and 84 blocks at Jumpboost II
2. If jump boost is set to infinity duration, the above feature is gone. Because Origin can only detect duration up to 2147483647
3. If No CD Cheat is enabled, the fall damage will be completely ignored

---

# Enhanced Bioelectricity

ID: ["thorigins:lightning_fox/thlightning_traits"]

## Core Effects
1. Immune to Lightning_bolt and Foxie_zap damages
2. Base Exhaustion raises to 250% if foodlevel >= 6
3. Attack Speed raises to 135%
4. Mining Speed raises to 135%
5. Movement Speed increases by 10%

---

# Foxiality

ID: ["thorigins:fox/thfoxiality"]

## Core Effects
1. Permanent Night Vision with strength 0.5
2. Damage against natural preys (Chickens + Rabbits + All Fishes + Turtles) increased to 400%
3. Ignore Berry Bushes (Damage and Slowness)
4. Press Jump to climb up powder snow
5. Anger Wolves in 18 block radius
6. Anger Polar bears in 16 blocks radius
7. Foxes in 16 block radius will trust you
8. Right-click a fox with empty hand to drop the item it is holding
9. Receive a random item when waking up. (Items and their Chances is equal to the items foxes hold when spawn naturally)
10. Unable to fall asleep when:
>1. Not under shade (exposed to sky)
>2. There are fear factors nearby (From Passive Skill Timidity)
>3. When during Hunt Phase (From Active Skill Hunt)
11. Your damage against Merling and Avian origins increased to 115% (Manually give something tag "foxie_prey" will add that entity to this group)
12. Damage you receive from Blazeborn origins increased to 115% (Manually give something tag "foxie_predator" will add that entity to this group)
13. When empty hand, break shovel-specialised blocks at 1000% speed (with claws >:3)

## Trivia
1. The "Right-click to get fox item" is not available to Version 1.18.2
2. Wolves and polar bears will not be angry at you if you are in creative mode. But you'll still be affected by Fear effect
3. Foxes will only trust the first fox origin player they've met. Potentially allowing the bred fox to still trust their owner?

---

# Timidity

ID: ["thorigins:fox/thshy"]

## Core Effects
When meeting certain conditions, apply "Fear" effect **Every Tick**

**Fear Effect**:
1. Shaking for 8s (Aesthetic)
2. Speed 1 for 5s
3. Weakness 1 for 5s

**Fear conditions**
* 16 blocks near a Polar bear
* 18 blocks near a Wolf
* 16 blocks near a Villager
* 30 blocks near a Warden
* 50 blocks near a Wither
* 150 blocks near an Ender Dragon
* Spawn of Lightning
* Current Health is less than 3 hearts
* In the Nether / In the End
* 18 blocks near an entity with tag "foxiefear" but without tag "foxietrust"

## Extra Mechanics
### Fear Conquerer
Conquer most fears in various ways:
>* Villager: Gain advancement Hero of The Village
>* Warden: Kill 3 Wardens
>* Wither: Kill 1 Wither
>* Ender Dragon: Kill 1 Ender Dragon
>* Lightning: Being struck by lightning 16 times
>* Low Health: Die 8 times
>* In the Nether: Stay in the Nether for 10 irl minutes. (Or equipping elytra / Have fire_resistance / Equipping Armors with Fire_protection level sum >=4)
>* In the End: Stay in the End for 10 irl minutes. (Or equipping elytra)

## Aesthetic Effects
### When Current Health is less than 3 hearts
Spawn dust_color_transition particle (Red colored), Crouch to hide it.

---

# Weak++

ID: ["thorigins:thweak2"]

## Core Effects
1. Cannot use shield
2. Use up air twice as fast as normal when under water