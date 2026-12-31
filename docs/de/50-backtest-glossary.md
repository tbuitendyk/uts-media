# Ein Begriff für die Prüfung einer Handelsregel: der Backtest

_Ein Backtest lässt eine Handelsregel über vergangene Kurse laufen, um zu sehen, was sie getan hätte. Was er zeigen kann, was nicht, und warum ein guter Backtest der Anfang der Fragen ist und nicht die Antwort._

Fast jede Handelsidee wird zuerst mit einem Backtest beurteilt. Er ist ein nützliches Werkzeug, und man glaubt ihm leicht zu viel.

## Was es bedeutet

Ein Backtest lässt eine Handelsregel Ansage für Ansage über historische Kurse laufen, als hätte sie damals gehandelt, und zählt zusammen, was passiert wäre: die Trades, die Gebühren, das Ergebnis. Er beantwortet eine einzige Frage: Was hätte genau diese Regel auf genau dieser Historie getan?

## Warum es wichtig ist

Ein Backtest kann nicht sagen, was die Regel als Nächstes tut. Er beschreibt die Vergangenheit, auf der er lief, und das ist oft dieselbe, aus der die Regel ausgewählt wurde. Probiert man genug Regeln, sieht irgendein Backtest allein durch Zufall hervorragend aus. Ein Backtest kann auch unbemerkt falsch sein: ein Kurs, den die Regel noch nicht kennen konnte, eine vergessene Gebühr, ein fehlendes Stück Historie. Eine gute Zahl aus einem Backtest ist eine Behauptung, die zu prüfen ist, kein Befund.

## Wie man ihn nutzt

Behandeln Sie einen Backtest als erste Frage, nicht als letzte. Wiederholen Sie dieselbe Arbeit mit Stimmen, die keine Information tragen, und sehen Sie, wie gut die beste davon aussieht. Beurteilen Sie die Regel auf Historie, die sie nie gesehen hat, nicht auf der, die sie ausgewählt hat. Stellen Sie das Ergebnis neben einfachere Arten, dieselbe Strecke zu handeln. Halten Sie Daten, Einstellungen und Version fest, die es erzeugt haben, damit der Backtest erneut laufen und dieselbe Antwort geben kann.

## Wo er unter den anderen Prüfungen steht

Mit ihm beginnt jede andere Prüfung. Die Durchläufe ohne Information fragen, ob der Backtest nichts schlägt; die Historie, die die Regel nie gesehen hat, held und zuletzt reserve, fragt, ob er dort hält, wo keine Wahl getroffen wurde; vier einfachere Arten, dieselbe Strecke zu handeln, fragen, ob er etwas Einfaches schlägt. Papier führt die Regel dann vorwärts, wohin kein Backtest reicht.

## Wo wir es nutzen

In Ultimate Trading System, der Software, die wir bauen, wird jeder Lauf mit Stimmen ohne Information wiederholt, und eine Überlebende trifft danach auf Historie, die sie nie gesehen hat, held und zuletzt reserve, gemessen an vier einfacheren Arten, denselben Abschnitt zu handeln. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Die Live-Trades kann jeder ansehen, mit Charts und ohne Anmeldung: https://ultimate-trading-system.com/demo

Der Begriff davor, der Drawdown: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-der-Drawdown-12-30

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
