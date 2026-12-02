# A word for testing a trading rule: the timeframe

_A timeframe is the length of the bars a rule reads: an hour, four hours, a day. Reading several at once can help a rule, and can quietly let the future in. How to keep it honest._

The same market looks different by the hour and by the day. A rule can read one view, or several at once.

## What it means

A timeframe is the length of the bars a rule reads: one hour, four hours, one day. Each bar sums up its stretch of time in a few prices, such as where it opened, its high and low, and where it closed. A rule may read more than one timeframe of the same market, for example the hourly bars for timing and the daily bars for direction.

## Why it matters

Each extra timeframe is another input, and every extra input gives a search more ways to fit the past by accident. There is a second trap too: a longer bar is only known once it has closed. A rule that reads today's daily bar at noon is reading prices that had not happened yet. A backtest that allows that looks far better than anything that could have been traded.

## How to use it

Choose the timeframes before the search, for a reason you can state. Let the rule read only bars that have closed: at noon, the latest daily bar it may see is yesterday's. Then judge the rule on history it never saw, and against the same rule on a single timeframe. If the extra timeframes do not earn their place there, leave them out.

## Where it sits among the other checks

Like a compare asset, it widens the search, so the no-information runs, held and reserve and the simpler ways of trading the same stretch matter more, not less.

## Where we use it

Ultimate Trading System, the software we build, searches years of hourly market history, and three timeframes can be applied at once to a rule. Every rule found that way is still judged on history it never saw. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the compare asset: https://telegra.ph/A-word-for-testing-a-trading-rule-the-compare-asset-12-01

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
