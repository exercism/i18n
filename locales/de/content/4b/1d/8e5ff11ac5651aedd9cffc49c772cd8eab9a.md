# Überblick

Eine Prozedur kann eine andere Prozedur als Argument annehmen und sie aufrufen.
So kann eine Prozedur eine Aufgabe auf viele Arten erledigen: eine beliebige Funktion auf jedes Element eines Arrays anwenden, die Elemente zählen, die einen beliebigen Test bestehen, oder die Fläche unter einer beliebigen Kurve bestimmen.

Sprachen wie Python, JavaScript und Julia behandeln Funktionen als Werte, die man in Variablen speichern, aus anderen Funktionen zurückgeben und an Ort und Stelle als anonyme Funktionen oder Lambdas schreiben kann.
Fortran ist eingeschränkter:

- eine Prozedur kann als Argument übergeben werden, und genau das behandelt dieses Konzept;
- anonyme Funktionen oder Lambdas gibt es nicht, daher muss jede übergebene Prozedur auf die übliche Weise geschrieben und benannt werden;
- eine Prozedur kann keine andere Prozedur zurückgeben, und das, was einer Variablen, die eine Prozedur enthält, am nächsten kommt, ist ein *Prozedurzeiger*, den dieser Lehrplan nicht behandelt.

Damit ähneln Prozedurargumente in Fortran eher Funktionszeigern in C als Funktionen in Python.

## Eine Prozedur übergeben

Hier ist eine Funktion, die eine andere Funktion `f` auf jedes Element eines Arrays anwendet, ähnlich wie `map` in Python und JavaScript:

```fortran
function apply_to_all(f, values) result(results)
  interface
    integer function f(x)
      integer, intent(in) :: x
    end function f
  end interface
  integer, intent(in) :: values(:)
  integer :: results(size(values))
  integer :: i

  do i = 1, size(values)
    results(i) = f(values(i))
  end do
end function apply_to_all
```

Das Argument `f` wird mit einem `interface`-Block deklariert.
Der Block wiederholt die erste Zeile und die Deklarationen einer Funktion, aber nicht ihren Rumpf: Er legt fest, welche Art von Funktion `f` sein muss, hier eine Funktion, die ein `integer` entgegennimmt und ein `integer` zurückgibt.
Innerhalb von `apply_to_all` wird `f` wie jede andere Funktion aufgerufen.

Der Aufrufer übergibt den Namen einer Funktion, ohne Klammern oder Argumente:

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

Der Compiler prüft, ob die übergebene Funktion zur Schnittstelle passt: ihre Argumente, deren Typen und Intent-Angaben sowie den Typ ihres Ergebnisses.
Eine Abweichung ist ein Compilerfehler, zum Beispiel `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Subroutinen können auf dieselbe Weise übergeben werden, mit einem `subroutine` im Schnittstellenblock.

## Abstrakte Schnittstellen

Das Ausschreiben des Schnittstellenblocks für jedes Prozedurargument wird schnell mühsam.
Eine *abstrakte Schnittstelle*, die einmal im Modul vor `contains` deklariert wird, gibt der Schnittstelle einen Namen:

```fortran
module mapping
  implicit none

  abstract interface
    integer function int_function(x)
      integer, intent(in) :: x
    end function int_function

    logical function int_test(x)
      integer, intent(in) :: x
    end function int_test
  end interface

contains

  ...

end module mapping
```

Die Namen `int_function` und `int_test` sind Namen von Schnittstellen, nicht von echten Funktionen.
Eine `procedure`-Deklaration deklariert dann ein Argument mit dieser Schnittstelle:

```fortran
integer function count_if(test, values)
  procedure(int_test) :: test
  integer, intent(in) :: values(:)
  integer :: i

  count_if = 0
  do i = 1, size(values)
    if (test(values(i))) count_if = count_if + 1
  end do
end function count_if

logical function is_even(x)
  integer, intent(in) :: x

  is_even = mod(x, 2) == 0
end function is_even

! count_if(is_even, [1, 2, 3, 4, 6])   ! => 3
```

`procedure(int_test) :: test` bedeutet dasselbe wie ein Schnittstellenblock für `test`, ist aber kürzer, und alle Prozeduren, die einen Test entgegennehmen, können dieselbe Schnittstelle verwenden.

## Ein Beispiel: Numerische Integration

Prozedurargumente sind ein altes und verbreitetes Muster in wissenschaftlichem Code, der oft eine Berechnung braucht, die für jede Funktion funktioniert.
Die Trapezregel nähert die Fläche unter einer Kurve an, indem sie die Flächen dünner Trapeze addiert:

```fortran
abstract interface
  double precision function real_function(x)
    double precision, intent(in) :: x
  end function real_function
end interface

...

double precision function trapezoid(f, a, b, n)
  procedure(real_function) :: f
  double precision, intent(in) :: a, b
  integer, intent(in) :: n
  double precision :: h
  integer :: i

  h = (b - a) / n
  trapezoid = (f(a) + f(b)) / 2
  do i = 1, n - 1
    trapezoid = trapezoid + f(a + i * h)
  end do
  trapezoid = trapezoid * h
end function trapezoid

double precision function cube(x)
  double precision, intent(in) :: x

  cube = x**3
end function cube

! trapezoid(cube, 0d0, 1d0, 100)   ! => 0.250025..., close to the exact 0.25
```

## Optionale Prozedurargumente

Ein Prozedurargument kann `optional` sein, wie im [Konzept der optionalen Argumente][concept-optional-arguments], und mit `present` lässt sich prüfen, ob es angegeben wurde:

```fortran
integer function transform(x, f)
  integer, intent(in) :: x
  procedure(int_function), optional :: f

  if (present(f)) then
    transform = f(x)
  else
    transform = x
  end if
end function transform

! transform(5)           ! => 5
! transform(5, square)   ! => 25
```

## Reine Prozedurargumente

Eine reine Prozedur aus dem [Konzept der elementaren Prozeduren][concept-elemental-procedures] darf nur reine Prozeduren aufrufen, und dazu gehören auch ihre Prozedurargumente.
Die Schnittstelle muss also `pure` angeben:

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Eine reine Prozedur mit einem als `procedure(int_function)` deklarierten Argument führt zu einem Compilerfehler: `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`.
Und eine Funktion zu übergeben, die nicht rein ist, während die Schnittstelle `pure` angibt, ist eine Schnittstellenabweichung.

## Was übergeben werden kann

- Jede Prozedur in einem Modul, ob Funktion oder Subroutine, solange sie zur Schnittstelle passt.
- Eine elementare Prozedur, die du selbst schreibst, kann nicht übergeben werden: Das ist ein Compilerfehler, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Schreibe stattdessen eine Funktion, die nicht elementar ist, oder eine reine Funktion, und übergib diese.
- Nur einige eingebaute Funktionen können übergeben werden, und nur nach einer `intrinsic`-Deklaration, etwa `intrinsic :: dsqrt` in der aufrufenden Prozedur.
  Der übergebene Name muss ein *spezifischer* Name für einen Typ sein: `sqrt` übergibt die Quadratwurzel eines Standard-`real`, daher ist es für `double precision` `dsqrt` und für den Absolutwert eines `integer` `iabs`.
  Viele eingebaute Funktionen wie `max` und `min` können gar nicht übergeben werden: `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Meist ist es einfacher, die eingebaute Funktion in eine eigene Funktion zu verpacken und diese zu übergeben.

### Interne Prozeduren

Eine Prozedur kann eigene Prozeduren enthalten, zwischen einer `contains`-Anweisung und ihrer eigenen `end`-Anweisung.
Diese *internen Prozeduren* können die Variablen der Prozedur nutzen, die sie enthält, und seit Fortran 2008 können sie als Argumente übergeben werden:

```fortran
integer function scaled_sum(values, factor)
  integer, intent(in) :: values(:)
  integer, intent(in) :: factor

  scaled_sum = sum(apply_to_all(times_factor, values))

contains

  integer function times_factor(x)
    integer, intent(in) :: x

    times_factor = x * factor
  end function times_factor
end function scaled_sum

! scaled_sum([1, 2, 3], 10)   ! => 60
```

`times_factor` nutzt `factor`, ein Argument von `scaled_sum`, was in Fortran einem Closure am nächsten kommt.
Aber GFortran baut solche Aufrufe mit kleinen Codestücken auf dem Stack, und der Linker warnt, dass das Programm `requires executable stack`.
Manche Systeme weigern sich, solche Programme auszuführen, daher solltest du interne Prozeduren als Argumente mit Vorsicht verwenden.

## Weiterführende Literatur

- [Fortran-lang: Prozeduren][ref-fortran-organising-code]
- [Intel Fortran: Abstrakte Schnittstellen][web-intel-abstract-interface]
- [Intel Fortran: `PROCEDURE`-Deklaration][web-intel-procedure]
- [Wikipedia: Funktion höherer Ordnung][wiki-higher-order-function]
- [Wikipedia: Trapezregel][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
