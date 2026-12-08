# Desert Mirage FC

[![make.fun bounty](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/karwizinudin/best-soccer-game-20261207-1600/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/karwizinudin/best-soccer-game-20261207-1600/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Sunset soccer on a sand pitch between the dunes: **MIRAGE** (you, teal) vs
**DUNE** (rust), 5v5 with keepers, under a huge desert sun with an oasis,
palms and cacti around the ground.

## Signature mechanics

- **Curve shot** — hold **A** or **D** (or ←/→) while shooting to bend the
  ball sideways in flight, around the keeper. The arcing trail shows the bend.
- **Sand stamina** — sprinting in deep sand drains the stamina bar fast;
  ease off to recover.

## How to play

Open `game/index.html` in a desktop browser — one static file, fully offline.

- **WASD / arrows** — move
- **Shift** — sprint (watch stamina)
- **J** or **click** — pass
- **K / Space** — shoot (hold A/D to curve, W/S to aim high/low)
- **Tab / Q** — switch player
- **P** — pause · **R** — restart · **Enter** — kick off

A match runs 90 game-minutes (about two real minutes), with kickoff resets
after every goal, a GOAL banner, and a FULL TIME result screen.

Deterministic screenshot poses: `game/index.html?shot=start|play|goal|end`.

## Hand-in

`main.ts` copies `game/` and `screenshots/` to `MAKEFUN_OUTPUT_DIR`
(default `/output`) and writes `dossier.json` via `buildDossier` from
`vendor/makefun-game.ts`.
