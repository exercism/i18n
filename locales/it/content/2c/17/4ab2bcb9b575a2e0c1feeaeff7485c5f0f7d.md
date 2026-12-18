# Informazioni

## Confrontare i numeri

Lean confronta i numeri con i seguenti operatori.

| operatore | significato               | esempio           |
| -------- | ------------------------- | ----------------- |
| `==`     | uguale a                  | `3 == 3 -- true`  |
| `!=`     | diverso da                | `3 != 3 -- false` |
| `<`      | minore di                 | `3 < 5 -- true`   |
| `<=`     | minore o uguale a         | `5 <= 5 -- true`  |
| `>`      | maggiore di               | `3 > 5 -- false`  |
| `>=`     | maggiore o uguale a       | `3 >= 5 -- false` |

Un confronto si può usare ovunque sia richiesto un `Bool`.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=` si può anche scrivere `≤`, e `>=` si può anche scrivere `≥`.

## Espressioni `if`

`if` sceglie tra due valori, in base a una condizione.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

In Lean, `if` è un'espressione: ha un valore, proprio come `3 + 4` ha un valore.
Ecco perché `if` ha sempre bisogno di un `else`.
Senza di esso, non ci sarebbe alcun valore quando la condizione è falsa.

Entrambi i rami devono avere lo stesso tipo.
In `ticketPrice`, `5` e `10` sono entrambi di tipo `Nat`.

La condizione può essere qualsiasi confronto o valore `Bool`, compreso uno costruito con `&&`, `||` e `!`.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Più di due casi

Per più di due casi, metti un altro `if` nel ramo `else`.
Di solito si scrive come `else if`.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

Le condizioni vengono controllate dall'alto verso il basso e la prima che risulta vera sceglie il valore.
Il secondo ramo si raggiunge solo quando `kg < 2` è falso, quindi non serve controllare di nuovo `kg >= 2`.
