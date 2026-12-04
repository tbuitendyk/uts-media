# A word for testing a trading rule: the paper book

_A paper book runs a rule forward on new prices with no money at risk, on the same path real orders would take. What it can show that no backtest can, and what it cannot._

A backtest looks back. However careful, it is run on prices that were already known when the rule was made. Sooner or later a rule has to face prices that did not exist yet.

## What it means

A paper book runs a chosen rule forward, on new prices as they arrive, and records the orders it would have placed and what would have come of them, with no money at risk. It is the step between a rule that passed its tests on history and a rule that trades real money.

## Why it matters

Some things only show up going forward: the delay between a signal and an order, the price actually available at that moment, costs, and the plain fact that the future is not the past. A paper book is the first honest look at those. It only works if it runs on the same path real orders would take, with the same signals, timing and costs; a paper run that takes a shortcut measures the shortcut.

## How to use it

Freeze the rule before the paper book starts, and do not change it while it runs. Decide in advance how long it runs and what you will compare it with. Keep the paper book on the same path as live orders, so the only difference is whether money moves. Treat a short good stretch with the same suspicion as a short good backtest: a few weeks of paper is evidence of very little.

## Where it sits among the other checks

It comes last, after the no-information runs, held and reserve and the simpler ways have had their say, and after the configuration has been frozen with its evidence. It tests what history cannot: the rule meeting prices it has never seen, in real time.

## Where we use it

In Ultimate Trading System, the software we build, Paper Books are the fourth of five steps: a greenlit rule runs forward on paper, on the same path real money takes. Real orders start only when you switch them on. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the sweep: https://telegra.ph/A-word-for-testing-a-trading-rule-the-sweep-12-03

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
