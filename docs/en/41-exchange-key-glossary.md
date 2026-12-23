# A word for testing a trading rule: the exchange key

_An exchange key is what lets software place orders on your account. Why the tests of a rule end where the key begins, what a key should be allowed to do, and why one that can withdraw money should be refused._

Every check before real money is about the rule. The last step is about something else: what the software is allowed to do with your account.

## What it means

An exchange key is a pair of codes the exchange gives you so that a program can act on your account without your password. Each key carries its own permissions: read the balance, place and cancel orders, and on some exchanges withdraw or transfer money.

## Why it matters

A rule that passed every test can still lose, and that is a risk you choose to take. A key that can move money off the exchange is a different risk, one no test of the rule can measure. Trading needs only the right to place and cancel orders; nothing in a strategy needs the right to withdraw.

## How to use it

Make a key for one purpose, give it only the trading permission, and keep it out of plain files and shared drives. Check what the key may do before any order is placed, not after. If the exchange lets you limit a key to known addresses, do it. Turn on an authenticator app for the account itself.

## Where it sits among the other checks

It comes last. A rule first has to beat votes that carry no information, then history it never saw, held and last of all reserve, and four simpler ways of trading the same stretch; then paper. Only after paper does a key matter, because real orders start only when you switch them on.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, the baseline: https://telegra.ph/A-word-for-testing-a-trading-rule-the-baseline-12-22

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
