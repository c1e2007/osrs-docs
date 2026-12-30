# Xarth

East Stage 4 boss. Template square `(65, 86)`. Xarth is 3×3 and stationary at `(4190, 5534, 0)` — local `(30, 30)`. All relative offsets below are from Xarth's south-west tile `(0, 0)`.

---

## Step 0: Room Setup & Engage
- **Arrival:** Raiders arrive west of the arena at `(4172..4174, 5534..5536, 0)` facing east.
- **Entry transporter:** `tfa_boss_teleporter` at `(4178, 5535)` rot `1` — teleports 6 tiles east to `(4184, 5535)` (sprite `409`).
- **Initial spawns:**
  - `tfa_xarth` at `(0, 0)` (`spawnangle = west`, facing `(4173, 5535)`), with `invisible_type8_blocking` on all 9 tiles.
  - 3 pillars, each a `tfa_xarth_rubble_npc` (2×2, no ops) on its loc:
    - East: `tfa_xarth_rubble_2` at `(6, 2)`
    - North: `tfa_xarth_rubble_1` at `(3, 6)`
    - South: `tfa_xarth_rubble_1` at `(3, -4)`
- **Engage:** Triggered when the first raider crosses the transporter. Play music **`896`**, show boss HP bar (`base = 2600`, scaled by party), face the raider. First attack starts **`6` ticks** later (`C = engage + 6`).

---

## Step 1: Phase 1 — Pillar Cycles (3 Cycles of 31 Ticks)
Repeat 3 times (once per pillar), starting at `C`:

- **`C, C+4, C+8, C+12, C+16` (Fireballs):**
  - Anim `xarth_attack_magic_01`, facing target.
  - Projectile `luc2_undead_demon_fireball_proj_big` (`start 30, end 90, angle 0, progress 160, heights 470/120`).
  - Lands `+3` ticks: `luc2_undead_demon_fireball_impact` (slot 2, height `124`), damage **`0–27`** (`30%` chip `1–8` through Protect from Magic), plus **Burn** (`hitsplat 74`, 6 beats every `4` ticks; each fireball hit adds `+1` stack up to max `5`, then decays back to `1`).
  - *Melee override:* If a target stands adjacent in an attack slot, use `xarth_attack_melee_01` + `luc2_undead_demon_melee_spot` (slot 2), damage `0–30` (`0` through Protect from Melee).
- **`C + 20` (Stun + AoE Debris):**
  - Anim `xarth_attack_aoe_01`; sounds `9221` (d33), `9335` (d3), `9215` (d36) r15 at center.
  - Every raider receives `vfx_xarth_aoe_stunanim_01` and is bound for **`3` ticks** (free at `C+23`).
  - Target each raider's tile + 1 random adjacent tile (deduplicated): projectile `vfx_xarth_aoe_projanim_01` from center (`60/120, angle 30, progress 128, heights 470/0`), `gargboss_debris_shadow_90` (d30), `vfx_xarth_aoe_hitanim_01` (d120).
- **`C + 23` (Flame Blast):**
  - Anim `xarth_attack_flame_blast_01` (d30) + `vfx_xarth_attack_flame_blast_01` (slot 5, d30); sounds `9224` (d30), `9210` (d3), `9215` (d36), `9259` (d39) r15.
  - Hits every raider **not** line-of-sight hidden behind a pillar for heavy damage (`30–60`) + Burn.
- **`C + 24`:** AoE lands (`sound 9240` r4 on each tile, `15–40` dmg).
- **`C + 26` (Pillar Collapse):**
  - The pillar raiders hid behind is destroyed: delete `tfa_xarth_rubble_npc`, spawn `tfa_xarth_rubble_npc_destroyed` with `loc_xarth_rubble_collapse_01` + `vfx_xarth_rubble_collapse_01` (showing a `100` hit splat and its bar emptying) (`sound 10579` r15 s15 at center), swap loc to `invisible_type8_nonblocking` → `invisible_type8_blockrange_size2`.
- **`C + 29`:** Delete destroyed rubble NPC, set loc to `invisible_type8_nonblocking`. Next cycle starts at `C + 31`.

---

## Step 2: Phase 2 — Arena Fire & Corpse Volleys (`D` = 3rd Pillar Fall)
- **Tick `D` (Fire Wave):**
  - `vfx_vmq4_ennius_fire_explosion` on every open tile within 7 tiles of Xarth's 3×3 (`delay = ring 1..7`, `40–50` dmg + Burn if inside).
  - Spawn 8 random `tfa_xarth_arenafire` tiles (stay until death; stepping on one sets player alight).
  - Spawn 8 corpse piles `tfa_xarth01_corpse_pile_fire01..08` at `(1,12), (10,2), (1,-9), (-10,2), (-10,9), (10,9), (10,-11), (-11,-10)`.
- **Ticks `D + 7` and `D + 11`:** Ranged attacks (see below).
- **21-Tick Loop starting at `M = D + 15`:**
  - **Corpse Fireballs (`M`, then `+2` ticks each):** Fire `max(min(living, 2), (living + 1) / 2)` fireballs (`xarth_attack_magic_01`, `luc2_undead_demon_fireball_proj_big` `30/90, heights 470/50`) at tiles 8 away from center. `+3` ticks later a **`tfa_xarth_corpse`** ("Corpse", `62 HP`) rises on each tile.
  - **4 Ranged Attacks (last fireball `+3`, then every `4` ticks):** `xarth_attack_ranged_01` + `vfx_xarth_attack_ranged_spotanim_01` (slot 2), projectile `vfx_xarth_attack_ranged_projectile_01` (`60/120, angle 10, progress 200, heights 470/120`), lands `+4` ticks with `vfx_xarth_attack_ranged_hitanim_01` (slot 2), `0–30` dmg (`0` through Protect from Missiles).
  - **`M + 12`:** Spawn 3 more random `tfa_xarth_arenafire` tiles.

---

## Step 3: Corpses (`tfa_xarth_corpse`, `62 HP`)
- Spawns facing Xarth's center with looping `vfx_xarth_corpse_walk_fire_01` (slot 2) and fade-in (`transparency 255 → 0` over `30` cycles).
- Walks 1 tile/tick toward Xarth until frozen or killed.
- **On death:** `xarth_corpse_death_01`, `vfx_xarth_corpse_death_01`, `vfx_xarth_corpse_walk_doused_01` (slot 2); delete `+4` ticks later.
- **If it reaches Xarth:** Absorbed — `vfx_xarth_absorb_corpse_fire_01` + heals Xarth for its remaining HP, `vfx_xarth_corpse_absorbed_01` (slot 2), `xarth_corpse_absorbed_01`, remove ops/bar, delete `+2` ticks later.

---

## Step 4: Death (`K` = Kill Tick)
- **`K`:** `xarth_death_01`, `vfx_xarth_death_01`, reset facing, disable ops.
- **`K + 6`:** Print `"Challenge complete: Xarth. ..."`, delete Xarth and all corpses, set his 9 tiles to `invisible_type8_nonblocking`.
- **`K + 9`:** Spawn exit navigator at `(4183, 5535)` facing east.
