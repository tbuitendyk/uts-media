# A word for testing a trading rule: overfitting

_Overfitting is when a rule learns the noise of the history it was built on instead of anything that repeats. It looks best exactly where it was made, and fails elsewhere. How to spot it._

Every stretch of market history has its accidents: a run of days that happened to go one way, a pattern that held a few times and never again. A rule can learn those accidents as if they were laws.

## What it means

Overfitting is when a rule fits the particular history it was built on so closely that it captures its noise rather than anything that repeats. The more settings a rule has, and the more of them a search tries, the easier it becomes to fit noise perfectly.

## Why it matters

An overfitted rule looks best exactly where it was made and nowhere else. Its backtest can be beautiful and its future poor, because the accidents it learned do not come back. It is the most common reason a backtest disappoints.

## How to spot it

Compare the rule with the same search run on signals that carry no information: if luck alone scores about as well, the rule has learned nothing. Judge it on history it never saw, opened only after every choice is made. Look at its neighbours: a rule that works only at one exact setting is usually fitting noise. Prefer the simpler of two rules that do about as well.

## Where it sits among the other checks

Nearly every other check exists to catch it: the no-information runs measure how well noise can be fitted, held and reserve test on history the fitting never touched, and the simpler ways show whether the rule beats something plain.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, look-ahead: https://telegra.ph/A-word-for-testing-a-trading-rule-look-ahead-12-05

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
