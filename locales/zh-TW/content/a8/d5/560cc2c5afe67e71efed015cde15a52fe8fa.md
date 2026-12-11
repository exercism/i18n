# 提示

## 一般

- 一律用大括號把`for`和`while`的條件運算式包起來（`for {set i 0} {$i < $len} {incr i}`和`while {$days < $len}`），而且不要把條件裡的子運算式包進`[expr {...}]`。
- 依序走訪陣列中的每個元素時，優先用`foreach`；要處理特定的索引範圍或自訂遞增量時，則用`for`。
- Tcl 的迴圈指令會回傳`""`，所以請在迴圈開始前先初始化一個累加用的變數，迴圈結束後再回傳它。
- 可以參考[迴圈概念][loops]、[陣列概念][lists]，以及 Tcl 9.0 官方手冊中[`foreach`][tcl-foreach]、[`for`][tcl-for]、[`while`][tcl-while]、[`break`][tcl-break]和[`continue`][tcl-continue]的頁面。

## 1. 計算來訪鳥兒的總數

- 用`foreach`逐一走訪`$birdsPerDay`裡的每日數量（第一個引數傳入不帶`$`的變數名稱）。
- 用`incr`把每天的數量累加到總數上。

## 2. 計算某一週的來訪鳥兒數量

- 用`expr {($week - 1) * 7}`算出`$week`的起始索引，結束索引則設為起始索引再往後`7`天（不含在內）。
- 用`for`迴圈從起始索引跑到結束索引，並用`lindex`取出每個元素。

## 3. 修正計數錯誤

- 別忘了`incr`可以接受遞增量的引數（`incr i 2`），你可以直接把它放在`for`迴圈的`next`指令碼裡。
- 先用`lindex`讀出目前的元素，加上`1`，再用`lset`更新區域變數`birdsPerDay`中索引`$i`的值。

## 4. 找出達到目標鳥數花了多少天

- 先處理`$target <= 0`的情況，直接回傳`0`。
- 用`while`迴圈，只要`$birdsPerDay`還有剩下的天數，而且累計總數仍低於`$target`就繼續跑（或是在`$total >= $target`時用`break`提早跳出）。
- 迴圈結束後，檢查`$total`是否達到`$target`，再決定要回傳天數還是`-1`。

## 5. 加總攝影機斷線前忙碌日子的鳥數

- 用`foreach`走訪`$birdsPerDay`，檢查每一天的數量。
- 如果數量是`-1`，立刻用`break`跳出迴圈。
- 如果數量小於`5`，在加進忙碌日子的總數之前，先用`continue`跳過這一輪剩下的部分。

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
