# À propos

Une procédure peut prendre une autre procédure comme argument et l'appeler. Cela permet à une même procédure de faire un travail de bien des façons : appliquer n'importe quelle fonction à chaque élément d'un tableau, compter les éléments qui réussissent n'importe quel test, ou trouver l'aire sous n'importe quelle courbe.

Des langages comme Python, JavaScript et Julia traitent les fonctions comme des valeurs, que l'on peut stocker dans des variables, renvoyer depuis d'autres fonctions et écrire à la volée sous forme de fonctions anonymes, ou de lambdas. Fortran est plus limité :

- une procédure peut être passée comme argument, ce que couvre ce concept ;
- il n'existe pas de fonctions anonymes ni de lambdas, si bien que toute procédure passée en argument doit être écrite, et nommée, de la manière habituelle ;
- une procédure ne peut pas renvoyer une autre procédure, et ce qui ressemble le plus à une variable contenant une procédure est un *pointeur de procédure*, ce que ce programme ne couvre pas.

Ainsi, en Fortran, les arguments de procédure sont plus proches des pointeurs de fonction en C que des fonctions de Python.

## Passe une procédure

Voici une fonction qui applique une autre fonction, `f`, à chaque élément d'un tableau, à peu près comme le fait `map` en Python et en JavaScript :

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

L'argument `f` est déclaré avec un bloc `interface`. Ce bloc répète la première ligne et les déclarations d'une fonction, sans son corps : il indique quel type de fonction `f` doit être, ici une fonction qui prend un `integer` et renvoie un `integer`. Dans `apply_to_all`, `f` s'appelle comme n'importe quelle autre fonction.

L'appelant passe le nom d'une fonction, sans parenthèses ni arguments :

```fortran
integer function square(x)
  integer, intent(in) :: x

  square = x * x
end function square

! apply_to_all(square, [1, 2, 3])   ! => [1, 4, 9]
```

Le compilateur vérifie que la fonction passée correspond à l'interface : ses arguments, leurs types et leurs intentions, ainsi que le type de son résultat. Une incompatibilité provoque une erreur de compilation, par exemple `Interface mismatch in dummy procedure 'f' at (1): Type mismatch in function result (INTEGER(4)/REAL(8))`.

Les sous-programmes peuvent être passés de la même manière, avec un `subroutine` dans le bloc d'interface.

## Interfaces abstraites

Répéter le bloc d'interface pour chaque argument de procédure devient vite répétitif. Une *interface abstraite*, déclarée une fois dans le module avant `contains`, donne un nom à l'interface :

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

Les noms `int_function` et `int_test` sont des noms d'interfaces, pas de vraies fonctions. Une déclaration `procedure` déclare ensuite un argument avec cette interface :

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

`procedure(int_test) :: test` signifie la même chose qu'un bloc d'interface pour `test`, mais c'est plus court, et toutes les procédures qui prennent un test peuvent le partager.

## Un exemple : intégration numérique

Les arguments de procédure sont un schéma ancien et courant dans le code scientifique, qui a souvent besoin d'un calcul valable pour n'importe quelle fonction. La méthode des trapèzes donne une approximation de l'aire sous une courbe en additionnant les aires de fins trapèzes :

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

## Arguments de procédure facultatifs

Un argument de procédure peut être `optional`, comme dans le [concept Arguments facultatifs][concept-optional-arguments], et `present` indique s'il a été fourni :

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

## Arguments de procédure purs

Une procédure pure, issue du [concept Procédures élémentaires][concept-elemental-procedures], ne peut appeler que des procédures pures, et cela inclut ses arguments de procédure. L'interface doit donc indiquer `pure` :

```fortran
abstract interface
  pure integer function pure_int_function(x)
    integer, intent(in) :: x
  end function pure_int_function
end interface
```

Une procédure pure dont un argument est déclaré comme `procedure(int_function)` provoque une erreur de compilation, `Dummy procedure 'f' of PURE procedure at (1) must also be PURE`. Et passer une fonction qui n'est pas pure, alors que l'interface indique `pure`, constitue une incompatibilité d'interface.

## Ce que l'on peut passer

- Toute procédure d'un module, qu'il s'agisse d'une fonction ou d'un sous-programme, tant qu'elle correspond à l'interface.
- Une procédure élémentaire que tu écris ne peut pas être passée : c'est une erreur de compilation, `ELEMENTAL non-INTRINSIC procedure 'twice' is not allowed as an actual argument`.
  Écris plutôt une fonction qui n'est pas élémentaire, ou une fonction pure, à passer à la place.
- Seules certaines fonctions intrinsèques peuvent être passées, et uniquement après une déclaration `intrinsic`, comme `intrinsic :: dsqrt` dans la procédure appelante.
  Le nom passé doit être un nom *spécifique*, pour un seul type : `sqrt` correspond à la racine carrée d'un `real` par défaut, donc pour `double precision`, c'est `dsqrt`, et pour la valeur absolue d'un `integer`, c'est `iabs`.
  Beaucoup de fonctions intrinsèques, comme `max` et `min`, ne peuvent pas être passées du tout : `Intrinsic 'max' at (1) is not allowed as an actual argument`.
  Il est généralement plus simple d'envelopper la fonction intrinsèque dans ta propre fonction, puis de passer celle-ci.

### Procédures internes

Une procédure peut contenir ses propres procédures, entre une instruction `contains` et l'instruction `end` de la procédure elle-même. Ces *procédures internes* peuvent utiliser les variables de la procédure qui les contient, et depuis Fortran 2008, elles peuvent être passées comme arguments :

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

`times_factor` utilise `factor`, un argument de `scaled_sum`, ce qui est ce qui se rapproche le plus d'une fermeture en Fortran. Mais GFortran construit ces appels avec de petits bouts de code sur la pile, et l'éditeur de liens avertit que le programme `requires executable stack`. Certains systèmes refusent d'exécuter de tels programmes, alors utilise les procédures internes comme arguments avec prudence.

## Pour aller plus loin

- [Fortran-lang : Procédures][ref-fortran-organising-code]
- [Intel Fortran : Interfaces abstraites][web-intel-abstract-interface]
- [Intel Fortran : Déclaration `PROCEDURE`][web-intel-procedure]
- [Wikipédia : Fonction d'ordre supérieur][wiki-higher-order-function]
- [Wikipédia : Méthode des trapèzes][wiki-trapezoidal-rule]

[concept-elemental-procedures]: https://exercism.org/tracks/fortran/concepts/elemental-procedures
[concept-optional-arguments]: https://exercism.org/tracks/fortran/concepts/optional-arguments
[ref-fortran-organising-code]: https://fortran-lang.org/learn/quickstart/organising_code/
[web-intel-abstract-interface]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/abstract-interface.html
[web-intel-procedure]: https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/procedure.html
[wiki-higher-order-function]: https://en.wikipedia.org/wiki/Higher-order_function
[wiki-trapezoidal-rule]: https://en.wikipedia.org/wiki/Trapezoidal_rule
