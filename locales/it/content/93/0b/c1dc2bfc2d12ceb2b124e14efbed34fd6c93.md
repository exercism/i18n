# Introduzione

Il concetto [Numeri][concept-numbers] ha mostrato che dividere due numeri interi dà una frazione esatta, come `3/4`, anziché un numero decimale arrotondato. Queste frazioni sono i *numeri razionali*. In Scheme sono un tipo di numero a tutti gli effetti.

## Aritmetica esatta

L'aritmetica sulle frazioni è esatta, quindi non perde mai precisione:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Una frazione viene sempre ridotta ai minimi termini e, quando è possibile, diventa un numero intero:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` e `denominator` restituiscono le sue due parti:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Esatto e inesatto

`inexact` trasforma una frazione nel numero in virgola mobile più vicino, e `exact` riporta un numero in virgola mobile a una frazione:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Un numero in virgola mobile è di solito solo un'approssimazione, e `exact` restituisce *esattamente* la frazione che rappresenta, il che può sorprendere:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

`=` confronta i numeri in base al loro valore esatto, quindi un numero in virgola mobile e una frazione sono uguali solo se il numero in virgola mobile è esattamente quella frazione:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` prende un numero e una tolleranza e restituisce la frazione più semplice, quella con il denominatore più piccolo, che sta entro quella tolleranza dal numero:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

Il risultato è esatto solo se entrambi gli argomenti sono esatti.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
