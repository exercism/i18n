# Részletesen

A Lean funkcionális nyelv, de bizonyos algoritmusokat a legkönnyebb lépések listájaként megírni. A Lean lehetővé teszi, hogy ebben a stílusban is írj, egy hétköznapi függvényen belül.

## `Id.run do`

A `do` blokk lépések sorozata, soronként egy lépéssel.
Az `Id.run do` végrehajtja ezeket a lépéseket, és visszaadja a végeredményt.
A `return` mondja meg, mi az az eredmény.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Módosítható változók

Egy `do` blokkon belül a `let mut` olyan változót deklarál, amelynek a `:=` segítségével új értéket adhatsz.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Maguk az értékek továbbra is változtathatatlanok.
Az `n := n - 3` nem változtatja meg a `10` számot, hanem eléri, hogy az `n` név egy új számra hivatkozzon.
A `do` blokkon kívülről semmi sem látja a változást.

## `for` ciklusok

A `for x in xs do` a törzsét egyszer futtatja le a lista minden elemére.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Egy tartomány a számokon való végigmenést biztosítja.
A `0...n` `0`-tól `n`-ig számol, de az `n`-t már nem tartalmazza.
A `1...=n` `1`-től `n`-ig számol, az `n`-t is beleértve.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while` ciklusok

A `while` addig ismétli a törzsét, amíg egy feltétel igaz.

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

A Lean nem ellenőrzi, hogy egy `while` ciklus valaha véget ér-e.
Ha a feltétel soha nem lesz hamis, a program örökké fut.

## A ciklus korai elhagyása

Egy cikluson belül a `continue` a következő körre ugrik, a `break` pedig elhagyja a ciklust.
Egy `else` nélküli `if` is megengedett egy `do` blokkon belül: ha a feltétel hamis, nem történik semmi.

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

A `return` azonnal elhagyja az egész függvényt, még egy ciklus közepéről is.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
