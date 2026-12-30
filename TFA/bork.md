# Bork and the Smorks

East Stage 2 boss. Template square `(65, 87)`. Bork is 4×4; the Smorks' cart is 3×3 (`blockwalk = all`).

---

## Step 0: Room Setup & Engage
- **Arrival:** Raiders land on `(4170..4172, 5598..5600, 0)` facing east.
- **Entry transporter:** `tfa_boss_teleporter` at `(4180, 5599)` rot `1` — teleports to `(4187, 5599)` (sprite `409`).
- **Initial spawns:**
  - `tfa_bork` at `(4194, 5603)` (`spawnangle = west`), wandering the arena until engaged.
  - `tfa_smork` ("The Smorks", 3×3) at `(4190, 5598)` (`spawnangle = west`).
  - `tfa_bork_smork_hp_ui_handler` at `(4161, 5569)` (south, no ops — drives dual HP bar).
- **Engage:** First raider over the wall plays sound `12769` (r30, s30) at `(4189, 5594)`. `+1` tick: open dual boss bar (`hpbar_hud_npc` = handler, Bork `1500` base, Smorks extra bar `600` base with colours `9312/22784/31104`, `clientscript 10152(false)`), play music **`888`**.
- **Armor & Daze:** Bork has `10` flat armour and `2` magic resistance normally; while dazed/stunned, flat armour drops to `0` and all melee attacks are guaranteed hits.

---

## Step 1: Speed Thresholds (`R`)
Both Bork's drum and the Smorks share cadence **`R`**, starting at **`7` ticks** (first gong at `engage + 8`, first Smork slot at `engage + 13`).
- At **75% Smorks HP:** `R = 6` — Bork `"Bork get into it!"` / Smorks `"Smorks go faster!"`
- At **50% Smorks HP:** `R = 5` — Bork `"Bork make fast drum!"` / Smorks `"Smorks feeling drum beat now!"`
- At **25% Smorks HP:** `R = 4` — Bork `"Bork maximum crush!"` / Smorks `"Smorks go fastest!"`

---

## Step 2: Bork's Drum (`npc_bork_gong_melee01`)
- Bork chases his current target 1 tile/tick.
- Every `R` ticks: fires **2 beats** at `T` and `T + 2`.
  - **Beat 1 reach:** `max(1, distance from target to Bork's 4×4 on tick T - 1)`.
  - **Beat 2 reach:** always `1` ring around Bork's 4×4.
  - Each tile's dust delay = Manhattan distance from drum at `(2, 2)` of Bork's 4×4; tiles behind the Smorks' cart are shadowed (no beat).
  - **Damage:** `14–32` crush (`27%` chip = `3–9` through Protect from Melee, never `0`).

---

## Step 3: The Smorks' 7-Slot Cycle (Every `R` Ticks)
Order: **`shot, shot, napalm, -, shot, shot, big bomb`**.
- **Shot:** `npc_smork_cannon_attack01` — fires 1 projectile at **every raider except Bork's target** (all raiders once Bork dies), picking Magic (`vfx_smork_mage_attack_projanim01`) or Ranged (`vfx_smork_range_attack_projanim01`) at random (`start 0, end 150/120/90/90` for `R = 7/6/5/4`, `angle 20, progress 100, heights 270/100`). Damage: `0–32` (`0–1` under matching prayer).
- **Napalm:** Line (`"Burny gloop!"`, `"Fireeeeeeeeee!"`, or `"Hot stuff!"`) + random voice clip `12747..12756` (r15, s15) → `+1` `npc_smork_cannon_attack01`, proj `vfx_smork_napalm_fire_projanim01` (`0/120, angle 30, heights 270/0`) + `gargboss_debris_shadow_120`, sound `12240` (r15, s15) → `+4` lands (`sound 12239` r6, `vfx_smork_napalm_fire_spotanim01` + `_splat_spotanim01` spreading 1–2 streaks of 3–17 tiles, `23–28` dmg on landing tile; if on Bork's 4×4, deals `25–28` to Bork + sound `12254` r10) → `+5` spawns `tfa_bork_ragged_tile` for `199` ticks (`2` dmg/tick `hitsplat 67` + Burn `1–3` every `4` ticks ×5 `hitsplat 74`).
- **Big Bomb:** `"Big bomb! Bork watch out!"` → `+2` `npc_smork_big_cannon_attack01`, proj `cannonball_travel_big` (`15/150, angle 30, heights 270/0`) + `gargboss_debris_shadow_150`, sound `12248` (d15, r15, s15) → `+5` lands (`L`).

---

## Step 4: Big Bomb Hit vs. Miss
- **Lands under Bork's 4×4 (Stunned → Enraged):**
  - `L`: `npc_bork_14_cycle_stun01` + `vfx_bork_14_cycle_stun_spotanim01`, `"Oof."`, Smorks apology line (`"That you fault!"`, `"Bork! We sorry! No go!"`, or `"No! Fearless leader!"`), sounds `12249` (r20), `3201` (r20, s20), `12273` (r15), `12758` (r15, s15). No drum beats `L..L+13` (dazed).
  - `L+14`: `npc_bork_enraged_stomp_attack_in01`, `"Bork very angry!!"`.
  - `L+16`: `npc_bork_enraged_stomp_attack01` + `vfx_bork_enraged_stomp_spotanim01`.
  - `L+17, L+20, L+23, L+26`: Arena-wide slams (`tfa_wave_dust_short`, Manhattan delay up to `20`, shadowed by cart; `14–50` off-prayer, `18–33` through Protect from Melee).
  - `L+22`: `npc_bork_enraged_stomp_attack_cycle_and_out01`.
  - `L+29`: Pick random raider; if new target, say `"Bork smash <name> now."` and resume drum at `L+33` (`L+31` if same target).
- **Lands outside Bork's 4×4 (Missed):**
  - `L`: Sounds `12249` + `12250` (d30, r20), leaves ragged fire patch (tile + 2–4 neighbors). If 1 tile off Bork, `25–28` dmg to Bork + `12254`.
  - `L+2`: `"Bork crush now!"` or `"Bork think it stomp time now!"` → `L+5` `npc_bork_enraged_stomp_attack01` → slams `L+6, L+9, L+12, L+15` → end `L+11` → retarget `L+18` → drum `L+21`.

---

## Step 5: Deaths
- **Bork dies first:** `npc_bork_death01` + `vfx_bork_death_spotanim01`, `"Smorks... avenge... Bork."` → `+7` deleted, Smorks yell `"Human die for that!"` and fire every `2` ticks (`endtime 90`) at all raiders from `death + 11`.
- **Smorks die:** `"Uh oh."` + sound `12761` (if Bork dead) or `"No, Smorks fail Bork!"` + `12757` (if Bork alive) → `+2` `vfx_smork_death_explosion_spotanim01`, `vfx_smork_goblins_death_spotanim01` (slot 1), `vfx_smork_tower_death_spotanim01` (slot 2), sound `12251` (r15) → if Bork still alive, `+9` cart deleted, Bork yells `"Bork kill human for that!"` and loops arena-wide enraged gong (`npc_bork_idle_to_enraged_gong_attack_in01` / `npc_bork_enraged_gong_attack01`).
- **Both dead:** `+7` `"Challenge complete: Bork. ..."` → `+3` spawn exit navigator at `(4184, 5599)` facing east.
