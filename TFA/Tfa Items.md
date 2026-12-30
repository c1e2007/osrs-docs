# Tfa Items

Complete stats, mechanics, item IDs, animations, projectiles, spotanims, and sounds for all five unique rewards from The Fractured Archive.

---

## 1. Obligator (`34715` Charged / `34717` Uncharged)
- **Requirements & Slot:** 85 Attack, two-handed (`Extending chain mace` combat style, `DBTable 78` layout `36`). Tradeable only when uncharged.
- **Charging:** `1` Ascension shard + `20` Nature runes + `20` Death runes = `10` charges.
- **Stats:** `+22` stab, `-8` slash, `+120` crush, `+40` melee strength, `+3` prayer; Def `+16` slash, `+3` magic, `+8` ranged; range `1`.
- **Attack Styles:**
  - **Thrust (Accurate / Aggressive, Crush, `5` ticks):**
    - Hits up to **2 additional targets** on or behind the primary target in a **3Ã—1** line straight ahead (multi-combat only; does not pierce if target prays Protect from Melee).
    - **Multi-roll passive (charged):** Rolls damage twice and keeps the higher roll, plus `+1` extra roll for each of the target's stab/slash defences that exceed its crush defence (up to **4 rolls** total).
    - **Large-target bonus (charged):** `+20%` damage (`6/5`) if 2 of the target's tiles sit in the 3Ã—1 line; `+40%` (`7/5`) if 3 tiles sit in the 3Ã—1 line.
  - **Smash (Aggressive, Crush, `3` ticks):** Single target, standard damage, consumes no charges.
- **Animations (`seq`):**
  - Thrust: `15123` (`TFA_HUMAN_OBLIGATOR_MULTIHIT`, female `15131`), hit delay `1` tick
  - Smash: `15122` (`TFA_HUMAN_OBLIGATOR_ATTACK`)
  - Stances: ready `15118`, walk `15119`, walk back `15120`, run `15121`, block `15133`
- **Spotanims & Sounds:**
  - Thrust graphic: `4423` (`VFX_OBLIGATOR_CHARGED_THRUST_MALE`, slot 1, h0); uncharged `4424`
  - Thrust sounds: `12657` (d11), `12654` (d26), `12655` (d30)
  - Smash sounds: `12652` (d6), `12653` (d30)

---

## 2. Zorya's Tome (`34725` Charged / `34727` Uncharged)
- **Requirements & Slot:** 85 Magic, two-handed (`Powered Book` combat style: Accurate range `7`, Longrange range `9`). Uncharged cannot attack.
- **Stats:** `+45` magic attack, `+15%` magic damage, `+2` prayer; Def `+1` stab, `+5` slash, `+5` crush, `+10` magic; base speed `3` ticks.
- **Base Max Hit:** `floor(Magic / 3) - 10` (`18` at 85 Magic; minimum `1` on landed hit).
- **Special Attack â€” Zorya's Flow (`50%` energy):**
  - `+150%` accuracy and `+60%` damage (`3`-tick speed even while buffed; does not benefit from Longrange `+2` range).
  - On a successful hit (accuracy roll lands), stores **3 buffed attacks** (up to **5** max if cast again while buffed; casting special while buffed stacks to `+300%` accuracy and `+120%` damage).
  - Stored attacks fire every **`2` ticks** instead of `3` with `+150%` accuracy and `+60%` damage, persist through weapon switches for **30 seconds** (refreshed on each use), and are **cleared on teleport**.
- **Animations (`seq`), Projectiles & Sounds:**
  - Cast: `15139` (`TFA_HUMAN_ZORYA_TOME_ATTACK`) + spot `4433` (h0); proj `4427` (`start 30, end 35 + 5d, heights 140/124, slope 25, progress 75`); impact `4429`; sound `12662` (d0).
  - Special: `15140` (`TFA_HUMAN_ZORYA_TOME_SPECIAL_ATTACK`) + spot `4432`; proj `4428`; impacts `4430 / 4431`; sound `12661` (d0).
  - Stances: ready `15135`, walk `15136`, walk back `15137`, run `15138`, block `15141`.

---

## 3. Ascension Crossbows (`34681`)
- **Requirements & Slot:** 80 Ranged, two-handed (`Crossbow` combat style: Accurate `3t` range `6`, Rapid `2t` range `6`, Longrange `3t` range `8`).
- **Stats:** `+34` ranged, `+3` magic; Def `-7` stab, `-5` slash, `+10` magic.
- **Ammo & Bolt Effects:**
  - Fires **Ascension bolts** only (`+53` ranged str; Diamond / Onyx & `(e)` variants `+58` ranged str). Compatible with Dizana's quiver.
  - Enchanted bolt proc rates are **halved**: Diamond `(e)` = **`5%`** (Armour Piercing, up to `115%` max hit); Onyx `(e)` = **`5.5%`** (Life Leech).
- **Alternating Hands:** Remembers last fired hand across target switches (starts with **Right**).
  - **Right shot:** `15116` (`TFA_HUMAN_ASCENSION_CROSSBOW_FIRE_RIGHT_PVN`), proj `start 30, end 32 + 5d`
  - **Left shot:** `15114` (`TFA_HUMAN_ASCENSION_CROSSBOW_FIRE_LEFT_PVN`), proj `start 32, end 30 + 5d`
  - **Projectile params:** `heights 167/146, slope 5, progress 126` (no launch graphic), hit delay `1 + floor(end / 30)`.
  - **Projectile IDs:** Plain `4437`, Onyx `4438`, Diamond `4439`.
  - **Stances & Sound:** ready `15110`, walk `15111`, run `15112`, block `424`; sound `12648` (d0).

---

## 4. Rondache (Shield)
- **Requirements & Slot:** 80 Defence, off-hand shield.
- **Stats:** `+8` melee strength, `-5` magic attack, `-8` ranged attack; Def `+35` stab, `+41` slash, `+38` crush, `+55` ranged, `-6` magic.
- **Passive (Damage Mitigation & Charges):**
  - Reduces every incoming hit by a **flat `2` damage**.
  - Stores prevented damage as charges, up to **`20` charges** max.
- **Special Attack â€” Shield Bash:**
  - Fires **instantly with no attack delay** (like Granite Maul spec).
  - Rolls **crush accuracy**, scaling accuracy bonus with current stored charges.

---

## 5. Horn of Bran
- **Requirements:** 75 Attack, 75 Strength, 84 Prayer (tradeable drop).
- **Effect:** Bring to **King Arthur** at Camelot Castle to trigger a cutscene permanently upgrading **Piety â†’ Zeal**.
- **Zeal Prayer Bonuses:** **`+25%` Attack, `+28%` Strength, `+25%` Defence** (up from Piety's `20% / 23% / 25%`).
