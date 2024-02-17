# Firearms

ID: ["thorigins:fire_fox/thcannon"]\
**Key**: Primary Skill Key (Default G) + Secondary Skill Key (Default not bounded)
**Cooldown**: 
> Switching: none 
> Warming up: 1s
**Activation**: Press [Secondary Skill Key] to switch among the fire magics. Hold [Primary Skill Key] to warm up and launch

## Core Effects
Press [Secondary Skill Key] to switch among the fire magics:
> Default Not Selected (0)
> Firecharges (Small) (1)
> Fireballs (Explosive) (2)
> Heat Laser (3)
> Big Laser (4)
### Firecharges:
1. Shoot out fire charges, with spread constant 20, interval 1
2. If sneaking, spread constant reduces to 5
3. Every firing will reduce temperature by 2 (Out of 21000)

### Fireballs:
1. Shoot out fire balls, with speed 0.5, explosionPower 2, interval 5 ticks
2. Every firing will reduce temperature by 10

### Heat Laser
1. Constantly shoot out a beam, distance 30 blocks
2. If laser land on a block:
> Create an explosion, with power 0.25, creating fire
3. If laser pass through a mob:
> 1. Deal 5 damage (Type: on_fire) to the mob
> 2. Set the mob on fire for 1s
4. Every interval will reduce temperature by 1

### Big Laser
1. After warming up, charging up a 5s timer
2. When charged up, will pop up an action bar to tell you to shoot, with [Secondary Skill Key]
3. When fired, shoot out a beam, distance 150 blocks, pass through entities:
>1. Create explosion, with power 15, creating fire
>2. Deal 80 damage (Type: fireworks) to all mobs in 15 blocks range
>3. Creating a '+' sign fire on the explosion area
4. Every firing will reduce temperature by 1000

## Trivia
No CD cheat will instantly charge up the big laser

---

# Rocket Fox

ID: ["thorigins:fire_fox/ththrust"]
**Key**: Jump (Default Space)

## Core Effects
### Allow the player to fly as if equipping an elytra, press shift to cancel flight

### When flying, press space to 
1. Thrust forward
2. Reduce temperature by 50
3. Trigger a 1s Cooldown before next thrust

### If the player received >4 damages from falling / flyintowall when in flight state:
1. The damages reduce by 99%
2. Create an explosion, with power 5, creating fire at the player's location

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