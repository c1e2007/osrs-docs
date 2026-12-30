# The Fractured Archive

Overall raid flow, instance coordinates, party scaling rules, HUD timer, and add counts across every room.

---

## Step 0: Room Progression & Arrival Coordinates
Each room is its own instance built from its template mapsquare, carrying the raid's locked party size and master clock from room to room. Arrivals land on any tile of the 3×3 arrival pad.

| Stage | Room | Template Square | Arrival Pad `(x, y, plane)` | Facing |
|---|---|---|---|---|
| 1 | Archive Guardian (Nexus) | `(64, 87)` | `(4126..4128, 5571..5573, 0)` | North |
| 2 (West) | Ezekiel | `(63, 86)` | `(4080..4082, 5534..5536, 0)` | West |
| 2 (East) | Bork & the Smorks | `(65, 87)` | `(4170..4172, 5598..5600, 0)` | East |
| Hub | Atrium (after stages 2–4) | `(64, 87)` | Plane 2 Nexus | — |
| 3 (West) | Moia | `(63, 88)` | `(4080..4082, 5662..5664, 0)` | West |
| 3 (East) | Dreadnoth the Jellied | `(65, 88)` | `(4172..4174, 5662..5664, 0)` | East |
| 4 (West) | The Dagon'hai | `(63, 87)` | `(4082..4084, 5598..5600, 0)` | West |
| 4 (East) | Xarth | `(65, 86)` | `(4172..4174, 5534..5536, 0)` | East |
| 5 | Ocellus | `(64, 88)` | `(4126..4128, 5635..5637, 1)` | North |
| Reward | The Vault | `(64, 90)` | `(4127, 5774, 2)` | North |

---

## Step 1: Party HP Scaling Formula
Lock the party size when the Archive Guardian challenge begins.

- **Formula:** `scaledHp = round((baseHp * multiplier) / 10) * 10`
- **Multipliers:**
  - 1–2 players: `1.00`
  - 3 players: `1.45`
  - 4 players: `1.87`
  - 5 players: `2.29`
  - 6+ players: `+0.42` per additional player
- **Boss HP Varbits:** `6099` (current HP), `6100` (base/max HP), `16571` (secondary bar base HP, e.g., Smorks).

| Boss | 1–2 Players | 3 Players | 4 Players | 5 Players |
|---|---:|---:|---:|---:|
| Archive Guardian (Shield) | `550` | `800` | `1030` | `1260` |
| Archive Guardian (Health) | `1100` | `1600` | `2060` | `2520` |
| Ezekiel | `3000` | `4350` | `5610` | `6870` |
| Bork | `1500` | `2180` | `2810` | `3440` |
| The Smorks (2nd bar) | `600` | `870` | `1120` | `1370` |
| Dreadnoth | `2100` | `3050` | `3930` | `4810` |
| Xarth | `2600` | `3770` | `4860` | `5950` |
| Ocellus (Phase 1) | `2500` | `3630` | `4680` | `5730` |
| Ocellus (Phases 2–4) | `5250` | `7610` | `9820` | `12020` |

---

## Step 2: Add Count Scaling (by Living Raiders `n`)
- **Archive Guardian tentacles:** `1` per living raider (spawns on or beside each raider); mushrooms = `2` per raider.
- **Ezekiel's swords:** `3–4` per summon (fixed by layout, not party size).
- **Dreadnoth's jellies (phase `k`):** `min(12, 3 * n * k)`, split across the `k` slams (`7` at death).
- **Xarth's corpses (per volley):** `max(min(n, 2), (n + 1) / 2)`.
- **Ocellus's Void Rifts (P3):** `max(1, n / 2)`.
- **Ocellus's Void Rifts (P4):** `2, 3, 4, 5` (fixed progression, not party size); Void Vine = `1`.

---

## Step 3: Raid Clocks & Completion Messages
- **HUD Timer (`clientscript 10036`):** Starts on Archive Guardian touch, never resets between rooms (`flag = 0` while running, `flag = 1` frozen at Ocellus's death).
- **Room completion message:** `"Challenge complete: <boss>. Duration: m:ss. Total: m:ss"` (duration from room engage to boss death; total from raid start).

---

## Step 4: Raid Weapon Details
- **Crimson Kisten:** Attack `human_weapons_crimson_kisten_attack`; special `human_weapons_crimson_kisten_special` + `vfx_crimson_kisten_special` (slot 1, rolls crush); block `human_weapons_crimson_kisten_def`.
- **Obligator:** Thrust `tfa_human_obligator_multihit` + `vfx_obligator_charged_thrust_male` / `_female` (slot 1); block `_def` / `_female`; combat tab layout `36` (`DBTable 78`); Thrust = `5` ticks, Smash = `3` ticks (crush).
- **Ascension Crossbows:** Alternates `..._fire_right_pvn` (start `30`, end `32 + 5d`) and `..._fire_left_pvn` (start `32`, end `30 + 5d`); projectile `ascension_crossbowbolt_onyx_travel` (`angle 5, progress 126, heights 167/146`, no launch graphic); fires Ascension bolts only.
- **Projectile flight rule:** Chebyshev distance `d` to the target's nearest tile (`bows/crossbows: start 41, end 46 + 5d`; `blowpipe: 32, 32 + 5d`; `venator: 31, 46 + 2d`; `ralos: 24/36, 40 + 2d`).
