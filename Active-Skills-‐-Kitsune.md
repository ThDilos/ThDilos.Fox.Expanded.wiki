# Power Array

ID: ["thorigins:kitsune/thchoice"]\
**Key**: Secondary Skill Key (Default not bounded)

## Core Effects
Press [Secondary Skill Key] to choose which Active Skill to activate\
> Pounce++ (Default 0)\
> Yūrei Form (1)\
> Tail Pouch (2)\
> Life Manipulation (3)

---

# Pounce++

ID: ["thorigins:kitsune/thdash2"]\
**Key**: Primary Skill Key (Default G)

## Core Effects
In comparison with the [Active Skill [Pounce]](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#pounce) of the default fox:
1. Pounce Further (From Basis pounce strength +0.5)
2. No more pounce limit (Able to pounce whenever CD is over)
3. Food consumption reduces to 20% of the originals
4. Entity reach added (From 1.15 to 1.30)

Other effects are unchanged

## Trivia
Kitsune's Pounce++ / Hunt++ is more focused on mobility and information gathering, while Ninetails' are just full-on combat-specialised

---

# Yūrei Form

ID: ["thorigins:kitsune/thphasing"]\
**Key**: Primary Skill Key (Default G)

## Core Effects
Press [Primary Skill Key] to toggle into this form, with a time limit of 30s:
1. Phasing
2. Walk on Air
3. Can climb on air
4. Press Shift to sink down
5. Cannot melee hit, constant weakness 100
6. Cannot use bow / crossbow / trident
7. Reduce all incoming damage by 50%

---

# Tail Pouch

ID: ["thorigins:kitsune/thstorage2"]
**Key**: Primary Skill Key (Default G)

## Core Effects
Open up a 9-slots inventory that keeps items upon death

---

# Life Manipulation

ID: ["thorigins:kitsune/thheal"]\
**Key**: Primary Skill Key (Default G) + Sneak (Default Shift) + Use (Default Right-Click)

## Core Effects
### A Standalone Energy System for this Skill
Energy will regenerate itself if no skill is used for 5s

### Healing Circle
Press [Primary Skill Key] to toggle On/Off, when activated:
1. You start glowing
2. Every 0.5s:
>1. Consume 1% energy
>2. Give all mobs except yourself in 10 blocks radius Regeneration 1

Press [Primary Skill Key] While crouching to:
1. Consume 10% energy
2. Give all mobs except yourself in 10 blocks radius:
>1. Strength 1 30s
>2. Resistance 1 30s
>3. Speed 1 30s
>4. Luck 1 30s

Aim at a mob and press [Use] to:
1. Consume 5% energy
2. Heal the mob 2 hearts
3. Heal yourself 1 heart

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

# Hunt++

ID: ["thorigins:kitsune/thhunt2"]\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

## Core Effects
In comparison with the [Active Skill [Hunt]](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#Hunt) of the default fox:\
The mob detection glowing range is double (50 - 100)

Other effects are unchanged
