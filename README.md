# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/akari-sora/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/akari-sora/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar: 200 pre-token protocols ranked by implied value from a sealed DefiLlama snapshot, with a farm plan for each.

The model prices every category from the snapshot itself: each category's multiple is the median market-cap / TVL of its already-traded protocols (overall median 0.21x when a category has too few traded names), then scaled by 7-day TVL growth, by how long the protocol has run without a token, and by chain breadth. The board covers the full 40-protocol watchlist plus 160 early protocols; the 24 already-traded names are listed separately and never ranked as pre-token. Every ranked row carries a 7-step farm plan with a cost band and a holding window.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

This scores the snapshot, writes `out/board.json` and `out/data.js`, copies the dashboard and decodes the base64 screenshots into `out/`, and writes `out/dossier.json` for the judge.

---

<sub>Entered on [make.fun](https://make.fun/?ref=g6y5tctr&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
