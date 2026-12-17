# Bevezetés

## Select Case

### A `select case` szerkezet

Amikor egy értéket több konstanssal kell összehasonlítani, a `select case` szerkezet gyakran áttekinthetőbb, mint az `else if` blokkok láncolata, amelyet a [Feltételes elágazások fogalma][concept-conditionals] című rész ismertet:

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

A `select case` után álló érték a *szelektor*.
A Fortran lefuttatja annak a `case` blokkját, amelynek értékei egyeznek vele, majd az `end select` után folytatja.

- Egy `case` több értéket is felsorolhat, vesszővel elválasztva.
- A `case default` akkor fut le, ha egyetlen másik `case` sem illeszkedik.
  Ha nincs ilyen, és semmi sem illeszkedik, akkor semmi sem fut le.
- A C és a JavaScript `switch`-étől, valamint a Java hagyományos `switch`-étől eltérően az egyik blokk soha nem fut bele a következőbe, ezért nincs `break`.
- Egy érték sem szerepelhet egynél több `case`-ben: a fordító hibát jelez.

### Tartományok

Egy `case` egy értéktartományra is illeszkedhet, amelyet kettősponttal írunk le, és amelynek mindkét végpontja benne van.
Bármelyik végpont elhagyható:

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

### Stringek

A szelektor csak `integer`, `character` vagy `logical` típusú lehet, nem lebegőpontos szám.
A string szelektor összehasonlítása minden értékkel ugyanúgy történik, ahogyan az `==` összehasonlítaná; erről a [Stringek fogalma][concept-strings] című részben olvashatsz:

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

A `case`-ekben szereplő értékeknek konstansoknak kell lenniük, például literáloknak: változó nem használható.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
