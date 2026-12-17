# Introduction

## Select Case

### La structure `select case`

Lorsqu'il faut comparer une valeur à plusieurs constantes, une structure `select case` est souvent plus claire qu'une chaîne de blocs `else if`, comme dans le [concept des conditionnelles][concept-conditionals] :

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

La valeur qui suit `select case` est le *sélecteur*.
Fortran exécute le bloc du `case` dont les valeurs correspondent, puis continue après `end select`.

- Un `case` peut énumérer plusieurs valeurs, séparées par des virgules.
- `case default` s'exécute quand aucun autre `case` ne correspond.
  Sans lui, si rien ne correspond, rien ne s'exécute.
- Contrairement au `switch` de C et JavaScript, et au `switch` traditionnel de Java, un bloc n'enchaîne jamais sur le suivant, il n'y a donc pas de `break`.
- Une valeur ne peut pas apparaître dans plus d'un `case` : le compilateur signale une erreur.

### Plages de valeurs

Un `case` peut correspondre à une plage de valeurs, notée avec un deux-points, bornes incluses.
On peut omettre l'une ou l'autre borne :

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

### _Strings_

Le sélecteur doit être un `integer`, un `character` ou un `logical`, et non un nombre à virgule flottante.
Un sélecteur de type _string_ est comparé à chaque valeur comme le ferait `==`, d'après le [concept des _strings_][concept-strings] :

```fortran
select case (day)
case ("saturday", "sunday")
  is_weekend = .true.
case default
  is_weekend = .false.
end select
```

Les valeurs de chaque `case` doivent être des constantes, comme des littéraux : une variable n'est pas autorisée.

[concept-conditionals]: https://exercism.org/tracks/fortran/concepts/conditionals
[concept-strings]: https://exercism.org/tracks/fortran/concepts/strings
