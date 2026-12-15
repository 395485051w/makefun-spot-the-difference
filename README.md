# Twin Peaks — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![make.fun rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/395485051w/makefun-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard)
[![make.fun reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/395485051w/makefun-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Competition: https://make.fun/bounty/best-spot-the-difference-game-20261215-0400

A complete spot-the-difference game in one self-contained `game/index.html`
(canvas-drawn scenes, no external assets, no network). Built for the make.fun
"best spot the difference game" bounty.

## Play
Open `game/index.html` in desktop Chrome, or serve locally: `node serve.ts`
then http://localhost:8080.

Two near-identical pictures sit side by side. Click a difference on either
picture: found ones get green rings on both panels and the remaining counter
drops. 3 hand-drawn levels (Garden Cottage, Sunset Harbor, Deep Space),
7 differences each, countdown timer, score with time bonus, 5-mistake limit,
3 hints per level, sound effects, win/lose screens. Keys: H hint, R restart,
1–3 jump to level.

## Entry layout
- `main.ts` — hands in `game/`, `screenshots/` and `dossier.json` to /output
- `vendor/makefun-game.ts` — make.fun kit library, unchanged
- `game/` — the playable static game
- `screenshots/` — 4 renders (1280px wide), cover first
- Screenshot staging: `game/index.html?shot=play|level2|level3|win`
