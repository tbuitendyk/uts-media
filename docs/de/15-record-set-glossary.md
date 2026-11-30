# Ein Begriff für die Prüfung einer Handelsregel: der Datensatz

_Ein Datensatz hält das Ergebnis eines Schritts zusammen mit dem Namen des Datensatzes fest, aus dem er entstanden ist, sodass sich jedes Ergebnis bis zu den Preisen und Einstellungen zurückverfolgen lässt, die es erzeugt haben. Was das bringt._

Einer Zahl ohne Herkunft ist schwer zu trauen. Man weiß nicht, welche Preise sie erzeugt haben, welche Einstellungen, von welchem früheren Schritt sie abhängt.

## Was er bedeutet

Ein Datensatz ist das Ergebnis eines Arbeitsschritts, festgehalten zusammen mit dem Namen des Datensatzes, aus dem er entstanden ist. Der erste Schritt liest Preise; der nächste liest den Datensatz des ersten; und so weiter. Jeder verweist auf den vorigen, bis zurück zu den Preisen und den Einstellungen.

## Warum er zählt

Forschung an Handelsregeln hat viele Schritte, und Schritte werden wiederholt. Ohne Kette von Datensätzen vergleicht man leicht ein Ergebnis aus einem Lauf mit einer Eingabe aus einem anderen oder vergisst, auf welcher Historie eine Regel gewählt wurde. Mit der Kette lässt sich ein Ergebnis zurückverfolgen und neu berechnen, und ein Fehler in einem frühen Schritt zeigt sich in allem, was darauf aufbaut.

## Wie man ihn nutzt

Bewahren Sie das Ergebnis jedes Schritts auf und schreiben Sie hinein, was er gelesen hat. Überschreiben Sie nie einen Datensatz; legen Sie einen neuen an. Wenn ein Ergebnis überrascht, gehen Sie die Kette zurück, bevor Sie ihm glauben: welche Preise, welche Einstellungen, welcher frühere Datensatz. Fehlt ein Glied, ist das Ergebnis noch kein Beleg.

## Wo er unter den anderen Prüfungen steht

Er hält die anderen zusammen. Die Durchläufe ohne Information, das gepflanzte Muster, der zurückgehaltene Teil, die Reserve und die einfacheren Arten erzeugen Datensätze, und das Greenlight friert die Kette hinter einer bestandenen Regel ein.

## Wo wir ihn verwenden

Ultimate Trading System, die Software, die wir entwickeln, lässt Construct in drei Stufen laufen, und jede Stufe schreibt einen Datensatz, den die nächste liest. Jeder Datensatz nennt den, aus dem er entstanden ist, sodass sich ein Ergebnis bis zu den Preisen und Einstellungen zurückverfolgen lässt, die es erzeugt haben. In dem, was läuft, steckt keine KI, und gleiche Eingaben geben jedes Mal dieselbe Antwort. Die kostenlose Probephase braucht kein Konto bei einer Börse. Gerechnet wird auf einer eigenen Maschine; gehostet wird nichts: https://ultimate-trading-system.com

Der Begriff davor, der Durchlauf ohne Information: https://telegra.ph/Ein-Begriff-für-die-Prüfung-einer-Handelsregel-der-Durchlauf-ohne-Information-11-29

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
