# Token Launch Radar

Evidence-first radar over a sealed DefiLlama snapshot. Every protocol is
accounted for exactly once: ranked pre-token candidate, token already
recorded, or excluded pre-token product (wrapped, staked, bridged, CEX or
versioned pool).

## Model

- Conditional launch value blends, in log space, a Huber-robust size curve
  `log(mcap) ~ log(TVL) + age + chain breadth` fitted on live-token
  comparables with a category peer multiple (median mcap/TVL, shrunk toward
  the global median by peer count), plus dampened 7-day momentum.
- Peer token-record odds come from a logistic model over the non-product
  universe, validated by deterministic 5-fold cross-validation (AUC and
  Brier are printed by the program and shown on the dashboard). Odds describe
  this snapshot's peer record, not a launch date.
- Expected value = conditional value × odds. A seeded bootstrap over the live
  comparables (refitting the curve each draw) gives value intervals and rank
  ranges.
- Farm plans are costed per protocol: capital tier, chain gas, hours, risk,
  and a transparent scenario (1% of expected value distributed across
  100,000 qualifying wallets, share scaled by capital tier and active weeks)
  yielding net $/hour and a
  PURSUE / WATCH / SKIP verdict.

## Run

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

Writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` to the output directory. Node 22, standard library only, no
network. The dashboard is static and renders from `data.js`.
