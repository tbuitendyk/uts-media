# A word for testing a trading rule: the band

_The band is the smallest move that counts. A forecast says up, down, or a move too small to matter, and is scored on what the market did after. Why a forecast of three answers must beat one in three._

Most hours the market barely moves. A forecast that only ever says "up" or "down" is forced to guess on hours that hold nothing worth trading.

## What it means

The band is the size of move that counts. In the software we build, what a forecast is scored on is what the traded asset did after the decision: up, down, or too small a move to count, the move against the band. Where take profit levels are trained instead, it is up when price rises that far before it falls that far, down for the reverse, and sit out when neither comes before the exit.

## Why it matters

With three answers, knowing nothing at all already scores 33.3%: one in three. A forecast that is right a third of the time has learned nothing, however good that sounds. The band also stops tiny moves, which fees would swallow, from counting as wins.

## How it is judged

Two lines stand beside every result. The fixed one: knowing nothing scores 33.3% on down, sit out and up, and not trading makes zero after the fee. The moving one: the same forecast scored on runs that carry no information. A pass needs both, and then history it never saw.

## Where it sits among the other checks

The band decides what is being forecast; everything after it decides whether the forecast is real: no-information runs, held and last of all reserve, and paper before any real order.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

Anyone can watch its live trades, with charts and without signing up: https://ultimate-trading-system.com/demo

The word before this one, retraining: https://telegra.ph/A-word-for-testing-a-trading-rule-retraining-12-12

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
