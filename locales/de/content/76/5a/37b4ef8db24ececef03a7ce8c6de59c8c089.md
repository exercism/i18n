# Einführung

## Namensräume

Standardmäßig liegen Prozeduren und Variablen auf oberster Ebene in Tcl im globalen Namensraum (`::`).
Wenn Programme wachsen, riskiert man Namenskollisionen, wenn alles in `::` liegt.
Namensräume gruppieren zusammengehörige Befehle und Variablen in separate Gültigkeitsbereiche, ähnlich wie Module oder Pakete in anderen Sprachen.

### Einen Namensraum erstellen (`namespace eval`)

Verwende `namespace eval name script`, um einen Namensraum zu erstellen (falls er noch nicht existiert), und führe `script` darin aus:

```tcl
namespace eval math {
    proc double {x} {
        return [expr {$x * 2}]
    }
}

puts [math::double 21]
# => 42
```

Innerhalb von `namespace eval` definiert `proc` Befehle in diesem Namensraum statt in `::`.
Außerhalb des Namensraums rufst du den Befehl auf, indem du seinen Namen mit `::` qualifizierst, zum Beispiel `math::double` oder `::math::double`.
Wenn du `namespace eval` erneut mit demselben Namen aufrufst, öffnet Tcl den vorhandenen Namensraum erneut und führt das neue Skript darin aus.

### Namensraumvariablen (`variable`)

Verwende `variable` innerhalb von `namespace eval`, um eine Variable mit Gültigkeit im Namensraum zu deklarieren, und verwende `variable` innerhalb eines `proc`, um eine Verknüpfung zu dieser Namensraumvariablen herzustellen:

```tcl
namespace eval counter {
    variable value 0

    proc next {} {
        variable value
        incr value
        return $value
    }
}

puts [counter::next]
# => 1
puts [counter::next]
# => 2
```

Innerhalb eines `proc` verknüpft `variable value` den lokalen Namen `value` mit `counter::value`, also der Variable im Namensraum, in dem die Prozedur definiert ist, nicht im Namensraum des Aufrufers.

### Befehle und Ensembles exportieren

Statt Aufrufer zu zwingen, `math::double` oder `counter::next` einzutippen, kannst du einen Namensraum mit `namespace export` und `namespace ensemble create` als einen einzigen Befehl mit Unterbefehlen bereitstellen (genau wie `string` oder `dict`):

```tcl
namespace eval math {
    namespace export double square
    namespace ensemble create

    proc double {x} {
        return [expr {$x * 2}]
    }

    proc square {x} {
        return [expr {$x * $x}]
    }

    proc helper {x} {
        return [expr {$x + 1}]
    }
}

puts [math double 5]
# => 10
puts [math square 5]
# => 25
```

Nur exportierte Befehle werden zu Unterbefehlen des `math`-Ensembles; `helper` bleibt im Namensraum privat (`math::helper`).
Du kannst mehrere Befehle in `namespace export` auflisten oder `*` übergeben, um alle Befehle im Namensraum zu exportieren.

### Importieren und der aktuelle Namensraum

Du kannst mit `namespace import` auch die exportierten Befehle aus einem anderen Namensraum direkt in den aktuellen Gültigkeitsbereich holen:

```tcl
namespace import math::double
puts [double 7]
# => 14
```

Innerhalb eines Namensraums oder einer Prozedur gibt `namespace current` den vollqualifizierten Namen des aktuellen Namensraums zurück (zum Beispiel `::math` oder `::`).
