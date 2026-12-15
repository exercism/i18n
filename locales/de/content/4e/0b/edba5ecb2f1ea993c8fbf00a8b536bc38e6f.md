# Iteratoren

Ein Array mit einem Zähler zu durchlaufen, kostet vier Zeilen Verwaltungsaufwand, bevor die eigentliche Arbeit beginnt:

```sather
   i ::= 0;
   loop
      until!(i >= crops.size);
      #OUT + "Sow " + crops[i] + "\n";
      i := i + 1;
   end;
```

Der Zähler, die Abbruchbedingung und der Schritt haben nichts mit dem Aussäen von Samen zu tun. Ein **Iterator** erledigt alle drei.

```sather
   loop
      crop ::= crops.elt!;
      #OUT + "Sow " + crop + "\n";
   end;
```

`elt!` liefert bei jedem Durchlauf ein Element und beendet die Schleife, wenn keine mehr da sind. Kein Zähler und keine Möglichkeit, über das Ende des Arrays hinauszulaufen.

## Frag zuerst den Iterator

Wenn einem Iterator die Werte ausgehen, endet die Schleife genau dort, mitten in der Zeile, die ihn aufgerufen hat. Was diese Zeile bis dahin getan hat, bleibt getan. Sather arbeitet eine Zeile von links nach rechts ab, deshalb passiert in

```sather
   -- don't
   loop
      #OUT + "Sow " + crops.elt! + "\n";
   end;
```

`"Sow "` wurde bereits ausgegeben, als `elt!` nichts mehr findet, und die Ausgabe endet mit einem überzähligen `Sow `. Nimm den Wert wie oben in einer eigenen Zeile in eine Variable auf und verwende ihn dann. Wenn diese Zeile die Schleife beendet, ist noch nichts passiert.

## Das Ausrufezeichen

Das `!` kennzeichnet einen Iterator. Dir sind schon drei begegnet, `until!`, `while!` und `break!`, und für sie gilt dieselbe Regel: **Ein Iterator darf nur innerhalb einer Schleife aufgerufen werden.** `crops.elt!` außerhalb einer Schleife zu schreiben, ist ein Fehler.

Ein Iterator, der innerhalb einer Schleife aufgerufen wird, wird bei jedem Durchlauf nach einem Wert gefragt. Wenn er keinen mehr hat, endet die Schleife sofort, egal an welcher Stelle im Schleifenblock der Aufruf steht.

## Vier für den Anfang

`elt!` liefert die Elemente eines Arrays oder eines Strings, und zwar der Reihe nach.

```sather
   loop
      #OUT + crops.elt! + "\n";
   end;
```

Die Elemente eines Strings sind seine Zeichen. Auf einem String liefert `elt!` daher bei jedem Durchlauf ein `CHAR`:

```sather
   loop
      letter ::= "leeks".elt!;      -- 'l', 'e', 'e', 'k', 's'
      #OUT + letter.upper + "\n";
   end;
```

`upto!` zählt. `1.upto!(3)` liefert 1, 2, 3 und beendet dann die Schleife.

```sather
   loop
      bed ::= 1.upto!(3);
      #OUT + "Water bed " + bed + "\n";
   end;
```

Wenn nur die Anzahl der Durchläufe zählt, ist `times!` einfacher. `3.times!` führt die Schleife dreimal aus und liefert gar nichts, sodass du keine Variable benennen musst. Es ist eine eigenständige Anweisung:

```sather
   loop
      3.times!;
      #OUT + "Knock\n";
   end;
```

`0.times!` beendet die Schleife sofort, sodass der Schleifenblock gar nicht ausgeführt wird.

Wenn du von `0` bis `.size - 1` zählst, bekommst du die Positionen eines Arrays. Das ist praktisch, wenn neben dem Wert auch die Position zählt:

```sather
   loop
      i ::= 0.upto!(crops.size - 1);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

`downto!` zählt in die andere Richtung. `3.downto!(1)` liefert 3, 2, 1. Wenn du von `.size - 1` bis `0` herunterzählst, besuchst du die Positionen von hinten nach vorn. Das ist der schnelle Weg, das *letzte* von etwas zu finden: Hör beim ersten an, das dir auf dem Weg nach hinten begegnet.

```sather
   loop
      i ::= (crops.size - 1).downto!(0);
      #OUT + "Bed " + i + ": " + crops[i] + "\n";
   end;
```

Die runden Klammern sind wichtig. Ohne sie zählt `crops.size - 1.downto!(0)` von `1` herunter, nicht von der letzten Position, weil der Aufruf vor der Subtraktion stattfindet.

`stepto!` zählt in Schritten beliebiger Größe. `1.stepto!(9, 2)` liefert 1, 3, 5, 7, 9: von `1` bis `9`, immer zwei auf einmal. Es hält an, bevor es über das Ende hinausgeht, daher liefert `1.stepto!(10, 4)` die Werte 1, 5, 9. Ein negativer Schritt zählt herunter: `10.stepto!(0, -5)` liefert 10, 5, 0.

```sather
   loop
      bed ::= 1.stepto!(9, 2);
      #OUT + "Water bed " + bed + "\n";   -- every other bed
   end;
```

Alle vier sind ganz normale Routinen, die zufällig auf `!` enden. Also werden alle vier mit einem Punkt aufgerufen, auf einem Array oder auf einer Zahl.

## Das Ergebnis behalten

Die Schleife endet von selbst, also muss alles, was darin berechnet wird, in einer Variable gespeichert werden, die **außerhalb** deklariert ist. Sonst verschwindet es, wenn die Schleife endet.

```sather
   has_leeks ::= false;           -- outside
   loop
      if crops.elt! = "leeks" then has_leeks := true; end;
   end;
   return has_leeks;
```

## Einen String aufteilen

`(s + c).split!(c)` liefert die Teile des Strings `s`, getrennt durch das Zeichen `c`, wobei jeder Teil mit `c` endet:

```sather
   ("who am i" + ' ').split!(' ')      -- "who ", "am ", "i "
   ("who am i " + ' ').split!(' ')     -- "who ", "am ", "i "
```

Entferne das letzte Zeichen jedes Teils, um die Wörter einzeln zu erhalten:

```sather
   loop
      piece ::= (phrase + ' ').split!(' ');
      word ::= piece.head(piece.size - 1);
      #OUT + "[" + word + "]\n";
   end;
```
