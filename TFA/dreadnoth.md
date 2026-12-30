# Dreadnoth the Jellied

East Stage 3 boss. Template square `(65, 88)`. Dreadnoth is 5×5 (`tfa_jelly_boss`), staying within SW bounds `x: 4184..4194, z: 5656..5666`.

---

## Step 0: Room Setup & Engage
- **Arrival:** Raiders land on `(4172..4174, 5662..5664, 0)` facing east.
- **Entry transporter:** `tfa_teleporter_jelly` at `(4177, 5663)` — teleports 8 tiles east `(4176 → 4185)` with sprite `409`.
- **Initial spawn:** `tfa_jelly_boss` at `(4189, 5661)` (`spawnangle = west`, facing `(4181, 5663)`).
- **Engage:** Triggered when any raider comes within 4 tiles of his 5×5 (landing tile is 4 away). Play music **`895`**, face raider (`walktype = turnonwalk`); `+1` tick open boss bar (`base = 2100`, scaled by party); `+2` ticks begins crawling.

---

## Step 1: Movement, Melee & Freezes
- **Crawl:** Steps 1 tile every **`2` ticks** (`crawl` move speed) toward target (diagonal first, then X, then Z; slides along X if target is diagonal to a corner; stands if target is on a side; takes a random cardinal step if target stands under his 5×5). Jellies do not block him.
- **Melee (`dreadnoth_melee01`):** 4-tick clock whenever **any** raider is within 1 tile of his 5×5 (corners and under included), on ticks he does not step. Hits every raider within 1 tile for **`0–30`** (`0` through Protect from Melee).
- **Target switching:** Re-rolls to a random raider ~`1/64` chase ticks, on `50%` of phase resumes, and after every 3rd enrage landing.
- **Freeze resistance:** Dreadnoth resists **`40%`** (`floor(n * 0.6)` — Ice Barrage = `19t`, Ice Ancient Sceptre = `21t`, Scorching shackles = `12t`); Jellies resist **`20%`** (Ice Barrage = `25t`, Sceptre = `28t`). Immune for `5` ticks after thawing (engage counts as a thaw). Still swings while frozen.

---

## Step 2: Slam Phases (`85%`, `65%`, `45%` HP)
Phase `k` (`k = 1, 2, 3`) triggers on the first tick HP reads `≤ 85% / 65% / 45%` and executes **`k` slams**, `6` ticks apart:
- **`J`:** `dreadnoth_jump01`.
- **`J + 1`:**
  - Every raider receives `rockfall` (slot 2) + slam hit **`20–44`** (`0` through Protect from Melee); sound `12361` (r20, s20) at center.
  - Fire 3 `vfx_dreadnoth_ranged_proj01` at every raider (`start 10/12/14, end 90/120/150, angle 25, progress 200, heights 450/30`), landing `J+4, J+5, J+6` for **`0–33`** (`0` through Protect from Missiles).
  - Spawn 1–3 blood tiles at offsets `-1..5` from his SW tile.
- **`J + 4..` (Jelly Blob Spread):** Each slam seeds a blob on every raider's tile (`jelly_spawning_idle` + `tob_bloat_blood_splat`), spreading 3 tiles/tick via map projectile `jelly_spawning_idle` (`0/30, heights 0`). Total jellies hatched per phase = `min(12, 3 * living * k)` split evenly across the `k` slams (max 3 per raider per slam).
- **`Last J + 8`:** Hatch **`tfa_jelly_minion`** ("Jelly", `75 HP`, `spawnangle = south`, `jelly_spawn`, ops none → `+1` op2, `+2` face nearest raider).

---

## Step 3: Jellies (`tfa_jelly_minion`, `75 HP`) & Blood Tiles
- **Jellies:** Chase nearest raider 1 tile/tick (stack freely, can enter Dreadnoth's 5×5), swing from cardinal sides only (`jelly_attack`) at `hatch + 2`, then every **`3` ticks** (`4–12` dmg; Protect from Melee blocks damage but drains `4` prayer).
- **Jelly death:** `jelly_death`, reset facing, ops none, delete `+3` ticks, drops 1 blood tile.
- **Blood tiles (`tfa_jelly_boss_damage_tile`, random rot + `tob_bloat_blood_splat` + `sound 12387` r10):** Persist until room is won; deals **`7–8`** damage every **`2` ticks** starting the tick after stepping on.

---

## Step 4: Enrage (`≤ 25%` HP)
- **`E`:** Overhead `"*glub glub*"`.
- **`E + 5`, then every `8` ticks (Leaps):**
  - `dreadnoth_jump02`, `teleport` + `exact_move` (`0..90` cycles, travel yaw) + `tfa_boss_jelly_5x5_jump` at landing center: centers 5×5 on target's previous-tick tile if within 5 tiles, else leaps 5 tiles toward them (clamped to `x 4184..4194, z 5656..5666`). Switches target after every 3rd landing.
- **`Leap + 3` (Landing):**
  - `rockfall` (slot 2) on every raider + `sound 12361` (r20, s20); raiders not under him take `15–38` (`0` through Protect from Melee); raiders **under his 5×5** take **`25–44`** and heal Dreadnoth for the damage dealt. Any jellies under his landing are crushed (deleted with no death anim or blood) and heal Dreadnoth for their remaining HP in a second heal splat.
  - Fire 1 `vfx_dreadnoth_ranged_proj01` (`10/90`) at each raider + 1 `vfx_dreadnoth_ranged_proj02` (`10/180, angle 30, heights 650/60`, `sound 12362` r15 s5) at each raider's tile (lands `+6` ticks later for `20–41` + drops blood tile).
  - Spawn 1–5 blood tiles around his new 5×5.

---

## Step 5: Death (`K` = 0 HP)
- **`K`:** `dreadnoth_death01`, ops none (no facing reset).
- **`K + 3`:** 7 jellies jump out of his 5×5 (`spawnangle = north`, `npc_jelly_jump_1`, `exact_move` `0..30` cycles to `2×` offset from center, `angle = 1024`).
- **`K + 4`:** Delete Dreadnoth.
- **Last jelly dead `+3`:** `"Challenge complete: Dreadnoth the Jellied. ..."`, replace all blood tiles with `invisible_type8_nonblocking` → `+3` spawn exit navigator at `(4184, 5663)` facing east.
