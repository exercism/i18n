# 陣列疊代

Tcl 將陣列的疊代視為一種通用、可組合的模式，`foreach`、`lmap`和`lfilter`都共用這個模式。
再搭配用來產生數字範圍的`lseq`，這些指令讓你不需要手動的索引計數器或可變的累加器變數，就能建立、轉換、篩選及走訪陣列。

## 多變數`foreach`

在其一般形式中，`foreach`會在迴圈主體之前接受一或多對變數陣列與值陣列：

```tcl
foreach varlist1 list1 ?varlist2 list2 ...? body
```

當陣列依序儲存分組的記錄（例如鍵值對、座標或平面表格）時，請將以大括號包住的變數名稱陣列傳入`varlist1`：

```tcl
set scores {Alice 95 Bob 82 Carol 91}

foreach {name score} $scores {
    puts "$name scored $score"
}
# => Alice scored 95
# => Bob scored 82
# => Carol scored 91
```

如果陣列長度不是變數數量的整數倍，最後一次疊代中多出來的變數會被設為`""`：

```tcl
foreach {a b c} {1 2 3 4} {
    puts [list $a $b $c]
}
# => 1 2 3
# => 4 {} {}
```

## 多陣列`foreach`

若要以同步方式走訪兩個以上的陣列，請在主體之前交替傳入變數陣列與值陣列引數：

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

迴圈會執行最長陣列所需的疊代次數。
較短的陣列在用盡元素後會產生`""`。
你也可以在一次`foreach`呼叫中，結合多變數解包與多陣列疊代：

```tcl
foreach {x y} {0 0 1 2} label {origin point} {
    puts "$label: ($x, $y)"
}
# => origin: (0, 0)
# => point: (1, 2)
```

## 使用`lmap`轉換陣列

`lmap`使用與`foreach`相同的語法概要，但會回傳一個新陣列，其中包含每次疊代主體的結果：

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

在`lmap`中使用`continue`會略過在該次疊代附加元素，而`break`會提早結束迴圈，並回傳目前為止收集到的元素：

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

與其初始化空陣列並在`foreach`中呼叫`lappend`，不如使用`lmap`。
請注意，`lmap`是以值為基礎，不會修改輸入陣列。

## 使用`lfilter`篩選陣列（Tcl 9.1）

`lfilter`（Tcl 9.1 引入）共用相同的迴圈語法概要：

```tcl
lfilter varname list body
lfilter varlist1 list1 ?varlist2 list2 ...? body
```

它會為每次疊代評估`body`，並保留腳本回傳布林真值的元素：

```tcl
set mixed {10 "hello" 25 "" 3}
set ints [lfilter item $mixed {string is integer -strict $item}]
puts $ints
# => 10 25 3
```

### `lfilter`的關鍵細節

- **主體是 Tcl 腳本，不是`expr`運算式**：請寫`{expr {$n > 3}}`，而不是`{$n > 3}`。
  像`{$n > 3}`這樣的裸運算式會嘗試把代入後的數字當成指令名稱來呼叫，因而失敗。
- **多變數與多陣列收集**：當`lfilter`使用多個變數或多個陣列時，只會把**第一個變數陣列中的第一個變數**的值收集到結果中：

```tcl
set pairs {a 1 b 2 c 3}
puts [lfilter {key val} $pairs {expr {$val >= 2}}]
# => b c

set items {apple banana cherry}
set keep  {1 0 1}
puts [lfilter item $items flag $keep {set flag}]
# => apple cherry
```

- **`continue`與`break`**：就像在`lmap`中一樣，`continue`會略過目前元素（不會保留它），而`break`會提早停止疊代，並回傳目前為止收集到的元素。

## 使用`lseq`產生序列（Tcl 9.0）

`lseq`（Tcl 9.0 引入）會產生數字陣列（整數或浮點數值），不需要`for`迴圈：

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

你也可以用`by`指定步長，或用`count`指定固定的元素數量：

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

### `lseq`的常見陷阱

- **方向與步長正負號**：`lseq 5 to 1`會自動以`-1`為步長，但如果你明確提供`by`步長，而該步長的正負號會讓移動方向遠離結束值（例如`lseq 1 to 5 by -1`），`lseq`會回傳空陣列`{}`。
- **沒有`from`關鍵字**：`lseq`會直接把`start`當成第一個引數（`lseq 1 to 5`，而不是`lseq from 1 to 5`）。
- **浮點數捨入**：就像所有 IEEE 754 浮點數運算一樣，小數步長可能會累積微小的捨入差異；當需要精確的小數值時，建議使用整數`lseq`，並在`lmap`中進行縮放。
