# Einführung

Ein abgeleiteter Typ aus dem [Konzept „Abgeleitete Typen“][concept-derived-types] kann neben Daten auch Prozeduren enthalten. Eine Prozedur, die zu einem Typ gehört, heißt *typgebundene Prozedur*, ähnlich wie eine Methode in Python, Java oder C++.

## Eine Prozedur an einen Typ binden

Der Typ listet seine Prozeduren nach einer `contains`-Zeile innerhalb der Typdefinition auf. Die Prozeduren selbst schreibst du wie gewohnt, nach dem `contains` des Moduls:

```fortran
module counters
  implicit none

  type :: counter
    integer :: count = 0
  contains
    procedure :: increment
    procedure :: total => counter_total
  end type counter

contains

  subroutine increment(self)
    class(counter), intent(inout) :: self

    self%count = self%count + 1
  end subroutine increment

  integer function counter_total(self)
    class(counter), intent(in) :: self

    counter_total = self%count
  end function counter_total

end module counters
```

Jede `procedure`-Zeile ist eine *Bindung*.
`procedure :: increment` bindet die Subroutine `increment` unter ihrem eigenen Namen.
`procedure :: total => counter_total` bindet die Funktion `counter_total` unter dem Namen `total`.

## Das übergebene Objekt: `class`

Das erste Argument jeder gebundenen Prozedur ist der Wert, auf dem die Prozedur aufgerufen wird, das *übergebene Objekt*.
Es wird mit `class(counter)` deklariert, nicht mit `type(counter)`: `type` zu verwenden ist ein Kompilierfehler.
`class` akzeptiert außerdem Typen, die auf `counter` aufbauen, was dieses Konzept nicht behandelt; verwende vorerst immer `class` für das übergebene Objekt.

Der Name `self` ist wie in Python nur eine Konvention; `this` wie in Java und C++ ist ebenfalls üblich.
Eine Subroutine, die das Objekt verändert, deklariert es mit `intent(inout)`, eine, die es nur liest, mit `intent(in)`.

## Eine typgebundene Prozedur aufrufen

Eine typgebundene Prozedur rufst du mit `%` auf, wie eine Komponente.
Das übergebene Objekt steht nicht in der Argumentliste: Es ist der Wert vor dem `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Eine Funktion braucht ihre runden Klammern, auch ohne Argumente: `c%total` ist ein Kompilierfehler.

Die übrigen Argumente folgen wie gewohnt in den runden Klammern.
Mit einer Bindung `procedure :: add` für diese Subroutine:

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` addiert 5 zu `c%count`.

Ein Argument kann auch ein anderer Wert desselben Typs sein, deklariert mit `class(counter)` oder `type(counter)`:

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Mit einer Bindung `procedure :: same_count` vergleicht `a%same_count(b)` `a` mit `b`.

## Private Komponenten

Eine mit `private` deklarierte Komponente kann nur Code im selben Modul des Typs verwenden:

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

Außerhalb des Moduls ist `c%count` jetzt ein Kompilierfehler. Du kannst den Zähler also nur noch über `increment` und `add` ändern und nur über `total` lesen.
So können die Prozeduren des Moduls entscheiden, wie sich der Zähler ändern darf: `add` könnte zum Beispiel eine negative Zahl ignorieren.

Einem Strukturkonstruktor kannst du außerhalb des Moduls keinen Wert für eine private Komponente mitgeben.
Deshalb stellt ein Modul normalerweise eine Funktion bereit, die einen neuen Wert erzeugt.
Sie ist eine gewöhnliche Modulfunktion, keine Bindung, denn es gibt noch keinen Wert, auf dem sie aufgerufen werden könnte:

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
