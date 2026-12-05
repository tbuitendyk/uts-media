# Ein Begriff für die Prüfung einer Handelsregel: der Look-ahead

_Ein Look-ahead entsteht, wenn ein Backtest eine Regel Informationen nutzen lässt, die es im Moment ihres Handelns noch nicht gab. Er lässt eine Regel viel besser aussehen als alles, was sich hätte handeln lassen. Wie er sich einschleicht und wie man ihn draußen hält._

Der schmeichelhafteste Fehler in einem Backtest ist zugleich einer der leichtesten: eine Regel etwas wissen zu lassen, das sie nicht wissen konnte.

## Was er bedeutet

Ein Look-ahead ist jede Art, wie ein Backtest eine Regel Informationen aus der Zeit nach ihrem Handeln nutzen lässt. Eine Regel, die zur Eröffnung kauft und dafür den Schlusskurs desselben Tages nutzt, ein Signal aus einer Kerze, die noch nicht fertig war, ein Filter aus der ganzen Historie samt ihrem zukünftigen Teil: Jedes davon lässt das Morgen ins Heute sickern.

## Warum er zählt

Eine Regel mit Look-ahead ist keine Regel, die irgendjemand hätte handeln können. Ihr Backtest kann bemerkenswert aussehen, und sie scheitert, sobald sie auf echte Preise trifft, weil die Information, auf die sie sich stützte, in Echtzeit schlicht nicht da ist. Schlimmer: Es sieht selten nach einem Fehler aus. Die Zahlen sind sauber, nur zu gut.

## Wie man ihn vermeidet

Fragen Sie bei jeder Eingabe: War das im Moment, in dem die Regel handelt, schon bekannt? Nutzen Sie nur geschlossene Kerzen. Berechnen Sie alles, was an Daten angepasst wird, etwa eine Skala, eine Schwelle oder eine gewählte Einstellung, nur aus Historie vor dem Moment, in dem es verwendet wird. Seien Sie besonders misstrauisch, wenn ein Ergebnis ungewöhnlich glatt ist. Ein Papierlauf auf neuen Preisen fängt, was der Backtest übersehen hat, ein Grund mehr für einen.

## Wo er unter den anderen Prüfungen steht

Es ist die Prüfung unter allen anderen: Die Durchläufe ohne Information, Held und Reserve und die einfacheren Arten bedeuten nur dann etwas, wenn keine Regel, ob echt oder zufällig, in die Zukunft sehen konnte. Die versiegelte Aufteilung hilft, indem sie ganze Abschnitte der Historie außer Reichweite hält, während eine Regel gewählt wird.

## Wo wir ihn verwenden

In Ultimate Trading System, der Software, die wir entwickeln, teilt die versiegelte Aufteilung die Historie vierfach, Train, Test, Held und Reserve, sodass die Historie, die eine Regel beurteilt, nie die ist, die sie gewählt hat, und eine überlebende Regel sich Historie stellt, die sie nie gesehen hat. Danach lassen Paper Books sie auf Papier vorwärts laufen, auf demselben Weg, den echtes Geld nimmt. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Der Begriff davor, das Papierbuch: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-das-Papierbuch-12-04

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
