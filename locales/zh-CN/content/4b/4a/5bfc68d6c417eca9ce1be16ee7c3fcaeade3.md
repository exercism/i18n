# 关于

Lean 是一门函数式语言，但有些算法最容易写成一系列步骤。Lean 也允许你以这种风格编写它们，放在普通函数里面。

## `Id.run do`

一个`do`块包含一系列步骤，每行一个。
`Id.run do`会运行这些步骤，并给出最终结果。
`return`用来指明这个结果是什么。

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## 可变变量

在`do`块内部，`let mut`声明一个变量，可以用`:=`给它赋新值。

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

这些值本身仍然是不可变的。
`n := n - 3`不会改变数字`10`；它只是让名字`n`指向一个新的数字。
`do`块之外的任何东西都看不到这个变化。

## `for` 循环

`for x in xs do`会对数组中的每个元素运行一次循环体。

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

范围可以生成一个遍历数字的循环。
`0...n`从`0`数到`n`，但不包括`n`。
`1...=n`从`1`数到`n`，并且包括`n`。

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while` 循环

只要条件成立，`while`就会重复执行它的循环体。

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

Lean 不会检查`while`循环是否会结束。
如果条件永远不会变成 false，程序就会永远运行下去。

## 提前离开循环

在循环内部，`continue`会跳到下一轮，而`break`会跳出循环。
在`do`块内部，允许使用没有`else`的`if`：当条件为 false 时，什么也不会发生。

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

`return`会立刻离开整个函数，即使它位于循环中间。

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
