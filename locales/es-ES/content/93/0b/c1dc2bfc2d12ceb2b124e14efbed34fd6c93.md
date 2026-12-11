# Introducción

El [concepto Números][concept-numbers] mostró que dividir dos enteros da una fracción exacta, como `3/4`, en lugar de un decimal redondeado.
Estas fracciones son *números racionales*, y son un tipo de número completo en Scheme.

## Aritmética exacta

La aritmética con fracciones es exacta, así que nunca pierde precisión:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Una fracción siempre se mantiene en su mínima expresión, y se convierte en un entero cuando es posible:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` y `denominator` devuelven sus dos partes:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Exactos e inexactos

`inexact` convierte una fracción en el número de coma flotante más cercano, y `exact` convierte un número de coma flotante de vuelta en una fracción:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Un número de coma flotante suele ser solo una aproximación, y `exact` da la fracción que representa *exactamente*, lo que puede resultar sorprendente:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

`=` compara números por sus valores exactos, así que un número de coma flotante y una fracción son iguales solo si el número de coma flotante es exactamente esa fracción:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` toma un número y una tolerancia, y devuelve la fracción más simple, la de menor denominador, dentro de esa tolerancia respecto al número:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

El resultado es exacto solo si ambos argumentos son exactos.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
