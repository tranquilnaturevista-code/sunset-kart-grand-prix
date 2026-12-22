[![bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/tranquilnaturevista-code/sunset-kart-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/tranquilnaturevista-code/sunset-kart-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

# Sunset Kart Grand Prix

Eight karts, three laps, one palm-fringed bay circuit at golden hour. You
start sixth on the grid at Palm Bay Circuit and have to out-drift seven
rivals — Pico, Zara, Milo, Ivy, Rex, Luna and Finn — around red-and-white
kerbs, past the grandstand and the sailboat lake, grabbing item boxes as
you go. A complete arcade kart racer in plain canvas: no libraries, no
network, no build step.

**Entry for the [make.fun bounty "Make the best kart racer game"](https://make.fun/bounty/best-kart-racer-game-20261222-1600).**

## How to play

Open `game/index.html` in a desktop browser (or serve the folder, e.g.
`python3 -m http.server`, and open the page). Click **START RACE**, watch
the start lights, and go on green.

- **Drive:** W / A / S / D or the arrow keys.
- **Drift:** hold **Shift** while steering at speed. Sparks turn white,
  then blue, then orange — release Shift to fire the mini-boost.
- **Item:** **Space** uses whatever you picked up.
- **Pause:** P or Esc. **Restart:** R. **Mute:** M. Menus take the mouse.

## The race

- **Grid & laps:** 8 karts on a painted two-column grid under the start
  gantry, 3 laps of a closed spline circuit, chequered start/finish line,
  live lap counter, position, standings, minimap and speedometer.
- **Items:** rainbow item boxes float in rows around the track. The loot
  is rubber-banded — leaders mostly draw mango peels, the back of the
  pack draws speed. **Sun Boost** flames you forward, **Coconut** flies
  ahead and homes gently onto the nearest rival, **Mango Peel** drops
  behind you, and **Bubble Shield** absorbs one hit.
- **Boost pads:** cyan chevron pads on the two fast straights.
- **Rivals:** each AI racer follows its own racing line, brakes for the
  bends, drifts the hairpins, picks up and uses items, and rubber-bands
  gently so the pack stays honest. Spin-outs, off-track grass drag,
  kart-to-kart bumps and a wrong-way warning keep it lively.
- **Finish:** cross the line first for the confetti, the podium and the
  full results table with your best lap — then race again.

## Layout

- `game/index.html` — the whole game: circuit spline, scenery, kart
  physics, AI, items, renderer, HUD, menus and WebAudio sound.
- `main.ts` — hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the kit library, copied unchanged.
- `screenshots/` — four real renders of the game
  (`?demo=1&scene=grid|race|drift|finish`).

## License

MIT — see `LICENSE`.
