# A word for testing a trading rule: significance

_A result is significant when chance alone would rarely produce it. Why the usual threshold means little after a large search, and how to measure what chance does on your own history instead._

"Statistically significant" sounds like proof. In testing trading rules it is a narrower claim, and an easy one to stretch.

## What it means

A result is significant when something with no skill behind it would rarely produce a result as good. The usual way to say it is how often chance alone would do at least as well: one time in twenty, one time in a hundred. The smaller that number, the harder the result is to put down to luck.

## Why it matters

The usual thresholds assume one test. A search tries thousands of rules, and at one in twenty, a thousand rules with nothing in them will still give about fifty that clear the bar. So a significant result from a large search may be exactly what chance produces. Significance also says nothing about size: a tiny edge can be significant and still too small to pay the fee.

## How to use it

Measure chance on your own history rather than trusting a textbook threshold. Run the whole search again with votes that carry no information, many times, and see how good the best of those looks. A rule is worth a second look only if it beats the best that chance produced, not the average. Then check it on history it never saw, where the search could not have helped it. And ask separately whether an edge that clears the bar is big enough to trade.

## Where it sits among the other checks

It is the question the no-information runs answer directly: they show how good "nothing" looks after the same search, so the bar already includes how many rules were tried. History the rule never saw, held and last of all reserve, is the second test, one the search could not fit; four simpler ways of trading the same stretch ask whether a significant edge is also a useful one. Paper then asks the question again on prices that did not exist.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the backtest: https://telegra.ph/A-word-for-testing-a-trading-rule-the-backtest-12-31

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
