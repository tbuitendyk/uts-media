# Was ein API-Schlüssel einer Börse können sollte und was nicht

_Jedes Programm, das für Sie handelt, hält einen Schlüssel zu Ihrem Börsenkonto. Was dieser Schlüssel darf, entscheidet, was schiefgehen kann. Eine kurze Anleitung, ihn zu begrenzen._

Jedes Programm, das für Sie Orders aufgibt, ob ein eigenes Skript, ein Bot oder eine Handelsplattform, braucht einen Schlüssel zu Ihrem Konto bei der Börse. Die meisten legen diesen Schlüssel einmal an, setzen die Häkchen, mit denen das Programm läuft, fügen ihn ein und sehen ihn nie wieder an. Dabei ist dieser Schlüssel nun das wichtigste Teil der ganzen Einrichtung, denn was er darf, setzt die Grenze dessen, was schiefgehen kann.

## Drei Fragen an jeden Schlüssel

**Was darf er?** Viele Börsen teilen die Rechte eines Schlüssels in Gruppen: Guthaben und Verlauf lesen, handeln und Geld hinausbewegen (Auszahlungen und Überweisungen). Ein Programm, das handelt, braucht die ersten beiden. Das dritte braucht es nie. Ein Schlüssel, der auszahlen darf, macht aus jedem Fehler, jedem Leck und jedem gestohlenen Laptop einen Weg, auf dem Geld Ihr Konto verlässt. Auch ein Schlüssel, der nur handeln darf, kann Schaden anrichten, aber das Geld bleibt, wo es ist, und Sie können den Schlüssel widerrufen und die Positionen schließen.

**Von wo darf er benutzt werden?** Viele Börsen erlauben, einen Schlüssel an feste Netzwerkadressen zu binden, sodass er von überall sonst abgewiesen wird. Läuft das Programm auf einer Maschine mit fester Adresse, binden Sie den Schlüssel daran. Eine Kopie nützt dann dem, der sie gemacht hat, weit weniger.

**Wer kann ihn lesen?** Ein Schlüssel ist ein Passwort, das nicht von selbst abläuft. Zählen Sie die Orte, an denen er liegt: eine Konfigurationsdatei, ein Backup, ein Chat, in dem Sie ihn sich selbst geschickt haben, ein Server der Firma, deren Software ihn benutzt. Jede Kopie ist ein Weg, auf dem er durchsickern kann. Je weniger Stellen ihn im Klartext lesen können, desto besser.

## Gewohnheiten, die daraus folgen

- Ein Schlüssel pro Programm und Zweck. Wird einer bekannt, widerrufen Sie genau einen und wissen, was er berührt hat.
- Ein Schlüssel nur zum Lesen für alles, was nur liest: Übersichten, Steuerwerkzeuge, Analysen. Mehr braucht er nicht.
- Nie ein Auszahlungsrecht auf einem Schlüssel zum Handeln. Verlangt ein Programm eines, fragen Sie, wozu.
- Prüfen Sie, was ein Schlüssel darf, auch nachdem Sie ihn angelegt haben, nicht nur dabei. Ein Häkchen ist schnell falsch gesetzt, und Einstellungen ändern sich.
- Widerrufen Sie Schlüssel, die Sie nicht mehr nutzen. Ein vergessener Schlüssel auf einem alten Rechner ist immer noch ein Schlüssel.
- Schützen Sie das Börsenkonto selbst mit einer Authenticator-App, damit niemand, der nur Ihr Passwort hat, einen neuen Schlüssel anlegen kann.

## Prüfen statt vertrauen

Die beste Regel ist eine, die die Software für Sie prüft, nicht eine, an die Sie denken müssen. Ein Programm kann die Börse fragen, was ein Schlüssel darf, bevor es ihn benutzt, und sich weigern, mit einem zu laufen, der Geld hinausbewegen darf. Dann wird aus einem falschen Häkchen auf einer Einstellungsseite eine Fehlermeldung und kein Risiko, das Sie tragen, ohne es zu wissen.

So geht Ultimate Trading System, die Software, die wir bauen, mit Schlüsseln um. Ihr Handelsrechner fragt die Börse, was jeder Schlüssel darf, und weist einen zurück, der Geld auszahlen oder überweisen kann; die Schlüssel, die er behält, können handeln, aber kein Geld hinausbewegen. Die Schlüssel sind in Ihrem Browser mit dem Schlüssel Ihres eigenen Handelsrechners verschlossen; der Server reicht sie nur durch, behält nichts und könnte sie nicht lesen, selbst wenn er es versuchte. Die Handels-Engine läuft auf einem Rechner Ihrer Wahl und verbindet sich nach außen; zu ihr verbindet sich nie etwas. Die kostenlose Probephase braucht gar kein Konto bei einer Börse, denn Konstruktion und Papierbücher arbeiten mit öffentlichen Daten, und gerechnet wird auf einer eigenen Maschine: https://ultimate-trading-system.com

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
