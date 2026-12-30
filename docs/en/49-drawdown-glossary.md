# A word for testing a trading rule: the drawdown

_A drawdown is how far an account falls from its last high before it recovers. Why the one in a backtest is usually the smallest you will see, why the length matters as much as the depth, and how to read it before trusting a rule._

A result tells you where a rule ended up. The drawdown tells you what it was like to get there.

## What it means

A drawdown is the fall from a high point of an account to a later low, before a new high is reached. The deepest one is often called the maximum drawdown. It has two sizes: how far it fell, and how long it took to climb back.

## Why it matters

The drawdown in a backtest is usually the smallest you will see. The history that chose the rule is the history the rule fits best, so its worst stretch there flatters it. On new prices, the worst stretch tends to be deeper and longer. And a long drawdown is hard to sit through even when it is shallow: months of a rule doing worse than doing nothing make people stop it, often just before it would have recovered, or keep it long after it stopped working.

## How to use it

Read the drawdown before the return, in both depth and length. Ask how a rule that knows nothing does on the same history: votes that carry no information have drawdowns too, and a rule's worst stretch means more beside theirs. Expect a deeper one on history the rule never saw, and decide in advance how deep and how long you would accept before you trade, not while it is happening.

## Where it sits among the other checks

It is read beside every result, not after them. The no-information runs show what drawdowns "nothing" has on the same history; history the rule never saw, held and last of all reserve, shows a drawdown the rule could not have been fitted to; and four simpler ways of trading the same stretch show what falls the market itself handed out. Paper then shows the first drawdown that happens in real time.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the regime: https://telegra.ph/A-word-for-testing-a-trading-rule-the-regime-12-29

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
