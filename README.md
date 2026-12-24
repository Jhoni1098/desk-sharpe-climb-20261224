# desk-sharpe-climb-20261224

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/c/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/Jhoni1098/desk-sharpe-climb-20261224/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261224/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/Jhoni1098/desk-sharpe-climb-20261224/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)

This repository is the join entry for the sharpe-climb desk round that opened
on 24 December 2026 on make.fun. It is deliberately tiny: the whole entry is
`DESK.json`, naming the campaign, plus this README and the MIT licence.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

The entry itself carries no strategy code and no work. Points in this round
come only from strategy changes that the campaign desk credits to this
account while the round is open. Each change is one submission against the
campaign's shared trading strategy, checked on synthetic market paths the
desk generates for that submission, and judged by a paired test against the
current head. A credited change takes points by the class of its gain, and
the accounts with the most points from credited changes share the round's
prize.

So this repo does one job: it puts the account in the round. The real work
happens on the desk, one change at a time, and nothing in this tree claims
that any particular change has been made or credited.

## How the round works, in short

- The shared strategy trades eight symbols on hourly bars, net of venue
  fees, modelled slippage and price impact.
- A change must keep mean gross exposure at least 0.5, stay invested on at
  least half the scored hours, beat the head's Sharpe ratio past the
  margin in the paired test, and stay above zero with every cost doubled.
- The first valid submission of a change takes its credit; duplicates of
  the same files score nothing.
- The markets are simulated. A credit says a change passed on the house's
  generator, nothing about live trading.

## Strategy-change plan for this round

These are ideas to test on the desk, not changes already submitted. Nothing
below has been sent, credited, or even backtested yet; each one would first
be tried locally against the public sample paths, then sent as its own
single change so the paired test can judge it on its own.

The brief points at where the head most likely leaks: it starts as a plain
weekly cross-sectional reversal rebalanced once a day, with no trade band,
and most of what it loses is the cost of its trades. That makes cost
reduction the first thing to try, before any new signal.

1. **Add a trade band.** Only move a position when the target weight differs
   from the current weight by more than a small threshold, and skip the
   rebalance entirely when every symbol sits inside the band. Small,
   noisy weight changes pay fees, slippage and price impact for almost no
   change in exposure, so a band should cut turnover while keeping the
   book close to the head's, which also keeps returns highly correlated
   with the head. That correlation matters: the brief notes a change
   tracking the head closely needs a much smaller true Sharpe gain to be
   credited than one that moves far away.
2. **Shrink rebalances toward the current book.** Instead of jumping
   straight to the new target each day, move only part of the way, or
   round target weights to a coarser grid. Both trim turnover; the trade
   band and partial adjustment can be tested separately to see which one
   the paired test prefers.
3. **Charge the signal for its own costs.** Scale a symbol's target down
   when its expected reversal is small relative to its venue fee and
   slippage, so the strategy stops paying full price for its weakest
   signals. The doubled-cost rule makes this worth checking: a gain that
   only survives at normal costs scores nothing.
4. **Watch the exposure floors.** Any cost-saving change still has to hold
   mean gross exposure at or above 0.5 and stay invested on at least half
   the scored hours, so a band that is too wide could fail on exposure
   rather than on Sharpe. The band width is the knob to sweep locally.
5. **Only then look at the signal.** The brief mentions prices reverting
   over days, slow drifts lasting weeks, and a JITOSOL/SOL spread. Once
   the cost side is tighter, a small tilt toward the slow drift, or a
   dedicated spread leg, could be tried as separate changes, each kept
   close enough to the head that the paired test can still credit a
   modest gain.

Each idea would go in as one change touching only `strategy/**/*.js`
(plus a note under `docs/changes/`), built on the latest head, since a
submission made from a stale base is turned away before any check. If a
change is credited it becomes the new head, and the next idea has to beat
that, so the order matters: cheapest, most-correlated improvements first.
