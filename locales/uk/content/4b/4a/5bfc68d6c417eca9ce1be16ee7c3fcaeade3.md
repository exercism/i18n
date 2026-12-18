# Докладніше

Lean належить до функційних мов, але деякі алгоритми найлегше записати як послідовність кроків. Lean дозволяє записати їх у такому стилі й усередині звичайної функції.

## `Id.run do`

Блок `do` складається з послідовності кроків, по одному на рядок. `Id.run do` виконує ці кроки і повертає остаточний результат. `return` вказує, яким є цей результат.

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## Змінювані змінні

Усередині блоку `do` `let mut` оголошує змінну, якій можна присвоїти нове значення за допомогою `:=`.

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

Самі значення й далі незмінні. `n := n - 3` не змінює число `10`; ця інструкція змушує імʼя `n` вказувати на нове число. Ніщо поза блоком `do` не бачить цієї зміни.

## Цикли `for`

`for x in xs do` виконує своє тіло по одному разу для кожного елемента масиву.

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

Діапазон задає цикл по числах. `0...n` рахує від `0` до `n`, не включаючи `n`. `1...=n` рахує від `1` до `n` включно.

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## Цикли `while`

`while` повторює своє тіло, доки умова виконується.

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

Lean не перевіряє, чи цикл `while` завершується. Якщо умова ніколи не стає неправдою, програма працює нескінченно.

## Достроковий вихід із циклу

Усередині циклу `continue` переходить до наступної ітерації, а `break` виходить із циклу. Усередині блоку `do` дозволено `if` без `else`: коли умова неправдива, нічого не відбувається.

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

`return` одразу виходить із усієї функції, навіть із середини циклу.

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
