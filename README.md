# 🁫 IngisDomino — Domino Eye Counter

Count the eyes (pips) on your domino tiles with the phone camera and keep
score across games and players.

**Live app: https://yders.github.io/IngisDomino/**

Open the link in Safari on an iPhone and tap Share → **Add to Home Screen**
to install it as a full-screen app. It works offline after the first load.
Share the same link with friends — everyone gets their own scoreboard
(scores are stored locally on each phone).

## Features

- 📷 **Camera counting** — point at the tiles, tap Capture; detected pips
  are circled and counted. Fix the count with −/＋ before confirming, or
  enter points manually. A toggle handles dark pips on light tiles and
  light pips on dark tiles. The computer vision is dependency-free
  JavaScript (adaptive thresholding + blob detection) in
  [`app/detector.js`](app/detector.js).
- 🎲 **Scoring** — players with avatars, any number of games running at
  once, per-game totals and round history, optional "play to N" target,
  highest- or lowest-score-wins rules, and an all-time leaderboard
  (points, wins, games played).
- 📱 **PWA** — installable, offline-capable, no accounts, no server.

## How it's hosted

The app is plain static files in [`app/`](app/).
On every push to `main` that touches the app,
[`.github/workflows/deploy-domino.yml`](.github/workflows/deploy-domino.yml)
publishes it to the `gh-pages` branch, which GitHub Pages serves.

## Repository history

This repo started out as **RoastLogistics**, a coffee roastery inventory app
(React + Express + Drizzle, formerly deployed on Replit), and was renamed to
IngisDomino when the domino app moved in. The coffee app is no longer part of
this repo. Its last version stays in the git history at commit
[`a432189`](https://github.com/yders/IngisDomino/tree/a432189c04ab330bc8a29757232db77354a97ce5).
