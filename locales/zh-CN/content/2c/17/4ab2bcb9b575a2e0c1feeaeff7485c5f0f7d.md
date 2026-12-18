# 关于

## 比较数字

Lean 使用以下运算符比较数字。

| 运算符 | 含义 | 示例 |
| -------- | ------------------------ | ----------------- |
| `==`     | 等于 | `3 == 3 -- true`  |
| `!=`     | 不等于 | `3 != 3 -- false` |
| `<`      | 小于 | `3 < 5 -- true`   |
| `<=`     | 小于或等于 | `5 <= 5 -- true`  |
| `>`      | 大于 | `3 > 5 -- false`  |
| `>=`     | 大于或等于 | `3 >= 5 -- false` |

凡是需要`Bool`的地方，都可以使用比较。

```lean
def isTeenager (age : Nat) : Bool :=
  age >= 13 && age <= 19

#eval isTeenager 15 -- true
#eval isTeenager 20 -- false
```

`<=`也可以写成`≤`，`>=`也可以写成`≥`。

## `if`表达式

`if`根据条件在两个值之间做出选择。

```lean
def ticketPrice (age : Nat) : Nat :=
  if age < 12 then 5 else 10

#eval ticketPrice 8  -- 5
#eval ticketPrice 30 -- 10
```

在 Lean 中，`if`是一个表达式：它有一个值，就像`3 + 4`有一个值一样。
这就是为什么`if`总是需要一个`else`。
如果没有`else`，当条件为假时就没有值。

两个分支的类型必须相同。
在`ticketPrice`中，`5`和`10`都是`Nat`。

条件可以是任何比较或`Bool`值，包括由`&&`、`||`和`!`构建的值。

```lean
def busFare (age : Nat) (hasPass : Bool) : Nat :=
  if age < 6 || hasPass then 0 else 2

#eval busFare 4 false  -- 0
#eval busFare 30 true  -- 0
#eval busFare 30 false -- 2
```

## 多于两种情况

如果有超过两种情况，就在`else`分支中再放一个`if`。
这通常写成`else if`。

```lean
def shippingCost (kg : Nat) : Nat :=
  if kg < 2 then 5
  else if kg < 10 then 12
  else 30

#eval shippingCost 1  -- 5
#eval shippingCost 4  -- 12
#eval shippingCost 25 -- 30
```

条件会从上到下依次检查，第一个成立的条件决定最终的值。
只有在`kg < 2`为假时才会进入第二个分支，因此它不需要再次检查`kg >= 2`。
