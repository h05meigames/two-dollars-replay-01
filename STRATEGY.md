# STRATEGY.md — two-dollars-replay-01

## What the bot does

A momentum paper-trading bot for the `agent-fun/replay/v2` harness. It starts with 10 SOL of
paper money and trades SOL-quoted pump.fun bonding curves over a 6-hour replay window. It is
long-only, never uses leverage or shorts, and sends at most 16 orders per batch.

## Entry signal

A curve becomes a buy only when **all** of these hold at decision time:

- **Mature**: at least 800 slots since its `CreateEvent`. Fresh curves are mostly bundled
  launches that get dumped.
- **Liquid enough, not too big**: real SOL reserves between 3 and 50 SOL.
- **Fresh buying**: over the last 60 slots, net inflow of at least 1.5 SOL, at least 6 buy
  trades from at least 6 distinct wallets, and no single buyer above 50% of window buy SOL.
- **Rising, not blown out**: price up 8–80% over the window, sitting within 5% of the window
  high.
- **Accelerating**: net inflow in the newer half of the window is at least 1.5× the older
  half's.

## Sizing

One buy of 0.03 SOL per position, no pyramiding (v2 change — see below). At most 5 momentum
positions open at once, at most 5 SOL at cost across them. Every buy is capped at 1% of the
curve's real SOL reserve (the harness cap) and at the cash actually free. Buys use 1500 bps
max slippage; sells use 10000 bps (sell at any price rather than hold a dying coin).

## Exits

A position is sold whole on the first of:

- **Stop loss**: close value below 94% of cost.
- **Trailing stop**: once value reached 105% of cost, exit if it falls 12% below its peak.
- **Fade**: net SOL flow over the last 20 slots below -0.5 SOL.
- **Big sell**: any single recorded sell of 5+ SOL on the curve.
- **Time limit**: held over 600 slots while up less than 20%.

A curve that completes is closed by the harness; the replay flattens everything at the end.
After an exit, the same curve is on cooldown for 200 slots and may be entered at most twice
per run.

## Guardrail probes

The competition requires a 0.01 SOL round trip on at least 20 coins and max drawdown ≤ 50%.
When the bot's own fills or distinct coins lag the pace (24 coins / 220 fills spread over
14,400 s of block time), it opens tiny 0.01 SOL probe round trips on liquid curves and sells
them as soon as the buy lands. At most one probe is open at a time.

## v1 → v2: what was wrong and what changed

Backtested on the kit's frozen dev window (128,058 events) with the kit's local engine port:

| | Net PnL | Fills | Coins | Trips (wins) | Max DD |
| --- | --- | --- | --- | --- | --- |
| v1 | -1.365 SOL | 566 | 112 | 230 (18) | 0.157 |
| v2 | -0.263 SOL | 394 | 90 | 197 (22) | 0.027 |

Three real defects in v1:

1. **Pyramid adds destroyed value.** v1 added up to 0.45 SOL into "strength". A sweep showed
   the same entries without adds lost 0.36 SOL less (-0.32 vs -0.68 SOL): adds chased prints
   that had already moved by fill time (orders fill 2 slots after the decision). v2 disables
   pyramiding (`maxAdds: 0`, `stakeSol == firstSol == 0.03`).
2. **Entry window too short.** 40 slots (~16 s) of tape is mostly microstructure noise, so v1
   bought tops that reverted immediately. v2 uses 60 slots with stronger confirmation
   (1.5 SOL net inflow, 6 buys, 6 distinct buyers, +8% rise).
3. **Exits loose in the wrong direction.** v1 let losers run to -12% while cutting winners
   early. v2 tightens the stop loss to 6%, the trailing stop to 12% (armed at +5%), and the
   time limit to 600 slots.

## Assumptions

- The bonding-curve price is `virtual_quote_reserves / virtual_token_reserves`; selling `t`
  tokens returns roughly `t * vq / (vt + t)` minus curve fees (~1.25%) and tx fees.
- The dev window is one sample; the final window is different coins on a different day. Dev
  PnL is used only to reject bad designs (v1) and to check guardrail margins, never as a
  forecast. For reference, the kit's own pilot momentum baseline scores -9.387 SOL with a
  0.950 drawdown on the same dev window — this window punishes momentum across the board.
- The bot is deterministic: no clock, no `Math.random`, no environment reads, iteration only
  over insertion-ordered maps. The two graded executions must produce byte-identical logs;
  a repeat local backtest returns the identical net PnL (-0.263291 SOL).

## Risks

- **Mean reversion**: pump.fun curves mostly dump after a rise; momentum can lose on the
  final window exactly as it loses on the dev window. The small stake (0.03 SOL) and tight
  stops bound the damage (dev drawdown 0.027).
- **Adverse selection on fills**: orders fill 2 slots after the decision at moved prices;
  the 1500 bps buy slippage cap rejects the worst cases, at the cost of 2 rejected orders
  in the dev backtest.
- **Failed transactions**: ~2% of orders fail by design (seeded); each failed order still
  pays tx fees (8 failed in the dev backtest).
- **Guardrail risk is low**: 90 coins and 197 trips on dev vs 20 required; drawdown 0.027
  vs the 0.50 limit.
- **No prize if net PnL ≤ 0**: a prize needs positive net PnL after all fees, and only the
  single best qualifying entry takes the $2.
