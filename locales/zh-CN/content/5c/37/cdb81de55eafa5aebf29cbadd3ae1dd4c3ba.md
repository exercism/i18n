# 数组迭代

Tcl 把对数组的迭代看作一种通用、可组合的模式，`foreach`、`lmap` 和 `lfilter` 都共享这一模式。
再加上用于生成数字区间的 `lseq`，这些命令让你无需手动维护下标计数器或可变的累加变量，就能构建、转换、筛选和遍历数组。

## 多变量 `foreach`

在通用形式中，`foreach` 会在循环体之前接受一对或多对变量名数组和值数组：

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

当一个数组按顺序存放成组的记录时（例如键值对、坐标或扁平表格），把用大括号括起来的变量名数组作为 `varlist1` 传入：

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

如果数组的长度不是变量个数的整数倍，最后一轮迭代中多出来的变量会被设为 `""`：

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## 多数组 `foreach`

要同步遍历两个或多个数组，在循环体之前交替给出变量名数组和值数组参数：

```tcl
set names {Alice Bob Carol}
set roles {maintainer contributor}

foreach name $names role $roles {
    puts "$name -> $role"
}
# => Alice -> maintainer
# => Bob -> contributor
# => Carol -> 
```

循环的迭代次数由最长的数组决定。
较短的数组在元素用完后会返回 `""`。
你也可以在单次 `foreach` 调用中同时使用多变量解包和多数组迭代：

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## 用 `lmap` 转换数组

`lmap` 的用法与 `foreach` 相同，但会返回一个新数组，其中包含每次迭代循环体的结果：

```tcl
lmap varname list body
lmap varlist1 list1 ?varlist2 list2 ...? body
```

```tcl
set words {tcl list map}
set upper [lmap w $words {string toupper $w}]
puts $upper
# => TCL LIST MAP
```

在 `lmap` 中使用 `continue` 会跳过该次迭代的元素追加，而 `break` 会提前跳出循环，并返回已经收集到的元素：

```tcl
set nums {1 2 3 4 5 6}

set doubled_odds [lmap n $nums {
    if {$n % 2 == 0} {
        continue
    }
    if {$n > 5} {
        break
    }
    expr {$n * 2}
}]
puts $doubled_odds
# => 2 6 10
```

与其先初始化一个空数组再在 `foreach` 里调用 `lappend`，不如直接用 `lmap`。
注意 `lmap` 是基于值的，不会修改输入的数组。

## 用 `lfilter` 筛选数组（Tcl 9.1）

`lfilter`（Tcl 9.1 引入）的循环用法与上面相同：

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

它对每次迭代求值 `body`，并保留脚本返回布尔真值的元素：

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### `lfilter` 的关键细节

- **循环体是 Tcl 脚本，而不是 `expr` 表达式**：要写 `{expr {$n > 3}}`，而不是 `{$n > 3}`。
  像 `{$n > 3}` 这样的裸表达式会把替换后的数字当作命令名来调用，因而出错。
- **多变量与多数组收集**：当 `lfilter` 使用多个变量或多个数组时，只有**第一个变量名数组里的第一个变量**的值会被收集到结果中：

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue` 和 `break`**：与 `lmap` 中一样，`continue` 会跳过当前元素（不保留它），`break` 则会提前停止迭代，并返回到目前为止收集到的元素。

## 用 `lseq` 生成序列（Tcl 9.0）

`lseq`（Tcl 9.0 引入）无需 `for` 循环就能生成一个数字数组（整数或浮点数）：

```tcl
lseq start ?(..|to)? end ??by? step?
lseq start count count ??by? step?
lseq count ?by step?
```

```tcl
# Count from 0 to n-1
puts [lseq 4]
# => 0 1 2 3

# Inclusive range with "to" or ".."
puts [lseq 1 to 5]
# => 1 2 3 4 5

puts [lseq 5 .. 1]
# => 5 4 3 2 1
```

你也可以用 `by` 指定步长，或用 `count` 指定固定的元素个数：

```tcl
puts [lseq 0 to 10 by 2]
# => 0 2 4 6 8 10

puts [lseq 10 .. 1 by -3]
# => 10 7 4 1

puts [lseq 10 count 4 by 5]
# => 10 15 20 25

puts [lseq 0 to 0.5 by 0.1]
# => 0.0 0.1 0.2 0.3 0.4 0.5
```

### `lseq` 的常见陷阱

- **方向与步长符号**：`lseq 5 to 1` 会自动以 `-1` 为步长，但如果你显式给出的 `by` 步长符号背离终止值（例如 `lseq 1 to 5 by -1`），`lseq` 会返回空数组 `{}`。
- **没有 `from` 关键字**：`lseq` 直接把 `start` 作为第一个实参（写 `lseq 1 to 5`，而不是 `lseq from 1 to 5`）。
- **浮点数舍入**：与所有 IEEE 754 浮点运算一样，小数步长会累积微小的舍入误差；如果需要精确的十进制值，最好用整数 `lseq` 再在 `lmap` 中缩放。
