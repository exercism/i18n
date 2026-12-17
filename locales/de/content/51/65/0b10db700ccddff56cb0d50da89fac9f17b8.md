# Einführung

## Bedingte Anweisungen

### Vergleichsoperatoren

Fortran hat sechs Vergleichsoperatoren, die zwei Zahlen vergleichen und ein `logical`-Ergebnis liefern, wie im [Konzept der booleschen Werte][concept-booleans] beschrieben:

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

„Ungleich“ ist `/=`, nicht `!=` wie in vielen anderen Sprachen: In Fortran beginnt `!` einen Kommentar.

Wenn in einem Vergleich ein `integer` und ein `double precision` aufeinandertreffen, wird die Ganzzahl zuerst umgewandelt, wie bei arithmetischen Operationen im [Konzept der Zahlen][concept-numbers].

Die Ergebnisse von `double precision`-Berechnungen sind selten exakt, deshalb solltest du sie nicht mit `==` vergleichen.
Prüfe stattdessen, ob ihre Differenz kleiner ist als eine kleine Zahl, die *Toleranz* genannt wird, etwa `1.0d-9`, also 0.000000001:

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

Vergleiche werden nach arithmetischen Operationen und vor logischen Operatoren wie `.and.` und `.or.` ausgewertet, deshalb brauchen diese Ausdrücke keine runden Klammern:

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

Vergleiche lassen sich nicht verketten: `1 <= n <= 5` ist ein Compilerfehler, der in einer `if`-Anweisung nur `Syntax error in IF-expression` lautet.
Schreibe stattdessen `1 <= n .and. n <= 5`.

### Das `if`-Konstrukt

Ein `if`-Konstrukt führt einen Block von Anweisungen nur dann aus, wenn eine Bedingung wahr ist.
Die Bedingung steht immer in runden Klammern, gefolgt von `then`.
Sie muss vom Typ `logical` sein: `if (n)`, wobei `n` ein `integer` ist, ist ein Compilerfehler.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

`else if`-Blöcke prüfen weitere Bedingungen, und ein `else`-Block wird ausgeführt, wenn keine davon wahr ist.
Fortran prüft die Bedingungen von oben nach unten und führt nur den Block der ersten Bedingung aus, die wahr ist.

```fortran
integer function sign_of(n)
  integer, intent(in) :: n

  if (n < 0) then
    sign_of = -1
  else if (n == 0) then
    sign_of = 0
  else
    sign_of = 1
  end if
end function sign_of

! sign_of(-5)  ! => -1
! sign_of(0)   ! => 0
! sign_of(42)  ! => 1
```

In einer Funktion solltest du sicherstellen, dass jeder Pfad das Ergebnis setzt.
Sonst kann die Funktion einen bedeutungslosen Wert zurückgeben.

### Die `if`-Anweisung

Für eine einzelne Anweisung gibt es eine einzeilige Form ohne `then` und ohne `end if`:

```fortran
if (n < 0) n = 0
```

Sie kann kein `else` haben.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
