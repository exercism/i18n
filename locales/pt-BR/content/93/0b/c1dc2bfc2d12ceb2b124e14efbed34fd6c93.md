# Introdução

O [conceito de Números][concept-numbers] mostrou que dividir dois inteiros dá uma fração exata, como `3/4`, em vez de um decimal arredondado.
Essas frações são *números racionais*, e em Scheme são um tipo de número legítimo.

## Aritmética exata

A aritmética com frações é exata, então nunca perde precisão:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Uma fração sempre é mantida na forma irredutível, e vira um inteiro quando possível:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` e `denominator` retornam suas duas partes:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Exato e inexato

`inexact` transforma uma fração no número de ponto flutuante mais próximo, e `exact` transforma um número de ponto flutuante de volta em uma fração:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Um número de ponto flutuante geralmente é só uma aproximação, e `exact` dá a fração que ele representa *exatamente*, o que pode surpreender:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

`=` compara números pelos valores exatos deles, então um número de ponto flutuante e uma fração só são iguais se o número de ponto flutuante for exatamente aquela fração:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` recebe um número e uma tolerância, e retorna a fração mais simples, a de menor denominador, dentro dessa tolerância em relação ao número:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

O resultado só é exato se os dois argumentos forem exatos.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
