# 概要

## 数値の比較

Leanでは、数値を次の演算子で比較します。

| 演算子 | 意味 | 例 |
| ------ | ------------------------ | ----------------- |
| `==`     | 等しい                 | `3 == 3 -- true`  |
| `!=`     | 等しくない             | `3 != 3 -- false` |
| `<`      | より小さい                | `3 < 5 -- true`   |
| `<=`     | 以下    | `5 <= 5 -- true`  |
| `>`      | より大きい             | `3 > 5 -- false`  |
| `>=`     | 以上 | `3 >= 5 -- false` |

比較は、`Bool`が求められる場所ならどこでも使えます。

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=`は`≤`、`>=`は`≥`とも書けます。

## `if`式

`if`は、条件に応じて2つの値から1つを選びます。

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

Leanでは、`if`は式です。`3 + 4`に値があるのと同じように、`if`にも値があります。
そのため、`if`には必ず`else`が必要です。
`else`がなければ、条件が偽のときに値が決まりません。

2つの分岐は同じ型でなければなりません。
`ticketPrice`では、`5`も`10`も`Nat`です。

条件には、比較や`Bool`の値なら何でも使えます。`&&`、`||`、`!`を使って組み立てたものも含まれます。

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## 3つ以上の場合

3つ以上の場合は、`else`の分岐にもう1つ`if`を入れます。
これは通常、`else if`と書きます。

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

条件は上から順に調べられ、最初に成り立った条件の値が選ばれます。
2つ目の分岐に進むのは`kg < 2`が偽だったときだけなので、`kg >= 2`をもう一度確認する必要はありません。
