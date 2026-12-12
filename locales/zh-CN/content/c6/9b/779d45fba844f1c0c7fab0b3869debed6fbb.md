# 简介

`re` 模块用文本编写的**解析表达式文法**（PEG）来做匹配。它构建在 LPeg 库之上，用 `require 're'` 加载。PEG 能做到 Lua 模式做不到的事：在多个选项之间做选择、重复分组、向前查看，以及匹配嵌套结构。

## 函数

| 函数 | 结果 |
| --- | --- |
| `re.match subject, pattern, init` | 从 `init`（默认 1）开始匹配：返回捕获结果；如果没有捕获，则返回匹配结束后的位置 |
| `re.find subject, pattern, init` | 从 `init` 起任意位置第一处匹配的起止位置；不返回捕获 |
| `re.gsub subject, pattern, repl` | 把目标字符串中每一处匹配都替换掉后的结果 |
| `re.compile pattern, defs` | 一个可复用的模式对象 |

`match` 和 `find` 失败时返回 `nil`。
`match` 是**锚定**的：它只在起始位置尝试。
模式不必消耗掉整个目标字符串，所以需要时用 `!.` 结尾。

```moonscript
re = require 're'

re.match "abc123", "%a+"       -- 4
re.match "abc123", "%a+ !."    -- nil
re.match "abc123", "%d+", 4    -- 7
re.find "abc123", "%d+"        -- 4, 6
```

`re.gsub` 的 `repl` 参数可以是字符串、表或函数。
在字符串中，`%1` 代表第一个捕获，`%0` 代表整个匹配；模式没有捕获时就用 `%0`。
传入表时，会用第一个捕获（没有捕获时用整个匹配）去查表，查到的结果是 `nil` 就不改动这处匹配。
和 `string.gsub` 不同，函数不能返回 `nil` 或 `false`，表里也不能存 `false`，否则 `re.gsub` 会抛出错误。
想保持原样，就返回匹配本身。

```moonscript
re.gsub "a1 b2", "{%a} {%d}", "%2%1"                    -- "1a 2b"
re.gsub "hi bob", "%a+", {bob: "Bob"}                   -- "hi Bob"
re.gsub "3 cats", "%d+", (n) -> tonumber(n) + 1         -- "4 cats"
```

## 语法

模式各部分之间的空白会被忽略，`--` 开始一段注释。

| 模式 | 匹配内容 |
| --- | --- |
| `'text'`, `"text"` | 字面文本；引号内没有转义序列 |
| `[abc]`, `[a-z]`, `[^a-z]` | 集合中（或不在集合中）的一个字符 |
| `.` | 任意字符 |
| `%a`, `%d`, `%w`, `%s`, `%l`, `%u`, `%p`, `%x`, `%c` | 字母、数字、字母或数字、空白、小写字母、大写字母、标点、十六进制数字、控制字符；大写字母表示取反 |
| `%nl` | 一个换行符 |
| `p q` | 顺序 |
| `p / q` | 有序选择 |
| `p?`, `p*`, `p+` | 可选、零次或多次、一次或多次 |
| `p^n`, `p^+n`, `p^-n` | 恰好、至少、至多 `n` 次 |
| `&p`, `!p` | 与谓词、非谓词 |
| `(p)` | 分组 |
| `name`, `<name>` | 文法中的一条规则；两种写法含义相同 |

要匹配引号字符，就用另一种引号把它包起来。

Lua 模式里的一些习惯在这里用不上：

- 圆括号只用来分组；捕获要用 `{ }`。
- `%` 不能转义标点字符，即使在集合里也不行。
- 没有 `$` 和 `-` 这两种重复；要表示目标字符串的结尾，请用 `!.`。
- `^` 用来表示次数，在集合内则表示取反。

在集合里，字符类后面跟字母、数字或 `_` 时会被读成更长的名字，所以 `[%d_]` 是个错误。
把这些字符放在字符类前面：`[_%d]`。

## PEG 语义

Lua 模式在后续部分匹配失败时，可以交还字符再重新尝试。
PEG 则不能回到已经成功的选项或重复里重新来过。

在 `p / q` 中，一旦 `p` 成功，就再也不会去试 `q`，即使后面有东西失败了：

```moonscript
re.match "ab", "('a' / 'ab') !."  -- nil
re.match "ab", "('ab' / 'a') !."  -- 3
```

重复也是**占有式**的：能拿多少就拿多少，一点也不会还回去。

```moonscript
re.match "aaa", "'a'* 'a'"       -- nil
re.match '"hi"', "'\"' .* '\"'"  -- nil: .* consumed the closing quote
re.match '"hi"', "'\"' [^\"]* '\"'"  -- 5
```

用谓词来指明重复应该在哪里停下，比如 `(!'end' .)*`。

谓词只向前查看，不消耗任何字符：`&p` 只在 `p` 能在这里匹配时成功，`!p` 只在 `p` 不能匹配时成功。

```moonscript
-- "cat" as a whole word
re.match "cat!", "'cat' !%a"  -- 4
re.match "cats", "'cat' !%a"  -- nil
```

没有忽略大小写的选项。
把两种大小写都写出来，比如 `[Oo][Kk]`，或者先把目标字符串转成小写。

## 文法

文法就是一串 `name <- pattern` 形式的规则。
匹配从第一条规则开始。
规则可以是递归的，所以嵌套结构很容易描述：

```moonscript
braces = [[
  text  <- (block / [^{}])* !.
  block <- '{' (block / [^{}])* '}'
]]

re.match "f{a, g{b}}", braces  -- 11
re.match "f{a, g{b}", braces   -- nil
```

规则在调用自己之前必须先消耗一些内容。
像 `sum <- sum '+' %d+` 这样的规则是**左递归**的，`re` 会拒绝它。
改用重复来写：`sum <- %d+ ('+' %d+)*`。

`[[...]]` 字符串在第一个 `]]` 处结束，所以模式里含有 `]]` 时要用 `[=[...]=]`。

## 捕获

| 模式 | 产生的结果 |
| --- | --- |
| `{p}` | `p` 匹配到的文本，后面跟着它内部的所有捕获 |
| `{}` | 当前位置 |
| `{\| p \|}` | 由 `p` 中的捕获组成的表 |
| `{:name: p :}` | `p` 的捕获（如果它没有捕获，就是匹配到的文本），以外层表中 `name` 为键存放 |
| `{~ p ~}` | `p` 匹配到的文本，其中每个内部捕获都替换成它的值 |
| `=name` | 匹配与分组 `name` 捕获到的相同文本 |
| `p -> 'text'` | 这个字符串，其中的 `%1`、`%2`、……替换为捕获内容 |
| `p -> number` | 只取该编号的捕获 |
| `p -> {}` | 由捕获组成的表，类似 `{\| p \|}` |
| `p -> name` | 函数 `name` 的结果；如果 `name` 是表，则是一次查表 |

### 具名捕获

具名分组会构建带键的表：

```moonscript
entry = re.match "size=10", "{| {:key: %a+ :} '=' {:value: %d+ :} |}"
-- {key: "size", value: "10"}
```

### 替换

`{~ ~}` 复制匹配到的文本，并把捕获的部分替换掉：

```moonscript
re.match "a, b, c", "{~ (', ' -> ' and ' / .)* ~}"  -- "a and b and c"
```

### 反向引用

`=name` 要求再次出现相同的文本。
下面这个例子里，`! =quote .` 的意思是“任何不是开引号的字符”：

```moonscript
quoted = "{:quote: ['\"] :} {(! =quote .)*} =quote"

re.match "'it \"works\"'", quoted  -- 'it "works"'
```

## 定义

`re.compile` 的第二个参数是一张表，里面是文法中可以引用的值。
`re.match` 不接受这个参数，所以要先把模式编译好。

```moonscript
UNITS = {k: 1000, m: 1000000}
amount = (digits, unit) -> tonumber(digits) * UNITS[unit]

AMOUNT = re.compile "({%d+} {[km]}) -> amount", {:amount}
AMOUNT\match "5k"  -- 5000
```

`%` 后面的名字也来自这张表，所以你可以复用已编译的模式：

```moonscript
num = re.compile "%d+ ('.' %d+)?"
PERCENT = re.compile "{%num} '%'", {:num}

PERCENT\match "12.5%"  -- "12.5"
```

### 匹配时捕获

`p => name` 会在**匹配过程中**调用函数，调用形式为 `name(subject, position, ...)`。
`position` 位于 `p` 匹配到的文本之后，`...` 是它的捕获；如果没有捕获，就是整个匹配。
返回 `true` 表示接受这次匹配，返回 `false` 或 `nil` 则表示拒绝。
`p` 的捕获不会被 `match` 返回：

```moonscript
is_even = (subject, position, digits) -> tonumber(digits) % 2 == 0
EVEN = re.compile "{%d+} => is_even", {:is_even}

EVEN\match "42"  -- 3
EVEN\match "7"   -- nil
```

### 累积

`p >> name` 从左到右把捕获累积起来。
它紧跟在某个较早的捕获之后，那个捕获就是起始值。
调用函数时会传入目前为止的值和 `p` 的捕获，函数的结果成为新的值：

```moonscript
add = (total, digits) -> total + tonumber(digits)
SUM = re.compile "%d+ -> tonumber ('+' %d+ >> add)*", {:add, :tonumber}

SUM\match "1+2+39"  -- 42
```

## 何时用哪种

只是想查找或替换简单的形状，Lua 模式就够了，而且不需要额外的库。
需要多选一的分支、重复分组、向前查看或嵌套时，再请出`re`。
如果想用 MoonScript 的值而不是文本来拼出模式，就该用底层的 LPeg 库。
