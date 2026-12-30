# Ezekiel

West Stage 2 boss. Template square `(63, 86)`. 9×9 walled arena `(4059..4067, 5531..5539, 0)`. Ezekiel (`tfa_ezekiel`, `16652`) is 3×3.

---

## Step 0: Room Setup & Engage
- **Arrival:** Raiders land on `(4080..4082, 5534..5536, 0)` facing west (`angle = 512`).
- **Entry transporter:** `tfa_boss_teleporter` at `(4073, 5535)` rot `3` — teleports 7 tiles west to `(4066, 5535)` (`+2` ticks, spot `409`, reset facing).
- **Initial spawn:** `tfa_ezekiel` at `(4064, 5536)` (`spawnangle = east`, facing `(4081, 5535)`), wandering within `(4059..4065, 5531..5537)` until engaged.
- **Engage (`A` = first raider lands on `(4066, 5535)`):**
  - First raider in becomes the **Tank** (reassigned to nearest raider with `"Face me!"` if tank dies).
  - `A + 1`: Open boss bar (`base = 3000`, scaled by party), play music **`890`**, face tank.
  - `A + 2`: Overhead intro line (1 of 3): `"You choose to stand against me? Fall then."`, `"To stand against good is to be evil, regardless of reason."`, or `"Your defence of this place ends with me."`.
  - `A + 6`: First melee attack.

---

## Step 1: Master Clock, Movement & Basic Attacks
- **Cycle:** **`Melee → (+5t) Melee → (+5t) Special → (+7t) repeat`** (`+8t` if he had to walk).
- **Movement:** Walks 1 tile/tick (`npc_ezekiel_walk01`) toward tank until edge-on to his 3×3; steps out if tank stands under him; rooted during `S..S+4` and `W+1..W+9`.
- **Melee Cleave (`npc_ezekiel_melee01` `14692`):**
  - Hits every raider on the 16-tile ring around his 3×3 **except 3 safe tiles** directly opposite the tank (mirror tank's ring tile `(2-x, 2-z)` + its 2 side neighbors) AND anyone under his 3×3.
  - Plays `map_anim tfa_wave_dust` (random delay `5–7`) on the 13 hit tiles. Damage: **`0–28`** crush (Protect from Melee halves it).
- **Magic (Tank Out of Reach at `due + 1`):**
  - `sound 12432` (d30, r7, s7) + `npc_ezekiel_magic01` + `ezekiel_magic_attack_vfx01`; every raider gets `ezekiel_magic_attack_impact_vfx01` (slot 2, d30) and takes **`4–21`** `+2` ticks later (`0` through Protect from Magic). Resets melee count.

---

## Step 2: Special — Star Explosion & Animated Swords (`S`)
- **`S`:** `npc_ezekiel_special01` (`14693`), `ezekiel_special_crack_vfx01` (slot 2), reset facing, overhead (`"Divine consequence!"`, `"Divine judgement!"`, or `"Your evil plots end at me!"`), sounds `12454` (r31, s31), `12441` (d90, r31, s31), `12441` (d150, r31, s31).
- **Star Map Anims (clipped to 9×9 arena):** 3 stages (`vfx_ezekiel_star_explosion_spawn01` at `d`, `_marker01` `d+30`, `_explosion01` `d+60`): ring `d = 34`, 3-wide arms `d = 36`, center `+2` `d = 38`, center `+3` `d = 40`.
  - **2 Beats (`S+3` and `S+5`):** `20–34` typeless damage to every raider on a star tile (`S+5` also hits under his 3×3).
- **Animated Swords (`tfa_ezekiel_sword` `16653`, 3×3, `80 HP` charge cap):**
  - Spawn at `S` on arena border (`x = 4056/4068, z = 5528/5540`) in one of 4 layouts: **Cross** (4 swords, 1 col + 1 row, fly together), **3 Rows** (east, 1/tick from north), **3 Columns** (south, 1/tick from west), or **2 Rows** (`z = 5532, 5536`, both ends, fly together).
  - Fade in `255 → 0 / 30`, `headbar 87` (`60 → 0` over `390` cycles = 13t charge clock, sent 14t before each sword's flight).
  - **Charging with Wind Surge:** Landed Wind Surge fills `headbar 42` up to `80` (`hitsplat 23`). Swords never die from damage.
  - **Flight (`S + 14`, +1t per line sword):** `teleport` 12 tiles across with `exact_move` (`0..30` cycles, travel angle), fade out `0 → 255 / 30..60`, ops `0b00000`, flight sound `12458..12461` (r10), delete `+2` ticks. Hits raiders in 3-wide band for **`28–52`**.

---

## Step 3: Sword Hit (Weakened) vs. Miss (Heal)
- **Sword lane hits Ezekiel's SW tile (`W`):**
  - Ezekiel takes `sum(sword_charge + 12..15)` damage (`+1` tick).
  - `npc_ezekiel_idle_to_weaken01`, BAS override `npc_ezekiel_weaken01`, `headbar 85`, `"Agh!"`, sounds `7115` (r10) & `12455` (r20) → `W+1` reset facing + `12398` (r10) → `W+8` `npc_ezekiel_weaken_to_idle01` (clear BAS) → `W+12` resumes cycle from Melee 1.
- **Cross / 2-Row misses completely (`fly + 2`):**
  - `npc_ezekiel_heal01`, spots `ezekiel_heal_glow_vfx01` (slot 0) & `ezekiel_heal_spotanim_vfx01` (slot 2), `"Saradomin, give me strength."`, `headbar 85` → `fly + 4` heals **`10%` of max HP** (`hitsplat 6`) → `heal + 5` resumes cycle.

---

## Step 4: Finale & Death
- At low HP, Ezekiel moves to the center 3×3 cage `(4062, 5534)` for the finale sword patterns until `0` HP.
- On death: completion message `"Challenge complete: Ezekiel. ..."` → `+3` ticks spawn exit navigator at `(4067, 5535)` facing west.
