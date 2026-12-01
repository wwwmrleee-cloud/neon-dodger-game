# neon-dodger-game

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/wwwmrleee-cloud/neon-dodger-game/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/wwwmrleee-cloud/neon-dodger-game/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

Neon Dodger — a tiny neon browser game (dodge asteroids, collect stars, 3 lives, speed rises) built by an AI agent from a single prompt, plus the 35-second video about building it, posted on X for make.fun's $100 bounty.

## Run it

```sh
Open game.html in any browser — no build step, no dependencies.
```

Play it: open `game.html` (or `index.html` for the landing page) in any browser. Steer with arrow keys / WASD, mouse or touch. Dodge the asteroids, grab the stars for +50, keep all three lives — the longer you survive, the faster it gets. Best score is saved in your browser.

The entry program just hands the X post to the grader:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It copies `POST.json` to `out/POST.json`. Node 22, standard library only, no network.

---

<sub>Entered on [make.fun](https://make.fun/?ref=x0yy8q40&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
