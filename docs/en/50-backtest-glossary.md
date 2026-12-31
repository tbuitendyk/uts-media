# A word for testing a trading rule: the backtest

_A backtest runs a trading rule over past prices to see what it would have done. What it can show, what it cannot, and why one good backtest is the start of the questions rather than the answer._

Almost every trading idea is first judged by a backtest. It is a useful tool, and an easy one to believe too much.

## What it means

A backtest runs a trading rule over historical prices, call by call, as if it had been trading then, and adds up what would have happened: the trades, the fees, the result. It answers one question: what would this exact rule have done on this exact history?

## Why it matters

A backtest cannot say what the rule will do next. It describes the past it was run on, and that past is often the same one the rule was chosen from. Try enough rules and some backtest will look excellent by chance alone. A backtest can also be quietly wrong: a price the rule could not have known yet, a fee left out, a stretch of history missing. A good number from a backtest is a claim to be checked, not a finding.

## How to use it

Treat a backtest as the first question, not the last. Run the same work with votes that carry no information and see how good the best of those looks. Judge the rule on history it never saw, not on the history that chose it. Put the result beside simpler ways of trading the same stretch. Keep a record of the data, the settings and the version that produced it, so the backtest can be run again and give the same answer.

## Where it sits among the other checks

It is where every other check starts. The no-information runs ask whether the backtest beats nothing; history the rule never saw, held and last of all reserve, asks whether it holds where no choice was made; four simpler ways of trading the same stretch ask whether it beats something easy. Paper then runs the rule forward, where no backtest can reach.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the drawdown: https://telegra.ph/A-word-for-testing-a-trading-rule-the-drawdown-12-30

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
