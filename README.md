# Skyline Runner — thread the sunset rings

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/ILmagic775/makefun-skyline-runner/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/ILmagic775/makefun-skyline-runner/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

Bounty: https://make.fun/bounty/best-flight-game-20261219-1200

A complete, original flight game in one static page. You pilot a crimson
runner through a painted dusk, threading glowing rings as they rush toward
you and slipping past lit rock spires.

- **Rings:** cyan rings pay 100, golden rings pay 300. Every fourth ring in
  an unbroken combo raises the payout multiplier; a miss resets the combo.
- **Spires:** clipping one costs a hull. You have three.
- **Speed:** airspeed climbs the longer you survive, so late rings arrive
  fast and the sky fills with speed lines.
- **Controls:** arrow keys, WASD, mouse drag or touch. Enter to take off or
  fly again, P pauses, M mutes. Best score is kept locally.

No network, no build step: open `game/index.html` in a browser, or run
`node serve.ts` and visit http://localhost:8080. `node main.ts` hands the
entry in (copies `game/` and `screenshots/` to the output directory and
writes the judge dossier). Screenshots in `screenshots/` are renders of the game
running its own draw code (`?shot=play` / `?shot=late` auto-fly).
