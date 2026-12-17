# Einführung

## Select Case

### Das `select case`-Konstrukt

Wenn du einen Wert mit mehreren Konstanten vergleichen musst, ist ein `select case`-Konstrukt oft übersichtlicher als eine Kette von `else if`-Blöcken, wie du sie aus dem [Konzept zu Bedingungen][concept-conditionals] kennst:

```fortran
integer function days_in_month(month)
  integer, intent(in) :: month

  select case (month)
  case (2)
    days_in_month = 28
  case (4, 6, 9, 11)
    days_in_month = 30
  case (1, 3, 5, 7, 8, 10, 12)
    days_in_month = 31
  case default
    days_in_month = 0
  end select
end function days_in_month

! days_in_month(9)   ! => 30
! days_in_month(13)  ! => 0
```

Der Wert nach `select case` ist der *Selektor*.
Fortran führt den Block des `case` aus, dessen Werte zu ihm passen, und fährt danach hinter `end select` fort.

- Ein `case` kann mehrere Werte auflisten, getrennt durch Kommas.
- `case default` wird ausgeführt, wenn kein anderer `case` passt.
  Ohne `case default` passiert nichts, wenn nichts passt.
- Anders als bei `switch` in C und JavaScript und beim traditionellen `switch` in Java läuft ein Block nie in den nächsten weiter, deshalb gibt es kein `break`.
- Kein Wert darf in mehr als einem `case` vorkommen: Der Compiler meldet dann einen Fehler.

### Bereiche

Ein `case` kann auch einen Bereich von Werten treffen, geschrieben mit einem Doppelpunkt, wobei beide Enden dazugehören.
Du kannst jedes der beiden Enden weglassen:

```fortran
select case (score)
case (90:)
  letter = "A"     ! 90 or more
case (80:89)
  letter = "B"
case (:79)
  letter = "C"     ! 79 or less
end select
```

### Strings

Der Selektor muss ein `integer`, ein `character` oder ein `logical` sein, keine Gleitkommazahl.
Ein String-Selektor wird mit jedem Wert so verglichen, wie es `==` tun würde, siehe das [Konzept zu Strings][concept-strings]:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Die Werte in jedem `case` müssen Konstanten sein, etwa Literale: Eine Variable ist nicht erlaubt.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
