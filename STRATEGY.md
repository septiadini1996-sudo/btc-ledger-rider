# Strategy — capital-preservation breakout rider, with a cushioned scale-in (v3)

The score is `final BTC × (1 − worst drawdown)`, and the drawdown term is a
multiplier on everything the bot earns. So this bot's first job is not to
lose; its second job is to be invested, at meaningful size, in the one move
per window that is strong enough to pay for its own risk — and, since v2,
to press that position once the move has proven it can pay. v3 changes
exactly one number: the size of that press, re-mapped onto its plateau.

## How it decides

The bot keeps an exact shadow ledger (integer pBTC, the harness's own fill
and fee rules: orders fill at the next candle's open, 0.3% fee, sizes are
percents of total holdings), so every decision is made against its true
balance, positions and pending orders.

While flat, it watches all three assets (ETH, SOL, RAY, all quoted in BTC):

- **Gate.** No buy unless the basket's trailing 32-step (8 h) return — the
  mean of the three assets' own 32-step returns — is non-negative. In a
  falling market the bot simply stays in BTC.
- **Trigger.** A buy fires for the first asset whose close breaks above the
  highest close of its previous 24 steps (6 h). One deployment only: 33% of
  total holdings into that single asset. The three assets are highly
  correlated, so splitting the deployment would multiply fees, not safety.
- **Scale-in (v2's mechanism, v3's size).** Exposure may grow exactly once
  per deployment, and only after the market has paid for the opinion: if
  the held asset's close is a fresh high since entry, at least 8 steps have
  passed since the entry buy, and the asset has gained at least 1.5% from
  the entry reference close, the bot adds 60% of current equity to the same
  position (total exposure ≈ 93% of equity). Before that proof exists,
  nothing is added — in every practice fold without a confirmed run, the
  add never fires and the bot behaves exactly as v1.
- **Ride.** The position is held without a profit target. The window is
  three days; a confirmed move is worth more than a clipped one, and every
  extra round trip costs 0.6% in fees.
- **Stop.** If total equity falls 1.75% below its peak since entry, the
  position is sold in full on its next candle and the bot does not deploy
  again (at most one deployment per run). The stop is on equity, so it caps
  the exit rule identically whether or not the scale-in fired; with the add
  in place it simply bites sooner in asset terms.
- **Eligibility probe.** A run with no filled trade ranks below every run
  that traded. If nothing has filled by step 200, the bot makes one
  minimum-size (20%) round trip in ETH and returns to cash.

## Why these parameters

The v1 set was chosen on the practice window shipped in the kit (288
candles, 1–4 Dec 2026) with a time split: parameter families were compared
on the first 192 steps, and the chosen configuration sits on a plateau,
not a spike (breakout 24–40 steps and 33% sizing all behave alike).

For v2, the improvement axes were explored one at a time on the same
window — larger base size, repeated deployment, wider or asset-trailing
stops, strongest-asset picking, and scale-in. Every size-first variant
bought its extra upside with extra drawdown on the falling folds (a 50%
base deployment, for instance, lifts the full window to 1.0313 but drops
the first practice day from 0.9901 to 0.9850). The cushioned scale-in was
the one lever that did not, and v2 shipped it at a 50% add — the top of
the size range mapped at the time (25–50%).

For v3 the search was widened and systematised (136 recorded candidates:
second scale-ins, split scale-ins, stop adjustments after the add,
redeployment after stop-out, partial take-profits with re-adds, mid-
position asset switches, and every entry parameter re-crossed with the
scale-in). Almost everything failed the same way v2's rejects did — it
either clipped the run, fired in the falling folds, or never fired at
all. Three findings mattered:

- **The add-size axis extends further than v2 mapped.** With the cushion
  held at +1.5% and the gap at 8 steps, the full-window score rises
  smoothly and monotonically with the add size — 25% → 1.0325,
  40% → 1.0397, 50% → 1.0444, 55% → 1.0468, 60% → 1.0492, 62% → 1.0501 —
  while
  every falling, reversed and train fold stays *identical* to v1/v2,
  because the add still only ever fires inside a confirmed run. At
  63–64% the post-add equity dip reaches the 1.75% stop (in the holdout
  fold first, then the full window), the exit forfeits the rest of the
  run, and the score collapses to ≈1.038. The plateau is 55–62%; v3
  takes 60%, inside it with margin on both sides rather than at its
  edge.
- **Splitting the add is strictly worse.** Two adds (e.g. 25% at +1.5%
  then 20% at +3.0%) reach only 1.0385–1.0427: the second add buys later
  and higher, and anything larger is simply rejected by the ledger —
  after a 50% add only ≈17% of equity remains in BTC, so a second
  full-size add is unaffordable by construction.
- **Nothing else moved the needle.** Redeployment never triggers (the
  position is never stopped out in any fold at these sizes), take-profit
  clips more than it protects even with a re-add, switching to the
  "stronger" asset mid-position is a trap in this window (train falls
  to 0.95–0.97), and tightening the stop after the add converts the
  run's natural 1.5% dip into an exit at the bottom.

Head-to-head on the practice window (exact-integer replica of the harness
engine, confirmed at protocol level against the shipped bot):

| fold | v1 | v2 | v3 | B&H ETH | EQW |
|---|---|---|---|---|---|
| full 288 steps | 1.0206 | 1.0444 | **1.0492** | 1.0689 | 1.0544 |
| train 192 | 0.9902 | 0.9902 | 0.9902 | 0.9771 | 0.9632 |
| holdout 96 | 1.0202 | 1.0379 | **1.0415** | 1.0703 | 1.0737 |
| day 1 (falling) | 0.9901 | 0.9901 | 0.9901 | 0.9767 | 0.9702 |
| day 2 (falling) | 0.9936 | 0.9936 | 0.9936 | 0.9874 | 0.9728 |
| reversed full | 0.9945 | 0.9945 | 0.9945 | 0.8150 | 0.8216 |

On the full window v3 finishes with 1.0673 BTC (worst drawdown 1.70%, two
filled trades) against v2's 1.0606 BTC (1.53%) and v1's 1.0272 BTC
(0.63%, one trade): the add fires once, late in the run, after ETH has
long confirmed. In a rising window the passive bots still earn more; in
the falling and reversed windows v3 holds ≈0.99–1.00 exactly where v1
and v2 did, while buy-and-hold falls to 0.82–0.98. The honest residual
risk is a final window that rises 1.5%, triggers the add, and then dips
harder than this window's 1.70% post-add dip: the headroom between that
dip and the 1.75% equity stop is thinner than v2's (≈0.05 points against
≈0.22), so a slightly deeper dip stops the position out at the same
bounded −1.75% from peak — the exit rule is unchanged, only the chance
of it firing mid-run is somewhat higher, and the 63–64% experiments show
exactly what that costs when it happens at the wrong moment. That is the
price of the extra ≈93% exposure, taken knowingly at 60% rather than at
the plateau's edge. The final window is a different three days that
nobody has seen; this bot is built to be near the top in the bad ones
and closer to the passive leaders in the good ones than v2 was, rather
than first in one regime and last in another.

## Contract notes

- One JSON decision per candle line, answered before the next line; the
  bot is fully deterministic (integer math only, no randomness, no clock,
  no network) and runs the 864-line window in well under a second.
- Sizes are whole percents of total holdings, 20–100, as the protocol
  requires; the bot only ever emits 20, 33, 60 or 100.
- Malformed input lines are answered with a hold, one output line per
  input line, and the bot still exits cleanly.
