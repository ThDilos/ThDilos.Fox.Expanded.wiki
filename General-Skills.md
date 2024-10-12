# Passive Skills

---

# Agility++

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

# Weak++ (Not for Default Fox)

ID: ["thorigins:thweak2"]

## Core Effects
1. Cannot use shield
2. Use up air twice as fast as normal when under water

---

# Hidden Skills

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
2. Granting the hidden Skills if don't have
3. If the evolution is not unlocked, unlock it automatically
4. Adjust the Foxify's effects