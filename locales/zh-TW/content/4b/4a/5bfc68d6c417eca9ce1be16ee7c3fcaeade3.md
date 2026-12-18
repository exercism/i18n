# 關於

Lean 是一門函式式語言，但有些演算法最適合寫成一連串的步驟。
Lean 也讓你能在一般函式裡，用這種風格來寫。

## `Id.run do`

`do`區塊是一連串的步驟，每行一個。
`Id.run do`會執行這些步驟，並回傳最終結果。
`return`會指出那個結果是什麼。

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## 可變變數

在`do`區塊中，`let mut`會宣告一個變數，之後可以用`:=`賦予新值。

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

這些值本身仍然是不可變的。
`n := n - 3`並不會改變數字`10`；它會讓名稱`n`指向一個新的數字。
`do`區塊外的任何東西都看不到這項變更。

## `for`迴圈

`for x in xs do`會針對陣列中的每個元素，執行一次迴圈主體。

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

範圍可以產生一個走訪數字的迴圈。
`0...n`會從`0`數到`n`，但不包含`n`。
`1...=n`會從`1`數到`n`，且包含`n`。

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while`迴圈

`while`會在條件成立時重複執行它的主體。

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

Lean 不會檢查`while`迴圈是否會結束。
如果條件永遠不會變成 false，程式就會一直執行下去。

## 提早離開迴圈

在迴圈中，`continue`會跳到下一輪，而`break`會離開迴圈。
在`do`區塊中，允許使用沒有`else`的`if`：當條件為 false 時，什麼都不會發生。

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

`return`會立刻離開整個函式，即使是在迴圈的中途也一樣。

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
