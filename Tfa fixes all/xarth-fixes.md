# Xarth: fix list

Source: five real kills from four Fractured Archive raid recordings (outside.wiki), parties of
2, 3 and 4, compared with `raid/encounter/xarth/`. Nothing has been changed yet.

**Confidence:** *Solid* = seen repeatedly. *Seen* = only a few times. *Check* = confirm first.

Xarth is in much better shape than Ezekiel. The fire-wave maths and most timings match.

## Fixes

### X1. Health is too high (Solid)
`pack/XarthScalingTable.kt`

| Players | Yours | Real |
|---|---|---|
| 2 | 2600 | **2450** |
| 3 | 3770 | **3550** |
| 4 | 4860 | **4580** |

Real Xarth is Ezekiel's health x 0.816 at all three sizes. *Guess* for bigger parties:
5 = 5610, 6 = 6640, 7 = 7670, 8 = 8690.

### X2. Fireballs: too few (Solid)
`aoe` in `XarthBoss.kt` throws one ball per player. Real throws **extra balls next to players**:

| Players | Balls per volley (15 volleys) |
|---|---|
| 2 | 2 to 3 |
| 3 | 3 to 6, usually 4 or 5 |
| 4 | 5 to 7 |

Every ball landed on a player's tile or 1 tile away. Usually each player has one on their own
tile, and the extras go on tiles beside players.

### X3. Magic goes partly through prayer (Solid)
With Protect from Magic, hits were **0 to 8** (27 hits), against your max of 20. Ranged is
fully blocked (78 of 78 were 0), so only magic leaks. If your prayer blocks magic completely,
add a leak of about 40%. You already do this on Ezekiel's melee.

### X4. Heal blast comes sooner (Seen, once)
The extra all-round wave came after **92** points healed (three corpses). Your
`HEAL_THRESHOLD` is 150. A single 90-point absorb in another kill did not set it off.
The healing itself (double the corpse's remaining health) matches exactly.

### X5. Missing sounds (Solid)
Your Xarth code plays no sounds of its own. These had no character attached:

| Sound | When |
|---|---|
| `tfa_xarth_defend_vox_02` | Xarth is hit |
| `tfa_xarth_corpse_defend_01` | A corpse is hit |
| `tfa_xarth_ranged_impact_01` (delay 120) | His ranged attack |

Animation sounds already play on their own.

### X6. Corpses say "Argh!" (Solid)
When they die (133 times). Missing.

### X7. Corpse fireball arc (Solid)
The magic projectile aimed at a corpse tile ends at height **50**; aimed at a player it ends
at **120**. You use 120 for both.

### X8. Melee in phase one (Seen, once)
With a player next to him, one magic slot became a melee swing. Your phase one never melees.

## Check before changing

- **Bleed on melee:** the one melee that hit the recorder (20 damage) gave no bleed, and no
  `You have started bleeding!` appeared in five kills. That message does appear on Ezekiel.
  There were only 3 melee swings, so this may be luck.
- **Melee max:** one party member took 34 on a melee tick; yours caps at 30.
- **First rubble heap:** south fell first in all five kills. You pick north or south at random.
- **Small explosions behind players:** a few smaller blasts appeared behind players as well as
  behind rubble. Visual only.

## Already matching

- **Fire wave safe tiles:** I recalculated every wave with your shelter maths. No tile you mark
  dangerous was ever safe, or the reverse. Only the small-explosion look differs here and there.
- Phase one: magic every 4 ticks, fireballs at 20, flame blast at 23, 31-tick cycle.
- Collapse order (south, east, north).
- Phase two: 7 starting fires, spreading 3 at a time every 19 to 23 ticks, first after about 27.
- Corpse cycle and gaps, corpses from the arena edge, 62 health, healing 2x what is left.
- Ranged always hits the nearest player (233 of 233); magic a random one.
- Burn (1 to 5 every 4 ticks), bind on fireballs, projectile shapes, piles lighting, death
  timing, and the Ocellus door opening afterwards.

## Not measured

- Fireball damage: nobody was hit by one in any kill.
- Unprayed magic and ranged damage.
- Wave damage: only three hits seen (10, 44, 48), all consistent with yours.
- Solo and 5+ players.

The shared door, Navigator and finish-message fixes are in `ezekiel-guardian-fixes.md`.
