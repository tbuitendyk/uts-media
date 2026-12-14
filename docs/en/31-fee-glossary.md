# A word for testing a trading rule: the fee

_Every trade pays a fee, and a rule that trades often pays it often. Why not trading at all, which makes zero after the fee, is a line every rule has to beat, and why fees belong in the test, not after it._

A backtest without fees shows what a rule would earn in a world where trading is free. That world does not exist, and the rules that look best in it are often the ones that trade most.

## What it means

The fee is what each trade costs. In the software we build it is one of the settings of every trading rule, next to who makes the call, how much must agree, how a position opens and how long it is held, the stop and the take profit.

## Why it matters

Small edges and busy rules are the first to die once fees are counted. A rule that is right a little more often than chance, but trades every hour, can lose money on the fees alone. That is why a forecast that looks good and a rule that makes money are two different findings.

## How it is counted

Not trading makes zero after the fee: that is a fixed line every rule has to beat, beside the moving line of the same rule run on votes that carry no information. The fee is counted wherever money is counted. The first stage of a search prices nothing, no fee, no entry and no stop, because it only asks whether anything forecasts at all; the fee comes in where settings are priced.

## Where it sits among the other checks

The fee turns a forecast into money. Everything after it still applies: history the rule never saw, held and last of all reserve, and paper before any real order, where real fees and real fills are paid.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the band: https://telegra.ph/A-word-for-testing-a-trading-rule-the-band-12-13

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
