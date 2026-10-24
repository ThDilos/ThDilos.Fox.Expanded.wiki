# Power Array

ID: ["thorigins:kitsune/thchoice"]\
**Key**: Secondary Skill Key (Default not bounded)

## Core Effects
Press [Secondary Skill Key] to choose which Active Skill to activate\
> Pounce++ (Default 0)\
> Ascension (1)\
> Tail Pouch (2)\
> Spiritual Grace (3)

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

# Ascension

ID: ["thorigins:kitsune/thphasing"]\
**Key**: Primary Skill Key (Default G)

## Core Effects
Press [Primary Skill Key] to toggle into this form, consuming 40 soul every second:
1. Phasing
2. Walk on Air
3. Can climb on air
4. Hold Shift to sink down
5. Cannot melee hit, constant weakness 100
6. Cannot use bow / crossbow / trident
7. Reduce all incoming damage by 50%

## Restrictions
1. If you wear heavy armors (> iron armors), you cannot float.
2. If you wear anything (including Elytra), you cannot phase through blocks

---

# Tail Pouch

ID: ["thorigins:kitsune/thstorage2"]
**Key**: Primary Skill Key (Default G)

## Core Effects
### Tail Storage
Open up a 9-slots inventory that keeps items upon death

### Item Blessing Ritual
When the [Item Enhancement Ritual] is activated, blessing an item will
1. Add 1 Smite level to it (No upper limit)
2. Add 1 Fortune level to it (At most 5)
3. Append "Blessed by [Player]" into lore at the bottom
4. Cost (Item Smite Level + 1) * 8 Experience Levels

When the item is [Totem of Undying], turn it into a [Kitsune Talisman], costing 20 Experience Levels

To change the upper limit of Smite Level, use\
`/scoreboard player set [Player] thorigins.enchant_lvl_upper_limit [Value]`\
E.g. set it to 3, will prevent Smite level to being enhanced to 4

---

# Spiritual Grace

ID: ["thorigins:kitsune/thheal"]\
**Key**: Primary Skill Key (Default G) + Sneak (Default Shift) + Use (Default Right-Click)

## Core Effects
### This Skill uses souls as energy source
Souls will regenerate itself if no skill is used for 5s

### Healing Circle
Press [Primary Skill Key] to toggle On/Off, when activated:
1. You start glowing
2. Every 12 ticks:
>1. Consume souls
>2. Heal all mobs except yourself and undead mobs in 10 blocks radius
>3. Deal 3 magic damage to all undead mobs within 10 blocks

### Vitality Booster
Press [Primary Skill Key] While crouching to:
1. Consume souls
2. Give all mobs except yourself and undead mobs in 5 blocks radius:
>1. Strength 1 30s
>2. Resistance 1 30s
>3. Speed 1 30s
>4. Luck 1 30s
3. Give Wither 1 30s to all undead mobs in 5 blocks radius
4. Deal 12 magic damage to all undead mobs in 5 block radius
5. Bonemeal all blocks in 5 blocks radius (Not available <1.19.4)

### Boop Heal
Aim at a mob and press [Use] with empty hand to:
1. Consume souls
2. Heal the mob 4 health
3. Heal yourself 1 health
4. If the mob is an undead mob:
>Deal 5 damages instead
5. If the mob is tamable and it's not angry:
>33% chance to tame it
6. If the mob is a Zombie villager: 
>Convert it back to Villager instantly

### Causality Alteration
On inventory, pick up a seed and right click another seed to get a sweet berries.\
On the same way, sweet berries + glow ink sack / glow dust = glow berries.

---

# Foxify
Same as Base Fox's [[Foxify](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Active-Skills#foxify)]

---

# Hunt++

ID: ["thorigins:kitsune/thhunt2"]\
**Key**: Sneaking (Default Shift)\
**Cooldown**: None\
**Activation**: Double tap [Sneaking key] and Hold it at the second time

## Core Effects
In comparison with the [Active Skill [Hunt]](https://github.com/ThDilos/Realistic-Fox-Origin/wiki/Active-Skills#Hunt) of the default fox:\
1. Prepare Phase duration is halved
2. The mob detection glowing range is double (50 - 100)
3. Falling >2 blocks or use Pounce will no longer reset prepare stage

Other effects are unchanged
