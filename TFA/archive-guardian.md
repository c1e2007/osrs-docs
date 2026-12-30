# The Archive Guardian

Stage 1 boss (The Nexus, Plane `0`, template square `(64, 87)`). 5×5 flying/grounded boss with 4 batteries, mushrooms, tentacles, and enrage.

---

## Step 0: Entry, Inert State & Wake
- **Entry:** Lobby door `tfa_lobby_raid_entry` `(4123, 5562)` → `O+3` staging `(4127, 5608)` → `O+4` `(4126..4128, 5571..5573, 0)`, music `147`, open `tfa_hud` (`974`), lock party size.
- **Initial spawns:**
  - `tfa_guardian_start` ("Inert Guardian", 5×5, op1 `Touch`) at `(4125, 5597)` south, looping `vfx_guardian_spawn_idle_spotanim01` (`4207`) every `3` ticks.
  - 4 `tfa_guardian_battery_inactive` (2×2, south) at `(4139, 5605)`, `(4139, 5592)`, `(4114, 5605)`, `(4114, 5592)`.
  - Place `invisible_type8_blocking` on Guardian's 5×5 + all four 2×2 batteries (`41` tiles).
- **Touch → Yes:** `"Challenge started: Archive Guardian."`, `spawn01` (`14755`) + `vfx_guardian_spawn_spotanim01` (`4206`), disable `tfa_exit_large` (`opflags = 0b0`), start HUD timer `clientscript 10036(ticks, 0)`.
- **`Spawn + 5`:** Transform to `tfa_guardian` (`16659`, shield `550` base scaled by party, blue HP bar, clear 5×5 blocking locs); activate batteries (`tfa_guardian_battery_active`, `180 HP` each; SE battery `(4139,5592)` has `enabled_ops = 0b00000` until enrage overload); play music **`887`**.

---

## Step 1: Flying Phase — 5-Tick Clock, Ranged, Swoosh & Melee Slam
- **Attack clock:** `5` ticks (`ranged`, `special`, or `melee`). Every 5th slot is a **Mushroom Special**.
- **Ranged Attack:** `range_attack01` (`14751`) + `vfx_guardian_ranged_spotanim01` (`4199`); projectile `vfx_guardian_ranged_projanim01` (`4201`, `start 48, end 116, angle 127, progress 0, heights 0/0`). Lands `+4` ticks with `vfx_guardian_ranged_hitanim01` (`4200`, slot 2) + `human_hit` (d20). Damage: **`0–41`** (`0–10` through Protect from Missiles, 75% reduction).
- **Swoosh (Reposition):** Before a slot, if target distance to 5×5 (previous tick) `>= 7`, `telejump` to first open 5×5 box placing player 3 tiles away (order: E, SE, S, SW, W, NW, N, NE) with `swoosh_attack01` (`14750`) + `exactmove` (`delay2 = 30 + 2 * dist`). Next attack = `max(last + 5, swoosh + 3)`.
- **Melee Slam:** If **any** raider stands under the 5×5 on the tick before a slot, use `melee_attack01` (`14752`). Lands `+1` tick on anyone still under the 5×5 on the swing tick for **`0–48`** (`0` if stepped out on swing tick). Players cannot melee the flying form (`"It's flying too high to hit using melee."`).

---

## Step 2: Special — Mushrooms
- `special_attack01` (`14753`) + `vfx_guardian_special_attack_spotanim01` (`4205`).
- Per living raider (using their tile from the **previous tick**): spawn `tfa_guardian_mushroom_spawn` (`62578`) on **1 random open tile adjacent (dist 1)** and **1 random open tile exactly 3 tiles away** (never on walls or existing mushrooms).
- **`+3` ticks:** Transform to `tfa_guardian_mushroom_active` (`62579`) with `loc_anim 8631` (persists until burst).
- **Burst:** First tick `T >= active + 1` where a raider is within 1 tile triggers burst on `T + 1`: `tfa_guardian_mushroom_despawn` (`62580`), `sound_area 12175` (d12, r2, s2), cleared `+2` ticks later.
- **Poison & Drowsy (`burst + 1`):** Every raider within 1 tile at burst end receives `"You have been poisoned!"` (`10` decaying poison, `hitsplat 65`) and **drowsy for `17` ticks** (`runinvert_mode = 3`, running blocked with `"You're too drowsy to run!"`).

---

## Step 3: Batteries, Ground Phase & Tentacles
- **Battery at 0 HP:** `+1` `guthixian_battery_despawn` (`15025`), ops `0b00000` → `+3` `tfa_guardian_battery_destroyed`, 3 camera shakes, synth `12184` → `+4` `cam_reset`, Guardian shield takes **`40%` of max shield** (`220` base), `sound_area 12728` (r10).
- **Shield at 0 HP (`+3` ticks):** `idle_to_ground01` (`14747`) + `vfx_guardian_idletoground_spotanim01`, transform to `tfa_guardian_unshielded` (healthbar `19`, green boss bar `1100` base scaled by party), `map_anim 4389` (d20) at center, set 5×5 `invisible_type8_blocking`, set grounded stance override `ready = 14746` (`L + 1`).
  - **Landing smash:** Any raider exactly 1 tile outside the 5×5 takes **`24–28`** damage on landing tick.
- **Ground duration:** `35` ticks on 1st landing, `+6` each subsequent landing (`35, 41, 47`).
- **Tentacles (`archive_guardian_tentacle`):**
  - Spawn at `landing + 5`, then every `3` ticks (stops 3 ticks before lift).
  - 1 per living raider: place 1 step outward from Guardian's center past the raider's previous-tick tile (fallback: inward, then raider's tile; blocked by walls, 5×5, and other tentacles).
  - Add facing raider's tile (`instant = true`), `tentacle_spawn01` (`14771`), `vfx_guardian_tentacle_intro_spotanim01` (`4208`), `sound_area 12218` (r4).
  - Attacks (`tentacle_attack01` `14768`) at `+3, +6, +9`; `despawn01` (`14769`) at `+12`; deleted `+13`.
  - **Hit:** Every living raider exactly 1 tile away (on-tile is safe), max 1 hit per beat regardless of overlapping tentacles, never misses: **`17–19`** off-prayer, **`10–11`** through Protect from Melee (`40%` reduction).
- **Lift:** `ground_to_flying01` (`14748`) + `vfx_guardian_groundtoidle_spotanim01`, reset BAS, transform back to `tfa_guardian` with full shield, clear 5×5 blocking locs; next attack `+5` ticks.

---

## Step 4: Enrage (`< 34%` Real HP While Grounded)
- From `landing + 11` onward, if real HP `< 34%` at a tentacle slot: skip wave, lift `+3` ticks later (returning to flying form with a full shield; blasts/hits break the shield back to the grounded form in the air with no landing while the cycle continues), and begin **20-tick Enrage cycle**:
  - `S + 5`: `enraged_phase01` (`14754`) + `vfx_guardian_enraged_phase_spotanim01` (slot 2).
  - `S + 10`: Overload next battery in order `(4139,5592) → (4139,5605) → (4114,5592) → (4114,5605)`; raid-wide magic blast (`42–49` split across party, `×1.5` off Protect from Magic); Guardian shield takes the battery blast.

---

## Step 5: Death (`0` Real HP)
- `death01` + `vfx_ocellus_null` (slot 2, h200), HP bar `0`.
- **`+7` ticks:** Transform to `tfa_guardian_dead`, `"Challenge complete: Archive Guardian. Duration: m:ss. Total: m:ss"`, delete batteries, open Section 1 doors (`_slightly` → `+3` `_slightly_opened`), re-enable `tfa_exit_large`, music `147`.
- **`+15` ticks:** Clear boss bar; Armacus & Guardians of Armadyl arrive (see Nexus blueprint).
