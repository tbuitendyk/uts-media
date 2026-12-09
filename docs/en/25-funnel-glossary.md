# A word for testing a trading rule: the funnel

_The funnel is a fixed set of steps that narrows thousands of tested settings to a rule, instead of picking the top row. What each step asks, and why the history kept back for judging plays no part in it._

A sweep prices thousands of settings, and one of them is always on top. The top row is the one most likely to be there by luck.

## What it means

The funnel is a fixed walk through the results of a sweep that ends in a rule: ranges and values of the settings worth keeping, and the settings that match them. It replaces picking the best row with a set of questions asked in the same order every time.

## Why it matters

The best of half a million tries looks good even when there is nothing there at all. A rule built from several questions is harder to fool than a single winner, and because the same rule can be run on no-information runs, you can see whether it finds anything there too.

## What it asks

Which dial changes the result, and what shape the change has. Whether two dials matter together. Whether the result holds elsewhere. Whether good settings have good neighbours. How ugly the ride was. A value counts as real only when few of the no-information runs do as well, and the screen shows how often a forecast with no information at all would clear the same bar.

## Where it sits among the other checks

Every figure the funnel uses comes from the test window. The history kept back for judging is not used to choose anything, so the rule that comes out still has an honest exam ahead of it. What the funnel writes down includes every step taken and taken back.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, setting: https://telegra.ph/A-word-for-testing-a-trading-rule-setting-12-08

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
