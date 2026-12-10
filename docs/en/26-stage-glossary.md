# A word for testing a trading rule: stage

_A search for trading rules can run in stages: first rank what forecasts at all, then train more only for the best, then price trading settings as plain arithmetic. Why each stage is judged against no-information runs and names the one before it._

Testing every idea with every trading setting at once costs too much and hides where a result came from. Splitting the work into stages keeps each step small and each question separate.

## What it means

A stage is one step of a search, with its own question. In the software we build there are three. The first trains the first kind of forecast on every slice of the measurements, keeps every vote they cast, and ranks the units by one fixed rule: in how few of their own no-information runs the votes forecast as well. Nothing is priced yet: no fee, no entry, no stop. The second carries the best rows forward and trains a second kind of forecast only for them. The third trains nothing: it prices blocks of trading settings from the kept votes, as arithmetic, on the test window and the held-back window, each beside its no-information runs.

## Why it matters

Each stage asks one question, so a good result can be traced to where it appeared. A forecast that only looks good once fees and stops are added is a different finding from one that forecasts well before any trading, and stages keep the two apart.

## How the stages stay honest

Every stage is read against its own no-information runs, not against zero. Each stage writes a record set that names the one it came from, and a stage refuses a parent that is unfinished, was written by an incompatible release, or no longer matches the hours it kept. So a result always comes with the chain that produced it.

## Where it sits among the other checks

The stages are where rules are found. What they find still has to pass the funnel, then history it never saw, held and last of all reserve, before paper and only then real orders.

## Where we use it

In Ultimate Trading System, the software we build, every run is repeated with votes that carry no information, and a survivor then faces history it never saw, held and last of all reserve, measured against four simpler ways of trading the same stretch. There is no AI in what runs, and the same inputs give the same answer every time. The free trial needs no exchange account, and the work runs on a machine of your own; nothing is hosted: https://ultimate-trading-system.com

The word before this one, the funnel: https://telegra.ph/A-word-for-testing-a-trading-rule-the-funnel-12-09

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
