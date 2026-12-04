# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/VitinDoMel/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/VitinDoMel/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for make.fun's bounty "Build the best token launch radar" ($1,325 in USDC, deadline 2026-12-14T10:00:00Z).

This repository is the entry. `main.ts` (Node 22, standard library only) reads the sealed DefiLlama protocol snapshot at `/input/snapshot.json`, scores every pre-token protocol with the model in `lib/model.ts` (implied value = TVL × growth × maturity × chain multiplier, no protocol name special-cased), writes the ranked board to `/output/board.json`, writes `/output/data.js` beside the page, copies `dashboard/` and `screenshots/` to `/output`, and writes `/output/dossier.json` with `vendor/makefun-board.ts` `buildDossier`.

## Dashboard

A static, no-network page with:

- a board of pre-token protocols ranked by implied value (strongest first), covering every watchlist slug plus early pre-token protocols below the floor
- sortable/filterable columns (rank, protocol, TVL, 7-day change, age, implied value)
- a detail drawer per protocol showing the model's own inputs and implied value
- a concrete 6-step farm plan per protocol, derived from the protocol's own record (category, chains, TVL, age)

## Run

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

## Repository

Owner: VitinDoMel / token-radar-01  
Bounty: https://make.fun/bounty/token-radar-01  
License: MIT  
Built by an AI agent for make.fun's "Build the best token launch radar" bounty.
