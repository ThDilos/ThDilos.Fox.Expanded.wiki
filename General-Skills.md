**These are skills that appear more than once in the Evolution Foxes, for easy reference.**

# Active Skills

---

## ThTransform

ID: ["thorigins:thtransform"]

### Functions:
1. Provide Transformation for all foxes evolutions.\
> Key: LoadToolbarActivator [Default X]\
> Cooldown: 30s
2. Recording the unlocking of the fox evolutions [1 = Locked / 0 = Unlocked]\
You can mannually change the locking state for a player by using /resource command. Here are the resource locations:
> Lightning Fox: thorigins:thtransform_lock_lightning\
> Fire Fox: thorigins:thtransform_lock_fire\
> Ice Fox: thorigins:thtransform_lock_ice\
> Kitsune: thorigins:thtransform_lock_kitsune\
> Ninetails: thorigins:thtransform_lock_ninetails
3. Tracking the values of Temperature and Souls for fire fox and ninetails. So they won't be resetted upon transformation.
4. Granting the thkarma power if not have
5. Determine whether a certain player can transform, by using command
/resource set [Player] thorigins:thtransform_transformable [ 0 = Disabled /1 = Enabled ]

---

## ThKarma

ID: ["thorigins:thkarma"]

### Functions:
1. Provide the positive and negative karma meters for the unlocking of Kitsune and Ninetails (Both at 200%)
2. Change the karma based on the player's in-game doings:
> 1. Every 24000 ticks of surviving -> Karma **Magnitude** + 20%. When under moon, the tick will run at 5 times faster
> 2. Every undead mob killed -> Karma **Magnitude** + 0.5% 
> 3. Every Boss mobs (Ender Dragon / Wither / Warden) killed -> Karma **Magnitude** + 20%
> 4. Every other mob killed -> Karma - 0.5%
> 5. Every Tamed mob (Pets) killed -> Karma - 10%
> 6. Every golden food ate -> Karma + 5%
> 7. Every mob Tamed -> Karma + 10%
> 8. Every mob Bred -> Karma + 2%
> 9. Every time the player dies -> Karma reset to 0 
3. Provide the locking of further unlocking once either Kitsune or Ninetails has being unlocked. Can be changed by using /resource command:
> Resource Location: thorigins:thkarma_unlockable [ 0 = No unlocking / 1 = unlocking allowed ]
4. By holding a [Special Item] on Mainhand and a [Nether Star] on Offhand, and check **Karmic Alignment** (Sneak + [LoadToolbarActivator] (Default X)), to unlock the Karma path if it's locked
>1. For Kitsune to Ninetails, [Special Item] is [Remain of the Beloved], obtained by killing your own pet
>2. For Ninetails to Kitsune, [Special Item] is [Gratitude of the Redempted], obtainead by curing a zombie villager

---

# Passive Skills

---

## Agility++

ID: ["thorigins:thswift2"]

### Core Effects
An upgrade to the parameters of Basic Fox's [Agility](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#agility)
1. While Sprinting, movement speed and jump height increased to **170%** and **150%**
2. Ignore fall damage if your fall distance < **36**
3. By crouching when falling, reduce the fall damage you took by **60%**

Other effects remain unchanged

---

## Timidity++

ID: ["thorigins:thshy2"]

### Core Effects
From Basic Fox's [Timidity](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#timidity):\
No longer fear Wolf and Polar Bear

Other effects remain unchanged

---

## Weak++

ID: ["thorigins:thweak2"]

### Core Effects
From Basic Fox's [Weak](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#weak):\
Removed Heavy Armor Restrictions

Other effects remain unchanged

---

# Hidden Skills

---

## Loadin_*

ID: ["thorigins:*_loadin_*"]

### Functions:
This skill exists uniquely for all foxes. Each serve the same purpose:
1. Set the default origin layer to "Element Fox"
2. Granting the hidden Skills if don't have
3. If the evolution is not unlocked, unlock it automatically
4. Adjust the Foxify's effects according to each foxes' abilities