# Strategy — capital-preservation breakout rider, with a cushioned scale-in (v2)

The score is `final BTC × (1 − worst drawdown)`, and the drawdown term is a
multiplier on everything the bot earns. So this bot's first job is not to
lose; its second job is to be invested, at meaningful size, in the one move
per window that is strong enough to pay for its own risk — and, v2's
addition, to press that position once the move has proven it can pay.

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
- **Scale-in (new in v2).** Exposure may grow exactly once per deployment,
  and only after the market has paid for the opinion: if the held asset's
  close is a fresh high since entry, at least 8 steps have passed since the
  entry buy, and the asset has gained at least 1.5% from the entry
  reference close, the bot adds 50% of current equity to the same position
  (total exposure ≈ 83% of equity). Before that proof exists, nothing is
  added — in every practice fold without a confirmed run, the add never
  fires and the bot behaves exactly as v1.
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
the first practice day from 0.9901 to 0.9850). The cushioned scale-in is
the one lever that did not: across the whole plateau around the chosen
point (add 25–50%, gain gate 1.5–2.0%, gap 4–8 steps) every falling,
reversed and train fold is *identical* to v1, because the add only ever
fires inside a confirmed run.

Head-to-head on the practice window (exact-integer replica of the harness
engine, confirmed at protocol level against the shipped bot):

| fold | v1 | v2 | B&H ETH | EQW |
|---|---|---|---|---|
| full 288 steps | 1.0206 | **1.0444** | 1.0689 | 1.0544 |
| train 192 | 0.9902 | 0.9902 | 0.9771 | 0.9632 |
| holdout 96 | 1.0202 | **1.0379** | 1.0703 | 1.0737 |
| day 1 (falling) | 0.9901 | 0.9901 | 0.9767 | 0.9702 |
| day 2 (falling) | 0.9936 | 0.9936 | 0.9874 | 0.9728 |
| reversed full | 0.9945 | 0.9945 | 0.8150 | 0.8216 |

On the full window v2 finishes with 1.0606 BTC (worst drawdown 1.53%, two
filled trades) against v1's 1.0272 BTC (0.63%, one trade): the add fires
once, late in the run, after ETH has long confirmed. In a rising window
the passive bots still earn more; in the falling and reversed windows v2
holds ≈0.99–1.00 exactly where v1 did, while buy-and-hold falls to
0.82–0.98. The honest residual risk is a final window that rises 1.5%,
triggers the add, and then reverses violently — the equity stop bounds
that exit at the same −1.75% from peak as v1, with only the next-open
slippage growing. The final window is a different three days that nobody
has seen; this bot is built to be near the top in the bad ones and closer
to the passive leaders in the good ones than v1 was, rather than first in
one regime and last in another.

## Contract notes

- One JSON decision per candle line, answered before the next line; the
  bot is fully deterministic (integer math only, no randomness, no clock,
  no network) and runs the 864-line window in well under a second.
- Sizes are whole percents of total holdings, 20–100, as the protocol
  requires; the bot only ever emits 20, 33, 50 or 100.
- Malformed input lines are answered with a hold, one output line per
  input line, and the bot still exits cleanly.
