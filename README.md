# Deadly Skies — Arctic Patrol Fan Tribute

![Concept art: A grey fighter loops out of a missile's path above arctic ice floes while a bandit burns.](docs/concept-art.svg)

## Overview

Deadly Skies was a DOS dogfight flight-sim demo — one level, built on
DOS4GW, with HMISET soundcard setup (Sound Blaster / MIDI) — that
touted "powerbars, power-ups, special moves, easy controls, no fat
manual, not much realism. Just fun, fun, fun!" This project is a
faithful fan tribute to that demo, rebuilt as a self-contained HTML5
game: a vertical-scroll dogfight patrol over an arctic battlefield.

The surviving evidence is unusually rich for documentation. The
original `README.TXT` survives verbatim and documents the complete
control scheme, all four weapons, the powerbar system, and the
special-move key combinations. The `MODELS/ARCTIC` folder retains its
map and texture manifests (15 map tiles, three sky resolutions), and
the file inventory reveals pilot color schemes (AKIRA, ANDY, BRUCE,
GHOST), bandit aircraft models (F14, MIG29), a sample video, music
banks, and `HISCORE.DAT`. What does not survive is the game payload
itself, so the tribute reconstructs the documented feature set rather
than porting anything.

## Features

- **Faithful controls** — the original's inverted pitch (UP pitches
  down, DOWN pitches up), roll, and SHIFT/Ctrl throttle are preserved
  exactly as `README.TXT` describes.
- **Four weapons** — heavy machine cannons with close-range homing,
  lock-on heat seekers (max 8), backfiring missiles for tailing bandits
  (max 8), and guided glidebombs (max 2) that detonate on a fuse with
  area damage.
- **Powerbar specials** — the four documented special moves (LOOP,
  COBRA, QUICKTURN, BARREL ROLL) triggered by direction-key sequences
  inside a ~0.7 second window, each costing power that regenerates and
  is fed by kills and power-ups.
- **Power-ups** — destroyed bandits drop missile refills, timed
  shields, and score bonuses, matching the original's pickup system.
- **Bandit roster** — F-14s, MiG-29s, and a rare GHOST flight (a nod to
  the pilot `.PAL` files), each with distinct health, speed, and damage.
- **Hiscore** — `HISCORE.DAT` is honoured via localStorage persistence.
- **Toggles** — F1 switches view and F2 toggles the HUD, exactly as the
  original README specifies.

## Controls

| Input | Action |
|---|---|
| UP / DOWN (or W / S) | Pitch down / pitch up (inverted, per original) |
| LEFT / RIGHT (or A / D) | Roll |
| SPACE | Fire guns |
| ALT or ENTER | Fire missile (requires lock) |
| B | Fire backfire |
| G | Drop glidebomb |
| SHIFT / CTRL | Throttle up / down |
| Direction sequences | Special moves |
| F1 / F2 | Toggle view / HUD |
| ENTER | Start / restart |

Special moves: LOOP = Down, Down, Up · COBRA = Up, Up, Down ·
QUICKTURN = Down, Down, Left · BARREL ROLL = Right, Down, Left, Up.
Sequences must be entered within roughly 700 ms.

## Getting Started

No build step is required. Serve the folder with any static file
server (or open `game/index.html` directly in a modern browser) and
press ENTER at the title screen to begin the patrol. Progress and the
hiscore persist in `localStorage`, mirroring the original's
`HISCORE.DAT`.

## Game Content

The patrol runs for 150 seconds against escalating waves of bandits.
F-14s are the standard sweepers, MiG-29s hit harder and slower, and a
rare GHOST flight appears as an easter egg honouring the pilot `.PAL`
files in the original archive. Kills award score, feed the powerbar,
and drop power-ups — missile refills, timed shields, and bonus score
pops — that drift down-screen for collection.

## Project Structure

```
game/
  index.html        — canvas shell
  js/data.js        — spec: weapons, bandits, specials, mission
  js/sim.js         — headless simulation core (no DOM)
  js/render.js      — arctic terrain + entity renderer
  js/game.js        — input, sequences, menus, F1/F2 toggles
  tests/smoke.js    — 17-check headless test suite
wiki/               — design documentation pages
```

The simulation core is deliberately DOM-free so the entire game logic —
weapons, AI, specials, win/lose — is exercised by `node
game/tests/smoke.js` without a browser.

## Roadmap

- More arctic sectors using all 15 surviving map tiles
- Hidden special moves hinted at in the README (Speed-Up, Airbrake,
  Fist of Fire, Cloaking, Disrupt controls)
- Glidebomb camera takeover, the original's signature "inside the
  missile" view
- WebAudio chiptune homage to DRUM.BNK / MELODIC.BNK

## Background

Deadly Skies sits in the late-90s DOS shareware scene: demo builds
distributed through BBS channels, configured via SETUP.EXE for the
player's soundcard, with HMISET providing Sound Blaster and MIDI
driver support. The `.3DT`/`.3DE` formats, DOS4GW extender, and
HIMDRV driver files are typical of that era's 3D pipelines.

## Credits

Fan tribute created by the game-factory pipeline. Original game,
documentation, and assets remain the property of their respective
owners. No original assets are distributed here — every sprite, texture, and mechanic in this build is original code written for this tribute.

## Disclaimer

This is an unofficial fan-made tribute for preservation and
educational purposes. It is not affiliated with or endorsed by the
original developers. All trademarks belong to their owners.

## License

MIT License — see LICENSE.
