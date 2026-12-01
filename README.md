# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/yujing061026-netizen/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/yujing061026-netizen/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar ranking 226 pre-token DeFi protocols by peer-derived implied value, with a concrete farm plan for each one. The value model takes its peer multiple from the snapshot itself: each category's median market-cap-per-TVL among its live-token protocols (global median as fallback), times TVL, growth and maturity. No protocol name is ever special-cased.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

The program reads the sealed snapshot, writes the ranked board to `out/board.json`, the dashboard data to `out/data.js`, copies `dashboard/` and decodes `screenshots/*.png.b64` into `out/screenshots/`, and writes `out/dossier.json`. It needs Node.js 22.18 or later and nothing else. Open `out/dashboard/index.html` in a browser to use the radar: sortable and filterable board, a detail view per protocol with the model's own inputs and its farm plan, and a live-token view set aside with market caps.

---

<sub>Entered on [make.fun](https://make.fun/?ref=srj19ep5&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
