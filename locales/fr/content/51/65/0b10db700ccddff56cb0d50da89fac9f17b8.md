# Introduction

## Les conditions

### Les opérateurs de comparaison

Fortran dispose de six opérateurs de comparaison, qui comparent deux nombres et renvoient un résultat `logical`, comme vu dans le [concept Booléens][concept-booleans] :

```fortran
2 == 2   ! => .true., equal to
2 /= 2   ! => .false., not equal to
1 < 3    ! => .true., less than
3 <= 3   ! => .true., less than or equal to
3 > 3    ! => .false., greater than
4 >= 3   ! => .true., greater than or equal to
```

Le « différent de » s'écrit `/=`, et non `!=` comme dans beaucoup d'autres langages : en Fortran, `!` introduit un commentaire.

Lorsqu'une comparaison mélange un `integer` avec un `double precision`, l'entier est converti en premier, comme dans les opérations arithmétiques du [concept Nombres][concept-numbers].

Les résultats des calculs en `double precision` sont rarement exacts, alors ne les compare pas avec `==`.
Vérifie plutôt que leur différence est inférieure à un petit nombre, appelé *tolérance*, comme `1.0d-9`, qui vaut 0,000000001 :

```fortran
0.1d0 + 0.2d0 == 0.3d0                ! => .false.
abs(0.1d0 + 0.2d0 - 0.3d0) < 1.0d-9   ! => .true.
```

Les comparaisons sont évaluées après les opérations arithmétiques et avant les opérateurs logiques, comme `.and.` et `.or.`, si bien qu'elles n'ont pas besoin de parenthèses :

```fortran
n + 1 > 2 * n
n > 0 .and. n < 10
```

On ne peut pas enchaîner les comparaisons : `1 <= n <= 5` provoque une erreur de compilation, qui dans un `if` se résume à `Syntax error in IF-expression`.
Écris plutôt `1 <= n .and. n <= 5`.

### La structure `if`

Une structure `if` exécute un bloc d'instructions uniquement lorsqu'une condition est vraie.
La condition est toujours entre parenthèses, suivie de `then`.
Elle doit être de type `logical` : `if (n)`, où `n` est un `integer`, provoque une erreur de compilation.

```fortran
if (temperature > 30) then
  fan_speed = 3
end if
```

Les blocs `else if` testent d'autres conditions, et un bloc `else` s'exécute quand aucune d'elles n'est vraie.
Fortran évalue les conditions de haut en bas et n'exécute que le bloc de la première condition qui est vraie.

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

Dans une fonction, assure-toi que tous les chemins définissent le résultat.
Sinon, la fonction risque de renvoyer une valeur dénuée de sens.

### L'instruction `if`

Pour une seule instruction, il existe une forme sur une ligne, sans `then` ni `end if` :

```fortran
if (n < 0) n = 0
```

Elle ne peut pas comporter de `else`.

[concept-booleans]: https://exercism.org/tracks/fortran/concepts/booleans
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
