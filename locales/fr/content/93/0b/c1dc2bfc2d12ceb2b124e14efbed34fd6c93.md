# Introduction

Le [concept Nombres][concept-numbers] a montré que la division de deux entiers donne une fraction exacte, comme `3/4`, et non un nombre décimal arrondi.
Ces fractions sont des *nombres rationnels*, et ils constituent un type de nombre à part entière en Scheme.

## Arithmétique exacte

L'arithmétique sur les fractions est exacte, elle ne perd donc jamais en précision :

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Une fraction est toujours conservée sous sa forme irréductible, et devient un entier quand c'est possible :

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` et `denominator` renvoient ses deux parties :

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Exact et inexact

`inexact` transforme une fraction en le nombre à virgule flottante le plus proche, et `exact` retransforme un nombre à virgule flottante en fraction :

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Un nombre à virgule flottante n'est bien souvent qu'une approximation, et `exact` renvoie la fraction qu'il représente *exactement*, ce qui peut surprendre :

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

`=` compare les nombres par leur valeur exacte, donc un nombre à virgule flottante et une fraction ne sont égaux que si le nombre à virgule flottante vaut exactement cette fraction :

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` prend un nombre et une tolérance, et renvoie la fraction la plus simple, c'est-à-dire celle qui a le plus petit dénominateur, parmi celles qui s'écartent du nombre de moins que cette tolérance :

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

Le résultat n'est exact que si les deux arguments sont eux aussi exacts.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
