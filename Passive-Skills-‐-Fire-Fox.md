# Aspect of the fire

ID: ["thorigins:fire_fox/thfire_aspect"]

## Core Effects
1. Invulnerable against fire damage
2. Take 80% less explosion damage
3. Able to creative flight in lava
4. See better under lava
5. Lava will constantly give you regeneration 1 for 10s
6. When on fire, or on magma_block, movement speed + 0.2
7. Hitting mob with empty hand will set them on fire for 3s
8. When melee hit, set the mob that hit you on fire. Duration (1-5s)depends on your current temperature
9. When right clicking blaze rod, consume it and gain temperature 2100 (10% of the maximum)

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

# Internal Heat

ID: ["thorigins:fire_fox/thtemperature"]

## Core Effects
1. Give you positive / negative effects based on your current temperature, applies every tick:
>1. If Temperature <= 3000:
>>1. Slowness 3 for 10s
>>2. Weakness 3 for 10s
>>3. Hunger 3 for 10s
>2. If Temperature <= 4500:
>>1. Slowness 2 for 10s
>>2. Weakness 3 for 10s
>>3. Hunger 2 for 10s
>3. If Temperature <= 6000:
>>1. Slowness 1 for 10s
>>2. Weakness 2 for 10s
>>3. Hunger 1 for 10s
>4. If Temperature <= 7500:
>>1. Slowness 1 for 10s
>>2. Hunger 1 for 10s
>5. If Temperature >= 13500:
>> Speed 1 for 10s
>6. If Temperature >= 15000:
>>1. Speed 1 for 10s
>>2. Strength 2 for 10s
>7. If Temperature >= 16500:
>>1. Speed 1 for 10s
>>2. Strength 3 for 10s
>>3. Saturation for 10s
>>4. Regeneration 1 for 10s
>8. If Temperature >= 18000:
>>1. Speed 1 for 10s
>>2. Strength 3 for 10s
>>3. Saturation for 10s
>>4. Regeneration 2 for 10s
2. Give / take away your temperature in under certain situations
>1. In nether: Every 2 ticks + 2 Temperature
>2. On a magma block: Every 2 ticks + 3 Temperature
>3. On fire: Every 2 ticks + 5 Temperature
>4. In lava: Every 2 ticks + 20 Temperature
>5. Food level >= 10: Every 1 tick + 3 Temperature, but exhaustion speed * 150%
>6. Food level >= 15: Every 1 tick + 2 Temperature, but exhaustion speed * 125%
>7. Wearing armors with Fire Protection:
>>1. Fire Protection Level Sum 4 - 7: Every 1 tick + 1 Temperature
>>2. Fire Protection Level Sum 8 - 12: Every 1 tick + 2 Temperature
>>3. Fire Protection Level Sum 13 - 15: Every 1 tick + 3 Temperature
>>4. Fire Protection Level Sum 16: Every 1 tick + 4 Temperature
>8. In rain: Every 1 tick - 10 Temperature
>9. In snowfall: Every 1 tick - 15 Temperature
>10. Not in nether, ambiently: Every 1 tick - 1 Temperature if food level < 10
>11. In water: Every 1 tick - 50 Temperature
>12. In powder snow: Every 1 tick - 100 Temperature

## Aesthetic Effect
If temperature <= 7500: Shaking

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