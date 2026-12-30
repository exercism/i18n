# 简介

## 参数扩展

_参数扩展_是 bash 用某个值替换`$name`时发生的过程。写成花括号形式`${name...}`时，它还能在替换过程中改变这个值。

想象你有一个保存文件名的变量，比如`/home/alice/report.txt`，而你只想要基本名`report.txt`。或者你想把`.txt`换成`.bak`来做备份。也许脚本没有收到实参时，你想使用默认值。你本可以借助另一个程序来修改字符串，但 bash 自己就能在参数扩展中完成所有这些操作。

其中一些你可能在[变量][variables]一节中见过。

```bash
file=/home/alice/report.txt
echo "${file}"                 # => /home/alice/report.txt
echo "${file%.txt}.bak"        # => /home/alice/report.bak
echo "${file##*/}"             # => report.txt
echo "$file"                   # => /home/alice/report.txt
```

大多数参数扩展不会改变变量本身。它们只影响扩展产生的结果。要保留结果，就把它赋值给一个变量。

这些形式大多也适用于位置参数，比如`${1%.txt}`。

### 长度

`${#name}`是值中字符的数量。这与`$#`不同，后者是实参的数量。

```bash
word="hello"
echo "${#word}"                # => 5
```

~~~~exercism/advanced
什么算作一个字符取决于你的_区域设置_，也就是系统的语言设置。在 UTF-8 区域设置中，`é`是一个字符。在`C`区域设置中，bash 按字节计数，`é`占两个字节。

```bash
word="héllo"
echo "${#word}"                # => 5 in a UTF-8 locale, 6 in the C locale
```

有些符号看起来像一个字符，比如旗帜表情符号，实际上是由几个字符连接而成的，每一个都会被计数。子串扩展也以同样的方式计数。
~~~~

### 子串

`${name:offset:length}`从`name`中存储的值里取出`length`个字符，从位置`offset`开始。第一个字符位于位置 0。不指定长度时，会得到从该位置到末尾的全部内容。

```bash
word="abcdefgh"
echo "${word:2:3}"             # => cde
echo "${word:5}"               # => fgh
```

负偏移量从值的末尾开始计数。无论偏移量是正还是负，如果它超出了值的范围，结果就是空的。在负号前加一个空格，因为`:-`表示别的意思，我们会在下面看到。

```bash
word="abcdefgh"
echo "${word: -3}"             # => fgh
echo "${word: -3:2}"           # => fg
```

### 移除前缀或后缀

这些扩展会从值的一端移除与某个模式匹配的文本。这些模式就是你在[文件名扩展][glob]中见过、并在[条件语句][conditionals]中使用过的 glob 模式：`*`、`?`和`[...]`。在这里，它们匹配的是值，而不是文件名。

| 扩展               | 移除的内容                      |
| ------------------ | ------------------------------- |
| `${name#pattern}`  | 开头最短的匹配                  |
| `${name##pattern}` | 开头最长的匹配                  |
| `${name%pattern}`  | 结尾最短的匹配                  |
| `${name%%pattern}` | 结尾最长的匹配                  |

```bash
path="/home/alice/photos.tar.gz"
echo "${path#*/}"              # => home/alice/photos.tar.gz
echo "${path##*/}"             # => photos.tar.gz
echo "${path%.*}"              # => /home/alice/photos.tar
echo "${path%%.*}"             # => /home/alice/photos
```

记住哪个是哪个的方法：在美式键盘上`#`位于`%`的左边，而`#`作用于值的左端。符号写两遍会移除更多内容。

模式必须正好匹配值的开头（或正好匹配结尾）。如果不匹配，就不会移除任何内容。

```bash
word="banana"
echo "${word#na}"              # => banana
echo "${word%na}"              # => bana
```

你可以用它们从路径中取得目录或扩展名。

```bash
path="/home/alice/report.txt"
echo "${path%/*}"              # => /home/alice
echo "${path##*.}"             # => txt
```

如果值中没有`/`或没有`.`，模式就不匹配，你会得到整个值。

一个常见用法是按分隔符拆分值。

```bash
setting="colour=dark blue"
key=${setting%%=*}             # everything before the first "="
value=${setting#*=}            # everything after the first "="
echo "$key"                    # => colour
echo "$value"                  # => dark blue
```

赋值号右边不需要加引号：bash 在那里不会把值拆分成单词。如果值中没有`=`，就不会移除任何内容，`key`和`value`都会得到整个字符串。

### 搜索与替换

`${name/pattern/replacement}`替换模式的第一个匹配项。`${name//pattern/replacement}`替换所有匹配项。搜索与替换是_贪婪的_：每个匹配项都尽可能长。

```bash
text="one two two"
echo "${text/two/2}"           # => one 2 two
echo "${text//two/2}"          # => one 2 2
echo "${text//[aeiou]/_}"      # => _n_ tw_ tw_
letters="aXbXc"
echo "${letters/X*/-}"         # => a-
```

没有替换内容时，匹配项会被移除。

```bash
text="one two two"
echo "${text// /}"             # => onetwotwo
```

在模式开头加上`#`，就只匹配值的开头；加上`%`，就只匹配值的结尾。

```bash
word="banana"
echo "${word/#ba/BA}"          # => BAnana
echo "${word/%na/NA}"          # => banaNA
```

要匹配`/`，就在它前面加一个反斜杠。反斜杠还能让`*`或`?`按字面匹配。在搜索与替换中，写`\#`或`\%`可以匹配模式开头的字面`#`或`%`。

```bash
date="2025/01/31"
echo "${date//\//-}"           # => 2025-01-31
```

~~~~exercism/advanced
在 bash 5.2 及更高版本中，替换内容里的`&`代表匹配到的文本，即使整个扩展都在双引号中也是如此。

```bash
word="cat"
echo "${word/a/[&]}"           # => c[a]t
```

要得到普通的`&`，就在它前面加一个反斜杠。这条说明中的建议和示例适用于 bash 5.2 及更高版本：旧版本可能会在结果中保留反斜杠或引号。

这也适用于来自变量的`&`。给那个变量加上引号，就能按原样使用它的值。

```bash
word="cat"
symbol="&"
echo "${word/a/$symbol}"       # => cat (the "a" was replaced, but with itself)
echo "${word/a/"$symbol"}"     # => c&t
```
~~~~

### 引号与模式

像对待普通变量一样，在整个扩展外面加上双引号。里面的模式仍然会作为模式生效。

如果模式来自变量，变量值中的`*`、`?`和`[...]`会充当通配符。给那个变量加上引号，就能按字面匹配它的值。在这个例子中，未加引号的`***`会匹配任何文本，所以整行都会被移除。

```bash
line="*** title"
stars="***"
echo "[${line##$stars}]"       # => []
echo "[${line##"$stars"}]"     # => [ title]
```

### 默认值

这些扩展用于处理可能没有值的变量。如果一个变量从未被赋予值，它就是_未设置_的；如果它的值是空字符串，比如`name=""`，它就是_空_的。

| 扩展               | 如果`name`未设置或为空                           |
| ------------------ | ------------------------------------------------- |
| `${name:-word}`    | 展开为`word`                                     |
| `${name:=word}`    | 把`word`赋值给`name`，然后展开为它               |
| `${name:?message}` | 把`message`作为错误打印出来，并停止脚本          |

```bash
colour=""
echo "${colour:-green}"        # => green
echo "[$colour]"               # => []
echo "${colour:=red}"          # => red
echo "[$colour]"               # => [red]
```

`:=`不能给位置参数赋值，所以对位置参数要用`:-`。

```bash
name=${1:-stranger}
echo "Hello, $name"            # => Hello, stranger (with no argument)
```

使用`:?`时，缺少值的脚本会报错停止。

```bash
file=${1:?please give a file name}
# => ./myscript: line 1: 1: please give a file name
```

消息前面的`1`是参数的名称。脚本名称和行号取决于你的脚本。

还有`${name:+word}`，它的作用正好相反：只有当`name`有值时，它才会展开为`word`。

```bash
title="Dr"
surname="Grey"
echo "${title:+$title }$surname"    # => Dr Grey
title=""
echo "${title:+$title }$surname"    # => Grey
```

这些形式都可以去掉冒号来写：`${name-word}`、`${name=word}`、`${name?message}`和`${name+word}`。在这种情况下，空值也算作有值，只有未设置的变量才会被视为缺少值。

```bash
colour=""
echo "[${colour-green}]"       # => []
unset colour                   # remove the variable altogether
echo "[${colour-green}]"       # => [green]
```

### 改变大小写

`^^`把值转换为大写，`,,`把它转换为小写。单个`^`或`,`只改变第一个字符。

```bash
name="alice"
echo "${name^}"                # => Alice
echo "${name^^}"               # => ALICE
shout="HELLO"
echo "${shout,}"               # => hELLO
echo "${shout,,}"              # => hello
```

改变大小写需要 bash 4.0 或更高版本。macOS 自带的 bash 版本更旧。

### 一次只做一次扩展

你不能把其中一种形式应用到另一种形式的结果上：像`${${path##*/}%.*}`这样的写法会出错。要对一个值做两件事，就分两步来。

```bash
path="/home/alice/report.txt"
file=${path##*/}               # remove the directories
stem=${file%.*}                # then remove the extension
echo "$stem"                   # => report
```

bash 手册在[Shell 参数扩展][param-exp]中介绍了这些以及更多内容。

[variables]: https://exercism.org/tracks/bash/concepts/variables
[glob]: https://exercism.org/tracks/bash/concepts/quoting#h-filename-expansion
[conditionals]: https://exercism.org/tracks/bash/concepts/conditionals
[param-exp]: https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameter-Expansion
