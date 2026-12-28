# "Zurückverfolgen: Ein Handelsergebnis ist nur so gut wie die Aufzeichnung, woher es kommt"

_Ein Backtest, den man nicht genau wiederholen kann, ist eine Behauptung, kein Beleg. Was in der Praxis verloren geht, eine einfache Gewohnheit, die es festhält, und warum man so eine still geänderte Regel entdeckt._

Vor Monaten haben Sie einen Backtest laufen lassen, und das Ergebnis sah gut aus. Heute wollen Sie ihn wiederholen, jemandem zeigen oder verstehen, warum die Live-Trades anders aussehen. Sie öffnen den Ordner und finden drei Kursdateien, zwei Versionen des Skripts und eine Einstellungsdatei, die seitdem bearbeitet wurde. Welche davon haben dieses Ergebnis erzeugt? Wenn Sie das nicht sagen können, ist das Ergebnis kein Beleg mehr. Es ist die Erinnerung an eine Zahl.

## Ein Ergebnis, das sich nicht wiederholen lässt, ist eine Behauptung

Ein Beleg ist etwas, das ein anderer, oder Sie selbst später, nachprüfen kann. Ein Backtest-Ergebnis lässt sich nur prüfen, indem man dasselbe auf denselben Daten noch einmal laufen lässt und dieselbe Antwort erhält. Ist irgendein Teil davon unsicher, erbt jede spätere Entscheidung, die darauf aufbaut, den Zweifel, und niemand weiß, wie groß er ist.

Das wiegt schwerer, als es scheint, denn Ergebnisse sind empfindlich. Eine kleine Änderung an den Daten oder an einer Einstellung kann ein gutes Ergebnis in ein gewöhnliches verwandeln. Ohne Aufzeichnung lässt sich nicht sagen, ob die Regel aufgehört hat zu funktionieren oder ob man einfach nicht mehr die Regel laufen lässt, die man getestet hat.

## Was in der Praxis verloren geht

- **Die Kurse.** Welche Datei, aus welcher Quelle, wann geladen. Daten werden korrigiert, erweitert und neu geladen, und derselbe Name kann unterschiedliche Inhalte verbergen.
- **Die Einstellungen.** Jeder Parameter, jede Schwelle, jede Kostenannahme, auch die, die auf dem Standardwert geblieben sind.
- **Der Code.** Welche Version des Skripts lief. Eine spätere Korrektur ändert jedes Ergebnis, das danach entsteht.
- **Der Schritt davor.** Viele Ergebnisse bauen auf einem früheren auf: eine kurze Liste aus einer ersten Suche, ein Filter, der in einem ersten Durchlauf eingestellt wurde. Geht diese frühere Ausgabe verloren, lässt sich das Ergebnis nicht nachbauen.
- **Was verworfen wurde.** Die Varianten, die probiert und fallen gelassen wurden. Ein Ergebnis, das aus vielen ausgewählt wurde, wiegt weniger als eines, das allein getestet wurde, und nur die Aufzeichnung der anderen zeigt, wie viele es waren.

## Eine einfache Gewohnheit

Dafür braucht man keine besonderen Werkzeuge, nur eine Regel, die man jedes Mal befolgt.

- **Jedes Ergebnis trägt eine Notiz seiner Eingaben.** Die Datendatei und ihr Datum, die Einstellungen, die Codeversion.
- **Jedes Ergebnis nennt das Ergebnis, aus dem es hervorging.** Baut es auf einem früheren Schritt auf, verweist es auf dessen gespeicherte Ausgabe, die wiederum auf ihre eigenen Eingaben verweist, bis zurück zu den Kursen.
- **Ein Ergebnis wird eingefroren, sobald es beurteilt ist.** Hat man entschieden, dass es gut genug ist, um danach zu handeln, wird es nicht mehr bearbeitet. Eine geänderte Regel ist ein neues Ergebnis mit eigener Aufzeichnung und wird neu beurteilt.
- **Gleiche Eingaben, gleiche Antwort.** Wenn dasselbe zweimal laufen zu lassen zwei Antworten geben kann, beheben Sie das zuerst. Bis dahin sagt der Rest der Aufzeichnung wenig.

## Warum es sich lohnt

Die Aufzeichnung beantwortet die Frage, die später am meisten zählt: Was genau haben Sie getestet? Wenn sich eine Regel live anders verhält als im Backtest, ist der erste Verdacht, dass es nicht dieselbe Regel ist. Eine Einstellung wurde verschoben, die Daten haben sich geändert, ein Filter kam nach dem Test dazu. Mit Aufzeichnung vergleicht man beides und sieht es sofort. Ohne sie kann man wochenlang den Markt für eine Änderung verantwortlich machen, die man selbst vorgenommen hat.

Sie hält einen auch ehrlich gegenüber dem Glück. Ein Ergebnis, das bis zu seinen Eingaben zurückverfolgt werden kann, zeigt, wie es gefunden wurde, einschließlich der Versuche davor.

## Wie wir es machen

Ultimate Trading System, die Software, die wir bauen, führt diese Aufzeichnung für Sie. Jeder Datensatz nennt den, aus dem er hervorging, sodass sich ein Ergebnis bis zu den Kursen und Einstellungen zurückverfolgen lässt, die es erzeugt haben. Ein Greenlight ist eine feste Momentaufnahme: die Konfiguration, die Datensätze dahinter und das Release, auf dem sie bestätigt wurde. In dem, was läuft, steckt keine KI: gleiche Eingaben geben die gleiche Antwort.

Jeder kann die Live-Trades mit Charts in der Demo ansehen, ohne sich anzumelden: https://ultimate-trading-system.com/demo. Sie werden gezeigt, wie sie sind, die guten und die schlechten, als Aufzeichnung und nicht als Versprechen. Die kostenlose Probephase läuft auf einer eigenen Maschine und braucht kein Börsenkonto.

Dies ist Software, keine Finanzberatung. Der Handel birgt ein erhebliches Verlustrisiko, und das Bestehen dieser Tests ist keine Garantie für künftige Ergebnisse.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-de): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
