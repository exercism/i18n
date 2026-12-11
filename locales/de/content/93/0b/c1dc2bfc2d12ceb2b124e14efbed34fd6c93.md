# Einführung

Das Konzept [Zahlen][concept-numbers] hat gezeigt, dass die Division zweier Ganzzahlen einen exakten Bruch wie `3/4` ergibt und keine gerundete Dezimalzahl.
Diese Brüche sind *rationale Zahlen*, und sie sind in Scheme eine vollwertige Zahlenart.

## Exakte Arithmetik

Das Rechnen mit Brüchen ist exakt, es geht also nie Präzision verloren:

```scheme
(+ 1/10 2/10)  ; => 3/10
(+ 0.1 0.2)    ; => 0.30000000000000004
(* 2/3 3/4)    ; => 1/2
```

Ein Bruch wird immer in gekürzter Form gehalten und wird, wenn möglich, zu einer Ganzzahl:

```scheme
(/ 6 4)  ; => 3/2
(/ 6 3)  ; => 2
```

`numerator` und `denominator` geben seine beiden Teile zurück:

```scheme
(numerator 6/4)    ; => 3
(denominator 6/4)  ; => 2
```

## Exakt und inexakt

`inexact` wandelt einen Bruch in die nächstgelegene Gleitkommazahl um, und `exact` wandelt eine Gleitkommazahl wieder in einen Bruch zurück:

```scheme
(inexact 1/3)  ; => 0.3333333333333333
(exact 0.5)    ; => 1/2
```

Eine Gleitkommazahl ist meist nur eine Näherung, und `exact` liefert den Bruch, den sie darstellt, *exakt*, was überraschen kann:

```scheme
(exact 0.1)  ; => 3602879701896397/36028797018963968
```

`=` vergleicht Zahlen anhand ihrer exakten Werte, eine Gleitkommazahl und ein Bruch sind also nur dann gleich, wenn die Gleitkommazahl genau dieser Bruch ist:

```scheme
(= 1/2 0.5)                 ; => #t
(= 1/3 0.3333333333333333)  ; => #f
```

## `rationalize`

`rationalize` nimmt eine Zahl und eine Toleranz entgegen und gibt den einfachsten Bruch zurück, also den mit dem kleinsten Nenner, der innerhalb dieser Toleranz um die Zahl liegt:

```scheme
(rationalize 3/10 1/10)  ; => 1/3
(rationalize 1/4 0)      ; => 1/4
```

Das Ergebnis ist nur exakt, wenn beide Argumente exakt sind.

[concept-numbers]: https://exercism.org/tracks/scheme/concepts/numbers
