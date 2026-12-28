# Ocellus fix list

Source: four full kills in the outside.wiki raid recordings (three trios, one four-man), compared with
`content/raids/tfa/src/main/kotlin/org/rsmod/content/raids/tfa/raid/encounter/ocellus/` in the
Vertex 243 source. "Tick N of phase X" counts from the tick the boss changes into that form.

Confidence: **Solid** = same in every kill. **Seen** = clearly there, only a few samples.
**Check** = the recordings show it, but look at it in game first. **Guess** = my inference.

Do them in this order: 1-4 change how the fight plays, the rest are numbers and polish.

---

## 1. Phase two runs too slow and has one volley too many - Solid

`OcellusP2Abilities.kt`. Walls spawn at tick 2 and the first volley at tick 11 in both, so the two
timelines line up exactly and only these differ:

| What | Real ticks | Yours | Constant -> new value |
|---|---|---|---|
| Wall volley windows | 11, 48, 85 | 11, 53, 95 | `WALL_WINDOWS = listOf(11, 48, 85)` |
| Volleys per window | 5 (11,16,21,26,31) | 6 | `WALL_CYCLES = 5` |
| Pool/portal rotations | 34, 71 | 39, 81 | `ROTATIONS = listOf(34, 71)` |
| Closed wall telegraph | 37, 74 | 42, 84 | follows from `ROTATIONS` |
| Safe portals | 39-46, 76-83 | 44-51, 86-93 | follows from `ROTATIONS` |
| Sword discharges | 41, 78, 109 | 46, 88, 124 | `FIRST_DISCHARGE_VFX = 40`, `DISCHARGE_GAP = 37`, `LAST_DISCHARGE_GAP = 30` |
| Sword drops, "This... is enough..." | 108 | 123 | `ENDING_AT = 108` |
| Becomes phase three | 116 | 131 | `PHASE_THREE_AT = 116` |

Move `CRACK_AT` to 112 and `GAP_WALLS_AT` to 120 so they keep their distance from the ending.

## 2. Wall gap patterns have three extra entries - Solid

`OcellusWalls.kt`, `GAP_PATTERNS`. All four kills used the same 15 volleys. Your first five of each
group match them exactly. Your sixth of each group never happens. Written as (vertical, horizontal)
distance from the centre, the way your code stores it:

```
group 1: (1,1) (3,1) (1,3) (1,1) (2,2)      remove (4,1)
group 2: (2,2) (2,3) (1,4) (2,2) (2,4)      remove (3,3)
group 3: (1,0) (1,3) (1,5) (3,3) (2,2)      remove (3,0)
```

Set `GAP_PATTERN_LENGTH = 5`. Do this together with fix 1 or the groups drift.

## 3. Void rifts open in the wrong quarters - Solid

`OcellusP3Abilities.kt` and `OcellusRifts.kt`.

| Quarter | Real | Yours |
|---|---|---|
| 1st | Void Siphon (16679) | nothing |
| 2nd | Void Augmenter (16680) | Siphon |
| 3rd | Void Rift (16678) | Augmenter |
| 4th (final) | Void Rift, growing | Void Rift, growing |

- `RIFT_KINDS = listOf(0, 1, 2, 2)` and let `riftWave` run for quadrant 0 (`OcellusBoss.kt`,
  `if (quadrant > 0)`).
- **Timing.** 1st quarter: first Siphon 91 ticks after phase three starts, then every 48.
  2nd and 3rd: first one 20 ticks after the old quarter starts breaking (yours already), then
  every 48. Final: first one 80 ticks after the break starts, then every 60. Yours opens at about
  20 in the final quarter, a full minute of ticks early (`RIFT_FIRST_AT` needs its own value there,
  about 63).
- **How many.** Quarters 1-3 open **one** in a trio, not two (`COUNT = 2`). In the four-man the
  Augmenter came as two (Seen).
- **Final quarter** goes 2, 3, 4, 5. Yours stops at 4: `RIFT_MAX_COUNT = 5`.

## 4. Ready-up starts the fight on the first click - Solid

`OcellusFight.ready`. Real: each click prints "N/3 party members are now ready." and shows
"The challenge will begin once everyone else in your party has entered the arena and is either ready
or 2 minutes have passed since the first ready up." Yours starts as soon as one player says yes.
Solo play is unaffected.

---

## 5. Spinning blade damage is far too high - Seen (about 20 hits)

`OcellusAttacks.kt`, `DEBRIS_DAMAGE` is 35-55 and marked as a placeholder. Real hits on people who
missed the prayer flick: **15 to 27**. Change to `15..27`. Doing the flick right took 0, same as yours.

## 6. Missing the flick also strips your prayer - Seen (once)

During one set of spins a player got "Ocellus disrupts your concentration, severing your prayer!"
and "You've been injured and can't use protection prayers!". Yours only deals the damage.
How long the lockout lasts was not captured. **Guess:** a few ticks (start with 5).

## 7. Protect from Melee should not block the basic swing - Solid / Check

Praying melee, the phase three swing still hit 0-8, and more than half of them were above 0.
Without it, up to 16 was seen. **Check** what yours does in game; a normal NPC melee hit is usually
blocked completely.

## 8. Other phase three damage

| Attack | Real | Yours | Confidence |
|---|---|---|---|
| Shadow slash | 25-28 | 27 fixed | Seen |
| Insolence slash | 38-47 | 43 fixed | Seen |
| Three-style hybrid, praying correctly | mostly 5-10, up to 12 | 7-8 | Seen |

## 9. Phase one lines are mostly missing - Solid

`OcellusP1Abilities.kt` only says "Death... awaits..." and "Embrace... annihilation...".

- In each corner cycle, 3 ticks before the explosion, one of: "Unworthy...", "Pointless...",
  "You... fail...".
- When the shield breaks, just before the last teleport: "You... will disappear...".

## 10. Phase three lines - Solid

- About 9 ticks after the spins begin, one of three: "The void... will take you...",
  "Await... the void...", "Your panic... is futile...". Yours always says the last one.
- 11 ticks into a quarter breaking, "This end... comes..." is a third choice beside
  "Everything... ends..." and "You can't... escape... the end...".

## 11. Missing chat messages - Solid

None of these are in the raid code:

| When | Message |
|---|---|
| The boss picks a new target | "Ocellus turns to <red name>." |
| A soul fragment takes your health | "Ocellus manipulates your lifeforce!" (purple) |
| A vine holds you | "You've been rooted in place!" (red, repeats) |
| You kill a siphon / augmenter / rift | "Destroying the void siphon/augmenter/rift empowers you!" (purple) |
| Censers | "The Saradomin Censer refreshes you!", "The Bandosian Censer empowers you!", "The Ancient Censer invigorates you!", "The Armadylean Censer empowers you!" |
| Kill | Duration line also has "Total:" and "Personal best:" |
| Raid done | "The Fractured Archive: Total completion time: X. Personal best: Y" and "Your completed Fractured Archive count is: N." |
## 12. Small ones

- **Phase one to two:** real is teleport out, teleport in 3 ticks later, shield-break animation
  2 ticks after that, new form 7 ticks after that. Yours teleports over 4 ticks and starts the
  animation at once. Total 12 real, 11 yours. (Solid)
- **Phase two health:** trio bar is 7610, yours works out to 7620. Both bars fit
  `980 + 2210 x players` (four-man 9820). (Solid)

---

## Already matching - leave these alone

- Phase one health (3630 trio, 4680 four).
- Corner volleys, the corner charge and explosion (18 ticks), all four centre explosions and the
  big release.
- Phase one damage: cracks 3-5, barrage 17-19, volleys 30 or less.
- Centre-teleport health points (0.66 and 0.25) and the quarter break points (within about 2%).
- Phase two wall fire delay, pool and lane damage, shield health carried into phase three.
- Phase three swing spacing, two cycles then a special, the special order in each quarter.
- Quarter destruction timing (21 ticks, next attack on time).
- Final quarter 60-tick loop: deflect, hybrid, soul fragments, second hybrid.
- Void chain damage (14-16).

## Not measured

- The ranged/magic spread in phase three (the party stayed in melee range).
- Vine expiry damage, rift detonation damage, void floor damage.
- The centre slam damage (nobody was ever hit by it).
- Untether's magic bolt (fully prayed every time), its big eruption and under-boss slam.
- Untether's floor dot positions and soul fragment tile choice (random or not).
- Loot chest and the blade object after death.
