# Einführung

## Zeichenketten

### Der Typ `character`

Der Typ für Zeichenketten in Fortran heißt `character`.
Ein Zeichenketten-Literal schreibst du zwischen doppelte oder einfache Anführungszeichen:

```fortran
"Hello"
'Hello'
```

Jeder Wert vom Typ `character` hat eine *Länge*, die zu seinem Typ gehört.
Eine Variable, die mit `character(len=n)` deklariert wird, enthält immer genau `n` Zeichen.
Ein kürzerer Wert wird am Ende mit Leerzeichen aufgefüllt, ein längerer wird abgeschnitten:

```fortran
character(len=8) :: word

word = "Fortran"    ! => "Fortran ", with one blank added
```

Ohne Längenangabe, wie in `character :: initial`, ist die Länge 1.

Eine Konstante kann ihre Länge mit `len=*` aus ihrem Wert übernehmen:

```fortran
character(len=*), parameter :: track = "Fortran"   ! the length is 7
```

In diesem Lehrplan werden Ergebnisse, die Zeichenketten sind, mit doppelten Anführungszeichen dargestellt, damit man Leerzeichen am Ende erkennen kann.

### Zeichenketten als Argumente und Ergebnisse

Eine Funktion, die eine Zeichenkette entgegennimmt, deklariert sie mit `len=*`, damit sie eine Zeichenkette beliebiger Länge akzeptiert.

Eine Variable, die mit `character(len=:), allocatable` deklariert wird, hat eine *verzögerte Länge*: Sie nimmt die Länge dessen an, was ihr zugewiesen wird.
Eine Funktion, die eine Zeichenkette zurückgibt, deklariert ihr Ergebnis meist auf diese Weise, damit das Ergebnis genau so lang ist, wie es sein muss.
Eine solche Funktion braucht die `result`-Klausel, die dem Ergebnis einen eigenen Namen gibt, damit es wie jede andere Variable deklariert werden kann.
In diesem Beispiel heißt das Ergebnis `greeting`, und die Funktion setzt es, indem sie `greeting` zuweist, nicht `greet`:

```fortran
function greet(name) result(greeting)
  character(len=*), intent(in) :: name
  character(len=:), allocatable :: greeting

  greeting = "Hello, " // name // "!"
end function greet

! greet("Ada")  ! => "Hello, Ada!"
```

### Länge und Leerzeichen

| Funktion      | Ergebnis                                            |
| ------------- | --------------------------------------------------- |
| `len(s)`      | die Länge von `s`, einschließlich aller Leerzeichen am Ende |
| `trim(s)`     | `s` ohne die Leerzeichen am Ende                    |
| `adjustl(s)`  | `s`, wobei die Leerzeichen am Anfang ans Ende verschoben sind |

```fortran
len(word)                   ! => 8
trim(word)                  ! => "Fortran"
adjustl("   padded")        ! => "padded   "
trim(adjustl("   padded"))  ! => "padded"
```

`adjustl` behält die Länge der Zeichenkette bei, daher entfernt `trim(adjustl(s))` die Leerzeichen an beiden Enden.

### Zeichenketten verknüpfen

Der Operator `//` verknüpft zwei Zeichenketten.
Die Länge des Ergebnisses ist die Summe ihrer Längen, daher bleiben Leerzeichen am Ende der ersten Zeichenkette in der Mitte stehen:

```fortran
word // "!"         ! => "Fortran !", with word as above
trim(word) // "!"   ! => "Fortran!"
```

### Teilzeichenketten

`s(i:j)` ist der Teil von `s` von Position `i` bis Position `j`, wobei beide Enden eingeschlossen sind.
Die Positionen beginnen bei 1, und jedes Ende kann weggelassen werden:

```fortran
word(1:4)   ! => "Fort"
word(5:)    ! => "ran ", to the end
word(:3)    ! => "For", from the start
word(2:2)   ! => "o", a single character
```

Wenn `j` kleiner als `i` ist, ist die Teilzeichenkette leer.
Andernfalls müssen beide Positionen innerhalb der Zeichenkette liegen: Der Compiler kann sie meist nicht prüfen, und eine falsche Position liefert ein falsches Ergebnis oder einen Absturz.

### Suchen

`index(s, sub)` liefert die Position, an der `sub` zum ersten Mal in `s` vorkommt, oder `0`, wenn es nicht vorkommt:

```fortran
index("Hello, world", "o")   ! => 5
index("Hello", "z")          ! => 0
```

### Zeichenketten vergleichen

`==` und `/=` vergleichen Zeichenketten.
Bevor Fortran zwei Zeichenketten unterschiedlicher Länge vergleicht, füllt es die kürzere mit Leerzeichen auf, daher machen Leerzeichen am Ende keinen Unterschied:

```fortran
"abc" == "abc   "   ! => .true.
```
