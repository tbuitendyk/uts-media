# Ein Begriff für die Prüfung einer Handelsregel: die Überanpassung

_Überanpassung liegt vor, wenn eine Regel das Rauschen der Historie lernt, auf der sie gebaut wurde, statt etwas, das sich wiederholt. Sie sieht genau dort am besten aus, wo sie entstand, und versagt anderswo. Wie man sie erkennt._

Jeder Abschnitt der Markthistorie hat seine Zufälle: eine Reihe von Tagen, die zufällig in eine Richtung lief, ein Muster, das ein paar Mal hielt und nie wieder. Eine Regel kann solche Zufälle lernen, als wären es Gesetze.

## Was sie bedeutet

Überanpassung liegt vor, wenn eine Regel sich so eng an die bestimmte Historie anpasst, auf der sie gebaut wurde, dass sie deren Rauschen einfängt statt etwas, das sich wiederholt. Je mehr Einstellungen eine Regel hat und je mehr davon eine Suche probiert, desto leichter lässt sich Rauschen perfekt anpassen.

## Warum sie zählt

Eine überangepasste Regel sieht genau dort am besten aus, wo sie gemacht wurde, und nirgends sonst. Ihr Backtest kann schön sein und ihre Zukunft schwach, weil die gelernten Zufälle nicht wiederkommen. Sie ist der häufigste Grund, warum ein Backtest enttäuscht.

## Wie man sie erkennt

Vergleichen Sie die Regel mit derselben Suche auf Signalen ohne jede Information: Schneidet bloßes Glück etwa gleich gut ab, hat die Regel nichts gelernt. Beurteilen Sie sie auf Historie, die sie nie gesehen hat und die erst geöffnet wird, wenn alle Entscheidungen gefallen sind. Schauen Sie auf ihre Nachbarn: Eine Regel, die nur bei einer exakten Einstellung funktioniert, passt meist Rauschen an. Ziehen Sie von zwei etwa gleich guten Regeln die einfachere vor.

## Wo sie unter den anderen Prüfungen steht

Fast jede andere Prüfung gibt es, um sie zu fangen: Die Durchläufe ohne Information messen, wie gut sich Rauschen anpassen lässt, Held und Reserve prüfen auf Historie, die die Anpassung nie berührt hat, und die einfacheren Arten zeigen, ob die Regel etwas Schlichtes schlägt.

## Wo wir sie verwenden

In Ultimate Trading System, der Software, die wir entwickeln, wird jeder Durchlauf mit Stimmen wiederholt, die keine Information tragen, und eine überlebende Regel stellt sich dann Historie, die sie nie gesehen hat, Held und zuletzt Reserve, gemessen an vier einfacheren Arten, denselben Zeitraum zu handeln. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Der Begriff davor, der Look-ahead: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-der-Look-ahead-12-05

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
