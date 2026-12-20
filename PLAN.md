# Ironfront Ages — design and plan

An original lane-battle game inspired by Age of War (2007 Flash). Single file: `index.html` (canvas, no assets, no dependencies).

## Research notes (Haiku agent, mostly unverified)
Side view, your base left vs enemy base right. Click to train units that march and fight automatically; gold from kills; turrets on base slots; an area special with cooldown; XP from kills to evolve through ages. Exact numbers were not verifiable, so all numbers here are our own and tuned by playtest.

## Decisions (from your answers)
- Theme: original eras, own names and units (not copying the original).
- Features: base turrets + per-era special, XP evolution, sound + pause/speed, difficulty select + saved results.
- Art: clean vector shapes drawn on canvas.
- Length: one battle, about 10-15 minutes.

## Design
**Eras (4):** Ember Age (tribal) → Iron Age (castle) → Powder Age (muskets/cannons) → Volt Age (energy/mech).
**Units per era (3 each):** fast cheap melee, ranged, heavy tank. Costs, HP, damage, range, speed in one data table.
**Economy:** starting gold, gold per kill (unit cost-based), small passive trickle. XP per kill. Evolve button unlocks at an XP threshold; evolving heals the base slightly and unlocks the next era's units, turrets and special.
**Turrets:** 3 slots on the base (slot 2 and 3 bought with gold). Each era has 2 turret types; sell for 50%.
**Special:** one per era (e.g. meteor rain, arrow storm, bombardment, orbital beam), area damage, 40 s cooldown.
**Enemy AI:** timer-based spawning with a budget that scales over time; picks counters to your last units; evolves on a schedule. Difficulty changes income, spawn rate and base HP.
**Combat:** units stop to attack the first enemy in range, queue behind allies; training queue with max 5 pending; base HP 1000 each.
**UI:** top bar (gold, XP, base HP bars, pause, 1x/2x speed, mute); bottom bar (unit buttons with cost, turret/sell menu, special, evolve). Mouse plus hotkeys 1-3, Q, E, Space.
**Soundtrack:** your file `Age of War - Theme Soundtrack_320k.mp3` (in this folder, 4.4 MB) plays as looping background music, started on the first click (browsers block autoplay), with a music volume/mute control. `index.html` references it by relative path, so keep both files together in the folder. (Embedding it inside the HTML is possible but would grow the file to about 6 MB.)
**Sound effects:** Web Audio synthesized hits, spawn, evolve, special. **Saves:** localStorage for best time and wins per difficulty.
**Screens:** title with difficulty select → battle → win/lose with stats and retry.

## Build steps
1. Skeleton: canvas, game loop with fixed timestep, pause/speed, resize.
2. Data tables for eras, units, turrets, specials.
3. Units, movement, combat, base damage, win/lose.
4. Economy, training queue, XP, evolution.
5. Turrets and specials.
6. Enemy AI and difficulty scaling.
7. UI, title and end screens, sound, saves.
8. Playtest in the browser, balance for a 10-15 minute match.
9. Independent Opus review (per your standing rule), fix real findings, then present.
