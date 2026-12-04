# 布尔值

在 Tcl 中，规范的布尔结果用整数 `1`（真）和 `0`（假）表示。同时，Tcl 的命令和表达式接受大量不区分大小写的布尔字符串。Tcl 会在第一次检查后缓存原生的布尔内部表示，这样重复求值时速度依然很快。

## 布尔词汇与真值判断

在布尔语境中，Tcl 会根据所用的命令识别两类相互重叠的值：

| 类别 | 真值 | 假值 | 接受者 |
| --- | --- | --- | --- |
| 布尔字面量 | `1`、`true`、`yes`、`on` | `0`、`false`、`no`、`off` | `expr`、`if`、`while`、`string is boolean` |
| 任意数字 | 任何非零的整数或浮点数（`42`、`-1`、`3.14`、`Inf`） | `0`、`0.0`、`-0.0` | `expr`、`if`、`while`（不含 `string is boolean`） |

布尔词**不区分大小写**（`True`、`YES`、`oFf`），Tcl 也接受布尔词的任何**无歧义前缀**（`t`、`tr`、`y`、`f`、`n`、`of`）：

```tcl
puts [expr {bool("YES")}]   ;# => 1
puts [expr {bool("tr")}]    ;# => 1
puts [expr {bool("of")}]    ;# => 0
```

单个字母 `"o"` 会被拒绝（`expected boolean value but got "o"`），因为它在 `on` 和 `off` 之间有歧义。
在你自己的代码里，为了清晰起见，优先使用规范的 `1`/`0` 或完整单词 `true`/`false`；前缀匹配主要是为了处理交互式输入或配置输入。

~~~~exercism/note
为什么 Tcl 接受 `yes`/`no`、`on`/`off` 以及缩写前缀作为布尔值？
Tcl 诞生于 1988 年，是一种嵌入在工作站工具中的交互式命令语言，因此内置了 `yes`/`no` 和前缀简写（`y`、`n`、`t`、`f`），省去在命令提示符下打字。
`on` 和 `off` 是在 1992 年 Tk 早期开发期间加入的，用来匹配 X11 资源文件（`.Xdefaults`）以及开关式控件和通道选项。
~~~~

### `expr` 中的裸词

在 `expr {...}` 内部，不带引号的单词通常会被当作语法错误拒绝（`invalid bareword`），但有两个例外：被识别的布尔词（包括它们的无歧义前缀）和浮点数 `Inf`/`NaN`。
正因如此，`true`、`false`、`yes`、`no`、`on` 和 `off` 才能直接作为字面量出现在花括号表达式中：

```tcl
puts [expr {true && !off}]
# => 1
```

## `expr` 中的逻辑运算符与优先级

`expr` 提供三个逻辑运算符，按优先级从高到低列出：

| 运算符 | 元数 | 优先级 | 说明 |
| --- | --- | --- | --- |
| `!` | 一元前缀 | 最高 | 逻辑非（操作数为假时返回 `1`，为真时返回 `0`） |
| `&&` | 二元中缀 | 中间 | 短路逻辑与 |
| `\|\|` | 二元中缀 | 最低 | 短路逻辑或 |

这三个运算符都始终返回 `1` 或 `0`：

```tcl
set connected yes
set authenticated false
set local_override on

puts [expr {$connected && ($authenticated || $local_override)}]
# => 1
```

### 短路求值

`&&` 和 `||` 先求值左操作数，只在需要时才求值右操作数：

- 在 `a && b` 中，如果 `a` 为假，`expr` 会立即返回 `0`，不求值 `b`。
- 在 `a || b` 中，如果 `a` 为真，`expr` 会立即返回 `1`，不求值 `b`。

短路求值可以让你保护一个原本会在无效输入上出错的表达式：

```tcl
set raw "invalid"

puts [expr {[string is boolean -strict $raw] && $raw}]
# => 0
```

因为 `[string is boolean -strict $raw]` 返回 `0`，`expr` 根本不会尝试把 `$raw` 解析为布尔值。

### 用 `bool()` 规范化值

单操作数的 `expr` 会原样返回它的操作数，不做转换（`expr {"true"}` 求值为 `"true"`，`expr {42}` 求值为 `42`）。
当过程需要从可能存放着 `"yes"`、`"false"` 或非布尔数字的变量中返回规范的 `1` 或 `0` 时，可以把它包在 `bool()` 里（`bool()` 解析为 `::tcl::mathfunc::bool`），或者用 `!!` 双重取反：

```tcl
set setting "on"

puts [expr {$setting}]
# => on

puts [expr {bool($setting)}]
# => 1

puts [expr {!!$setting}]
# => 1
```

### 逻辑运算符与按位运算符

不要混淆逻辑运算符 `&&`、`||` 与单字符的按位运算符 `&`、`|`：

- `&&` 和 `||` 接受任何布尔词或数字，会短路，并且总是返回 `1` 或 `0`。
- `&` 和 `|` **只接受整数**（遇到 `"true"` 或 `1.5` 就会报错），会立即求值**两边**，并计算按位结果（`expr {2 & 1}` 的结果是 `0`，尽管 `2` 和 `1` 都为真！）。

## 用 `string is` 检查布尔字符串

要在不触发异常的情况下校验不可信的文本，可以使用 `string is` 系列命令：

- `string is boolean ?-strict? string`：如果 `string` 是有效的布尔字面量就返回 `1`，否则返回 `0`。
- `string is true ?-strict? string`：如果 `string` 是有效的真值字面量（`1`、`true`、`yes`、`on` 或无歧义前缀），就返回 `1`。
- `string is false ?-strict? string`：如果 `string` 是有效的假值字面量（`0`、`false`、`no`、`off` 或无歧义前缀），就返回 `1`。

```tcl
puts [string is boolean -strict "yes"]     ;# => 1
puts [string is boolean -strict "0"]       ;# => 1
puts [string is boolean -strict "1.0"]     ;# => 0
puts [string is true -strict "False"]      ;# => 0
puts [string is false -strict "False"]     ;# => 1
```

要记住的几个关键行为：

- **校验时总是传入 `-strict`**：过去，`string is <class> ""` 对空字符串返回 `1`，这样交互式表单字段在输入过程中可以保持空白。
  传入 `-strict` 后，空字符串就会返回 `0`。
- **只认布尔词汇**：与 `expr` 和 `bool()` 不同，`string is boolean` 会拒绝一般的整数和浮点数，比如 `2`、`-1`、`0x1` 或 `0.0`。

## 常见的坑

- **用 `==` 比较布尔值**：永远不要写 `expr {$flag == true}` 或 `expr {$flag == 1}`。
  在 Tcl 中，只有当两个操作数都是数字时 `==` 才做数值比较；否则它比较的是字符串，所以 `expr {"true" == 1}` 和 `expr {"yes" == "true"}` 的求值结果都是 `0`！
  应该写 `expr {bool($flag)}`（取反则写 `expr {!$flag}`），要判断两个布尔值是否逻辑等价，用 `expr {bool($a) == bool($b)}`。
- **指望单参数的 `expr {$flag}` 返回 `1` 或 `0`**：如果 `$flag` 是 `"true"`，`expr {$flag}` 返回的就是 `"true"`。
  需要返回 `1` 或 `0` 时，请用 `expr {bool($flag)}`。
- **忘了在 `string is boolean` 上加 `-strict`**：`[string is boolean ""]` 求值为 `1`，而 `expr {bool("")}` 会抛出错误。
  始终写成 `string is boolean -strict $val`。
- **用 `&` 或 `|` 代替 `&&` 或 `||`**：单个 `&` 和 `|` 是整数按位运算符，既不短路，也不接受 `"true"` 这样的词。
