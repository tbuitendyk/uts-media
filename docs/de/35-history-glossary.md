# Ein Begriff für die Prüfung einer Handelsregel: die Historie

_Die Historie ist die Aufzeichnung vergangener Preise, auf der eine Regel gesucht und beurteilt wird. Warum ein Abschnitt nie zwei Aufgaben haben darf, woher unsere stammt und warum dieselbe Historie immer dieselbe Antwort geben muss._

Jeder Backtest ist eine Aussage über Historie. Bevor man fragt, was eine Regel getan hat, lohnt die Frage, welche Historie es war und wofür sie schon benutzt wurde.

## Was es bedeutet

Die Historie ist die Aufzeichnung vergangener Preise, auf der eine Regel gesucht und beurteilt wird. In der Software, die wir bauen, ist es stündliche Historie: aus den öffentlichen Daten von Binance, KuCoin und Kraken, von Alpaca mit Ihrem eigenen Alpaca-Schlüssel und von OANDA über Ihre Handelsplattform.

## Warum es wichtig ist

Historie kann eine Frage nur einmal beantworten. Ein Abschnitt, der zur Auswahl einer Regel diente, kann sie nicht auch beurteilen, denn die Regel wurde gewählt, weil sie dort gut abschnitt. Deshalb wird die Historie vor allem anderen in vier Teile geteilt: Training, Test, zurückgehalten und Reserve. Die Historie, die eine Regel beurteilt, ist nie die, die sie ausgewählt hat.

## Wie man sie nutzt

Legen Sie vor Beginn fest, woher die Historie kommt und wie sie geteilt wird, und halten Sie beides neben dem Ergebnis fest. Lassen Sie dieselbe Regel zweimal über dieselbe Historie laufen, und Sie sollten dieselbe Antwort bekommen; wenn nicht, kann niemand das Ergebnis prüfen, Sie selbst eingeschlossen.

## Wo sie unter den anderen Prüfungen steht

Die Historie ist der Stoff jeder Prüfung: Die Läufe ohne Information werden auf ihr bewertet, der zurückgehaltene Teil und die Reserve sind Abschnitte von ihr, und die vier einfacheren Arten zu handeln werden auf demselben Abschnitt gemessen. Papier und Live-Handel fügen danach Historie hinzu, die kein Backtest sehen konnte.

## Wo wir es nutzen

In Ultimate Trading System, der Software, die wir bauen, wird jeder Lauf mit Stimmen ohne Information wiederholt, und eine Überlebende trifft danach auf Historie, die sie nie gesehen hat, held und zuletzt reserve, gemessen an vier einfacheren Arten, denselben Abschnitt zu handeln. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Die Live-Trades kann jeder ansehen, mit Charts und ohne Anmeldung: https://ultimate-trading-system.com/demo

Der Begriff davor, die Überlebende: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-die-Überlebende-12-17

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
