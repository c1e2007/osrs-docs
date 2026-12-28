# Ezekiel and Archive Guardian: fix list

Source: four real-game Fractured Archive raid recordings (outside.wiki), compared with
`/home/ubuntu/vertex-243-trial/content/raids/tfa`. Nothing has been changed yet.

**How to read tiles.** `(x, z)` is an offset from `origin` (Ezekiel's spawn tile, 4062,5537),
the same numbers `EzekielArena.kt` uses. Star tiles are offsets from his south-west tile
(his body is 0..2 by 0..2).

**Confidence:** *Solid* = seen repeatedly. *Seen* = only a few times. *Check* = may not be a
real gap; confirm before changing.

---

## Ezekiel

Files: `raid/encounter/ezekiel/` (`EzekielArena.kt`, `EzekielBoss.kt`, `EzekielFight.kt`)

### E1. Star shape (Solid)
`starTiles()` and `starStep`: **3 waves / 44 tiles now, real is 4 waves / 36 tiles.**

```text
wave 1 (16): (-1,-1) (-1,0) (-1,1) (-1,2) (-1,3) (0,-1) (0,3) (1,-1) (1,3) (2,-1) (2,3)
             (3,-1) (3,0) (3,1) (3,2) (3,3)
wave 2 (12): (-2,0) (-2,1) (-2,2) (0,-2) (0,4) (1,-2) (1,4) (2,-2) (2,4) (4,0) (4,1) (4,2)
wave 3 (4):  (-3,1) (1,-3) (1,5) (5,1)
wave 4 (4):  (-4,1) (1,-4) (1,6) (6,1)
```

Each wave starts 2 client cycles after the last (34, 36, 38, 40). Marker is +30 and explosion
+60 from those, which your delays already match. Blocked tiles are simply skipped.

### E2. Star sound plays twice (Solid)
`tfa_ezekiel_special_star_explosion_04` plays at delay **90 and again at 150**. You play only 90.

### E3. Sword patterns (Solid)
`patterns()`. Lanes are fixed to the arena, not to where he stands. All 25 volleys seen:

| Seen | Swords (start tiles) | In your code |
|---|---|---|
| 9 | West: z = -6, -3, 0 | **No** |
| 8 | Cross: x = -3, z = -3 | Yes |
| 2 | Cross: x = -3, z = 0 | Yes |
| 1 | Cross: x = 3, z = 0 | Yes |
| 2 | North: x = -3, 0, 3 | Yes |
| 1 | West and East: z = -5, 0 | **No** |
| 1 | West and East: z = -5, -1 | **No** |
| 1 | Cross: x = 0, z = -6 | **No** |

West = x -6, East = x 6, North = z 3, South = z -9.

- Your "North and South at x = ±2" pattern **never appeared**. Replace it with the West/East pairs.
- The cross should also allow x = 0 and z = -6 (*Seen*, once).

### E4. What he says is random (Solid)
The line is **not tied to the pattern**. Any volley can use `Divine consequence!` (10),
`Your evil plots end at me!` (8, missing from your code) or `Divine judgement!` (7).

Opening line is also one of at least three:
- `To stand against good is to be evil, regardless of reason.` (the only one you have)
- `Your defence of this place ends with me.`
- `You choose to stand against me? Fall then.`

### E5. Bleed after a sword hit (Seen, twice)
The big hit that landed as he was weakened (45 and 52 damage) gave
`You have started bleeding!` followed by **2-damage bleed hits** at +3, +6, +11, +16 ticks
(one time also +4, +8, +9). You have no bleed in this room. The Xarth room already has bleed
code to reuse. It is my reading that the trigger is being hit by a sword.

### E6. Weaken sounds (Solid)
As he goes into `idle_to_weaken`, these play and yours do not:
`tfa_ezekiel_spinning_sword_impact_01`, `tfa_ezekiel_sword_sweep_across_area_01` to `_04`,
and sound id 7115.

### E7. Attack order (Solid)
Every `36/37`-tick cycle:
- Code: special at +6. Real: **attacks at +6 and +11, then the special at about +16/17**.
- Real melee/magic attacks then land at +7, +12, +26, +31 from the cycle start (you match this).
- After one kind of cycle the attacks ran +7, +12, +21, +26 with the next special near +31
  (*Seen* once clearly; verify before copying).

### E8. Finale safe spots (Solid)
`barrage()`: **you leave 1 safe tile, real leaves 2 or 3.** Two swords flash on each strike
and that decides the safe tiles.

Your layout (swords on the west side of the pen):

| Flashing swords at | Safe tiles |
|---|---|
| (-1,-2) and (-2,-1) | (1,-3) (2,-3) |
| (-2,-1) and (-2,-3) | (2,-3) (2,-2) (2,-1) |
| (-1,-2) and (-2,-3) | (1,-1) (2,-1) |

**Second layout you don't have** (swords on the north side), about 1 strike in 4:

| Flashing swords at | Safe tiles |
|---|---|
| (2,1) and (0,1) | (0,-3) (1,-3) (2,-3) |
| (1,0) and (0,1) | (2,-3) (2,-2) |
| (1,0) and (2,1) | (0,-3) (0,-2) |

Each volley is still 3 strikes. I don't know what picks the layout.

### E9. Damage (Seen)
- Finale lightning: **3 to 12 praying Magic, 15 to 21 unprayed.** Yours is 20 to 40 and
  ignores prayer. Only 11 hits, so treat the numbers as rough.
- Star: hit up to 27; yours caps at 25.
- Melee (mostly 8 or less through prayer) and swords (up to 57) are within your values.

### E10. Hit sound (Check)
`tfa_ezekiel_defend_01` plays when he is hit. I found no hit sound set for him in your code.

---

## Archive Guardian

Files: `raid/encounter/guardian/`

### G1. Enraged beam (Solid)
- Real: **hits everyone**, about 21 each in a duo and 14 each in a trio (about 43 split).
- Code: hits only the focused player, 60 or 10.
- The battery did not reduce damage to players.

### G2. Landing effect (Seen)
When he plays `idle_to_ground` (seq 14747), `spotanim.tfa_arena_sword_drop_explosion_instant`
(4389) plays on his spawn tile. Missing.

### G3. Exit passageway (Solid)
The passageway at the south (`tfa_exit_large`, loc 62766, tile 4127,5570 in the real map) is
**removed when the challenge starts and returns when he dies**. Your code never touches it.

### G4. Sounds (Check)
These played with no character attached, so either the server sends them or an effect
animation does it on its own. Listen in game and add only what is silent:
`tfa_ag_defend_03` (on being hit), `tfa_ag_vines_spawn_01`, `tfa_ag_mushroom_die_quieter`.

### Already matching
Wake and attack timing, special spacing, grounded phase, tentacles, mushrooms, enrage cycle,
battery shield, shield values, death timing, standing tile, focus messages, and the section 1
doors (partly open on death, fully open 3 ticks later). You tested movement and swoop.

---

## Doors, moving between rooms, finish messages

Files: `raid/TfaRaidProgressionScript.kt`, `raid/nexus/TfaNexus.kt`

### D1. Screen fade on doors and Navigator (Solid)
Click -> fade out (interface 174) the same tick -> moved **3 ticks later** -> fade back in
2 ticks after that -> raid overlay (974) returns. Yours teleports with no fade.

### D2. Players go through one at a time (Solid)
- Yours: the first person takes the whole party.
- Real: each player clicks the door. Others get
  `<name> has proceeded to face <boss>. Join them...` (`him`/`her`/`them`).
- After a boss, others get `<name> has returned to the Nexus. Join him...`.
- A non-leader clicking a new section door first gets a box:
  `Your leader, <name>, must go first.` (you only have this at raid entry).

This is the biggest job on the list.

### D3. Navigator appears after 1 tick (Solid)
All four Ezekiel kills: 1 tick after `Challenge complete`; `NAVIGATOR_DELAY` is 3.
Moia's Navigator takes 3, so make the delay per room rather than changing it everywhere.

### D4. Nexus doors open in two steps (Seen)
On arriving at the Nexus the next doors show partly open, then fully open **3 ticks later**.
`placeDoors` uses fully open straight away.

### D5. Completion message (Solid)
Real: `Challenge complete: Ezekiel. Duration: 2:31.20. Total: 5:24.00. Personal best: 2:30.00`.
Yours has only `Duration`.

---

## Suggested order

1. E1 star, E8 safe spots, E3 swords (players feel these immediately)
2. G1 beam, E5 bleed, E9 finale damage
3. E4, E7, D3, D4, D5
4. D1 fade, D2 one-at-a-time
5. E2, E6, G2, G3, then the *Check* items

## Not covered

- Player-side animations and the meaning of the raid variables (not decoded).
- Magic and unprayed melee max hits (too few hits).
- Solo and large-party behaviour: the recordings are small groups.
- Other rooms. The same recordings also include Moia (which you haven't built) and Ocellus,
  where the party readies up (`1/3 party members are now ready.`) before it starts.
