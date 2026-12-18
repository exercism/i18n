# Einführung

## Array-Masken

Eine *Maske* ist ein `logical`-Array, das bestimmte Elemente eines anderen Arrays auswählt, nämlich die Elemente, bei denen die Maske `.true.` ist.
Ein Vergleich auf einem ganzen Array ergibt eine Maske, wie im [Konzept „Array-Operationen“][concept-array-operations]:

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

Viele eingebaute Funktionen wie `mod` arbeiten ebenfalls auf jedem Element eines Arrays, und `.and.`, `.or.` und `.not.` kombinieren Masken elementweise:

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### Das Argument `mask`

Reduktionen wie `sum`, `product`, `maxval` und `minval` nehmen ein optionales Argument `mask`, wodurch sie nur die Elemente verwenden, bei denen die Maske `.true.` ist.
Es wird mit seinem Namen `mask=` geschrieben, so wie `dim=` bei `maxloc`:

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Elemente auswählen: `pack`

`pack(array, mask)` liefert ein neues Array mit den Elementen, bei denen die Maske `.true.` ist, in ihrer ursprünglichen Reihenfolge:

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

Die Größe des Ergebnisses ist die Anzahl der Elemente, bei denen die Maske `.true.` ist; diese Anzahl liefert `count`.

### Elementweise auswählen: `merge` und `where`

`merge(tsource, fsource, mask)` wählt für jedes Element das Element aus `tsource`, wo die Maske `.true.` ist, und das Element aus `fsource`, wo sie `.false.` ist.
Ein einzelner Wert zählt in jedem Element als dieser Wert:

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

Die `where`-Anweisung erledigt dieselbe Aufgabe, indem sie ein Array verändert: Sie weist nur den Elementen einen Wert zu, bei denen die Maske `.true.` ist, und lässt die anderen unverändert.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Suchen: `findloc`

`findloc(array, value, dim=1)` liefert die Position des ersten Elements, das gleich `value` ist, oder `0`, wenn es keines gibt.
Wie bei `maxloc` sorgt `dim=1` dafür, dass es einen einzelnen `integer` zurückgibt:

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Wenn du eine Maske nach `.true.` durchsuchst, findest du das erste Element, das eine Bedingung erfüllt:

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
