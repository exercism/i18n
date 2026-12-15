# Eigene Iteratoren

Iteratoren benutzt du schon seit `bird-survey`.
Jetzt schreibst du selbst einen.

## yield

Ein Iterator sieht aus wie eine Routine, mit zwei Unterschieden: Sein Name endet auf `!`, und er übergibt Werte mit `yield` statt mit `return`.

```sather
   rising!(start : INT) : INT is
      size ::= start;
      loop
         yield size;
         size := size * 2;
      end;
   end;
```

`yield` gibt einen Wert an die Schleife, die den Iterator aufgerufen hat, und **wartet** dann.
Wenn diese Schleife wieder an der Reihe ist, macht der Iterator direkt nach dem `yield` weiter, und alles ist genau so, wie er es verlassen hat: seine Variablen, seine eigene Schleife, seine Position.

Genau das ist ein Iterator: eine Routine, die mittendrin pausieren und dann fortgesetzt werden kann.
Ein Teig, der jede Stunde doppelt so groß wird, hat die Werte 50, dann 100, dann 200, und `size` merkt sich, wo er gerade steht:

```sather
   loop
      3.times!;
      #OUT + BAKERY::rising!(50) + " ";
   end;
   -- 50 100 200
```

`rising!` endet nie von selbst. Die Schleife hier endet, sobald `times!` endet.

## Beenden

Ein Iterator endet auf eine von zwei Arten.

**Auslaufen.**
Wenn die eigene Schleife des Iterators endet oder die Routine ihr Ende erreicht, ist er vorbei, und die Schleife, die ihn aufgerufen hat, endet sofort.

**quit.**
`quit` beendet ihn auf der Stelle, ohne etwas zu übergeben.

```sather
   fits!(trays : ARRAY{INT}, room : INT) : INT is
      used ::= 0;
      loop
         tray ::= trays.elt!;
         used := used + tray;
         if used > room then quit; end;
         yield tray;
      end;
   end;
```

Das übergibt die Größen der Tabletts, die in einen Ofen kommen, bis das nächste nicht mehr passen würde, und hört dann auf.
Wenn ihm zuerst die Tabletts ausgehen, endet er ebenfalls.
`quit` ist für einen Iterator das, was `return` für eine Routine ist, nur dass es keinen Wert mitführt: Es bleibt nichts mehr zu übergeben.

## once

Ein Argument, das mit `once` markiert ist, wird nur ein einziges Mal berechnet, nämlich beim Start der Schleife, und nicht bei jedem Durchlauf:

```sather
   rising!(once start : INT) : INT is
```

Nutze es für alles, was sich zwischen den Durchläufen nicht ändert; das trifft auf die meisten Argumente zu.
Die Iteratoren der Bibliothek tun es auch: `upto!(once i : SAME)`.

## Iteratoren ohne Wert

Ein Iterator muss nicht unbedingt etwas übergeben.
`times!` ist so einer, und dein eigener Iterator kann ebenfalls so einer sein:

```sather
   batches!(once count : INT) is
      loop
         count.times!;
         yield;
      end;
   end;
```

Ein bloßes `yield` übergibt nichts und lässt die Schleife einfach weiterlaufen.

## Wo die Position sitzt

Jede *Stelle im Programm*, die einen Iterator aufruft, behält ihre eigene Position. Deshalb läuft derselbe Iterator zweimal durch, wenn du ihn im selben Schleifenblock zweimal aufrufst.
Jetzt wird klar, warum: Die beiden Aufrufe sind zwei getrennte pausierte Routinen.
