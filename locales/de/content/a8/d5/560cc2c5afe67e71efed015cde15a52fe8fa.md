# Hinweise

## Allgemein

- Setze die Bedingungsausdrücke von `for` und `while` immer in geschweifte Klammern (`for {set i 0} {$i < $len} {incr i}` und `while {$days < $len}`) und packe Teilausdrücke innerhalb von Bedingungen nicht in `[expr {...}]`.
- Nimm lieber `foreach`, wenn du jedes Element einer Liste der Reihe nach durchgehst, und `for`, wenn du mit bestimmten Indexgrenzen oder eigenen Schrittweiten arbeitest.
- Tcl-Schleifenbefehle geben `""` zurück. Initialisiere deshalb eine Akkumulatorvariable vor der Schleife und gib sie danach zurück.
- Schau dir das [Konzept Schleifen][loops], das [Konzept Listen][lists] und die offiziellen Handbuchseiten zu Tcl 9.0 für [`foreach`][tcl-foreach], [`for`][tcl-for], [`while`][tcl-while], [`break`][tcl-break] und [`continue`][tcl-continue] an.

## 1. Berechne die Gesamtzahl der besuchenden Vögel

- Nutze `foreach`, um über jeden Tageswert in `$birdsPerDay` zu iterieren (übergib dabei einen Variablennamen ohne `$` als erstes Argument).
- Addiere den Wert jedes Tages mit `incr` zu einer laufenden Summe.

## 2. Berechne die Zahl der besuchenden Vögel in einer bestimmten Woche

- Berechne den Startindex für `$week` mit `expr {($week - 1) * 7}` und den exklusiven Endindex als `7` Tage später.
- Nutze eine `for`-Schleife vom Start- bis zum Endindex und hole dir jedes Element mit `lindex`.

## 3. Korrigiere einen Zählfehler

- Denk daran, dass `incr` ein Schritt-Argument akzeptiert (`incr i 2`), das du direkt in das `next`-Skript einer `for`-Schleife schreiben kannst.
- Lies das aktuelle Element mit `lindex`, addiere `1` und aktualisiere die lokale Variable `birdsPerDay` an der Stelle `$i` mit `lset`.

## 4. Finde heraus, wie viele Tage es bis zu einer Zielzahl von Vögeln gedauert hat

- Fange `$target <= 0` gleich am Anfang ab und gib `0` zurück.
- Nutze eine `while`-Schleife, die so lange weiterläuft, wie in `$birdsPerDay` noch Tage übrig sind und deine Gesamtsumme noch unter `$target` liegt (oder brich mit `break` frühzeitig ab, sobald `$total >= $target` ist).
- Prüfe nach dem Ende der Schleife, ob `$total` den Wert `$target` erreicht hat, und entscheide dann, ob du die Anzahl der Tage oder `-1` zurückgibst.

## 5. Summiere die Vogelzahlen an geschäftigen Tagen vor einem Kameraausfall

- Gehe mit `foreach` über `$birdsPerDay` und schau dir den Wert jedes Tages an.
- Wenn der Wert `-1` ist, verlasse die Schleife sofort mit `break`.
- Wenn der Wert kleiner als `5` ist, überspringe den Rest des Durchlaufs mit `continue`, bevor du ihn zu deiner Summe für geschäftige Tage addierst.

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
