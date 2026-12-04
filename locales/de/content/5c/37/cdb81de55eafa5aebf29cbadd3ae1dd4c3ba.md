# Listen-Iteration

Tcl behandelt die Iteration über Listen als ein allgemeines, zusammensetzbares Muster, das `foreach`, `lmap` und `lfilter` gemeinsam nutzen.
Zusammen mit `lseq` zum Erzeugen numerischer Bereiche kannst du mit diesen Befehlen Listen aufbauen, umformen, filtern und durchlaufen, ohne manuelle Indexzähler oder veränderliche Akkumulatorvariablen.

## `foreach` mit mehreren Variablen

In ihrer allgemeinen Form nimmt `foreach` ein oder mehrere Paare aus Variablenliste und Werteliste vor dem Schleifenblock entgegen:

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

Wenn eine Liste gruppierte Datensätze hintereinander speichert (etwa Schlüssel-Wert-Paare, Koordinaten oder flache Tabellen), übergib als `varlist1` eine Liste von Variablennamen in geschweiften Klammern:

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

Wenn die Länge der Liste kein exaktes Vielfaches der Anzahl der Variablen ist, werden die übrigen Variablen im letzten Durchlauf auf `""` gesetzt:

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## `foreach` mit mehreren Listen

Um zwei oder mehr Listen im Gleichschritt zu durchlaufen, wechselst du vor dem Schleifenblock zwischen Argumenten für Variablenlisten und Wertelisten ab:

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

Die Schleife läuft so viele Iterationen, wie die längste Liste erfordert.
Kürzere Listen liefern `""`, sobald ihre Elemente aufgebraucht sind.
Du kannst auch das Entpacken mehrerer Variablen und die Iteration über mehrere Listen in einem einzigen `foreach`-Aufruf kombinieren:

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## Listen mit `lmap` umformen

`lmap` verwendet dieselbe Syntax wie `foreach`, gibt aber eine neue Liste zurück, die das Ergebnis des Schleifenblocks aus jeder Iteration enthält:

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

Wenn du innerhalb von `lmap` `continue` verwendest, wird für diese Iteration kein Element angehängt, und `break` beendet die Schleife vorzeitig und gibt die bisher gesammelten Elemente zurück:

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

Greife lieber zu `lmap`, statt eine leere Liste zu initialisieren und innerhalb von `foreach` `lappend` aufzurufen.
Beachte, dass `lmap` wertbasiert arbeitet und die Eingabeliste nicht verändert.

## Listen mit `lfilter` filtern (Tcl 9.1)

`lfilter` (eingeführt in Tcl 9.1) hat dieselbe Schleifensyntax:

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

Es wertet `body` bei jeder Iteration aus und behält die Elemente, bei denen das Skript einen wahren booleschen Wert zurückgibt:

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### Wichtige Feinheiten von `lfilter`

- **Der Schleifenblock ist ein Tcl-Skript, kein `expr`-Ausdruck**: Schreib `{expr {$n > 3}}`, nicht `{$n > 3}`.
  Ein nackter Ausdruck wie `{$n > 3}` versucht, die eingesetzte Zahl als Befehlsnamen aufzurufen, und schlägt fehl.
- **Sammeln bei mehreren Variablen und Listen**: Wenn `lfilter` mehrere Variablen oder mehrere Listen verwendet, wird nur der Wert der **ersten Variable in der ersten Variablenliste** in das Ergebnis übernommen:

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` und `break`**: Genau wie bei `lmap` überspringt `continue` das aktuelle Element (ohne es zu behalten), und `break` bricht die Iteration vorzeitig ab und gibt die bisher gesammelten Elemente zurück.

## Sequenzen mit `lseq` erzeugen (Tcl 9.0)

`lseq` (eingeführt in Tcl 9.0) erzeugt eine Liste von Zahlen (Ganzzahlen oder Gleitkommazahlen), ohne dass du eine `for`-Schleife brauchst:

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

Du kannst auch eine Schrittweite mit `by` oder eine feste Anzahl von Elementen mit `count` angeben:

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### Häufige Stolperfallen bei `lseq`

- **Richtung und Vorzeichen der Schrittweite**: `lseq 5 to 1` schreitet automatisch mit `-1` voran, aber wenn du eine explizite `by`-Schrittweite angibst, deren Vorzeichen vom Endwert wegführt (etwa `lseq 1 to 5 by -1`), gibt `lseq` eine leere Liste `{}` zurück.
- **Kein `from`-Schlüsselwort**: `lseq` nimmt `start` direkt als erstes Argument (`lseq 1 to 5`, nicht `lseq from 1 to 5`).
- **Rundung bei Gleitkommazahlen**: Wie bei jeder IEEE-754-Gleitkomma-Arithmetik können sich bei Bruchschritten winzige Rundungsunterschiede anhäufen; wenn du exakte Dezimalwerte brauchst, nimm lieber eine ganzzahlige `lseq` und skaliere sie innerhalb von `lmap`.
