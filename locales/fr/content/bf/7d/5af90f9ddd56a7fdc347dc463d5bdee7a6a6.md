# Introduction

Un type dérivé, issu du concept [Types dérivés][concept-derived-types], peut contenir des procédures en plus des données.
Une procédure qui appartient à un type s'appelle une *procédure liée au type*, un peu comme une méthode en Python, en Java ou en C++.

## Lier une procédure à un type

Le type énumère ses procédures après une ligne `contains`, à l'intérieur de la définition du type.
Les procédures elles-mêmes s'écrivent comme d'habitude, après le `contains` du module :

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

Chaque ligne `procedure` est une *liaison*.
`procedure :: increment` lie le sous-programme `increment` sous son propre nom.
`procedure :: total => counter_total` lie la fonction `counter_total` sous le nom `total`.

## L'objet passé : `class`

Le premier argument de chaque procédure liée est la valeur sur laquelle la procédure est appelée, l'*objet passé*.
Il est déclaré avec `class(counter)`, et non `type(counter)` : utiliser `type` provoque une erreur de compilation.
`class` accepte aussi les types construits à partir de `counter`, ce que ce concept ne couvre pas ; pour l'instant, utilise toujours `class` pour l'objet passé.

Le nom `self` n'est qu'une convention, comme en Python ; `this`, comme en Java et en C++, est aussi courant.
Un sous-programme qui modifie l'objet le déclare `intent(inout)`, et un sous-programme qui ne fait que le lire le déclare `intent(in)`.

## Appeler une procédure liée au type

Une procédure liée au type s'appelle avec `%`, comme un composant.
L'objet passé ne figure pas dans la liste des arguments : c'est la valeur qui précède le `%`.

```fortran
type(counter) :: c

call c%increment()
call c%increment()
c%total()   ! => 2
```

Une fonction a besoin de ses parenthèses, même sans argument : `c%total` provoque une erreur de compilation.

Les autres arguments suivent entre les parenthèses, comme d'habitude.
Avec une liaison `procedure :: add` pour ce sous-programme :

```fortran
subroutine add(self, n)
  class(counter), intent(inout) :: self
  integer, intent(in) :: n

  self%count = self%count + n
end subroutine add
```

`call c%add(5)` ajoute 5 à `c%count`.

Un argument peut aussi être une autre valeur du même type, déclarée avec `class(counter)` ou `type(counter)` :

```fortran
logical function same_count(self, other)
  class(counter), intent(in) :: self
  class(counter), intent(in) :: other

  same_count = self%count == other%count
end function same_count
```

Avec une liaison `procedure :: same_count`, `a%same_count(b)` compare `a` à `b`.

## Les composants privés

Un composant déclaré `private` n'est utilisable que par le code du module du type :

```fortran
type :: counter
  integer, private :: count = 0
contains
  procedure :: increment
  procedure :: total => counter_total
end type counter
```

En dehors du module, `c%count` provoque désormais une erreur de compilation ; le seul moyen de modifier le compteur passe donc par `increment` et `add`, et le seul moyen de le lire est `total`.
Ce sont ainsi les procédures du module qui décident comment le compteur peut évoluer : `add` pourrait, par exemple, ignorer un nombre négatif.

Un constructeur de structure ne peut pas recevoir de valeur pour un composant privé en dehors du module.
C'est pourquoi un module fournit généralement une fonction qui construit une nouvelle valeur.
C'est une fonction de module ordinaire, et non une liaison, puisqu'il n'y a pas encore de valeur sur laquelle l'appeler :

```fortran
function new_counter(start) result(c)
  integer, intent(in) :: start
  type(counter) :: c

  c%count = start
end function new_counter
```

[concept-derived-types]: https://exercism.org/tracks/fortran/concepts/derived-types
