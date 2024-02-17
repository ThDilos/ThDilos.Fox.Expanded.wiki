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

---

# ThKarma

ID: ["thorigins:thkarma"]

## Functions:
1. Provide the positive and negative karma meters for the unlocking of Kitsune and Ninetails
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
4. Coorporate the powers from the default fox with the evolution foxes, in case they use similar power with different namespace.