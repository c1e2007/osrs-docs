# Ocellus

Every phase, tick offset, tile coordinate, object ID, NPC ID, animation, spotanim, sound, and damage range needed to build Ocellus 1:1.

---

## Step 0: Arena Setup, Scaling & Ready-Up
- **Arena center:** `(4127, 5673, plane 1)` (4 quadrants around center; 4 corners at `(4118,5664)`, `(4118,5682)`, `(4136,5664)`, `(4136,5682)`).
- **Pre-fight NPC:** Spawn `16673` (Ocellus, 3×3, ops `Talk-to`, `Proceed`) at `(4135, 5614, 1)`.
- **Ready-up:** Each player clicking `Proceed` prints `"N/<size> party members are now ready."` and `"The challenge will begin once everyone else in your party has entered the arena and is either ready or 2 minutes have passed since the first ready up."` Start only when all entered members are ready (or 2 min elapses).
- **Party HP scaling:** `scale = { 1: 1.0, 2: 1.0, 3: 1.45, 4: 1.87, 5: 2.29 }`, rounded to nearest 10 (`P1 base = 2500`, `P2 base = 5250`, or `980 + 2210 * players` for P2).
- **Defence drain floor:** `60%` of base Defence (`P1: 129/215`, `P3: 150/250`). **The Blade (`16676`) has no floor.**
- **Boss HP varbits:** `6099` (current HP), `6100` (max HP).

---

## Step 1: Phase 1 — Corners, Cracks & Center Beats (`NPC 16674`)
- **Stats:** `16674` (3×3, `Attack`), Def `215` (`stab 150, slash 95, crush 60, magic 100, range 135`). Holds **Protect from Melee** overhead (`sprite 440, frame 0`) while walking.
- **Walk & Volleys:**
  - Starts walking `4` ticks after spawn (`p1Walk = 14805`, `p1Idle = 14804`).
  - Fires an elemental volley every **`5` ticks** (`p1VolleyStart = 14806`, `p1VolleyEnd = 14807`):
    - **Fire:** boss spot `4231`, proj `4232` (`startH 578, endH 124, slope 40`), impact `4233`.
    - **Water:** boss spot `4228`, proj `4229` (`startH 578, endH 124, slope 40`), impact `4230`.
    - Lands in `3` ticks if within `4` tiles, else `4` ticks. Damage: **`1–25`** (0 if prayed correctly). `14/65` chance to switch element.
- **Corner Cycle** (on arriving at one of the 4 corners; next corner weights: anticlockwise `10`, clockwise `3`, across `6`):
  - Corner pads: `62894` (ground) & `62895` (game, anim `10772`).
  - Charge starts `6` ticks after arriving (`p1Charge = 14809`, spot `4260` every `2` ticks from `+5` to `+18`).
  - Spawns **`7` crack lines** (`cornerLineLength = 9`), `1` every **`2` ticks**. Each line closes **`5` ticks** later (`sound 12512/12513`).
    - Straight crack GFX: start `4236–4239`, mid `4240/4242/4244/4246`, end `4241/4243/4245/4247`.
    - Diagonal crack GFX: start `4248–4251`, mid `4252/4254/4256/4258`, end `4253/4255/4257/4259`.
    - **Blocking:** Standing on a crack when it closes blocks it and heals the player **`9–16` HP**. Unblocked lines add `+2` to Ocellus's meter (max `96`) and heal him `2`.
  - `+15` ticks: overhead shout (3t): `"Pointless..."`, `"You... fail..."`, or `"Unworthy..."`.
  - `+18` ticks: `p1Explode = 14811`, boss spot `4261`, floor GFX `4262–4265`.
  - `+19` ticks: blast hits within radius `2` for **`28–30`** damage.
  - `+21` ticks: walks to next corner.
- **Center Beats (at `66%` and `25%` HP):**
  - Teleports out (`p1TeleportOut = 14812`, spot `4266`), lands center `(4127,5673)` `4` ticks later (`p1TeleportIn = 14813`, spot `4267`).
  - **`4` beats** starting `+8` ticks, every **`8` ticks** (`beatLineLength = 6`). Each beat spawns 2 lines (closing at `+4` and `+6`), charge GFX at `+4`, explode at `+6`.
  - `+2` ticks after last explode: overhead `"Death... awaits..."` (4t), heals `4–8`.
  - `+3` ticks after shout: strike projectile `4235` hits for **`17–19`** (+1 extra shot per `24` meter).
  - `+9` ticks after shout: resumes walking & volleys.
- **P1 → P2 Transition (0 HP):**
  - Overhead `"You... will disappear..."`.
  - Teleport out (`14812`) → `+3` ticks teleport in (`14813`) → `+2` ticks shield-break (`p1Transformation = 14814`, spot `4268`) → `+7` ticks transform `16674 → 16675` (`p2Transformation = 14837`). Total **12 ticks**.

---

## Step 2: Phase 2 — Portals, Walls & The Blade (`NPC 16675` + `16676`)
- **Tick 2:** Spawn portal walls dividing the 4 quadrants: `62684` (inactive) and `62685` (active), looping anim `14830`.
- **Tick 7:** Spawn **The Blade** (`16676`, 3×3, `Attack`, Def `250`, no def-drain floor) at `(4127, 5673, 1)` + sword repair GFX `4304` every `3` ticks.
- **3 Wall Volley Windows (real ticks `11, 48, 85`):**
  - **`5` volleys per window**, every `5` ticks (`+0, +5, +10, +15, +20`), each firing `4` ticks after lighting (`portalProjectile = 4269`, `startH 100, endH 100, slope 127`, `6` client cycles/tile).
  - **Gap patterns** `(vertical, horizontal)` distance from center (5 per group, 15 total):
    - Group 1: `(1,1) (3,1) (1,3) (1,1) (2,2)`
    - Group 2: `(2,2) (2,3) (1,4) (2,2) (2,4)`
    - Group 3: `(1,0) (1,3) (1,5) (3,3) (2,2)`
  - Line damage: **`19–25`** (running through on the tick it crosses skips it).
- **Pool & Portal Rotations (ticks `34, 71`):**
  - `13` pools (`p2Pool = 4270`, **`3–5`** dmg).
  - Closed wall telegraph at `+3` (`37, 74`); safe portals open `+5` to `+12` (`39–46`, `76–83`; GFX `4271/4272/4273`).
  - Sword discharges at ticks **`41, 78, 109`** (spot `4305`, sound `4428`).
- **P2 → P3 Transition:**
  - Tick **`108`:** Sword drops (`62706`, anim `14873`, spot `4280` + `4388`, sound `444`), overhead `"This... is enough..."`.
  - Tick **`112`:** Floor cracks appear (`62703/62704`).
  - Tick **`116`:** Transform `16675 → 16677` (`p2ToP3Part1 = 14878`, `p2ToP3Part2 = 14881`, spots `4282/4283`).
  - Tick **`120`:** Gap walls/stones open.

---

## Step 3: Phase 3 — Attack Chain, Specials, Rifts, Stones & Censers (`NPC 16677`)
- **Stats:** `16677` (3×3, `Attack`), Def `250` (`stab 150, slash 100, crush 30, magic 200, range 250`).
- **Basic Attack Chain (event-driven, not a fixed clock):**
  - First move at `+4` ticks.
  - **1 Set:** Basic melee swing (`14842`) → `+3t` Basic melee swing (`14842`) → `+3t` **Shadow Slash** (`14846`, spot `4335`, 3-wide band snapped to 8 directions, telegraphed `1t` before anim, lands `+1t` after anim for **`25–28`** dmg) → `+4t` next set.
  - **Melee chip:** Hits **`1–7`** through Protect from Melee (`12–19` off-prayer).
  - **Out of melee range:** Fires purple magic (`14851`, lands `+2t`, `20–26` dmg), next move `+6t`.
  - **Every 2 sets → 1 Special:** Alternates **Spin** with **Untether / Insolence** (Q1 starts with Untether; Q2–Q4 start with Insolence).
- **Special A — Spin (`14869 / 14870 / 14871`):**
  - `+1t`: opening melee (`0` through Protect Melee, `0–18` off-prayer).
  - Saws cut at **`5 + 3i`** ticks (`i = 0, 1, ...`), spot `4326` (last `4327`) shown `2t` before cut. Damage: **`15–27`** (0 if prayer-flicked).
  - Missing a flick severs protection prayers (`"Ocellus disrupts your concentration, severing your prayer!"` + `1t` lockout).
  - Falling rubble (`4346` / `62702`, `6–11` dmg) drops during spin (`+3t` in Q1, `+6t` later, lands `+5t` later).
  - After 1st & 3rd spin of a quadrant: overhead (`"The void... will take you..."`, `"Await... the void..."`, or `"Your panic... is futile..."`) → `+3t` spawns **Void Vine (`16681`, `44 HP`)** rooting target (`"You've been rooted in place!"`, spots `4290/4291/4292`).
- **Special B — Insolence (`14848`):**
  - Overhead `"Insolence..."`; 3 superior slashes at **`+2, +7, +12`** (spot `4336`, 3-wide band), each lands `+3t` later for **`38–46`** dmg, leaves `62703` cracks for `16t`. Resumes chain at `+20t`.
- **Special C — Untether (`14857 / 14858 / 14861 / 14862`):**
  - Pool waves (`4270`) at **`+6, +10, +14, +18`**.
  - Magic hits (`4297` proj, `4293` impact, `20–28` dmg, `0` with Protect Magic) at **`+10, +14, +18, +22`**.
  - `+18`: unleash VFX (`4321`); `+25`: arena erupts (`4317–4320`, no dmg).
  - **`+29`: Slam (`34–39` dmg)** — hits anyone **NOT under Ocellus's 3×3** at end of `+28`.
  - **`+30`: Aftershock (`18–41` dmg)** — hits anyone **STILL under Ocellus** at end of `+29`.
  - `+31`: Obliteration (triggers quadrant collapse if at HP floor); `+37`: resumes swings if not collapsing.
- **Void Bombs & Void Rifts:**
  - **Void Bombs:** Overhead spot `4302` (`-5t`) → `4299` (`-4t`) → floor `4299` (`-2t`) → drops `62701` (`6–11` dmg, `6–7` every `2t` while standing on it).
  - **Void Rifts (`44 HP`, detonate after `30t` for `39–41` dmg):**
    - Q1: **Void Siphon (`16679`)** — first at `91t` into P3, then every `48t` (heals boss `12–14` every `4t`; killing heals killer `22`).
    - Q2: **Void Augmenter (`16680`)** — first `20t` after break, then every `48t` (killing boosts melee `+17`, ranged/magic `+13`).
    - Q3: **Void Rift (`16678`)** — first `20t` after break, then every `48t`.
    - Q4 (final): **Void Rift (`16678`)**, growing **`2 → 3 → 4 → 5`**, first `80t` after break, then every `60t`.
- **Quadrant Collapse (`75% / 50% / 25%` HP) & Stepping-Stone Jumps:**
  - Anims `14859 / 14860`, spots `4331–4334`, expanding bursts `4390–4393` every `2t`.
  - Quarter break objects: `62929–62932` (anims `15038–15045`) → broken `62933–62936` (`15046–15049`).
  - **Jumping across:** Players click **Gap** (`62686–62690`, `Jump` op1) across stepping stones (`62937–62948`, anim `15030`) using player anim **`12196`** (`HUMAN_YAMA_SHORTJUMP01`) with a `27`-cycle exact move per hop.
- **Censers (1 per corner, `Interact` op1, anims `14833/14835`):**
  - Bandosian `62693/62694` (`4138,5684`), Armadylean `62695/62696` (`4116,5662`), Ancient `62697/62698` (`4116,5684`, `+50` spec up to 100), Saradomin `62699/62700` (`4138,5662`, `+50` HP overheal & `+50` prayer).

---

## Step 4: Final Quadrant Loop, Death & Reward Room
- **Final Quadrant (`<25%` HP) 60-tick loop:** Deflect (`14863–14865`, spot `4322`) → 3-style Hybrid (`14844`, spots `4328/4329/4330`, `5–10` on-prayer) → Soul Fragments (`14855/14856`, spots `4309–4314`, `"Ocellus manipulates your lifeforce!"`) → second Hybrid.
- **Death:** `p3Death = 14872`, spots `4274 / 4275 / 4276`. Spawn **The Blade (`16683`, `Commune`, `Travel`)** → teleports party to reward room (`plane 2`: Chest `16732`, Reward Rifts `16734/16735` `Search`, Exit Rift `16690` `Leave`).

---

## Step 5: Pre-Fight Dialogue (`NPC 16673`)
- Player: *"You... Who are you? And how did you get in here?"*
- Ocellus: *"Human... You stand before Ocellus... Chosen... of Guthix..."*
- Player: *"You serve Guthix?"*
- Ocellus: *"Yes... He charged me... to guard the source of his power... But his enemies approach... They are not worthy of it..."*
- Player: *"Well, then we're on the same side. I'm part of an alliance defending this place. The danger is mostly gone though. We held off the attackers."*
- Ocellus: *"No... Your alliance... is false... Armadyl... Saradomin... They are no better... than the rest... They are not worthy... of this power..."*
- Player: *"We don't want it! We just want to keep this place safe!"*
- Ocellus: *"Wrong... Many try... but none can resist... You will try to take it... His blade..."*
- Ocellus: *"There is only one solution... Only Guthix himself is worthy... but he is long gone..."*
- Ocellus: *"To keep his power safe... I will take his place..."*
- Ocellus: *"The time has come... for ascension."*
- Menu: *"Are you ready for the final challenge?"* -> **Yes.** / **No.**
