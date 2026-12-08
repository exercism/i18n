# 引用与替换

Tcl 的整个语法由一小套共 12 条规则决定，这套规则称为[**Dodekalogue**][dodekalogue]。
大多数语言会为关键字、运算符和字符串字面量分别使用独立的语法规则。
Tcl 则不同：它会把每个脚本解析成由单词构成的命令，在从左到右的单遍处理中对这些单词应用引用与替换，然后把得到的单词传给每条命令。

## 单词与引用边界

默认情况下，空白字符（空格和制表符）分隔单词，换行或分号（`;`）分隔命令。要在单个单词中包含空格、换行或分号，必须用大括号`{}`或双引号`""`把它括起来。

Tcl 有一条关键规则：引号和大括号只有出现在单词的**第一个字符**位置时才生效。如果`"`或`{`出现在单词中间，Tcl 会把它当作普通的字面字符：

```tcl
set a foo"bar"
puts $a
# => foo"bar"

set b foo{bar}
puts $b
# => foo{bar}
```

## 大括号（`{}`）：延迟替换与字面分组

大括号会把直到匹配的右大括号为止的所有内容归组为一个单词，并且不执行变量替换、命令替换或反斜杠替换：

```tcl
set user "Grace"
set raw {User: $user, length: [string length $user], path: C:\temp}
puts $raw
# => User: $user, length: [string length $user], path: C:\temp
```

`{...}`内的嵌套大括号会被跟踪，并作为值的一部分保留下来，这就是过程体、`if`块和`expr`表达式要用大括号包起来的原因。由于 Tcl 即使在`{...}`内也会统计大括号嵌套，所以用大括号括起来的单词中，任何不配对的字面大括号都必须用反斜杠转义（`\{`或`\}`）。

“大括号内不发生替换”的唯一例外是**反斜杠换行**（`\`位于行末）：Tcl 会把反斜杠、换行以及下一行开头的所有空格或制表符替换成一个空格，即使在大括号内也是如此。

```tcl
set text {line one \
    line two}
puts $text
# => line one line two
```

## 双引号（`""`）：分组并执行替换

双引号会把直到匹配的右引号为止的所有内容归组为一个单词，包括空格、换行和分号。与大括号不同，双引号允许在单词内进行变量替换（`$`）、命令替换（`[...]`）和反斜杠替换（`\`）：

```tcl
set lang "Tcl"
set msg "Welcome to $lang!\nVersion: [info patchlevel]"
puts $msg
# => Welcome to Tcl!
# => Version: 9.0.1
```

你的具体版本号可能因 Tcl 安装而异。

## 变量替换（`$`）

当 Tcl 遇到`$`时，会读取变量名并替换成它的值。有两种形式：

- `$name`：读取由 ASCII 字母、数字和下划线组成的变量。
- `${name}`：读取名称中包含`[A-Za-z0-9_]`之外字符的变量，或把变量名与相邻字符分隔开。

```tcl
set prefix "log"
puts "${prefix}_2026.txt"
# => log_2026.txt

set {weird name} "valid"
puts ${weird name}
# => valid
```

## 命令替换（`[...]`）

方括号`[...]`会调用一个嵌套的 Tcl 脚本，并用其最后一条命令的返回值替换方括号中的表达式：

```tcl
set items {apple banana cherry}
puts "Count: [llength $items]"
# => Count: 3
```

命令替换可以相互嵌套，而且不会产生新的单词边界：

```tcl
puts "prefix-[string toupper [string range "abcdef" 0 2]]-suffix"
# => prefix-ABC-suffix
```

当作整个单词使用的命令替换始终恰好是一个实参，即使它的结果中包含空格也是如此：

```tcl
proc count_args {args} { return [llength $args] }
proc greeting {} { return "hello world" }

puts [count_args hello world]
# => 2
puts [count_args [greeting]]
# => 1
```

## 反斜杠替换（`\`）

反斜杠`\`会取消下一个字符的特殊含义，或生成控制字符或 Unicode 字符。常见转义包括：

- `\$`、`\[`、`\]`、`\"`、`\\`、`\{`、`\}`：字面特殊字符。
- `\n`、`\t`、`\r`、`\a`、`\b`、`\f`、`\v`：标准控制字符。
- `\xHH`：两位十六进制字符。
- `\uHHHH`和`\UHHHHHHHH`：4 位和 8 位 Unicode 码点（Tcl 9 能干净地支持完整的 Unicode 转义）。
- `\`后跟一个换行：续行，会把反斜杠、换行以及下一行开头的缩进合并成一个空格。

```tcl
puts "A\tB\nSmile: \u263A"
```

## 单遍求值（不重新扫描）

Tcl 会从左到右进行**单遍**替换。变量替换或命令替换的结果绝不会再被扫描，以寻找更多的`$`、`[...]`或用于拆分单词的字符：

```tcl
set payload {[puts "boom"] $other}
puts "Payload is: $payload"
# => Payload is: [puts "boom"] $other
```

由于 Tcl 不会按空格重新拆分替换后的值，所以包含空格的变量传给命令时仍是一个单独的实参：

```tcl
set filename "my report.txt"
puts $filename
# Passes one argument: "my report.txt"
```

## 常见坑

- **把引号或大括号放在单词中间**：`set x hello"world"`会把引号当作字面字符保留；应当把引号放在整个单词的外面（`"helloworld"`）。
- **在双引号中忘记在字面`$`或`[`前写`\`**：不需要替换时，使用大括号`{...}`；或者在`"..."`内用`\$`和`\[`转义。
- **`proc`过程体注释中的大括号不配对**：因为`proc`的过程体是一个用大括号括起来的单词，所以即使是在`#`注释里，不配对的`{`或`}`也会破坏解析，除非对它进行转义。

  ~~~~exercism/caution
  这是一个非常常见的错误。
  
  与大多数语言不同，Tcl 在寻找大括号单词的结尾时不会识别注释。
  它只统计大括号，因此注释中的文本会被当作普通文本对待。
  只有在之后把过程体作为脚本求值时，注释才会被识别。
  注释里成对的大括号没有影响，但只要有一个不配对，计数就会出错：

  ```tcl
  proc demo {} {
      # An unmatched { in a comment
      puts "hi"
  }
  # => missing close-brace: possible unbalanced brace in comment
  ```

  不配对的`}`会让过程体提前结束，于是原本属于过程体的其余内容会被当作顶层命令来运行。
  要避免这个问题，可以在注释中让大括号保持配对，或者对它们进行转义（`\{`、`\}`）。
  ~~~~


[dodekalogue]: https://www.tcl-lang.org/man/tcl9.1/TclCmd/Tcl.html
