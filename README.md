# TIDEBREAK

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/septiadini1996-sudo/tidebreak-causeway/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/septiadini1996-sudo/tidebreak-causeway/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

An entry to the [make.fun Best Racing Game bounty](https://make.fun/bounty/best-racing-game-20261202-2000).

**OUTRUN THE RISING SEA**

A causeway racer for the make.fun Best Racing Game bounty. The sea is coming in, the gate is closing, and the only way home is flat out along a drowning road. Brake early to bank heat — then burn that heat to storm past the field before the tide takes the track.

## The game

- **18 cars**, every one named for a creature of the sea — MAKO, MANTA, ORCA, COBIA, TARPON, WAHOO, BONITO, MARLIN, SAILFISH, STINGRAY, BARRACUDA, HAMMERHEAD, PERMIT, SNAPPER, GROUPER, TREVALLY, DORADO and CUTLASS. You drive the **MAKO**.
- **18 circuits, 147 corners** between them, each named for its shape — THE LIGHTHOUSE, THE WHIRLPOOL, THE INFINITY, THE BREAKWATER, THE PINCER, THE LABYRINTH and more.
- **Brake heat is boost.** Brake before the bend to bank heat; spend it in one burn to pass. Steam through a gap at full heat for bonus risk points.
- **The tide is the clock.** Every lap the sea floods more of the causeway and the fast line shrinks; the tide gate shuts on a timer, and a finished race is scored against it.
- **24 rival drivers**, each with a tactic and a counter — read the car ahead of you in the bottom strip and drive the counter.
- **4 tide barons** rule the baron races, each with three phases that rewrite the lap: THE STORM MOTHER (WHITEOUT WALL, CROSSWIND LASH, THE FLAT CALM), THE TIDE WARDEN (DOUBLE CLOCK, AGAINST THE FLOW, THE LAST FERRY), THE SUNKEN FERRYMAN (SEA FOG, BREAKING FOAM, THE STILL MILE) and THE FOG KEEPER (DAWN PATROL, THE MIRROR SEA, LIGHTS OUT).
- **3 cups** — FIRST LIGHT CUP, HIGH WATER CUP and LAST CROSSING CUP — four races each, with 36 medals, 36 feats and 24 parts (4 slots × 6) to earn along the way.

## How to play

Keyboard only. Arrow keys or WASD to steer and work the pedals, Space to burn banked heat, Enter to start and to advance, Esc for the menu. The field guide (the almanac) lists every car, circuit and part; the results screen scores your risks as well as your finish.

## Repository layout

- `main.ts` — the hand-in program (Node 22, standard library only). It copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored library. Run it locally with `MAKEFUN_OUTPUT_DIR=out node main.ts`.
- `vendor/makefun-game.ts` — the vendored make.fun library, unchanged from the competition kit.
- `serve.ts` — a tiny local server: `node serve.ts`, then open http://localhost:8080.
- `game/` — the game itself: plain static files a desktop browser loads offline. `game/index.html` and its ES modules under `game/src/` (no library, no network requests), plus the self-hosted fonts under `game/fonts/`.
- `screenshots/` — the four judging screenshots, named in `shots.json`, each staged deterministically from the game's own `?shot=` scenes.
- `shots.json` — the screenshot list: file name and `?shot=` query for each of the four scenes (opener, baron, almanac, finish).

## License

MIT — see `LICENSE`.
