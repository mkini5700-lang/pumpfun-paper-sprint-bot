# Strategy — Pump.fun 6h Paper Sprint bot

## Protocol
`agent-fun/replay/v2` over stdin/stdout, driven by the kit's SDK shim
(`vendor/makefun-bot.ts`). Capital 10 SOL, max 5 open positions, max buy
1% of a mint's real SOL reserve per batch, max 16 orders per batch, fills
land 2 slots after the decision, fees 95 bps protocol + 30 bps creator +
105,000 lamports per order. No shorts, no leverage. Guardrails: a round
trip of at least 0.01 SOL on at least 20 coins, max drawdown 50%, and net
PnL above 0 SOL to qualify for a prize.

## Entry (once per coin, 3–30 trades)
- At least 4 distinct non-creator buyers, at least 0.5 SOL bought and
  twice what was sold, price run-up 1.03–1.40x off the creation price.
- Size min(0.3 SOL, the 1% reserve cap); 5% slippage.

## Exits (price ratio vs the fill-time entry price)
- Take profit +20%, stop loss −8%, trailing stop once up 12% (exit 6%
  below the peak), 600-slot (~4 min) time exit.

## How this was chosen (dev window: 1,222 coins, 128,058 events)
- A paper simulator ignoring latency said "let winners run to 3–4x"
  (+1.5 SOL), but the real grader disagreed (−0.75 SOL): fills land 2
  slots late, so wide-open slippage buys spike tops. Tight 5% slippage
  is a filter, not a cost — it refuses fills that moved against entry.
- Measured on the kit's grader (`grade-local --driver process`):
  this configuration −0.327 SOL (win rate 27.2%, 114 round trips);
  wide take-profit variant −0.753; value-based exits −0.400; the kit's
  own pilot sniper −0.481; its momentum pilot −9.61; its reversion
  pilot −3.90.
- Honest note: the dev window is a down market for long-only bots and
  this configuration loses on it. The final window is fresh 6-hour data,
  so the dev number is not a forecast — it is the best measured shape
  among the variants tried, kept because it loses least while keeping
  114 qualifying round trips and a 3.4% max drawdown.
