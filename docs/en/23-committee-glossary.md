# A word for testing a trading rule: committee

_A committee is a group of forecasts that vote together on one decision. How the votes are weighed, and why a committee still has to be judged against votes that carry no information._

One forecast can be lucky or stubborn. Several forecasts, each reading a different part of the evidence, can be asked to agree before anything is traded.

## What it means

A member is one forecast. A committee is the members that vote on one decision. In the software we build, each member reads its own slice of the measurements, so the members disagree for real reasons, not because they were copied.

## Why it matters

A committee can only be as good as the way its votes are counted. Two members that are near-copies of each other say the same thing twice; counted as two votes, they make the committee look surer than it is. And a committee of enough members will always find something to agree on in noise.

## How the votes are weighed

There are four common ways: a plain head count; how hard each member leans, not only which way; a head count where near-copies share a single vote; and how many different kinds of evidence agree. On top of the way, a bar says how much agreement is enough before a trade is made. Both are settings of the rule, chosen before the result is known.

## Where it sits among the other checks

A committee is still a rule, so it faces every check a single forecast faces: the same committee run on votes that carry no information, then history it never saw. If the no-information committee agrees just as profitably, the real one has found nothing.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, overfitting: https://telegra.ph/A-word-for-testing-a-trading-rule-overfitting-12-06

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
