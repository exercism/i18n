# Introduction

L'algèbre linéaire est la branche des mathématiques qui traite des vecteurs et des matrices, et Fortran propose des fonctions intrinsèques pour ses opérations les plus courantes.

## Vecteurs

Un vecteur, comme un point ou une direction du plan, est un tableau à une dimension, généralement de type `double precision`.
Additionner des vecteurs, ou en multiplier un par un nombre, se fait élément par élément, comme dans le [concept Opérations sur les tableaux][concept-array-operations] :

```fortran
double precision :: u(2), v(2)

u = [3d0, 4d0]
v = [1d0, 2d0]
u + v      ! => [4d0, 6d0]
2 * u      ! => [6d0, 8d0]
```

## `dot_product` et `norm2`

`dot_product` multiplie élément par élément deux vecteurs de même taille, puis additionne les résultats :

```fortran
dot_product(u, v)    ! => 11d0, which is 3*1 + 4*2
```

Le produit scalaire de deux vecteurs de longueur 1 vaut 1 lorsqu'ils pointent dans la même direction, 0 lorsqu'ils sont perpendiculaires, et -1 lorsqu'ils pointent dans des directions opposées.

`norm2` donne la longueur d'un vecteur, c'est-à-dire la racine carrée de la somme des carrés de ses éléments.
Diviser un vecteur par sa longueur donne un vecteur de longueur 1 qui pointe dans la même direction, ce qu'on appelle *normaliser* le vecteur :

```fortran
norm2(u)        ! => 5d0
u / norm2(u)    ! => [0.6d0, 0.8d0]
```

Comme `sum`, `norm2` prend un argument `dim` : ainsi, `norm2(m, dim=1)` donne la longueur de chaque colonne d'une matrice `m`.

## Multiplication matricielle : `matmul`

`a * b` multiplie deux matrices élément par élément, ce qui n'est pas le produit matriciel.
Avec `matmul(a, b)`, chaque élément du résultat est le produit scalaire d'une ligne de `a` et d'une colonne de `b`.
Le nombre de colonnes de `a` doit donc être égal au nombre de lignes de `b`, et le résultat a autant de lignes que `a` et autant de colonnes que `b` :

```fortran
a = reshape([1d0, 2d0, &
             3d0, 4d0], [2, 2], order=[2, 1])
b = reshape([5d0, 6d0, 7d0, &
             8d0, 9d0, 0d0], [2, 3], order=[2, 1])

matmul(a, b)
! => 21  24   7
!    47  54  21
```

Le `&` en fin de ligne poursuit l'instruction sur la ligne suivante.

`matmul` permet aussi de multiplier une matrice par un vecteur, qu'il traite comme une colonne :

```fortran
matmul(a, [1d0, 1d0])    ! => [3d0, 7d0]
```

## Rotation

Multiplier par une *matrice de rotation* fait tourner les vecteurs du plan autour de l'origine.
Cette matrice les fait tourner d'un angle θ dans le sens inverse des aiguilles d'une montre :

```text
cos θ   -sin θ
sin θ    cos θ
```

`sin` et `cos` prennent l'angle en *radians* : un tour complet vaut 2π radians et un angle droit vaut π/2.
Fortran n'a pas de constante pour π, mais `acos`, l'arc cosinus, permet de l'obtenir, puisque l'angle dont le cosinus vaut -1 est π.
Une constante `parameter` peut être calculée par une telle fonction intrinsèque :

```fortran
double precision, parameter :: pi = acos(-1d0)   ! => 3.1415926535897931d0

sin(pi / 2)    ! => 1d0
cos(pi / 2)    ! => 6.123233995736766d-17, not exactly 0
```

## Comparaison des résultats

Comme l'explique le [concept Nombres][concept-numbers], les résultats des calculs en `double precision` sont rarement exacts, comme le montre `cos(pi / 2)`.
Il vaut donc mieux les comparer avec une tolérance plutôt qu'avec `==` :

```fortran
abs(cos(pi / 2) - 0d0) < 1d-9    ! => .true.
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
[concept-numbers]: https://exercism.org/tracks/fortran/concepts/numbers
