# Lambda 与 `apply`

在 Tcl 中，简短的转换或比较器不一定非要定义成有名字的 `proc`。你可以把匿名函数（即**lambda**）表示为一个列表，并用`apply`调用它。

## 定义和调用 Lambda（`apply`）

lambda 是一个双元素列表`{argList body}`，`apply lambda ?arg ...?`会用给定的参数运行它：

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

和`proc`一样，`argList`支持多个形参、默认值（`{x {step 1}}`）以及可变参数`args`：

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## 在 `lmap`、`lfilter` 和 `lsort -command` 中使用 Lambda

因为 lambda 只是一个列表值，你可以把它存进变量、传给过程，并在`lmap`或`lfilter`内部调用它：

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

要用自定义顺序给列表排序，`lsort`接受一个`-command cmdPrefix`选项。
**命令前缀**是一条命令（以及它前面可能带的参数），`lsort`会把正在比较的两个元素作为额外参数追加到这条命令后面。
你的比较命令必须：第一个元素排在第二个前面时返回一个负整数，两者相等时返回`0`，排在后面时返回一个正整数。

把`[list apply $cmp]`作为命令前缀传进去，就能用 lambda 来排序：

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

注意，`[list apply $byScoreDesc]`会安全地构造一个双元素命令前缀，而不进行字符串插值。
