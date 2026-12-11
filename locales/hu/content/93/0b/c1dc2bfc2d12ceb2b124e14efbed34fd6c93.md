# Bevezetés

A [Számok fogalom][concept-numbers] bemutatta, hogy két egész szám elosztásával pontos törtet kapunk, például `3/4`-et, nem pedig kerekített tizedes törtet.
Ezek a törtek *racionális számok*, és a Scheme-ben teljes értékű számfajtát alkotnak.

## Pontos aritmetika

A törtekkel végzett aritmetika pontos, így soha nem veszít a pontosságából:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

A tört mindig egyszerűsített alakban marad, és amikor lehet, egész számmá válik:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

A `numerator` és a `denominator` a tört két részét adja vissza:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Pontos és pontatlan

Az `inexact` a legközelebbi lebegőpontos számmá alakítja a törtet, az `exact` pedig a lebegőpontos számot fordítja vissza törtté:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

A lebegőpontos szám általában csak közelítés, az `exact` viszont *pontosan* azt a törtet adja vissza, amit a szám reprezentál, ami meglepő lehet:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

A `=` a számokat a pontos értékük alapján hasonlítja össze, ezért egy lebegőpontos szám és egy tört csak akkor egyenlő, ha a lebegőpontos szám pontosan azt a törtet jelöli:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

A `rationalize` egy számot és egy tűréshatárt vár, és a számhoz ezen a tűréshatáron belül eső legegyszerűbb törtet adja vissza, vagyis azt, amelynek a legkisebb a nevezője:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

Az eredmény csak akkor pontos, ha mindkét argumentum pontos.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
