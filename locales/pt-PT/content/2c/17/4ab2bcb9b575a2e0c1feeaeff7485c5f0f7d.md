# Sobre

## Comparar números

O Lean compara números com os seguintes operadores.

| operador | significado              | exemplo           |
| -------- | ------------------------ | ----------------- |
| `==`     | igual a                  | `3 == 3 -- true`  |
| `!=`     | diferente de             | `3 != 3 -- false` |
| `<`      | menor que                | `3 < 5 -- true`   |
| `<=`     | menor ou igual a         | `5 <= 5 -- true`  |
| `>`      | maior que                | `3 > 5 -- false`  |
| `>=`     | maior ou igual a         | `3 >= 5 -- false` |

Podes usar uma comparação sempre que for esperado um `Bool`.

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=` também pode ser escrito `≤`, e `>=` também pode ser escrito `≥`.

## Expressões `if`

O `if` escolhe entre dois valores, de acordo com uma condição.

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

Em Lean, o `if` é uma expressão: tem um valor, tal como `3 + 4` tem um valor.
É por isso que o `if` precisa sempre de um `else`.
Sem ele, não haveria valor nenhum quando a condição fosse falsa.

Os dois ramos têm de ter o mesmo tipo.
Em `ticketPrice`, tanto `5` como `10` são um `Nat`.

A condição pode ser qualquer comparação ou valor `Bool`, incluindo um construído com `&&`, `||` e `!`.

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## Mais de dois casos

Para mais de dois casos, coloca outro `if` no ramo `else`.
Normalmente, isto escreve-se como `else if`.

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

As condições são verificadas de cima para baixo e a primeira que se verificar determina o valor.
O segundo ramo só é alcançado quando `kg < 2` era falso, por isso não precisa de verificar `kg >= 2` outra vez.
