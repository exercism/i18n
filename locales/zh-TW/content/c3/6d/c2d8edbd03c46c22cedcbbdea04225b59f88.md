# Lambda 與`apply`

在 Tcl 裡，如果只是要做個簡單的轉換或比較，你不一定每次都得定義一個有名字的`proc`。你可以把匿名函式（**lambda**）表示成一個陣列，再用`apply`呼叫它。

## 定義與呼叫 Lambda（`apply`）

Lambda 是一個兩元素的陣列`{argList body}`，而`apply lambda ?arg ...?`會用你給的引數執行它：

```tcl
set square {{x} {
    expr {$x * $x}
}}

puts [apply $square 6]
# => 36
```

和`proc`一樣，`argList`支援多個參數、預設值（`{x {step 1}}`），以及可變長度的`args`：

```tcl
set add {{a {b 10}} {
    expr {$a + $b}
}}

puts [apply $add 5]
# => 15
puts [apply $add 5 3]
# => 8
```

## 搭配`lmap`、`lfilter`與`lsort -command`使用 Lambda

因為 lambda 就是一個陣列值，你可以把它存進變數、傳給某個程序，或在`lmap`、`lfilter`裡套用它：

```tcl
set nums {1 2 3 4 5 6}
set isEven {{n} {expr {$n % 2 == 0}}}
set double {{n} {expr {$n * 2}}}

set evens [lfilter n $nums {apply $isEven $n}]
puts [lmap n $evens {apply $double $n}]
# => 4 8 12
```

要以自訂排序方式排序陣列時，`lsort`接受`-command cmdPrefix`選項。
**命令前綴**是一個命令（以及任何前置引數），`lsort`會把要比較的兩個元素當成額外的引數附加在它後面。
你的比較命令必須回傳負整數（第一個元素排在第二個前面時）、`0`（兩者相等時），或正整數（第一個元素排在第二個後面時）。

要用 lambda 排序時，請把`[list apply $cmp]`當成命令前綴傳進去：

```tcl
set byScoreDesc {{a b} {
    expr {[lindex $b 1] - [lindex $a 1]}
}}

set players {{alice 85} {bob 92} {carol 78}}
puts [lsort -command [list apply $byScoreDesc] $players]
# => {bob 92} {alice 85} {carol 78}
```

注意`[list apply $byScoreDesc]`會安全地組出一個兩元素的命令前綴，過程中不會有任何字串插值。
