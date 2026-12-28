# Moia: build guide

Moia is not built yet (`TfaRoom.Moia`, `built = false`). This is what five real kills show
(outside.wiki recordings; party sizes 2, 3 and 4).

**Confidence:** *Solid* = the same in every kill. *Seen* = only a few times. *Guess* = my reading,
not proven. *Unknown* = the recordings don't show it.

Ticks count from `Challenge started: Moia.` Tiles are real-map tiles, like `TfaRoom.kt` uses.

## 1. Room

| Thing | Value |
|---|---|
| Door | Nexus section 2, **west** |
| Arrival | 4080,5663 (players spread a tile or two) |
| Spectator corner | 4033,5633 |
| Fighting square | 9x9, x 4059-4067, z 5659-5667, centre 4063,5663 (fenced) |
| Alliance Navigator | 4067,5663 |

The room's scenery (fence, graves, bones, pillars, `tfa_teleporter_moia`) is already in the map.
The fight starts after players walk in; the exact trigger tile is *Unknown* (*Guess*: stepping
past x = 4076).

## 2. Names and ids

| Kind | Name |
|---|---|
| Boss | `npc.tfa_moia` (16667), size 3, op Attack |
| Minion | `npc.tfa_moia_minion` (16670, "Undead binder"), size 1 |
| Boss anims | `moia_idle01` 14783, `moia_death01` 14784, `moia_projectile_attack01` 14785, `moia_dagger_attack01` 14786 (spell), `moia_chant01` 14787, `moia_teleport01` 14788 |
| Minion anims | `moia_minion_idle` 14789, `_walk` 14790, `_attack` 14791, `_death` 14792 |
| Projectiles | `moia_dagger` 4214, `moia_dagger_magic` 4213, `moia_infect_attack_projanim` 4218 |
| Effects | `moia_dagger_magic_impact` 4216, `moia_infect_spotanim` 4217, `moia_teleport_spotanim` 4219, `_in_` 4220, `_death_` 4221, `moia_minion_empower_in_spotanim_01` 4224, `moia_minion_empower_spotanim_01` 4223, minion spawn `vfx_mahjarrat_human_teleport_shadow_quick` 2421 |
| Music | `music_tfa_boss_moia` |

## 3. Health (*Solid* for 2 to 4 players)

| Players | Moia | Minion (about) |
|---|---|---|
| 2 | 1900 | 95 |
| 3 | 2760 | 135 |
| 4 | 3550 | 170 |

Moia's health is Ezekiel's x 0.633 at all three sizes. *Guess* for bigger parties using your
Ezekiel table: 5 = 4350, 6 = 5150, 7 = 5950, 8 = 6750. Solo is *Unknown*.

## 4. Fight start (*Solid*)

| Tick | What happens |
|---|---|
| 0 | `Challenge started: Moia.` |
| 3 | Moia appears, south-west tile 4055,5662 (west of the square), with effect 4220 |
| 6 | 8 minions spawn, each with effect 2421 |
| 8 | First attack |

First 8 minion tiles: 4059,5667 · 4067,5667 · 4063,5665 · 4063,5663 · 4063,5661 · 4067,5663 ·
4059,5659 · 4067,5659.

## 5. Phase 1: throwing daggers from outside (*Solid*)

- One attack every **5 ticks**, anim 14785, one projectile at **each player**.
- Work in **blocks**: 3 or 4 attacks (the first block is 4), then the 5th-ish slot is a
  **teleport** or the **spell**. The block length (20 or 25 ticks) looks random.
- Block endings repeat: **teleport, teleport, spell**, teleport, teleport, spell...
- She alternates between two tiles only: **4055,5662** (west) and **4062,5669** (north).
- Teleport: anim 14788 + effect 4219 on tick T; she is at the new tile on T+1, with 4220, and
  **attacks immediately with a magic orb**.
- Every other attack is a dagger. The attack after a spell is a normal dagger, not an orb.

```text
d d d d  TP  M d d d (d)  TP  M d d d (d)  SPELL  d d d (d)  TP ...
d = dagger, M = magic orb, TP = teleport
```

### Dagger (ranged)
- `moia_dagger` 4214: start delay 10, end 30 cycles, height 340 -> 95, curve 135.
- Hits **1 tick** later.
- **Protect from Missiles blocks all of it** (173 of 173 hits were 0).
- Unprayed max hit: *Unknown*.

### Magic orb
- `moia_dagger_magic` 4213: start delay 15, lasts 165 or 195 cycles by distance.
- Lands **6 or 7 ticks** after the throw, so daggers keep coming while it flies.
- **Protect from Magic on the landing tick blocks it.** Players flicked to Magic for one tick
  and back. Effect 4216 on the player.
- Max seen unblocked: **35** (one hit).
- Your code must check the prayer when it **lands**, not when it is thrown.

### Spell (smoke / infect)
- Anim 14786 + effect 4217, projectile 4218 at **one** random player.
- Message to the target: `@mes_hl_red@Moia casts a smoke spell, targeting you!`
- About 4 ticks later: `@mes_hl_red@You are infected!`, and `You have been poisoned!`
- **Four poison-style hits, every 8 ticks** (2 and 5 alternating; once all 2s).
- After **27 ticks**: `@mes_hl_red@You are no longer infected.`
- Whether it spreads to other players is *Unknown*.

## 6. Phase change at about one third health (*Solid*)

| Step | Detail |
|---|---|
| Threshold | Vanishes between **34% and 31%** health (*Guess*: at 33%) |
| Line | `Cease this futile resistance!` then she despawns with effect 4219 |
| Also | 1 to 3 extra minions spawn |
| +10 ticks (once +14) | Returns at south-west tile **4062,5662** (centre of the square) |
| +2 more | `Useless corpses... Give me your strength!`, chant anim 14787 |

## 7. Phase 2: in the middle (*Solid*)

- She stays in the centre. Same 5-tick daggers and orbs.
- **Chants every 41, then 39 ticks** (alternating).
- Between chants: `d d d d M d d` (orb as 5th attack; some variation in later cycles).
- Chants after the first say `Again!` and **spawn 6 minions**.
- On every chant the minions get effect **4224** on the next tick, then **4223** three ticks
  later (empowered).

Chant spawn tiles come from: 4065,5665 · 4061,5665 · 4063,5666 · 4059,5663 · 4061,5661 ·
4063,5660 · 4065,5661 · 4067,5663.

## 8. Minions

- 8 at the start, then **1 or 2 every 30 ticks** (ticks 23, 53, 83, 113, 143...), mostly at
  4059,5667 and 4063,5665 (*Solid*). Line on some: `*Cough*`.
- They **walk** around the square.
- Ranged-distance attack (anim 14791), seen from up to 8 tiles. **Max hit 16**, can poison for
  2 (*Seen*). Attack speed *Unknown*.
- All remaining minions die when Moia dies.

**What empowered minions do is *Unknown*.** In every recording the party killed them before
anything happened. The cache has `moia_chant_player_explode` (4225),
`moia_minion_empower_spotanim_out_01` (4222), sounds `tfa_moia_minion_chant_charge` /
`_detonate`, and varbit `tfa_moia_shadow_shield_amount`, none of which appeared.
*Guess*: minions left alive until the next chant explode on players and/or give her a shield.
This is the one part to design yourself or record again (let the minions live).

## 9. Sounds the server sends

Animation sounds play on their own. These had no character attached:

| Sound | When |
|---|---|
| `tfa_moia_defend_vox` | She is hit |
| `tfa_moia_proj_whoosh_01` to `_03` (random, delay 40) | Dagger thrown |
| `tfa_moia_attack_magic_cast_dagger` | Magic orb |
| `tfa_moia_tele_smoke_01` (radius 31) | Teleport / vanish |

## 10. Death and after (*Solid*)

| Tick | What happens |
|---|---|
| D | `Hmph!`, anim 14784, effect 4221, minions die |
| D+5 | `Challenge complete: Moia. Duration: ... Total: ... Personal best: ...` |
| D+8 | Alliance Navigator appears at 4067,5663 |

Then `@mes_hl_gre@The Quartermaster has opened shop.` at the Nexus, and others see
`<name> has returned to the Nexus. Join him...`.

## 11. How to build it in your code

Copy the Ezekiel room's shape (`raid/encounter/ezekiel/`):

1. `pack/`: add `MoiaScalingTable` (health and minion health per party size).
2. `raid/encounter/moia/`: `MoiaArena`, `MoiaBoss`, `MoiaFight`, `MoiaEncounter`,
   `MoiaInstanceScript`, `MoiaHooks`, `MoiaCheats`.
3. `TfaRoom.Moia`: `built = true`, arrival, spectate, navigator (4067,5663).
4. `TfaRaidProgressionScript`: add `TfaRoom.Moia` to `open()`.
5. `GuardianInstanceScript`: add Moia to `ROOM_KEYS` (view distance).
6. Register in `TfaBossTeleporterScript` if you want to jump straight to her.

Build order: room and door, then phase 1, then phase change and phase 2, then minions.

## Still to find out

- Empowered minions (the big one).
- Unprayed damage for daggers and orbs.
- Solo and 5+ player numbers.
- Whether the infection spreads.
- Minion attack speed.
