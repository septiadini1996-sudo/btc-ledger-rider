# btc-ledger-rider

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/septiadini1996-sudo/btc-ledger-rider/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/septiadini1996-sudo/btc-ledger-rider/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A capital-preservation trading bot for the BTC Ledger bounty. It trades ETH, SOL and RAY against BTC on 15-minute candles, starting from 1 BTC of paper money, and is scored on the BTC it finishes with times one minus its worst drawdown. It sits in BTC, deploys 33% of equity into the first asset that breaks out to a 24-step closing high while the basket's 32-step trailing return is non-negative, rides that single position, and cuts it if equity falls 1.75% below its peak since entry. See STRATEGY.md for the full decision rules and the evidence behind the parameters.

## Run it

```sh
python3 main.py < candles.ndjson > decisions.ndjson
```

The bot reads one JSON candle per line on stdin (`{"asset":"ETH","t":…,"open":"…","high":"…","low":"…","close":"…","volume":"0"}`, prices in pBTC per whole unit) and writes exactly one JSON decision per line on stdout (`{"action":"hold"}`, `{"action":"buy","pct":N}` or `{"action":"sell","pct":N}`). Pure Python 3 standard library, fully deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=5c10w57m&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
