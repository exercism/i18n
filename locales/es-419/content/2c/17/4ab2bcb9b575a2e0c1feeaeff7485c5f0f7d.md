# Acerca de

## Comparar números

Lean compara números con los siguientes operadores.

| operador | significado              | ejemplo           |
| -------- | ------------------------ | ----------------- |
| `==`     | igual a                  | `3 == 3 -- true`  |
| `!=`     | distinto de              | `3 != 3 -- false` |
| `<`      | menor que                | `3 < 5 -- true`   |
| `<=`     | menor o igual que        | `5 <= 5 -- true`  |
| `>`      | mayor que                | `3 > 5 -- false`  |
| `>=`     | mayor o igual que        | `3 >= 5 -- false` |

Una comparación se puede usar en cualquier lugar donde se espere un `Bool`.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=` también se puede escribir `≤`, y `>=` también se puede escribir `≥`.

## Expresiones `if`

`if` elige entre dos valores, según una condición.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

En Lean, `if` es una expresión: tiene un valor, igual que `3 + 4` tiene un valor.
Por eso `if` siempre necesita un `else`.
Sin él, no habría ningún valor cuando la condición es falsa.

Ambas ramas deben tener el mismo tipo.
En `ticketPrice`, tanto `5` como `10` son un `Nat`.

La condición puede ser cualquier comparación o cualquier valor de tipo `Bool`, incluido uno construido con `&&`, `||` y `!`.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Más de dos casos

Para más de dos casos, coloca otro `if` en la rama `else`.
Normalmente esto se escribe como `else if`.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

Las condiciones se revisan de arriba hacia abajo, y la primera que se cumple elige el valor.
A la segunda rama solo se llega cuando `kg < 2` fue falsa, así que no hace falta volver a comprobar `kg >= 2`.
