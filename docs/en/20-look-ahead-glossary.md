# A word for testing a trading rule: look-ahead

_Look-ahead is when a backtest lets a rule use information that did not exist yet at the moment it acted. It makes a rule look far better than anything that could have been traded. How it creeps in, and how to keep it out._

The most flattering mistake in a backtest is also one of the easiest to make: letting a rule know something it could not have known.

## What it means

Look-ahead is any way a backtest lets a rule use information from after the moment it acted. A rule that buys at the open using that day's close, a signal computed on a bar that had not finished, a filter built from the whole history including its future part: each one lets tomorrow leak into today.

## Why it matters

A rule with look-ahead is not a rule anyone could have traded. Its backtest can look remarkable, and it will fail the moment it meets real prices, because the information it leaned on is simply not there in real time. Worse, it rarely looks like a bug: the numbers are clean, just too good.

## How to use it

Ask of every input: at the moment the rule acts, was this already known? Use only bars that have closed. Compute anything that is fitted on data, such as a scale, a threshold or a chosen setting, only from history before the moment it is used. Be most suspicious when a result is unusually smooth. A paper run on new prices will catch what the backtest missed, which is one more reason to run one.

## Where it sits among the other checks

It is the check under all the others: the no-information runs, held and reserve and the simpler ways only mean something if no rule, real or random, could see the future. The sealed layout helps by keeping whole stretches of history out of reach while a rule is chosen.

## Where we use it

In Ultimate Trading System, the software we build, the sealed layout splits history four ways, train, test, held and reserve, so the history that judges a rule is never the history that chose it, and a survivor faces history it never saw. Paper Books then run it forward on paper, on the same path real money takes. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the paper book: https://telegra.ph/A-word-for-testing-a-trading-rule-the-paper-book-12-04

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
