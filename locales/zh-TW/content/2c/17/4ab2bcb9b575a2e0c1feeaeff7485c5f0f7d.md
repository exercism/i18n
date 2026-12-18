# 關於

## 比較數字

Lean 使用下列運算子比較數字。

| 運算子 | 意義 | 範例 |
| ------ | ---- | ---- |
| `==`   | 等於 | `3 == 3 -- true` |
| `!=`   | 不等於 | `3 != 3 -- false` |
| `<`    | 小於 | `3 < 5 -- true` |
| `<=`   | 小於或等於 | `5 <= 5 -- true` |
| `>`    | 大於 | `3 > 5 -- false` |
| `>=`   | 大於或等於 | `3 >= 5 -- false` |

凡是需要`Bool`的地方，都可以使用比較。

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=`也可以寫成`≤`，`>=`也可以寫成`≥`。

## `if`運算式

`if`會根據條件，在兩個值之間做選擇。

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

在 Lean 中，`if`是運算式：它有一個值，就像`3 + 4`有一個值一樣。
這就是為什麼`if`一定需要`else`。
少了`else`，當條件為 false 時就沒有值了。

兩個分支的型別必須相同。
在`ticketPrice`中，`5`和`10`的型別都是`Nat`。

條件可以是任何比較或`Bool`值，包括用`&&`、`||`和`!`組合而成的值。

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## 多於兩種情況

如果情況超過兩種，就在`else`分支裡再放一個`if`。
這種寫法通常寫成`else if`。

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

條件會由上往下檢查，第一個成立的條件會決定要選哪個值。
第二個分支只有在`kg < 2`為 false 時才會執行，所以不需要再檢查一次`kg >= 2`。
