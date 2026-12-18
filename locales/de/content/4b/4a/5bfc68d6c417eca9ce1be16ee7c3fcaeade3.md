# Überblick

Lean ist eine funktionale Sprache, aber manche Algorithmen lassen sich am einfachsten als Liste von Schritten schreiben. Lean erlaubt dir, sie auch in diesem Stil zu schreiben, innerhalb einer gewöhnlichen Funktion.

## `Id.run do`

Ein `do`-Block ist eine Folge von Schritten, einer pro Zeile. `Id.run do` führt diese Schritte aus und gibt das Endergebnis zurück. `return` legt fest, was dieses Ergebnis ist.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Veränderliche Variablen

Innerhalb eines `do`-Blocks deklariert `let mut` eine Variable, der mit `:=` ein neuer Wert zugewiesen werden kann.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Die Werte selbst sind weiterhin unveränderlich. `n := n - 3` ändert nicht die Zahl `10`; es sorgt dafür, dass der Name `n` auf eine neue Zahl verweist. Nichts außerhalb des `do`-Blocks kann die Änderung sehen.

## `for`-Schleifen

`for x in xs do` führt den Schleifenblock einmal für jedes Element einer Liste aus.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Ein Bereich liefert eine Schleife über Zahlen. `0...n` zählt von `0` bis ausschließlich `n`. `1...=n` zählt von `1` bis einschließlich `n`.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while`-Schleifen

`while` wiederholt seinen Schleifenblock, solange eine Bedingung gilt.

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

Lean prüft nicht, ob eine `while`-Schleife jemals endet. Wenn die Bedingung nie falsch wird, läuft das Programm endlos.

## Eine Schleife vorzeitig verlassen

Innerhalb einer Schleife springt `continue` zur nächsten Runde, und `break` verlässt die Schleife. Ein `if` ohne `else` ist innerhalb eines `do`-Blocks erlaubt: Wenn die Bedingung falsch ist, passiert nichts.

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

`return` verlässt die gesamte Funktion sofort, sogar aus der Mitte einer Schleife.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
