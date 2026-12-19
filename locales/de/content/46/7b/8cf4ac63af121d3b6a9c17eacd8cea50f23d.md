# Tests

Jede Übung hat ein Testprogramm, `test.sno`.
Es liest deine Lösungsdatei, kompiliert sie mit `CODE` und führt sie für jeden Testfall einmal aus.

Vor jedem Durchlauf setzt das Testprogramm die Variablen, die deine Lösung liest: diejenigen, deren Namen mit `INPUT.` beginnen, etwa `INPUT.YEAR`, und `PROPERTY`, den Namen der Eigenschaft, die getestet wird.
Deine Lösung legt ihre Antwort in `RESULT` ab.
Der Stub jeder Übung zeigt die Eingabevariablen, die er verwendet.

## Tests ausführen

Führe im Ordner der Übung Folgendes aus:

```shell
snobol4 test.sno
```

Das Programm gibt eine Zeile pro Test aus, die mit `... OK` oder `... FAIL` endet, und danach eine Zusammenfassung wie `9 tests. 9 passes, 0 failures.`.
Sein Exit-Status ist die Anzahl der Fehlschläge.

Um nur einige Tests auszuführen, gib ihre Nummern an:

```shell
snobol4 test.sno 2 5 7
```

Um die Tests und ihre Nummern aufzulisten:

```shell
snobol4 test.sno -list
```

## Deine Lösung allein ausführen

Die erste Zeile jedes Stubs liest die Eingabe von der Tastatur, wenn du die Lösung allein ausführst:

```snobol4
 INPUT.YEAR = IDENT(DESCRIPTION) INPUT
```

Das Testprogramm setzt `DESCRIPTION`, deshalb schlägt `IDENT` während der Tests fehl und die Zeile bewirkt nichts.
Um deine Antwort zu sehen, wenn du `snobol4 leap.sno` ausführst und ein Jahr eingibst, füge `OUTPUT = RESULT` direkt vor der `END`-Zeile hinzu.

## Deine Lösung schreiben

- Behalte deine gesamte Lösung oberhalb der `END`-Zeile der Lösungsdatei.
- Springe aus deiner Lösung nicht zu `END`.
  Lass sie bis zum Ende ihrer letzten Anweisung durchlaufen oder springe zu einem eigenen Label, das du direkt vor `END` platzierst.
- Kommentarzeilen, die mit `*` beginnen, und Fortsetzungszeilen, die mit `+` oder `.` beginnen, funktionieren wie in jedem SNOBOL4-Programm.
- Variablen behalten ihre Werte von einem Test zum nächsten, also setze jede Variable, bevor du sie verwendest.
