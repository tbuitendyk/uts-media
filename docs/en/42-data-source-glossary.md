# A word for testing a trading rule: the data source

_The data source is where the price history behind a test comes from. Why the same rule can look different on two sources, how to check one, and why a result should name its source down to the prices._

Every test of a trading rule rests on a history of prices. Before asking whether the rule is good, it is worth asking where that history came from.

## What it means

The data source is the place the prices come from: an exchange's public records, a broker's feed, a vendor's file. Two sources for the same market are rarely identical. They can differ in the hours they cover, in missing stretches, in how a sudden spike was recorded, and in the market itself, because the same coin trades at slightly different prices on different exchanges.

## Why it matters

A rule finds whatever is in its history, including the quirks of one source. A gap that was filled in, a spike that never happened where you trade, a stretch the source simply lacks: each can make a rule look better or worse than it is. If you cannot say which source produced a result, you cannot check it, and you cannot tell whether it will hold on the market where your orders will go.

## How to use it

Test on the history of the market you will trade, from a source you can name. Look for gaps and odd spikes before you look at any result. Keep the source with the result, so that anyone can go back to the same prices and get the same answer.

## Where it sits among the other checks

It comes before all of them. Every later step, from the votes that carry no information to history the rule never saw, held and last of all reserve, is only as sound as the prices underneath. In the software we build, every record set names the one it came from, so a result can be traced back to the prices and the settings that produced it.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the exchange key: https://telegra.ph/A-word-for-testing-a-trading-rule-the-exchange-key-12-23

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
