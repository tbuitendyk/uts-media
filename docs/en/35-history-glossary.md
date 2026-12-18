# A word for testing a trading rule: history

_History is the record of past prices a rule is searched and judged on. Why one stretch of it must never do two jobs, where ours comes from, and why the same history must always give the same answer._

Every backtest is a claim about history. Before asking what a rule did, it is worth asking which history, and what that history has already been used for.

## What it means

History is the record of past prices a rule is searched and judged on. In the software we build, it is hourly history: from the public data of Binance, KuCoin and Kraken, from Alpaca with your own Alpaca key, and from OANDA through your trading platform.

## Why it matters

History can only answer a question once. A stretch that was used to choose a rule cannot also judge it, because the rule was picked for doing well there. That is why history is split four ways before anything starts: train, test, held and reserve. The history that judges a rule is never the history that chose it.

## How to use it

Fix where the history comes from and how it is split before you begin, and keep both written down with the result. Run the same rule on the same history twice and you should get the same answer; if you do not, the result cannot be checked by anyone, you included.

## Where it sits among the other checks

History is what every check is made of: the runs that carry no information are scored on it, held and reserve are stretches of it, and the four simpler ways of trading are measured on the same stretch. Paper and live trading then add history no backtest could have seen.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the survivor: https://telegra.ph/A-word-for-testing-a-trading-rule-the-survivor-12-17

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
