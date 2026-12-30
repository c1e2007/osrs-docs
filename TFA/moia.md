# Moia

West Stage 3 boss. Template square `(63, 88)`. Ring center `C = (4063, 5663, 0)`; relative coordinates below are from `C`.

---

## Step 0: Room Setup & Engage (`E` = First Crossing)
- **Arrival:** Raiders land on `(4080..4082, 5662..5664, 0)` facing west.
- **Entry transporter:** `tfa_teleporter_moia` at `(4074, 5663)` rot `3` — teleports 8 tiles west `(4075, 5663) → (4066, 5663)` with `abyssal_demon_teleport`.
- **Tick `E`:** Play music **`892`**.
- **Tick `E + 3`:** Spawn `tfa_moia` (`16667`, base HP `1900`, scaled by party, Def `195` with `60%` drain floor = `117`) at west point `(4055, 5662)`, `spawnangle = east`, facing `(4081, 5663)`, `moia_teleport_in_spotanim`, fade-in `255 → 0` over `15` cycles, open boss HP bar.
- **Tick `E + 6`:** Spawn 8 Undead Binders (`tfa_moia_minion`, `95 HP`, `moverestrict = passthru`, `50%` wearing model `62568`, `vfx_mahjarrat_human_teleport_shadow_quick` + `sound_area 9140` r10) on the 9-point track (all except `(-4, 0)`):
  - Track: `(4,4), (4,0), (4,-4), (0,-2), (-4,-4), (-4,0), (0,0), (-4,4), (0,2)`.

---

## Step 1: Phase 1 — 5-Tick Slot Clock (`E + 8`, Every `5` Ticks)
Every 5 ticks Moia executes either a **Dagger Volley** or an **Event** (`T, T, I` repeating — first event at `add + 25`, subsequent events `20` or `25` ticks apart):
- **Dagger Volley:** `moia_projectile_attack01`, fires `moia_dagger` at every raider (`st 10, et 30, angle 135, progress 20, heights 340/95`), lands `+1` tick, `0–32` dmg (`0` through Protect from Missiles).
- **Event `T` (Blink):**
  - `S`: `moia_teleport_spotanim` + `moia_teleport01` (no daggers).
  - `S + 1`: `telejump` to one of the other 3 cardinal points — W `(4055,5662)`, N `(4062,5669)`, E `(4069,5662)`, S `(4062,5655)` — with `moia_teleport_in_spotanim`, fade-in `255 → 0 / 15`, `moia_projectile_attack01`, ops `0b00000` (re-enabled `S + 2`), instant-face a random raider, fire `moia_dagger_magic` at every raider (`st 15, et 180, angle 150, progress 100, heights 340/95`, `sound_area 12472` r30). Lands `+6` ticks with `moia_dagger_magic_impact` (slot 2, h80), `0–44` dmg (`0` through Protect from Magic).
- **Event `I` (Infection):**
  - `moia_dagger_attack01` + `moia_infect_spotanim`, `sound_area 150` (r15), fires `moia_infect_attack_projanim` at a random raider (`st 20, et 120, angle 127, heights 255/124`).
  - **Cough mechanic:** On landing (`I + 4`), target says `"*Cough*"` and takes `2` poison (`hitsplat_poison`) `+1` tick later; repeats every **`8` ticks** (4 coughs total). Each cough spreads to every uninfected raider and binder within `2` tiles. Infected binders cough every `8` ticks for **`20` poison** until dead.

---

## Step 2: Phase 1 Undead Binders
- **Marching:** Every `15` ticks from `E + 13`, each binder walks 1 leg (4 tiles, 1 tile/tick, diagonals first) to the next track point, passing through other binders/players.
- **Refills:** Every `30` ticks from `E + 23`, respawn binders on empty points (priority `7, 8, 0, 6`, then rest) up to `6` alive (minimum `1`).
- **Attacks:** First swing `7` ticks after a leg starts (or `add + 7`), then every `5` ticks while any raider is within `2` tiles (`moia_minion_attack`, `4–22` dmg).
  - **On-tile push:** If a raider stands on the binder's own tile, it yells `"Grah!"` and pushes them 1 tile (SW if ring floor, else S) via `exactmove` (`0..29` cycles, `agilityarena_player_spikedback_merge`).
- **Death:** `moia_minion_death`, ops `0b00000`, delete `+5` ticks.

---

## Step 3: Phase Transition (`≤ 34%` HP at a Slot `P`)
- **`P`:** Overhead `"Cease this futile resistance!"` (no attack).
- **`P + 1`:** All binders heal to full, Moia disappears (`map_anim moia_teleport_spotanim`), spawn 1 extra binder.
- **`P + 5`:** Binders walk onto the 8-point ring: `(0,3), (2,2), (4,0), (2,-2), (0,-3), (-2,-2), (-4,0), (-2,2)`.
- **`P + 14`:** Moia returns at center `(4062, 5662)` facing a random raider (held for all of Phase 2), healing `65` per living binder (capped at `215`).

---

## Step 4: Phase 2 — Chants & Empowered Binders
- **Chant schedule:** `C1 = return + 2` (`moia_chant01`, `"Useless corpses... Give me your strength!"`); subsequent chants `"Again!"` with shrinking gaps: **`+41, +39, +37, +35`** (countdown `B = gap - 5`: `36, 34, 32, 30`).
- **Countdown headbar:** `headbar 77` (`startfill 30 → endfill 0` over `30 * B` cycles).
- **Empowerment:** Each chant empowers all living binders (`moia_minion_empower_in_spotanim_01` slot 5 d5 at `C+1`, looping `moia_minion_empower_spotanim_01` slot 5 at `C+4`). `"Again!"` refills free ring points up to `6` binders.
- **Ring movement:** Binders step 2 tiles around the ring (direction chosen CW or CCW per chant) at `C+2`, `C+2+ceil(B/3)`, and `C+2+ceil(2B/3)`.
- **Blast (`nextChant - 5`):** `moia_projectile_attack01`; each surviving empowered binder bursts (`moia_minion_empower_spotanim_out_01` slot 5), every raider gets `moia_chant_player_explode` (slot 5, d60) and takes **`25` damage per surviving binder** `+1` tick later.
- **Daggers:** Continue every `5` ticks from each chant (magic volley `et 210` on the 5th slot after C1, then 1st–3rd and every 4th after `"Again!"`).

---

## Step 5: Death (`K` = 0 HP)
- **`K + 1`:** `moia_teleport_death_spotanim`, `moia_death01`, reset facing, `"Hmph!"`, ops `0b00000`; all binders play `moia_minion_death`.
- **`K + 6`:** `"Challenge complete: Moia. ..."`, delete Moia and all binders.
- **`K + 9`:** Spawn exit navigator at `(4067, 5663)` facing west (`angle = 512 instant`, fade-in `30` cycles).
- **`K + 14`:** Clear boss HP bar.
