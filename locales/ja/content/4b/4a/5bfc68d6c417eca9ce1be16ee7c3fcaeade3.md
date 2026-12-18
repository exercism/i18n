# 概要

Leanは関数型言語ですが、アルゴリズムの中には、手順を順番に並べた形で書くと一番簡単なものもあります。
Leanでは、そうしたアルゴリズムを普通の関数の中で同じスタイルで書くこともできます。

## `Id.run do`

`do`ブロックは、1行に1つずつ手順を並べたものです。
`Id.run do`は、それらの手順を実行し、最終的な結果を返します。
`return`は、その結果が何であるかを示します。

```lean
def area (width height : Nat) : Nat := Id.run do
  let size := width * height
  return size

#eval area 3 4 -- 12
```

## 可変変数

`do`ブロックの中では、`let mut`を使うと、`:=`で新しい値を代入できる変数を宣言できます。

```lean
def countdown : Nat := Id.run do
  let mut n := 10
  n := n - 3
  n := n * 2
  return n

#eval countdown -- 14
```

値そのものは依然として不変です。
`n := n - 3`は数値`10`を変えているわけではありません。
`n`という名前が新しい数値を指すようにしているだけです。
`do`ブロックの外からは、この変更が見えません。

## `for`ループ

`for x in xs do`は、配列の要素ごとに本体を1回ずつ実行します。

```lean
def sumOfSquares (xs : List Nat) : Nat := Id.run do
  let mut total := 0
  for x in xs do
    total := total + x * x
  return total

#eval sumOfSquares [1, 2, 3] -- 14
```

範囲を使えば、数値を順に扱うループを書けます。
`0...n`は、`0`から`n`を含まない範囲で数えます。
`1...=n`は、`1`から`n`まで、`n`も含めて数えます。

```lean
def factorial (n : Nat) : Nat := Id.run do
  let mut result := 1
  for i in 1...=n do
    result := result * i
  return result

#eval factorial 5 -- 120
```

## `while`ループ

`while`は、条件が成り立っている間、本体を繰り返します。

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

Leanは、`while`ループが終了するかどうかを確認しません。
条件が一度も偽にならない場合、プログラムは永遠に動き続けます。

## ループから早めに抜ける

ループの中では、`continue`で次の回へスキップし、`break`でループを抜けます。
`do`ブロックの中では、`else`のない`if`も使えます。
条件が偽のときは、何も起こりません。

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

`return`は、ループの途中からでも、関数全体を一度に抜けます。

```lean
def firstAbove (limit : Nat) (xs : List Nat) : Option Nat := Id.run do
  for x in xs do
    if x > limit then return some x
  return none

#eval firstAbove 10 [4, 12, 30] -- some 12
#eval firstAbove 50 [4, 12, 30] -- none
```
