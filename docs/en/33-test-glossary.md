# A word for testing a trading rule: test

_Test is the second part of history, where settings are compared and the better ones kept. Why that makes it part of the choosing, and why a rule that looks good there still has to prove itself on history the choices never touched._

Most people split history in two and call the second part the test. The trouble is what happens next: the part that was meant to judge starts to choose.

## What it means

Test is the stretch of history that comes after train. In the software we build, it is where settings are compared: the forecasts were built on train, and test shows which ways of trading on them do better. The better ones are kept. The rest are dropped.

## Why it matters

Test does real work while a rule is being made, and that work is choosing. Compare enough settings on the same stretch and some will look good there by chance. A rule that looks good on test may only have been picked because it looked good there. So a good score on test is a reason to look further, not a result.

## How to use it

Fix where test sits before you begin, after train and before held. Compare settings on it as often as you like, because that is its job. Then stop: run the survivors once on held, and never go back to test to rescue a rule that failed there. Going back turns held into a second test.

## Where it sits among the other checks

It is the second of the four parts of history: train, test, held, reserve. Before it, the forecasts are built on train; after it, held and reserve judge what the choices kept. Beside every result stand runs that carry no information and four simpler ways of trading the same stretch.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, train: https://telegra.ph/A-word-for-testing-a-trading-rule-train-12-15

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
