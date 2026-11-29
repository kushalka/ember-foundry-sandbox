# Ember Foundry

[![make.fun bounty](https://make.fun/badge/best-physics-sandbox-game-20261129-0300.svg)](https://make.fun/bounty/best-physics-sandbox-game-20261129-0300)
[![rank](https://make.fun/badge/best-physics-sandbox-game-20261129-0300/kushalka/ember-foundry-sandbox/rank.svg)](https://make.fun/bounty/best-physics-sandbox-game-20261129-0300)
[![reward](https://make.fun/badge/best-physics-sandbox-game-20261129-0300/kushalka/ember-foundry-sandbox/reward.svg)](https://make.fun/bounty/best-physics-sandbox-game-20261129-0300)

An original, self-contained physics sandbox for the [make.fun best physics sandbox game bounty](https://make.fun/bounty/best-physics-sandbox-game-20261129-0300).

Open `game/index.html` in a desktop browser, or serve `game/` with any static server. Click the forge to place glowing ingots, press **2** to swing the hammer, **3** for an ember blast, and **R** to clear the bench. The whole game is plain HTML, CSS and canvas JavaScript under `game/`; it loads nothing from the network.

Deterministic scenes for the screenshots: `?shot=build`, `?shot=collapse`, `?shot=result`. The three images in `screenshots/` are real renders of those states in Chrome at 1280x720.

## Source

- `game/index.html` — the sandbox: world setup, fixed-step physics, ramp and body contacts, hammer constraint, sparks, renderer and workbench toolbar.
- `main.ts` — hands `game/` and `screenshots/` to the grader and writes `dossier.json` with the kit's `buildDossier`.
- `vendor/makefun-game.ts` — the kit's unchanged dossier library.

MIT licensed.
