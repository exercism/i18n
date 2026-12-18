# Introduction

## Les masques de tableau

Un *masque* est un tableau `logical` qui sélectionne certains éléments d'un autre tableau, ceux pour lesquels le masque vaut `.true.`.
Une comparaison sur un tableau entier produit un masque, comme dans [le concept Opérations sur les tableaux][concept-array-operations] :

```fortran
integer :: a(6), b(6)

a = [3, 8, 5, 2, 9, 4]
a > 4                   ! => [.false., .true., .true., .false., .true., .false.]
```

De nombreuses fonctions intrinsèques, comme `mod`, s'appliquent aussi à chaque élément d'un tableau, et `.and.`, `.or.` et `.not.` combinent les masques élément par élément :

```fortran
mod(a, 3)               ! => [0, 2, 2, 2, 0, 1]
a > 2 .and. a < 9       ! => [.true., .true., .true., .false., .false., .true.]
```

### L'argument `mask`

Les réductions comme `sum`, `product`, `maxval` et `minval` prennent un argument `mask` facultatif, qui leur fait utiliser uniquement les éléments où le masque vaut `.true.`.
On l'écrit avec son nom, `mask=`, comme on l'a fait avec `dim=` pour `maxloc` :

```fortran
sum(a, mask=a > 4)      ! => 22, the sum of 8, 5 and 9
maxval(a, mask=a < 5)   ! => 4
```

### Sélectionne des éléments : `pack`

`pack(array, mask)` renvoie un nouveau tableau contenant les éléments où le masque vaut `.true.`, dans leur ordre d'origine :

```fortran
pack(a, a > 4)          ! => [8, 5, 9]
```

La taille du résultat est le nombre d'éléments `.true.` dans le masque, que l'on obtient avec `count`.

### Choisis élément par élément : `merge` et `where`

`merge(tsource, fsource, mask)` choisit, pour chaque élément, l'élément de `tsource` où le masque vaut `.true.`, et l'élément de `fsource` où il vaut `.false.`.
Une valeur unique est considérée comme cette valeur pour chaque élément :

```fortran
merge(0, a, a > 4)      ! => [3, 0, 0, 2, 0, 4]
```

L'instruction `where` fait le même travail en modifiant un tableau : elle n'affecte que les éléments où le masque vaut `.true.` et laisse les autres tels quels.

```fortran
b = a
where (a > 4) b = 0     ! b => [3, 0, 0, 2, 0, 4]
```

### Cherche : `findloc`

`findloc(array, value, dim=1)` donne la position du premier élément égal à `value`, ou `0` s'il n'y en a aucun.
Comme avec `maxloc`, `dim=1` lui fait renvoyer un seul `integer` :

```fortran
findloc(a, 2, dim=1)    ! => 4
findloc(a, 7, dim=1)    ! => 0
```

Chercher `.true.` dans un masque permet de trouver le premier élément qui satisfait une condition :

```fortran
findloc(a > 4, .true., dim=1)   ! => 2, the position of 8
```

[concept-array-operations]: https://exercism.org/tracks/fortran/concepts/array-operations
