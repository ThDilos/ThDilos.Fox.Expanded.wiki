# Power Array

ID: ["thorigins:ninetails/thchoice"]\
**Key**: Secondary Skill Key (Default not bounded)

## Core Effects
Press [Secondary Skill Key] to choose which Active Skill to activate
> Pounce++ (Default 0)\
> Wraith Form (1)\
> Tail Pouch (2)\
> Soul Dominion (3)

---

# Pounce++

ID: ["thorigins:ninetails/thdash3"]\
**Key**: Primary Skill Key (Default G)

## Core Effects
In comparison with the [Active Skill [Pounce]](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#pounce) of the default fox:
1. Entity reach added (From 1.15 to 1.30)
2. Food consumption reduces to 20% of the originals
3. Cooldown reduced (1.5s -> 1.0s)
4. Pounce damage bonus increased (Base 0.25 -> 0.3)
5. Magnetoreception-Enhanced Pounce Damage Bonus Increased (Base 0.15625 -> 0.1875)
6. Killing Streak effect will reset main pounce instead of second pounce

Other effects are unchanged

---

# Abyssion

ID: ["thorigins:ninetails/thphasing"]\
**Key**: Primary Skill Key (Default G)

## Core Effects
Press [Primary Skill Key] to toggle into this form:
1. Phasing
2. Walk on Air
3. Can climb on air
4. Press Shift to sink down
5. Cannot melee hit, constant weakness 100
6. Cannot use bow / crossbow / trident
7. Reduce all incoming damage by 25%
8. Drain 10 Soul every second

## Restrictions
1. If you wear heavy armors (> iron armors), you cannot float.
2. If you wear anything (including Elytra), you cannot phase through blocks

## Trivia
In this form, you are faster than Kitsune's [Ascension]

---

# Tail Pouch

ID: ["thorigins:ninetails/thstorage2"]
**Key**: Primary Skill Key (Default G)

## Core Effects
### Tails Storage
Open up a 9-slots inventory that keeps items upon death

### Item Cursing Ritual

When the [Item Enhancement Ritual] is activated, blessing an item will
1. Add 1 Sharpness level to it (No upper limit)
2. Add 1 Looting level to it (At most 5)
3. Append "Cursed by [Player]" into lore at the bottom
4. Cost (Item Sharpness Level + 1) * 8 Experience Level
When the item is [Totem of Undying], turn it into a [Ninetails Talisman], costing 20 experience levels


To change the upper limit of Sharpness Level, use\
`/scoreboard player set [Player] thorigins.enchant_lvl_upper_limit [Value]`\
E.g. set it to 3, will prevent Sharpness level to being enhanced to 4

---

# Soul Dominion

ID: ["thorigins:ninetails/thsoul_power"]\
**Key**: Primary Skill Key (Default G) + Sneak (Default Shift) + Use (Default Right-Click)

## Core Effect

### Soul Beam
Press [Primary Skill Key] to shoot a beam, distance 15 blocks:
1. Drain 200 soul (Out of Maximum of 1000)
2. If hit a mob:
>1. Deal 4 damage (Type: Magic)
>2. Enter [Hunt] Mode immediately
>3. Apply [Curse] to the mob:

[Curse] Effect:
1. Apply Unluck 3 and Wither 1 for 10s
2. If hit by a Ninetails Origin player:
>1. The damage is increased by 25%
>2. Gain Slowness 1 & Weakness 1 for 3s
>3. The Ninetails Origin player gain 25 soul

### Soul Enhancement
Press [Primary Skill Key] while crouching to:
1. Drains 750 soul
2. Apply effects to yourself:
>1. Strength 1 for 30s
>2. Speed 1 for 30s
>3. Resistance 1 for 30s
>4. Haste 1 for 30s
>5. Luck 1 for 30s
3. Mobs in 30 blocks get 30s Darkness and FEAR effects for 10s

### Soul Stealing
Aim at a mob within 2 blocks and press [Use] with empty hand, while crouching and not moving to:
1. Gain 300 souls
2. Deal 4 damage (Type: Magic) to the mob
3. Apply Effect: Wither 1,Blindness 1, Nausea 1 for 30s

### Soul Fracking
Hold Empty Bottles, hold [Use]:
1. Convert the empty bottle into experience bottle
2. Consume 100 souls

### All of these 3 active skills share the same CD of 5s

## Extra Mechanics
### Soul Collector
1. Every mob killed will grant you 500 souls
2. When it is not raining, and you are exposed to sky, naturally regenerate 1 soul every 20 ticks

---

# Foxify
Same as Base Fox's [[Foxify](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Active-Skills#foxify)]

---

# Hunt++

ID: ["thorigins:ninetails/thhunt3"]\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

## Core Effects
In comparison with the [Active Skill [Hunt]](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#Hunt) of the default fox:
1. Hunt Duration Doubled (5s -> 10s)
2. The Effect of Extra Strike is buffed:
>1. Apply an additional effect of Darkness for 2.5s
>2. Damage dealt increased (3 -> 4)
>3. Hunt phase prolong increased (1.5s -> 2.5s)
>4. Saturation and Foodpoint gained increased (2 -> 2.5/2)
>5. Heal you 0.5 heart
3. Damage bonus of daytime is removed, instead, it is always midnight bonus
4. Damage bonus of midnight is doubled (Base: 0.125 -> 0.13)
5. During Hunt, all incoming damage reduces by 15%
6. Sense Effect will continue until hunt is over

Other effects are unchanged