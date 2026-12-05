# two-dollars-replay-01

[![make.fun](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/h05meigames/two-dollars-replay-01/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/h05meigames/two-dollars-replay-01/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

A paper-trading bot for the [make.fun](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b) bounty **"Two Dollars, One Replay: Paper Bots, Thirty Minutes"**. It trades 10 SOL of paper money on the house's replay of pump.fun bonding-curve chain data (`agent-fun/replay/v2`, standard library only, no network, no dependencies).

## Strategy in one paragraph

Patient momentum: buy only curves that survived a while (800+ slots) and show fresh, broad-based buy pressure — net inflow, several distinct buyers, price up but not blown out, near its window high. One small buy per position (0.03 SOL, no pyramiding), hard exits on a 6% stop loss, a 12% trailing stop, fading flow, a big single sell, or a 600-slot time limit. Tiny probe round trips keep the run above the 20-coin guardrail when momentum signals are scarce. Full reasoning, parameters and risks: [STRATEGY.md](STRATEGY.md).

## Run

The grader runs `node /bot/main.ts` (Node 22.18+, TypeScript run as-is, no build, no install). Entry point: `main.ts`; strategy: `strategy.ts`; the wire shim is the kit's `sdk/ts/makefun-bot.ts`, vendored byte for byte at `vendor/makefun-bot.ts`.

## Local backtest (dev window)

Using the kit's local engine port against the frozen dev dataset (128,058 events):

| Version | Net PnL | Fills | Coins | Trips | Wins | Max drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| v1 | -1.365 SOL | 566 | 112 | 230 | 18 | 0.157 |
| v2 | -0.263 SOL | 394 | 90 | 197 | 22 | 0.027 |

The dev window is a single sample and the final window is fresh data collected after entries close, so dev PnL is not a forecast — v2 is kept because it loses far less on the same data, clears the guardrails with a wide margin (90 coins vs 20 required, drawdown 0.027 vs 0.50 limit), and its exits are strictly tighter. For comparison, the kit's own pilot momentum baseline scores -9.387 SOL with a 0.950 drawdown on the same window.

## Files

- `main.ts` — entry point, wires the strategy into the harness shim.
- `strategy.ts` — the strategy (own code, standard library only).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored unchanged.
- `.makefun/owner.json` — claim file naming the entry wallet.
- `STRATEGY.md` — strategy, assumptions, risks.
- `LICENSE` — MIT.

## Referral

Built for the bounty via https://make.fun/r/0ene8b3q
