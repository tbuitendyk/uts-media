# Ein Begriff für die Prüfung einer Handelsregel: das Nachtrainieren

_Eine Prognose kann einmal auf der Trainingshistorie trainiert werden oder in festen Abständen auf einem nach vorn gleitenden Fenster erneut. Was jede Wahl prüft und warum das Nachtrainieren nie die Historie sehen darf, an der es gemessen wird._

Märkte ändern sich. Eine Prognose, die auf einem Abschnitt der Historie trainiert wurde, muss vielleicht mit der Zeit neu lernen, oder man lässt sie besser in Ruhe. Was davon gilt, ist eine Wahl, und sie muss getroffen werden, bevor das Ergebnis bekannt ist.

## Was es bedeutet

Nachtrainieren heißt, eine Prognose im Lauf der Zeit erneut anzupassen. In der Software, die wir bauen, gibt es zwei Arten zu bauen. Statisch: Jede Prognose wird einmal trainiert, auf der ganzen Trainingshistorie. Dynamisch: Sie wird auf der ganzen Trainingshistorie trainiert und dann bei jedem Prüfintervall erneut, auf einem Abschnitt so lang wie die Trainingshistorie, nach vorn verschoben.

## Warum es wichtig ist

Eine statische Prognose prüft, ob etwas einmal Gelerntes weiter funktioniert. Eine dynamische prüft, ob eine Art zu lernen weiter funktioniert, während sich der Markt ändert. Sie beantworten verschiedene Fragen, und eine Regel, die nur auf eine Weise gut aussieht, hat schon etwas über sich verraten.

## Wie es ehrlich bleibt

Jedes Nachtrainieren darf nur Historie bis zu dem Moment nutzen, in dem es geschieht, nie etwas danach: alles andere ist Look-ahead. Prüfintervall und Fensterlänge sind Einstellungen der Regel, gewählt, bevor das Ergebnis bekannt ist, und sie treffen auf dieselben Läufe ohne Information wie jede andere Einstellung.

## Wo es zwischen den anderen Prüfungen steht

Nachtrainieren ändert, wie eine Regel gebaut wird, nicht, wie sie beurteilt wird: Eine Überlebende trifft weiter auf nie gesehene Historie, held und zuletzt reserve, und auf das Papier vor jeder echten Order.

## Wo wir es verwenden

In Ultimate Trading System, der Software, die wir bauen, wird jeder Lauf mit Stimmen ohne Information wiederholt, und eine Überlebende trifft danach auf Historie, die sie nie gesehen hat, held und zuletzt reserve, gemessen an vier einfacheren Arten, denselben Abschnitt zu handeln. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Die Live-Trades kann jeder ansehen, mit Charts und ohne Anmeldung: https://ultimate-trading-system.com/demo

Der Begriff davor, der Live-Trade: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-der-Live-Trade-12-11

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
