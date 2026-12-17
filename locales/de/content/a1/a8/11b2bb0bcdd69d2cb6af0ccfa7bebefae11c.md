# Hinweise

## Allgemein

- Lies im Bash-Handbuch über [Pipelines][pipelines] und [Listen von Befehlen][lists].
- Jeder Befehl in einer Pipeline liest die Ausgabe des Befehls davor.
- Die Befehle `grep`, `cut`, `sort`, `uniq`, `head` und `tail` erledigen jeweils eine kleine Aufgabe.
  Lies in ihren Handbuchseiten nach, um die Optionen zu finden, die du brauchst.
- Probier jede Pipeline Befehl für Befehl aus.
  Füge den nächsten Befehl erst hinzu, wenn die bisherige Ausgabe richtig aussieht.

## 1. Die Quellen der Fehler auflisten

- Behalte nur die Zeilen, die `ERROR` als Ebene haben.
- Wähle mit `cut` ein Feld aus und gib an, welches Zeichen die Felder trennt.
- `sort` hat eine Option, um doppelte Zeilen zu entfernen.

## 2. Die häufigste Ebene finden

- Wähle zuerst die Ebene jedes Eintrags aus.
- `uniq` vergleicht nur Zeilen, die direkt nebeneinanderstehen, also sortiere die Zeilen zuerst.
- `uniq` kann die Anzahl der Zeilen ausgeben, die es zusammenfasst.
  Dadurch steht die Anzahl vor jeder Zeile, nach einigen Leerzeichen.
- Sortiere die gezählten Zeilen noch einmal, diesmal nach Zahl, damit die größte Anzahl zuerst kommt.
- `head` nimmt Zeilen vom Anfang seiner Eingabe.
- Entferne die Anzahl aus der Ausgabe.
  `tr` kann wiederholte Leerzeichen zu einem zusammenziehen, und dann kann `cut` ein Feld auswählen.

## 3. Die neuesten Fehler anzeigen

- Beginne mit demselben `grep` wie in der ersten Aufgabe.
- `tail` nimmt Zeilen vom Ende seiner Eingabe, und seine Option erwartet die Anzahl der Zeilen, die genommen werden sollen.
- Um die Quelle und die Nachricht auszugeben, kann `cut` einen Bereich von Feldern auswählen: Eine Zahl gefolgt von einem Bindestrich wählt dieses Feld und jedes Feld danach aus.

## 4. Alarm schlagen

- `grep` hat eine Option, mit der es nichts ausgibt.
  Anhand seines Exit-Status kannst du erkennen, ob es etwas gefunden hat.
- Der Operator `&&` führt den nächsten Befehl nur aus, wenn der vorherige erfolgreich war.
- Der Exit-Status einer Liste von Befehlen ist der Exit-Status des letzten Befehls, der ausgeführt wurde.
  Wenn `grep` nichts findet, ist sein Exit-Status nicht null.

## 5. Die Logdatei prüfen

- Verwende dasselbe stille `grep` wie in der vorherigen Aufgabe, mit einer Option, die ein Muster auf eines der beiden Wörter passen lässt.
- Der Operator `||` führt den nächsten Befehl nur aus, wenn der vorherige fehlgeschlagen ist.
- Der Befehl `exit` beendet das Skript.
  Er nimmt ein optionales Argument, das seinen Exit-Status festlegt, und verwendet standardmäßig den vorherigen Exit-Status.

[pipelines]: https://www.gnu.org/software/bash/manual/html_node/Pipelines.html
[lists]: https://www.gnu.org/software/bash/manual/html_node/Lists.html
