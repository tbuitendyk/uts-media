# Beat something simple: why a trading rule must clear more than zero

_A rule that made money over a stretch has shown less than it seems. The real question is whether it did better than simple ways of trading the same stretch. How to set that comparison up honestly._

A backtest comes back positive. The rule made money over three years of history, and the curve rises from left to right. It is natural to stop there. But "it made money" answers a question nobody needed answered. The question that matters is whether the rule did better than something much simpler would have done on the same prices.

## Zero is the wrong bar

If a market rose over the stretch you tested, almost anything that bought it did well. A rule that bought on Tuesdays would have made money. So would a rule that bought on a coin toss and held for a week. A positive result in a rising market tells you mostly about the market.

The same works in reverse. In a falling stretch, a rule that lost a little may have done far better than holding, and that could be worth knowing. Zero hides both cases. The bar a rule has to clear is set by what simple ways of trading the same stretch would have done.

## What "simple" means

A simple way is one that needs no search, no tuning and no cleverness. For example:

- **Holding the asset** for the whole stretch.
- **A plain rule anyone could write** in one line, such as buying when the price is above its own recent average.
- **The rule's own shape with nothing behind it,** trading as often and holding as long, but choosing when without the signal.

None of these took any effort to find. That is the point. If your rule cannot beat them, the work that went into finding it has earned nothing: you could have had the same result without it.

## How to set the comparison up honestly

- **Same stretch, exactly.** Each simple way must run over the same dates as the rule. A rule tested on a good year and compared with a simple way on a bad one proves nothing.
- **Same costs.** Fees and slippage apply to everyone. A rule that trades often pays more than holding does, and that has to show in the comparison.
- **Decide the simple ways before you look.** If you pick the comparisons after seeing the result, you will tend to pick the ones the rule beats. Write them down first.
- **Look at more than one.** A rule that beats holding but not a one-line rule has learned something anyone could have written down. Beating one simple way is a start; beating all of them is the claim.
- **Do it on history the rule never saw.** A rule chosen on some years will look good against anything on those same years. The comparison counts on the part of history that played no part in choosing it.

## What it tells you, and what it does not

Beating simple ways on unseen history is not proof of an edge. Luck can still do it, which is why a result should also be set beside runs with no information behind them at all. But failing to beat simple ways is a clear answer. It means the rule, whatever it looks like, has not shown anything worth paying for in risk.

## How we do it

Ultimate Trading System, the software we build, searches years of hourly market history for rules that repeat. Every run is repeated with votes that carry no information, to show how good luck alone looks. A rule that survives then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs: the same inputs give the same answer.

Anyone can watch the live trades, with charts, on the demo without signing up: https://ultimate-trading-system.com/demo. They are shown as they are, the good and the bad, as a record and not as a promise. The free trial runs on a machine of your own and needs no exchange account.

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
