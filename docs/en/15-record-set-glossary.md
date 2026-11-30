# A word for testing a trading rule: the record set

_A record set keeps the output of one step together with the name of the record set it came from, so any result can be traced back to the prices and settings that made it. What that buys you._

A number with no history is hard to trust. You cannot tell which prices produced it, which settings, or which earlier step it depends on.

## What it means

A record set is the output of one step of the work, kept together with the name of the record set it was made from. The first step reads prices; the next reads the first step's record set; and so on. Each one points back to the one before, all the way to the prices and the settings.

## Why it matters

Research on trading rules runs many steps, and steps get rerun. Without a chain of records it is easy to compare a result from one run with an input from another, or to forget which history a rule was chosen on. With the chain, a result can be traced back and worked out again, and a mistake in an early step shows up in everything built on it.

## How to use it

Keep every step's output, and write into it the name of what it read. Never overwrite a record set in place; make a new one. When a result looks surprising, walk the chain back before believing it: which prices, which settings, which earlier set. If a link is missing, the result is not yet evidence.

## Where it sits among the other checks

It holds the others together. The no-information runs, the planted pattern, held and reserve and the simpler ways all produce record sets, and the greenlight freezes the chain behind a rule that passed.

## Where we use it

Ultimate Trading System, the software we build, runs Construct in three stages, and each stage writes a record set the next one reads. Every record set names the one it came from, so a result can be traced back to the prices and the settings that produced it. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the no-information run: https://telegra.ph/A-word-for-testing-a-trading-rule-the-no-information-run-11-29

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
