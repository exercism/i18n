# Einführung

Lineare Algebra ist die Mathematik der Vektoren und Matrizen, und Fortran hat eingebaute Funktionen für ihre gebräuchlichsten Operationen.

## Vektoren

Ein Vektor, etwa ein Punkt oder eine Richtung in der Ebene, ist ein eindimensionales Array, meist vom Typ `double precision`.
Vektoren zu addieren oder einen Vektor mit einer Zahl zu multiplizieren funktioniert elementweise, wie im [Konzept „Array-Operationen“][concept-array-operations] beschrieben:

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` und `norm2`

`dot_product` multipliziert zwei Vektoren gleicher Größe elementweise und addiert die Ergebnisse:

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

Das Skalarprodukt zweier Vektoren der Länge 1 ist 1, wenn sie in dieselbe Richtung zeigen, 0, wenn sie im rechten Winkel zueinander stehen, und -1, wenn sie in entgegengesetzte Richtungen zeigen.

`norm2` liefert die Länge eines Vektors, also die Quadratwurzel aus der Summe der Quadrate seiner Elemente.
Teilt man einen Vektor durch seine Länge, erhält man einen Vektor der Länge 1, der in dieselbe Richtung zeigt; das nennt man *Normalisieren* des Vektors:

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

Wie `sum` nimmt `norm2` ein `dim`-Argument, sodass `norm2(m, dim=1)` die Länge jeder Spalte einer Matrix `m` liefert.

## Matrixmultiplikation: `matmul`

`a * b` multipliziert zwei Matrizen elementweise, und das ist nicht das Matrizenprodukt.
`matmul(a, b)` dagegen: Jedes Element des Ergebnisses ist das Skalarprodukt einer Zeile von `a` und einer Spalte von `b`.
Also muss die Anzahl der Spalten von `a` gleich der Anzahl der Zeilen von `b` sein, und das Ergebnis hat die Zeilen von `a` und die Spalten von `b`:

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

Das `&` am Zeilenende setzt die Anweisung in der nächsten Zeile fort.

`matmul` multipliziert auch eine Matrix mit einem Vektor, den es dabei als Spalte behandelt:

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Rotation

Die Multiplikation mit einer *Rotationsmatrix* dreht Vektoren in der Ebene um den Ursprung.
Diese Matrix dreht sie um einen Winkel θ gegen den Uhrzeigersinn:

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` und `cos` nehmen den Winkel im *Bogenmaß*: eine volle Drehung entspricht 2π, und ein rechter Winkel ist π/2.
Fortran hat keine Konstante für π, aber `acos`, der Arkuskosinus, liefert sie, denn der Winkel, dessen Kosinus -1 ist, ist π.
Eine `parameter`-Konstante kann von einer solchen eingebauten Funktion berechnet werden:

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Ergebnisse vergleichen

Wie das [Konzept „Zahlen“][concept-numbers] erklärt, sind die Ergebnisse von Berechnungen mit `double precision` selten exakt, wie `cos(pi / 2)` zeigt.
Vergleiche sie deshalb mit einer Toleranz und nicht mit `==`:

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
