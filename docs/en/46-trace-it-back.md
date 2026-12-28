# "Trace it back: a trading result is only as good as your record of where it came from"

_A backtest you cannot reproduce exactly is a claim, not evidence. What goes missing in practice, a simple habit that keeps it, and why it is how you catch a rule that was quietly changed._

Months ago you ran a backtest and the result looked good. Today you want to run it again, or show it to someone, or check why the live trades look different. You open the folder and find three price files, two versions of the script and a settings file edited since. Which ones produced that result? If you cannot say, the result is no longer evidence. It is a memory of a number.

## A result you cannot reproduce is a claim

Evidence is something another person, or you later, can check. A backtest result can only be checked by running the same thing on the same data and getting the same answer. If any part of that is uncertain, every later decision built on the result inherits the doubt, and nobody can tell how much.

This matters more in trading research than it seems, because results are fragile. A small change in the data or one setting can turn a good result into an ordinary one. Without a record, you cannot tell whether a rule stopped working or whether you are simply no longer running the rule you tested.

## What goes missing in practice

- **The prices.** Which file, from which source, downloaded when. Data gets corrected, extended and re-downloaded, and the same name can hide different contents.
- **The settings.** Every parameter, threshold and cost assumption, including the ones left at their defaults.
- **The code.** Which version of the script ran. A fix made later changes every result run after it.
- **The step before.** Many results are built on an earlier one: a short list chosen by a first search, a filter tuned on a first pass. If that earlier output is lost, the result cannot be rebuilt.
- **What was dropped.** The variants that were tried and discarded. A result chosen from many is weaker than one tried alone, and only the record of the others shows how many there were.

## A simple habit

You do not need special tools to keep this, only a rule you follow every time.

- **Every result carries a note of its inputs.** The data file and its date, the settings, the code version.
- **Every result names the result it came from.** If it was built on an earlier step, it points to that step's saved output, which points to its own inputs, all the way back to the prices.
- **A result is frozen once judged.** After you have decided a result is good enough to act on, it is not edited. A changed rule is a new result with its own record, judged again.
- **Same inputs, same answer.** If running the same thing twice can give two answers, fix that first. Nothing else in the record means much until it holds.

## Why it pays

The record answers the question that matters most later: what exactly did you test? When a live rule behaves differently from its backtest, the first suspect is that the two are not the same rule. A setting was nudged, the data changed, a filter was added after the test. With a record, you compare the two and see it at once. Without one, you can spend weeks blaming the market for a change you made yourself.

It also keeps you honest about luck. A result traced back to its inputs shows how it was found, including how many tries came before it.

## How we do it

Ultimate Trading System, the software we build, keeps this record for you. Every record set names the one it came from, so a result can be traced back to the prices and the settings that produced it. A Greenlight is a fixed snapshot: the configuration, the record sets behind it and the release it was proven on. There is no AI in what runs: the same inputs give the same answer.

Anyone can watch the live trades, with charts, on the demo without signing up: https://ultimate-trading-system.com/demo. They are shown as they are, the good and the bad, as a record and not as a promise. The free trial runs on a machine of your own and needs no exchange account.

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
