# What an exchange API key should and should not be able to do

_Any program that trades for you holds a key to your exchange account. What that key is allowed to do decides what can go wrong. A short guide to scoping it._

Any program that places orders for you, whether a script you wrote, a bot or a trading platform, needs a key to your exchange account. Most people create that key once, tick whatever boxes make the program work, paste it in and never look at it again. That key is now the most important piece of the whole setup, because what it is allowed to do sets the limit on what can go wrong.

## Three questions to ask of every key

**What can it do?** Many exchanges split a key's permissions into groups: reading balances and history, trading, and moving money out (withdrawals and transfers). A program that trades needs the first two. It never needs the third. A key that can withdraw turns any mistake, leak or stolen laptop into a way for money to leave your account. A key that can only trade can do damage too, but the money stays where it is, and you can revoke the key and close the positions.

**Where can it be used from?** Many exchanges let you tie a key to fixed network addresses, so that it is refused from anywhere else. If the program runs on one machine with a stable address, tie the key to it. A copied key is then far less useful to whoever copied it.

**Who can read it?** A key is a password that does not expire by itself. Count the places it lives: a config file, a backup, a chat where you sent it to yourself, a server run by the company whose software uses it. Each copy is a way for it to leak. The fewer places that can read it in plain text, the better.

## Habits that follow

- One key per program and per purpose. If a key leaks, you revoke one key and know exactly what it touched.
- A read-only key for anything that only reads: dashboards, tax tools, analysis. It needs nothing more.
- Never a withdrawal permission on a trading key. If the program asks for one, ask why.
- Check what a key may do after you create it, not only when you create it. A box can be ticked by mistake, and settings change.
- Revoke keys you no longer use. A forgotten key on an old machine is still a key.
- Guard the exchange account itself with an authenticator app, so that a new key cannot be made by someone holding only your password.

## Checking, not trusting

The best rule is one the software checks for you rather than one you have to remember. A program can ask the exchange what a key may do before it uses it, and refuse to run with one that is allowed to move money out. Then a wrong tick in a settings page becomes an error message, not a risk you carry without knowing.

This is how Ultimate Trading System, the software we build, handles keys. Your trading machine asks the exchange what each key may do and refuses one that can withdraw or transfer money, so the keys it keeps can trade but cannot move money out. The keys are locked in your browser with your own trading machine's key; the server passes them through and keeps nothing, and could not read them if it tried. The trading engine runs on a machine you choose and connects out; nothing ever connects in to it. The free trial needs no exchange account at all, because Construct and Paper Books work on public data, and it runs on a machine of your own: https://ultimate-trading-system.com

This is software, not financial advice. Trading carries a substantial risk of loss, and passing these tests does not guarantee future results.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-en): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
