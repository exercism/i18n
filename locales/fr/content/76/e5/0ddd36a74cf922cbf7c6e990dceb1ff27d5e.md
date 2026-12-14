# Introduction

Un nouveau type dérivé peut *étendre* un type existant : il reprend tous les composants et toutes les procédures liées au type de celui-ci, et peut en ajouter d'autres qui lui sont propres.
C'est ce que Python, Java et C++ appellent l'héritage.

## Étends un type

L'attribut `extends` désigne le type à étendre, le *type parent* :

```fortran
type :: animal
  character(len=:), allocatable :: name
contains
  procedure :: describe
end type animal

type, extends(animal) :: bird
  logical :: can_fly = .true.
end type bird
```

Un `bird` possède deux composants, `name` issu d'`animal` et son propre `can_fly`, ainsi que la liaison de `animal` :

```fortran
type(bird) :: polly

polly%name = "Polly"
polly%can_fly     ! => .true.
polly%describe()  ! => "Polly is an animal"
```

Une procédure liée à `animal` prend un objet passé déclaré `class(animal)`.
Comme l'explique le concept [Procédures liées au type][concept-type-bound-procedures], `class` accepte aussi les types construits sur `animal`, si bien que le même `describe` fonctionne pour un `bird`.

Un type étendu peut aussi ajouter ses propres liaisons, comme `procedure :: fly` dans `bird`.
Seuls un `bird` et les types qui l'étendent disposent alors de `fly`.

## Redéfinis une liaison

Un type étendu peut remplacer une procédure héritée par la sienne, en liant une nouvelle procédure sous le même nom :

```fortran
type, extends(animal) :: bird
  logical :: can_fly = .true.
contains
  procedure :: describe => bird_describe
end type bird

...

function describe(self) result(text)
  class(animal), intent(in) :: self
  character(len=:), allocatable :: text

  text = self%name // " is an animal"
end function describe

function bird_describe(self) result(text)
  class(bird), intent(in) :: self
  character(len=:), allocatable :: text

  if (self%can_fly) then
    text = self%name // " is a bird that flies"
  else
    text = self%name // " is a bird that walks"
  end if
end function bird_describe
```

La nouvelle procédure doit prendre les mêmes arguments que celle qu'elle redéfinit, avec les mêmes noms, types et intentions, et renvoyer le même type de résultat.
Seul l'objet passé change, passant de `class(animal)` à `class(bird)`, afin que la nouvelle procédure puisse utiliser les composants ajoutés par `bird`.

Désormais, `polly%describe()` vaut `"Polly is a bird that flies"`, tandis que tout autre animal est toujours décrit comme `"... is an animal"`.

## Polymorphisme

Un argument factice déclaré `class(animal)` accepte un `animal` ou tout type qui l'étend.
Lorsqu'une procédure appelle une liaison sur un tel argument, c'est la liaison du type réel de l'argument qui s'exécute :

```fortran
function introduce(first, second) result(text)
  class(animal), intent(in) :: first
  class(animal), intent(in) :: second
  character(len=:), allocatable :: text

  text = first%describe() // ", and " // second%describe()
end function introduce
```

Étant donné l'oiseau `polly` et un `animal` nommé Rex, `introduce(polly, rex)` appelle `bird_describe` pour le premier et `describe` pour le second :

```fortran
introduce(polly, rex)   ! => "Polly is a bird that flies, and Rex is an animal"
```

Le même code se comporte différemment selon les types : on appelle cela le *polymorphisme*.

## Types abstraits et liaisons différées

Parfois, le type parent n'est qu'un modèle, et chaque animal doit être un animal précis, chacun avec son propre cri.
Un type `abstract` ne peut pas avoir de valeurs propres : `type(animal) :: a` provoque alors une erreur de compilation.
Il peut déclarer une liaison `deferred`, qui n'a pas de procédure, seulement une *interface* : les arguments et le résultat que doit avoir la procédure de chaque extension.

```fortran
type, abstract :: animal
  character(len=:), allocatable :: name
contains
  procedure(sound_interface), deferred :: sound
end type animal

abstract interface
  function sound_interface(self) result(noise)
    import :: animal
    class(animal), intent(in) :: self
    character(len=:), allocatable :: noise
  end function sound_interface
end interface
```

Le bloc `abstract interface` décrit la procédure, sans corps.
Il nomme l'interface, ici `sound_interface`, à laquelle renvoie le `procedure(...)` de la liaison.
La ligne `import :: animal` permet à l'interface d'utiliser le type `animal`, qui est défini en dehors du bloc.

Tout type qui étend `animal` doit alors redéfinir `sound`, sinon c'est une erreur de compilation :

```fortran
type, extends(animal) :: dog
contains
  procedure :: sound => dog_sound
end type dog

...

function dog_sound(self) result(noise)
  class(dog), intent(in) :: self
  character(len=:), allocatable :: noise

  noise = self%name // " says Woof"
end function dog_sound
```

[concept-type-bound-procedures]: https://exercism.org/tracks/fortran/concepts/type-bound-procedures
