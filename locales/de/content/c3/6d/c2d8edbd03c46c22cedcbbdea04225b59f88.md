# Lambdas und `apply`

In Tcl musst du nicht immer ein benanntes `proc` definieren, wenn du nur eine kurze Transformation oder eine Vergleichsfunktion brauchst. Du kannst eine anonyme Funktion (ein **Lambda**) als Liste darstellen und sie mit `apply` aufrufen.

## Lambdas definieren und aufrufen (`apply`)

Ein Lambda ist eine Liste aus zwei Elementen `{argList body}`, und `apply lambda ?arg ...?` führt es mit den übergebenen Argumenten aus:

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

Genau wie bei `proc` unterstützt `argList` mehrere Parameter, Standardwerte (`{x {step 1}}`) und variadische `args`:

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## Lambdas mit `lmap`, `lfilter` und `lsort -command` verwenden

Weil ein Lambda nur ein Listenwert ist, kannst du es in einer Variablen speichern, an eine Prozedur übergeben und innerhalb von `lmap` oder `lfilter` anwenden:

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

Um eine Liste mit einer eigenen Sortierreihenfolge zu sortieren, akzeptiert `lsort` die Option `-command cmdPrefix`.
Ein **Befehlspräfix** ist ein Befehl (samt eventuellen vorangestellten Argumenten), an den `lsort` die beiden verglichenen Elemente als zusätzliche Argumente anhängt.
Dein Vergleichsbefehl muss eine negative Ganzzahl zurückgeben, wenn das erste Element vor dem zweiten kommt, `0`, wenn beide gleich sind, oder eine positive Ganzzahl, wenn das erste danach kommt.

Übergib `[list apply $cmp]` als Befehlspräfix, um mit einem Lambda zu sortieren:

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

Beachte, dass `[list apply $byScoreDesc]` auf sichere Weise ein Befehlspräfix aus zwei Elementen baut, ohne String-Interpolation.
