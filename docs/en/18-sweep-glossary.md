# A word for testing a trading rule: the sweep

_A sweep tries a rule over many settings at once. The more settings it tries, the better the best one looks by chance alone. What a sweep is for, and how to judge what it finds._

Every trading rule has settings: how long a window, how big a threshold, when to get out. Trying one setting at a time is slow. A sweep tries thousands.

## What it means

A sweep runs the same rule over many combinations of its settings, on the same history, and ranks what comes out. It is how a search for rules is done at scale: instead of guessing one setting, you see how the rule behaves across the whole range.

## Why it matters

The more settings a sweep tries, the better its best result looks, even when there is nothing to find. Out of thousands of tries, some will fit the past well by chance alone. So the top of a sweep's ranking is not evidence by itself; it is the place to start asking questions.

## How to use it

Before trusting the best setting, run the same sweep with inputs that carry no information, and see how good its best result looks there. Compare the real top result with that, not with zero. Look at the neighbours of the best setting too: a result that holds only at one exact setting and falls apart next to it is more likely luck. Then judge the survivors on history the sweep never touched.

## Where it sits among the other checks

The sweep is where the search happens, so every other check exists because of it: the no-information runs measure its luck, the sealed layout keeps held and reserve out of its reach, and the simpler ways show whether its winners beat something plain.

## Where we use it

In Ultimate Trading System, the software we build, Construct sweeps thousands of settings through three stages, and each stage writes a record set the next one reads. Each run is repeated with votes that carry no information, so the board shows how good "nothing" looks before anything is judged against it. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the timeframe: https://telegra.ph/A-word-for-testing-a-trading-rule-the-timeframe-12-02

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
