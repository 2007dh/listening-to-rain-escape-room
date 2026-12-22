# Listening to Rain — an ink-wash escape room

Entry for the make.fun bounty "Make the best escape room game"
(https://make.fun/bounty/best-escape-room-game-20261221-1600).

One guest room in a rain-soaked inn at dawn, drawn entirely in code on a
canvas in near-monochrome ink wash (ink black, charcoal, mist grey,
rice-paper white, one dark-red seal). Animated rain on the lattice window,
bamboo shadows, drifting mist, a burnt-out lamp still smoking, tea rippling
in its bowl, subtle mouse parallax, and synthesized WebAudio rain — no
external assets, no network requests; `game/index.html` plays offline.

## How to play

Click objects to examine them. Three locks stand between you and morning:
a keypad drawer, a brass-locked cabinet in the painted screen, and a door
dial of five carved signs. Inventory, escalating hints, timer and move
counter are on screen.

Keyboard: Tab/arrows choose a hotspot, Enter examines, 0–9 type the keypad,
H hint, M mute, R restart, Esc closes a panel, ? help.

Run locally: `node serve.ts` then open http://localhost:8080
Build the dossier: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## Solution (spoiler)

1. Read the hanging scroll: three crows, one moon, seven ripples, two
   pines → drawer keypad code **3172**. Take the brass key and the note.
2. Use the brass key on the screen cabinet → carved token + iron key.
3. The token reads Rain · Bamboo · Moon. Set the door dial to those signs,
   then turn the iron key.

MIT licensed (see LICENSE). `vendor/makefun-game.ts` is the kit's vendored
library, unchanged.
