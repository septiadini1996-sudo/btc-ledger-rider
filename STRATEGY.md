# Strategy — capital-preservation breakout rider

The score is `final BTC × (1 − worst drawdown)`, and the drawdown term is a
multiplier on everything the bot earns. So this bot's first job is not to
lose; its second job is to be invested, at meaningful size, in the one move
per window that is strong enough to pay for its own risk.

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
- **Ride.** The position is held without a profit target. The window is
  three days; a confirmed move is worth more than a clipped one, and every
  extra round trip costs 0.6% in fees.
- **Stop.** If total equity falls 1.75% below its peak since entry, the
  position is sold in full on its next candle and the bot does not deploy
  again (at most one deployment per run). One mistake per window, maximum.
- **Eligibility probe.** A run with no filled trade ranks below every run
  that traded. If nothing has filled by step 200, the bot makes one
  minimum-size (20%) round trip in ETH and returns to cash.

## Why these parameters

They were chosen on the practice window shipped in the kit (288 candles,
1–4 Dec 2026) with a time split: parameter families were compared on the
first 192 steps, and the chosen configuration sits on a plateau, not a
spike (breakout 24–40 steps and 33% sizing all behave alike). On the full
practice window the bot scores 1.0206 (final BTC 1.0272, worst drawdown
0.63%, one filled trade), against 1.0689 for buy-and-hold ETH and 1.0544
for an equal-weight buy-and-hold — in that rising window the passive bots
earn more. On the window's two falling days and on reversed-window stress
tests the same bot holds ≈0.99–1.00 while buy-and-hold falls to 0.82–0.96.
The final window is a different three days that nobody has seen; this bot
is built to be near the top in the bad ones and respectably placed in the
good ones, rather than first in one regime and last in another.

## Contract notes

- One JSON decision per candle line, answered before the next line; the
  bot is fully deterministic (integer math only, no randomness, no clock,
  no network) and runs the 864-line window in well under a second.
- Sizes are whole percents of total holdings, 20–100, as the protocol
  requires; the bot only ever emits 20, 33 or 100.
