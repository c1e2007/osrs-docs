# The Nexus

The central hub spine connecting every stage of The Fractured Archive. Template square `(64, 87)` (Plane `0` for Stage 1 / Guardian, Plane `2` for Atrium visits A1–A3).

---

## Step 0: Post-Guardian Nexus (Plane 0, `K` = Guardian Kill Line)
- **`K`:** Spawn `tfa_nexus_section1_door_west_slightly` at `(4113, 5584)` rot `3` and `tfa_nexus_section1_door_east_slightly` at `(4141, 5584)` rot `1`; re-enable `tfa_exit_large` (`opflags = 0b1`).
- **`K + 3`:** Swap both doors to `_slightly_opened`.
- **`K + 15`:** Spawn `armacus_selles_postguardian` at `(4127, 5577)` facing north (`angle = 1024 instant`, fade-in `255 → 0 / 30` cycles); runs north 2 tiles/tick.
- **`K + 16`:** Spawn 4 `alliance_guardian_of_armadyl_1..6` at `(4126,5574), (4126,5573), (4128,5574), (4128,5573)` facing north (fade-in `30` cycles); run north 2 tiles/tick (`+5` after add).
- **`K + 20`:** Armacus stops at `(4127, 5586)` and says `"Pick a side and get to work!"`.

---

## Step 1: Door & Transition Timing (`O` = Op Tick)
Standard room transition sequence:
- **`O`:** Open `fade_overlay` (`174`) on `overlay_atmosphere`, `clientscript 948(0, 255, 0, 0, 50)` (`30` out of Dreadnoth / through Ocellus door), hide `hpbar_hud:hp`, `clientscript 2249`.
- **`O + 1`:** `minimap_state 2`, `busy = 1`, `minimap_toggle 2`.
- **`O + 2` (Navigator) / `O + 4` (Section Doors & Blade):** Teleport to destination 3×3 arrival box with arrival `face_angle`.
- **Arrival `+1`:** `minimap_state 0`, `clientscript 948(0, 0, 0, 255, 50)`, `minimap_toggle 0`.
- **Arrival `+3`:** `busy = 0`, close `fade_overlay`, re-open `tfa_hud` (`974`).

| Door / NPC | Op Delay | Destination Box `(x, y, plane)` | Arrival Facing |
|---|---|---|---|
| Lobby Door (`4123, 5562`) | `O+3` staging `(4127,5608)`, `O+4` room | `(4126..4128, 5571..5573, 0)` | North (`1024`) |
| Section 1 West (`4113, 5584`) | `O+4` | Ezekiel `(4080..4082, 5534..5536, 0)` | West (`512`) |
| Section 1 East (`4141, 5584`) | `O+4` | Bork `(4170..4172, 5598..5600, 0)` | East (`1536`) |
| Section 2 West (`4113, 5597`) | `O+4` | Moia `(4080..4082, 5662..5664, 0)` | West (`512`) |
| Section 2 East (`4141, 5597`) | `O+4` | Dreadnoth `(4172..4174, 5662..5664, 0)` | East (`1536`) |
| Section 3 West (`4113, 5610`) | `O+4` | Dagon'hai `(4082..4084, 5598..5600, 0)` | West (`512`) |
| Section 3 East (`4141, 5610`) | `O+4` | Xarth `(4172..4174, 5534..5536, 0)` | East (`1536`) |
| Ocellus Door (`4124, 5621`) | `O+1` glide `(4127,5622)`, `O+2` `(4127,5624)` + fade out `30..60`, `O+8` land + fade in `0..30` | Ocellus `(4126..4128, 5635..5637, 1)` | Reset |
| The Blade (`16683`) | `O+4` | Vault `(4127, 5774, 2)` | North (`1024`) |
| Vault Exit Rift (`16690`) | Next 5-tick clock from `O+2` | Lobby `(4128..4130, 5559..5561, 0)` | South (`0`) |

---

## Step 2: Alliance Navigator (`tfa_room_navigator`, Ops `Follow`, `Quick-follow`)
- Spawns **`3` ticks** after every Stage 2–4 boss completion message (fade-in `30` cycles):
  - Ezekiel `(4067, 5535)` W | Bork `(4184, 5599)` E | Moia `(4067, 5663)` W | Dreadnoth `(4184, 5663)` E | Dagon'hai `(4073, 5599)` W | Xarth `(4183, 5535)` E.
- Teleports at **`O + 2`** into the Plane 2 Atrium arrival box:
  - From West (facing East `1536`): A1 `(4114..4116, 5585..5587)`, A2 `(5598..5600)`, A3 `(5611..5613)`.
  - From East (facing West `512`): A1 `(4138..4140, 5585..5587)`, A2 `(5598..5600)`, A3 `(5611..5613)`.

---

## Step 3: Atrium Visits (Plane 2)
- **A1 (after Stage 2):** Section 2 doors open (`4141,5597 r1`, `4113,5597 r3`), Section 3 & Ocellus doors closed; `eva_cashien_sword` `(4127,5597)` S, `armacus_selles` `(4132,5579)` N or `(4120,5582)` E.
- **A2 (after Stage 3):** Section 3 doors open (`4141,5610 r1`, `4113,5610 r3`), `tfa_loot_wheelbarrow` `(4130,5608 r0)`; `eva_cashien` `(4135,5603)` W, `tfa_midraid_supplies_npc` (Quartermaster) `(4129,5609)` S (`"Stock available!"`, `"Shop's open!"`), `tfa_ivy_sophista_noop` `(4127,5613)` S (`"Give them no quarter, pick a side!"`).
- **A3 (after Stage 4):** `tfa_nexus_ocellus_door_open` `(4124,5621 r0)`; `armacus_selles_postguardian` `(4128,5619)` S, `eva_cashien_sword` `(4126,5619)` S, `tfa_ivy_sophista` `(4127,5618)` S (`"The situation is almost under control!"` `+9`, `"Check the vault for danger and let's end this!"` `+13`).
- **Ambient workers:** Temple knights, druids, and Guardians of Armadyl at fixed benches cycling `7319`, `832`, `8444`, `8481`, `827`.

---

## Step 4: Quartermaster Supplies (`tfa_midraid_supplies_npc`)
- **Stock (purchased with Supply Credits earned during the raid):**
  - `1` Alliance log, `1` Leftovers (poor contribution)
  - `6` Saradomin brew(4), `4` Super restore(4), `4` Prayer potion(4), `1` Prayer potion(2)
  - `1` Ranging potion(2), `1` Super combat potion(2)
  - `10` Manta rays, `5` Halibut, `10` Giant krill
