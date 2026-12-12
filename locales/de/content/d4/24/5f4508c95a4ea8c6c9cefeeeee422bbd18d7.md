# Einleitung

Fortran war die erste weit verbreitete höhere Programmiersprache.
Sie erschien erstmals 1957 und wird bis heute weiterentwickelt und viel genutzt, vor allem im wissenschaftlichen Rechnen.

Dieser Track verwendet eine moderne Form der Sprache, den Fortran-2008-Standard.
Dein Code wird mit dem GNU-Fortran-Compiler GFortran kompiliert und getestet.

## Module

In diesem Track ist jede Lösung ein *Modul*, ein benannter Container für Konstanten und Funktionen.
Die Tests stehen in einem eigenen Programm, das dein Modul verwendet.

```fortran
module geometry
  implicit none

  ! Constants go here

contains

  ! Functions go here

end module geometry
```

- `implicit none` weist den Compiler an, einen Fehler zu melden, wenn du vergisst, einen Namen zu deklarieren.
  Füge es immer ein.
- `contains` trennt die Deklarationen von den Funktionen.
- `!` beginnt einen Kommentar, der bis zum Ende der Zeile reicht.
  In diesem Lehrplan zeigt `! =>` in einem Codebeispiel den Wert eines Ausdrucks.

Die Übungsdateien enthalten dieses Gerüst bereits für dich.

## Deklarationen

Fortran ist statisch typisiert: Jede Variable hat einen festen Typ, den du *deklarierst*, bevor du die Variable verwendest.
Dieses Konzept verwendet nur einen Typ, `integer`, für ganze Zahlen.

```fortran
integer :: width
```

Das Attribut `parameter` deklariert eine Konstante.
Ihr muss ein Wert zugewiesen werden, der sich nie ändern kann:

```fortran
integer, parameter :: sides = 4
```

## Arithmetik

`+`, `-` und `*` addieren, subtrahieren und multiplizieren, und Klammern gruppieren, wie du es erwartest.

```fortran
2 + 3 * 4    ! => 14
(2 + 3) * 4  ! => 20
```

## Funktionen

Hier ist ein Modul mit einer Konstante und zwei Funktionen.
Die erste ermittelt die Strecke um ein Quadrat herum, die zweite die Strecke um einen Rahmen herum, der außerhalb des Quadrats mit einem Abstand auf jeder Seite liegt:

```fortran
module geometry
  implicit none

  integer, parameter :: sides = 4

contains

  integer function perimeter(length)
    integer, intent(in) :: length

    perimeter = sides * length
  end function perimeter

  integer function frame_length(length, gap)
    integer, intent(in) :: length
    integer, intent(in) :: gap
    integer :: outer_length

    outer_length = length + 2 * gap
    frame_length = perimeter(outer_length)
  end function frame_length

end module geometry
```

Ruft man die Funktionen auf, ergeben sich diese Ergebnisse:

```fortran
perimeter(3)        ! => 12
frame_length(3, 1)  ! => 20
```

- Die erste Zeile gibt den Typ des Ergebnisses an, dann den Namen der Funktion und ihre Argumente.
- Alle Deklarationen stehen am Anfang, vor allen anderen Anweisungen.
- Auch jedes Argument muss deklariert werden.
  `intent(in)` besagt, dass die Funktion es nur liest.
- Eine Funktion kann eigene Variablen deklarieren, etwa `outer_length`, für Werte, die sie unterwegs braucht.
- Um das Ergebnis festzulegen, weist du dem Namen der Funktion selbst einen Wert zu.
  Du kannst `return` nicht mit einem Wert schreiben, wie du es in Python, Java oder JavaScript tun würdest.
- Funktionen können die Konstanten des Moduls verwenden und einander in beliebiger Reihenfolge aufrufen.

Üblicherweise bestehen Namen aus kleingeschriebenen Wörtern, die durch Unterstriche getrennt sind, wie `frame_length`.
