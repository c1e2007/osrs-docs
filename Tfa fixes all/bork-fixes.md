# Bork and The Smorks fix list

Source: **one** kill (four-man, 220 ticks) in the outside.wiki raid recordings, compared with
`content/raids/tfa/src/main/kotlin/org/rsmod/content/raids/tfa/raid/encounter/bork/` in the Vertex 243
source. Ticks count from the ready click. With a single kill, nothing here is proven across kills.

Confidence: **Solid** = repeated many times inside the kill. **Seen** = only a few samples.
**Check** = the recording shows it, but look at it in game first. **Guess** = my inference.

---

## 1. The safe shadow behind the tower is too small - Solid

`BorkArena.shadowed`. During the arena-wide stomp waves, your code hits 13 to 16 tiles that were
safe in the real game. It traces the shadow from the four corners of Bork (offsets 1 and 3). The
real shape fits tracing from the centres of Bork's middle four tiles.

```kotlin
listOf(1.5, 2.5).flatMap { ox ->
    listOf(1.5, 2.5).map { oz -> (npc.coords.x + ox) to (npc.coords.z + oz) }
}
```

Checked against every slam in the kill:

- Ordinary gong slams: exact match, same as now.
- Stomp waves (three Bork positions): no tile is hit that was safe in the real game.
- Left over: 2 or 3 edge tiles per position that would still count as safe but were hit. Offsets
  from the arena spawn tile (4194, 5603): (2,-9) (4,-10) / (-6,4) (2,1) (3,3) / (-10,2) (-8,1).

## 2. Health is about 10% low - Solid for four players

`BorkScalingTable.kt`, then rebuild the cache.

| Four players | Real | Yours |
|---|---|---|
| Bork | 3090 | 2810 |
| Smorks | 1220 | 1120 |

**Guess** for other sizes (your numbers x1.10 for Bork, x1.09 for the Smorks):

| Players | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Bork | 1650 | 2400 | **3090** | 3780 | 4470 | 5170 | 5860 |
| Smorks | 650 | 950 | **1220** | 1490 | 1780 | 2050 | 2320 |

## 3. The next cannon cycle starts a tick or two late - Seen (2 cycles)

`CYCLE_GAP = 39` is only right at the slowest tempo. Real, from the big bomb landing to the next
volley: 38 ticks at the third tempo step and 37 at the fastest. That fits
`33 + SPACING[tempo]` (40, 39, 38, 37). **Guess** for the formula; only the last two were seen.

## 4. Burn ticks for 1, not 2 - Seen (one burn, 5 hits)

`BorkArena.BURN_HIT = 2`. After standing in the napalm: five burn hits, 4 ticks apart, **1 damage
each**. Your timing and count already match.

## 5. Stomp waves may ignore Protect from Melee - Check (once)

One player praying melee took 18 from a stomp wave. Yours cuts it to 4-8 like a gong slam.
Test whether a real stomp is meant to be avoided only by hiding behind the tower.

## 6. Napalm may hurt Bork much more - Check (once)

Bork walked in the splash once and took **86**. Yours deals 25-30. It might scale with how many of
his tiles are covered (two were).

## 7. Kill message - Solid

The real line is "Challenge complete: Bork. Duration: X. Total: Y (new personal best)". Yours has
the duration only. Same fix as in `ocellus-fixes.md`, for every room.

---

## Already matching - leave these alone

- First gong (tick 8), first volley (tick 13) and the gap between slams at every tempo (7, 6, 5, 4).
- Every ordinary gong slam: tiles, reach and the second ring-1 strike.
- Gong damage when praying melee (4-8).
- Volley and napalm order, napalm landing delay, the splash shape and the oil tiles.
- Oil damage (6-7).
- Big bomb timing, the stun (14 ticks), stomp animation timing, the four dust waves 3 ticks apart,
  "Bork smash ... now" and the gong restart.
- Speed-up lines at 75%, 50% and 25% Smork health.
- Death, fade and completion timing.
- All the boss and Smork lines heard in the kill.

## Not measured

- **Enraged Bork** (Smorks die first) and the **Smork frenzy** (Bork dies first). Both died on the
  same tick here, so neither happened. This is the biggest gap.
- The stomp used when the big bomb misses Bork.
- Big bomb damage, volley damage without prayer, napalm direct hit damage.
- Armour values, and any party size other than four.
