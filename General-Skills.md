# Active Skill

---

# Foxify

ID: ["thorigins:fox/thfoxify"]\
**Key**: Sprinting (Default Ctrl) / SaveToolbarActivator (Default C)
**Activation**: Crouch and press [Sprinting key] / Aim at a fox and press [SaveToolbarActivator]

## Core Effects
### Fox Hat
Aim at a fox within 3 blocks, press [SaveToolbarActivator](Default C) to put it on your head, and
1. It will always look at your direction
2. It is invulnerable against fall damage
3. Press [SaveToolbarActivator](Default C) again to release it

### The [Sleepin] Mode
When you are not moving for 1 irl minute, or go to sleep, or press [Sprint](Default Ctrl):
Enter the [Sleepin] Mode:
1. Summon a invulnerable sleeping fox. Fox color depends on your foxtype. Change with /trigger foxtype
2. Become invisible
3. Press [Sprint](Default Ctrl) while crouching to quickly enter the [Sleepin Mode]
4. Press [Sprint](Default Ctrl) to align your fox to face in the same direction as you
5. Press [SaveToolbarActivator](Default C) to toggle the fox visibility in your screen
6. Base exhaustion speed is returned to normal

## Trivia
1. During [Sleepin Mode], your size is changed to the fox. You can sneak into 1-block hole with this feature
2. During [Sleepin Mode], the fox will follow your shake and invisibility from skill Hunt
3. Your first 3 entering of [Sleepin Mode] will activate a tutorial telling you the keybinds

---

# Passive Skills

---

# Agility++ (Not for Default Fox)

ID: ["thorigins:thswift_2"]

## Core Effects
1. While Sprinting, movement speed and jump height increased to 170% and 150%
2. If you sprint with empty hand, you get an additional 10% speed boost
3. Ignore fall damage if your fall distance < 36
4. By crouching when falling, reduce the fall damage by 90% if you fall more or equal to 36 blocks

## Trivia
1. Jump boost I & II will raise the threshold of fall damage ignoring, at 60 blocks at Jumpboost I and 84 blocks at Jumpboost II
2. If jump boost is set to infinity duration, the above feature is gone. Because Origin can only detect duration up to 2147483647
3. If No CD Cheat is enabled, the fall damage will be completely ignored

---


# Fluffy

ID: ["thorigins:fox/thfluffy"]

## Core Effects
1. Received Fire damage increases to 150%
2. Invulnerable to freezing damage (Unless your upper body is in rain)
3. When in rain for 5s / in water for 0.2s trigger soaked effect
4. When in the snowfall for 5s / in powder snow for 0.5s trigger snowed effect

**Soaked Effect**:
Reduce Movement speed by 20% (Avoid by wearing armors with total water_protection level > 4)

**Snowed Effect**:
None, purely aesthetic

## Extra Mechanics
### Evaporation:
When no longer in rain, in water, powder snow and snowfall, remove wetness and snowness counter (used for soaked and snowed effects) by 1 per second\
When light level > 12, on magma block or exposed to the sun, the wetness and snowness counter is remove at 5 per second instead

## Aesthetic Effects
### When Soaked, and not in water/under rain: (Crouch to hide effects)
1. Shaking for around 1s
2. Spawn Splash Particles
3. Play wolf.shake sound
4. Remove Soaked effect

### When snowed, and not in powder snow/under snowfall: (Crouch to hide effects)
1. Shaking for around 1s
2. Spawn Snowflake Particles
3. Play wolf.shake sound
4. Remove Snowed effect

## Trivia
1. This skill is highly aesthetic
2. I don't know how to stop entity from falling into powder snow, which foxes should be able to do. So you can climb them instead
3. The Snow Fall detection is not included in Version 1.18.2

---

# Smol

ID: ["thorigins:fox/thsmol"]

## Core Effects
1. Shrink to 70% of Normal Size
2. Max Health reduces to 8 hearts
3. Mob follow ranges reduces to 80% of normal ranges

---

# Unique Taste

ID: ["thorigins:fox/thfood"]

## Core Effects
1. Glow berries and Sweet berries will now provide 4 extra foodpoints and 16 extra saturations
2. Preys (Raw/cooked) (Chicken + Rabbit + Cod + Salmon + Tropical Fish) will now provide 2 extra foodpoints and 5 extra saturations
3. When consumed the above foods, apply regeneration 1 for 3s. And they are edible even when you are at full hunger
4. Raw chicken and rotten flesh will not give you negative effects
5. When consumed Sweet berries / Glow berries:
>* 75%(Sweet berries) / 70%(Glow berries) chance nothing will happen
>* 20% chance that this berries is not consumed
>* 5%(Sweet berries) / 10%(Glow berries) chance to receive a random effect from this list for 30s or 1s(instant_health):
>>* Strength 1
>>* Absorption 1
>>* Haste 1
>>* Instant Health
>>* Speed 1
>>* Luck 1
>>* Resistance 1
>>* Saturation 1
>>* Regeneration 2
6. All other foods, except for rotten flesh, apple, golden apple, enchanted golden apple and golden carrot will only provide half as much foodpoint and saturation as before

---

# Weak++ (Not for Default Fox)

ID: ["thorigins:thweak2"]

## Core Effects
1. Cannot use shield
2. Use up air twice as fast as normal when under water

---

# Hidden Skills

---

# Fox Sound Pack

ID: ["thorigins:fox/thsound"]

## Functions
### Sound Control System
Manage whether the individual sound in most powers are played. Change with the [Fox(es) Settings]

## Aesthetic Effects
### When Right-clicked with empty hand, while you are crouching, by another player:
1. Play fox.ambient sound
2. Send messages to bother players
3. Trigger the 3s interaction cooldown
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### When Right-clicked with empty hand, while you are crouching, by another player who is also crouching:
1. Play cat.purr sound
2. Trigger the 3s interaction cooldown
3. Halve the timer for triggering the [Sleepin] Mode
4. If the interactor has tag "foxiefear", give them tag "foxietrust"

### When interaction on the above 2 senario, but you are not crouching:
1. Play fox.aggro sound
2. Trigger the 3s interaction cooldown

### Play Fox Sounds:
* Play fox.death when death
* Play fox.sleep when sleep (Available when [Sleepin Mode] is disabled)
* Play fox.hurt when hurt
* Play fox.eat when eat
* Play fox.aggro when eat disliked food ([nerfed food](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#unique-taste))
* Play fox.ambient when wakeing up

### When hit by a stick:
1. Play bonk sound
2. If bonked too much, become a xylophone, reset after 1.5s or looping through the whole score. Remain Crouching to hide fox.hurt sound

---

## Trivia
1. In No CD cheat, the interaction cooldown is gone, should be, idk. cuz:
2. I have no idea whether these interactions even work, I got no one to test with lmao. Plz tell if they actually don't work

---

# ThTrackers

ID: ["thorigins:fox/thtrackers"]

## Functions:
### Fear Recorder:
Provide trackers and counters for **Passive Skill [Timidity](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Passive-Skills#timidity)**
### Haxx!:
Provide supports for the internal no CD cheats. Activate in the [Fox(es) Settings]: /function thorigins:fox_setting\
Upon Enabling, CDs of transformation, different fox evolutions' active skills are repeatly resetted. Along with some features affecting other powers, which can be found in the respective trivia section.
### OP-Level Balancer:
Provide supports for the internal OP Level Adjustor.\
Currently only Kitsune and Ninetails will be affected (V1.8)

Default OP Level is at 4. There are 5 pre-setted OP Level, the higher the level the more damage the active skills will deal. Change the level with /function thorigins:fox_setting

For more precised OP-level balancing, use command /resource set \<Username\> thorigins:thtrackers_op_lvl \<Value\>\
You can change \<Value\> between 0 to 100000. Set it to 0 will completely nullify the damage bonus of the Active Skills. The Pre-setted level are the values*100, i.e the default OP value is at 400

---

# ThTransform

ID: ["thorigins:thtransform"]

## Functions:
1. Provide Transformation for all foxes evolutions.\
> Key: LoadToolbarActivator [Default X]\
> Cooldown: 30s
2. Recording the unlocking of the fox evolutions [1 = Locked / 0 = Unlocked]\
You can mannually change the locking state for a player by using /resource command. Here are the resource locations:
> Lightning Fox: thorigins:thtransform_lock_lightning
> Fire Fox: thorigins:thtransform_lock_fire
> Kitsune: thorigins:thtransform_lock_kitsune
> Ninetails: thorigins:thtransform_lock_ninetails
3. Tracking the values of Temperature and Souls for fire fox and ninetails. So they won't be resetted upon transformation.
4. Granting the thkarma power
5. Determine whether a certain player can transform, by using command
/resource set [Player] thorigins:thtransform_transformable [ 0 = Disabled /1 = Enabled ]

---

# ThKarma

ID: ["thorigins:thkarma"]

## Functions:
1. Provide the positive and negative karma meters for the unlocking of Kitsune and Ninetails (Both at 200%)
2. Change the karma based on the player's in-game doings:
> 1. Every 24000 ticks of surviving -> Karma **Magnitude** + 20%. When under moon, the tick will run at 5 times faster
> 2. Every undead mob killed -> Karma **Magnitude** + 0.5% 
> 3. Every Boss mobs (Ender Dragon / Wither / Warden) killed -> Karma **Magnitude** + 20%
> 4. Every other mob killed -> Karma - 0.5%
> 5. Every Tamed mob (Pets) killed -> Karma - 20%
> 6. Every golden food ate -> Karma + 5%
> 7. Every time the player dies -> Karma reset to 0
3. Provide the locking of further unlocking once either Kitsune or Ninetails has being unlocked. Can be changed by using /resource command:
> Resource Location: thorigins:thkarma_unlockable [ 0 = No unlocking / 1 = unlocking allowed ]

---

# Loadin_*

ID: ["thorigins:*_loadin_*"]

## Functions:
This skill exists uniquely for all foxes. Each serve the same purpose:
1. Set the default origin layer to "Element Fox"
2. Granting the ThTransform Skill
3. For Evolution Foxes, if the evolution is not unlocked, unlock it automatically.
4. Incoorporate the powers from the default fox with the evolution foxes, in case they use similar power with different namespace.