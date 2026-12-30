# The Vault

Reward room after defeating Ocellus. Template square `(64, 90)`, plane `2`. Coordinates below are local to the template square.

---

## Step 0: Room Arrival & Environment (`A` = Arrival Tick)
- **Arrival tile:** Each raider lands at local `(31, 14)` — world `(4127, 5774, 2)` — facing north.
- **Music:** Song `147`.
- **Timer HUD:** Frozen at the raid's final total via `clientscript 10036 (totalTicks, 1)`.
- **Static objects:**
  - `tfa_vault_scoreboard` ("Merit scroll") at `(33, 18)` rot `1`, shape `10`.
  - `tfa_vault_exit` ("Rift") at `(31, 13)` rot `0`, shape `10`.
- **8 Reward Chests (`tfa_rewards_chest_vault_1..8_closed`):**
  - Multi-NPC controlled by varbit **`16433`** (`tfa_vault_own_chest`, set to each raider's party slot `1..8`): chest `N` displays `_closed_mine` to the raider with varbit `N`, and `_closed_notmine` to everyone else.
  - All 8 chests face center `(31, 40)`:
    - Chest 1: `(28, 33)` | Chest 2: `(34, 33)` | Chest 3: `(25, 36)` | Chest 4: `(37, 36)`
    - Chest 5: `(24, 40)` | Chest 6: `(38, 40)` | Chest 7: `(25, 43)` | Chest 8: `(37, 43)`
- **Ambient NPCs:** 5 `tfa_butterfly01` at `(35, 35)`, `(34, 40)`, `(27, 34)`, `(31, 37)`, `(21, 47)` (wander range `10`).
- **Tick `A + 2`:** Re-open `tfa_hud`.
- **Tick `A + 9`:** Spawn two `tfa_brazier_guthixloot01_fire01` (shape `22`) at `(35, 45)` rot `0` and `(27, 45)` rot `2`.

---

## Step 1: Opening a Chest & Loot Interface
- Only the chest matching the player's party slot (`varbit 16433`) can be opened.
- **Tick `L + 1`:** Player faces their chest and plays `human_tfa_small_chest_open`.
- **Tick `L + 2`:** Chest transforms to `tfa_rewards_chest_vault_N_open` ("Rift", op `Search`), plays `chest_guthixian02_open01`, enables ops `0b11111`, opens loot interface **`tfa_chests` (`973`)** backed by inventory `tfa_chests` (size `6`: item grid, `Take-all`, `Bank-all`, `Discard-all`).
  - **Loot rolls:** 3 rolls on the standard table + tertiary checks (Archivist's folio (inert), the four fragments, elite clue) + unique chest roll on platform if triggered.
- **First chest opened `+5` ticks:** Spawn exit **`tfa_vault_exit_small`** ("Rift", 3×3, ops `Leave`, `Quick-leave`) at `(30, 36)` facing north (`angle = 1024, instant = true`), fading in via transparency `255 → 0` over `90` cycles.

---

## Step 2: Leaving the Vault
- Clicking `Leave` / `Quick-leave` on `tfa_vault_exit_small` banks any unclaimed loot and teleports the player `2` ticks later to the raid lobby around `(4129..4130, 5559..5561, 0)`.

---

## Step 3: Chest NPC IDs & Complete Loot Tables
- **Standard Chest NPC IDs:** `16733` (closed, mine — `Open`), `16735` (opened Rift, mine — `Search`), `16732` (closed, not mine), `16734` (opened Rift, not mine).
- **Unique Chest NPC IDs (northern platform):** `16730` (closed — `Open`), `16731` (opened — `Search`).
- **Uniques (1 item from unique chest):** Horn of Bran, Rondache, Zorya's tome (uncharged), Ascension crossbows, Obligator (uncharged).
- **Standard Loot (3 rolls; 1 roll can roll 5x quantity):**
  - *Weapons/Armour:* Battlestaff (`34–36`), Dragon platelegs (`1`), Dragon plateskirt (`1`), Rune kiteshield (`6`).
  - *Runes:* Nature (`311–342`), Astral (`303–358`), Blood (`302–321`), Soul (`310–342`), Earth (`3063–3351`).
  - *Herbs/Seeds:* Grimy harralander (`60–64`), Grimy ranarr (`18–19`), Grimy toadflax (`24–28`), Snapdragon seed (`3`), Kwuarm seed (`7`), Snape grass seed (`7`), Yew seed (`4`).
  - *Ores/Gems:* Iron ore (`859–887`), Adamantite ore (`61–67`), Runite ore (`25–26`), Sapphire/Emerald/Ruby/Diamond (`24–25` each).
  - *Other:* Ascension shards (`75–78`), Desiccated page (`31–33`), Aether catalyst (`182–189`), Pure essence (`1427–1630`), Mahogany logs (`140–145`), Onyx bolt tips (`50–58`), Dragon arrowtips (`351–367`), Earth orb (`68–71`), Raw shark (`81–89`), Wine of Zamorak (`32–34`).
- **Tertiary:** Archivist's folio (inert), Fragment of whispering wind / deep water / living earth / burning fire, Clue scroll (elite).
- **Poor Performance Junk:** `1` Cabbage.
