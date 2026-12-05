# Arrays

Tcl-Arrays sind assoziative Hash-Tabellen (String-Schlüssel auf Wert), die auf der Ebene von Variablen umgesetzt sind.
Jedes Element `arr(key)` verhält sich wie eine eigene Variable und lässt sich direkt mit `set`, `append`, `lappend`, `incr` und `unset` bearbeiten.

## Array-Syntax und Schlüssel-Substitution

Innerhalb von `$arr(key)` oder `set arr(key) value` führt Tcl für `key` eine Variablen- und Befehlssubstitution durch, aber keine Worttrennung:

```tcl
set fruit "red apple"
set qty($fruit) 4
puts $qty($fruit)
# => 4
```

Setz Schlüssel in Klammern nicht in Anführungszeichen (`$qty("red apple")` sucht einen Schlüssel, dessen Name die doppelten Anführungszeichen wörtlich enthält!).
Wenn du ein Array-Element direkt vor Buchstaben oder Ziffern einsetzen willst, setz die ganze Referenz in geschweifte Klammern: `${qty(red apple)}kg`.

## Die wichtigsten `array`-Unterbefehle

- `array set arrName list`: füllt `arrName` aus einer Schlüssel-Wert-Liste mit gerader Länge. Der Aufruf `array set arrName {}` erzeugt ein leeres Array, wenn `arrName` noch nicht existiert.
- `array get arrName ?pattern?`: exportiert die passenden Einträge als flache Schlüssel-Wert-Liste (die Reihenfolge ist nicht festgelegt).
- `array names arrName ?mode? ?pattern?`: gibt die passenden Schlüssel zurück (`-exact`, `-glob` oder `-regexp`; Standard ist `-glob`).
- `array size arrName`: gibt die Anzahl der Elemente zurück (`0`, wenn `arrName` nicht existiert).
- `array exists arrName`: gibt `1` zurück, wenn `arrName` ein Array ist, und `0`, wenn es ein Skalar ist oder nicht existiert.
- `array unset arrName ?pattern?`: löscht die passenden Elemente oder, wenn `pattern` fehlt, die ganze Array-Variable.
- `array default set arrName value` (Tcl 9 / 8.7): legt einen Standardwert fest, der zurückgegeben wird, wenn ein fehlender Schlüssel über `$arrName(missing)` gelesen wird.

## Fehlersuche mit `parray` und dem globalen Array `env`

`parray arrName ?pattern?` gibt jedes passende Element von `arrName` nach Schlüssel sortiert auf der Standardausgabe aus. Das ist praktisch, wenn du in `tclsh` interaktiv nach Fehlern suchst.

Tcl stellt die Umgebungsvariablen eines Prozesses über das eingebaute globale Array `env` bereit:

```tcl
global env
if {[info exists env(HOME)]} {
    puts $env(HOME)
}
```

Wenn du `env(VAR)` änderst, ändert sich auch die Umgebung, die von Tcl gestartete Kindprozesse erben.

## Arrays übergeben und zwischen `array` und `dict` wählen

Arrays sind keine Werte. Deshalb kannst du weder `return $myArray` schreiben noch `$myArray` als Argument an eine Prozedur übergeben.
Stattdessen hast du zwei Möglichkeiten:

1. Mit `array get` und `array set` zwischen Array und Liste bzw. Dict umwandeln, oder
2. Den **Namen** des Arrays übergeben und ihn in der aufgerufenen Prozedur mit `upvar` verknüpfen.

In modernem Tcl (8.5+ und 9.x) nimmst du `dict` für strukturierte Daten, die als Wert durch Prozeduren fließen oder verschachtelt sein müssen, und `array` für lokale veränderliche Tabellen, `env` oder an Variablen gebundene Bindings (etwa `-textvariable` oder `vwait`).
