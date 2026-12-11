# 提示

## 通用

- 一定要给`for`和`while`的条件表达式加上大括号（`for {set i 0} {$i < $len} {incr i}`和`while {$days < $len}`），也不要把条件里的子表达式包在`[expr {...}]`中。
- 按顺序遍历数组中的每个元素时，优先用`foreach`；处理特定的下标范围或自定义步长时，用`for`。
- Tcl 的循环命令返回`""`，所以要在循环前初始化一个累加变量，循环结束后再返回它。
- 参见[循环概念][loops]、[数组概念][lists]，以及 Tcl 9.0 官方手册中[`foreach`][tcl-foreach]、[`for`][tcl-for]、[`while`][tcl-while]、[`break`][tcl-break]和[`continue`][tcl-continue]的页面。

## 1. 计算来访鸟的总数

- 用`foreach`遍历`$birdsPerDay`中每天的数量（第一个参数传变量名，不要带`$`）。
- 用`incr`把每天的数量累加到一个总数上。

## 2. 计算某一周的来访鸟数量

- 用`expr {($week - 1) * 7}`算出`$week`的起始下标，结束下标（不含）取`7`天之后。
- 用`for`循环从起始下标走到结束下标，每个元素用`lindex`取出。

## 3. 修正计数错误

- 记住`incr`可以接受步长参数（`incr i 2`），你可以直接把它写在`for`循环的`next`脚本里。
- 用`lindex`读出当前元素，加上`1`，再用`lset`更新下标`$i`处的局部变量`birdsPerDay`。

## 4. 求出达到目标鸟数量用了多少天

- 先处理`$target <= 0`的情况，直接返回`0`。
- 用`while`循环，只要`$birdsPerDay`里还有剩余的天数、并且累计总数仍低于`$target`就继续（也可以在`$total >= $target`时用`break`提前退出）。
- 循环结束后，检查`$total`是否达到了`$target`，以此决定返回天数还是`-1`。

## 5. 统计摄像头故障前忙碌日的鸟数量

- 用`foreach`遍历`$birdsPerDay`，查看每天的数量。
- 如果数量是`-1`，用`break`立即跳出循环。
- 如果数量小于`5`，在累加到忙碌日总数之前，用`continue`跳过本次迭代的剩余部分。

[loops]: https://exercism.org/tracks/tcl/concepts/loops
[lists]: https://exercism.org/tracks/tcl/concepts/lists
[tcl-foreach]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/foreach.html
[tcl-for]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/for.html
[tcl-while]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/while.html
[tcl-break]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/break.html
[tcl-continue]: https://www.tcl-lang.org/man/tcl9.0/TclCmd/continue.html
