# A word for testing a trading rule: the compare asset

_A compare asset is a second market a rule may read while it trades the first. It can strengthen a real signal, or add noise that looks like one. How to tell which._

A rule that trades one market usually looks only at that market's own prices. Sometimes another market moves first, or moves with it.

## What it means

A compare asset is a second market whose prices a rule may read while it trades the first one, the trade asset. The rule's orders are always in the trade asset; the compare asset only adds to what the rule can see. A rule that trades an altcoin, for example, may also read bitcoin's hourly prices.

## Why it matters

Every extra input gives a search more ways to fit the past by accident. A compare asset can strengthen a real signal, and it can just as easily add noise that looks like one. A rule found with a compare asset needs the same tests as any other rule, not fewer.

## How to use it

Choose a compare asset for a reason you can state before the search, not after it. Make sure its history covers the same hours as the trade asset's, and that nothing from the future leaks in: a price can be used only once its hour has closed. Then judge the rule on history it never saw, and against the same rule without the compare asset. If the compare asset does not earn its place there, leave it out.

## Where it sits among the other checks

It widens the search, so the no-information runs, held and reserve and the simpler ways of trading the same stretch matter more, not less.

## Where we use it

In Ultimate Trading System, the software we build, compare assets can be added to the trade asset to strengthen a rule's signal, and three timeframes can be applied at once to a rule. Every rule found that way is still judged on history it never saw. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the record set: https://telegra.ph/A-word-for-testing-a-trading-rule-the-record-set-11-30

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
