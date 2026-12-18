# Approfondimento

Lean è un linguaggio funzionale, ma alcuni algoritmi sono più facili da scrivere come una sequenza di passi.
Lean permette di scriverli anche in questo stile, all'interno di una normale funzione.

## `Id.run do`

Un blocco `do` è una sequenza di passi, uno per riga.
`Id.run do` esegue quei passi e restituisce il risultato finale.
`return` indica qual è quel risultato.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Variabili mutabili

All'interno di un blocco `do`, `let mut` dichiara una variabile a cui si può assegnare un nuovo valore con `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

I valori in sé restano comunque immutabili.
`n := n - 3` non modifica il numero `10`: fa in modo che il nome `n` si riferisca a un nuovo numero.
Nulla all'esterno del blocco `do` può vedere il cambiamento.

## Cicli `for`

`for x in xs do` esegue il proprio corpo una volta per ogni elemento di un array.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Un intervallo permette di iterare sui numeri.
`0...n` conta da `0` fino a `n` escluso.
`1...=n` conta da `1` fino a `n` incluso.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Cicli `while`

`while` ripete il proprio corpo finché una condizione è vera.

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

Lean non verifica che un ciclo `while` termini.
Se la condizione non diventa mai falsa, il programma va avanti all'infinito.

## Uscire prima da un ciclo

All'interno di un ciclo, `continue` passa al giro successivo e `break` esce dal ciclo.
Un `if` senza `else` è ammesso all'interno di un blocco `do`: quando la condizione è falsa, non succede nulla.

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

`return` esce subito dall'intera funzione, anche dalla metà di un ciclo.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
