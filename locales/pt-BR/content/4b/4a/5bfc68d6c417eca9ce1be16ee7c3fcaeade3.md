# Sobre

O Lean é uma linguagem funcional, mas alguns algoritmos são mais fáceis de escrever como uma lista de passos.
O Lean também permite escrevê-los nesse estilo, dentro de uma função comum.

## `Id.run do`

Um bloco `do` é uma sequência de passos, um por linha.
`Id.run do` executa esses passos e retorna o resultado final.
`return` indica qual é esse resultado.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Variáveis mutáveis

Dentro de um bloco `do`, `let mut` declara uma variável que pode receber um novo valor com `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Os valores em si continuam imutáveis.
`n := n - 3` não altera o número `10`; faz com que o nome `n` se refira a um novo número.
Nada fora do bloco `do` consegue ver a mudança.

## Laços `for`

`for x in xs do` executa o corpo do laço uma vez para cada elemento de uma lista.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Um intervalo permite fazer um laço sobre números.
`0...n` conta de `0` até `n`, sem incluir `n`.
`1...=n` conta de `1` até `n`, incluindo `n`.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Laços `while`

`while` repete o corpo do laço enquanto uma condição for verdadeira.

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

O Lean não verifica se um laço `while` termina.
Se a condição nunca se tornar falsa, o programa roda para sempre.

## Saindo de um laço antes do fim

Dentro de um laço, `continue` pula para a próxima volta, e `break` sai do laço.
Um `if` sem `else` é permitido dentro de um bloco `do`: quando a condição é falsa, nada acontece.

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

`return` sai da função inteira de uma vez, mesmo no meio de um laço.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
