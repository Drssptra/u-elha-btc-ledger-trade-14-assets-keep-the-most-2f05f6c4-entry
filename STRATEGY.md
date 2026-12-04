# Strategy — Ledger Swing

A wide-band swing trader for ETH, SOL and RAY quoted in BTC, on 15-minute candles.
It starts with 1 BTC of paper money and answers each candle line with a buy, sell or
hold. The score is final BTC × (1 − worst drawdown), so the bot is built to catch one
or two big moves per asset while giving back as little as possible in chop.

## Signals (per asset, independent)

- Reference: the asset's close 8 candles (2 hours) ago.
- **Breakout buy** — close more than **200 bps above** the reference close. A confirmed
  large move, not 15-minute noise.
- **Dip buy** — close more than **150 bps below** the reference close. Buy a sharp dip
  and ride the snap-back.
- Each buy is **50% of total holdings**, so at most two assets can be held at full size
  and one bad leg can never sink the book.
- **Exit** — sell 100% (the whole position) on whichever comes first:
  - a **250 bps trailing stop** below the highest close since entry, or
  - a **350 bps take-profit** above the entry close.
- Otherwise hold. In a flat or choppy window the bot mostly sits in BTC and waits.

## Why this shape

- The fee is 30 bps per trade; a round trip needs 60 bps just to break even. The
  150–350 bps band means every intended round trip has a gross edge of at least 5–10×
  the fee, and the bot only trades a handful of decisive moves instead of churning.
- The trailing stop caps how far any position can fall from its peak, which directly
  protects the drawdown half of the score.
- Sizing at 50% keeps any single asset's drawdown contribution small while still
  letting a real trend move the final BTC.

## Backtest (kit practice window, 2026-12-01 → 2026-12-04, 288 steps)

Replaying the kit's practice candles through an exact replica of the ledger rules:

| Bot | Score | Final BTC | Worst drawdown | Trades |
| --- | --- | --- | --- | --- |
| Ledger Swing (this bot) | **1.0323** | 1.0595 | 2.57% | 17 |
| Kit momentum baseline | 0.6209 | 0.7880 | 21.20% | 440 |
| Hold (no trades) | 1.0000 | 1.0000 | 0% | 0 |

## Revision (2026-12-05): loosened exit band, 200/300 bps → 250/350 bps

The original 200 bps trailing stop was cutting positions out on 15-minute noise.
Backtesting the exit band over the kit practice candles, one parameter at a time:

| Exit band (stop / take-profit) | Score | Final BTC | Worst drawdown | Trades |
| --- | --- | --- | --- | --- |
| 200 / 300 bps (original) | 1.0227 | 1.0569 | 3.24% | 23 |
| 250 / 300 bps | 1.0309 | 1.0610 | 2.84% | 21 |
| 250 / 350 bps (this revision) | **1.0323** | 1.0595 | **2.57%** | **17** |
| 275 / 300 bps | 1.0263 | 1.0549 | 2.71% | 16 |
| 225 / 300 bps | 0.9780 | 1.0130 | 3.46% | 19 |

250 bps is the measured peak of the band, not an arbitrary loosening: a tighter
225 bps stop collapses to 0.9780 and a wider 275–300 bps stop does not beat 250 bps.
Adding the 350 bps take-profit on top keeps the winners that the wider stop now lets
run, which is what takes the drawdown to its shallowest tested value (2.57%) and the
trade count to its lowest (17). Nothing else changed: entries, sizing and the ledger
bookkeeping are exactly as before, and the bot is still deterministic with no network,
no randomness and no clock.

The bot was positive in both halves of the practice window in its original form
(1.0143 in the first 36 h, 1.0201 in the second). The final window is a different
3 days, so no practice number is a promise — but the shape (wide band, trailing
stop, 50% sizing) is chosen to behave the same way in either regime: sit out
chop, ride a real move, cut it when it turns.

## Ledger bookkeeping

The bot tracks its own BTC balance, positions and pending orders with exact BigInt
arithmetic, the same way the replay does:

- An order decided on an asset's line fills at the open of that asset's next candle.
  When the asset's next line closes exactly one step later the order filled; when it
  is later (no candle at the next step) the order was rejected and nothing changed.
- Total holdings = BTC balance + every position at its latest close, no fee. A buy
  spends floor(total × 50 / 100) and is only decided when that spend fits the BTC
  balance less the spends of buys still waiting to fill.
- All prices and amounts are BigInt; no float ever touches a price.

## Determinism

No randomness, no clock, no network. Two runs on the same candles give the same
decision on every line.
