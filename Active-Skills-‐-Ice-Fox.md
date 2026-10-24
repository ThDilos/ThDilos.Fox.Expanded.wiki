For below's references

**A quick refresher of how Minecraft Vanilla Freezing works**
```
Minecraft Vanilla has its own variable "TicksFrozen"
It starts from 0, goes up to 140 maximum
When it is at 140, you will start taking Freezing damage
```

## FREEZE Effect Mechanics
`FREEZENESS`: A variable of `0-100`. Starts at 5 initially, and decrease by `3` every `0.25s`.\
When `FREEZENESS` reaches 0, FREEZE Effect is revoked

FREEZE Effects:
1. Constantly Minecraft Vanilla Freeze (Same as being in Powdered Snow) => (`TicksFrozen` starts going up)
2. Entity Movement Speed reduces by `FREEZENESS * (0.0075)` [w.r.t `FREEZENESS` from 0 to 100: Movement speed is reduced to `100% -> 25%`]
3. Entity Damage Dealt reduces by `FREEZENESS * (0.005)` [Damage dealt is reduced to `100% -> 50%`]
4. Entity Damage Taken increases by `FREEZENESS * (0.005)` [Damage received is increased to `100% -> 150%`]
5. If `TicksFrozen` == 140 (Max value), model turns blue-ish and **natural regeneration is disabled**
6. If `FREEZENESS` > 50, model starts shaking

---
# Ice Shard

ID: ["thorigins:ice_fox/thicicyle"]\
**Key**: Primary Skill Key (Default G) + Pick Item Key (Default Middle Mouse)\
**Cooldown**: 3 ticks between shots\
**Ammo**: Maximum 16 Stored

## Core Effects
1. **Press** [Primary Skill Key] to launch an Ice shard that travels forward
2. If the ice shard is summoned while you are holding nothing and pressing [Use key] (Default right click), mount on the ice shard and able to control it's direction
3. **Press** [Pick Item key] (Default middle mouse) to detonate all **YOUR** ice shards

Shard Recharging, every 1.25s:
1. Replenish 1 ice shard.
2. If in rain, or Passive Skill [Aurora] is activated, replenish 1 ice shards.

### Ice Shard
1. Last for 5s at most
2. Travels forward 0.25s after spawned at 0.8 blocks / tick speed (or 0.3 if in water)
3. Check if there is entity 0.5 ahead of it, if yes:
>Detonate, and deal 5 `trident` damage

Detonation, on surrounding 3 blocks:
1. Deal 3 freeze and explosion damage to entities except for the Ice Shard Owner
2. Extinguish fire on both blocks and entities
3. Knockback entities
4. Apply `Slowness 3` for 5 seconds to entities except for the Ice Shard Owner
5. Apply FREEZE / Increase FREEZEness by 25% except for the Ice Shard Owner
6. If `destroy terrain` is ON, change water source to ice

## Trivia
1. The knockback effect of each ice shard explosion can stack together and launch mobs very high / far away
2. Ice shards are actually fox kits holding a custom-modeled ice block on their mouth, this can be found out on 1.20.1 Forge when the Ice Shard is about to explode
3. If Active Skill [Blizzard] is activated, the ice shard will exhaust 2 points if there is no Ice shard left

---

# Blizzard

ID: ["thorigins:ice_fox/thblizzard"]\
**Key**: Secondary Skill Key (Default Z)\

## Core Effects
### Stage 1: Snowflake (Float)
Hold [Secondary Skill Key] to charge up a bar and start floating up.\
When fully charged (3s), enter Snowflake Mode.

Under this mode:
1. Constantly floating, use [WSAD] to float towards directions
2. Hold [Jump] to float up, [Sneak] to sink down
3. Press [Sneak] + [Secondary Skill Key] to Exit this mode
4. Continue holding [Secondary Skill Key] to enter Stage 2

### Stage 2: Blizzard
Hold [Secondary Skill Key] while in Stage 1 will charge up a 2nd bar\
When fully charged (1.5s), release [Blizzard]\
Release [Secondary Skill Key] will reduce the bar and eventually exit the mode

Effects of Blizzard, every 0.2 second:
1. Exhaust you for 0.5 point
2. Put out all fire in 7.5 blocks
3. To all entities you **can see** in 15 blocks:
>1. Apply FREEZE / Increase FREEZEness by 25%
>2. Apply `Darkness 1` for 10s
>3. Slightly push back

Effects in Both Stages:
1. Self glow to players 30 blocks near you
2. Highlight mobs in 15 blocks range to you, they are the targets that will be affected by Blizzard

## Trivia
1. The speed of floating is increased to 300% if Passive Skill [Aurora] is activated
2. Besides [Sneak] + [Secondary Skill Key], stage 1 can also be exited by sneaking against the ground (In case ppl don't know how to)

---
# Ice Shield

ID: ["thorigins:ice_fox/thshield"]\
**Key**: Save Hotbar Activator Key (Default not bounded)\

## Core Effects
### Grant Shields
Each ice shield layer cost 3 Ice shard storage
1. Hold [Save Hotbar Activator] to grant a layer of Ice Shield to yourself
2. Hold [Use] against another mob to grant a layer of Ice Shield to them

### Ice Shield Effect
Ice Shield can be maximum 5 layers
1. Immune to `Cactus` and `Freeze` Damage
2. Consume 1 Ice Shield Layer to reduce damage taken by `Shield Layer * 20%` [100% -> 80% -> 60% -> 40% -> 20%]
3. Upon layer consumed, extinguish fire on the mob

### Shield Burst
**Stage 1**: Sense Shield Bearers
> Double press and hold [Sneak] to enter a sensing mode, which highlights entities in 50 blocks that have Ice Shields

**Stage 2**: Detonation
> Press [Pick Item] to detonate all shields highlighted

### Shield Burst Detonation Effect
Depends on the layers of Ice Shield left on the entities:
1. Deal `3-10` `Freeze` and `Explosion` damage to mobs in `5-7` blocks range
2. Apply `FREEZE` / 100 `FREEZENESS` to affected mobs
3. Knock back affected mobs (Push back Force proportional to layers)
4. Apply `Slowness 3` to affected mobs for `5-12.5s`


## Trivia
1. Unexpectedly, players with Ice Shield is immune to damage from Ice Shard, this can be used to launch them without dealing damage
2. There is a design flaw with Shield Burst effect about `FREEZENESS` applied and slowness duration, bcs I made careless mistakes :3 I just found it out while writing this wiki lmao

---

# Foxify
Same as Base Fox's [[Foxify](https://github.com/ThDilos/ThDilos.Fox.Origin/wiki/Active-Skills#foxify)]
