# Why "the same inputs give the same answer" matters for trading research

_A backtest you cannot run twice and get the same result from is not a measurement. Why reproducibility comes before every other check, and how to get it._

Run a backtest on Monday and it says a rule works. Run it again on Friday, with what you believe are the same settings, and the numbers are different. Not wildly different, just different enough that you are no longer sure which one to believe. Most people shrug and take the better one. That shrug is where a lot of trading research quietly goes wrong.

## A result you cannot repeat is not a result

Every check worth doing on a trading rule is a comparison. You compare the rule with what random choices would have done on the same prices, with history it never saw, with a simpler way of trading the same stretch. A comparison only means something if both sides are measured the same way. If the measurement itself drifts from one run to the next, you cannot tell whether a difference comes from the rule or from the drift.

So reproducibility is not a nicety for later. It comes first, because every other test leans on it.

## Where the drift comes from

The usual sources are dull, which is why they go unnoticed:

- **Data that changes under you.** A vendor revises a candle, fills a gap, adjusts for a split, or a download simply cuts off a day early. The same script on "the same" data is now running on different data.
- **Randomness without a fixed seed.** Shuffles, random splits, model training with random starts. Each run draws different numbers unless you pin them.
- **Settings that are not written down.** A default changed in a library update, a parameter tweaked in a notebook cell and never saved, a fee assumption that lives only in someone's head.
- **Outside calls during the run.** Anything that asks a service for an answer while the test runs can answer differently tomorrow.
- **Hidden order.** Code that loops over files or dictionaries in whatever order the system hands them over can produce slightly different sums.

## What reproducible research looks like

- Save the exact prices a test used, or a fingerprint of them, next to the result.
- Fix every random seed, and record it.
- Write every setting into the output, including the defaults you did not touch.
- Keep the run self-contained: nothing fetched or asked from outside while it works.
- Make each stage write down which earlier output it read, so any number can be traced back to the prices and settings that made it.
- Before trusting a new result, run it twice. If the two runs disagree, stop and find out why before looking at whether the rule is any good.

None of this makes a bad rule good. It makes the question "is this rule any good?" answerable at all.

## How we built for it

Ultimate Trading System, the software we build, is made around this. Training, scoring, simulation and execution are plain arithmetic on market data, with nothing called from outside while it runs, and the same inputs give the same answer every time. Every record set names the one it came from, so a result can be traced back to the prices and the settings that produced it, and a Greenlight is a fixed snapshot of the configuration, the record sets behind it and the release it was proven on. The free trial runs Construct and Paper Books on public data, on a machine of your own: https://ultimate-trading-system.com

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
