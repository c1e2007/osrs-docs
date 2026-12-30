# The Dagon'hai

West Stage 4 boss. Template square `(63, 87)`. Three monks — Elder (`tfa_dagonhai_leader`), Monk 1 (`tfa_dagonhai_minion_1`), Monk 2 (`tfa_dagonhai_minion_2`) — plus the Cauldron (`tfa_dagonhai_focus`, "Ritual Stability", `1000 HP`).

---

## Step 0: Room Setup & Intro
- **Arrival:** Raiders land on `(4082..4084, 5598..5600, 0)` facing west.
- **Entry transporter:** `tfa_boss_teleporter` at `(4079, 5599)` rot `3` — teleports 10 tiles west from `(4080, 5599)` to `(4069, 5599)`.
- **Initial spawns:**
  - Elder at `(4057, 5599)`, Monk 1 at `(4058, 5600)`, Monk 2 at `(4058, 5598)` (all facing west); Cauldron at `(4064, 5598)` facing south.
  - Music: Song **`889`**.
- **Pre-crossing dialogue:** `+14` ticks Elder `"Ah, the Book of Life and Death."` → `+6` Monk 1 `"What does it do?"` → `+7` Monk 2 `"Gives us power, of course!"`.

---

## Step 1: Shared Shield, Stability & Imp Rifts
- **Shared Shield:** All three monks share one shield pool (`640` at 1–2 players, `930` at 3, scaled by party; headbar `5`, shield hitsplat `19`).
- **Shield Break (breaks 1–4):**
  - Cauldron loses **`200`** of its `1000` stability (splat `20`, bar `-200`).
  - All three monks play `heal_casting` (h120), refill shield to full, one says `"The power of Zamorak protects us!"`.
  - Spawn 2 `tfa_dagonhai_rift` (healthbar `2`) facing the cauldron → spawn 2 `tfa_dagonhai_demon` (imps) at **`+8, +11, +14`** ticks → rifts fade (`0 → 255` over `30` cycles) at `+17` and delete at `+19`.
- **Imps (`tfa_dagonhai_demon`):**
  - Spawn line `"For the masters!"` or `"Chaos reign!"` + `sound_area 314` (r10, s1).
  - Chase a raider, attack every `4` ticks (`leagues_6_thrall_imp_melee_attack_silent`, `0–39` dmg). After 2 swings, reset facing, disable ops, play `leagues_6_thrall_imp_melee_despawn_vfx_spotanim` + `_despawn_silent`, delete `+5` ticks.
  - If killed by a player: killer receives `vfx_dagonhai_demon_buff_player_spotanim_01` (slot 1).
- **Fifth shield break:** Triggers the kill phase (Step 6).

---

## Step 2: 50-Tick Master Cycle (`t0` = First Crossing `+20`)
Repeats every **50 ticks**:
- **`t0 + 0`:** Elder begins elemental channel (Step 3).
- **`t0 + 13`:** Active book monk (Monk 1 on even cycles, Monk 2 on odd) plays `search_books_end_0n`, says `"What have we here?"`.
- **`t0 + 16`:** Monk throws a god book (Step 4).
- **`t0 + 20`:** Book flies to catcher or cauldron; **`t0 + 21`** god attack fires (Step 5).
- **`t0 + 23`:** Cauldron moves to next corner of `(4063,5599) → (4066,5599) → (4066,5597) → (4063,5597)` (1 tile every `2` ticks).
- **`t0 + 25`:** The other monk begins an elemental channel (Step 3).
- *Idle behavior:* Between throws, monks stand at shelves playing `npc_dagonhai_search_books_idle_0n` facing away (`angles 1024 / 1792`).

---

## Step 3: Elemental Channels
- Picks a random element (Air `"I'll focus the winds!"`, Water `"I'll guide the flow!"`, Earth `"I'll strengthen the bond!"`, Fire `"I'll feed the flames!"`).
- Loops `npc_dagonhai_charge_cauldron_idle_0n` + `vfx_dagonhai_charge_cauldron_idle_0n_<element>` (slot 2) facing the cauldron.
- **Interrupt:** A player spell of the matching element landing on the channeller interrupts it (`charge_cauldron_interrupted_0n`, `"Argh!"`, `stunned_2cycle` slot 2 every `2` ticks for `11` ticks).
- **Uninterrupted (`18` ticks):** Completes (`charge_cauldron_end_0n` + `_end_0n_<element>`, `"Ever closer to ultimate power!"`), adds **`+25`** to Ritual meter (enrages at `100`).

---

## Step 4: Book Throws & Lane Catching
- Cycles gods in fixed order: **Zamorak → Bandos → Saradomin**.
- **`t0 + 16`:** `throw_book_<god>_0n` + `vfx_dagonhai_throw_book_<god>_0n` (slot 2) facing cauldron + god quote (`"Zamorak fuels us!"`, `"Bandosian strength, feed the flame!"`, `"Saradominist zeal, feed the flame!"`). Paints floor lane (`vfx_dagonhai_throw_book_floor_saradomin_<way>_01`) from monk to cauldron center.
- **`t0 + 20`:**
  - **Raider on lane:** Catches book (`vfx_dagonhai_throw_book_projectile_<god>_01`, `st 0, et 30, angle 16, progress 64, heights 160/140`), impact `_impact_<god>_01` (slot 2, d30), monk says `"Curse you!"`.
  - **Uncaught:** Flies into cauldron (`heights 160/50`), plays `npc_dagonhai_cauldron_attack_0k_<god>` + graphic (d30), adds **`+25`** to Ritual meter.

---

## Step 5: God Attacks & Elder Basic Attacks
Origin is the catcher's tile (if caught) or cauldron center (if uncaught):
- **Zamorak:** Catcher takes `23–27` (`cauldron_attack_zamorak_aoe_attack_01` slot 2) + Burn (`hitsplat 74`, `3` dmg every `4` ticks ×5). Fires `cauldron_attack_zamorak_projanim_01` (`st 0, angle 45, heights 140/0, et 90/150`) to each raider's tile + 1 neighbor, leaving `aoe_idle_00/02` pools (`aoe_attack_01` + `sound_area 9206` r3 on land).
- **Bandos:** Catcher takes `51` (`bandos_aoe_attack_01` slot 4). Expanding square shockwave ring from origin (Chebyshev radius `k = 1..8`, delay `30k`), hitting raiders for `23–29`.
- **Saradomin:** 27 lightning strike tiles (each raider's tile + random, `saradomin_damage_telegraph_150` + `_damage_lightning` d121–126, `0–13` dmg) and 6 healing tiles (`heal_telegraph_180` + `heal_lightning` d151–156, heals `13`; catcher also healed `13`).
- **Elder Basic Attacks (every `5` ticks when not channelling/stunned):**
  - Ranged (`npc_dagonhai_attack_ranged_01` + `vfx_...` slot 2, proj `vfx_projanim_dagonhai_attack_ranged_01`, impact `vfx_hitanim_...` slot 2) or Magic (`attack_magic_01` + `vfx_...`, proj `watersurge_travel`), `st 60, et 150, angle 0, progress 80, heights 188/124`, lands `+5` ticks, `0–30` dmg (`0` if prayed). Hits target + adjacent raiders.

---

## Step 6: Kill Sequence (5th Shield Break) & Enrage (Ritual 100)
- **5th Shield Break (`K`):** All 3 monks heal and transform to `_unshielded` (`7–10 HP`, healthbar `16`), ops enabled, monks yell `"AAARRGGH!"`, Elder `"You incompetent fools!"`. Cauldron plays `cauldron_attack_01_zamorak` + `cauldron_dust_explosion` (slot 1, d25), fades over `20` cycles, deletes `K+3`. Each monk dies in 1 hit (`death_0n`, ops `0b00000`, delete `+6`); completion message `+6` after last monk; navigator spawns `(4073, 5599)` `+3` later.
- **Enrage (`E` = Ritual 100):** All 3 transform to `_unshielded`; cauldron plays `cauldron_attack_04_guthix_01` → `E+1` `"Life and death, at our command!"`, `"Guthix's power, now Zamorak's!"`, `"The tome's power is ours!"`, `vfx_dagonhai_cauldron_unlock_book` west (`4` cycles/tile) → `E+2` Book of Life and Death opens at `(4049, 5597)` + Bandos ring → `E+4` `"No survivors!"` → from `E+6` every `5` ticks Elder casts `attack_magic_guthix_04` (`sound_area 12327` r10 s5) + monks cast `attack_magic_02/03` `+1t` later, hitting every raider with 2 bolts of `15–22`.
