# Warum es in der Handelsforschung zählt, dass gleiche Eingaben die gleiche Antwort geben

_Ein Backtest, der beim zweiten Lauf ein anderes Ergebnis liefert, ist keine Messung. Warum Reproduzierbarkeit vor jeder anderen Prüfung kommt und wie man sie erreicht._

Sie lassen am Montag einen Backtest laufen, und er sagt, eine Regel funktioniert. Am Freitag lassen Sie ihn mit, wie Sie glauben, denselben Einstellungen noch einmal laufen, und die Zahlen sind andere. Nicht völlig andere, nur so viel anders, dass Sie nicht mehr wissen, welcher Sie glauben sollen. Die meisten zucken mit den Schultern und nehmen die bessere. Genau an diesem Schulterzucken geht viel Handelsforschung leise schief.

## Ein Ergebnis, das sich nicht wiederholen lässt, ist kein Ergebnis

Jede Prüfung, die sich bei einer Handelsregel lohnt, ist ein Vergleich. Man vergleicht die Regel mit dem, was zufällige Entscheidungen auf denselben Kursen getan hätten, mit einer Historie, die sie nie gesehen hat, mit einer einfacheren Art, denselben Abschnitt zu handeln. Ein Vergleich bedeutet nur dann etwas, wenn beide Seiten gleich gemessen werden. Wandert die Messung selbst von einem Lauf zum nächsten, lässt sich nicht sagen, ob ein Unterschied von der Regel kommt oder von der Wanderung.

Reproduzierbarkeit ist deshalb keine Feinheit für später. Sie kommt zuerst, weil jede andere Prüfung auf ihr ruht.

## Woher die Abweichung kommt

Die üblichen Ursachen sind unspektakulär, und gerade deshalb fallen sie nicht auf:

- **Daten, die sich unbemerkt ändern.** Der Anbieter korrigiert eine Kerze, füllt eine Lücke, rechnet einen Split heraus, oder ein Download bricht einen Tag zu früh ab. Dasselbe Skript auf „denselben“ Daten rechnet nun mit anderen Daten.
- **Zufall ohne festen Startwert.** Mischen, zufällige Aufteilungen, Modelltraining mit zufälligem Start. Jeder Lauf zieht andere Zahlen, wenn man sie nicht festlegt.
- **Einstellungen, die nirgends stehen.** Ein Standardwert, der sich mit einem Bibliotheks-Update geändert hat, ein Parameter, der in einer Notebook-Zelle verstellt und nie gespeichert wurde, eine Gebührenannahme, die nur im Kopf von jemandem existiert.
- **Aufrufe nach außen während des Laufs.** Alles, was während des Tests einen Dienst nach einer Antwort fragt, kann morgen anders antworten.
- **Versteckte Reihenfolge.** Code, der Dateien oder Wörterbücher in der Reihenfolge durchläuft, in der das System sie liefert, kann leicht abweichende Summen ergeben.

## Wie reproduzierbare Forschung aussieht

- Die genauen Kurse eines Tests, oder einen Fingerabdruck davon, neben dem Ergebnis speichern.
- Jeden Zufalls-Startwert festlegen und notieren.
- Jede Einstellung in die Ausgabe schreiben, auch die Standardwerte, die man nicht angefasst hat.
- Den Lauf in sich geschlossen halten: Während er arbeitet, wird nichts von außen geholt oder abgefragt.
- Jede Stufe festhalten lassen, welche frühere Ausgabe sie gelesen hat, damit sich jede Zahl bis zu den Kursen und Einstellungen zurückverfolgen lässt, aus denen sie entstand.
- Bevor man einem neuen Ergebnis traut, es zweimal laufen lassen. Stimmen die beiden Läufe nicht überein, erst den Grund finden, bevor man fragt, ob die Regel etwas taugt.

Nichts davon macht aus einer schlechten Regel eine gute. Es macht die Frage „Taugt diese Regel?“ überhaupt erst beantwortbar.

## Wie wir dafür gebaut haben

Ultimate Trading System, die Software, die wir bauen, ist darum herum entworfen. Training, Bewertung, Simulation und Ausführung sind schlichte Arithmetik auf Marktdaten, ohne dass während des Laufs etwas von außen aufgerufen wird, und gleiche Eingaben geben jedes Mal die gleiche Antwort. Jeder Datensatz nennt den, aus dem er hervorging, sodass sich ein Ergebnis bis zu den Kursen und Einstellungen zurückverfolgen lässt, die es erzeugt haben, und eine Freigabe ist eine feste Momentaufnahme der Konfiguration, der Datensätze dahinter und der Version, auf der sie geprüft wurde. Die kostenlose Probephase führt Konstruktion und Papierbücher mit öffentlichen Daten aus, auf einer eigenen Maschine: https://ultimate-trading-system.com

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
