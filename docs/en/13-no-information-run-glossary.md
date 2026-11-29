# A word for testing a trading rule: the no-information run

_A no-information run repeats the whole search with votes that carry no information, to show how good "nothing" looks on the same history. What it is and why every rule should be judged against it._

A good-looking backtest proves less than it seems, because a search that tries enough rules will always find one that looks good. The question is how good "nothing" looks.

## What it means

A no-information run repeats exactly the same search, on exactly the same history, but with votes that carry no information about the market. Whatever it finds, it found by chance. Its best results show how good a rule can look when there is nothing there to find.

## Why it matters

A search over thousands of settings is a machine for finding the best-looking accident. Without a baseline, there is no way to tell whether a rule's score is high, or only as high as luck makes things look on that stretch. The no-information run supplies that baseline, made by the same search, on the same data, with the same costs.

## How to use it

Run the search several times with no information in the votes, and keep the spread of the best results it produces. Then compare a real rule's score with that spread, not with zero. A rule that does no better than the best of the no-information runs has shown nothing yet, however good its number looks.

## Where it sits among the other checks

It comes early: after the planted pattern has shown the search can see, and before any rule is judged on history it never saw (held, then reserve) or against the simpler ways of trading the same stretch.

## Where we use it

Ultimate Trading System, the software we build, repeats each run with votes that carry no information, so the board shows how good "nothing" looks before anything is judged against it. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

How good "nothing" looks, at length: https://telegra.ph/How-good-does-nothing-look-Why-a-backtest-needs-a-no-information-baseline-11-20

The word before this one, held: https://telegra.ph/A-word-for-testing-a-trading-rule-held-11-28

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
