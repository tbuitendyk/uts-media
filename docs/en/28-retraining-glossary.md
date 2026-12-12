# A word for testing a trading rule: retraining

_A forecast can be trained once on the training history, or trained again at fixed intervals on a window that slides forward. What each choice tests, and why retraining must never see the history used to judge it._

Markets change. A forecast trained on one stretch of history may need to learn again as time moves on, or it may be better left alone. Which one is a choice, and it has to be made before the result is known.

## What it means

Retraining is fitting a forecast again as time passes. In the software we build there are two ways to build. Static: every forecast is trained once, on all of the training history. Dynamic: it is trained on all of the training history, then trained again at every recheck interval on a stretch as long as the training history, slid forward.

## Why it matters

A static forecast tests whether something learned once keeps working. A dynamic one tests whether a way of learning keeps working as the market changes. They answer different questions, and a rule that only looks good one way has told you something about itself.

## How to keep it honest

Each retraining may only use history up to the moment it is made, never anything after it: anything else is look-ahead. The recheck interval and the length of the window are settings of the rule, chosen before the result is known, and they face the same no-information runs as every other setting.

## Where it sits among the other checks

Retraining changes how a rule is built, not how it is judged: a survivor still faces history it never saw, held and last of all reserve, and paper before any real order.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the live trade: https://telegra.ph/A-word-for-testing-a-trading-rule-the-live-trade-12-11

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
