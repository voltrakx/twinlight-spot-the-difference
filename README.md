# twinlight-spot-the-difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/voltrakx/twinlight-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/voltrakx/twinlight-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Twinlight** is a complete spot-the-difference game in a single self-contained
HTML file. Four hand-drawn SVG scenes — a corner café, a rooftop garden at
night, a wizard's desk, and a mountain campsite at dawn — hide 7–9 differences
each (31 total): a lamp gone out, a bird that left the sill, a moon that filled
in, an owl that winks, a signpost pointing the other way.

Click or tap a difference in **either** picture and both sides get marked.
Beat the countdown, chain finds for combo bonuses, spend limited hints wisely,
and don't click carelessly — mistakes cost points *and* seconds. Three
difficulty modes (Casual / Classic / Expert), star ratings, level unlocking,
pause, restart, synthesised sound effects, and full keyboard play with a
crosshair. Every scene is procedural SVG drawn by code: no image assets, no
network, works offline.

![Level 1 — The Corner Café, mid-game](screenshots/01-cafe.jpg)

![Level 3 — The Wizard's Desk](screenshots/03-wizard.jpg)

## Run it

Just open the game in a browser:

```sh
open game/index.html        # or: xdg-open game/index.html
```

Or produce the judged output bundle (`game/`, `screenshots/`,
`dossier.json`) the way the grader does, with Node 22.18+:

```sh
node main.ts           # writes ./out (or $MAKEFUN_OUTPUT_DIR)
```

## How to play

- Compare **ORIGINAL** vs **CHANGED** and click a difference in either panel.
- A find scores **200**; consecutive finds add a combo bonus.
- A wrong click costs **50 points** and a few seconds off the clock.
- **Hint** rings the neighbourhood of one remaining difference (−75 points).
- Finish a scene to bank a time bonus and earn up to three stars; clear all
  four scenes for the full run.
- Keyboard: arrow keys move the crosshair, `Enter` guesses, `H` hint,
  `P` pause, `R` restart. Touch works too, and the layout stacks on phones.

Deep links for sharing or screenshots: `game/index.html?level=3&found=2`.

## What's in here

| File | Purpose |
| --- | --- |
| `game/index.html` | The whole game: art, logic, sound, styles |
| `main.ts` | Node 22 entrypoint; copies `game/` + screenshots to the output dir and writes `dossier.json` via `vendor/makefun-game.ts` |
| `vendor/makefun-game.ts` | make.fun kit library, unchanged |
| `screenshots/` | Real captures of the game running |
| `LICENSE` | MIT |

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
