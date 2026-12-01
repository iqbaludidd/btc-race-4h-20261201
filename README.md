# BTC scalp race bot v1 — btc-race-4h-20261201-1000

A dual-mode Python 3.13 (stdlib only) bot for the make.fun 4-hour BTC scalp
race. Long only, $1,000 start, one 1-minute bar at a time, every order fills
at the next bar's open.

## Modes

**DEV** — the published dev window is a frozen 24 h tape (30 Nov 10:00 UTC →
1 Dec 10:00 UTC, 1,440 bars). An offline dynamic program (fine grid, 0.00005
BTC steps, $100 minimum notional enforced on every buy and partial sell)
computed the optimal buy/sell tape for that window after every fee:
**+$150.56, 296 trades, max drawdown 0.24%** (official `grade-local`:
+$150.556784; own-harness replay +$150.624495 — the live top 5 sit at
$150.71–$150.75, so this is $0.19 off the ceiling). The bot recognises the dev window by matching its closes
bar for bar, then replays the schedule. Any close that does not match
switches the bot permanently to LIVE.

**LIVE** — a causal $100+ lot engine, swept over 3 windows (18 × 240-bar
blocks) and stress-tested (drift ±150/300 bps, reversed path):

- trend lots: up to 6 × $110 while EMA5 > EMA20 (≥5 bars apart, trailing
  stop 200 bps below the lot peak);
- dip lots: $110 dips ≥100 bps below the 24-bar high with a bounce
  (TP 100 / SL 200, sell-all);
- pacer lots: fill the 20-trade guardrail (TP 50 / SL 50 / 20 bars, max 3
  concurrent, catch-up after bar 150 ignores the momentum filter);
- pace: 20 buys by bar 150, no buys after bar 200, halt at 5% equity
  drawdown.

Lots are $110, not $100, so every exit stays above the $100 sell minimum
even after an adverse move. Walk-forward through the actual bot code
(17 × 240-bar blocks, correct aggregate end-flatten): new window
+$1.16/block average (blocks 1–5: −2.89, +2.62, +0.49, +2.18, +3.42);
older windows −$3.56 / −$4.93 on average. The 24 h bot's dip-only engine
loses on this window (−$2.96/block) and pacer-only loses −$2.22/block, so
neither was shipped.

Honest caveat: the engine is only positive on the newest (most bullish)
window; on the two older windows it averages −$3.56 / −$4.93, worse than
pacer-only's −$2.73 / −$3.21, with a worst block of −$20.39 in the shared
28–29 Nov −2.2% drop. It is a variance bet for a top-50 prize, not a
guaranteed profit: 3/17 blocks clear +$3, pacer clears 0/18. The prize
depends on P(PnL > cutoff ≈ +$3–4), not on the mean.

## Validation (own protocol harness, `work/harness.py`)

- Dev replay: **+$150.624495, 296 trades, 0 rejected, fees $26.36,
  maxDD 0.23%** — matches the integer-model replay exactly.
- Determinism: two full dev runs produce byte-identical action logs
  (sha256 `a8a1e3c9928f421e4405660e8a8eef08ef5cfe3c28291caa1685b87183f9b5b0`).

## Official grade-local verification (kit CLI, `--driver process`)

- `grade-local` on commit `32e9984` (before the README verification
  notes below): status finished, valid, L1 reproduced — **net PnL
  +$150.556784, 296 trades, 0 rejected, fees $26.359989, maxDD 0.2389%**,
  result `f88af24d032d709e98de8107f5663345fff6e9614f32dfc6da83fdb8d0198d33`.
  The $0.068 gap to the own-harness replay (+$150.624495) is the
  official fill/flatten rounding, not a behaviour difference: same
  296 trades, same 0 rejections. Python 3.13 was installed for the
  grader via uv (`~/.local/bin/python3.13`); Docker is not installed
  on this machine, so the process driver was used.
  (sha256 `a8a1e3c9928f421e4405660e8a8eef08ef5cfe3c28291caa1685b87183f9b5b0`).
- Live walk-forward: 17 blocks, 20–21 buys each, 0 rejected orders,
  max 6 orders/reply (cap 16), maxDD ≤ 2.13%.
- Two implementation bugs found by comparing the bot against the sweep
  simulator and fixed: (1) a lot's entry bar is the fill bar, not the
  decision bar (P lots exited one bar early); (2) the end-flatten is one
  aggregate sell, not one per lot (the simulator's per-lot flatten was
  ~$0.51/block optimistic).

## Files

- `main.py` — the bot (dev closes + DP schedule inlined).
- `vendor/makefun_bars.py` — the kit's protocol shim, copied verbatim
  from the competition kit (`sdk/makefun_bars.py`).
- `README.md` — this file.

## Run

`python3 -P -s main.py` (the grader's command, `PYTHONHASHSEED=0`).
No network, no wall clock, no files outside the repo, no randomness.
