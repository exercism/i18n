# Acerca de

Lean es un lenguaje funcional, pero algunos algoritmos resultan más fáciles de escribir como una secuencia de pasos.
Lean también te permite escribirlos en ese estilo, dentro de una función normal.

## `Id.run do`

Un bloque `do` es una secuencia de pasos, uno por línea.
`Id.run do` ejecuta esos pasos y devuelve el resultado final.
`return` indica cuál es ese resultado.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Variables mutables

Dentro de un bloque `do`, `let mut` declara una variable a la que se le puede asignar un valor nuevo con `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Los propios valores siguen siendo inmutables.
`n := n - 3` no cambia el número `10`; hace que el nombre `n` apunte a un número nuevo.
Nada fuera del bloque `do` puede ver el cambio.

## Bucles `for`

`for x in xs do` ejecuta su cuerpo una vez por cada elemento de un array.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Un rango permite hacer un bucle sobre números.
`0...n` cuenta desde `0` hasta `n`, sin incluir `n`.
`1...=n` cuenta desde `1` hasta `n`, incluyendo `n`.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Bucles `while`

`while` repite su cuerpo mientras se cumple una condición.

```lean
def halvings (n : Nat) : Nat := Id.run do
  let mut value := n
  let mut steps := 0
  while value > 1 do
    value := value / 2
    steps := steps + 1
  return steps

#eval halvings 100 -- 6
```

Lean no comprueba que un bucle `while` termine.
Si la condición nunca llega a ser falsa, el programa se ejecuta indefinidamente.

## Salir de un bucle antes de tiempo

Dentro de un bucle, `continue` salta a la siguiente vuelta y `break` sale del bucle.
Dentro de un bloque `do` se permite un `if` sin `else`: si la condición es falsa, no ocurre nada.

```lean
def sumUntilZero (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    if x == 0 then break
    if x % 2 == 1 then continue
    total := total + x
  return total

#eval sumUntilZero [2, 3, 4, 0, 6] -- 6
```

`return` sale de toda la función de una vez, incluso desde el medio de un bucle.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
