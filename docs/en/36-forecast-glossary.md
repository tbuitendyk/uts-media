# A word for testing a trading rule: the forecast

_A forecast is the call a trading rule is built on: up, down, or a move too small to count. Why a forecast and a rule are two different things, and why a good forecast can still make a losing rule._

Most talk about trading rules mixes two questions: does it see what the market will do, and does trading on that make money? They have different answers, and they need different tests.

## What it means

A forecast is a call about what the traded asset will do after a decision: up, down, or a move too small to count against the band. In the software we build, a forecast is one member of a committee, and the members vote on each decision. A rule is the forecast plus a setting: who makes the call, how much must agree, how a position opens and how long it is held, the stop, the take profit and the fee.

## Why it matters

A forecast can be right more often than chance and still lose money once it is traded, because fees, holding times and exits decide what being right is worth. And a rule can make money on one stretch of history with a forecast that knows nothing. So whether the forecast sees anything and whether the rule earns anything are two findings, checked separately.

## How it is judged

A forecast is scored on what the market did after each decision, beside the same forecast run on votes that carry no information. If the no-information version scores as well, the forecast has learned nothing. Only a forecast that clears that line is worth pricing as a rule.

## Where it sits among the other checks

The forecast is judged first; the rule built on it is judged after, with the fee counted, on history it never saw, held and last of all reserve, and against four simpler ways of trading the same stretch.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, history: https://telegra.ph/A-word-for-testing-a-trading-rule-history-12-18

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
