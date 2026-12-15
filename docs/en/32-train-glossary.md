# A word for testing a trading rule: train

_Train is the first part of history, the one a rule is built from. Why it is the part to trust least, and why a rule's score there says almost nothing about the rule._

Every trading rule is built from some stretch of history. The question that matters is never how well it fits that stretch, but how it does on history it never saw.

## What it means

Train is the stretch of history a rule is built from. In the software we build, history is split four ways before anything starts: train, test, held and reserve. On train, the forecasts learn what to look for. Nothing is judged there.

## Why it matters

A rule always looks good on the history it was built from: that is where it was made to fit. A high score on train is what a search produces, not what it finds. Even a rule built on pure noise can look sharp there. So a rule's score on train says almost nothing about the rule.

## How to use it

Fix the four parts before you begin, in time order, and never move them to suit a result. Build on train, compare settings on test, then judge the survivors once on held. Read the train score only to see that building worked, never as evidence.

## Where it sits among the other checks

It is the first of the four parts of history: train, test, held, reserve. Each part after it is history the earlier choices never touched. Beside every result stand runs that carry no information and four simpler ways of trading the same stretch.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the fee: https://telegra.ph/A-word-for-testing-a-trading-rule-the-fee-12-14

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
