# Introdução

O conceito [Números][concept-numbers] mostrou que dividir dois números inteiros dá uma fração exata, como `3/4`, e não um decimal arredondado.
Essas frações são *números racionais*, e em Scheme são um tipo de número completo.

## Aritmética exata

A aritmética com frações é exata, por isso nunca perde precisão:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Uma fração é sempre mantida na forma irredutível, e passa a ser um número inteiro quando isso é possível:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` e `denominator` devolvem as duas partes da fração:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Exato e inexato

`inexact` transforma uma fração no número de vírgula flutuante mais próximo, e `exact` transforma um número de vírgula flutuante de volta numa fração:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Um número de vírgula flutuante é, normalmente, apenas uma aproximação, e `exact` devolve *exatamente* a fração que ele representa, o que pode ser surpreendente:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

O `=` compara números pelos seus valores exatos, por isso um número de vírgula flutuante e uma fração só são iguais se o número de vírgula flutuante for exatamente essa fração:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` recebe um número e uma tolerância e devolve a fração mais simples, a que tem o menor denominador, dentro dessa tolerância em relação ao número:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

O resultado só é exato se os dois argumentos forem exatos.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
