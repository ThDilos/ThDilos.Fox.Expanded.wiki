# Aspect of the fire

ID: ["thorigins:fire_fox/thfire_aspect"]

## Core Effects
1. Invulnerable against fire damage
2. Take 70% less explosion damage
3. Able to creative flight in lava
4. Movement Speed in Lava is increased to 200%
5. See better under lava
6. Lava will constantly give you regeneration 1 for 10s
7. When on fire, or on magma_block, movement speed increase by 0.05%
8. Hitting mob with empty hand will set them on fire for 3s
9. When melee hit, set the mob that hit you on fire. Duration (2-5s)depends on your current temperature
10. When right clicking blaze rod, consume it and gain temperature (10% of the maximum)

---

# Agility++

See [[Agility++](https://github.com/ThDilos/ThDilos.Fox.Expanded/wiki/General-Skills#agility)]

---

# Internal Heat

ID: ["thorigins:fire_fox/thtemperature"]

## Core Effects
1. Give you positive / negative effects based on your current temperature, applies every **2** ticks:
>1. If Temperature <= 1000:
>>1. Slowness 2 for 10s
>>2. Weakness 2 for 10s
>>3. Hunger 2 for 10s
>2. If Temperature <= 2000:
>>1. Weakness 2 for 10s
>>1. Hunger 2 for 10s
>3. If Temperature <= 3000:
>>1. Weakness 2 for 10s
>4. If Temperature >= 7000:
>>1. Resistance 1 for 10s
>5. If Temperature >= 8000:
>>1. Resistance 1 for 10s
>>2. Regeneration 1 for 10s
>6. If Temperature >= 9000:
>>1. Resistance 1 for 10s
>>2. Strength 1 for 10s
>>3. Regeneration 1 for 10s

2. Give / take away your temperature in under certain situations, applies every **2** ticks:
Rising:
>1. In nether: + 3 Temperature
>2. On a magma block: + 6 Temperature
>3. On fire: + 10 Temperature
>4. In lava: + 20 Temperature
>5. Food level >= 10, temperature < 50%: + 12 Temperature, but exhaustion speed * 150%
>6. Food level >= 15, temperature < 100%: + 8 Temperature, but exhaustion speed * 125%
>7. Block Brightness >= 12: + 2 Temperature
>8. Wearing armors with Fire Protection:
>>1. Fire Protection Level Sum 4 - 7: + 1 Temperature
>>2. Fire Protection Level Sum 8 - 12: + 2 Temperature
>>3. Fire Protection Level Sum 13 - 15: + 3 Temperature
>>4. Fire Protection Level Sum 16: + 4 Temperature
>9. When Temperature <= 1000, another mob is within 1 block: + 15 Temperature (snuggies :3)

Falling:
>1. In rain: - 30 Temperature
>2. In snowfall: - 50 Temperature
>3. Not in nether, if food level < 10: - 2 Temperature
>4. In water: - 80 Temperature
>5. In powder snow: - 150 Temperature

## Aesthetic Effect
If temperature <= 1000: Shaking
If temperature <= 500: Your skin turns Blue-ish and start **FREEZING**

---

# Foxiality

Same as Base Fox's [[Foxiality](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#foxiality)]

---

# Fluffy*

ID: ["thorigins:fire_fox/thfluffy2"]

## Core Effects:
### From Base Fox's [[Fluffy](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#fluffy)]:
Freeze Immunity condition changed, only immune to freezing damage when either:
>1. Temperature is > 100 (1%)
>2. Your fur is not drenched / snowed

Other effects remain unchanged

### In addition:
1. You take **4x** freezing damage
2. If your fur is drenched / snowed, every 5 seconds:
>1. Temperature - 500 / - 1000
>2. Wetness / Snowness - 50
3. If your fur is dry, every 5 seconds:
> Temperature + 250

---

# Smol

Same as Base Fox's [[Smol](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#smol)]

---

# Unique Taste

Same as Base Fox's [[Unique Taste](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#unique-taste)]

---

# Fast-Paced

Same as Base Fox's [[Fast-Paced](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#fast-paced)]

---

# Timidity

ID: ["thorigins:fox/thshy"]

Same as Base Fox's [[Timidity](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Passive-Skills#timidity)]

---

# Weak++

See [[Weak++](https://github.com/ThDilos/ThDilos.Fox.Expanded/wiki/General-Skills#weak)]